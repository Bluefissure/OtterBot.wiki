## 申请机器人
在QQ群内发送 
```
http://web.qun.qq.com/qunrobot/data.html?robot_uin=2854196399&_wwv=128&_wv=3
```
弹出以下窗口点击“添加到群聊”
![](https://i.loli.net/2020/04/14/Wlh3grexiYSbNq6.png)

## 设置Webhook
点击群机器人，进入推送消息，申请Webhook：
![](https://i.loli.net/2020/04/14/Y2fPl3QtCAsbeEd.png)
![](https://i.loli.net/2020/04/14/8UgFYTHCtIQsDGk.png)

## ACT上报
Triggernometry中添加“General JSON Operation”（将JSON负载发送到端点）动作：
- Endpoint URL为设置界面申请的Webhook
- Payload格式为：
```
{"content": [{"type": 0, "data": "文本消息测试"}] }
```
目前貌似只支持文本消息，而且连接会被吃掉。
（不能发色图的机器人是屑机器人）