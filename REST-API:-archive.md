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
