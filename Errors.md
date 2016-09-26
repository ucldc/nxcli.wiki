
## timeout 1
```
TypeError: Cannot read property 'statusCode' of undefined
    at Request._callback (/Users/tingle/code/nx/node_modules/nuxeo/lib/node/nuxeo.js:896:16)
    at self.callback (/Users/tingle/code/nx/node_modules/nuxeo/node_modules/request/request.js:199:22)
    at Request.emit (events.js:117:20)
    at null._onTimeout (/Users/tingle/code/nx/node_modules/nuxeo/node_modules/request/request.js:767:12)
    at Timer.listOnTimeout [as ontimeout] (timers.js:121:15)
```

Increase the `timeout` value in `pynuxrc` file (milliseconds)

```
[rest_api]
timeout = 90000000
```

## timeout 2

```
TypeError: Cannot read property 'statusCode' of undefined
    at Request._callback (/Users/tingle/code/nx/node_modules/nuxeo/lib/node/nuxeo.js:896:16)
    at self.callback (/Users/tingle/code/nx/node_modules/nuxeo/node_modules/request/request.js:199:22)
    at Request.emit (events.js:117:20)
    at Request.onRequestError (/Users/tingle/code/nx/node_modules/nuxeo/node_modules/request/request.js:823:8)
    at ClientRequest.emit (events.js:95:17)
    at CleartextStream.socketCloseListener (http.js:1523:9)
    at CleartextStream.emit (events.js:117:20)
    at tls.js:694:10
    at process._tickCallback (node.js:448:13)

```