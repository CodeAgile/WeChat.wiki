## CodeAgile WebChat
简称 CAW，CAW 提供了微信基础服务和 api 封装类库。

## CWA 工程结构
* Apis
 * `CodeAgile.WeChat.WeChatApis` - 封装微信服务器端 api
* Framework
 * `CodeAgile.WeChat.WeChatEntities` - 数据库实体类
 * `CodeAgile.WeChat.WeChatFramework` - 基础类库
* Services
 * `CodeAgile.WeChat.WeChatService` - 微信基础服务，刷新 access token 和 jsapi ticket
 * `CodeAgile.WeChat.WeChatServiceSetup` - 微信基础服务安装程序