# Logg
这是一个 Android 轻量级简单易用的Log组件

[![](https://img.shields.io/badge/GitHub%20Pages-HOME-red.svg)](https://designqu.github.io/)  
[![Build Status](https://travis-ci.org/RockyQu/Logg.svg?branch=master)](https://travis-ci.org/RockyQu/Logg)
[![Codacy Badge](https://api.codacy.com/project/badge/Grade/11369b4297bc49e18e8f5d30d7ad552c)](https://www.codacy.com/app/DesignQu/Logg?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=DesignQu/Logg&amp;utm_campaign=Badge_Grade)
[![](https://img.shields.io/badge/License-Apache%202.0%20-orange.svg)](https://github.com/DesignQu/Logg/blob/master/LICENSE.md)
[![](https://img.shields.io/badge/API-14%2B-brightgreen.svg)](https://android-arsenal.com/api?level=14)
[![](https://img.shields.io/github/release/RockyQu/Logg.svg)](https://github.com/RockyQu/Logg/releases) 
<a href="http://www.methodscount.com/?lib=com.logg%3ALogg%3A1.5.1"><img src="https://img.shields.io/badge/Methods and size-296 | 29 KB-e91e63.svg"/></a>

## Features  
- [x] 支持所有基本数据类型、数组、Map、List、Bundle、Intent、Reference、Throwable、Collection  
- [x] 支持Json、XML格式化  
- [x] 支持全局 Tag 
- [x] 兼容 Android Studio 3.1.0 的 Logcat 显示错行问题
- [x] 支持 Debug、Release 模式
- [x] 不依赖任何第三方框架，纯原生编写  
- [x] 自定义解析器，当输入类型无法满足需求时或无法解析时，可实现 Parser 接口重写方法来添加自定义解析器  
- [x] 支持添加拦截器，添加拦截器后它会在最终打印输出前进行拦截处理，可以对日志信息进行重构处理  
- [x] 支持添加全局回调，在不影响底层输出的情况下，所有信息会回调至全局接口里，可以在这里按各种级别类型保存你需要的信息到文件中

## Screenshots
![screenshots](https://github.com/RockyQu/Logg/blob/master/ImageFolder/screenshots.png "screenshots")

## Download
Gradle:
```
compile 'me.tool:Logg:1.6.0'
```

## History
[UpdateLog](https://github.com/RockyQu/Logg/releases)   

## Feedback
* Project  [Submit Bug or Idea](https://github.com/RockyQu/Logg/issues)   

## Thanks
[LogUtils](https://github.com/pengwei1024/LogUtils)  
[DarksLogs](https://github.com/liulhdarks/darks-logs)

## About Me
* Email [250533855@qq.com](250533855@qq.com)  
* Home [https://designqu.github.io](https://rockyqu.github.io)  
* GitHub [https://github.com/RockyQu](https://github.com/RockyQu)  

## License
```
Copyright 2018 RockyQu

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
