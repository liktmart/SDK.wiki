### SDK下载地址
 链接: https://pan.baidu.com/s/1Z9SDuzPofqI6Bjhtd_XJEg 提取码: s9mx

### Android SDK 集成步骤

SDK 包括两个个 AAR 文件\(mgsvcontrollerlib-release\_sec.aar、javadish.aar\)和一个jar 文件 \(migusqm-sdk.jar\)。以 Android Studio 开发环境为例，介绍使用步骤如下：

1. 在工程使用本 SDK 的 module 同级目录建立文件夹 libs;

2. 将 mgsvcontrollerlib-release.aar、javadish.aar、 migusqm-sdk.jar 拷贝到 libs 文件夹下；

3. 编辑模块目录下的`build.gradle`文件，添加如下语句：

```
android {
    ...
    packagingOptions{
        doNotStrip "*/armeabi-v7a/libmcnprivacyobscure.so"
        doNotStrip "*/armeabi-v7a/libmcnnativesign.so"
        doNotStrip "*/armeabi/libmcnprivacyobscure.so"
        doNotStrip "*/armeabi/libmcnnativesign.so"
    }
}
repositories {
    flatDir {
        dirs 'libs'
    }
}

dependencies {
    implementation (name: 'javadish', ext: 'aar')
    implementation (name: 'mgsvcontrollerlib-release_sec', ext: 'aar')
    implementation files('libs/migusqm-sdk.jar')
}
```

如果应用打包时开启代码混淆，需要在代码混淆策略文件中添加如下语句，keep sdk包名下的类名和方法名

```js
-dontwarn cn.cmvideo.xlncz.javadish.**
-keep class cn.cmvideo.xlncz.javadish.** {*;}
-dontwarn com.mgsvsdk.controller.**
-keep class com.mgsvsdk.controller.** {*;}
-dontwarn com.bangcle.andJni.**
-keep class com.bangcle.andJni.** {*;}
-dontwarn com.cmvideo.analitics.**
-keep class com.cmvideo.analitics.** {*;}
```

### 使用示例

#### SDK 鉴权

建议在应用启动时调用 SDK 初始化接口，完成 app 身份合法性验证工作，否则无法成功获取播放地址。

```java
public class DemoApplication extends Application {
    @Override public void onCreate() {
        super.onCreate();
        MGSVAuthenticator.initSDK(this, TOKEN, DEFAULT_MCN_PASSWORD, DEFAULT_CHANNELID);
    }
}
```

#### 获取播放地址

```java
 Map<String, String> videoParams = new HashMap<>();
    videoParams.put(ACCESS_ID_FILED, DEFAULT_ACCESSID);
    videoParams.put(CHANNEL_ID_FIELD, DEFAULT_CHANNELID);
    videoParams.put(PROGRAM_ID_FIELD, prodId);
    videoParams.put(MEDIA_CODE_RATE_FIELD,  bitrate);
    MGSVContentProvider.getVideoPlayUrl(videoParams, new MGSVGetPlayUrlHandler() {
        @Override
        public void onSuccess(String programId, String videoRate, String playbackUrl) {
            Log.i(TAG, "get play url onSuccess, prog= " + programId + ", rate= " + videoRate + ", playurl= " + playbackUrl);
       }

        @Override
        public void onFail(String programId, String videoRate, String errDesc) {
            Log.i(TAG, "get play url onFail, result= " + errDesc + "prog= " + programId + ", rate= " + videoRate);
        }
    });
}
```
