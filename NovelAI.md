如果不搭建只可使用官方 API （需要将 `generate` 改为 `official_generate`，并且不支持提供 image）

## 搭建后端

目前只测试了原版 API， webui 的 API 格式不一定兼容。

### Colab 白嫖

1. 准备个 Google 账号，登录，访问 [Colab](https://colab.research.google.com/drive/1QWex3orO-RwxYL2l2E2Fh8KRenFIKTYn?usp=sharing)，依次执行步骤 1. 2. 5.
2. 运行 5. 之后找到 log 中的 cloudflare 网址，复制下来。![quicker_b41e4134-bbce-4057-b5b6-2e4d6d00e9d9.png](https://vip2.loli.io/2022/10/18/DoAqZuiltzULbc2.png)
3. 私聊领养的机器人 `/bot novelai api 复制的网址` 设置后端 API
4. 私聊领养的机器人 `/bot novelai group 群号1,群号2,群号3` 设置可用群

### 本地自建
1. 参考 Colab 中的脚本自建。
2. 将外网能够访问的 IP 或者域名复制下来。
3. 同上
4. 同上

## 使用

```
/novelai generate
<prompt>
<*negative>
<*seed>
<*image>
```

通过换行分割，其中参数：
- prompt：炼图咒语
- negative：负面词汇（可选）
- seed：随机种子（可选）
- image：image2image（可选）

## 碎碎念

显卡资源很贵，獭爹的獭的 API 不定时开启，随便玩玩差不多得了（x
