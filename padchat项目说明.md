Padchat项目提供基于微信ipad协议的个人微信号操作接口。

目前维护的方案分为本地协议服务程序(`padchat-exe`)+ `padchat-sdk`两部分。
前者实现对微信协议的封装，对外提供基于websocket通讯的操作接口。后者是使用nodejs开发的对接代码包，封装ws通讯及各接口的调用及数据处理。

两者需要结合使用，如果使用非nodejs语言开发，可自行参考`padchat-sdk`编写其他语音的sdk实现。

padchat-sdk项目地址： https://www.github.com/binsee/padchat-sdk

线上测试接口：`ws://52.80.182.103:7777`