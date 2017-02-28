Use a FetchListener to listen for download events. FetchListeners are attached to an instance of Fetch and receives the current status and download information for a request. FetchListeners act like global relays that report the status, progress and download information for requests managed by Fetch.

```java
FetchListener fetchListener = new FetchListener() {
    @Override
    public void onUpdate(long id, int status, int progress, long downloadedBytes, long fileSize, int error) {
        //check download status and update views here            
    }
}

mFetch.addFetchListener(fetchListener);
```

You can detach a listener from an instance of Fetch by calling the `removeFetchListener(FetchListener)`method.
```java
mFetch.removeFetchListener(fetchListener);
```
or 
```java
mFetch.removeFetchListeners(); // removes all attached listeners
```

### OnUpdate Parameters
* id - The Unique ID that identifies the reporting request.
* status - The current status of the request. See [Status Page](https://github.com/tonyofrancis/Fetch/wiki/Statuses).
* progress - The current downloaded percentage.
* downloadedBytes - The current downloaded bytes for the reporting request.
* fileSize - The file size of the download. -1 may be returned for the file size if the server does not provide the content-length.
* error - The error value of a request if the request status is set to Fetch.STATUS_ERROR. See [Handling Errors](https://github.com/tonyofrancis/Fetch/wiki/Handling-Errors).

