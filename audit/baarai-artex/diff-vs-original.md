# 与原版的差异

BaaRai 基准 `becc47a58fa8859274a9fcd5cd9e599173f5445b`（2026-11-29 07:19:15 香港时间）。原版当前 `6bbeac588d04e4640ca1655b81666e3c411ac0d6`（2026-11-27 15:59:54 香港时间）。本仓镜像 `a05a886d3da624bd070f9b984025e27dfa82bdb6`（2026-11-09 16:17:03 香港时间）。上次审计基线 `253a8eeac3b278cd4ff383674a31a0edcc34e143`（2026-11-23 18:44:27 香港时间）。旧定版 `e6ec56999175509551a1e43a3ee3b053d0941bd9`（0.3.15，2026-10-07 20:54:02 香港时间）。对比时间 2026-11-30 01:50 香港时间（UTC+8）。口径是 `git diff` 的递归树，不是 GitHub compare。

结论：这是同源续维护。到 0.3.15 为止源码树与原版相同，提交哈希被签名剥离改写；之后是维护者主导的英文社区版，修了两处原版高危，换了执行引擎和更新通道，并扩大了镜像里的工具面。没有看到换皮式的第三方回传。

## 三条原版线的关系

结论：RuoJi6 是 a05a886 和 253a8eea 的后代；BaaRai 与这三条在 0.3.15 的树对齐，但提交对象从 2026-08-07 的共同祖先之后就不再共享。

- `a05a886` 是 `253a8eea` 的祖先，`253a8eea` 是 RuoJi6 HEAD 的祖先。a05a886 到 253a8eea 是 53 个提交，253a8eea 到 RuoJi6 HEAD 是 17 个。e6ec569 到 RuoJi6 HEAD 是 327 个。
- BaaRai 不包含 a05a886、253a8eea 或 RuoJi6 HEAD 的提交，也不包含 e6ec569 这个提交对象。它包含另一枚提交 `d1196853dc9567977cb36eed8f7912b6e27f2c9f`，树与 e6ec569 相同。
- `git merge-base` 只有 `ad9f14f140eb240d635c896aceb39ef40af4b2dd`。两边根提交同为 `0ef8561411dd1757e41ba3c45d1436e1fd3774f1`。
- 因此：Silver 镜像落后于 RuoJi6；PR #6 的 253a8eea 是 RuoJi6 线上的一点，不是 BaaRai 的祖先；BaaRai 的内容起点是 0.3.15 那棵树，不是 a05a886，也不是 253a8eea。

## 历史是否被改写

结论：提交对象被改写，作者身份没有整段替换。改写原因是去掉 GPG 签名。树对比说明 0.3.15 之前内容没有另起一套。

- 共同祖先到 0.3.15：两边各 444 个提交。按作者时间、作者名和说明配对后，444 棵树全部相同。其中一对说明文字不同，是因为它引用的父提交哈希不同，树哈希仍是 `954e1bccc347fda090615a1df8fbd6f5fe6fd5a7`。
- 同一段里，原版 55 个提交带 `gpgsig`，二开 0 个。较早的一对「add Cairn」树和父提交相同，原版多一段签名，所以哈希不同。签名改变哈希，后面的父指针全部跟着变。
- `update.sh` 第 57–58 行写明：2026-10-23 之前克隆的工作副本会遇到不能快进的历史改写。
- 0.3.15 两边的作者和提交者仍是 Autumn-27，时间相同。`.mailmap` 只有一条：把一个地址显示成 Xiaobo。没有把历史作者批量改成 BaaRai。
- 影响：GitHub compare 会把签名剥离后的整段历史显示成巨大分叉。文件级结论必须以树为准。验证旧的 0.3.15 审计时，应对 `d1196853` 的树，而不是要求提交哈希等于 e6ec569。

## 规模

结论：内容增量从 0.3.15 那棵树算起。提交计数若从 merge-base 算，会把改写过的旧历史也算进「二开独有」。

| 口径 | 新增 | 删除 | 修改 | 提交 |
|---|---|---|---|---|
| 树：相对 e6ec569 | 676 | 25 | 442 | 二开自 d1196853 起 1222 个；原版自 e6ec569 起到 RuoJi6 HEAD 327 个，两边提交对象不共享 |
| 树：相对 a05a886 | 676 | 157 | 446 | `rev-list`：BaaRai 有而 a05a886 没有 1666 个（含改写的旧提交）；a05a886 有而 BaaRai 没有 701 个 |
| 树：相对 253a8eea | 674 | 234 | 452 | 253a8eea 不在 BaaRai 历史中 |
| 树：相对 RuoJi6 HEAD | 674 | 259 | 453 | BaaRai 独有 1666，RuoJi6 独有 771（同样含改写段） |

文件数：BaaRai 1251，RuoJi6 HEAD 836，a05a886 732。重命名检测打开后，相对 e6 与 a05a886 的增删改计数不变，说明这批差异不是纯重命名。

二开新增的顶层目录包括 `archivestore`、`chatbridge`、`egress`、`egress-guard`、`extension`、`hardening`、`knowledge`。删除的顶层目录包括 `selfupdate` 和 `llmhttp`。

## 子系统

结论：控制面仍是原来的 Go 服务。变化集中在语言、闸门、更新通道和镜像里的工具。

- 功能：目标门、出口噪声、聊天桥（Telegram 长轮询）、S3 冷归档、浏览器录流量、ScopeSentry 同步、任务预算、OpenAI 兼容预设。入站 MCP 服务文件 `mcp_server.go` 不在二开树里；`/api/mcp` 管理接口还在，且在 JWT 之后。
- UI：中文界面改为英文，并带多语言资源。品牌改为 BaaRai 的发行说明和 Discord 链接（`https://discord.gg/VKyvMTcgXh`，只出现在 README 徽章上）。
- LLM：仍支持 Anthropic 与 OpenAI 兼容端点，并增加 Ollama 与 bedrock-gateway 格式。没有写死一个会在启动时调用的厂商。Web 搜索是另一路，默认关。
- 更新器：进程内替换二进制的包已删除。可选检查指向 `api.github.com/repos/BaaRai/ARTEX/releases/latest`，只读 tag。`update.sh` 用 `git pull --ff-only` 后本地构建。
- 鉴权：首次设密增加 setup token。登录增加每 IP 限速。JWT 不再进查询串。Cookie 写操作要求同源。
- 安装与发布：默认 Compose 从本仓库构建，不再拉一个第三方命名空间的 `latest`。GHCR 是可选文件。Release 工作流写了校验和、SBOM 和 provenance。
- 遥测：`llmrec` 的 context telemetry 写入本地库，默认开，可由 `ARTEX_CONTEXT_TELEMETRY=0` 关掉。它不是向外的统计端点。
- 文档、品牌、许可证：README 自称 Autumn-27 的社区续作，AGPL-3.0。`LICENSE` 仍是 AGPL-3.0 正文。Go 模块路径仍是 `github.com/Autumn-27/artex`。Norma 仍是 Apache-2.0。未逐文件清点版权头，不把「合规已保持」写成律师结论。声明本身还在。

## 外联域名与端点

结论：没有在启动路径上发现写死的统计或错误上报。新增的外联要么默认关闭，要么是操作者配置的，要么只在构建或 CI 里发生。

| 端点 | 何时发生 | 相对原版 |
|---|---|---|
| `https://api.github.com/repos/BaaRai/ARTEX/releases/latest` | `ARTEX_UPDATE_CHECK` 为 1/true/on/yes 时，最多 24 小时一次，只取 `tag_name`（`server/update_check.go` 第 15–18、62–69 行） | 原版 selfupdate 访问 `RuoJi6/ARTEX` 并下载二进制。二开删掉下载 |
| `https://api.telegram.org` | 配置了聊天桥之后长轮询（`chatbridge/telegram.go` 第 25 行） | 原版通知已有 Telegram。二开做成入站桥，默认无配置则不连 |
| `https://html.duckduckgo.com` | Web 搜索后端 `ddgs`。总开关默认 false（`server/manager.go` 第 539、1064 行） | 二开搜索后端 |
| `https://api.search.brave.com` | 后端 `brave-free`，无密钥则搜索关闭 | 二开 |
| `https://api.tavily.com` | 后端 `tavily`，无密钥则关闭 | 二开 |
| `https://api.keenable.ai/v1/search` 与 `/v1/search/public` | 后端 `keenable`。请求带 `X-Keenable-Title`（Norma `tool/websearch.go` 第 462–463 行） | 二开。可选，且会向对方标识调用方 |
| 操作者填写的 LLM Base URL | 对话与任务 | 原版就有。二开增加 Ollama 默认地址和 bedrock-gateway |
| `ARTEX_ARCHIVE_S3_ENDPOINT` | 仅当归档存储设为 s3 | 二开。无写死桶 |
| `https://get.docker.com` | `install.sh` 在列出的发行版上安装 Docker | 原版就有，二开缩小了发行版范围 |
| `https://api.deepseek.com/chat/completions` | GitHub Actions 机器人，且密钥已设置（`.github/scripts/bot.sh` 第 35 行） | 二开 CI，不是产品进程 |
| `ghcr.io/baarai/artex` | 使用 `docker-compose.ghcr.yml` 时 | 二开发布通道。默认 Compose 不拉它 |
| GitHub Releases、nodejs.org、PyPI、npm、sqlmap、nuclei-templates | 镜像构建 | 二开把清单写进 Dockerfile，并给部分文件加了 digest |
| `host.docker.internal` | Compose 额外主机名，指向宿主网关 | 二开。不是一个公网域名，但是一条到宿主的路径 |
| `redhaze.top` | 只出现在 `sidequestion/` 的旧验证记录 | 原版就有，不是新增回调 |

原版用于出口探测的 `api.ipify.org` 与 `ifconfig.me` 没有在二开的非测试 Go 源里再被搜到作为默认探测。本单不把「没搜到」写成运行时已证明不会探测。

## 更新器

结论：进程内换二进制已删除。剩下的通道不校验发布签名，只在操作者选择时拉 Git 或查询 tag。

- 仓库：版本检查写死 BaaRai/ARTEX，不是可配置的任意仓库。`update.sh` 的 `git pull` 跟随克隆时的 remote，不在脚本里写死 URL。
- 校验：版本检查不下载文件。`update.sh` 不核对 SHA256SUMS，也不运行 `gh attestation verify`。Release 工作流给 zip 做了校验和与 provenance，那是发布产物，不是这个脚本的升级路径。
- 签名：工作流使用 GitHub artifact attestation。本单没有拿一个已发布 zip 做验证。v0.7.0 的 GHCR 镜像按文件自己的注释还不存在。

## 执行面、鉴权、默认配置

结论：执行面还在，并且镜像里的工具更多。鉴权比原版严。几项危险开关的默认值是关。

- 新增执行面：镜像内的 nuclei、httpx、subfinder、katana、ffuf、dalfox、sqlmap、bbot、nmap、hashcat、hydra、john、ncrack，以及自定义 Python。它们由智能体的 Bash 或脚本工具启动，受 B-01 的规则和降权约束。浏览器扩展是操作者本机的另一条采集面。流量篡改钩子在 `/api/traffic/hooks`，注释写明要 `ARTEX_TAMPER_HOOKS_ENABLED`，路由在 JWT 之后。
- 鉴权：setup token、登录限速、同源 Cookie、JWT 不进 URL、口令版本。`/api/auth/*` 仍整体免 JWT，init 和改密在处理函数里自己检查。健康检查对无令牌的调用只返回 `ok`。
- 默认配置：HTTP 与代理在二进制里绑回环；Docker CMD 改回所有网卡；Compose 宿主端口回环；目标门关；Web 搜索关；更新检查关；共享浏览器关；归档存储 local；噪声策略 off；降权在 root 上默认开。

## 许可证与署名

结论：AGPL-3.0 的文件和 README 声明都还在。构建使用的 Norma 与 README 的链接不一致。

- `LICENSE` 是 GNU AGPL-3.0 正文。README 第 1105–1111 行写了修改后经网络提供时要给用户源码。GitHub API 的 SPDX 为 AGPL-3.0。
- 署名：README 第 1090 行指向 Autumn-27，并说明原仓库已不公开。模块路径未改。Norma 的 Apache-2.0 许可还在 BaaRai/Norma 仓库里。
- 未做逐文件版权头对比，因此不写「每个文件的版权通知都合格」。

## 原版已知高危

结论：五条里没有一条原样留在二开的默认路径上。两条已去掉或挡住，三条变成更窄的形态。RuoJi6 当前 main 仍保留旧形态。

| 问题 | 二开 | 证据 | 原版当前 |
|---|---|---|---|
| selfupdate 写死上游并替换二进制 | 删除 | 无 `selfupdate/`。检查只读 tag：[update_check.go 第 18 行](https://github.com/BaaRai/ARTEX/blob/becc47a58fa8859274a9fcd5cd9e599173f5445b/server/update_check.go#L18) | 仍在。[github.go 第 18 行](https://github.com/RuoJi6/ARTEX/blob/6bbeac588d04e4640ca1655b81666e3c411ac0d6/selfupdate/github.go#L18) `Repo = "RuoJi6/ARTEX"` |
| `/api/auth/init` 无鉴权抢占 | 已修复 | [auth.go 第 505–532 行](https://github.com/BaaRai/ARTEX/blob/becc47a58fa8859274a9fcd5cd9e599173f5445b/server/auth.go#L505) 要求 setup token。默认监听 [main.go 第 108 行](https://github.com/BaaRai/ARTEX/blob/becc47a58fa8859274a9fcd5cd9e599173f5445b/cmd/artex/main.go#L108) 为 `127.0.0.1:8787`。残留见 B-11 | 仍在。`cmd/artex/main.go` 第 59 行默认 `:8787`。`auth.go` 的 init 不检查 setup token |
| 管理员自定义工具执行 Python/Bash | 变化 | [customtool.go 第 539 行](https://github.com/BaaRai/ARTEX/blob/becc47a58fa8859274a9fcd5cd9e599173f5445b/server/customtool.go#L539) 仍执行。降权在 [execpriv.go 第 12–27 行](https://github.com/BaaRai/ARTEX/blob/becc47a58fa8859274a9fcd5cd9e599173f5445b/server/execpriv.go#L12)。未命中规则仍放行：[guard.go 第 179–181 行](https://github.com/BaaRai/ARTEX/blob/becc47a58fa8859274a9fcd5cd9e599173f5445b/guard/guard.go#L179) | 仍在，且无这套 uid 降权 |
| `install.sh` 管道执行 get.docker.com | 变化 | [install.sh 第 89–91 行](https://github.com/BaaRai/ARTEX/blob/becc47a58fa8859274a9fcd5cd9e599173f5445b/install.sh#L89) 只对列出的发行版管道执行 | 仍在 |
| Dockerfile 远程脚本与浮动版本 | 变化 | NodeSource 管道已不在。基础镜像带 digest。apt 仍不钉版本，[第 284 行](https://github.com/BaaRai/ARTEX/blob/becc47a58fa8859274a9fcd5cd9e599173f5445b/Dockerfile#L284) 全局 npm 无完整性校验 | 仍在。`Dockerfile` 第 21 行管道执行 NodeSource，第 27 行 `@latest` |

PR #6 里另外几条，在二开上的状态：F-05 查询串 JWT 已不在 `extractToken`。F-07 `x/net` 已到修复版本 0.62.0。F-10 登录限速已加上。F-03 的代理无认证和 `SslInsecure: true` 仍在，宿主发布默认改回环。F-04 镜像仍无 `USER`。这些写在 findings.json，不重复展开。

## 维护者与提交来源

结论：0.3.15 之后的提交以 BaaRai 为主，2026-11 明显变密。没有大段无说明的二进制或混淆载荷。

- 0.3.15 之后 1222 个提交的作者计数前几名：BaaRai 934，Coff0xc 60，protonmatter 20，Chubboy Ren 18。其余为个位数到十位数的提交。月份：2026-10 有 145 个，2026-11 有 1077 个。
- 仓库 API 在约 2026-11-30 01:37 香港时间返回 `stargazers_count` 25467、`forks` 9318、`created_at` 2026-10-08T21:14:39Z。本单没有核对这些数字的来源。
- 跟踪文件里没有可执行文件或压缩包。大于 300KB 的是截图、`web/package-lock.json`，以及 `knowledge/data/attack.json` 与 `cwe.json`。没有发现混淆的 Go 源或编码后的第二阶段载荷。知识 JSON 未逐条读完。
