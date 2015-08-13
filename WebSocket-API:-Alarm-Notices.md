The `alarms` resource type within the [[ WebSocket API ]] allows subscribing to alarm updates.

We recommend using the LGPL Java WebSocket client distributed as part of the yamcs-api jar, but if that is not an option, this is the protocol:

### Subscribe to Alarm Notices
Within the websocket request envelope use these values:
* request-type `alarms`
* request `subscribe`

This will make your web socket connection receive updates of the type `ProtoDataType.ALARM_NOTICE`.

By default you will also get the active set of alarms -- if any. We will make this configurable in the future. These are of the type `ProtoDataType.ALARM`.

Here's example output in JSON (with Protobuf, there's an applicable getter in the `WebSocketSubscriptionData`). Notice how
we are first getting an `ALARM` that triggered somewhere before we connected, and only then two further updates on that alarm of type `ALARM_NOTICE` (because the parameter value was updated).

```json
[1,2,3]
[1,4,0,{"dt":"ALARM","data":{"id":3,"triggerValue":{"id":{"name":"/YSS/SIMULATOR/O2TankTemp"},"rawValue":{"type":2,"uint32Value":227},"engValue":{"type":2,"uint32Value":227},"acquisitionTime":1439373663551,"generationTime":1439373646546,"acquisitionStatus":0,"processingStatus":true,"monitoringResult":17,"acquisitionTimeUTC":"2015-08-12T10:00:27.551","generationTimeUTC":"2015-08-12T10:00:10.546","watchLow":400.0,"warningLow":300.0,"distressLow":200.0,"criticalLow":500.0,"expirationTime":1439373665051,"expirationTimeUTC":"2015-08-12T10:00:29.051"},"mostSevereValue":{"id":{"name":"/YSS/SIMULATOR/O2TankTemp"},"rawValue":{"type":2,"uint32Value":227},"engValue":{"type":2,"uint32Value":227},"acquisitionTime":1439373663551,"generationTime":1439373646546,"acquisitionStatus":0,"processingStatus":true,"monitoringResult":17,"acquisitionTimeUTC":"2015-08-12T10:00:27.551","generationTimeUTC":"2015-08-12T10:00:10.546","watchLow":400.0,"warningLow":300.0,"distressLow":200.0,"criticalLow":500.0,"expirationTime":1439373665051,"expirationTimeUTC":"2015-08-12T10:00:29.051"},"currentValue":{"id":{"name":"/YSS/SIMULATOR/O2TankTemp"},"rawValue":{"type":2,"uint32Value":222},"engValue":{"type":2,"uint32Value":222},"acquisitionTime":1439374094166,"generationTime":1439374077164,"acquisitionStatus":0,"processingStatus":true,"monitoringResult":17,"acquisitionTimeUTC":"2015-08-12T10:07:38.166","generationTimeUTC":"2015-08-12T10:07:21.164","watchLow":400.0,"warningLow":300.0,"distressLow":200.0,"criticalLow":500.0,"expirationTime":1439374095666,"expirationTimeUTC":"2015-08-12T10:07:39.666"}}}]
[1,4,1,{"dt":"ALARM_NOTICE","data":{"alarmId":3,"type":3,"triggerTime":1439373646546,"pval":{"id":{"name":"/YSS/SIMULATOR/O2TankTemp"},"rawValue":{"type":2,"uint32Value":227},"engValue":{"type":2,"uint32Value":227},"acquisitionTime":1439374100413,"generationTime":1439374083410,"acquisitionStatus":0,"processingStatus":true,"monitoringResult":17,"acquisitionTimeUTC":"2015-08-12T10:07:44.413","generationTimeUTC":"2015-08-12T10:07:27.410","watchLow":400.0,"warningLow":300.0,"distressLow":200.0,"criticalLow":500.0,"expirationTime":1439374101913,"expirationTimeUTC":"2015-08-12T10:07:45.913"}}}]
[1,4,2,{"dt":"ALARM_NOTICE","data":{"alarmId":3,"type":3,"triggerTime":1439373646546,"pval":{"id":{"name":"/YSS/SIMULATOR/O2TankTemp"},"rawValue":{"type":2,"uint32Value":247},"engValue":{"type":2,"uint32Value":247},"acquisitionTime":1439374106657,"generationTime":1439374089656,"acquisitionStatus":0,"processingStatus":true,"monitoringResult":17,"acquisitionTimeUTC":"2015-08-12T10:07:50.657","enerationTimeUTC":"2015-08-12T10:07:33.656","watchLow":400.0,"warningLow":300.0,"distressLow":200.0,"criticalLow":500.0,"expirationTime":1439374108157,"expirationTimeUTC":"2015-08-12T10:07:52.157"}}}]
```


### Unsubscribe
Within the websocket request envelope use these values:
* request-type `alarms`
* request `unsubscribe`

This will stop your websocket connection from getting further alarm updates.