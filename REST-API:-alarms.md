### List Active Alarms
Returns a list of current active alarms. For each alarm you get full information on the value occurrence that initially triggered the alarm, the most severe value since it originally triggered, and the latest value at the time of your request.
```
curl -XGET http://localhost:8090/simulator/api/alarms?pretty
```
```json
{
  "alarms" : [ {
    "id" : 3,
    "triggerValue" : {
      "id" : {
        "name" : "/YSS/SIMULATOR/O2TankTemp"
      },
      "rawValue" : {
        "type" : 2,
        "uint32Value" : 227
      },
      "engValue" : {
        "type" : 2,
        "uint32Value" : 227
      },
      "acquisitionTime" : 1439443662309,
      "generationTime" : 1439443645281,
      "acquisitionStatus" : 0,
      "processingStatus" : true,
      "monitoringResult" : 17,
      "acquisitionTimeUTC" : "2015-08-13T05:27:06.309",
      "generationTimeUTC" : "2015-08-13T05:26:49.281",
      "watchLow" : 400.0,
      "warningLow" : 300.0,
      "distressLow" : 200.0,
      "criticalLow" : 500.0,
      "expirationTime" : 1439443663809,
      "expirationTimeUTC" : "2015-08-13T05:27:07.809"
    },
    "mostSevereValue" : {
      "id" : {
        "name" : "/YSS/SIMULATOR/O2TankTemp"
      },
      "rawValue" : {
        "type" : 2,
        "uint32Value" : 227
      },
      "engValue" : {
        "type" : 2,
        "uint32Value" : 227
      },
      "acquisitionTime" : 1439443662309,
      "generationTime" : 1439443645281,
      "acquisitionStatus" : 0,
      "processingStatus" : true,
      "monitoringResult" : 17,
      "acquisitionTimeUTC" : "2015-08-13T05:27:06.309",
      "generationTimeUTC" : "2015-08-13T05:26:49.281",
      "watchLow" : 400.0,
      "warningLow" : 300.0,
      "distressLow" : 200.0,
      "criticalLow" : 500.0,
      "expirationTime" : 1439443663809,
      "expirationTimeUTC" : "2015-08-13T05:27:07.809"
    },
    "currentValue" : {
      "id" : {
        "name" : "/YSS/SIMULATOR/O2TankTemp"
      },
      "rawValue" : {
        "type" : 2,
        "uint32Value" : 294
      },
      "engValue" : {
        "type" : 2,
        "uint32Value" : 294
      },
      "acquisitionTime" : 1439443699714,
      "generationTime" : 1439443682710,
      "acquisitionStatus" : 0,
      "processingStatus" : true,
      "monitoringResult" : 17,
      "acquisitionTimeUTC" : "2015-08-13T05:27:43.714",
      "generationTimeUTC" : "2015-08-13T05:27:26.710",
      "watchLow" : 400.0,
      "warningLow" : 300.0,
      "distressLow" : 200.0,
      "criticalLow" : 500.0,
      "expirationTime" : 1439443701214,
      "expirationTimeUTC" : "2015-08-13T05:27:45.214"
    },
    "violations" : 7
  } ]
}
```

When using Protobuf, the response can be deserialized as `Rest.GetAlarmsResponse`.

### Clear an alarm
```
curl -XDELETE 'http://localhost:8090/simulator/api/alarms/(alarmId)/my/qualified/parameter/name'
```

For example to clear the alarm above:
```
curl -XDELETE 'http://localhost:8090/simulator/api/alarms/3/YSS/SIMULATOR/O2TankTemp?pretty'
```

If you get an empty response, the clear was successful:
```json
{}
````

If the alarm could not be cleared, you get a message why that is. For instance:
```json
{
  "errorMessage" : "Parameter /YSS/SIMULATOR/O2TankTemp is not in state of alarm"
}
```

When using Protobuf the response can be deserialized as `Rest.ClearAlarmResponse`
