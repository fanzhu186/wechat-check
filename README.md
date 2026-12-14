# 群消息核对

在 Android 手机上核对微信群通知和自己导入的聊天记录。支持本机摘要、按昵称统计和图文对照。独立开发的测试工具，与微信及腾讯无隶属关系。

## 安装与更新

Android 11 及以上 · 无需 Root

**[查看最新发布](https://github.com/fanzhu186/wechat-check/releases/latest)**　·　[下载 1.6 安装包](https://github.com/fanzhu186/wechat-check/releases/download/v1.6/wechat-check-1.6.apk)　·　[校验值](https://github.com/fanzhu186/wechat-check/releases/download/v1.6/wechat-check-1.6.apk.sha256)

### 用 Obtainium 接收更新

在已安装 Obtainium 的安卓手机上，[点此添加「群消息核对」](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22cn.local.wxcheck%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Ffanzhu186%2Fwechat-check%22%2C%22author%22%3A%22fanzhu186%22%2C%22name%22%3A%22%E7%BE%A4%E6%B6%88%E6%81%AF%E6%A0%B8%E5%AF%B9%22%7D)，核对包名 `cn.local.wxcheck` 后确认。若网页未能打开应用，在 Obtainium 的「添加应用」里粘贴下面的仓库地址即可。

```text
https://github.com/fanzhu186/wechat-check
```

由 Obtainium 联网检查更新。已经安装 1.6 的用户添加后无需重装。今后有新版时，可在 Obtainium 中按提示更新。

更新会结束正在进行的测试，请先保存需要保留的临时图文。已有旧版时直接覆盖安装即可。如系统提示签名不一致，请停止安装，保留原应用和数据。

## 使用方法

- **核对聊天记录**　在微信中多选消息，转发到「群消息核对」，或从首页选择本地 ZIP 或 TXT。核对图片时需要包含图片文件的 ZIP。
- **测试通知**　按需开启通知使用权，输入要核对的群名，确认开始测试。收到群消息后点「停止并保留本轮」，在数字报告中查看结果。通知可能合并或遗漏，统计结果只反映本次收到的通知。
- **核对通知图片**　1.6 可检查通知是否带有预览图。只有「[图片]」文字时无法还原原图。可在清空本轮前导入同一时段的聊天记录，手动核对补图候选。

## 隐私与校验

应用未申请联网权限。导入文件和本机摘要无需开启通知使用权。通知使用权允许应用接触设备上的通知，仅在需要测试时授予，用完可在系统设置中关闭。请只处理有权查看的内容，勿在公开反馈中附上聊天记录或带隐私的截图。

- 包名 `cn.local.wxcheck`
- 签名证书 SHA-256 `a883d5df01dbd55a2a65cec04a7e4660406a1331bdc8fc21981c61c8203ea42e`
- 1.6 安装包 SHA-256 `8b297fdbce41e9da2447f925d98ba4632f6b01c327c80ca3092374bbc355c1d7`
