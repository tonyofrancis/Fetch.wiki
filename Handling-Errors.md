### Error Reporting

A download request may encounter an error when downloading. If an error occurs, Fetch sets the status of the request to `Fetch.STATUS_ERROR` and saves the error information along with it. For example, lets say a request encounters an error because there is no more available storage space to download the file. Fetch will set the request status to Fetch.STATUS_ERROR and provide the error message `Fetch.ERROR_NO_STORAGE_SPACE`. FetchListeners will be notified when an error occurs.


Example:
```java
fetch.addFetchListener(new FetchListener() {
    @Override
    public void onUpdate(long id, int status, int progress, long downloadedBytes, long fileSize, int error) {

        if(status == Fetch.STATUS_ERROR && error == Fetch.ERROR_NO_STORAGE_SPACE) {

            Toast.makeText(MainActivity.this,R.string.no_storage_error,Toast.LENGTH_LONG).show();
        }
    }     
});
```
Fetch provides the various types of errors that can occur. Type 'Fetch.ERROR_' to see many errors that Fetch will report.
