Yamcs provides a RESTful web service allowing remote tools to interface with a growing set of internals.

All operations accept and deliver both JSON and Protobuf. The `.proto` files that define the contract of the REST endpoint are included in the yamcs source code. Using the `protoc` compiler, clients can easily generate serialization code for Java, Python or C++.

## Configuration

In `yamcs.yaml` define the exposed port. Traffic on this port is multiplexed with other web tools such as the [[WebSocket API]] and the web displays.
```yaml
    webPort: 8090
```

In `yamcs.(instance).yaml` activate the `YamcsWebService`.
```yaml
    services:
      - [...]
      - org.yamcs.web.YamcsWebService
```

## API

All operations documented below assume the default _simulator_ instance. They also assume that the client is sending and asking JSON messages. However, the server is also capable of reading and writing binary data using Google Protocol Buffers. If -as a client- you are sending in the Protobuf wire format, change the HTTP `Content-Type` header to `application/octet-stream`. If you also want the server to respond with Protobuf messages, set the HTTP `Accept` header to `application/octet-stream`.

[[REST API: commanding]]

### Dump data (Parameters, Packets, Processed Parameters, Events, Command History) from the archive `mdb/archive`
This is the trickiest operation of all, since we use HTTP 1.1 chunked encoding for the response. The server doesn't know upfront how big the set of requested data might actually be (it could be multiple gigabytes). Packets are sent chunk by chunk in one long response. It is up to the client to decide whether to wait for all the chunks to arrive, or whether to be clever and do something useful with separate chunks. The `.proto` description contains the description for one chunk, not for the combined result.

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
Clients of the REST API should check on whether the status code is `200 OK`, and if not, deserialize the response as a `RestExceptionMessage` instead.

Note that the exception handling still requires more thoughtwork in terms of when we return an applicative exception as part of a 200 response, and when we return an actual exception.
