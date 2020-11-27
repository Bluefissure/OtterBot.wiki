# mcl (mirai console loader) + onebot-mirai

### 搭建与配置

1) 下载并安装[`jre (Java SE Runtime Environment 11)`](https://adoptopenjdk.net/releases.html)

2) 下载[mcl](https://github.com/iTXTech/mirai-console-loader) 与 [onebot-mirai](https://github.com/yyuueexxiinngg/onebot-kotlin/releases)

3) 解压mcl，并运行mcl.cmd (也可以在该目录下打开cmd或powershell，运行`java -jar mcl.jar`或` ./mcl`指令)。等待其生成相关文件并关闭mcl。将`onebot-mirai-x.x.x-all.jar`放入目录`.\plugins`。

4) 重启mcl，从网站下载配置文件，客户端选择`Mirai`，下载替换`.\config\OneBot\settings.yml`。

5)  保存后在控制台输入 `login QQ账号 QQ密码` 并回车，进行登录即可。        

### 自动登录与登录协议

自行更改`.\config\Console`目录下的`AutoLogin.yml`文件


### 日志

新版`console`内置了简单修改日志打印等级的配置, 因此弃用自定义`Logger`

- `OneBot`配置项中`debug`项作废, 修改此项不会产生任何作用
- 开启Debug打印的配置请修改`console`本身的配置, 位于`config/Console/Logger.yml`
  - 可将`defaultPriority: INFO`修改为`defaultPriority: DEBUG`或以上开启所有**mirai及所有插件**的Debug日志输出
  - **或在`loggers`项下新增`OneBot: DEBUG`或以上单独开启本插件的Debug日志输出**