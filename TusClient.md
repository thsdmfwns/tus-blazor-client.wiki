## TusClient.Upload(IJSObjectReference fileObjectRef, TusOptions options)
_return value :_ ```TusUpload``` <br>
* IJSObjectReference fileObjectRef : a [File in JavaScript](https://developer.mozilla.org/en-US/docs/Web/API/File) as an IJSObjectReference <br>
* TusOptions options : TusOptions

Returns a TusUpload based on TusOptions.

## TusClient.Upload(JsFile file, TusOptions options)
_return value :_ ```TusUpload``` <br><br>

* JsFile file : a JsFile From the FileInputElement
* TusOptions options : TusOptions
<br>
Returns a TusUpload based on TusOptions.

## TusClient.IsSupported()
_return value :_ ```bool``` <br><br>
A boolean indicating whether the current browser/environment has the features necessary to use tus-js-client.

## TusClient.CanStoreUrls()
_return value :_ ```bool``` <br><br>

A boolean indicating whether the current environment allows storing URLs enabling the corresponding upload to be resumed. This value will only yield to true if we are in a browser environment which provides access to the localStorage object or when using Node.js, where the local disk could be used. Please be aware that in some cases, e.g. a sandboxed iframe, the Web Storage API is provided but cannot be used without causing security errors. In these special situations or if no Web Storage API is available, canStoreURLs is set to false.

## TusClient.GetFileInputElement(ElementReference htmlElement)
_return value :_ ```FileInputElement``` <br><br>
Returns a FileInputElement based on the ElementReference.
## TusClient.DisposeAsync()
Dispose TusClient