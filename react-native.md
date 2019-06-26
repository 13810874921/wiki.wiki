## 开发环境：
- windows Android

## 准备篇：
- 1.node  注意 Node 的版本必须大于等于 10
- 2.JDK1.8
- 3.react-native-cli 
```
   npm install -g react-native-cli

```
- 4.Android Studio
### 环境变量配置

```
  JAVA_HOME环境变量配置
  
  1. JAVA_HOME指明JDK安装路径，就是刚才安装时所选择的路径D:\java\jdk1.5.0_08，此路径下包括lib，bin，jre等文件夹
  2. Path使得系统可以在任何路径下识别java命令，设为：%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin（%JAVA_HOME%\jre\bin可不配置）
  3. CLASSPATH为java加载类(class or lib)路径，只有类在classpath中，java命令才能识别，设为：
     .;%JAVA_HOME%\lib\dt.jar;%JAVA_HOME%\lib\tools.jar (要加.表示当前路径)
     ，其中%JAVA_HOME%就是引用前面指定的JAVA_HOME；
  
```
```
   ANDROID_HOME环境变量配置
   1. ANDROID_HOME安装路径，C:\Users\yanhua\AppData\Local\Android\Sdk
   2. Path设置为：C:\Users\yanhua\AppData\Local\Android\Sdk\platform-tools

```
### 安装Android SDK
- Tools/Android SDK Tools
- Tools/Android SDK Platform-tools
- Tools/Android SDK Build-tools (23.0.1)（这个必须版本严格匹配23.0.1）  ***
- Android 6.0 (API 23)/SDK Platform (1)
- Extras/Android Support Library
- Extras/Android Support Repository

### 创建项目
```
   react-native init AwesomeProject
```

### 使用Android真机
```
   https://reactnative.cn/docs/running-on-device/
```

### 运行package
```
react-native start
```
> 查看打包后的版本： http://localhost:8081/index.bundle?platform=android

### 使用Android模拟器

> AVD Manager
> Create Virtual Device

### 运行
- 保持package开启
- 执行 
```
   react-native run-android
```


## 参考资源
- 1.安装视频https://ke.qq.com/webcourse/index.html#course_id=197101&term_id=100233637&taid=1220874518856173&vid=d1417tgg1ez
- 2.安装文档：http://bbs.reactnative.cn/topic/10/%E5%9C%A8windows%E4%B8%8B%E6%90%AD%E5%BB%BAreact-native-android%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83
- 3.安装文档：https://www.cnblogs.com/xiadewang/p/7820377.html
- 4.常见问题：https://www.cnblogs.com/jingmo0319/p/5781878.html
- 5.环境变量：https://blog.csdn.net/github_40018627/article/details/78997938