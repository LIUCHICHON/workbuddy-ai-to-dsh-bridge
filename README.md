# WorkBuddy AI 模型接通 DeepSeek Harness 技术方案

> 把国际版 **WorkBuddy AI** 桌面 App 的 28 个模型接进 **DeepSeek Harness (DSH)** 对话窗口的完整技术要点、踩坑与落地步骤。
>
> 实测环境：macOS（Apple M4 Mac mini / 16GB）、DSH `@deepseek-ai/dsh`、插件 `dsh-workbuddy-bridge` 0.5.10、WorkBuddy AI App 5.11.7。
> 验证日期：2026-12-02。

---

## 一、方案总览

```
┌─────────────────────────────┐
│  DSH 对话界面 · 模型选择器   │
│  分组：WorkBuddy / WorkBuddy AI │
└──────────────┬──────────────┘
               │ ctx.llm.registerAdapter(['workbuddy','workbuddy-ai'])
┌──────────────▼──────────────┐
│  dsh-workbuddy-bridge 插件   │
│  · 读取 App 登录凭据         │
│  · 拉取模型目录 (catalog)    │
│  · 代理转发 chat 请求        │
└──────────────┬──────────────┘
               │ 解密凭据需要 WorkBuddy 定制版 Electron
┌──────────────▼──────────────┐
│ WorkBuddy AI.app (国际版)    │
│ /Applications/WorkBuddy AI.app│
│   Contents/MacOS/Electron    │
└─────────────────────────────┘
```

**核心结论**：插件本身零配置即可接入国内版；**国际版 WorkBuddy AI 必须显式提供 `WORKBUDDY_ELECTRON_BIN`**，且该环境变量必须写进 **DSH 服务进程的 launchd plist**，否则永远 `signed-out`。

---

## 二、关键机制：为什么需要 Electron 二进制

插件不解密、也不保存 WorkBuddy 的登录口令，而是**借用 App 自带的 Electron 运行时**来解密 App 的本地凭据文件。

- WorkBuddy 是**改造过的 Electron**，凭据用其私有 `workbuddyStorage` 绑定加密存储。
- 解密必须由**同一份 Electron 运行时**执行（普通 Node 无法调用该私有绑定）。
- 所以插件把 Electron 二进制当作「key helper」spawn 出来解密。
- 拿不到 Electron 路径时，插件**不会猜**，直接报错：

```
reasonCode: electron-binary-unavailable
reason: no WorkBuddy Electron binary is configured for this platform;
        set WORKBUDDY_ELECTRON_BIN to the app's Electron binary
```

> 这是安全设计：猜错二进制可能拿到错误产品的凭据，因此必须显式指定。

---

## 三、两个版本（variant）的差异

插件内建两个 variant，各自独立账号、积分、目录、显隐设置：

| 项 | 国内版 WorkBuddy | 国际版 WorkBuddy AI |
|---|---|---|
| provider id | `workbuddy` | `workbuddy-ai` |
| 域名 | `www.workbuddy.cn` | `www.workbuddy.ai` |
| App 包 | `/Applications/WorkBuddy.app` | `/Applications/WorkBuddy AI.app` |
| Electron 路径 | `.../WorkBuddy.app/Contents/MacOS/Electron` | `.../WorkBuddy AI.app/Contents/MacOS/Electron` |
| 凭据环境变量 | `WORKBUDDY_AUTH_FILE` | `WORKBUDDY_AI_AUTH_FILE` |
| 桌面凭据文件 | `workbuddy-desktop.info` | `workbuddy-desktop-ai.info` |
| 插件凭据副本 | `.workbuddy-auth.json` | `.workbuddy-ai-auth.json` |
| 模型目录缓存 | `.workbuddy-catalog.json` | `.workbuddy-ai-catalog.json` |
| 显隐设置 | `.workbuddy-model-visibility.json` | `.workbuddy-ai-model-visibility.json` |
| 状态端点 | `/plugins/dsh-workbuddy-bridge/status` | `/plugins/dsh-workbuddy-bridge/ai/status` |
| **Electron 自动发现** | ✅ 有平台默认路径 | ❌ **必须显式指定** |

**国内版能自动发现的原因**：插件硬编码了 macOS 默认路径常量 `MACOS_ELECTRON_PATH = "/Applications/WorkBuddy.app/Contents/MacOS/Electron"`。国际版没有对应常量，`discovery` 为 `none`，必须靠 `WORKBUDDY_ELECTRON_BIN`。

---

## 四、落地步骤（macOS）

### 1. 安装插件

```bash
dsh plugin --profile web add dsh-workbuddy-bridge
```

`--profile` 按宿主选择：Web 用 `web`，桌面版用 `desktop`。

### 2. 确认 App 与 Electron 路径

```bash
ls -la "/Applications/WorkBuddy AI.app/Contents/MacOS/Electron"
# 应存在且可执行
```

### 3. 把环境变量写进 DSH 服务的 launchd plist（**关键步骤**）

编辑 `~/Library/LaunchAgents/com.yonghua.dsh-web.plist`，在 `EnvironmentVariables` 里加：

```xml
<key>WORKBUDDY_ELECTRON_BIN</key>
<string>/Applications/WorkBuddy AI.app/Contents/MacOS/Electron</string>
```

改完校验并重启：

```bash
plutil -lint ~/Library/LaunchAgents/com.yonghua.dsh-web.plist
launchctl bootout gui/$(id -u)/com.yonghua.dsh-web
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.yonghua.dsh-web.plist
```

### 4. 验证

```bash
curl -s http://127.0.0.1:3080/plugins/dsh-workbuddy-bridge/ai/status | python3 -m json.tool
```

期望：

```json
{
  "status": "signed-in",
  "domain": "www.workbuddy.ai",
  "source": "desktop",
  "catalog": { "source": "live", "appVersion": "5.11.7" }
}
```

`status` 为 `signed-in` 且模型数 > 0，即接入成功。

---

## 五、踩坑清单（按重要性）

### 坑 1：`launchctl setenv` 对已加载服务无效 ⭐ 最常见

```bash
launchctl setenv WORKBUDDY_ELECTRON_BIN "..."   # ❌ 不注入已加载的 launchd 服务
```

- 只影响**之后新起**的进程，对已运行的 DSH 服务无效。
- **必须**写进 plist 的 `EnvironmentVariables`，再 bootout/bootstrap。

### 坑 2：`open -a` 启动的 GUI App 不继承 shell 环境

```bash
export WORKBUDDY_ELECTRON_BIN="..."
open -a "DeepSeek Harness"   # ❌ 不继承上面的 export
```

- `open` 走 LaunchServices，环境来自 launchd 而非当前 shell。
- `launchctl setenv` 对 GUI App 也要**重新登录**才生效。
- 结论：GUI App 场景优先改 plist；或修改 App 的 `Info.plist` 的 `LSEnvironment`（但需重签名，风险高，不推荐）。

### 坑 3：手动进程 vs launchd 服务

- 手动 `node ...` 或 `nohup` 起的进程，**父进程不是 launchd**，plist 环境变量完全不起作用。
- 判断方法：

```bash
PID=$(lsof -nP -iTCP:3080 -sTCP:LISTEN -t)
ps -p $PID -o ppid=      # 1 = launchd；其他 = 手动启动
launchctl list | grep dsh-web   # 无输出 = 未被 launchd 管理
```

- 用 `dsh-web-daemon.sh switch --yes` 可把手动实例接管为 launchd 服务。

### 坑 4：安装/升级其他 DSH 发行版会覆盖配置

- 本机曾因安装 **DeepSeek desktop**（另一发行版）覆盖了 web 服务的启动配置，导致国际版又变回 `signed-out`。
- 卸载该发行版、恢复 web daemon 的 launchd 托管后即恢复。
- **教训**：多个 DSH 发行版共存时，确认当前跑的是哪一个（看端口 + `ps` 命令 + profile 路径）。

### 坑 5：插件 CLI 可能缺依赖

```bash
node ~/.dsh/profiles/web/node_modules/dsh-workbuddy-bridge/lib/bin.js status
# 可能报 ERR_MODULE_NOT_FOUND: @deepseek-ai/schemastery
```

- 插件在 DSH 内运行正常，但独立 CLI 依赖未装齐。
- 用 HTTP 状态端点代替 CLI 诊断。

---

## 六、诊断速查

| 目的 | 命令 |
|---|---|
| 国际版状态 | `curl -s http://127.0.0.1:3080/plugins/dsh-workbuddy-bridge/ai/status` |
| 国内版状态 | `curl -s http://127.0.0.1:3080/plugins/dsh-workbuddy-bridge/status` |
| DSH 是否 launchd 托管 | `launchctl list \| grep dsh-web` |
| 服务父进程 | `ps -p $(lsof -nP -iTCP:3080 -sTCP:LISTEN -t) -o ppid=` |
| plist 环境变量 | `grep -A1 WORKBUDDY_ELECTRON_BIN ~/Library/LaunchAgents/com.yonghua.dsh-web.plist` |
| 凭据文件是否存在 | `ls ~/Library/Application\ Support/CodeBuddyExtension/Data/Public/auth/` |
| 模型目录缓存 | `cat ~/.dsh/.workbuddy-ai-catalog.json \| head` |

**状态字段判读**：

| `status` | 含义 | 处理 |
|---|---|---|
| `signed-in` | 正常，模型已注册 | 无需处理 |
| `signed-out` + `electron-binary-unavailable` | 缺 Electron 路径 | 按本文第四节配置 |
| `signed-out` + `encrypted-credential-unreadable` | Electron 版本不匹配 / 凭据被其他安装密封 | 检查 App 版本，重新登录 App |
| `signed-out` + `no ... auth file` | App 未登录 | 打开 App 登录 |
| 分组不显示 | 无凭据 | 同上 |

---

## 七、实测结果

| 项 | 结果 |
|---|---|
| 国内版 WorkBuddy | `signed-in`，**17 个模型**，`www.workbuddy.cn` |
| 国际版 WorkBuddy AI | `signed-in`，**28 个模型**，`www.workbuddy.ai`，App 5.11.7 |
| 模型目录 | `source: live`（实时拉取，非内置快照） |
| 隐藏模型 | `hidden: []`（全部可见） |
| 会话实测 | 模型切换至 `workbuddy-ai/deepseek-v4.1-flash` 正常出字 |

**国际版 28 个模型一览**（含积分倍率与上下文窗口）：

| 模型 id | 名称 | 积分倍率 | 上下文 | 免费 |
|---|---|---|---|---|
| `auto` | Auto | x0.15 | 176K | |
| `max-model` | Max | x1.33 | 272K | |
| `hy4std` | Hy4 | x0.29 | 960K | |
| `hy4flash` | Hy4 flash | x0.03 | 960K | |
| `hy4flash-free` | Hy4 flash | x0.00 | 960K | ✅ |
| `deepseek-v4.1-flash-sg` | Deepseek-V4.1-Flash | x0.11 | 1M | |
| `deepseek-v4.1-flash` | Deepseek-V4.1-Flash | x0.00 | 1M | ✅ |
| `step-5` | Step-5 | x0.33 | 1M | |
| `gpt-6.2-astra` | GPT-6.2-Astra | x4.34 | 1M | |
| `gpt-6-astra` | GPT-6-Astra | x6.67 | 1M | |
| `gpt-6.2-sol` | GPT-6.2-Sol | x1.09 | 1M | |
| `gpt-6.1-sol` | GPT-6.1-Sol | x1.33 | 1M | |
| `gpt-6-sol` | GPT-6-Sol | x1.33 | 1M | |
| `gpt-6.1-terra` | GPT-6.1-Terra | x0.54 | 1M | |
| `gpt-6-luna` | GPT-6-Luna | x0.07 | 1M | |
| `gpt-5.6-sol` | GPT-5.6-Sol | x3.47 | 1M | |
| `gpt-5.6-terra` | GPT-5.6-Terra | x1.39 | 1M | |
| `gpt-5.6-luna` | GPT-5.6-Luna | x0.14 | 1M | |
| `grok-4.7` | Grok-4.7 | x1.90 | 500K | |
| `gemini-3.8-flash` | Gemini-3.8-Flash | x0.95 | 1M | |
| `gemini-4-hydrogen` | Gemini-4-Hydrogen | x1.38 | 1M | |
| `glm-5.4` | GLM-5.4 | x0.69 | 1M | |
| `glm-5.3` | GLM-5.3 | x0.69 | 1M | |
| `glm-5.3-flash` | GLM-5.3-Flash | x0.08 | 1M | |
| `kimi-k3.1-pro` | Kimi-K3.1-Pro | x0.97 | 1M | |
| `kimi-k3.1-pro-highspeed` | Kimi-K3.1-Pro-Highspeed | x1.56 | 1M | |
| `kimi-k3` | Kimi-K3 | x1.62 | 1M | |
| `minimax-m3.1-flash` | MiniMax-M3.1-Flash | x0.08 | 1M | |

> 积分倍率随上游促销变化，以 `/ai/status` 实时返回为准。

---

## 八、插件配置项

插件页（侧边栏 → 插件 → DSH WorkBuddy Bridge）可配：

| 配置项 | 说明 |
|---|---|
| `authFile` | 国内版登录文件路径，留空用 App 默认位置 |
| `authFileAI` | 国际版登录文件路径，留空用 App 默认位置 |
| `probeConsent` | 允许推理档位检测（会对模型发少量真实请求，消耗微量积分） |
| `maximumContextWindow` | 对 WorkBuddy AI 使用上游声明的最大上下文窗口 |

**注意**：**Electron 路径不是配置项**，只能通过环境变量 `WORKBUDDY_ELECTRON_BIN` 提供——这正是本文档存在的意义。

---

## 九、能力与边界

**能力**
- 模型直接出现在 DSH 模型选择器，无需单独配 provider
- 两版隔离，各用自己的账号与积分
- 推理档位可选（上游声明直接可用，未声明的可手动检测）
- 每条回复显示本次消耗，模型选择器旁常驻剩余积分
- 模型显隐按账号保存
- 图片输入（多数模型支持）

**边界**
- 无凭据的分组不显示
- 国际版必须显式给 Electron 路径
- 推理档位需手动检测（接口不保证档位信息可靠）
- `Off` 档位表示「不发送档位参数」，实际是否关闭思考由上游决定
- 依赖 WorkBuddy 桌面 App 已安装并登录

---

## 十、参考

- 插件仓库：https://github.com/dsh-plugin-lab/dsh-workbuddy-bridge
- 插件文档：`README.md` / `docs/ARCHITECTURE.md` / `docs/COMPATIBILITY.md`
- DSH 文档：https://github.com/deepseek-ai/deepseek-harness

---

## 许可证

本文档内容为实测经验记录，可自由参考。插件本身遵循其上游 MIT 许可证。
