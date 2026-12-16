# IBM MQ Agent on Kubernetes

Deploys the IBM MQ Agent (Helm chart `ibm-helm/ibm-mq-agent`) and a dedicated `MQCONSOLE` queue manager that only hosts the MQ Console used as the agent's chat UI. The agent connects over mutual TLS to the queue manager `MQCONSOLE`.

## Prerequisites

- `kubectl` (cluster admin), `helm` 3, `jq`, `openssl`, `envsubst` (package `gettext`).
- cert-manager installed.
- The IBM MQ Operator, which must watch the agent namespace, where `MQCONSOLE` runs: see step 3. IBM supports it on OpenShift and Amazon EKS only; on other Kubernetes distributions it is not supported.
- An Ingress controller (ingress-nginx by default) and a DNS domain that points to it.
- The IBM entitlement key (`cp.icr.io`).
- A watsonx.ai project (or vLLM) serving `openai/gpt-oss-120b` and `ibm/granite-4-h-small`.

## Deploy

All manifests are in `manifests/`: run every command below from that directory (`cd manifests`), in one shell, in this order. Each step says what it does.

### 1. Settings

Create `.env` next to this README, at the repository root (not committed). Values with spaces must be quoted, because the file is sourced by the shell:

```sh
NAMESPACE=mq-agent                   # agent namespace
RELEASE=mq-agent                     # Helm release name
INGRESS_CLASS=nginx
MQ_VERSION=10.0.1.0-r1
MQ_LICENSE=L-UMVX-XYNRAD
MQ_LICENSE_USE=NonProduction
INGRESS_DOMAIN=apps.example.com      # hosts: ibm-mq-agent-mq-agent.<domain> and mqconsole.<domain>
CLIENT_ISSUER=mq-agent-ca            # cert-manager ClusterIssuers; mq-agent-ca = self-signed CA created in step 4
SERVER_ISSUER=mq-agent-ca
ENTITLEMENT_KEY=<IBM entitlement key>
KEYSTORE_PASSWORD=<openssl rand -hex 16>
MQCONSOLE_ADMIN_PASSWORD=<openssl rand -hex 12>
WATSONX_API_KEY=<IBM Cloud API key>  # or VLLM_API_KEY
```

Set the watsonx.ai `projectID` (or the vLLM provider) in `manifests/values.yaml`.

Load it:

```sh
set -a; . ../.env; set +a
mkdir -p build
```

### 2. Namespace and pull secret

```sh
kubectl create namespace $NAMESPACE
kubectl -n $NAMESPACE create secret docker-registry ibm-entitlement-key \
  --docker-server=cp.icr.io --docker-username=cp --docker-password="$ENTITLEMENT_KEY"
```

### 3. IBM MQ Operator

Skip this step if the operator is already installed and watches `$NAMESPACE`. The chart installs the `QueueManager` CRD if it does not exist, and by default the operator only watches its own namespace (`installMode: OwnNamespace`):

```sh
helm upgrade --install ibm-mq-operator ibm-helm/ibm-mq-operator -n $NAMESPACE
kubectl -n $NAMESPACE rollout status deploy/ibm-mq-operator --timeout=300s
```

The operator image is pulled from `icr.io/cpopen`. The queue manager images require the entitlement key of step 2. The IBM License Service operator must also be installed separately (see the chart documentation).

### 4. Certificates

The certificates are signed by two cert-manager ClusterIssuers set in `.env`: `CLIENT_ISSUER` (client certificate of the MCP server) and `SERVER_ISSUER` (HTTPS certificates of the agent and the console).

- You already have ClusterIssuers: put their names in `.env` and skip to the next block.
- Otherwise, set both to `mq-agent-ca` and create this self-signed CA first:

```sh
kubectl apply -f ca.yaml
```

Then issue the MCP server client certificate, the agent HTTPS certificate and the console certificate:

```sh
envsubst '$NAMESPACE $RELEASE $INGRESS_DOMAIN $CLIENT_ISSUER $SERVER_ISSUER' < certificates.yaml | kubectl apply -f -
kubectl -n $NAMESPACE wait --for=condition=Ready certificate --all --timeout=120s
```

### 5. MQCONSOLE queue manager

`MQCONSOLE` hosts the MQ Console (chat UI of the agent) and is also the queue manager the agent works with. It is deployed first, already configured for the agent in `mqconsole.yaml`:

- TLS server key: the certificate `mqconsole-tls` of step 4;
- trust of the CA of the MCP server client certificate (`mcp-client-tls`): mutual TLS;
- `SecurityPolicy=UserExternal` (`userexternal.ini`): the MQ user `mcp` does not exist on the host;
- `mcp.mqsc`, reapplied at each start: channel `MCP.SVRCONN` that only accepts the certificate `CN=mcp,OU=mq-agent` (mapped to `mcp`), with read-only authorities.

The web configuration needs the agent API key, which does not exist before step 7: a placeholder is used, replaced in step 9.

```sh
kubectl -n $NAMESPACE create configmap mcp-mqsc --from-file=mcp.mqsc
kubectl -n $NAMESPACE create configmap mcp-userexternal-ini --from-file=qm.ini=userexternal.ini
AGENT_API_KEY=placeholder envsubst '$MQCONSOLE_ADMIN_PASSWORD $RELEASE $NAMESPACE $AGENT_API_KEY' \
  < mqwebuser.xml > build/mqwebuser.xml
kubectl -n $NAMESPACE create secret generic mqconsole-mqwebuser --from-file=mqwebuser.xml=build/mqwebuser.xml
envsubst '$NAMESPACE $MQ_VERSION $MQ_LICENSE $MQ_LICENSE_USE' < mqconsole.yaml | kubectl apply -f -
kubectl -n $NAMESPACE wait --for=jsonpath='{.status.phase}'=Running queuemanager/mqconsole --timeout=600s
```

### 6. Agent configuration

CCDT (queue manager `MQCONSOLE` and its listener):

```sh
cat > build/ccdt.json <<EOF
{
  "channel": [{
    "name": "MCP.SVRCONN",
    "type": "clientConnection",
    "clientConnection": {
      "connection": [{"host": "mqconsole-ibm-mq.$NAMESPACE.svc.cluster.local", "port": 1414}],
      "queueManager": "MQCONSOLE"
    },
    "transmissionSecurity": {"cipherSpecification": "ANY_TLS12_OR_HIGHER", "certificateLabel": "mcp"}
  }]
}
EOF
```

MCP keystore (PKCS#12, label `mcp`): the MCP server client certificate and key, plus the CA of that certificate and the CA of the `MQCONSOLE` server certificate.

A single file plays both the keystore and the truststore role. The MCP server is an IBM MQ client configured through `mqclient.ini`, and the chart only sets `SSLKeyRepository` (`/run/secrets/mq/keystore.p12`) and `SSLKeyRepositoryPassword` there: it exposes no separate truststore. An MQ key repository holds the personal certificates and private keys as well as the CA certificates used to verify the other end ([IBM documentation](https://www.ibm.com/docs/en/ibm-mq/9.4?topic=mq-ssltls-key-repository)). So:

- the client certificate and key (label `mcp`) are presented to `MQCONSOLE` on `MCP.SVRCONN` (mutual TLS);
- the CA of `mqconsole-tls` must be in the file, otherwise the client cannot verify the queue manager certificate;
- the CA of `mcp-client-tls` completes the certificate chain.

This is the client side only. The truststore of the queue manager is built by the operator from `pki.trust` in `mqconsole.yaml`.

```sh
kubectl -n $NAMESPACE get secret mcp-client-tls -o jsonpath='{.data.tls\.key}' | base64 -d > build/client.key
kubectl -n $NAMESPACE get secret mcp-client-tls -o jsonpath='{.data.tls\.crt}' | base64 -d > build/client.crt
( kubectl -n $NAMESPACE get secret mcp-client-tls -o jsonpath='{.data.ca\.crt}' | base64 -d
  kubectl -n $NAMESPACE get secret mqconsole-tls -o jsonpath='{.data.ca\.crt}' | base64 -d ) > build/cas.pem
openssl pkcs12 -export -name mcp -inkey build/client.key -in build/client.crt -certfile build/cas.pem \
  -out build/mcpserver.p12 -passout env:KEYSTORE_PASSWORD
```

Configmap and secrets:

```sh
kubectl -n $NAMESPACE create configmap ccdt --from-file=ccdt.json=build/ccdt.json
kubectl -n $NAMESPACE create secret generic mcp-configuration --from-file=mcpconfig.ini=mcpconfig.ini
kubectl -n $NAMESPACE create secret generic mcp-keystore --from-file=keystore.p12=build/mcpserver.p12
```

### 7. Install the agent

```sh
helm repo add ibm-helm https://raw.githubusercontent.com/IBM/charts/master/repo/ibm-helm --force-update
helm repo update ibm-helm
helm upgrade --install $RELEASE ibm-helm/ibm-mq-agent -n $NAMESPACE -f values.yaml \
  --set-string mcpServer.keyStorePassword="$KEYSTORE_PASSWORD" \
  --set-string agent.model.providers.myWatsonxRuntime.watsonxService.key="$WATSONX_API_KEY"
kubectl -n $NAMESPACE rollout status deploy/ibm-mq-agent-$RELEASE --timeout=600s
```

With vLLM, replace the last `--set-string` by `agent.model.providers.myVLLMRuntime.vllmService.key="$VLLM_API_KEY"`.

### 8. Ingresses (agent API and MQ Console)

```sh
envsubst '$NAMESPACE $RELEASE $INGRESS_DOMAIN $INGRESS_CLASS' < ingress.yaml | kubectl apply -f -
```

### 9. Give the agent API key to the console

The chart generated the agent API key in step 7. Replace the placeholder in the web configuration of `MQCONSOLE`:

```sh
export AGENT_API_KEY=$(kubectl -n $NAMESPACE get secret ibm-mq-agent-$RELEASE-api-key-file -o jsonpath="{.data['api\.key']}" | base64 -d | jq -r '.[0].key')
envsubst '$MQCONSOLE_ADMIN_PASSWORD $RELEASE $NAMESPACE $AGENT_API_KEY' < mqwebuser.xml > build/mqwebuser.xml
kubectl -n $NAMESPACE delete secret mqconsole-mqwebuser
kubectl -n $NAMESPACE create secret generic mqconsole-mqwebuser --from-file=mqwebuser.xml=build/mqwebuser.xml
kubectl -n $NAMESPACE delete pod -l app.kubernetes.io/instance=mqconsole     # the console reads the secret at start
```

### 10. Check

```sh
kubectl -n $NAMESPACE get pods,queuemanager
echo "MQ Console: https://mqconsole.$INGRESS_DOMAIN/ibmmq/console   (user admin, password MQCONSOLE_ADMIN_PASSWORD)"
echo "Agent API:  https://ibm-mq-agent-$RELEASE.$INGRESS_DOMAIN"
for c in agent mcp-server embedding-service; do kubectl -n $NAMESPACE logs deploy/ibm-mq-agent-$RELEASE -c $c --tail=20; done
```

## External access to the MCP server

The chart does not expose the MCP server (port 8000 of the agent pod): the agent calls it on `localhost`, and the chart's NetworkPolicy only opens 8001. `mcp-ocp.yaml` (OpenShift) or `mcp-kube.yaml` (Kubernetes) adds, outside the Helm release (so `helm upgrade` keeps it):

- a ClusterIP Service `ibm-mq-agent-mq-agent-mcp` on port 8000;
- a NetworkPolicy that opens 8000 only to the OpenShift routers (`policy-group.network.openshift.io/ingress`, which also covers routers on the host network);
- an edge Route (TLS terminated by the router, HTTP redirected to HTTPS, timeout 1h for the SSE streams).

Two variants are provided: `mcp-ocp.yaml` (OpenShift: Route and router NetworkPolicy) and `mcp-kube.yaml` (vanilla Kubernetes: ingress-nginx Ingress and NetworkPolicy on the `ingress-nginx` namespace; set your host, class and TLS secret in it).

```sh
envsubst '$NAMESPACE $RELEASE $INGRESS_DOMAIN $INGRESS_CLASS $SERVER_ISSUER' < mcp-kube.yaml | kubectl apply -f -
```

Endpoint for the MCP clients (streamable HTTP):

```sh
# Kubernetes (Ingress)
echo "https://$(kubectl -n mq-agent get ingress ibm-mq-agent-mq-agent-mcp -o jsonpath='{.spec.rules[0].host}')/mcp"
# OpenShift (Route)
echo "https://$(kubectl -n mq-agent get route ibm-mq-agent-mq-agent-mcp -o jsonpath='{.spec.host}')/mcp"
```

Security: the MCP server has no client authentication on `/mcp`. Anyone who can reach the Route can call every MCP tool, as MQ user `mcp` (read-only authorities of `mcp.mqsc`). Pods of other namespaces cannot call the Service directly.

- **Restrict the client IPs**: uncomment `haproxy.router.openshift.io/ip_allowlist` in `mcp-ocp.yaml` (space-separated IPs/CIDRs), or `nginx.ingress.kubernetes.io/whitelist-source-range` in `mcp-kube.yaml` (comma-separated), then `kubectl apply -f` the file.
- **Test**:

  ```sh
  curl -si -X POST "<endpoint above>" \
    -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
    -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"test","version":"1"}}}'
  ```

  Expected: `200 OK`, `content-type: text/event-stream` and an `mcp-session-id` header. Add `-k` if the router or ingress certificate is self-signed.
- **Remove**: `envsubst '$NAMESPACE $RELEASE $INGRESS_DOMAIN $INGRESS_CLASS $SERVER_ISSUER' < mcp-kube.yaml | kubectl delete -f -` (or `kubectl delete -f mcp-ocp.yaml`) (also before uninstalling the release, which does not delete it).
- The Service and NetworkPolicy select the pod by the labels `app.kubernetes.io/name=ibm-mq-agent` and `app.kubernetes.io/instance=mq-agent`: update them if `RELEASE` changes.

## Calling the agent without the console (A2A 1.0)

```sh
H=$(kubectl -n mq-agent get ingress ibm-mq-agent-mq-agent -o jsonpath='{.spec.rules[0].host}')
K=$(kubectl -n mq-agent get secret ibm-mq-agent-mq-agent-api-key-file -o jsonpath="{.data['api\.key']}" | base64 -d | jq -r '.[0].key')
kubectl -n mq-agent get secret mq-agent-tls -o jsonpath='{.data.ca\.crt}' | base64 -d > build/agent-ca.crt
curl --cacert build/agent-ca.crt -H "x-api-key: $K" -H 'A2A-Version: 1.0' -H 'Content-Type: application/json' \
  -X POST https://$H/a2a/message:send \
  -d '{"message":{"messageId":"1","role":"ROLE_USER","parts":[{"text":"What queue managers can you see?"}]}}'
```
