## 1.错误Log
```java
Caused by: java.lang.IllegalStateException:
      at com.google.firebase.FirebaseApp.getInstance (FirebaseApp.java)
      at com.google.firebase.FirebaseApp.getInstance (FirebaseApp.java)
      at com.google.firebase.remoteconfig.FirebaseRemoteConfig.getInstance (FirebaseRemoteConfig.java)
      at com.common.firebase.config.CommonRemoteConfig.<init> (CommonRemoteConfig.java)
      at com.common.firebase.config.CommonRemoteConfig.getInstance (CommonRemoteConfig.java)
      at com.common.firebase.config.CommonRemoteConfig.access$000 (CommonRemoteConfig.java)
      at com.messenger.util.Utils.isCallFlashSwitchEnabled (Utils.java)
      at com.messenger.util.Utils.isCallFlashEnabled (Utils.java)
      at com.callresult.CallResultService.start (CallResultService.java)
      at com.callresult.CallResultService.showCallResultUI (CallResultService.java)
      at com.callresult.CallResultService.registerPhoneStateReceiver (CallResultService.java)
```

## 2.原因
查看源码,发现完整的log应该是
```java
throw new IllegalStateException("Default FirebaseApp is not initialized in this process " + ProcessUtils.getMyProcessName() + ". Make sure to call FirebaseApp.initializeApp(Context) first.");
```
在该进程中没有调用初始化firebase导致的

## 3.解决办法
双进程Service里面有调用Remote Config的话,在之前调用
```java
FirebaseApp.initializeApp(this);
```
确保调用之前已经初始化.