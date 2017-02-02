My Notes Day 2

Services interactions are cross process boundary

Interactions in API 
  * Call overhead can be high like tcp,http
  * Data moved by marshalling 
Better idea from performance point of view is to make minimal coarser grained call with large list of data

Handling errors in MS
  * Think of timeouts (if you get a timeout from downstream system)
  * Downstream outages
  * Difference between client (something needs to be corrected on our end - 5XX error types) and server errors (4XX error types) - use http error as they are widely supported

all middleware proxies are able to handle http error out of box 

