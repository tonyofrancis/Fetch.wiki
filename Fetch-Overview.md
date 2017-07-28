Get an instance of Fetch like this:

```java
public class MainActivity extends AppCompatActivity {
    
    private Fetch mFetch;
  
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        
        mFetch = Fetch.newInstance(this);

        downloadGameFile();
    }
}
```
Ask Fetch to download a file:
```java
private void downloadGameFile() {
        
    String url = "http://www.gamefiles.com/rpg/update.tf";
    String gameDir = getFilesDir().getAbsolutePath() + "/gamefiles";
    String fileName = Uri.parse(url).getLastPathSegment(); //eg: update.tf

    Request request = new Request(url,gameDir,fileName);
        
    final long downloadId = mFetch.enqueue(request);
}
```
To listen for download events, attach a FetchListener:
```java

final long downloadId = mFetch.enqueue(request);

mFetch.addFetchListener(new FetchListener() {
    @Override
    public void onUpdate(long id, int status, int progress, long downloadedBytes, long fileSize, int error) {

        if(downloadId == id && status == Fetch.STATUS_DOWNLOADING) {
            //Update progressbar and views
        }
    }
});
```

When you are done with an instance of Fetch, call its `release()` method:
```java
@Override
protected void onDestroy() {
    super.onDestroy();   
    mFetch.release();
}
```
