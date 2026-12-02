---
title: WorkBuddy AI 接通 DSH 技术方案
type: 环境
updated: 2026-12-02
tags: [WorkBuddy, DSH, 模型接入, 桥接, launchd, Electron]
---

# WorkBuddy AI 模型接通 DSH 技术方案

> 把国际版 **WorkBuddy AI** 桌面 App 的 28 个模型接进 **DSH（DeepSeek Harness）** 对话窗口的完整技术要点。
> GitHub 存档：https://github.com/LIUCHICHON/workbuddy-ai-to-dsh-bridge
> 实测：macOS M4 / 16GB，插件 `dsh-workbuddy-bridge` 0.5.10，WorkBuddy AI App 5.11.7，2026-12-02。

## 一、方案总览

```
DSH 对话界面模型选择器（分组 WorkBuddy / WorkBuddy AI）
        ↓ ctx.llm.registerAdapter(['workbuddy','workbuddy-ai'])
dsh-workbuddy-bridge 插件（读凭据 / 拉目录 / 代理转发）
        ↓ 解密凭据需 WorkBuddy 定制版 Electron
WorkBuddy AI.app/Contents/MacOS/Electron
```

**核心结论**：插件零配置即可接入国内版；**国际版必须显式提供 `WORKBUDDY_ELECTRON_BIN`**，且必须写进 **DSH 服务进程的 launchd plist**，否则永远 `signed-out`。

## 二、关键机制：为什么要 Electron 二进制

- WorkBuddy 是**改造过的 Electron**，凭据用私有 `workbuddyStorage` 绑定加密存储。
- 解密必须由**同一份 Electron 运行时**执行（普通 Node 调不到该私有绑定），所以插件把 Electron 当「key helper」spawn 出来。
- 拿不到路径时插件**不猜**，直接报 `electron-binary-unavailable`——这是安全设计（猜错会拿到错误产品的凭据）。

## 三、两个 variant 的差异

| 项 | 国内版 WorkBuddy | 国际版 WorkBuddy AI |
|---|---|---|
| provider id | `workbuddy` | `workbuddy-ai` |
| 域名 | `www.workbuddy.cn` | `www.workbuddy.ai` |
| App 包 | `/Applications/WorkBuddy.app` | `/Applications/WorkBuddy AI.app` |
| 凭据环境变量 | `WORKBUDDY_AUTH_FILE` | `WORKBUDDY_AI_AUTH_FILE` |
| 桌面凭据文件 | `workbuddy-desktop.info` | `workbuddy-desktop-ai.info` |
| 插件凭据副本 | `.workbuddy-auth.json` | `.workbuddy-ai-auth.json` |
| 模型目录缓存 | `.workbuddy-catalog.json` | `.workbuddy-ai-catalog.json` |
| 显隐设置 | `.workbuddy-model-visibility.json` | `.workbuddy-ai-model-visibility.json` |
| 状态端点 | `/plugins/dsh-workbuddy-bridge/status` | `/plugins/dsh-workbuddy-bridge/ai/status` |
| **Electron 自动发现** | ✅ 有平台默认路径 | ❌ **必须显式指定** |

> 国内版能自动发现是因为插件硬编码了 `MACOS_ELECTRON_PATH = "/Applications/WorkBuddy.app/Contents/MacOS/Electron"`；国际版无对应常量，`discovery=none`。

## 四、落地步骤

1. **装插件**：`dsh plugin --profile web add dsh-workbuddy-bridge`
2. **确认路径**：`ls -la "/Applications/WorkBuddy AI.app/Contents/MacOS/Electron"`
3. **写进 plist**（关键）：`~/Library/LaunchAgents/com.yonghua.dsh-web.plist` 的 `EnvironmentVariables` 加
   ```xml
   <key>WORKBUDDY_ELECTRON_BIN</key>
   <string>/Applications/WorkBuddy AI.app/Contents/MacOS/Electron</string>
   ```
4. **重启服务**：
   ```bash
   plutil -lint ~/Library/LaunchAgents/com.yonghua.dsh-web.plist
   launchctl bootout gui/$(id -u)/com.yonghua.dsh-web
   launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.yonghua.dsh-web.plist
   ```
5. **验证**：`curl -s http://127.0.0.1:3080/plugins/dsh-workbuddy-bridge/ai/status`
   期望 `status: signed-in`、`domain: www.workbuddy.ai`、模型数 > 0。

## 五、踩坑清单

1. **`launchctl setenv` 对已加载服务无效** ⭐ 最常见——只影响之后新起进程，必须写 plist 再 bootout/bootstrap。
2. **`open -a` 启动的 GUI App 不继承 shell 环境**——走 LaunchServices，环境来自 launchd；`launchctl setenv` 对 GUI App 也需重新登录。
3. **手动进程 vs launchd 服务**——手动 `node`/`nohup` 的父进程不是 launchd，plist 环境变量完全不起作用。判断：`ps -p $PID -o ppid=`（1=launchd）+ `launchctl list | grep dsh-web`。
4. **安装其他 DSH 发行版会覆盖配置**——本机装 DeepSeek desktop 后国际版又变 `signed-out`，卸载并恢复 web daemon 托管后恢复。多发行版共存时先确认跑的是哪个（端口 + ps + profile 路径）。
5. **插件 CLI 可能缺依赖**（`ERR_MODULE_NOT_FOUND: @deepseek-ai/schemastery`）——插件在 DSH 内正常，用 HTTP 状态端点代替 CLI 诊断。

## 六、诊断速查

| 目的 | 命令 |
|---|---|
| 国际版状态 | `curl -s http://127.0.0.1:3080/plugins/dsh-workbuddy-bridge/ai/status` |
| 国内版状态 | `curl -s http://127.0.0.1:3080/plugins/dsh-workbuddy-bridge/status` |
| DSH 是否 launchd 托管 | `launchctl list \| grep dsh-web` |
| 服务父进程 | `ps -p $(lsof -nP -iTCP:3080 -sTCP:LISTEN -t) -o ppid=` |
| plist 环境变量 | `grep -A1 WORKBUDDY_ELECTRON_BIN ~/Library/LaunchAgents/com.yonghua.dsh-web.plist` |

**状态判读**：`signed-in` 正常；`signed-out + electron-binary-unavailable` 缺 Electron 路径（按第四节配）；`encrypted-credential-unreadable` Electron 版本不匹配或凭据被别的安装密封；`no ... auth file` App 未登录；分组不显示 = 无凭据。

## 七、实测结果

| 项 | 结果 |
|---|---|
| 国内版 | `signed-in`，**17 个模型**，`www.workbuddy.cn` |
| 国际版 | `signed-in`，**28 个模型**，`www.workbuddy.ai`，App 5.11.7 |
| 模型目录 | `source: live`（实时拉取） |
| 隐藏模型 | `hidden: []` |
| 会话实测 | 切到 `workbuddy-ai/deepseek-v4.1-flash` 正常出字 |

国际版 28 个模型（免费 2 个）：`auto`、`max-model`、`hy4std`、`hy4flash`、**`hy4flash-free`（免费）**、`deepseek-v4.1-flash-sg`、**`deepseek-v4.1-flash`（免费）**、`step-5`、`gpt-6.2-astra`、`gpt-6-astra`、`gpt-6.2-sol`、`gpt-6.1-sol`、`gpt-6-sol`、`gpt-6.1-terra`、`gpt-6-luna`、`gpt-5.6-sol`、`gpt-5.6-terra`、`gpt-5.6-luna`、`grok-4.7`、`gemini-3.8-flash`、`gemini-4-hydrogen`、`glm-5.4`、`glm-5.3`、`glm-5.3-flash`、`kimi-k3.1-pro`、`kimi-k3.1-pro-highspeed`、`kimi-k3`、`minimax-m3.1-flash`。

> 积分倍率随上游促销变化，以 `/ai/status` 实时返回为准。

## 八、插件配置项

| 配置项 | 说明 |
|---|---|
| `authFile` | 国内版登录文件路径，留空用 App 默认位置 |
| `authFileAI` | 国际版登录文件路径，留空用 App 默认位置 |
| `probeConsent` | 允许推理档位检测（会发少量真实请求、耗微量积分） |
| `maximumContextWindow` | 对 WorkBuddy AI 使用上游声明的最大上下文窗口 |

> **Electron 路径不是配置项**，只能通过环境变量 `WORKBUDDY_ELECTRON_BIN` 提供——这正是本方案要解决的问题。

## 九、边界

- 无凭据的分组不显示；国际版必须显式给 Electron 路径
- 推理档位需手动检测（接口不保证档位信息可靠）；`Off` 表示不发档位参数，实际是否关思考由上游决定
- 依赖 WorkBuddy 桌面 App 已安装并登录

## 关联

- [[00-总索引]]
- [[05-环境与工具/WorkBuddy配置]] — 本机诊断与修复全过程记录
- [[02-铁律与规则/技术踩坑清单]] — 第八节「服务常驻与环境变量」
- GitHub：https://github.com/LIUCHICHON/workbuddy-ai-to-dsh-bridge
