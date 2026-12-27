---
name: urnetwork-free-setup
description: Configure an existing or new URnetwork Free account through the official web app and Chrome extension. Use when a user asks an agent to set up URnetwork on their own device, confirm free quota, or add another device without changing their existing network tools.
---

# URnetwork 免费网络配置

## 目标

用用户自己的账号，通过官方渠道完成 URnetwork Free 注册/登录、浏览器扩展安装与绑定，并报告真实状态。不要把安装成功等同于线路稳定、住宅 IP 或无限流量。

## 先核实

- [免费套餐](https://ur.io/docs/free-vpn)、[官方安装入口](https://ur.io/install)、[浏览器配置](https://ur.io/docs/getting-started-browser)、[隐私政策](https://ur.io/privacy) 和 [FAQ](https://ur.io/docs/faq)。
- 2026-12-27 核实：免费套餐每天 30 GiB（账户共享，不累计，UTC 00:00 刷新），最多 2 台设备同时连接，1 个 HTTPS 托管代理；无需绑卡、无需提供带宽。具体权益以当前官网和真实控制台为准。
- 免费版不保证住宅出口；Chrome 扩展不是全设备 VPN。账户及使用统计会被保留，扩展不在公开协议审计范围内。不要承诺匿名、固定 IP 或无风险。

## 操作流程

1. 确认要配置的设备、浏览器及账号。优先选择用户指定设备上的浏览器；内置/远程浏览器与用户的 Chrome 可能不是同一个会话。已有 URnetwork 账号就使用同一账号，避免重复注册。
2. 打开 https://ur.io/app，选择 Sign in with URnetwork。用户明确选择后使用 Google 等官方登录方式。若出现新账号创建或条款，阅读并向用户确认；不接受不必要的推广订阅，不绑定付款方式、不升级付费计划。不要请求、记录或输出密码、种子短语、验证码、API 密钥，也不要把它们写进日志或仓库。验证码、额外权限和需要用户参与的登录由用户在正规页面完成。
3. 完成登录后检查控制台实际显示 Free、每日余额与当前账号。若网页加载空白，等待或刷新一次；不要重复创建账号。
4. 浏览器模式优先官方商店：Chrome 扩展 [URnetwork](https://chromewebstore.google.com/detail/urnetwork/kpnklgbgjkihebbieiggfeokkddjbkfb)，开发者 BringYour, Inc. 从官网安装页交叉核对。扩展可以读取和修改所有网站的数据；接受权限前说明风险，请用户确认安装到哪个浏览器配置文件。也可以选择独立浏览器配置文件以减少敏感页面暴露。
5. 安装完成后，检查 Chrome 显示“已添加到 Chrome”。回到同一 Chrome 配置文件的 https://ur.io/app 登录；如网页显示扩展已安装但未登录，选择 “Set up extension to use your network” / 设置扩展以使用你的网络。确认网页显示扩展已检测到并已登录。不要把其他浏览器中的登录状态当作 Chrome 的登录状态。若扩展提供 SSO 登录，优先官方网页绑定；不要截取或复制长期会话凭据。
6. 保持 Provide（带宽共享）关闭 / Never。安装或绑定本身不代表同意开始代理全浏览器流量。除非用户明确要求立即连接并了解可能影响该配置文件所有标签页，保持断开；不修改 Clash、系统代理、DNS、路由、防火墙或其他已有网络工具，不关闭安全防护。用户如要求原生应用，另从 https://ur.io/install 核实官方来源、签名与权限；对不可验证的软件停止并说明。
7. 若用户明确要求网络验证，在授权的时间和浏览器中用官方 https://ur.io/ip 检查连接状态，不读取或记录个人真实 IP；仅短时访问一个公开普通页面确认可用性，随后按用户约定断开或保持连接。不得绕过网站安全警告、限制或服务条款。跨设备复用时使用同一登录方式，遵守官方连接及额度限制。

## 验收与退出

报告：目标设备与浏览器、账号是否登录（无需披露身份）、Free 套餐实际余额、扩展已安装/已绑定、是否连接、是否测试成功、是否开启带宽共享。遇到安装失败或授权阻塞时说明具体原因，最多在同一官方渠道合理重试一次；不要通过第三方脚本、非官方安装包、自动注册批量账户或其他手段绕过限制。

本 Skill 仅为用户授权的官方客户端配置工作流，不包含可执行脚本、分享码、代理地址、账号数据或承诺可用线路。
