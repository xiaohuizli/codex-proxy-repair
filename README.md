# Codex Proxy Repair

排查 Codex 桌面端、CLI 和 IDE 中的反复重连、WebSocket 超时和 HTTP 回退。适用于 macOS、Windows、Linux，也会区分 WSL、容器与宿主机的网络环境。

This Chinese-language skill helps Codex diagnose repeated reconnects, WebSocket timeouts and HTTP fallback across system proxies, PAC, VPNs and TUN interfaces.

## 安装到 Codex

安装前可先查看 [Skill 指令](skills/codex-proxy-repair/SKILL.md)。使用已安装 Node.js 和 npm 的终端执行

```sh
npx skills add xiaohuizli/codex-proxy-repair --skill codex-proxy-repair -a codex -g
```

## 使用

先在 Codex 新会话中做只读诊断。

```text
$codex-proxy-repair 只检查 Codex 为什么反复重连，不修改任何配置。
```

如果希望 Codex 直接处理问题，可使用以下请求。

```text
$codex-proxy-repair 排查并修复 Codex 连接超时，报告修改内容、备份位置和两次复测结果。
```

## 工作范围

- 根据进程、端口、路由和日志判断实际连接路径。无需指定代理品牌或端口。
- 仅在目标版本支持且对照测试有效时，才考虑启用 `respect_system_proxy`。已有 VPN 或 TUN 时先确认实际路由。
- 授权修复后先备份，再调整 Codex 自身配置。保留系统代理、节点、登录状态和历史会话。
- 真实模型复测可能消耗使用额度。若仅验证了 CLI，桌面端会单独标记为待验证。

安装只会添加指令。执行诊断需要一个能够接收请求并访问故障环境的 Codex 会话。
