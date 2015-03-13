Yamcs provides a RESTful web service allowing remote tools to integrate with a growing set of internals.

All operations accept and deliver both JSON and Protobuf. The `.proto` files that define the contract of the REST endpoint are included in the yamcs source code. Using the `protoc` compiler, clients can easily generate serialization code for Java, Python or C++.

## Configuration

In `yamcs.yaml` define the exposed port. Traffic on this port is multiplexed with other web tools such as the web socket API and the web displays.
```yaml
    webPort: 8090
```

In `yamcs.(instance).yaml` activate the `YamcsWebService`.
```yaml
    services:
      [...]
      - org.yamcs.web.YamcsWebService
```

## API

All operations documented below assume the default _simulator_ instance. They also assume that the client is sending and asking JSON messages. However, the server is also capable of reading and writing binary data using Google Protocol Buffers. If -as a client- you are sending in the Protobuf wire format, change the HTTP `Content-Type` header to `application/octet-stream`. If you also want the server to respond with Protobuf messages, set the HTTP `Accept` header to `application/octet-stream`.

### List Parameters `/mdb/parameters`
Retrieve all parameter aliases under any namespace:
```
curl -XGET http://localhost:8090/simulator/api/mdb/parameters?pretty=true
```
```json
{
  "ids" : [ {
    "name": "SIMULATOR_ccsds-apid",
    "namespace": "MDB:OPS Name"
  }, {
    "name": "ccsds-apid",
    "namespace": "/SIMULATOR"
  } ]
}
```

Retrieve all parameter aliases for specific namespaces:
```
curl -XGET http://localhost:8090/simulator/api/mdb/parameters?pretty=true -d '{
  "namespaces": ["MDB:OPS Name"]
}''
```
```json
{
  "ids" : [ {
    "name": "SIMULATOR_ccsds-apid",
    "namespace": "MDB:OPS Name"
  } ]
}
```

### Dump the Mission Database `/mdb/dump`
Return the entire dump of the mission database. This is a very bad method which we would like to make more RESTful and explorable in the future, but for now it returns a java-serialized dump of `org.yamcs.xtce.XtceDb` for the specified yamcs instance. You'll need a dependency on yamcs-xtce to interpret this dump.
```
curl -XGET http://localhost:8090/simulator/api/mdb/dump?pretty=true
```
```json
{
  "rawMdb": "<blob encoded as Base64>"
}
```

### Validate a command `/mdb/commanding/validate`
Empty response means the command was successfully validated.
```
curl -XGET http://localhost:8090/simulator/api/commanding/validate?pretty=true -d '
  {
    "commands": [
      {
        "id": {"name": "/SIMULATOR/SIMULATOR/SWITCH_VOLTAGE_ON"},
        "arguments":[{"name":"voltage_num", "value": "5"}]
      }
    ]
  }'
```
```json
{
  "exception" : {
    "type" : "BadRequestException",
    "msg" : "Cannot assign value to voltage_num: Value 5 is not in the range required for the type IntegerDataType name:voltage_num sizeInBits:32 signed: false, validRange: [1,3], encoding: IntegerDataEncoding(sizeInBits:8, encoding:unsigned, defaultCalibrator:null byteOrder:BIG_ENDIAN)"
  }
}
```

### Send a command `mdb/commanding/send`
Will perform validation first, and if successful will queue the command for further dispatching. As soon as it's queued, you get back an empty JSON object `{}`. Clients are required to specify a unique `sequenceNumber` for every command. The unicity is not currently enforced by the server, since it's basically there to help the client, and not necessarily the server.
```
curl -XPOST http://localhost:8090/simulator/api/commanding/validate?pretty=true -d '
  {
    "commands": [
      {
        "id": {"name": "/SIMULATOR/SIMULATOR/SWITCH_VOLTAGE_ON"},
        "arguments":[{"name":"voltage_num", "value": "2"}],
        "sequenceNumber": 1
      }
    ]
  }'
```

### Dump data (Parameters, Packets, Processed Parameters, Events, Command History) from the archive `mdb/archive`
This is the trickiest operation of all, since we use HTTP 1.1 chunked encoding for the response. Since we don't know upfront how big the set of requested data might actually be (it could be multiple gigabytes), packets are sent chunk by chunk in one long response. It is up to the client to decide whether to wait for all the chunks to arrive, or whether to be clever and do something useful with separate chunks. The `.proto` description contains the description for one chunk, not for the combined result.

The start and stop time that are currently required need to be encoded in Yamcs internal time. The `TimeEncoding` helper class in yamcs-api can help with that. We might provide options in the future to specify a different supported time format, but for now you need to rely on yamcs-api.

In the future we will likely split this api up for the various different data types.

Request the command history:
```
curl -XGET http://localhost:8090/simulator/api/archive -d '{"start": 1425686400,"stop": 1426636800,"commandHistoryRequest": {}}'
```

Request parameters:
> TODO


## Error Handling
When an exception is caught while handling a REST request, the server will try to give some feedback to the client by wrapping it in a generic exception message like this:
```json
{
  "exception" : {
    "type": "<short>",
    "msg": "<long>"
  }
}
```
This is no longer included in the `.proto` definition of every response-message. Clients of the REST API should just check on whether the status code is not `200 OK` and if not, deserialize the response as a `RestExceptionMessage` instead.

Note that the exception handling still requires more thoughtwork in terms of when we return an applicative exception as part of a 200 response, and when we return an actual exception.
