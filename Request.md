## Working with Requests

### Creating a Request
In order to have Fetch download a request, you must first create a Request Object and pass it to an instance of Fetch. The Request Object has several convenience constructors that make it easy to create a request and specify the download path.

```java
private void creatingRequests() {
    String url = "http://www.gamefiles.com/rpg/update.tf";
    String gameDir = getFilesDir().getAbsolutePath() + "/gamefiles";
    String fileName = Uri.parse(url).getLastPathSegment(); //eg: update.tf
        
    //The download will be stored in the public downloads directory with a unique file name
    Request request = new Request(url);

    //The download will be stored in the public downloads directory with the specified file name
    Request request1 = new Request(url,fileName);
        
    //The download will be stored in the specified directory with the specified file name
    Request request2 = new Request(url,gameDir,fileName);
}
```

### Headers
If needed, you can add headers to a request.
```java
request.addHeader("token","s5asd48eSRT4N8GJJT");
```

or
```java        
Header header = new Header("token","s5asd48eSRT4N8GJJT");
request.addHeader(header);
```

### Priority
You can specify the download priority of a request. Fetch supports two priority statuses: `Fetch.PRIORITY_NORMAL` and `Fetch.PRIORITY_HIGH`. The default is `Fetch.PRIORITY_NORMAL`.
```java
request.setPriority(Fetch.PRIORITY_HIGH);
```

### File Path
Get the download file path by calling the `getFilePath()` method on the request.
```java
/*
Download location eg: /storage/emulated/0/Download/1488217228946_update.tf
*/
String filePath = request.getFilePath(); 
```
### Enqueuing a Request
To being a download request, ask an instance of Fetch to enqueue it. A unique ID for the request is returned by Fetch. You should store this ID if you want to monitor or get information about a request at a later time.
```java
long downloadId = mFetch.enqueue(request);
```



