# ClawDot Hub · 通用 Skill 包 + Claude Code 插件

点外卖、叫跑腿、买日用百货、买超市便利店水果鲜花药店的东西、领免费优惠券，也能选品比价、查机票火车票酒店景点。

本仓库根目录就是插件本体，里面分两层：

- **`skills/`**：七份通用说明书，不绑任何客户端，别的客户端直接读这个目录。
- **`.claude-plugin/` 与 `.mcp.json`**：Claude Code 插件那一层壳，只给 Claude Code 用。

```
.claude-plugin/plugin.json        插件清单（Claude Code）
.claude-plugin/marketplace.json   市场清单（Claude Code），插件源指向本仓库根目录
.mcp.json                         远程 MCP server（Claude Code），三个
skills/local-life-food/           外卖
skills/local-life-errand/         跑腿
skills/local-life-retail/         日用百货
skills/local-life-instant/        超市、便利店、水果、鲜花、药店
skills/local-life-benefits/       免费优惠券
skills/clawdot-perks/             选品、比价、值不值得买
skills/clawdot-travel/            机票、火车票、酒店、景点
```

## 在 Claude Code 里装

```bash
/plugin marketplace add clawdot/Clawdot-Plugin
/plugin install clawdot-hub@clawdot
```

**登录授权即用，不用手填 API Key。** 装上不等于连上：首次用到时服务端回 401，Claude Code 把 server 标成「需要授权」，
打开 `/mcp` 面板，对下面三个 server 各跟着浏览器走一遍连接（登录或注册开发者账号 → 选一个专用 agent，或新建一个；这一步不填手机号）。

| server | 地址 | 管什么 |
|---|---|---|
| `clawdot-task` | `https://hub.clawdot.net/mcp/task` | 外卖、跑腿、日用百货、即时零售、领券 |
| `clawdot-perks` | `https://hub.clawdot.net/mcp/perks` | 选品、比价、购买建议（只查不下单） |
| `clawdot-travel` | `https://hub.clawdot.net/mcp/travel` | 机票、火车票、酒店、景点（只查不预订） |

连上之后，第一次用到需要授权的能力时，AI 会先在对话里问你的手机号，再给你一条授权链接：打开，用同一个手机号完成授权，回到对话说一声就接着办。
比价与出行共用一次授权，已经有有效官方授权的用户不用再验证一次。连接一次，票 1 小时有效、自动续期。
一个专用 agent 对应一个手机号，要换手机号就重新连接、新建一个专用 agent（免费档最多 3 个 agent，注册时送 1 个，还能建 2 个专用的）。

只要连接、不要说明书：

```bash
claude mcp add --transport http clawdot-task https://hub.clawdot.net/mcp/task
```

同一个 Claude Code 里只留一个连接。手动加过别的名字或地址的，先删掉：`claude mcp list` 看一眼，`claude mcp remove <名字>` 掉。

### 从 0.5.x 升级

`/plugin update clawdot-hub@clawdot`，然后**开一个新会话**（工具列表按会话缓存，旧会话拿不到新增的比价、出行两个 server）。
装插件的命令没有变，插件名 `clawdot-hub`、市场名 `clawdot` 照旧。新增的两个 server 要在 `/mcp` 里各授权一次。

## 其他客户端怎么用

Codex、Cursor、Gemini CLI、OpenClaw 这类客户端，读本仓库根目录的 `skills/` 就行（按各自客户端放 skill 的位置拷过去，或直接指向这个目录），然后给它添加远程 MCP 连接：

1. 把 `skills/` 下要用的目录放进客户端的 skill 目录，每个目录里有一份 `SKILL.md`。
2. 添加远程 MCP。外卖、跑腿、日用百货、即时零售、领券这五份，`SKILL.md` 里「先连上任务接口」一节写了怎么连；比价、出行两份没有这一节，直接用上面表里的地址。各客户端在哪里添加远程 MCP、选哪种传输方式，看客户端自己的说明。
3. 连接时会打开连接页：登录（或注册）开发者账号，选一个专用 agent，回到客户端就连上了；之后第一次用到需要授权的能力，AI 会先问手机号、再给授权链接。
4. 客户端打不开浏览器的（自建 agent、没有屏幕的设备），或自己服务端对服务端接入：见 [hub.clawdot.net](https://hub.clawdot.net) 的接入页。

另有现成的整包：WorkBuddy、TeleAgent 这类连接器市场用连接器包，不支持 MCP 的客户端用能力包，都在 [hub.clawdot.net](https://hub.clawdot.net) 的下载页。

## 说明书是生成物，别直接改

`skills/` 下的七份和 `.mcp.json` 都是**生成物**：真源在我们内部仓（共用规则只写一份，按能力拼出各份说明书；`.mcp.json` 的地址取自各连接器包），
由脚本生成、同步，门禁校验两边逐字节一致。**所以别直接在这里改** —— 下次发布会被覆盖掉。有问题提 issue。
