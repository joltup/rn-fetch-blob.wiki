### Android

Open `android/app/build.gradle`, add this line

```diff
dependencies {
    ...
+    compile project(':react-native-fetch-blob')                                                                      
}
```

Open `android/settings.gradle`, and add these lines which will add RNFetchBlob Android project dependency to your app.

```diff
include ':app'      
+ include ':react-native-fetch-blob'                                                                                                  
+ project(':react-native-fetch-blob').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-fetch-blob/android')                        
```

Add these lines to `MainApplication.java`, so that RNFetchBlob package becomes part of react native package.

```diff
...
+ import com.RNFetchBlob.RNFetchBlobPackage;                                                                                 
...
protected List<ReactPackage> getPackages() {
      return Arrays.<ReactPackage>asList(
          new MainReactPackage(),
+          new RNFetchBlobPackage()                                                                                         
      );
    }
  };
...
```

> If you still having problem on installing this package, please check the [trouble shooting page](https://github.com/wkh237/react-native-fetch-blob/wiki/Trouble-Shooting) or [file an issue](https://github.com/wkh237/react-native-fetch-blob/issues/new)

## IOS

