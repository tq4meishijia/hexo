---
title: 汤臣一品AI网关的接入指南
date: 2026-12-9
categories:
  - 技术
tags:
  - magpie
  - AI网关
  - OpenAI兼容
  - 接入教程
excerpt: 宿舍自建 magpie 网关的接入说明：可用模型与路由组清单，以及用本地 magpie、OpenAI 兼容客户端两种方式接入的完整命令、内网直连方案与排错对照表。
---
【宿舍自建网关 · 使用公告】

一、接入信息

外网地址：http://api.tq4me.cn/v1
API Key：请从微信呼叫我索取

二、可用模型

▍路由组

智能路由 · routing group — group/smart（1M）
DeepSeek V4.1 Flash · routing group — auto/deepseek-v4.1-flash（1M）
Hy4 flash · routing group — auto/hy4flash-free（免费）
MiniMax-M4 · routing group — auto/minimax-m4（1M）

▍月之暗面

5. Kimi-K3.1-Pro · WBM — wbm/kimi-k3.1-pro（1.0M）

▍智谱

6. GLM-5.4 · WBM — wbm/glm-5.4（1M）

▍其他

7. Hy4 · WBM — wbm/hy4std
8. spark-x2.6 · 讯飞星火 — mas-api-cn-huabei-1-xf-yun/spark-x2.6（1M）

三、使用须知

智能路由基于意图识别实现多模型协作，可降低任务成本。
路由策略对推理强度较敏感，请按需选择强度，节约 token。

四、用 magpie 接入本网关

本网关本身就是一台 magpie（Magpie Gateway）实例，所以"接入"有两种姿势。**首选方式 A**：装一次 magpie、加一条上游，常用 agent 就能逐条命令切过来，不用到每个客户端里翻设置。方式 B 留给装不了 magpie 的场合——手机端、网页版、临时借用的电脑。

| 方式 | 适合谁 | 代价 |
| --- | --- | --- |
| **A 本地 magpie 挂远程网关（首选）** | 想一条命令接管常用 agent，本地还能做路由与限额 | 需装 magpie |
| B OpenAI 兼容客户端直连 | 装不了 magpie，或只想填个地址就能用 | 无，功能最基础 |

一条原则：**密钥一人一条，不要共用**。共用一条等于共用额度和日志，出问题查不出是谁。

4.1 先拿到网关密钥

向站长索取一条 gateway key（形如 `gw-xxxxxxxx`）。这条 key 决定你能用哪些模型、每月多少额度、每分钟多少请求，因此不要写进仓库、不要发群、不要截图。

拿到后先做一次最小连通性检查：

```bash
# 列模型：能返回列表说明地址、密钥、网络都对
curl -s http://api.tq4me.cn/v1/models \
  -H "Authorization: Bearer gw-你的密钥"
```

返回 401 是密钥问题，返回 503 是网关没起，两者别混。

4.2 方式 A：把远程网关加成本地 magpie 的上游（推荐）

推荐它的理由只有一条：**接入成本只付一次**。magpie 本来就认识本机上的主流 agent（Claude Code、Codex、Gemini CLI、OpenCode 等），把网关注册成上游之后，切换只是给每个 agent 执行一条命令——客户端配置、Base URL、密钥都不用逐个去填，也不会出现"三个工具配了三个版本、改了其中一个忘了另两个"的经典事故。

思路很简单：你本机的 magpie 继续管你的 agent，只是把"模型从哪来"指到远程网关，于是所有 agent 共用同一套路由组，本地还能再加 fallback 与额度保护。

**第一步：把网关注册成上游**

```bash
# 1. 确认命令行可用；没有就按 App 里 Settings › About › Command line 的提示把 magpie 加进 PATH
magpie --version

# 2. 加一个上游：第二个参数是 provider id，用小写英文，后面所有命令都靠它引用
magpie provider add tq4me url=http://api.tq4me.cn/v1 key=gw-你的密钥

# 3. 自测：给该 provider 的每个 endpoint 发一条极小请求
magpie provider test tq4me

# 4. 拉一次模型列表，确认远程网关的路由组被识别
magpie provider models tq4me
magpie models | grep tq4me
```

**第二步：把常用 agent 一键指过来**

一条命令对应一个 agent，跑完即生效：

```bash
magpie agents                        # 先看本机有哪些 agent、各自当前跑什么模型
magpie claude tq4me/group/smart      # Claude Code
magpie codex  tq4me/group/smart      # Codex
magpie gemini tq4me/group/smart      # Gemini CLI
```

子任务可以单独指定模型，不必让主 agent 每次都临时点名：

```bash
magpie codex subagent_model tq4me/group/smart
```

模型名一律以第 4 步的输出为准。本文第二节写的是网关内的名字（如 `group/smart`），在本地 magpie 里引用时要带 provider 前缀；换具体模型同理：

```bash
magpie claude tq4me/auto/deepseek-v4.1-flash
```

改完要**重启对应 agent** 才生效（agent 只在启动时读一次模型配置）。想退回原样，一条命令：

```bash
magpie claude default
```

可选：给这条上游配一个兜底，网关抖了不至于直接卡死（右值用你本地已有的模型，先 `magpie providers` 确认 id）：

```bash
magpie provider fallback tq4me deepseek/deepseek-chat
```

4.3 方式 B：任何 OpenAI 兼容客户端直连

装不了 magpie 时用这条，两步搞定。Base URL 填 `http://api.tq4me.cn/v1`，API Key 填 `gw-你的密钥`，模型名填第二节里任意一项（推荐 `group/smart`，它会自己挑模型）。

最小验证：

```bash
curl -s http://api.tq4me.cn/v1/chat/completions \
  -H "Authorization: Bearer gw-你的密钥" \
  -H "Content-Type: application/json" \
  -d '{"model":"group/smart","messages":[{"role":"user","content":"你好"}]}'
```

常见客户端的填法：

| 客户端 | 填哪里 |
| --- | --- |
| Cherry Studio / ChatBox / NextChat 类 | 新增「OpenAI 兼容」服务商，Base URL + Key |
| Codex / 各类 CLI | 环境变量 `OPENAI_BASE_URL=http://api.tq4me.cn/v1`、`OPENAI_API_KEY=gw-…` |
| Claude Code | 需要网关开放 Anthropic 兼容入口（`/v1/messages`），设 `ANTHROPIC_BASE_URL` 与 `ANTHROPIC_AUTH_TOKEN`；是否开放以站长确认为准，别自己试错 |

4.4 同网段直连更快

如果你和网关在同一局域网（比如都在宿舍），把地址里的公网域名换成内网 IP 直连，绕过反代，延迟会明显低一截：

```bash
# 前提：网关那台机器在 Settings › Network and sharing 里开了「Share on local network」
magpie provider add tq4me-lan url=http://192.168.x.x:3425/v1 key=gw-你的密钥
```

公网地址留给移动网络和校外，内网地址留给宿舍，两条一起挂着最舒服。

4.5 排错对照

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `401 Unauthorized` | 密钥错、被吊销、或漏了 `Bearer ` | 核对 key；还是不行找站长重签 |
| `403` | 密钥权限不足 | 换一条具备该权限的 key |
| `404 model not found` | 模型名不是网关内的全名 | `curl /v1/models` 或 `magpie provider models` 对照 |
| `429` | 撞到 rpm 或周期额度 | 降并发；找站长调 `gateway-key limit` |
| `503` / 连不上 | 网关机器休眠、隧道断开 | 站长侧 `magpie healthcheck` 自查 |
| `/v1/models` 通、对话超时 | 上游 provider 抖动 | 重试；或改用 `group/smart` 让它自动换路 |

4.6 额度与安全

- 额度按 key 算，不是按人算：`magpie gateway-key limit <key-id> month --cost 10` 可给单条 key 加月度美元上限。
- 额度用完不会自动续，报文里会明确写 `429`，不要靠重试硬扛。
- 一条 key 泄露即可被他人消耗你的额度，也污染你的调用日志——所以前面那句"一人一条"不是客套。
