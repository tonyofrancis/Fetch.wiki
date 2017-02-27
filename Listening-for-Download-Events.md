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

