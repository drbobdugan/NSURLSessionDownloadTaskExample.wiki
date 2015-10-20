## NSURLSessionDownloadTaskExample

A minimized project that demonstrates how use NSURLSessionDownloadTask.  The project can be run from xcode (lots of good debugging feedback) or standalone. After downloading, building, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/NSURLSessionDownloadTaskExample/NSURLSessionDownloadTaskScreenshot.png" height=500/>

- `URL`: enter the URL of a file you want to download here.
- `State`: the state of the application (Ready, Download, Download Complete)
- `Download%`: percent of file downloaded (0-100)
- `Time(s)`: time elapsed since `Start Download` button pressed
- `Start Download`: begins download

Important observations about the behavior of an `NSURLDownloadTask`:
- once the `Start Download` button is pressed the download task runs in the application's **foreground**
- while application is in foreground -> periodically updates download status via `NSURLSessionDownloadDelegate -> URLSession:downloadTask:didWriteData:totalBytesWritten:totalBytesExpectedToWrite:`
- while application is in background and suspended (e.g. press the home button and swipe to another application) -> iOS moves the download task to separate process from the application, this process will continue to execute the download
   - while application is suspended `NSURLSessionDownloadDelegate -> URLSession:downloadTask:didWriteData:totalBytesWritten:totalBytesExpectedToWrite:` will no longer be called so any download progress mechanism you put in place in this method **will not work** (for example `NSLog()` outputs to the console).  If however the application is moved from the background state -> foreground state during the download then this method will again be called periodically
   - to get feedback about the download you can use a network proxy via OSX terminal window command `rvictl -s [your ios device UDID]` and Wireshark (on network device rvi0) to watch network traffic you can see the download is occurring
   - I told Wireshark to filter only traffic between the phone and the ip address of the server I was downloading the document from
<img src="http://www.stonehill.edu/compsci/bdugan/NSURLSessionDownloadTaskExample/Wireshark.png"/>
   - when I saw fin,ack appear in the Wireshark capture I knew that the download was complete
- once the download has completed, your application will be moved from the suspended state to actively running in the background.  There were several delegate methods that will be invoked your application while your application is still in the background (in this order):
   - via `UIApplicationDelegate -> handleEventsForBackgroundURLSession` in AppDelegate which triggers the invocation of a `completionHandler()` method
   - via 'NSURLSessionDownloadTaskDelegate -> URLSession:downloadTask:didFinishDownloadingToURL:'
   - via `NSURLSessionTaskDelegate -> NSURLSession:task:didCompleteWithError:`
   - via `NSURLSessionDelegate -> :URLSessionDidFinishEventsForBackgroundURLSession:`
   - iOS gives the application 30 seconds TOTAL to handle end of download in the background before suspending the application
- if the download completes while the application is in the foreground only the following methods will be called (in this order):
   - via 'NSURLSessionDownloadTaskDelegate -> URLSession:downloadTask:didFinishDownloadingToURL:'
   - via `NSURLSessionTaskDelegate -> NSURLSession:task:didCompleteWithError:`
- it is important to COPY the file you have downloaded from the download task cache '/Library/Caches/com.apple.nsurlsessiond/Downloads/[id]/CFNetworkDownload_...tmp' to a permanent location.  If you do not do this in `NSURLSessionDownloadTaskDelegate -> URLSession:downloadTask:didFinishDownloadingToURL:` then the file will be lost.  You can accomplish this with code like this (which moves the file from the download task Cache to the Documents directory):

<pre>
   // Prepare destination URL string
    NSArray *parts = [_URL.text componentsSeparatedByString:@"/"];
    NSString *filename = [parts lastObject];
    NSArray *paths = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES);
    NSString *basePath = paths.firstObject;
    NSURL *destinationURL = [[NSURL alloc] initWithString:[NSString stringWithFormat:@"file:///private/%@/%@", basePath, filename]];
    
    // Move file from downloadTask cache to destinationURL
    NSError *error;
    if ([[NSFileManager defaultManager] moveItemAtURL:sourceURL toURL:destinationURL error:&error])
    {
        NSLog(@"Error during file move to Documents folder... %@",[error localizedDescription]);
    }
</pre>