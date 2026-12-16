# IBM MQ MCP server tools

Tools exposed by the MCP server of the IBM MQ Agent (`mqmcpserver` 3.4.11), as returned by `tools/list` (36 tools). All tools are read-only and run as MQ user `mcp` (authorities in `mcp.mqsc`). `qmgr_name` selects one of the queue managers of the CCDT; `get_qmgr_list` lists them.

Endpoint (edge Route, see README): `https://<route host>/mcp`

## Summary

| Category | Tool | Description |
|---|---|---|
| qmgr | [`get_qmgr_list`](#get_qmgr_list) | Retrieve list of all IBM MQ queue managers reachable in the environment. |
| qmgr | [`get_qmgr_attrs`](#get_qmgr_attrs) | Retrieve attributes of a specific queue manager, similar to runmqsc DISPLAY QMGR command. |
| qmgr | [`get_qmgr_status`](#get_qmgr_status) | Retrieve the current runtime status of a specific queue manager, similar to runmqsc DISPLAY QMSTATUS ALL command. Although described as STATUS, many values returned by this tool really relate to the underlying configuration of the queue manager. |
| qmgr | [`get_qmgr_time`](#get_qmgr_time) | Retrieve the current date/time of the specified queue manager. |
| qmgr | [`get_qmgr_hostname`](#get_qmgr_hostname) | Retrieve host name of the given IBM MQ queue manager. |
| qmgr | [`get_qmgr_durations`](#get_qmgr_durations) | Compute the elapsed time between two lifecycle timepoints for one or more IBM MQ queue managers. |
| queue | [`check_queue_for_buildup`](#check_queue_for_buildup) | Retrieve fill up percentage for the specified queue. |
| queue | [`get_built_up_queues`](#get_built_up_queues) | Retrieve the list of queues that are considered 'built up', meaning the current number of messages is high compared to the maximum capacity of the queue. A queue is built up if its current depth reaches or exceeds the high-depth threshold (QDEPTHHI), which represents a percentage of the maximum queue depth. |
| queue | [`check_uncommitted_message_ratio`](#check_uncommitted_message_ratio) | Check if there are uncommited messages on the specified queue. |
| queue | [`check_first_message_backout_count`](#check_first_message_backout_count) | Check backout count for the first message on the specified queue. |
| queue | [`get_queue_message_source`](#get_queue_message_source) | Check message source (putting applications) for the specified message queue. Maximum of 1000 first messages are checked on the specified queue to collect putting applications. |
| queue | [`get_queue_attrs`](#get_queue_attrs) | Retrieve the attributes of a specific queue on the given IBM MQ Queue Manager. |
| queue | [`get_queue_status`](#get_queue_status) | Retrieve the current runtime status of a specific local queue on a given IBM MQ queue manager. |
| queue | [`get_queue_stats`](#get_queue_stats) | Collect different statistics for the specified queue. It is based on up to first 1000 messages browsed. |
| queue | [`get_stream_refs`](#get_stream_refs) | Find queues (source queues) on the specified queue manager which are configured to direct messages to the named target queue (stream queue). |
| queue | [`get_alias_refs`](#get_alias_refs) | Find alias queues on the specified queue manager which are configured to direct messages to the named target queue. |
| queue | [`get_backout_refs`](#get_backout_refs) | Find queues on the specified queue manager which are configured to use the specified queue as a backout requeue. |
| queue | [`get_subs_refs`](#get_subs_refs) | Find subscriptions on the specified queue manager which are configured to use the specified queue as a destination for messages published to those subscriptions. |
| dlq | [`get_dlq_stats`](#get_dlq_stats) | Retrieves statistics for a dead letter queue (DLQ) of the specified queue manager. |
| xmitq | [`get_xmitq_targets`](#get_xmitq_targets) | Inspects the specified transmit queue and provides summary of target remote queue managers and queues, and the number of messages targeting them. |
| channel | [`get_channel_error_log`](#get_channel_error_log) | Retrieve a list of last records/messages from queue manager error log related to the specified channel. |
| channel | [`get_channels_for_xmitq`](#get_channels_for_xmitq) | Retrieve the list of channel names that use a given transmission queue. |
| channel | [`get_channel_attrs`](#get_channel_attrs) | Retrieve the attributes of a specific channel on the given IBM MQ Queue Manager. |
| channel | [`get_channel_status`](#get_channel_status) | Retrieve the current runtime status of a specific channel on a given IBM MQ queue manager. |
| listener | [`get_listener_attrs`](#get_listener_attrs) | Retrieve the attributes of a specific listener on the given IBM MQ Queue Manager. |
| listener | [`get_listener_status`](#get_listener_status) | Retrieve the current runtime status of a specific local listener on a given IBM MQ Queue manager. |
| application | [`get_conn_info`](#get_conn_info) | Retrieve information about application connections to the given IBM MQ Queue Manager. |
| application | [`get_queue_handles`](#get_queue_handles) | Retrieve information about queue handles (open instances) for queues on the given IBM MQ Queue Manager. |
| application | [`get_appl_status`](#get_appl_status) | Retrieve application status information from the given IBM MQ Queue Manager. |
| cluster | [`get_clus_xmit_targets`](#get_clus_xmit_targets) | Analyze cluster transmission queue targets to identify message patterns. |
| cluster | [`get_cluster_qmgr_attrs`](#get_cluster_qmgr_attrs) | Retrieve all attributes of a specific cluster queue manager, similar to runmqsc DISPLAY CLUSQMGR command. |
| pubsub | [`get_subscription_attrs`](#get_subscription_attrs) | Retrieve the attributes of a specific subscription on the given IBM MQ Queue Manager. |
| pubsub | [`get_subscription_status`](#get_subscription_status) | Retrieve the current runtime status of a specific subscription on the given IBM MQ Queue Manager. |
| pubsub | [`get_topic_attrs`](#get_topic_attrs) | Retrieve the attributes of a specific topic on the given IBM MQ Queue Manager. |
| pubsub | [`get_topic_status`](#get_topic_status) | Retrieve the current runtime status of a specific topic on the given IBM MQ Queue Manager. |
| namelist | [`get_namelist`](#get_namelist) | Retrieve attributes of a specific name list on the given IBM MQ Queue Manager. |

## Queue managers

### get_qmgr_list

Retrieve list of all IBM MQ queue managers reachable in the environment.

This may include both currently active/available queue managers and
queue managers which cannot currently be contacted, for example because
they are offline.

The list is returned as JSON serialized list of queue manager names.

If the query fails, returns an error message explaining the cause of the error.

No parameters.

### get_qmgr_attrs

Retrieve attributes of a specific queue manager,
similar to runmqsc DISPLAY QMGR command.

If attributes of multiple queue managers must be retrieved, then
their names must be provided as a comma separated string. If attributes
of all queue managers must be retrieved, then queue manager name parameter should be set to *.

The queue manager attributes are returned as JSON serialized dictionary
of attribute name-value pairs.

Description of some of the available attributes:
ADVCAP - indicates the queue manager edition. ADVCAP=ENABLED means the queue manager is IBM MQ Advanced edition. ADVCAP=DISABLED means the queue manager is not Advanced edition (standard edition);
ALTDATE - date on which the definition of queue manager was last altered;
ALTTIME - time at which the definition of queue manager was last altered;
AMQPCAP - whether AMQP capabilities are available for a queue manager;
AUTHOREV - whether authorization events are generated;
CCSID - coded character set identifier;
CERTLABL - specifies the certificate label that the queue manager used;
CHLAUTH - whether channel authentication records are checked;
CHLEV - whether channel events are generated;
CLWLMRUC - maximum number of outbound cluster channels;
CMDEV - whether command events are generated;
COMMANDQ - name of the system-command input queue;
CONFIGEV - whether configuration events are generated;
CONNAUTH - name of an authentication information object that is used to provide the location of user ID and password authentication;
CRDATE - date on which the queue manager was create;
CRTIME - time at which the queue manager was created;
DEADQ - name of the queue to which messages are sent if they cannot be routed to their correct destination (the dead-letter queue or undelivered-message queue);
DEFXMITQ - default transmission queue name;
DESCR - queue manager description;
DISTL - whether distribution lists are supported by the queue manage;
IMGINTVL - target frequency with which the queue manager automatically writes media images;
IMGLOGLN - target amount of recovery log written by which the queue manager automatically writes media images;
IMGRCOVO - whether specified objects are recoverable from a media image, if linear logging is being used;
IMGRCOVQ - whether a local or permanent dynamic queue object is recoverable from a media image, if linear logging is being used;
IMGSCHED - whether the queue manager automatically writes media images;
IPADDRV - whether to use an IPv4 or IPv6 IP address for a channel connection in ambiguous cases;
LOCALEV - whether local error events are generated;
LOGGEREV - whether recovery log events are generated;
MAXHANDS - maximum number of open handles that any one connection can have at any one time;
MAXMSGL - maximum message length that can be handled by the queue manager;
MAXPROPL - maximum length of property data in bytes that can be associated with a message;
MAXUMSGS - maximum number of uncommitted messages within one sync point;
MONACLS - whether online monitoring data is to be collected for auto-defined cluster-sender channels, and, if so, the rate of data collection;
MONCHL - whether online monitoring data is to be collected for channels, and, if so, the rate of data collection;
MONQ - whether online monitoring data is to be collected for queues, and, if so, the rate of data collection;
PARENT - name of the queue manager to which this queue manager is connected hierarchically as its child;
PERFMEV - whether performance-related events are generated;
PLATFORM - operating system queue manager is running on;
PSCLUS - controls whether this queue manager participates in publish subscribe activity across any clusters in which it is a member;
PSMODE - controls whether the publish/subscribe engine and the queued publish/subscribe interface are running;
QSGNAME - name of the queue sharing group to which the queue manager belongs (supported by z/OS only); if the QSGNAME attribute is blank or missing, the queue manager is not a member of a queue sharing group;
REMOTEEV - whether remote error events are generated;
REPOS - name of a cluster for which this queue manager is to provide a repository manager service;
REPOSNL - name of a list of clusters for which this queue manager is to provide a repository manager service;
REVDNS - whether reverse lookup of the host name from a Domain Name Server (DNS) is done for the IP address from which a channel has connected;
ROUTEREC - whether trace-route information is to be recorded if requested in the message;
SCHINIT - whether the channel initiator is to be started automatically when the queue manager starts;
SCMDSERV - Whether the command server is to be started automatically when the queue manager starts;
SPLCAP - indicates if Advanced Message Security (AMS) capabilities are available to the queue manager;
SSLEV - whether TLS events are generated;
SSLFIPS - whether only FIPS certified algorithms are to be used if cryptography is processed in IBM MQ rather than in the cryptographic hardware itself;
SSLRKEYC - indicates the number of bytes to be sent and received within an TLS conversation before the secret key is renegotiated;
STATACLS - whether statistics data is to be collected for auto-defined cluster-sender channels, and, if so, the rate of data collection;
STATCHL - determines whether statistics data is to be collected for channels, and, if so, the rate of data collection;
STATINT - interval at which statistics monitoring data is written to the monitoring queue;
STATMQI - whether statistics monitoring data is to be collected for the queue manager;
STATQ - whether statistics data is to be collected for queues;
STRSTPEV - whether start and stop events are generated;
SUITEB - whether Suite B compliant cryptography is used;
SYNCPT - whether sync point support is available with the queue manager;
TREELIFE - lifetime of non-administrative topics;
VERSION - version of the IBM MQ installation that the queue manager is associated with;
XRCAP - whether MQ Telemetry capability is supported by the queue manager.

To optimise queries, an optional list of attributes to inquire can be set. This specifies
the list of queue manager attributes to retrieve, instead of retrieving all of the
available attributes. When names of required attributes are known, it is more efficient
to specify those. If the list is not specified, then all queue manager attributes are retrieved.

The tool can also be used to check connectivity to the queue manager. If connection
is established, queue managers attributes are returned. However, failing to connect
to the queue manager, will result in a corresponding error message. This may indicate
that queue manager either is not running, or is unreachable due to some
configuration/networking problems.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of specific queue manager to retrieve attributes for, or comma separated list of queue managers, or * for all queue managers |
| `attrs` | array/null | no | Optional list of attributes to retrieve for the specified queue manager Default: `null`. |

### get_qmgr_status

Retrieve the current runtime status of a specific queue manager,
similar to runmqsc DISPLAY QMSTATUS ALL command.
Although described as STATUS, many values returned by this tool
really relate to the underlying configuration of the queue manager.

If status of multiple queue managers must be retrieved, then
their names must be provided as a comma separated string. If status
of all queue managers must be retrieved, then queue manager name parameter should be set to *.

Queue manager status is not available/supported on z/OS queue managers.

The queue manager status information is returned as JSON serialized dictionary
of attribute name-value pairs.

Description of some of the available attributes:
AUTOCLUS - whether the queue manager is a member of an automatic cluster (NONE - does not belong to an automatic cluster, UNIFORM - part of a uniform cluster);
CHINIT - status of the channel initiator reading SYSTEM.CHANNEL.INITQ;
CHKPTCNT - total number of checkpoints that have taken place on this queue manager;
CHKPTOPS - number of operations checkpointed on this queue manager since the last checkpoint;
CHKPTSZ - amount of data checkpointed on this queue manager since the last checkpoint, in MB, rounded up;
CMDSERV - status of the command server;
CONNS - current number of connections to the queue manager;
GRPNAME - specifies the name of a Native HA group or blank if a name has not been configured;
GRPROLE - specifies the current role of a Native HA group (LIVE - leve group, RECOVERY - revcovery group, PENDLIVE - waiting to become live, PENDREC - waiting to become recovery; UNKNOWN - cannot be determined; NOTCONFIG - Native HA not configured);
INSTANCE - name of the local Native HA instance when the queue manager is part of a Native HA group;
INSTDESC - description of the installation associated with the queue manager;
INSTNAME - name of the installation associated with the queue manager;
LDAPCONN - status of the connection to the LDAP server;
LOGEXTSZ - size of each log file (or the threshold of the currently attached journal receiver on IBM i) in KB;
LOGFSSZ - size of the dedicated recovery log file system in MB rounded up, or set to SHARED if the queue manager data and recovery log are on the same file system;
LOGINUSE - percentage of the primary log space in use for restart recovery at this point in time;
LOGPRIM - number of primary log files;
LOGSEC - maximum number of secondary log files;
LOGSTRDA - date for the last log record recovered when the queue manager started;
LOGSTRTI - time for the last log record recovered when the queue manager was started;
LOGTYPE - logging type/strategy, indicates whether the queue manager is configured for linear or circular logging;
LOGUTIL - percentage estimate of how well the queue manager workload is contained within the primary log space;
QMFSSZ - total size of the queue manager data and recovery log file systems in MB, rounded up;
QMFSUSE - percentage of the queue manager data and recovery log file systems that are full, rounded up to the nearest percent;
STARTDA - date on which the queue manager was started;
STARTTI - time at which the queue manager was started;
STATUS - status of the queue manager;
UNICLUS - name of the uniform cluster that the queue manager is a member of.

To optimise queries, an optional list of status attributes to inquire can be set. This specifies
the list of queue manager status attributes to retrieve, instead of retrieving all of the
available attributes. When names of required status attributes are known, it is more efficient
to specify those. If the list is not specified, then all queue manager status attributes are retrieved.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of specific queue manager to retrieve status for, or comma sepearated list of queue managers, or * for all queue managers |
| `attrs` | array/null | no | Optional list of status attributes to retrieve for the specified queue manager Default: `null`. |

### get_qmgr_time

Retrieve the current date/time of the specified queue manager.

The queue manager date/time information is returned as JSON serialized dictionary
with corresponding attributes set.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager to retrieve time for |

### get_qmgr_hostname

Retrieve host name of the given IBM MQ queue manager.

If host names of multiple queue managers must be retrieved, then
their names must be provided as a comma separated string. If host names
of all queue managers must be retrieved, then queue manager name parameter should be set to *.

The host name or connection address is extracted from the CONNAME attribute of a channel definition and
may be either a DNS hostname (e.g. "myhost.example.com") or an IP address (e.g. "9.20.120.127").
The result is returned as a JSON serialized dictionary.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of specific queue manager to retrieve host name of, or comma sepearated list of queue managers, or * for all queue managers |

### get_qmgr_durations

Compute the elapsed time between two lifecycle timepoints for one or more IBM MQ queue managers.

Available timepoints:
- "altered" - when the queue manager definition was last altered
- "created" - when the queue manager was created
- "started" - when the queue manager was started
- "log_recovered" - when the last log record was recovered during startup
- "now" - current time on the queue manager (default for to_point)

If computations of the same two timepoints are required for multiple queue managers, then
their names must be provided as a comma separated string. If the same computations are required
for all queue managers, then the queue manager name parameter should be set to "*".

The "created", "started", and "log_recovered" timepoints are not available/supported on z/OS queue managers.

The duration information is returned as a list of JSON serialized dictionaries including:
- "days", "hours", "mins", "secs" - duration fields
- "human" - human-readable summary of the duration
- "from_timestamp_local" - timestamp of from_point in the queue manager's local timezone
- "to_timestamp_local" - timestamp of to_point in the queue manager's local timezone
- "negative" - set if from_point occurs after to_point

If the query fails for one specified queue manager, an error message is returned explaining
the cause of the error. The other queue manager queries will still succeed.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of the queue manager, a comma sepearated list of queue managers, or '*' for all queue managers |
| `from_point` | string | yes | The earlier timepoint in the queue manager's lifecycle Values: `altered`, `created`, `started`, `log_recovered`, `now`. |
| `to_point` | string | no | The later timepoint. Defaults to 'now' Default: `"now"`. Values: `altered`, `created`, `started`, `log_recovered`, `now`. |

## Queues

### check_queue_for_buildup

Retrieve fill up percentage for the specified queue.

The tool returns current fill-up percentage of the queue. It is compared against
queue high depth threshold (QDEPTHHI) and the message build-up indicator (BUILDUP)
is set to yes/no depending if the fill-up rate is greater or equal to the
high depth threshold.

The result of the tool is returned as JSON serialized dictionary of attributes.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `queue_name` | string | yes | The specific queue to check if it is accumulating messages |

### get_built_up_queues

Retrieve the list of queues that are considered 'built up',
meaning the current number of messages is high compared
to the maximum capacity of the queue.
A queue is built up if its current depth reaches or exceeds
the high-depth threshold (QDEPTHHI), which represents a percentage
of the maximum queue depth.

The list of queues with messages build-up is returned as JSON serialized
list of dictionaries containing attribute name-value pairs, including
queue name, current and maximum depth, high-depth threshold and
fill up percentage.

By default, some system queues are not included into analysis.
If all system queues must be included, the "inc_hidden_queues"
parameter must be set to True.

If there are no queue with messages build-up, an empty list will be returned.

If the query fails, returns an error message explaining the cause of the error.

On success, the response may include an optional note for an additional clarification.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager to check for build-up queues |
| `inc_hidden_queues` | boolean/null | no | Optional parameter specifying if all system queues must be included in analysis Default: `null`. |

### check_uncommitted_message_ratio

Check if there are uncommited messages on the specified queue.

If uncommited messages information of all queues is required, the queue name parameter should be set to *.

The uncommited messages information is returned as JSON serialized list of dictionaries
containing attribute name-value pairs, including:
QUEUE - queue name;
CURDEPTH - number of messages on the queue;
UNCOM - number of uncommitted mesages;
RATIO - percentage of uncommitted messages compared to number of messages on the queue;
ISHIGH - YES or NO, if the uncommitted messages ratio is considered high, RATIO is 50 percent or more.

Note: On z/OS queue managers, the UNCOM value can be either YER or NO, no numeric value.
As such, if UNCOM is YES, it can mean anything, no clear answer if it HIGH or LOW.
Also RATIO and ISHIGH is not available for z/OS queue managers.

By default, when checking all queue (*), some system queues are not included into analysis.
If all system queues must be included, the "inc_hidden_queues"
parameter must be set to True.

If the query fails, returns an error message explaining the cause of the error.

On success, the response may include an optional note for an additional clarification.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `queue_name` | string | yes | The specific queue for which status is wanted or * to get status of all queues |
| `inc_hidden_queues` | boolean/null | no | Optional parameter specifying if all system queues must be included in analysis Default: `null`. |

### check_first_message_backout_count

Check backout count for the first message on the specified queue.

This tool returns how many times the first message on the specified
queue was processed and rolled back (BACKOUTCNT). The larger this number,
the more likely it is that the message is unprocessable (poisonous).

The result of the tool is returned as JSON serialized dictionary of attributes.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `queue_name` | string | yes | The specific queue for which to check the first message's backout count |

### get_queue_message_source

Check message source (putting applications) for the specified message queue.
Maximum of 1000 first messages are checked on the specified queue to collect
putting applications.

A list of applications putting messages to the speciefied queue is
returned as JSON serialized list of dictionaries containing attributes
of each application putting the messages.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `queue_name` | string | yes | The specific queue for which putting applications are wanted |

### get_queue_attrs

Retrieve the attributes of a specific queue on the given IBM MQ Queue Manager.

The queue attributes are returned as JSON serialized list of dictionaries
containing attribute name-value pairs.

Can be used to retrieve a list of all available queues for a given queue manager.
If attributes of all queues are required, the queue name parameter should be set to *.

Description of some of the available attributes:
ACCTQ - whether accounting data collection is to be enabled for the queue (thread-level and queue-level accounting for z/OS);
ALTDATE - date on which the definition or information was last altered;
ALTTIME - time at which the definition or information was last altered;
BOQNAME - backout requeue name;
BOTHRESH - backout threshold;
CAPEXPRY - maximum time, expressed in tenths of a second, which a message put on an object handle opened, using this object in the resolution path, remains in the system until it becomes eligible for expiry processing;
CLCHNAME - generic name of the cluster-sender channels that use this queue as a transmission queue;
CLUSDATE - date on which the definition became available to the local queue manager;
CLUSNL - namelist that defines the cluster that the queue is in;
CLUSQMGR - name of the queue manager that hosts the queue;
CLUSQT - cluster queue type;
CLUSTER - name of the cluster that the queue is in;
CLUSTIME - time at which the definition became available to the local queue manager;
CLWLPRTY - priority of the queue for the purposes of cluster workload distribution;
CLWLRANK - rank of the queue for the purposes of cluster workload distribution;
CLWLUSEQ - whether puts are allowed to other queue definitions apart from local ones;
CRDATE - date on which the queue was defined;
CRTIME - time at which the queue was defined;
CURDEPTH - current depth of queue;
CUSTOM - contains properties-value pairs that have the form NAME(VALUE);
DEFBIND - default message binding;
DEFPRESP - default put response;
DEFPRTY - default priority of the messages put on the queue;
DEFPSIST - whether the default persistence of messages put on this queue is set to NO or YES;
DEFREADA - default read ahead behavior for non-persistent messages delivered to the client;
DEFSOPT - default share option on a queue opened for input;
DEFTYPE - queue definition type;
DESCR - descriptive comment;
DISTL - whether distribution lists are supported by the partner queue manager;
GET - whether the queue is enabled for gets;
HARDENBO - whether the back out count is hardened to ensure that the count of the number of times that a message has been backed out is accurate;
IMGRCOVQ - whether a local or permanent dynamic queue object is recoverable from a media image if linear logging is being used;
INDXTYPE - index type (supported for z/OS only);
INITQ - initiation queue name;
IPPROCS - number of applications that are currently connected to the queue to get messages from the queue;
MAXDEPTH - maximum depth of queue;
MAXFSIZE - size, in megabytes, of the queue file displayed;
MAXMSGL - maximum message length;
MONQ - online monitoring data collection;
MSGDLVSQ - message delivery sequence;
NPMCLASS - level of reliability assigned to non-persistent messages that are put to the queue;
OPPROCS - number of applications that are currently connected to the queue to put messages on the queue;
OTELPCTL - Whether the queue manager automatically propagates trace context from the application environment to the message on MQPUT, or from the message to the environment on MQGET (supported for z/OS only);
OTELTRAC - whether the queue manager emits spans as messages are sent to or consumed from this queue (supported for z/OS only);
PROCESS - process name;
PROPCTL - property control attribute (local, alias, and model queues);
PUT - whether the queue is enabled for puts;
QDEPTHHI - Queue Depth High event generation threshold;
QDEPTHLO - Queue Depth Low event generation threshold;
QDPHIEV - whether Queue Depth High events are generated;
QDPLOEV - whether Queue Depth Low events are generated;
QDPMAXEV - whether Queue Full events are generated;
QMID - internally generated unique name of the queue manager that hosts the queue;
QUEUE - queue name;
QSVCIEV - whether service interval events are generated;
QSVCINT - service interval event generation threshold;
RETINTVL - retention interval;
RNAME - name of the local queue, as known by the remote queue manager;
RQMNAME - remote queue manager name;
SCOPE - scope of queue definition;
SHARE - whether the queue can be shared;
STATQ - whether statistics data information is to be collected;
STGCLASS - storage class;
STREAMQ - name of a secondary queue where a copy of each message is put;
STRMQOS - quality of service to use when delivering messages to the duplicate queue;
TARGET - base object name of an aliased queue;
TARGTYPE - target (base) type of an aliased queue;
TPIPE - names used for communication with OTMA using the IBM MQ - IMS bridge if the bridge is active;
TRIGDATA - trigger data;
TRIGDPTH - trigger depth;
TRIGGER - whether triggers are active;
TRIGMPRI - threshold message priority for triggers;
TRIGTYPE - trigger type;
TYPE - queue type;
USAGE - whether the queue is a transmission queue;
XMITQ - transmission queue name.

Optionally, a filter by exactly one attribute can be specified when
specifying * for queue name. The format of the filter is:
<ATTRIBUTE NAME> <OPERATOR> <VALUE>

ATTRIBUTE NAME must be exactly one of:
CURDEPTH;
MAXDEPTH;
IPPROCS;
OPPROCS;
GET (ENABLED | DISABLED);
PUT (ENABLED | DISABLED);
USAGE (NORMAL | XMITQ);
MONQ (QMGR | OFF | LOW | MEDIUM | HIGH);
DEFPSIST (YES | NO);
DEFTYPE (PREDEFINED | PERMDYN (permanent dynamic) | TEMPDYN (temporary dynamic) | SHAREDYN);
STREAMQ;
CLUSTER.

OPERATOR must be exactly one of:
LT: less;
EQ: equal;
GT: greater;
GE: greater or equal;
NE: not equal;
LE: less or equal.

To get a list of streaming queues, use this filter: STREAMQ NE ''

Optionally, a queue type can be specified when using * for queue name.
Its value can be set to one of these: LOCAL, MODEL, ALIAS, REMOTE, CLUSTER.

By default, when asking attributes of all queues (*), some system queues are not
included into the response. If all system queues must be provided, the "inc_hidden_queues"
parameter must be set to True.

To optimise queries, an optional list of attributes to inquire can be set. This specifies
the list of queue attributes to retrieve, instead of retrieving all of the
available attributes. When names of required attributes are known, it is more efficient
to specify those. If the list is not specified, then all queue attributes are retrieved.

If no items are found, or a filter is supplied and no items match the filter,
an empty list will be returned.

If the query fails, returns an error message explaining the cause of the error.

On success, the response may include an optional note for an additional clarification.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `queue_name` | string | yes | The specific queue for which attributes are wanted or * to get attributes of all queues |
| `attrs` | array/null | no | Optional list of attributes to retrieve for the specified queue Default: `null`. |
| `filter` | string/null | no | Optional filter to apply when getting attributes of all queues Default: `null`. |
| `queue_type` | string/null | no | Optional parameter specifying queue type when getting attributes of all queues Default: `null`. |
| `sort_by` | string/null | no | Optional parameter specifying parameter to be used to sort the resulting queue list Default: `null`. |
| `inc_hidden_queues` | boolean/null | no | Optional parameter specifying if all system queues must be included in response Default: `null`. |

### get_queue_status

Retrieve the current runtime status of a specific local queue on a given IBM MQ queue manager.

Status includes point in time data about the queue, messages, and transactions using it.
Status includes only limited performance information and no data about message rates/throughput/performance which would require
history gathered over an interval of time.

The queue status information is returned as JSON serialized list of dictionaries
containing attribute name-value pairs, including queue depth, open handles, and other operational metrics.

If status of all queues is required, the queue name parameter should be set to *.

Description of some of the available status attributes:
CURDEPTH - current depth of the queue;
CURFSIZE - current size of the queue file in megabytes, rounded up to the nearest megabyte;
CURMAXFS - current maximum size the queue file can grow to, rounded up to the nearest megabyte, given the current block size in use on a queue;
IPPROCS - number of handles that are currently open for input for the queue, not including handles that are open for browse;
LGETDATE - date on which the last message was retrieved from the queue since the queue manager started;
LGETTIME - time at which the last message was retrieved from the queue since the queue manager started;
LPUTDATE - date on which the last message was put to the queue since the queue manager started;
LPUTTIME - time at which the last message was put to the queue since the queue manager started;
MEDIALOG - log extent or journal receiver needed for media recovery of the queue;
MONQ - current level of monitoring data collection for the queue;
MSGAGE - age, in seconds, of the oldest message on the queue;
OPPROCS - number of handles that are currently open for output for the queue;
QUEUE - queue name;
QSGDISP - disposition of the queue (supported for z/OS only);
QTIME - interval, in microseconds, between messages being put on the queue and then being destructively read, two values returned:
    * based on the last few messages processed
    * based on a larger sample of the recently processed messages
UNCOM - whether there are any uncommitted changes (puts and gets) pending for the queue;

Optionally, a filter by exactly one attribute can be specified when
specifying * for queue name. The format of the filter is:
<ATTRIBUTE NAME> <OPERATOR> <VALUE>

ATTRIBUTE NAME must be exactly one of:
CURDEPTH;
IPPROCS;
OPPROCS;
MSGAGE (seconds);
UNCOM.

OPERATOR must be exactly one of:
LT: less;
EQ: equal;
GT: greater;
GE: greater or equal;
NE: not equal;
LE: less or equal.

By default, when asking status of all queues (*), some system queues are not
included into the response. If all system queues must be provided, the "inc_hidden_queues"
parameter must be set to True.

To optimise queries, an optional list of status attributes to inquire can be set. This specifies
the list of queue status attributes to retrieve, instead of retrieving all of the
available attributes. When names of required status attributes are known, it is more efficient
to specify those. If the list is not specified, then all queue status attributes are retrieved.

If no items are found, or a filter is supplied and no items match the filter,
an empty list will be returned.

If the query fails, returns an error message explaining the cause of the error.

On success, the response may include an optional note for an additional clarification.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `queue_name` | string | yes | The specific queue for which status is wanted or * to get status of all queues |
| `attrs` | array/null | no | Optional list of status attributes to retrieve for the specified queue Default: `null`. |
| `filter` | string/null | no | Optional filter to apply when getting status of all queues Default: `null`. |
| `inc_hidden_queues` | boolean/null | no | Optional parameter specifying if all system queues must be included in response Default: `null`. |

### get_queue_stats

Collect different statistics for the specified queue. It is based on up to first 1000
messages browsed.

The collected statistics is returned as JSON serialized dictionary. It contains these
fields/keys:
msg_count - number of messages checked;
dlh_count - number of messages containing DLH header;
xqh_count - number of messages containing XQH header;
exp_count - number of messages, which have Expiry value set;
exp_count_ge_1hr - number of messages, which have Expiry value set to 1 hour or more;
put_apps - dictionary of putting application names and their message count.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `queue_name` | string | yes | The specific queue for which to collect statistics |

### get_stream_refs

Find queues (source queues) on the specified queue manager which are configured to direct
messages to the named target queue (stream queue).

Returns a JSON serialized list of source queue name strings.

If no items are found, an empty list will be returned.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `queue_name` | string | yes | The name of the target queue for which the set of source queues should be found |

### get_alias_refs

Find alias queues on the specified queue manager which are configured to direct
messages to the named target queue.

Returns a JSON serialized list of alias queue name strings.

If no items are found, an empty list will be returned.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `queue_name` | string | yes | The name of the target queue for which the set of alias queues should be found |

### get_backout_refs

Find queues on the specified queue manager which are configured to use the specified
queue as a backout requeue.

Returns a JSON serialized list of queue names, which use the specified queue
as a backout requeue.

If no items are found, an empty list will be returned.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `queue_name` | string | yes | The name of the target queue for which the set of queues should be found, which use it as backout requeue |

### get_subs_refs

Find subscriptions on the specified queue manager which are configured to use the specified
queue as a destination for messages published to those subscriptions.

Returns a JSON serialized list of subscription names, which use the specified queue
as a destination.

If no items are found, an empty list will be returned.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `queue_name` | string | yes | The name of a queue for which a set of subscriptions should be found, which use the queue as destination for published messages |

## Dead-letter queue

### get_dlq_stats

Retrieves statistics for a dead letter queue (DLQ) of the specified queue manager.

The statistics includes: most common destinations of message, most common putting
applications and most common dead lettering reasons.

The DLQ statistics is returned as JSON serialized dictionary. It contains these
fields/keys:
dlq_name - the name of the dead letter queue;
msg_count - number of messages checked;
bad_count - number of bad messages detected (messages which do not belong to dead letter queue or are malformed);
dest_qmgr - dictionary, which contains message count for a destination queue manager and
            a dictionary with message count per each queue in it;
put_apps - dictionary, which contains putting application names and their message count;
reasons - dictionary, which contains dead lettering reasons and their message count.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager to check dead letter queue of |
| `queue_name` | string/null | no | Optional local queue name to check as DLQ Default: `null`. |

## Transmission queues

### get_xmitq_targets

Inspects the specified transmit queue and provides summary of target remote
queue managers and queues, and the number of messages targeting them.

The result of inspection is returned as JSON serialized dictionary. It contains these
fields/keys:
msg_count - number of messages checked;
bad_count - number of bad messages detected (messages which do not belong to transmit queue or are malformed);
dest_qmgr - dictionary, which contains message count for a destination queue manager and
            a dictionary with message count per each queue in it.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns the transmit queue |
| `queue_name` | string | yes | The transmit queue name to check for destinations of messages |

## Channels

### get_channel_error_log

Retrieve a list of last records/messages from queue manager error log related to
the specified channel.

The records in the list come in the reverse chronological order - the most
recent error records comes first.

The list is returned as JSON serialized list of error records.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager to check error log for |
| `channel_name` | string | yes | The channel name to check error messages for |

### get_channels_for_xmitq

Retrieve the list of channel names that use a given transmission queue.

Intended Use:
    Use this tool to identify which channel(s) are configured to use
    the specified transmission queue (via their XMITQ attribute).

Returns JSON serialised dict: Structured result containing:
    - On success: List of channel names under 'result' key, e.g.
      {"result": ["CHANNEL1", "CHANNEL2", ...]}
    - On error: {"error": "error message", "rc": error_code}

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The queue manager to query |
| `queue_name` | string | yes | The transmission queue name |

### get_channel_attrs

Retrieve the attributes of a specific channel on the given IBM MQ Queue Manager.

The channel attributes are returned as JSON serialized list of dictionaries
containing attribute name-value pairs.

Note special handling for the CLUSTER attribute which is returned as a list
to accommodate multiple clusters - if the CLUSNL attribute was present, this
is automatically dereferenced to populate the CLUSTER list returned.

If attributes of all channels are required, the channel name parameter should be set to *.

Description of some of the available attributes:
AFFINITY - channel affinity attribute;
ALTDATE - date on which the definition was last altered;
ALTTIME - time at which the definition was last altered;
AMQPKA - keep alive time for an AMQP channel in milliseconds;
BATCHHB - batch heartbeating value being used;
BATCHINT - minimum batch duration;
BATCHLIM - batch data limit, limit of the amount of data that can be sent through a channel;
BATCHSZ - batch size;
CERTLABL - certificate labels;
CHANNEL - channel name;
CHLTYPE - channel type;
CLNTWGHT - client channel weighting;
CLUSTER - name of the cluster to which the channel belongs;
CLUSNL - name of the namelist that specifies the list of clusters to which the channel belongs;
CLWLPRTY - priority of the channel for the purposes of cluster workload distribution;
CLWLRANK - rank of the channel for the purposes of cluster workload distribution;
CLWLWGHT - weighting of the channel for the purposes of cluster workload distribution;
COMPHDR - list of header data compression techniques supported by the channel;
COMPMSG - list of message data compression techniques supported by the channel;
CONNAME - connection name;
CONVERT - whether sender should convert application message data;
DEFCDISP - the default channel disposition of the channels for which information is to be returned;
DESCR - description;
DISCINT - disconnection interval;
HBINT - heartbeat interval;
KAINT - KeepAlive timing for the channel;
LOCLADDR - local communications address for the channel;
LONGRTY - long retry count;
LONGTMR - long retry timer;
MAXINST - maximum number of instances of a server-connection channel that are permitted to run simultaneously;
MAXINSTC - maximum number of instances of a server-connection channel, started from a single client, that are permitted to run simultaneously;
MAXMSGL - maximum message length for channel;
MCANAME - message channel agent name;
MCATYPE - whether message channel agent runs as a separate process or a separate thread;
MCAUSER - message channel agent user identifier;
MODENAME - LU 6.2 mode name;
MONCHL - online monitoring data collection;
MRDATA - channel message-retry exit user data;
MREXIT - channel message-retry exit name;
MRRTY - channel message-retry count;
MRTMR - channel message-retry time;
MSGDATA - channel message exit user data;
MSGEXIT - channel message exit names;
NETPRTY - the priority for the network connection;
NPMSPEED - nonpersistent message speed;
PASSWORD - password for initiating LU 6.2 session;
PORT - port number used to connect an AMQP channel;
PROPCTL - message property control, specifies what happens to properties of messages when the message is about to be sent to a V6 or prior queue manager;
PUTAUT - put authority;
QMNAME - queue manager name;
RESETSEQ - pending reset sequence number from an outstanding request;
RCVDATA - channel receive exit user data;
RCVEXIT - channel receive exit names;
SCYDATA - channel security exit user data;
SCYEXIT - channel security exit names;
SENDDATA - channel send exit user data;
SENDEXIT - channel send exit names;
SEQWRAP - sequence number wrap value;
SHARECNV - sharing conversations value;
SHORTRTY - the maximum number of times that the channel is to try allocating a session to its partner;
SHORTTMR - short retry timer;
SSLCAUTH - whether TLS client authentication is required;
SSLCIPH - cipher specification for the TLS connection;
SSLPEER - Distinguished Name from the certificate of the peer queue manager or client at the other end of the channel;
STATCHL - statistics data collection;
TPNAME - LU 6.2 transaction program name;
TPROOT - topic root for an AMQP channel;
TRPTYPE - transport type;
USECLTID - the client ID should be used for authorization checks for an AMQP channel, instead of the MCAUSER attribute value;
USEDLQ - whether the dead-letter queue is used when messages cannot be delivered by channels;
USERID - user identifier for initiating LU 6.2 session;
XMITQ - transmission queue name.

Optionally, a filter by exactly one attribute can be specified when
specifying * for channel name. The format of the filter is:
<ATTRIBUTE NAME> <OPERATOR> <VALUE>

ATTRIBUTE NAME must be exactly one of:
BATCHLIM;
BATCHSZ;
CLUSTER (only valid for channel types CLUSTERRECEIVER and CLUSTERSENDER);
LONGRTY;
LONGTMR (seconds);
MRRTY;
MRTMR (milliseconds);
SHARECNV;
SHORTRTY;
SHORTTMR (seconds);
USEDLQ (YES | NO);
XMITQ.

OPERATOR must be exactly one of:
LT: less;
EQ: equal;
GT: greater;
GE: greater or equal;
NE: not equal;
LE: less or equal.

Optionally, a channel type can be specified when using * for channel name.
Its value can be set to one of these: SENDER, RECEIVER, SERVER, REQUESTER,
CLIENTCONN, SERVERCONN, CLUSTERRECEIVER, CLUSTERSENDER, MQTT, AMQP.

To optimise queries, an optional list of attributes to inquire can be set. This specifies
the list of channel attributes to retrieve, instead of retrieving all of the
available attributes. When names of required attributes are known, it is more efficient
to specify those. If the list is not specified, then all channel attributes are retrieved.

If no items are found, or a filter is supplied and no items match the filter,
an empty list will be returned.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `channel_name` | string | yes | The specific channel for which attributes are wanted or * to get attributes of all channels |
| `attrs` | array/null | no | Optional list of attributes to retrieve for the specified channel Default: `null`. |
| `filter` | string/null | no | Optional filter to apply when getting attributes of all channels Default: `null`. |
| `channel_type` | string/null | no | Optional parameter specifying channel type when getting attributes of all channels Default: `null`. |

### get_channel_status

Retrieve the current runtime status of a specific channel on a given IBM MQ queue manager.

Status includes negotiated values for various aspects of channel communication and high level 'state' (running, inactive, stopped, etc)
Status includes only limited performance information and no data about message rates/throughput/performance which would require
history gathered over an interval of time.

The channel status information is returned as JSON serialized list of dictionaries
containing attribute name-value pairs.

If status of all channels is required, the channel name parameter should be set to *.

Description of some of the available status attributes:
AMQPKA - keep alive time for an AMQP channel in milliseconds;
BATCHES - number of completed batches during this session (since the channel was started);
BATCHSZ - batch size being used for this session;
BUFSRCVD - number of transmission buffers received;
BUFSSENT - number of transmission buffers sent;
BYTSRCVD - number of bytes received during this session (since the channel was started);
BYTSSENT - number of bytes sent during this session (since the channel was started);
CHANNEL - channel name;
CHLTYPE - channel type;
CHSTADA - date when this channel was started;
CHSTATI - time when this channel was started;
COMPHDR - technique used to compress the header data sent by the channel, two values returned:
    * default header data compression value negotiated for this channel;
    * header data compression value used for the last transmission segment that was eligible for compression;
COMPMSG - technique used to compress the message data sent by the channel, two values returned:
    * default message data compression value negotiated for this channel;
    * message data compression value used for the last message sent;
COMPRATE - compression rate achieved displayed to the nearest percentage (a rate of 25 indicates messages are being compressed 
           to 75 percent of their original length), two values returned:
    * based on recent activity over a short period;
    * based on activity over a longer period;
COMPTIME - mount of time for each message, displayed in microseconds, spent on compression or decompression, two values returned:
    * based on recent activity over a short period;
    * based on activity over a longer period;
CURLUWID - logical unit of work identifier associated with the current batch (sender or receiver channels);
CURMSGS - number of messages that have been sent/recieved in the *current in-progress batch only* (sender/receiver channels);
          this is NOT the session total — use MSGS for the total since the channel started;
CURSEQNO - message sequence number of the last message sent (sender channels);
           message sequence number of the last message that was received (receiver channels);
CURSHCNV - for each instance of a server-connection channel, count of the number of conversations currently running over that channel instance;
EXITTIME - amount of time, displayed in microseconds, spent processing user exits per message, two values returned:
    * based on recent activity over a short period;
    * based on activity over a longer period;
HBINT - heartbeat interval being used for this session;
JOBNAME - name that identifies the IBM MQ process that is currently providing and hosting the channel;
KAINT - keepalive interval being used for this session (supported by z/OS only);
INDOUBT - whether the channel is currently in doubt;
LOCLADDR - local communications address for the channel;
LONGRTS - number of long retry wait start attempts left (sender or server channels);
LSTLUWID - logical unit of work identifier associated with the last committed batch of messages transferred;
LSTMSGDA - date when the last message was sent or MQI call was handled;
LSTMSGTI - time when the last message was sent or MQI call was handled;
LSTSEQNO - message sequence number of the last message in the last committed batch;
MAXMSGL - maximum message length being used for this session (supported for z/OS only);
MAXSHCNV - negotiated maximum of the number of conversations that can run over that channel instance (server-connection channels);
MCASTAT - whether the Message Channel Agent is currently running;
MCAUSER - user ID used by the MCA;
MONCHL - current level of monitoring data collection for the channel;
MSGS - number of messages sent or received (or number of MQI calls handled) during this session;
NETTIME - amount of time, displayed in microseconds, to send a request to the remote end of the channel and receive a response, two values returned:
    * based on recent activity over a short period;
    * based on activity over a longer period;
NPMSPEED - nonpersistent message handling technique being used for this session;
PORT - port number used to connect an AMQP channel;
RAPPLTAG - remote partner application name;
RPRODUCT - remote partner product identifier;
RQMNAME - queue manager name, or queue sharing group name, of the remote system;
RVERSION - remote partner version;
SECPROT - security protocol currently in use;
SHORTRTS - number of short retry wait start attempts left (sender or server channels);
SSLCERTI - full Distinguished Name of the issuer of the remote certificate;
SSLCERTU - local user ID associated with the remote certificate (supported for z/OS only);
SSLCIPH - CipherSpec being used by the connection;
SSLKEYDA - date on which the previous successful TLS secret key reset was issued;
SSLKEYTI - time at which the previous successful TLS secret key reset was issued;
SSLPEER - Distinguished Name of the peer queue manager or client at the other end of the channel;
SSLQS - quantum safe algorithm that was used to secure this communication;
SSLRKEYS - number of successful TLS key resets;
STATUS - current status of the channel;
STOPREQ - whether a user stop request is outstanding;
STATCHL - current level of statistics data collection for the channel (supported for z/OS only);
SUBSTATE - action being performed by the channel when this command is issued;
TPROOT - topic root for an AMQP channel;
XBATCHSZ - size of the batches transmitted over the channel, two values returned:
    * based on recent activity over a short period;
    * based on activity over a longer period;
USECLTID - client ID should be used for authorization checks for an AMQP channel, instead of the MCAUSER attribute value;
XQMSGSA - number of messages queued on the transmission queue available to the channel for MQGETs;
XQTIME - time, in microseconds, that messages remained on the transmission queue before being retrieved.

Optionally, a filter by exactly one attribute can be specified when
specifying * for channel name. The format of the filter is:
<ATTRIBUTE NAME> <OPERATOR> <VALUE>

ATTRIBUTE NAME must be exactly one of:
BATCHSZ;
BATCHES;
INDOUBT (YES | NO);
STATUS (BINDING | STARTING | RUNNING | STOPPING | RETRYING | STOPPED | REQUESTING | PAUSED | DISCONNECTED | INITIALIZING | SWITCHING).

OPERATOR must be exactly one of:
LT: less;
EQ: equal;
GT: greater;
GE: greater or equal;
NE: not equal;
LE: less or equal.

To optimise queries, an optional list of status attributes to inquire can be set. This specifies
the list of channel status attributes to retrieve, instead of retrieving all of the
available attributes. When names of required status attributes are known, it is more efficient
to specify those. If the list is not specified, then all channel status attributes are retrieved.

If no items are found, or a filter is supplied and no items match the filter,
an empty list will be returned.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this queue |
| `channel_name` | string | yes | The specific channel for which attributes are wanted or * to get attributes of all channels |
| `attrs` | array/null | no | Optional list of status attributes to retrieve for the specified channel Default: `null`. |
| `filter` | string/null | no | Optional filter to apply when getting status of all channels Default: `null`. |

## Listeners

### get_listener_attrs

Retrieve the attributes of a specific listener on the given IBM MQ Queue Manager.

The listener attributes are returned as JSON serialized list of dictionaries
containing attribute name-value pairs.

If attributes of all listeners are required, the listener name parameter should be set to *.

Description of some of the available attributes:
ALTDATE - date on which the definition was last altered;
ALTTIME - time at which the definition was last altered;
BACKLOG - number of concurrent connection requests that the listener supports;
CONTROL - how the listener is to be started and stopped;
DESCR - descriptive comment;
IPADDR - listener's IP address;
LISTENER - listener name;
PORT - port number for TCP/IP.

To optimise queries, an optional list of attributes to inquire can be set. This specifies
the list of listener attributes to retrieve, instead of retrieving all of the
available attributes. When names of required attributes are known, it is more efficient
to specify those. If the list is not specified, then all listener attributes are retrieved.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this listener |
| `listener_name` | string | yes | The specific listener for which attributes are wanted or * to get attributes of all listeners |
| `attrs` | array/null | no | Optional list of attributes to retrieve for the specified listener Default: `null`. |

### get_listener_status

Retrieve the current runtime status of a specific local listener on a given IBM MQ Queue manager.

The status of a listener is only available if the listener is currently running. It
includes its start date/time, number of supported concurrent connections (BACKLOG) and
other runtime status information.

The listener status information is returned as JSON serialized list of dictionaries
containing attribute name-value pairs, including listener depth, open handles, and other operational metrics.

If status of all listeners is required, the listener name parameter should be set to *.

Description of some of the available status attributes:
BACKLOG - number of concurrent connection requests that the listener supports;
CONTROL - how the listener is to be started and stopped;
DESCR - descriptive comment;
IPADDR - listener's IP address;
LISTENER - listener name;
PID - operating system process identifier associated with the listener;
PORT - port number for TCP/IP;
STARTDA - date on which the listener was started;
STARTTI - time at which the listener was started;
STATUS - current status of the listener;
TRPTYPE - transport type.

To optimise queries, an optional list of status attributes to inquire can be set. This specifies
the list of listener status attributes to retrieve, instead of retrieving all of the
available attributes. When names of required status attributes are known, it is more efficient
to specify those. If the list is not specified, then all listener status attributes are retrieved.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this listener |
| `listener_name` | string | yes | The specific listener for which status is wanted or * to get status of all listeners |
| `attrs` | array/null | no | Optional list of status attributes to retrieve for the specified listener Default: `null`. |

## Applications and connections

### get_conn_info

Retrieve information about application connections to the given IBM MQ Queue Manager.

The connection information is returned as JSON serialized list of dictionaries
containing attribute name-value pairs including application tag, channel name,
connection name, user ID, process ID, and unit of work details.

If information about all connections is required, the connection_id parameter should be set to *.

Description of some of the available attributes:
APPLDESC - description of the application connected to the queue manager;
APPLTAG - tag/name of the application connected to the queue manager;
APPLTYPE - type of the application that is connected to the queue manager (most common types are SYSTEM and USER);
ASTATE - state of asynchronous consumption on this connection handle;
CHANNEL - name of the channel that owns the connection (always empty for local binding application, always set for client binding application);
CLIENTID - client ID of the client that is using the connection;
CONNID - id associated with this connection;
CONNAME - connection name associated with the channel that owns the connection;
CONNOPTS - connect options currently in force for this application connection;
CONNTAG - tag associated with this connection;
PID - process identifier of the application that is connected to the queue manager;
QMURID - queue manager unit of recovery identifier;
TID - thread identifier within the application process that has opened the specified queue;
UOWLOG - file name of the extent to which the transaction associated with this connection first wrote;
UOWLOGDA - date that the transaction associated with the current connection first wrote to the log;
UOWLOGTI - time that the transaction associated with the current connection first wrote to the log;
UOWSTATE - state of the unit of work;
UOWSTDA - date that the transaction associated with the current connection was started;
UOWSTTI - time that the transaction associated with the current connection was started;
URTYPE - type of unit of recovery as seen by the queue manager;
USERID - user identifier associated with the connection.

Optionally, a filter by exactly one attribute can be specified when
specifying * for connection ID. The format of the filter is:
<ATTRIBUTE NAME> <OPERATOR> <VALUE>

ATTRIBUTE NAME for filter must be exactly one of (and expected filter VALUE):
APPLTAG;
APPLTYPE (USER | SYSTEM);
CHANNEL;
USERID.

OPERATOR must be exactly one of:
EQ: equal;
NE: not equal.

To get a list of local binding applications, use this filter: CHANNEL EQ ''
To get a list of client binding applications, use this filter: CHANNEL NE ''

To optimise queries, an optional list of attributes to inquire can be set. This specifies
the list of connection attributes to retrieve, instead of retrieving all of the
available attributes. When names of required attributes are known, it is more efficient
to specify those. If the list is not specified, then all connection attributes are retrieved.

If no items are found, or a filter is supplied and no items match the filter,
an empty list will be returned.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager to query for connection information |
| `connection_id` | string | no | The specific connection ID to query or * to get information about all connections Default: `"*"`. |
| `attrs` | array/null | no | Optional list of attributes to retrieve for the specified connection Default: `null`. |
| `filter` | string/null | no | Optional filter to apply when getting attributes of all connections. Default: `null`. |

### get_queue_handles

Retrieve information about queue handles (open instances) for queues on the given IBM MQ Queue Manager.

This shows which applications currently have queues open, including details about the application,
connection, and the type of access (input, output, browse, etc.).

The queue handle information is returned as JSON serialized list of dictionaries
containing attribute name-value pairs including queue name, application name, connection details,
open date/time, and access type (input/output/browse/set/inquire).

If information about all queue handles is required, the queue_name parameter should be set to *.

Description of some of the available attributes:
APPLDESC - description of the application connected to the queue manager;
APPLTAG - tag of the application connected to the queue manager;
APPLTYPE - type of the application that is connected to the queue manager;
ASTATE - state of the asynchronous consumer on this queue;
BROWSE - whether the handle is providing browse access to the queue;
CHANNEL - name of the channel that owns the handle;
CONNAME - connection name associated with the channel that owns the handle;
HSTATE - whether an API call is in progress;
INPUT - whether the handle is providing input access to the queue;
INQUIRE - whether the handle currently provides inquire access to the queue;
OUTPUT - whether the handle is providing output access to the queue;
PID - process identifier of the application that has opened the specified queue;
QUEUE - queue name;
QSGDISP - disposition of the queue (supported by z/OS only);
SET - whether the handle is providing set access to the queue;
TID - thread identifier within the application process that has opened the specified queue;
URTYPE - type of unit of recovery as seen by the queue manager;
USERID - user identifier associated with the handle.

To optimise queries, an optional list of attributes to inquire can be set. This specifies
the list of queue handle attributes to retrieve, instead of retrieving all of the
available attributes. When names of required attributes are known, it is more efficient
to specify those. If the list is not specified, then all queue handle attributes are retrieved.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager to query for queue handle information |
| `queue_name` | string | no | The specific queue name to query or * to get handle information for all queues Default: `"*"`. |
| `attrs` | array/null | no | Optional list of queue handle attributes to retrieve for the specified queue Default: `null`. |

### get_appl_status

Retrieve application status information from the given IBM MQ Queue Manager.

The application name can be a specific name or a wildcard (e.g. * for all applications).

The level parameter controls what level of detail is returned:
APPL  - Summary per unique application name across the queue manager and any uniform cluster (default).
QMGR  - Per queue manager breakdown for each application in the cluster.
LOCAL - Per application instance connected to the local queue manager.

Results are returned as a JSON serialised list of dictionaries.

Attributes returned for level APPL:
APPLNAME - Application name;
CLUSTER  - Uniform cluster name (blank if not in a cluster);
BALANCED - Whether the application is balanced across the cluster: YES, NO, NOTAPPLIC, UNKNOWN;
COUNT    - Total number of application instances;
MOVCOUNT - Total number of movable application instances.

Attributes returned for level QMGR:
APPLNAME  - Application name;
QMNAME    - Queue manager name;
QMID      - Queue manager identifier;
ACTIVE    - Whether the queue manager is active in the cluster: YES, NO;
BALSTATE  - Balance state on this queue manager: HIGH, OK, LOW, NOTAPPLIC, UNKNOWN;
COUNT     - Number of application instances on this queue manager;
MOVCOUNT  - Number of movable application instances on this queue manager;
LMSGDATE  - Date the local queue manager last received status from this queue manager;
LMSGTIME  - Time the local queue manager last received status from this queue manager.

Attributes returned for level LOCAL:
APPLNAME  - Application name;
BALTYPE   - Balancing type in effect: MQBNO_BALTYPE_SIMPLE, MQBNO_BALTYPE_REQREP, MQBNO_BALTYPE_RAMANAGED;
BALOPTS   - Balancing options in effect: MQBNO_OPTIONS_NONE, MQBNO_OPTIONS_IGNORE_TRANS;
BALTMOUT  - Balancing timeout: NEVER, IMMEDIATE, or a value in seconds;
CONNS     - Number of connections this application instance has;
CONNTAG   - Connection tag of this application instance;
IMMCOUNT  - Number of times this instance was asked to reconnect but stayed connected;
IMMDATE   - Date after which the instance is eligible to move again (blank if movable);
IMMTIME   - Time after which the instance is eligible to move again (blank if movable);
IMMREASN  - Reason the instance is immovable: NONE, NOTCLIENT, NOTRECONN, MOVING, APPNAMECHG, INTRANS, REPLY, NOREDIRECT;
MOVABLE   - Whether this instance is movable: YES, NO.

Optionally, a filter by exactly one attribute can be specified when
specifying * for application name. The format of the filter is:
<ATTRIBUTE NAME> <OPERATOR> <VALUE>

Valid values for ATTRIBUTE NAME depend on the level:
APPL:  CLUSTER, BALANCED, COUNT, MOVCOUNT
QMGR:  QMNAME, QMID, ACTIVE, BALSTATE, COUNT, MOVCOUNT, LMSGDATE, LMSGTIME
LOCAL: CONNTAG, IMMDATE, IMMTIME, BALTYPE, BALOPTS, BALTMOUT, CONNS, IMMCOUNT, IMMREASN, MOVABLE

OPERATOR must be one of: LT, GT, EQ, NE, LE, GE.

To optimise queries, an optional list of attributes to inquire can be set. This specifies
the list of application status attributes to retrieve, instead of retrieving all of the
available attributes. When names of required attributes are known, it is more efficient
to specify those. If the list is not specified, then all attributes for the given level are retrieved.

If no matching applications are found, an empty list is returned.
If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of the queue manager to query for application status |
| `appl_name` | string | yes | The application name to query, or * to get status for all applications |
| `level` | string | no | The level of status detail to retrieve: APPL for a summary per application name, QMGR for a per-queue-manager breakdown, or LOCAL for per-instance detail on the local queue manager Default: `"APPL"`. Values: `APPL`, `QMGR`, `LOCAL`. |
| `attrs` | array/null | no | Optional list of attributes to retrieve for the given level Default: `null`. |
| `filter` | string/null | no | Optional filter to apply when getting status of all applications, format: <ATTRIBUTE> <OPERATOR> <VALUE> Default: `null`. |

## Clusters

### get_clus_xmit_targets

Analyze cluster transmission queue targets to identify message patterns.

Returns the top 3 most common cluster channel targets from the first up to 1000 messages,
with their message counts and statistics about non-reallocatable messages and missing XQH headers.

The results are returned as a JSON serialized list of dictionaries containing:
- CHANNEL_NAME: The cluster channel name
- COUNT: Number of messages with this channel target
- NON_REALLOC_COUNT: Count of messages that cannot be reallocated (null first byte in accounting token)
- MISSING_XQH_COUNT: Count of messages that do NOT have MQFMT_XMIT_Q_HEADER format

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager to connect to |
| `queue_name` | string | yes | The name of cluster transmission queue to analyze |

### get_cluster_qmgr_attrs

Retrieve all attributes of a specific cluster queue manager,
similar to runmqsc DISPLAY CLUSQMGR command.

The cluster queue manager attributes are returned as JSON serialized list of dictionaries
containing attribute name-value pairs.

Key result fields and how to interpret them:
QMNAME - the name of the queue manager;
CLUSTER - the cluster this queue manager belongs to;
QMTYPE - the repository role: REPOSITORY means it is a full repository queue manager; NORMAL means it is a partial repository queue manager;
SUSPEND - YES if the queue manager is suspended from the cluster, NO otherwise;

If attributes of all cluster queue managers are required, the cluster queue manager name parameter should be set to *.

A filter by exactly one attribute can optionally be supplied. The filter is applied whether the cluster queue manager name is * or a specific name.
A CLUSTER filter restricts results to the specified cluster. The format of the filter is:
<ATTRIBUTE NAME> <OPERATOR> <VALUE>
Do not combine multiple conditions with AND or OR, as this is not supported.
If no items are found, or a filter is supplied and no items match the filter, an empty list will be returned.

ATTRIBUTE NAME must be exactly one of:
CHANNEL - the channel name associated with the cluster queue manager;
CLUSTER - the cluster name; use this to restrict results to a named cluster;
QMID - the queue manager unique identifier (this is NOT the queue manager name);
QMTYPE - REPOSITORY if it's a full repository and NORMAL if it is a partial repository;

OPERATOR must be one of: EQ (equals), NE (not equals), LT (less than), GT (greater than), LE (less than or equal), GE (greater than or equal), LK (like - for pattern matching with * and ?), NL (not like), CT (contains), EX (excludes).

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager to connect to for inquiry |
| `clus_qmgr_name` | string | yes | The specific cluster queue manager for which attributes are wanted or * to get attributes of all cluster queue managers |
| `filter` | string/null | no | Optional filter to apply Default: `null`. |

## Publish/subscribe

### get_subscription_attrs

Retrieve the attributes of a specific subscription on the given IBM MQ Queue Manager.

The subscription attributes are returned as JSON serialized list of dictionaries
containing attribute name-value pairs.

Description of some of the available attributes:
CRDATE - creation date of the subscription;
CRTIME - creation time of the subscription;
DEST - destination queue of the subscription;
DESTQMGR - destination queue manager for messages published to this subscription;
DURABLE - if YES, the subscription persists even when the creating application is no longer running or has been disconnected; if NO - the subscription is removed when the application that created it, is closed or disconnected;
EXPIRY - time to expiry, in tenths of a second, from the creation date and time; or UNLIMITED, if there is no expiry time;
SUB - subscription name;
SUBLEVEL - level within the subscription hierarchy at which this subscription is made;
SUBSCOPE - whether this subscription is forwarded to other queue managers;
SUBTYPE - how the subscription was created;
SUBUSER - user ID that is used for security checks that are performed to ensure that publications can be put to the destination queue associated with the subscription;
TOPICOBJ - name of a topic object used by this subscription;
TOPICSTR - a topic string, that can contain wildcard characters to match a set of topic strings, for the subscription.

If attributes of all subscriptions are required, the subscription name parameter should be set to *.

To optimise queries, an optional list of attributes to inquire can be set. This specifies
the list of subscription attributes to retrieve, instead of retrieving all of the
available attributes. When names of required attributes are known, it is more efficient
to specify those. If the list is not specified, then all subscription attributes are retrieved.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this subscription |
| `subscription_name` | string | yes | The specific subscription name for which attributes are wanted or * to get attributes of all subscriptions |
| `attrs` | array/null | no | Optional list of attributes to retrieve for the specified subscription Default: `null`. |

### get_subscription_status

Retrieve the current runtime status of a specific subscription on the given IBM MQ Queue Manager.

The subscription status information is returned as JSON serialized list of dictionaries
containing attribute name-value pairs.

If status of all subscriptions is required, the subscription name parameter should be set to *.

Description of some of the available status attributes:
DURABLE - if YES, the subscription is not deleted when the creating application closes its subscription handle; if NO, the subscription is removed when the application that created it is closed or disconnected;
LMSGDATE - date on which a message was last published to the destination specified by this subscription;
LMSGTIME - time on which a message was last published to the destination specified by this subscription;
RESMDATE - date of the most recent subscribe call that connected to the subscription;
RESMTIME - time of the most recent subscribe call that connected to the subscription;
NUMMSGS - number of messages put to the destination specified by this subscription;
SUB - subscription name;
SUBTYPE - how the subscription was created;
SUBUSER - owing user ID of the subscription;
TOPICSTR - fully resolved topic string of the subscription.

To optimise queries, an optional list of attributes to inquire can be set. This specifies
the list of subscription status attributes to retrieve, instead of retrieving all of the
available attributes. When names of required attributes are known, it is more efficient
to specify those. If the list is not specified, then all subscription status attributes are retrieved.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this subscription |
| `subscription_name` | string | yes | The specific subscription name for which status is wanted or * to get status of all subscriptions |
| `attrs` | array/null | no | Optional list of status attributes to retrieve for the specified subscription Default: `null`. |

### get_topic_attrs

Retrieve the attributes of a specific topic on the given IBM MQ Queue Manager.

The topic attributes are returned as JSON serialized list of dictionaries
containing attribute name-value pairs.

If attributes of all topics are required, the topic name parameter should be set to *.

Description of some of the available attributes:
CLUSTER - the name of the cluster that the topic is in;
DESCR - descriptive information about the object;
DURSUB - whether applications are permitted to make durable subscriptions on this topic;
MCAST - whether multicast is allowable in the topic tree;
PUB - whether the topic is enabled for publication;
PUBSCOPE - whether this queue manager propagates publications to queue managers as part of a hierarchy or as part of a publish/subscribe cluster;
SUB - whether the topic is enabled for subscription;
SUBSCOPE - whether this queue manager propagates subscriptions to queue managers as part of a hierarchy or as part of a publish/subscribe cluster;
TOPIC - topic name;
TOPICSTR - topic string represented by this topic object definition;
TYPE - whether this object is a local topic or cluster topic;
USEDLQ - whether the dead-letter queue is used when publication messages cannot be delivered to their correct subscriber queue.

To optimise queries, an optional list of attributes to inquire can be set. This specifies
the list of topic attributes to retrieve, instead of retrieving all of the
available attributes. When names of required attributes are known, it is more efficient
to specify those. If the list is not specified, then all topic attributes are retrieved.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this topic |
| `topic_name` | string | yes | The specific topic name for which attributes are wanted or * to get attributes of all topic |
| `attrs` | array/null | no | Optional list of attributes to retrieve for the specified topic Default: `null`. |

### get_topic_status

Retrieve the current runtime status of a specific topic on the given IBM MQ Queue Manager.

The topic status information is returned as JSON serialized list of dictionaries
containing attribute name-value pairs.

To get the status of a topic, its topic string must be provided, not the topic name.
If status of all topics is required, the topic string parameter should be set to "#".

Description of some of the available status attributes:
CLUSTER - the name of the cluster that the topic is in;
DEFPRTY - resolved default priority of messages published to the topic;
DURSUB - whether applications are permitted to make durable subscriptions on this topic;
MCAST - whether multicast is allowable in the topic tree;
PUB - whether the topic is enabled for publication;
PUBCOUNT - number of handles that are open for publish on this topic node;
PUBSCOPE - whether this queue manager propagates publications to queue managers as part of a hierarchy or as part of a publish/subscribe cluster;
SUB - whether the topic is enabled for subscription;
SUBCOUNT - number of subscribers to this topic node, including durable subscribers that are not currently connected;
SUBSCOPE - whether this queue manager propagates subscriptions to queue managers as part of a hierarchy or as part of a publish/subscribe cluster;
TOPICSTR - topic string represented by this topic object definition;
USEDLQ - whether the dead-letter queue is used when publication messages cannot be delivered to their correct subscriber queue.

To optimise queries, an optional list of attributes to inquire can be set. This specifies
the list of topic status attributes to retrieve, instead of retrieving all of the
available attributes. When names of required attributes are known, it is more efficient
to specify those. If the list is not specified, then all topic status attributes are retrieved.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this topic |
| `topic_string` | string | yes | The specific topic string for which status is wanted |
| `attrs` | array/null | no | Optional list of status attributes to retrieve for the specified topic Default: `null`. |

## Namelists

### get_namelist

Retrieve attributes of a specific name list on the given IBM MQ Queue Manager.

The name list attributes are returned as JSON serialized list of dictionaries
containing attribute name-value pairs.

If attributes of all name lists are required, the name list parameter should be set to *.

If the query fails, returns an error message explaining the cause of the error.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `qmgr_name` | string | yes | The name of queue manager which owns this listener |
| `name_list` | string | yes | The specific name list for which attributes are wanted or * to get attributes of all name lists |
