> This document contains under development functions which does not available in any release at this moment.

These APIs are still experimental, we're trying to make file access related Web API polyfills so that browser libraries which uses Blob, File, FormData, can still work in React Native. 

- XMLHttpRequest
- Blob
- File
- FormData

## XMLHttpRequest

Though React Native already have XMLHttpRequest polypill, but we still can not use it with browser libraries that sending File, and Blob data. The reason is that Blob class in React Native is not completed yet. Our XMLHttpRequest polyfill has good integration with `RNFetchBlob.fs` API, because it uses `RNFetchBlob.fetch` under the hood. It contains some non-standard methods, and also some limitations which will be in the following chapter.

### Properties

#### readState:number (readonly)

The state of XMLHttpRequest

| name | value | |
| --- | --- | --- |
|UNSENT| 0| Initial state, The object has been constructed. |
|OPENED | 1 | State after successfully invoke `open()`, you can setRequestHeader(), and send() in during state. |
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





## File

## FormData

## EventTarget