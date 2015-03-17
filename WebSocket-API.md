Yamcs provides a WebSocket-API for subscribing to realtime data. A typical use case would be a display tool subscribing to parameter updates. WebSocket clients are easy to find for all kinds of languages.

## Configuration

In `yamcs.yaml` define the exposed port. Traffic on this port is multiplexed with other web tools such as the [[Rest API]] and the web displays.
```yaml
    webPort: 8090
```

In `yamcs.(instance).yaml` activate the `YamcsWebService`.
```yaml
    services:
      [...]
      - org.yamcs.web.YamcsWebService
```

## Request Envelope
Assuming the default _simulator_ instance, WebSocket calls should be directed to a URL of the form `http://localhost:8090/simulator/_websocket`. The request body should contain an array like this: `[x,y,z,{"<request-type>":"<request>"}]` where:

* `x` is the version of the protocol (currently at 1)
* `y` is the message type. One of:
  - `1` Request
  - `2` Reply
  - `3` Exception
  - `4` Data
* `z` is a sequence counter. Basically this allows clients to couple a response with the original requests.

## TODO
