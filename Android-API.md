## RNFetchBlob.android

- [actionViewIntent](#user-content-actionviewintent)

### android.actionViewIntent(path, mime):Promise

`0.9.0`

When sending an `ACTION_VIEW` intent with given file path and MIME type, system will try to open an App to handle the file. For example, open Gallery app to view an image, or install APK.

#### path:string

Path of the file to be opened.

#### mime:string

Basically system will open an app according to this MIME type.

For example, download and install an APK programatically

```js

const android = RNFetchBlob.android

RNFetchBlob.config({
    addAndroidDownloads : {
      useDownloadManager : true,
      title : 'awesome.apk',
      description : 'An APK that will be installed',
      mime : 'application/vnd.android.package-archive',
      mediaScannable : true,
      notification : true,
    }
  })
  .fetch('GET', `http://www.example.com/awesome.apk`)
  .then((res) => {
      android.actionViewIntent(res.path(), 'application/vnd.android.package-archive')
  })
```

Or show an image in image viewer

```js
      android.actionViewIntent(PATH_OF_IMG, 'image/png')
```