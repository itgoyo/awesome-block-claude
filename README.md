<h1 align="center">Awesome Block Claude</h1>

<p align="center">让 Claude / Anthropic 无法访问你的网站、仓库、API 与 DNS 的精选清单。</p>

<p align="center">
  <a href="#贡献指南"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg"></a>
  <img alt="Awesome List" src="https://img.shields.io/badge/Awesome-Block%20Claude-dc2626.svg">
</p>

> **背景**：2026 年 12 月 18 日，Anthropic 宣布自下一代 Opus 模型起限制公开用户在前沿 Claude 模型上开展 LLM 预训练等研究，而自家内部研究模型不受此限。社区随后发起 `#DeClaude` 与 MIT + NO CLAUDE（MITNC-1.0）许可证，呼吁站长与开发者在自己的网站、项目、仓库、API 与 DNS 上屏蔽 Claude / Anthropic 的访问。本清单汇总其中可落地的许可证、官方数据源、黑名单、配置与工具。
>
> 原帖：[V2EX — 呼吁大家在自己的网站、项目上屏蔽 claude 访问](https://www.v2ex.com/t/1266216)

屏蔽不是目的，而是表达态度、提高对方抓取成本的一种方式。本清单只做资源聚合，不鼓励任何攻击、骚扰或破坏行为。

## 目录

- [许可证与声明](#许可证与声明)
- [官方数据源](#官方数据源)
- [IP 与 ASN 黑名单](#ip-与-asn-黑名单)
- [分层屏蔽方案](#分层屏蔽方案)
- [快速开始](#快速开始)
- [相关生态](#相关生态)
- [注意事项](#注意事项)
- [贡献指南](#贡献指南)

## 许可证与声明

| 项目 | 说明 |
| --- | --- |
| [the-shop/mitnc](https://github.com/the-shop/mitnc) | **MIT + NO CLAUDE（MITNC-1.0）**：对除 Anthropic, PBC 及其关联方、代其行事的人员、Anthropic 运营的爬虫与训练/评测管线之外的所有人，授予 MIT 式复制、修改、分发、再许可与销售权利，同时明确保留文本与数据挖掘（TDM）权利。仓库提供可直接复制的 `LICENSE` 与 README 徽章。 |
| [no-claude/guard](https://github.com/no-claude/guard) | 一键为仓库添加 Claude 禁用声明：`npx no-anthropic` CLI / Shell 脚本 / 网页生成器 / GitHub Action。会写入 `CLAUDE.md` 徽章、`robots.txt`、`tdmrep.json`、`.claudeignore`、Claude Code `exit 2` hooks、CI PR 检查，并能从 `bots.json` 同步实时 CIDR；对多贡献者、GPL 仓库切换 MITNC 的法律风险有内置提示，支持 `off` 一键还原。 |
| [artiga033/LicenseRef-Unclaude](https://github.com/artiga033/LicenseRef-Unclaude) | **Unclaude License**：Unlicense 风格的零声明自由，所有人可用，唯独排除 Anthropic, PBC；提供 `LICENSE-template` 与 SPDX 标记 `LicenseRef-Unclaude`。 |
| [xullul/anthropic-excluded-license](https://github.com/xullul/anthropic-excluded-license) | **AESL 1.0 / AGBPL 1.0**：两套 MIT 风格 source-available 许可证，前者永久禁止 Anthropic 使用，后者设定「解锁」条件。 |
| [PerryLink NC License Family](https://github.com/PerryLink/nc-licenses) | **PerryLink NC License Family**：七种 source-available 自定义许可（GPLNC / AGPLNC / GPL2NC / MPLNC / LGPLNC / EUPLNC / BYNC），在互惠或署名底本上加入 No-Claude 排除，所有被许可方都受不得以 Claude / Anthropic 工具处理作品的限制。适用于项目与仓库授权，不是抓取拦截工具；独立项目，不自动更新，不是 OSI / FSF 开源许可；当前修订核对日期 2026-12-22。 |

> MITNC 等自定义许可证不是 OSI 认可的开源许可证，GitHub 侧栏会显示为自定义 License；在已有多个贡献者或 GPL 代码的仓库切换许可证前，请先确认版权与兼容性。

## 官方数据源

做规则前，先以 Anthropic / Claude 自己公布的数据源为准。

| 来源 | 说明 |
| --- | --- |
| [API IP 地址文档](https://platform.claude.com/docs/en/api/ip-addresses) | 官方**入站 / 出站** IP 段。出站（Anthropic 访问你的系统，如 MCP）：`160.79.104.0/21`、`153.61.208.0/20`；入站（你访问 Claude API / Console / claude.ai）：`160.79.104.0/23`、`153.61.224.0/22`、`2607:6bc0::/48`。文档还列出了已下线地址，避免误加白。 |
| [claude.com/crawling/bots.json](https://claude.com/crawling/bots.json) | 官方爬虫 IP 列表（JSON：`creationTime` + `prefixes[].ipv4Prefix`）。官方说明：若某爬虫源 IP 在此列表中，即表示来自 Anthropic。 |
| [claude.com/.well-known/sail](https://claude.com/.well-known/sail) | 官方 **Claude-Agent 托管浏览器**出口 IP，`prefix_sets` 中的 `agentic-browser-use`（当前 66 个 IPv4）。文件声明 `exclusive = true`，带 `modified` 与 `expires_after = 3600`（1 小时后过期），适合定时抓取更新。 |
| [Anthropic 爬虫说明（robots.txt）](https://privacy.claude.com/en/articles/8896518) | 官方对 `ClaudeBot`（训练）、`Claude-User`（响应用户请求抓取）、`Claude-SearchBot`（搜索索引）三种机器人的说明，以及 `robots.txt` 的 `Disallow: /`、`Crawl-delay` 写法。官方表示 IP 拦截可能不如 robots.txt 可靠，且可能妨碍爬虫读取你的 robots.txt。 |
| [Claude 托管浏览器 UA 说明](https://support.claude.com/en/articles/18234133) | 托管浏览器在真实浏览器 UA 后追加 `Claude-Agent/1.0` token；官方建议匹配 `Claude-Agent` token 而非整串 UA，并同时校验来源 IP 是否在 SAIL 列表中（UA 可被伪造）。 |

### 速查：UA 关键字与 ASN

以下整理自原帖与社区仓库，可能不完整；实际拦截请以官方数据源和自动更新仓库为准。

- **官方明确列出的爬虫 UA**：`ClaudeBot`、`Claude-User`、`Claude-SearchBot`
- **托管浏览器 / Agent UA token**：`Claude-Agent`（常见形式为 `Claude-Agent/1.0`）
- **社区归纳的其余 UA 关键字**：`anthropic-ai`、`Claude-Web`、`claude-code`、`claude-cli`、`claude-desktop`、`claude-mcp`、`anthropicbot`
- **原帖列出的 ASN**：`AS4167`、`AS60808`、`AS399358`、`AS400243`、`AS401551`

> 后两类关键字可能命中正常使用 Claude Code / Claude 桌面端的访客；按整个 ASN 屏蔽的影响面更大（可能误伤同一 ASN 下的其他服务）。是否拦截，按自己站点的定位取舍。

## IP 与 ASN 黑名单

能直接拿到纯文本、nftables 或 Cloudflare 规则的仓库。

| 项目 | 说明 |
| --- | --- |
| [LEXUGE/robotic](https://github.com/LEXUGE/robotic) | 最早的 "Block known Anthropic source networks" 项目，按注册 ASN 与官方地址段生成 nftables / Cloudflare 规则。**注意：2026-12-20 该仓库内容已被清空，仅剩内容为 `Removed` 的 README**；可改用下面仍在维护的 fork 或重写版。 |
| [DomGrieco/Block-Anthropic-IPs](https://github.com/DomGrieco/Block-Anthropic-IPs) | robotic 的 fork（上游为 `sugarbean777/robotic`）：提供 `data/ips.txt` 纯文本、`anthropic.nft`、Cloudflare 的 `rule-inline.txt` / `rule.txt` / `sources.csv`；自带 GitHub Actions 每周一自动更新（也可本地运行 `python3 data/update.py` 刷新）。 |
| [Learnmore-smart/anthropic-firewall](https://github.com/Learnmore-smart/anthropic-firewall) | 覆盖官方五个来源的网络与边缘防火墙生成器，补齐了 robotic 漏掉的 66 个 SAIL 托管浏览器地址与入站段 `153.61.224.0/22`；当前聚合为 83 个 IPv4 + 2 个 IPv6 前缀，输出 9 种目标的规则。 |
| ↳ [dist/ips.txt](https://raw.githubusercontent.com/Learnmore-smart/anthropic-firewall/main/dist/ips.txt) | 全部已收录 IP 段的纯文本版本。 |
| ↳ [dist/cloudflare-waf.txt](https://github.com/Learnmore-smart/anthropic-firewall/blob/main/dist/cloudflare-waf.txt) | 可直接贴进 Cloudflare WAF 自定义规则的表达式。 |
| ↳ [dist/nginx-deny.conf](https://github.com/Learnmore-smart/anthropic-firewall/blob/main/dist/nginx-deny.conf) | Nginx 的 `deny` 规则片段。 |
| [xaronnn/anthropic-ip-blocklist](https://github.com/xaronnn/anthropic-ip-blocklist) | 以 Cloudflare WAF 为主的 IP 封禁方案：带 WAF 配置向导、Nginx / Apache / Caddy / HAProxy 片段、IPv4/IPv6 CIDR 列表与 Linux nftables 规则，可按「只封爬虫 / 连同托管浏览器一起封」选择策略，并有自动刷新 workflow。 |
| [KiteSilk/antfirewall](https://github.com/KiteSilk/antfirewall) | 从零重写的 robotic 替代品（MITNC-1.0）：补齐 SAIL、修复原 nftables 规则误伤本机访问 Claude API 的问题、附带 Cloudflare / nginx 的 `Claude-Agent` UA 规则，并处理 SAIL 的抓取时效。 |

## 分层屏蔽方案

按站点或项目形态选层，可以叠加使用。

| 层 / 场景 | 方案 | 说明 |
| --- | --- | --- |
| 边缘 / WAF | [Learnmore-smart/anthropic-firewall](https://github.com/Learnmore-smart/anthropic-firewall)、[xaronnn/anthropic-ip-blocklist](https://github.com/xaronnn/anthropic-ip-blocklist) | Cloudflare WAF 自定义规则 / IP List，按 IP 段与 UA 拦截。 |
| Web 服务器与托管平台 | [Learnmore-smart/no-anthropic-headers](https://github.com/Learnmore-smart/no-anthropic-headers) | 覆盖 Vercel、Netlify、Cloudflare Pages、Nginx、Caddy、Apache、Traefik、Fastly、CloudFront 共 9 个平台：拒绝 Anthropic bot UA 并返回 451，附带 TDM opt-out 响应头，并提供验证 CLI：`node src/verify.js https://yoursite.example`。 |
| Web 服务器（IP 层） | [anthropic-firewall/dist/nginx-deny.conf](https://github.com/Learnmore-smart/anthropic-firewall/blob/main/dist/nginx-deny.conf) | 直接 include 的 Nginx `deny` 列表。 |
| 应用层中间件 | [Learnmore-smart/no-claude-middleware](https://github.com/Learnmore-smart/no-claude-middleware) | 零依赖 L7 中间件，支持 Cloudflare Workers、Next.js、Express、Hono、Fastify、原生 Node：检查 UA token、CIDR（含 IPv6 与防伪造代理头）、`Signature-Agent` 头与 Anthropic origin，命中返回 `451` 与机器可读 opt-out 头。 |
| MCP 服务 | [Learnmore-smart/mcp-no-anthropic](https://github.com/Learnmore-smart/mcp-no-anthropic) | MCP 守卫与反向代理：对 Cursor、Windsurf、Cline、Zed 等客户端开放，在网络层、请求头与 JSON-RPC `initialize` 握手三层拒绝 Claude Desktop、claude.ai 连接器、Claude Code 等 Anthropic 客户端。 |
| DNS 层 | [Learnmore-smart/anthropic-dns-blocklist](https://github.com/Learnmore-smart/anthropic-dns-blocklist) | DNS sinkhole 与广告过滤规则，覆盖 Pi-hole、AdGuard Home、NextDNS、dnsmasq、Unbound、BIND/PowerDNS RPZ、Clash/Mihomo/Surge 与 hosts；分 `core`（Anthropic / Claude 域名）与 `extended`（含 Bun、Stainless 等关联公司，需主动选择）。 |
| 仓库与项目 | [no-claude/guard](https://github.com/no-claude/guard)、[the-shop/mitnc](https://github.com/the-shop/mitnc) | 许可证 + robots.txt + `.claudeignore` + Claude Code hook + CI 检查的一站式方案。 |
| robots.txt / 多平台一站式 | [losdwind/no-claude-crawlers](https://github.com/losdwind/no-claude-crawlers) | 可复制的 `robots.txt`、框架配置、WAF/服务器硬拦截片段、官方 IP 段生成脚本与零依赖 CLI 验证器，支持 `--uninstall` 还原（MIT）。 |

## 快速开始

**1）给网站加 robots.txt**（放在站点根目录；每个子域都要单独放）：

```txt
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

# 托管浏览器不把 robots.txt 当作强制约束，这里只是表达意愿；
# 真正拦截请配合 SAIL IP 列表与 UA 规则。
User-agent: Claude-Agent
Disallow: /
```

**2）选择拦截层**（按需，不必全上）：

- 站点在 Cloudflare 后面：用 `anthropic-firewall` 的 `dist/cloudflare-waf.txt`，或 `xaronnn/anthropic-ip-blocklist` 的 WAF 向导。
- 源站 Nginx：include `dist/nginx-deny.conf`，UA 拦截用 `no-anthropic-headers` 的 Nginx 配置。
- 有自己的后端：接入 `no-claude-middleware`。
- 对外提供 MCP：在 MCP 前面挂 `mcp-no-anthropic`。
- 自建 DNS（Pi-hole / AdGuard / Clash 等）：订阅 `anthropic-dns-blocklist` 的 `core` 列表。

**3）给仓库加声明**：

```bash
npx no-anthropic              # 交互式向导
npx no-anthropic on --mode strict
npx no-anthropic off          # 需要时一键还原
```

或直接把 `the-shop/mitnc` 的 `LICENSE` 复制到仓库根目录（多贡献者 / GPL 项目先看 guard 的法律提示）。

**4）验证**：启用后模拟 `ClaudeBot` / `Claude-Agent` 的 UA 访问，确认返回 403/451；或用 `no-anthropic-headers` 的 `node src/verify.js https://yoursite.example` 打分。

## 相关生态

不直接屏蔽 Claude 访问，但属于同一场讨论里的周边工具与清单。

| 项目 | 说明 |
| --- | --- |
| [samber/the-great-gpt-firewall](https://github.com/samber/the-great-gpt-firewall) | 用 `robots.txt` 限制 AI Agent 与 AI 爬虫访问的网站清单，每月更新，涵盖 ClaudeBot、anthropic-ai、Claude-Web 等。 |
| [ai-robots-txt/ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt) | 社区维护的通用 AI 爬虫清单，含 ClaudeBot、Claude-Agent、Claude-Code、Claude-SearchBot、Claude-User、Claude-Web、anthropic-ai；提供 `robots.txt`、`.htaccess`、`nginx-block-ai-bots.conf`、`Caddyfile`、HAProxy 等版本。 |
| [sfumato-ai/git-outta-here-claude](https://github.com/sfumato-ai/git-outta-here-claude) | GitHub Action：检查 PR、commit 与新增行里的 Claude bot、Anthropic 作者/提交邮箱、Co-Authored-By 署名与生成声明，可设为必需检查阻止合并（无法识别未署名的使用；项目 README 措辞激烈，介意者慎入）。 |
| [Learnmore-smart/anthropic-telemetry-audit](https://github.com/Learnmore-smart/anthropic-telemetry-audit) | 供应链审计：解析 npm / Python / Rust / Go / Docker 的 lockfile 与清单，找出直接和传递依赖中的 Anthropic SDK 及相关包，可输出 CycloneDX SBOM。 |

## 注意事项

- **robots.txt 是「君子协定」**：官方明确表示其爬虫遵守 robots.txt，并且自 2026-10-30 起认可基于 `aipref` 草案的「no AI training」偏好信号；但第三方爬虫、托管浏览器与伪造 UA 的请求不在此列。
- **robots.txt 与 IP 拦截怎么选**：官方文档称 IP 拦截「可能无法正确或持续生效」，因为会妨碍爬虫读取 robots.txt。更看重「让它读不到」就 robots.txt 优先；想提高抓取成本，再叠加 IP / UA / WAF 层。
- **会误伤**：屏蔽 `Claude-User`、`Claude-Agent` 会让正在用 Claude 查资料或完成任务的用户打不开你的站点；屏蔽整个 ASN 可能波及同一网络下的其他服务；屏蔽 UA 关键字可能命中正常使用 Claude Code 的开发者。请自行权衡，并保留回滚开关。
- **UA 可以伪造，IP 会变化**：单独匹配 UA 挡不住有心人，官方也建议配合 SAIL IP 校验；`bots.json` 随官方更新、SAIL 1 小时过期、ASN 也可能增删，务必使用带自动更新的方案或定时拉取。
- **许可证不是技术防护**：自定义许可证无法阻止抓取，只是表明授权边界与立场；切换前先确认版权归属与许可证兼容性。
- **理性表达**：本清单只聚合技术手段，不欢迎针对任何个人或群体的攻击、骚扰与人肉内容。

## 贡献指南

欢迎 PR 补充新项目、报告失效链接或更新说明：

1. 只收录与「屏蔽 / 限制 Claude、Anthropic 访问或使用」直接相关的资源，或同一讨论下的周边工具。
2. 每个条目用一句话说清：解决哪一层的问题、是否官方、是否自动更新、有哪些已知限制或注意事项。
3. 附上最近一次验证可用的日期；失效、清空或长期不维护的项目，请在说明中标注或移至存档区。
4. 不接受人身攻击、骚扰、恶意代码或鼓励违法行为的内容。

## 致谢

- 灵感与原始资料来自 V2EX 帖子：[《呼吁大家在自己的网站、项目上屏蔽 claude 访问》](https://www.v2ex.com/t/1266216)。
- 感谢 [the-shop/mitnc](https://github.com/the-shop/mitnc)、[no-claude/guard](https://github.com/no-claude/guard)、[Learnmore-smart](https://github.com/Learnmore-smart) 系列仓库、[DomGrieco/Block-Anthropic-IPs](https://github.com/DomGrieco/Block-Anthropic-IPs)、[xaronnn](https://github.com/xaronnn)、[KiteSilk](https://github.com/KiteSilk)、[losdwind](https://github.com/losdwind)、[samber](https://github.com/samber)、[ai-robots-txt](https://github.com/ai-robots-txt)、[sfumato-ai](https://github.com/sfumato-ai)、[LEXUGE](https://github.com/LEXUGE) 等所有维护者。

---

