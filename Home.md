# NSURLSessionDownloadTaskExample

A minimized project that demonstrates how use the NSURLSessionDownloadTask class.  The project can be run from xcode (lots of good debugging feedback) or standalone. After downloading, building, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/NSURLSessionDownloadTaskExample/NSURLSessionDownloadTaskScreenshot.png" height=400 border=3/>

- URL: enter the URL of a file you want to download here.
- State: the state of the application (Ready, Download, Download Complete)
- Download%: percent of file downloaded (0-100)
- Time(s): time elapsed since Start Download button pressed
- Start Download: begins download

Important observations about the behavior of an NSURLDownloadTask:

- once the Start Download button is pressed the download task runs in the application's **foreground**
   - while application is in foreground -> periodically updates download status via NSURLSessionDownloadDelegate -> URLSession:downloadTask:didWriteData:totalBytesWritten:totalBytesExpectedToWrite:
   - while applicaiton is in suspended state (e.g. press the home button and swipe to another application) -> iOS movoes the download task to the background
   - once the download goes into the background it runs on a thread separate from the application
   - this means that NSURLSessionDownloadDelegate -> URLSession:downloadTask:didWriteData:totalBytesWritten:totalBytesExpectedToWrite: will no longer be called so any download progress mechanism you put in place in this method will not work (for example NSLog() outputs to the console)
   - to get feedback about the download I used a network proxy via rvictl -s 61537c4ef22728f508462abbeaecddd6efc7fc23 and Wireshark (on network device rvi0) to watch network traffic you can see the download is occurring
   -- I told Wireshark to filter only traffic between the phone and the ip address of the server I was downloading the document from
   -- when I saw fin,ack appear in the Wireshark capture I knew that the download was complete
   - once the download has completed there were several delegate methods that will be invoked your application while your application is still in the background (in this order):
   -- via UIApplicationDelegate -> handleEventsForBackgroundURLSession AppDelegate which triggers the invocation of a completionHandler() method
   -- via application Notification delegate which can be triggered from completionHandler()
   -- via NSURLSessionTaskDelegate -> NSURLSession:task:didCompleteWithError:
   -- via NSURLSessionDelegate -> :URLSessionDidFinishEventsForBackgroundURLSession
   -- iOS gives the application 30 seconds TOTAL to handle end of download in the background before suspending the application
   - if the download completes while the application is in the foreground only the following methods will be called:
   -- via NSURLSessionTaskDelegate -> NSURLSession:task:didCompleteWithError:
   - if you move the application from the background state -> foreground state during the download
   -- NSURLSessionDownloadDelegate -> URLSession:downloadTask:didWriteData:totalBytesWritten:totalBytesExpectedToWrite: again be called via the application
