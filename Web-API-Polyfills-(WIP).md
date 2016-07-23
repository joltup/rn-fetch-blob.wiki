> This document contains under development functionalities which does not available in any release at this moment.

These APIs are still experiment, we're trying to make file access related Web API polyfills so that browser libraries which uses Blob, File, FormData ..etc. can still work in React Native. 

- XMLHttpRequest
- Blob
- File
- FormData

## XMLHttpRequest

Though React Native already have XMLHttpRequest polyfill, but we still can not use it with browser libraries that sending File, and Blob data. The reason is that Blob class in React Native is not completed yet. Our XMLHttpRequest polyfill has good integration with `RNFetchBlob.fs` API, because it uses `RNFetchBlob.fetch` under the hood. It contains some non-standard methods, and also some limitations which will be described in the following chapter.

### Properties

#### readState:number (readonly)

The state of XMLHttpRequest

| name | value | |
| --- | --- | --- |
|UNSENT| 0| Initial state, The object has been constructed. |
|OPENED | 1 | State after successfully invoke `open()`, you can setRequestHeader(), and send() during state. |
|HEADERS_RECEIVED| 2 | All redirects (if any) have been followed and all HTTP headers of the final response have been received. |
|LOADING| 3 | The request is receiving response body. Started to triggering `onprogress` events. |
|DONE| 4 | Response data completely received. |

#### responseType : '' | 'blob' | 'text' | 'json'

#### response: string | Object | Blob

The response data, its type is decided by `Content-Type` in response header. This is the strategy so far :

1. If the Content-Type field contains string `text/plain` the response data will be string, and XMLHttprequest.responseType will be `text`
2. If the Content-Type field contains string `application/json` the response data will be an Object, and XMLHttprequest.responseType will be `json`
3. Otherwise it would be a Blob, and XMLHttprequest.responseType will be `blob`

### XMLHttpRequest():XMLHttpRequest

Constructor, does not accept any argument.




## Blob

Blob(Binary Large Object) usually contains a reference to a set of binary data which stored in file system, and it is used very often in HTML5 when dealing with file. Blob object can be created by directly pass an Array, ArrayBuffer, ArrayBufferView, or an array contains mix of any of such objects to its constructor. In RNFetchBlob, you can also create a Blob object from `string`, `BASE64 encoded string`, and `path of a file` by [specifying correspond content type](TODO) to the Blob object.

### Properties

#### size:number
#### type:string
#### isRNFetchBlobPolyFill:boolean (**NON-STANDARD**)

### Events

#### TODO

### Constructor(data, options)
#### data: Array | string | Blob | ArrayBuffer 
#### options : ?{ type : string, endings : (**NOT SUPPORTED**) }

The content of Blob object will always stored in file system ( in DocumentDir/RNFetchBlob-blob/). You should manage these files **manually**. RNFetchBlob automatically decide how to store the Blob object by checking `options.type` and type of `data`. In the following steps :

1. If type of data is a **Blob**, the Blob will create a new file which copies data from given Blob object as its content.
2. Else if the data is a **String** which starts with prefix `RNFetchBlob-file://`, the Blob will create a new file which copies data from given file path as its content. However if it does not have the prefix, RNFetchBlob will check if `options.type` is a string contains `application/octet` of `;BASE64`. If it does, create a file by decode the string using BASE64 decoder. If it does not, write the string to file use utf8 encoding.
3. Else if the data is an **ArrayBuffer**, it will be created using the bytes in array buffer (simply applying RNFetchBlob.fs.writeFile(path, data, 'ascii')).
4. Else create Blob by store the data as utf8 string text file.

### Methods

#### Slice() TODO

## File

## FormData

## EventTarget