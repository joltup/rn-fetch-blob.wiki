# Work in Progress 0.6.2

> The following content are still in progress, these functions are not available in any release

### How to access files from assets

After `0.6.2` you can access files inside app bundle by simply adding the prefix `bundle-assets://` before the filename. You can also wrap the filename by `RNFetchBlob.fs.addAssetPrefix` API. For example, upload a file from assets

```js
let assetPath = RNFetchBlob.fs.addAssetPrefix('my-asset.png')
RNFetchBlob
    .fetch('POST', 'http://myupload.com/upload', 
           { 'Content-Type' : 'application/octet-stream' },
           RNFetchBlob.wrap(assetPath))
    .then((resp) => { ... })
```