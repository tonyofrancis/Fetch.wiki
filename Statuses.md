A request will go through many status changes. Example: Queued -> Downloading -> Done. Fetch provides the many statuses a request goes through. Use these statuses to help update your views and interactions.

###Statuses

* **Fetch.STATUS_NOT_QUEUED** - Status of a download request that could not be enqueued.
* **Fetch.STATUS_QUEUED** - Status of a download request if it is queued for downloading.
* **Fetch.STATUS_DOWNLOADING** - Status of a download request if it is currently downloading.
* **Fetch.STATUS_PAUSED** - Status of a download request if it is paused.
* **Fetch.STATUS_DONE** - Status of a download request if the file has been downloaded successfully.
* **Fetch.STATUS_ERROR** - Status of a download request if an error occurred during downloading.
* **Fetch.STATUS_REMOVED** - Status of a download request if it was successfully removed.

Example:
```java
fetch.addFetchListener(new FetchListener() {
    @Override
    public void onUpdate(long id, int status, int progress, long downloadedBytes, long fileSize, int error) {
    
        if(Fetch.STATUS_DOWNLOADING == status) {
            progressBar.setProgress(progress);
        }
    }
});
```
