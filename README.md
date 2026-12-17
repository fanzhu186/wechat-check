# 群消息核对·新版

在安卓手机上核对微信群通知和自己导入的聊天记录，支持图片对照、按昵称统计和本机摘要。独立开发，与微信及腾讯无隶属关系。

**[添加到 Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22cn.local.wxcheck.mobile%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Ffanzhu186%2Fwechat-check%22%2C%22author%22%3A%22fanzhu186%22%2C%22name%22%3A%22%E7%BE%A4%E6%B6%88%E6%81%AF%E6%A0%B8%E5%AF%B9%C2%B7%E6%96%B0%E7%89%88%22%7D)**　·　[最新版本](https://github.com/fanzhu186/wechat-check/releases/latest)　·　[下载 1.9 安装包](https://github.com/fanzhu186/wechat-check/releases/download/v1.9/wechat-check-1.9.apk)　·　[校验值](https://github.com/fanzhu186/wechat-check/releases/download/v1.9/wechat-check-1.9.apk.sha256)

适用于 Android 11 及以上，无需 Root。应用不申请联网权限，更新由 Obtainium 检查。

## 从旧版切换

从 1.9 起，本仓库发布「群消息核对·新版」，包名为 `cn.local.wxcheck.mobile`。1.7 和 1.8 试用版使用其他包名与签名，不能直接覆盖更新。已有 1.9 时无需重新安装。

1. 如果 Obtainium 里仍在跟踪旧包 `cn.local.wxcheck`，先移除旧的跟踪条目。保留手机上的应用和数据。
2. [添加新版订阅](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22cn.local.wxcheck.mobile%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Ffanzhu186%2Fwechat-check%22%2C%22author%22%3A%22fanzhu186%22%2C%22name%22%3A%22%E7%BE%A4%E6%B6%88%E6%81%AF%E6%A0%B8%E5%AF%B9%C2%B7%E6%96%B0%E7%89%88%22%7D)，核对包名后确认。如果未跳转，在 Obtainium 的「添加应用」中粘贴下方仓库地址。
3. 打开新版，按需授予通知使用权。旧版不用时可关闭它的通知使用权。旧版历史不会自动迁移，先确认没有需要保留的记录，再决定是否卸载旧版。

```text
https://github.com/fanzhu186/wechat-check
```

后续升级沿用 1.9 的包名与签名。更新前请保存需要的临时结果，安装会结束进行中的测试。

## 1.9 使用方法

- **验证单图**　在首页点「验证单图读取」，或从相册分享一张图片到本应用。无需通知使用权。只有手动补入的图片会在本轮临时保留。
- **核对聊天记录**　在微信中多选消息，转发到「群消息核对·新版」，或选择本地 ZIP 或 TXT。批量核对图片需要带图片附件的 ZIP。
- **测试群通知**　开启新版的通知使用权，输入群名并确认开始测试。收到消息后点「停止并保留本轮」。通知可能合并、延迟或遗漏，统计只反映本轮收到的通知。
- **核对图片**　只有「[图片]」占位文字时无法恢复原图。可点「查看通知图片」为指定条目选图，也可导入同一时段的聊天 ZIP。手动补图与通知预览分开统计。
- **反馈问题**　点「只看数字报告」再点「复制数字报告」，不会复制群名、昵称、原文或图片。

## 隐私与校验

仅处理有权查看的内容。系统通知使用权可接触多种应用的通知，请按需授予。导入和摘要无需该权限。请勿在公开反馈中附带私人聊天记录和截图。

- 新版包名 `cn.local.wxcheck.mobile`
- 签名证书 SHA-256 `1f0589fba736354a91a2de62a5e886e7d8e602e85d6e803ea61057cab3264764`
- 1.9 安装包 SHA-256 `403b08f8833c64d44e76358a754e0335d80820aa5a6fd1f4233b23bfeaa6c000`
