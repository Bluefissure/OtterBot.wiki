## Github Webhook

### 配置URL

方法与[ACT联动](<https://github.com/Bluefissure/FFXIVBOT/wiki/ACT%E8%81%94%E5%8A%A8#%E9%85%8D%E7%BD%AEurl>)中的配置方法相同。

### 配置Github Webhook

在项目的`Settings->Webhooks`中新建Webhook，Payload URL中填写上述URL，Content Type选择`application/josn`，Secret留空。

在下面的events选择中，可选择只推送push，或自定义需要上报的内容，目前支持的事件如下：

- Forks
- Wiki
- Pull requests
- Pushes
- Stars

