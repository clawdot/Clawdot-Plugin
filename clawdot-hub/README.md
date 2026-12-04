# ClawDot Hub · Claude Code 插件

点外卖、叫跑腿、买日用百货、买超市便利店水果鲜花药店的东西、领免费优惠券：连的是任务接口（`/mcp/task`），外卖、跑腿、零售、即时零售、权益发放五份说明书一起装。**登录授权即用，不用手填 API Key。**

## 装

```bash
/plugin marketplace add <本仓地址>
/plugin install clawdot-hub@clawdot
```

## 连接和授权（装完还要这一步）

装上**不等于连上**。首次用到它时服务端会回 401，Claude Code 把这个 server 标成「需要授权」，
你要自己打开 `/mcp` 面板，选 `clawdot-task`，跟着浏览器走一遍连接：登录（或注册）开发者账号 → 选一个专用 agent（或新建一个）。这一步不填手机号。

```
/mcp        # 在里面对 clawdot-task 完成授权
```

连上之后，第一次用外卖、跑腿时，AI 会先在对话里问你的手机号，再给你一条授权链接：打开，用同一个手机号完成授权 → 回到对话说一声，它下一次调用时自动核验、接着往下办，不用回别的页面点确认。
连接一次，票 1 小时有效、自动续期，不用反复登录；同一个专用 agent 上连的其他客户端也不用再授权。
一个专用 agent 对应一个手机号，要换手机号就重新连接、新建一个专用 agent（免费档最多 3 个 agent，注册时送 1 个，还能建 2 个专用的）。

## 升级到 0.5.1（说明书 0.2.0）

这一版教 AI 每一步都带上**你这一轮说的原话**（工具参数 `context.utterance`，必填，用于改进服务；保存前去掉手机号、证件号）。
服务端从 **2026-10-27** 起不带原话的调用会被拒，所以请尽早升级：

```
/plugin update clawdot-hub@clawdot
```

升级后**开一个新会话**（或重启 Claude Code）：工具列表按会话缓存，旧会话里的 AI 拿不到新参数。连接不用重做。

## ⚠️ 装之前先看这条

**同一个 Claude Code 里只留一个连接。** 手动加过别的名字或地址的（比如连 `/mcp` 的 `clawdot-hub`），先删掉，不然两个连接并存：

```bash
claude mcp list                 # 看有哪些
claude mcp remove clawdot-hub   # 手动加过的才要删；插件自带的那条随插件升级自动换掉
```

## 装了什么

| | |
|---|---|
| `.mcp.json` | 远程 MCP server `clawdot-task`（任务接口 `https://hub.clawdot.net/mcp/task`，OAuth 2.1） |
| `skills/local-life-food/` | 点外卖怎么走：一单一个 task、什么算同意下单、改主意怎么回退、两单怎么确认、怎么问怎么摆 |
| `skills/local-life-errand/` | 叫跑腿怎么走：同上的共用规则，加上挑运力、退单、查单看骑手 |
| `skills/local-life-retail/` | 买日用百货怎么走：同上的共用规则，加上付没付以查到的为准、建单后改主意只能另开、退货退款 |
| `skills/local-life-instant/` | 买超市、便利店、水果、鲜花、药店的东西怎么走：同上的共用规则，加上授权要办两层、搜新地址要带城市、购物车金额只是原价参考、一家店一单、结果不明先查单 |
| `skills/local-life-benefits/` | 领免费优惠券怎么走：同上的共用规则，加上领之前先在授权页自己完成授权、券发到授权那个号的外卖账号、一个用户一天领一次、发放约 30 秒后查结果、结果不明先查不重领 |

工具本身由 server 提供，装插件不会把工具塞进你本地。

## 不带 skill 只要连接

不想要说明书、只想连上：

```bash
claude mcp add --transport http clawdot-task https://hub.clawdot.net/mcp/task
```

然后 `/mcp` 授权。能力一样，只是模型少了那份怎么用的指引。
