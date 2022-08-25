https://www.youtube.com/watch?v=a-sBfyiXysI
https://cheapsslsecurity.com/p/http2-vs-http1/

# http1 (1996)
* single request/response for every TCP connection (blocking)
* status codes to indicate successful requests and transmission errors.
* headers for requests and response (GET, POST... Method, HEAD)
* content-type header allows to send files other than plain HTML

# http1.1 (1997)
* "keep-alive", reuse the same TCP connection
* pipelining (the second request is sent before the response to the first is adequately served)


# http2 (2015)
* server push
* introduces concept of multiplexing (streams), multiple independent requests and responses over a single TCP, resolve head-of-line blocking.
* binary protocol

# http3 (2019)
* based on UDP (connectionless)
* over QUIC
  * user QUIC connection ID (network is different, but the connection ID is the same)
  * It is quick when network is changed (designed for mobile)