### Enqueuing a Request
Starting a download is very easy with Fetch. Fetch provides two methods to enqueue/start a download. The `enqueue(request)` method allows you to enqueue a single request. The `enqueue(List<Request>)` method allows you to enqueue many requests at once.

Fetch downloads a single request at a time. When a requests completes, the next request in the queue is processed. **Fetch does not support parallel downloads.** 

Example: Single enqueue
```java
long downloadId = mFetch.enqueue(request);
```
Fetch returns a unique ID for the enqueued request. This ID is used by Fetch to perform opertations on the request. For example if you want to pause a request: `fetch.pause(downloadId)` or delete a request: `fetch.remove(downloadId)`.

Example: Multi Enqueue
```java
List<Request> requestList = new ArrayList<>();
requestList.add(request);
requestList.add(request1);
requestList.add(request2);

List<Long> ids = mFetch.enqueue(requestList);
```
Fetch returns a list of unique IDs for each of the request in the requestList in the order they were added.

### Failed Enqueues
If Fetch is unable to enqueue a request, an ID of -1 is returned. A failed enqueue could mean one of the following scenarios occured:

*  Fetch already contains a similar request.
*  The device is running out of available storage space.

