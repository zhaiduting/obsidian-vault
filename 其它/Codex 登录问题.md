### 先解决浏览器

如果浏览器无法登录 chatGPT 账号，访问 https://browserleaks.com/ip 看看 `IP Address` 是否在国内，再看 `WebRTC Leak Test` 和 `DNS Leak Test` 这两项的测试结果。

使用谷歌插件 `WebRTC Leak Prevent` 尝试解决 `WebRTC` 问题；
在谷歌浏览器里 `设置 » 隐私与安全 » 安全 » 使用安全 DNS » 选择 DNS 提供商 » Google (Pulic DNS)` 尝试解决 `DNS` 问题。

清除浏览器历史及 cookie 后重启浏览器，在 `MCLite` 的 `zashboard` 中切换访问节点……结果仍未奏效。

最后很意外，启用浏览器的 `Ghelper` 插件后轻轻松松解决了登录问题。关闭此插件后，路由器的 `MCLite` 仍然可以正常打开 chatGPT 页面。

### Codex Cli 登录问题

使用 chatGPT 账号登录 Codex

### 导出登录凭证到 Win11

找到凭证文件

```sh
~ > ls -la ~/.codex/auth.json
-rw-------  1 zdt  staff  4313 12月  9 01:15 /Users/zdt/.codex/auth.json
```

将这个 `auth.json` 文件复制到 Windows 11 的 `$env:USERPROFILE\.codex\auth.json`（即 `C:\Users\<你的Windows用户名>\.codex\auth.json`），此时打开 `chatGPT` 桌面程序就可以直接进入已登录状态。
