# Claude Code 一键安装与配置脚本

一套 Claude Code 的一键安装和 API 配置脚本，支持 Linux/macOS 和 Windows，内置 12 个 API 提供商。

## 功能特性

1. **多源 fallback 下载**：nvm 和 Node.js 安装支持多个源（官方 + 国内镜像），自动切换
2. **完善的环境检测**：自动检测 git、Python、curl、系统架构等依赖
3. **API Key 缓存**：每个提供商的 API Key 缓存在 `~/.claude/provider-keys.json`（文件权限 600）
4. **上次选择记忆**：记住上次使用的提供商和模型，下次运行时作为默认选项
5. **多模型选择**：每个提供商支持多个预设模型 + 自定义模型输入
6. **API Key 掩码显示**：显示时只展示前 6 位和后 4 位（如 `sk-QRoh...1jyk`）
7. **降级模式**：无 Python 环境时自动进入简化配置流程

---

## 快速开始

### 环境要求

> **注意**：脚本使用 Python 进行核心配置管理。
>
> - **推荐**：安装 Python 3.6+ 以获得完整功能（配置缓存、多模型选择、上次记忆）
> - **无 Python**：脚本会进入降级模式（简单配置，无缓存，无模型选择）

**Python 快速安装**：

- **Linux**：`sudo apt install python3` (Debian/Ubuntu) 或 `sudo yum install python3` (CentOS/RHEL)
- **macOS**：`brew install python3` 或 [python.org/downloads](https://www.python.org/downloads/)
- **Windows**：[python.org/downloads](https://www.python.org/downloads/) 安装时勾选 "Add Python to PATH"

### 30 秒上手

- **首次安装**：运行 `cc-setup.sh` (Linux/macOS) 或 `cc-setup.bat` (Windows)
- **日常切换**：运行 `cc.sh` 或 `cc.bat` 切换 API 提供商/模型

---

## 目录结构

```
cc/
├── cc-setup.sh    # Linux/macOS - 完整安装 + 配置（nvm → Node.js → Claude Code → API 配置）
├── cc-setup.bat   # Windows - 完整安装 + 配置
├── cc.sh          # Linux/macOS - API 配置切换（调用 cc-config.py）
├── cc.bat         # Windows - API 配置切换（调用 cc-config.py）
├── cc-config.py   # 核心配置引擎（统一管理 provider/model/key）
├── nvm-setup.zip  # nvm-windows 离线安装包
└── README.md
```

### 文件对比

| 文件 | 平台 | 功能 | 适用场景 |
| ------ | ------ | ------ | ---------- |
| `cc-setup.sh` | Linux/macOS | 完整安装 + 配置 | 首次安装，或需要重新安装环境 |
| `cc-setup.bat` | Windows | 完整安装 + 配置 | 首次安装，或需要重新安装环境 |
| `cc.sh` | Linux/macOS | 仅 API 配置切换 | 已安装 Claude Code，只需切换 API |
| `cc.bat` | Windows | 仅 API 配置切换 | 已安装 Claude Code，只需切换 API |

```
你需要做什么？
├── 首次安装 Claude Code
│   ├── Linux/macOS → cc-setup.sh
│   └── Windows → cc-setup.bat
└── 切换 API 提供商/模型
    ├── Linux/macOS → cc.sh
    └── Windows → cc.bat
```

---

## 详细使用

### cc-setup.sh / cc-setup.bat（首次安装）

**安装流程**：

1. 环境检查（git、Python、curl、系统架构）
2. 安装 nvm（多源 fallback）
3. 安装 Node.js LTS（多镜像源 fallback）
4. 安装 Claude Code（`npm install -g @anthropic-ai/claude-code`）
5. 调用 `cc-config.py` 配置 API
6. 启动 Claude Code

**Linux/macOS**：
```bash
chmod +x cc-setup.sh
./cc-setup.sh
```

**Windows**：
```cmd
cc-setup.bat
```

---

### cc.sh / cc.bat（日常切换）

**功能**：

- 选择 API 提供商
- 选择模型（预设列表或自定义）
- 输入/复用 API Key
- 更新三个配置文件
- 启动 Claude Code

**Linux/macOS**：
```bash
chmod +x cc.sh
./cc.sh
```

**Windows**：
```cmd
cc.bat
```

---

## API 提供商列表

| 序号 | 提供商 | 默认模型 | 可选模型 | Base URL |
| ------ | -------- | ---------- | ---------- | ---------- |
| 1 | DeepSeek (Anthropic API) | deepseek-v4-pro | deepseek-flash, deepseek-v4-flash（旧名） | `https://api.deepseek.com/anthropic` |
| 2 | Zhipu AI (智谱) | glm-5.4[1m] | glm-5.4, glm-5.3, glm-5.3-flash, glm-5.3-flashx, glm-5.1, glm-5, glm-4.7, glm-4.6, glm-4.5, glm-4.5-air | `https://open.bigmodel.cn/api/anthropic` |
| 3 | Kimi (月之暗面) | kimi-k3 | kimi-k3.1-pro, kimi-k2.7-code, kimi-k2.7-code-highspeed, kimi-k2.6 | `https://api.moonshot.cn/anthropic/` |
| 4 | Anthropic 官方 | claude-opus-5-5 | claude-sonnet-5-5, claude-haiku-5-5, claude-fable-5-2, claude-opus-5, claude-sonnet-5 | `https://api.anthropic.com` |
| 5 | 火山方舟 (Ark) Agent Plan | ark-code-latest | doubao-seed-evolving, doubao-seed-2.1-pro, doubao-seed-2.1-lite, doubao-seed-2.0-mini, glm-5.3, glm-5.3-flash, deepseek-v4.1-flash, deepseek-v4.1-flash-economy, deepseek-v4-flash, deepseek-v4-pro, kimi-k3.1-pro, kimi-k2.8-preview | `https://ark.cn-beijing.volces.com/api/plan` |
| 6 | Siliconflow | Pro/zai-org/GLM-5.3 | Pro/zai-org/GLM-5.3-Flash, Pro/deepseek-ai/DeepSeek-V4.1-Flash, Pro/deepseek-ai/DeepSeek-V4-Pro, Pro/moonshotai/Kimi-K3, Pro/moonshotai/Kimi-K2.7-Code, Qwen/Qwen3.8-27B | `https://api.siliconflow.cn/` |
| 7 | 通义千问 (DashScope) Token Plan | qwen4-max | qwen3.8-max, qwen3.8-flash, qwen3.7-max, qwen3.7-plus, auto, deepseek-v4-pro, deepseek-v4-pro-0813, deepseek-v4.1-flash, deepseek-v4.1-flash-1214, deepseek-v4.1-flash-1017, deepseek-v4-flash-0731, glm-5.3, glm-5.2 | `https://token-plan.cn-beijing.maas.aliyuncs.com/apps/anthropic` |
| 8 | 百度千帆 (Qianfan) Token Plan | qianfan-code-latest | ernie-5.5-flash-preview, ernie-light-dt-1.0, glm-5.3, glm-5.2, glm-5.1, glm-5.3-flash, deepseek-v4.1-flash, deepseek-v4.1-flash-1017, deepseek-v4-pro, deepseek-v4-pro-0813, deepseek-v4-flash-0731, unlimited-ocr-2 | `https://qianfan.baidubce.com/anthropic/tokenplan/personal` |
| 9 | PPChat (Claude Code 代理) | claude-sonnet-5-5 | claude-opus-5-5, claude-haiku-5-5, claude-fable-5-2 | `https://code.ppchat.vip` |
| 10 | 通义千问付费 (DashScope Pay) | qwen4-max | qwen3.8-max, qwen3.8-flash, qwen3.8-27b, qwen3.7-plus, qwen3.7-max, qwen3.7-flash, qwen3-coder-next, qwen3-coder-plus, glm-5.3, glm-5.2, deepseek-v4.1-flash, deepseek-v4.1-flash-1214, deepseek-v4-pro, deepseek-v4-pro-0813, kimi-k3.1-pro, kimi-k2.7-code, kimi-k2.6 | `https://dashscope.aliyuncs.com/apps/anthropic` |
| 11 | CLI Proxy API (本地 2222) | qwen3-max | deepseek-v3, deepseek-v3.2, kimi-k2, gemini-3-pro-preview | `http://127.0.0.1:2222` |
| 12 | OpenCode Go | deepseek-v4.1-flash | step-5, kimi-k3.1-pro, glm-5.3, kimi-k3.2-flash, claude-haiku-5-5, gpt-6-luna, subq-savant-1.5, hy4-flash | `https://opencode.ai/inference/go/anthropic` |

> 除预设模型外，每个提供商都支持输入自定义模型名称。

**特殊说明**：
- **DeepSeek (选项 1)**：
  - API 当前模型为 `deepseek-v4-pro`（V4-Pro-0813）与 `deepseek-flash`（V4.1-Flash-1017），均原生支持 1M 上下文
  - Haiku/Subagent 模型自动使用 `deepseek-flash`
  - 自动设置压缩窗口为 1M tokens（`CLAUDE_CODE_AUTO_COMPACT_WINDOW=1000000`）
  - 自动设置 `CLAUDE_CODE_EFFORT_LEVEL=max`
- **Zhipu AI (选项 2)**：
  - GLM-5.4 / GLM-5.3 / GLM-5.3-Flash 模型名带 `[1m]` 后缀启用 1M 上下文（如 `glm-5.4[1m]`）
  - Haiku 模型自动使用 `glm-5.3-flash`（快模型）
  - 自动设置压缩窗口为 1M tokens（`CLAUDE_CODE_AUTO_COMPACT_WINDOW=1000000`）
  - 可在 Claude Code 会话中输入 `/effort` 切换思考强度
- **Siliconflow (选项 6)**：会自动添加 `CLAUDE_CODE_ADDITIONAL_REQUEST_BODY` 启用思考模式
- **DashScope Token Plan (选项 7)**：
  - 百炼 Token Plan 订阅端点（华北2 北京），需使用 **Token Plan 专属 API Key**，与普通百炼 Key 不通用
  - 默认模型 `qwen4-max`；`auto` 由平台自动选模型
  - 仅收录编程能力较强的模型，图像/语音/视频类（qwen-image、qwen-audio、wan、happyhorse 等）未纳入
  - Haiku 模型自动使用 `qwen3.6-flash`（后台小任务省额度）
  - 自动设置压缩窗口 `CLAUDE_CODE_AUTO_COMPACT_WINDOW=983616`
  - 新加坡地域可改用 `https://token-plan.ap-southeast-1.maas.aliyuncs.com/apps/anthropic`
- **DashScope Pay (选项 10)**：
  - 使用百炼按量计费端点，默认模型 `qwen4-max`（1M 上下文，最大输出 131072）
  - 百炼推荐使用业务空间专属域名：`https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/apps/anthropic`（`{WorkspaceId}` 见控制台业务空间详情）；原 `https://dashscope.aliyuncs.com` 仍可用
  - 该端点仅提供 Messages 接口，不提供 `/v1/models`，部分客户端的模型探测会返回 404
  - `temperature` 取值范围为 `[0, 2)`，与 Anthropic 官方的 `[0, 1]` 不同
  - 思考强度建议用 `output_config.effort` 控制，`thinking.budget_tokens` 即将废弃
- **OpenCode Go (选项 12)**：
  - OpenCode Go 订阅端点（Anthropic Messages 兼容，网关会把非 Anthropic 原生模型的请求自动转换）
  - 需使用带 Go 订阅工作区的 API Key（`oc_sk_...`）；不要手写 `/v1/messages`，Claude Code 会自动追加
  - 默认模型 `deepseek-v4.1-flash`（DeepSeek V4.1 Flash 1214，1M 上下文）
  - 仅收录 9 个热门模型，完整的 Go 模型列表以 `https://opencode.ai/zen/go/v1/models` 为准
  - Haiku 模型自动使用 `hy4-flash`（后台任务额度大、价格低）
  - 自动设置压缩窗口 `CLAUDE_CODE_AUTO_COMPACT_WINDOW=1000000`
  - 按量计费的用户可改用 Console 端点 `https://opencode.ai/inference/anthropic`
- **VS Code 插件用户**：如果使用 VS Code 插件，需要关闭 thinking 模式。请在 VS Code 设置中搜索 `claude-code.disableThinking` 并启用该选项，或在 `settings.json` 中添加：
  ```json
  {
    "claude-code.disableThinking": true
  }
  ```
- 其他选项会自动移除该参数（如果存在）

---

## 配置文件详解

脚本会更新以下三个配置文件。使用 Python 模式时**只更新相关字段，保留其他配置**；降级模式会直接覆盖。

### 1. `~/.claude.json`

```json
{
  "anthropic_api_key": "...",
  "anthropic_base_url": "...",
  "model": "...",
  "provider": "...",
  "hasCompletedOnboarding": true
}
```

### 2. `~/.claude/settings.json`

```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "...",
    "ANTHROPIC_BASE_URL": "...",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "...",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "...",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "...",
    "CLAUDE_CODE_ATTRIBUTION_HEADER": "0"
  }
}
```

Siliconflow 选项会额外添加：
```json
{
  "env": {
    "CLAUDE_CODE_ADDITIONAL_REQUEST_BODY": "{\"thinking\":{\"type\":\"enabled\"}}"
  }
}
```

DeepSeek 选项会额外添加：
```json
{
  "env": {
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-flash",
    "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-flash",
    "CLAUDE_CODE_EFFORT_LEVEL": "max",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "1000000"
  }
}
```

> **DeepSeek 说明**：当前 API 模型 `deepseek-v4-pro` 与 `deepseek-flash` 均原生支持 1M 上下文，压缩窗口设为 1M。

Zhipu AI 选项会额外添加：
```json
{
  "env": {
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "glm-5.3-flash",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "1000000"
  }
}
```

> **Zhipu AI 说明**：GLM-5.4 / GLM-5.3 / GLM-5.3-Flash 模型名带 `[1m]` 后缀（如 `glm-5.4[1m]`）可启用 1M 上下文。会话中输入 `/effort` 切换思考强度，`max` 推荐用于编码任务。

### 3. `~/.claude/config.json`

```json
{
  "primaryApiKey": "..."
}
```

---

## 常见问题 FAQ

### Q: nvm 或 Claude Code 命令找不到怎么办？

- **Linux/macOS**：运行 `source ~/.bashrc` 或重新打开终端
- **Windows**：重新打开命令提示符（推荐以管理员身份运行）或重启电脑

### Q: 配置文件会被覆盖吗？

Python 模式下不会，脚本使用 JSON 合并更新，只更新相关字段。降级模式（无 Python）会直接覆盖整个文件。

### Q: 如何在同一厂商下更换模型？

运行 `cc.sh` 或 `cc.bat`，选择对应厂商后会显示可选模型列表，也可以输入自定义模型名称。

### Q: API Key 会保存吗？

会。每个提供商的 Key 保存在 `~/.claude/provider-keys.json`（文件权限 600），下次选择同一提供商时自动填充。

### Q: 上次使用的提供商和模型会记住吗？

会。缓存在 `~/.claude/provider-keys.json` 中，下次运行时作为默认选项。

### Q: 降级模式和完整模式有什么区别？

| 功能 | 完整模式 (有 Python) | 降级模式 (无 Python) |
| ------ | --------------------- | --------------------- |
| API Key 缓存 | ✅ | ❌ |
| 多模型选择 | ✅ | ❌（仅默认模型） |
| 上次选择记忆 | ✅ | ❌ |
| 配置合并更新 | ✅ | ❌（直接覆盖） |
| Siliconflow 思考模式 | ✅ 自动配置 | ❌ 需手动配置 |
