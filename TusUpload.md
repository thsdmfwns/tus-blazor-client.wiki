## TusUpload.GetFile()
_return value :_ ```IJSObjectReference``` <br><br>

Returns file argument used in the constructor.

## TusUpload.GetFileInfo()
_return value :_ ```JsFileInfo``` <br><br>

Returns file argument's information used in the constructor.


## TusUpload.GetUrl()
_return value :_ ```TusOptions``` <br><br>
Get URL used to upload the file.<br>
The url will be set once an upload has been created,
which happens at last when the onSuccess callback is invoked.
To resume an upload from a specific URL use the uploadUrl option instead.
    

## TusUpload.TusOptions()
_return value :_ ```string``` <br><br>
Returns ```TusOptions``` used in the Upload.


## TusUpload.Start()
Start or resume the upload using the specified file. 


## TusUpload.Abort(bool shouldTerminate)
Abort the currently running upload request and don't continue. You can resume the upload by calling the start method again.<br>
```shouldTerminate``` argument is a boolean value that determines whether or not the upload should be terminated according to the [termination extension](https://tus.io/protocols/resumable-upload.html#termination).


## TusUpload.Terminate(Uri uri)
Terminate an upload based on the [termination extension](https://tus.io/protocols/resumable-upload.html#termination).
<br>
The ```uri``` argument is the URL for the upload which you want to terminate.


## TusUpload.FindPreviousUpload()
_return value :_ ```List<TusPreviousUploadRef>``` <br><br>
Query the URL storage using the input file's fingerprint to retrieve a list of uploads for the input file, which have previously been started by the user. If you want to resume one of this uploads, pass the corresponding object to ```TusUpload.ResumeFromPreviousUpload(TusPreviousUploadRef previousUploadRef)``` before calling ```TusUpload.Start()```.


## TusUpload.ResumeFromPreviousUpload(TusPreviousUploadRef previousUploadRef)
Configure the upload instance to resume using the upload URL as specified in previousUpload.<br>
The value in ```previousUploadRef``` must be an object as returned from the ```TusUpload.FindPreviousUpload()``` method.

## TusIUpload.DisposeAsync()
Dispose TusUpload

