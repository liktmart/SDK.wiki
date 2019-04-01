###SDK下载地址
链接: https://pan.baidu.com/s/1Z9SDuzPofqI6Bjhtd_XJEg 提取码: s9mx 复制这段内容后打开百度网盘手机App，操作更方便哦



> ### iOS SDK 集成步骤

* 在工程中的Frameworks中加入 `MGSVController.framework`。
* 在工程的 `info` 中增加 `App Transport Security Settings` 下增加 `Allow Arbitary Loads`, 设置为YES。
* 在工程中 `Build Settings` 的 `other link flags` 中增加 `-ObjC` 和 `-lstdc++`


### 使用示例

#### SDK 鉴权

建议在应用启动时调用 SDK 初始化接口，完成 app 身份合法性验证工作，否则无法成功获取播放地址。其中token的获取需要app将bundleid给播放器开发组，由开发组生成token给应用。

```java
static NSString* const TOKEN = @"hYZRf9YFShJY51irwnef/yUvSt2FQcgaD/EI2L5UT8deNlgjHaDSG+gjbzvag1Mdw0Z+XkTfrbAmF9wBts/YW/xuMh0ljM/FDWVYdPGliSp7N2OiZzKQkFlSHjYcadvupbdAwR4ow3V26su1MZjGE+elPqJcLQ2VlUkTKNs8SdY=";
BOOL ret = [MGSVAuthenticator initSDK:INVALID_TOKEN withMcnToken:DEFAULT_MCN_TOKEN withChannelId:DEFAULT_CHANNELID];
```

#### 获取播放地址

至少需要设置如下的key。MGSVSDK\_ACCESS\_ID\_KEY, MGSVSDK\_CHANNEL\_ID\_KEY, MGSVSDK\_PROGRAM\_ID\_KEY, MGSVSDK\_MEDIA\_CODE\_RATE\_KEY。

示例代码如下：

```java
    NSMutableDictionary *params = [[NSMutableDictionary alloc] init];
    [params setObject:DEFAULT_ACCESSID forKey:MGSVSDK_ACCESS_ID_KEY];
    [params setObject:DEFAULT_CHANNELID forKey:MGSVSDK_CHANNEL_ID_KEY];
    [params setObject:@"3" forKey:MGSVSDK_ID_TYPE_KEY];

    if (self.programPicker.text && ![self.programPicker.text isEqualToString:@"节目id"]) {
        [params setObject:self.programPicker.text forKey:MGSVSDK_PROGRAM_ID_KEY];
    }

    NSString *rateString = self.ratePicker.text;
    if ([_dictRate objectForKey:rateString]) {
        [params setObject:[_dictRate objectForKey:rateString] forKey:MGSVSDK_MEDIA_CODE_RATE_KEY];
    }

    [MGSVContentProvider getVideoPlayUrl:params
                             withTimeout:4
                                 success:^(NSString *programId, NSString *videoRate, NSString* playbackUrl) {
                                     [self.urlResLabel setText:playbackUrl];
                                 }
                                faild:^(NSString *programId, NSString *videoRate, NSString* errDesc) {
                                    [self.urlResLabel setText:errDesc];
                                   }];
```

#### 登录接口

登录接口有使用电话号码登录和第三方用户名登录。

使用电话号码登录示例代码如下：

`[MGSVAuthenticator userLoginWithPhoneNumber:@"13671832429"];`

使用第三方登录的示例代码如下：

`[MGSVAuthenticator userLoginWith3rdUserId:@"dengjun_migu"];`

