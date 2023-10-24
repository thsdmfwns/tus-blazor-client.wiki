## TusOptions.EndPoint
_type :_ ```Uri``` <br><br>
The upload creation URL which will be used to create new uploads.

## TusOptions.ChunkSize
_type :_ ```long?``` <br>
_default value:_ ```null``` <br><br>
 A number indicating the maximum size of a PATCH request body in bytes. The default value ```null``` means that tus-js-client will try to upload the entire file in one request. This setting is also required if the input file is a reader/readable stream.

## TusOptions.OnProgress
_type :_ ```Action<long, long>?``` <br>
_default value:_ ```null``` <br><br>
An optional function that will be called each time progress information is available. The arguments will be bytesSent and bytesTotal.
* ```Left parameter of long type```: BytesSent
* ```Right parameter of long type```: BytesTotal


## TusOptions.OnChunkComplete
_type :_ ```Action<long, Long, long>?``` <br>
_default value:_ ```null``` <br><br>
An optional function that will be called each time a PATCH has been successfully completed. The arguments will be chunkSize, bytesAccepted, bytesTotal.

* ```Left parameter of long type```: ChunkSize
* ```Middle parameter of long type```: BytesAccepted
* ```Right parameter of long type```: BytesTotal


## TusOptions.OnError
_type :_ ```Action<TusError>?``` <br>
_default value:_ ```null``` <br><br>
An optional function called once an error appears. The argument will be an Error instance with additional information about the involved requests.

* ```TusError```: Error


## TusOptions.OnShouldRetry
_type :_ ```Action<TusError, Long, bool>?``` <br>
_default value:_ ```null``` <br><br>
An optional function called once an error appears and before retrying.
<br><br>When no callback is specified, the retry behavior will be the default one:
any status codes of 409, 423 or any other than 4XX will be treated as a server error and the request will be retried automatically,
as long as the browser does not indicate that we are offline.
<br><br>When a callback is specified, its return value will influence the retry behavior:
The function must return true if the request should be retried, false otherwise.
The argument will be an Error instance with additional information about the involved requests.
 
* ```TusError```: Error
* ```Long```: RetryAttempt
* ```bool```: Return value


## TusOptions.Headers
_type :_ ```Dictionary<string, string>``` <br>
_default value:_ ```new Dictionary<string, string>()``` <br><br>
An object with custom header values used in all requests. Useful for adding authentication details.

## TusOptions.Metadata
_type :_ ```Dictionary<string, string>``` <br>
_default value:_ ```new Dictionary<string, string>()``` <br><br>
An object with string values used as additional meta data which will be passed along to the server when (and only when) creating a new upload. 


## TusOptions.RetryDelays
_type :_ ```List<int>``` <br>
_default value:_ ```new List<int>() { 0, 1000, 3000, 5000 }``` <br><br>
An array or empty, indicating how many milliseconds should pass before the next attempt to uploading will be started after the transfer has been interrupted.


## TusOptions.StoreFingerprintForResuming
_type :_ ```bool``` <br>
_default value:_ ```true``` <br><br>
A boolean indicating if the upload URL should be stored in the URL storage using the file's fingerprint after an new upload resource on the server has been created or an upload URL has been provided using the uploadUrl option.
<br><br>If enabled, the upload URL can later be retrieved from the URL storage using the tus.Upload#findPreviousUploads method.</para>


## TusOptions.RemoveFingerprintOnSuccess
_type :_ ```bool``` <br>
_default value:_ ```false``` <br><br>    
A boolean indicating if the fingerprint in the URL storage will be removed once the upload is successfully completed.
   
## TusOptions.UploadLengthDeferred
_type :_ ```bool``` <br>
_default value:_ ```false``` <br><br>        
A boolean indicating whether a stream of data is going to be uploaded as a Reader. If so, the total size isn't available when we begin uploading, so we use the Tus Upload-Defer-Length header. 


## TusOptions.UploadDataDuringCreation
_type :_ ```bool``` <br>
_default value:_ ```false``` <br><br>        
A boolean indicating whether the creation-with-upload extension should be used. If true, the file's content will already be transferred in the POST request when a new upload is created. 

## TusOptions.ParallelUploads
_type :_ ```int``` <br>
_default value:_ ```1``` <br><br>        
A number indicating how many parts should be uploaded in parallel. If this number is not 1, the input file will be split into multiple parts, where each part is uploaded individually in parallel. 

## TusOptions.ParallelUploadBoundaries
_type :_ ```List<(int start, int end)>?``` <br>
_default value:_ ```null``` <br><br>           
An array indicating the boundaries of the different parts uploaded during a parallel upload. This option is only considered if parallelUploads is greater than 1. 


## TusOptions.OnBeforeRequest
_type :_ ```Action<TusHttpRequest>?``` <br>
_default value:_ ```null``` <br><br>           
An optional function that will be called before a HTTP request is sent out.


## TusOptions.OnAfterResponse
_type :_ ```Action<TusHttpRequest?, TusHttpResponse?>?``` <br>
_default value:_ ```null``` <br><br>           
An optional function that will be called after a HTTP response has been received.
