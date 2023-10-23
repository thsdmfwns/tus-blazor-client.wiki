# FileInputElement
## FileInputElement.ElementReference
_return value :_ ```ElementReference``` <br><br>
The ElementReference of the Html input tag that was used to create the FileInputElement.
## FileInputElement.Length()
_return value :_ ```int``` <br><br>
Returns the number of files entered.
## FileInputElement.GetFiles()
_return value :_ ```List<JsFile>``` <br><br>
Returns the input files as a ```JsFile```.

# JsFile
## JsFile.ElementReference
_return value :_ ```ElementReference``` <br><br>
Returns the ElementReference of the input tag where the file was input.
## JsFile.Index
_return value :_ ```int``` <br><br>
Returns the index where the file is stored in the input tag.
## JsFile.ToJsObjectReference()
_return value :_ ```IJSObjectReference``` <br><br>
Returns a [File in JavaScript](https://developer.mozilla.org/en-US/docs/Web/API/File) as an IJSObjectReference
## JsFile.GetFileInfo()
_return value :_ ```JsFileInfo``` <br><br>
Returns information about the file as a ```JsFileInfo```.

# JsFileInfo

## JsFileInfo.Name
_return value :_ ```string``` <br><br>
Returns the file name
## JsFileInfo.Size
_return value :_ ```long``` <br><br>
Returns the file's size
## JsFileInfo.LastModifiedTicks
_return value :_ ```long``` <br><br>
Returns the last modified date of the file as the number of milliseconds since the Unix epoch
## JsFileInfo.LastModified
_return value :_ ```DateTimeOffset``` <br><br>
Returns LastModifiedTicks as a [DateTimeOffset](https://learn.microsoft.com/en-us/dotnet/api/system.datetimeoffset?view=net-7.0) in the localtime.