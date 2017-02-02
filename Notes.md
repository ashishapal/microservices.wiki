My Notes Day 2

Services interactions are cross process boundary

Interactions in API 
  * Call overhead can be high like tcp,http
  * Data moved by marshalling 
  * latency of the calls 
Better idea from performance point of view is to make minimal coarser grained call with large list of data

Handling errors in MS (http error code)
  * Think of timeouts (if you get a timeout from downstream system)
  * Downstream outages
  * Difference between client (something needs to be corrected on our end - 5XX error types) and server errors (4XX error types) - use http error as they are widely supported

all middleware proxies are able to handle http error out of box 

https://en.wikipedia.org/wiki/List_of_HTTP_status_codes 

Communication between services
   * keep it simple in beginning (use synchronous communication - http)
   * communication styles sync (block and wait), async (fire and forget) 
   * collaboration styles - Request/Response (initiate a request, expect response) & Event-based (things happened, things react)
   

[akka](http://akka.io/) - for request/response for async
microsoft similar project in halo project 

for http -- use cache control.. with the etags capabilities (conditional get) 

[http2 book](https://www.gitbook.com/book/bagder/http2-explained/details) 

in case of latency - think of async communication 

choreography(loosely coupled pub sub nodel) vs Orchestration (tightly coupled)

book [enterprise integration pattern](http://www.enterpriseintegrationpatterns.com/gregor.html)

book [Data intensive app](http://dataintensive.net/) the author of the book has good talks on how use kafka for high data intensive app

tool for vm machine images [packer](https://www.packer.io/)