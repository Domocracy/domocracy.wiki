In order for http requests and responses to be properly processed by the Hub, certain requirements must be met.
* HTTP version: Only HTTP/1.1 is supported. For implications regarding sesion duration, see below.
* [Chunked transfer encoding](http://en.wikipedia.org/wiki/Chunked_transfer_encoding) is not supported.
* [HTTP Pipelining](http://en.wikipedia.org/wiki/HTTP_pipelining) is not yet supported, but support is planned in the near future.
* Persistent connections are not supported in the server side, but are supported in the client side. The hub will act as a persistent client whenever allowed, but will always close the connection when acting as server.
* When acting as a client, the server expects either a connection "Connection: close" header either in the request or the response to indicate non-persistent connection. Otherwise, a "Content-Length" header must be provided for the request to be processed properly.