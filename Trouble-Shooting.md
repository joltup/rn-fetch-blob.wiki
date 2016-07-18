### Unknown type name 'namespace' (IOS)

This usually happens when the RNFetchBlob deployment target version is incorrect, you can try the following steps

1. Open `.xcodeproj` of your app.
2. Open the `Libraries` folder in left side tree view
3. Find RNFetchBlob project, click on it
4. Check the deployment target to `7.0`
5. Rebuild the project again

This issue is fixed in `0.7.1`

### Could not send any HTTP request except localhost (IOS)

reference from [official document](https://facebook.github.io/react-native/docs/running-on-device-ios.html)

>App Transport Security is a security feature, added in iOS 9, that rejects all HTTP requests that are not sent over HTTPS. This can result in HTTP traffic being blocked, including the developer React Native server.

>ATS is disabled by default in projects generated using the React Native CLI in order to make development easier. You should re-enable ATS prior to building your app for production by removing the NSAllowsArbitraryLoads entry from your Info.plist file in the ios/ folder.

>To learn more about how to configure ATS on your own Xcode projects, see [this post on ATS](http://ste.vn/2015/06/10/configuring-app-transport-security-ios-9-osx-10-11/).

### Could not compile on IOS

If you're having problem when compiling IOS project, and the error looks like 

```
ARC forbids synthesizing a property of an Objective-C ..
```

You should try to upgrade Xcode to version >= `7.3` or upgrade `react-native-fetch-blob` to latest version, because we have already solved this problem. 

see also [#31](https://github.com/wkh237/react-native-fetch-blob/issues/31)

### Undefined is not an object (evaluating 'RNFetchBlob.DocumentDir')

Error messages like `XXX is undefined`, `could not found RNFetchBlob ...` usually because the package does not properly installed, there're some closed issues about installation problems [#51](https://github.com/wkh237/react-native-fetch-blob/issues/51), [#12](https://github.com/wkh237/react-native-fetch-blob/issues/12), [#30](https://github.com/wkh237/react-native-fetch-blob/issues/30)

### How to access files from assets

After `0.6.2` you can access files inside app bundle by simply adding the prefix `bundle-assets://` before the filename. You can also wrap the filename by [fs.asset](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#assetfilenamestringstring) API. For example, upload a file from assets

```js

RNFetchBlob
    .fetch('POST', 'http://myupload.com/upload', 
           { 'Content-Type' : 'application/octet-stream' },
           RNFetchBlob.wrap(RNFetchBlob.fs.asset('my-asset.png')))
    .then((resp) => { ... })
```

Generally you can access the file as usual once you wrap the file name by [fs.asset](https://github.com/wkh237/react-native-fetch-blob/wiki/File-System-Access-API#assetfilenamestringstring), but keep in mind, assets files are `readonly`, so you are not be able to remove, or change them.