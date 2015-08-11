The `alarms` resource type within the [[ WebSocket API ]] allows subscribing to alarm updates.

We recommend using the LGPL Java WebSocket client distributed as part of the yamcs-api jar, but if that is not an option, this is the protocol:

### Subscribe to Alarm Notices
Within the websocket request envelope use these values:
* request-type `alarms`
* request `subscribe`

This will make your web socket connection receive updates of the type `ProtoDataType.ALARM_NOTICE`:

Here's example output in JSON (with Protobuf, there's an applicable getter in the `WebSocketSubscriptionData`):

```json
[1,2,3]
[1,4,828,{"dt":"ALARM_NOTICE","data":{"type":3,"triggerTime":1439293309636,"pval":{"id":{"name":"/YSS/SIMULATOR/O2TankTemp"},"rawValue":{"type":2,"uint32Value":268},"engValue":{"type":2,"uint32Value":268},"acquisitionTime":1439298499789,"generationTime":1439298482785,"acquisitionStatus":0,"processingStatus":true,"monitoringResult":17,"acquisitionTimeUTC":"2015-08-11T13:07:43.789","generationTimeUTC":"2015-08-11T13:07:26.785","watchLow":400.0,"warningLow":300.0,"distressLow":200.0,"criticalLow":500.0,"expirationTime":1439298501289,"expirationTimeUTC":"2015-08-11T13:07:45.289"}}}]
[1,4,829,{"dt":"ALARM_NOTICE","data":{"type":3,"triggerTime":1439293309636,"pval":{"id":{"name":"/YSS/SIMULATOR/O2TankTemp"},"rawValue":{"type":2,"uint32Value":217},"engValue":{"type":2,"uint32Value":217},"acquisitionTime":1439298506023,"generationTime":1439298489019,"acquisitionStatus":0,"processingStatus":true,"monitoringResult":17,"acquisitionTimeUTC":"2015-08-11T13:07:50.023","generationTimeUTC":"2015-08-11T13:07:33.019","watchLow":400.0,"warningLow":300.0,"distressLow":200.0,"criticalLow":500.0,"expirationTime":1439298507523,"expirationTimeUTC":"2015-08-11T13:07:51.523"}}}]
```


### Unsubscribe
Within the websocket request envelope use these values:
* request-type `alarms`
* request `unsubscribe`

This will stop your websocket connection from getting further alarm updates.
