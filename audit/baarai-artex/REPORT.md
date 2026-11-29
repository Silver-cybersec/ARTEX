# BaaRai/ARTEX 只读审计

阅读对象：https://github.com/BaaRai/ARTEX ，`main` @ `becc47a58fa8859274a9fcd5cd9e599173f5445b`。对照原版 https://github.com/RuoJi6/ARTEX `main` @ `6bbeac588d04e4640ca1655b81666e3c411ac0d6`。本文件只记录静态阅读和只读查询。未运行仓库脚本，未安装依赖，未构建，未启动 Compose，未拉镜像层。未启用 pstack，未执行 interrogate。

**结论：** 这是从原版 0.3.15 同一棵源码树继续维护的社区二开，不是重写，也不是换皮。提交哈希从 2026-08 起与原版不同，是因为签名被去掉后父指针整链改变；到 0.3.15 为止树一致。其后的改动把安装抢占和进程内换二进制拿掉，把执行引擎换成维护者自己的 Norma，并在镜像里加入侦察工具。未发现隐藏回传、仿冒包或未授权设密窗口。智能体仍能执行命令，Docker 默认把子进程降权。发现 高 0、中 5、低 6。

查询时间：2026-11-30 01:43–01:50 香港时间（UTC+8；OSV 批量查询起点 2026-11-29T17:43:29Z）。

## 基准

结论：开工时看到的 BaaRai HEAD 到写报告时没有变。原版三条线都可读，私库旧审计读不到。

- BaaRai 基准：`becc47a58fa8859274a9fcd5cd9e599173f5445b`。[提交](https://github.com/BaaRai/ARTEX/commit/becc47a58fa8859274a9fcd5cd9e599173f5445b)。作者 BaaRai。git 时间 2026-11-29 00:19:15 +0100，即 2026-11-29 07:19:15 香港时间。说明为合并 PR #685。GitHub API 的 `pushed_at` 为 2026-11-28T23:19:18Z，即 2026-11-29 07:19:18 香港时间。最新 tag `v0.7.0` 指向 `22ae88afabf66e47e73644a0528d8b427c4c80b8`，HEAD 在该 tag 之后。`fork` 字段为 false。描述与派工一致。许可证 API 为 AGPL-3.0。
- 原版当前：RuoJi6/ARTEX `6bbeac588d04e4640ca1655b81666e3c411ac0d6`（v0.3.32）。时间 2026-11-27 15:59:54 香港时间。
- 本仓镜像：Silver-cybersec/ARTEX `a05a886d3da624bd070f9b984025e27dfa82bdb6`。时间 2026-11-09 16:17:03 香港时间。它是 RuoJi6 历史的祖先，不是 BaaRai 历史的祖先。
- 上次审计基线：本仓 PR #6 读的是 `253a8eeac3b278cd4ff383674a31a0edcc34e143`（v0.3.31，2026-11-23 18:44:27 香港时间）。它在 RuoJi6 线上、在 a05a886 之后，不在 BaaRai 历史里。
- 内容分叉：原版 `e6ec56999175509551a1e43a3ee3b053d0941bd9` 与二开 `d1196853dc9567977cb36eed8f7912b6e27f2c9f` 树哈希同为 `bcee5171ddb6ce4d8daacbd13b6b36d5f7601b2b`（0.3.15，git 时间 2026-10-07 08:54:02 -0400，即 2026-10-07 20:54:02 香港时间）。
- 共同祖先提交：`ad9f14f140eb240d635c896aceb39ef40af4b2dd`（2026-08-07 09:32:01 -0400，即 2026-08-07 21:32:01 香港时间）。两边根提交都是 `0ef8561411dd1757e41ba3c45d1436e1fd3774f1`。
- 私库 ruce-b/artex-0315-audit PR #1：当前 GitHub 连接看不到该仓库。结论写未核实，不沿用其正文。
- 本仓 PR #6（head `ac0e3b47439ac73de50993f40396c9f83fea7193`，其父附近 `3087ae11`）的原版风险清单已复用，并在 RuoJi6 当前 main 上复核了仍在的条目。

## 与原版的区别（摘要）

结论：二开是同源续维护。可信度来自树对比和模块代理，不来自 GitHub compare。

- 到 0.3.15 为止，444 对提交的树全部相同。原版这段有 55 个带 GPG 签名的提交，二开对应提交签名为 0。签名一掉，后续提交哈希全部改变。`update.sh` 第 57–58 行自己写了 2026-10-23 的历史改写。作者名没有整段改掉：0.3.15 两边都仍是 Autumn-27。`.mailmap` 只有一条地址映射。
- 0.3.15 之后二开 1222 个提交，其中作者 BaaRai 934 个。时间集中在 2026-10（145）和 2026-11（1077）。仓库创建于 2026-10-08T21:14:39Z，即 2026-10-09 05:14:39 香港时间，与第一条 BaaRai 提交同一分钟。
- 相对 e6ec569 的树：676 增、25 删、442 改。相对 a05a886：676 增、157 删、446 改。相对 RuoJi6 HEAD：674 增、259 删、453 改。未开重命名检测，纯重命名会计成删加增。
- 功能上新增出口治理、目标门、聊天桥、S3 冷归档、浏览器扩展、镜像内 nuclei/sqlmap/bbot 等。删除进程内 `selfupdate` 和入站 `/mcp` 服务文件。界面与文档改为英文，许可证声明仍是 AGPL-3.0。
- 执行引擎 `go.mod` 第 83 行把 `github.com/Autumn-27/norma` 替换为 `github.com/BaaRai/Norma v0.4.12`。模块代理上的源提交是 `6f8b270a424f028cd4657b6a91dd92277b13163b`，与该 tag 一致。README 第 1000 行仍链到 Autumn-27/norma，和构建不符。

细节在 [diff-vs-original.md](diff-vs-original.md)。

## 发现分级

结论：没有新的隐藏后门，也没有恢复原版那种免令牌抢占。剩下的中危是执行面、容器监听和构建期远程内容。

| 级别 | 数量 | 条目 |
|---|---|---|
| 高 | 0 | 无 |
| 中 | 5 | B-01 默认放行的执行面；B-02 容器内全网卡与无认证代理；B-03 安装脚本与未钉死的构建输入；B-04 镜像内 Python 包通告；B-05 宿主网关 |
| 低 | 6 | B-06 浏览器扩展；B-07 CI 把议题送到 DeepSeek；B-08 示例口令占位；B-09 开发脚本端口；B-10 GHCR `latest`；B-11 安装令牌出现在 stderr |

原版已知高危在二开里的状态：

| 原版问题 | 二开 | 原版当前 main |
|---|---|---|
| selfupdate 写死上游仓并替换二进制 | 删除。改为可选的版本查询，不下载二进制 | 仍在。`selfupdate/github.go` 第 18 行 `RuoJi6/ARTEX` |
| `/api/auth/init` 无鉴权抢占 | 已修复。必须持有启动时打印的 setup token | 仍在。`auth.go` 无 setup token；默认 `-addr :8787` |
| 管理员自定义工具执行 Python/Bash | 变化。能力仍在，Docker 默认降权，智能体新建工具要审批 | 仍在，且无二开这套降权 |
| `install.sh` 管道执行 get.docker.com | 变化。仍在，但只限列出的发行版 | 仍在 |
| Dockerfile 远程脚本与浮动版本 | 变化。NodeSource 管道已去掉，基础镜像和部分二进制已钉 digest；apt、浏览器和 bbot 额外依赖仍浮动 | 仍在。NodeSource 管道和 `@latest` 仍在 |

## 架构

结论：控制面仍是单管理员的 Go HTTP 服务；二开把智能体子进程、出口和目标审批从「默认同用户直接执行」拆成可选闸门，默认只打开降权，不打开目标门。

- 入口：`cmd/artex`。HTTP 默认 `127.0.0.1:8787`，记录代理默认 `127.0.0.1:8788`。`/api/` 在 CORS 与 JWT 之后。`/api/auth/*`、`/api/health`、`/api/ready` 免 JWT。页面静态资源不要求 JWT。
- 数据：PostgreSQL 存任务与口令哈希。数据目录存工作区、流量和 CA。JWT 与静态密钥放到 `/app/keys`，Compose 单独挂载 `./keys`。
- 二开新增或明显重构的组件：`egress`、`egress-guard`、`chatbridge`、`archivestore`、`extension`、`hardening`、`knowledge`、`intercept` 里的目标门。删除 `selfupdate` 与 `llmhttp` 目录。
- 信任边界：操作者浏览器持有 JWT；智能体工具在 executor 用户里跑；记录代理能解密它拦截的 TLS；宿主持有 `./data`、`./keys`、`./skills`。`host.docker.internal` 把宿主网关放进容器的名字解析。

## 代码安全

结论：产品本身就是渗透平台，镜像里的 nmap、nuclei、sqlmap、hashcat 是这个能力的一部分。对部署者的真实风险是默认放行、容器内监听，以及非 root 时不降权。

- 高：无。原版「谁先访问谁成为管理员」在这条默认路径上不成立。设密需要 stderr 上的一次性令牌，二进制默认只绑回环，Compose 宿主端口默认回环。
- 中：B-01 至 B-05。执行面与隔离、容器监听、安装与构建的远程输入、镜像 Python 通告、宿主网关。
- 低：B-06 至 B-11。
- 已核对、不单列成未修复高危：JWT 不再从查询串读取（`server/auth.go` 第 276–285 行）。登录每 IP 每分钟 10 次（`server/login_limit.go` 第 16–18 行）。管理员 JWT 仍是 7 天（第 31 行），改密会推进口令版本。持久化工具（自定义工具、MCP、技能）有内置审批种子。Web 搜索默认关闭（`server/manager.go` 第 539 行）。更新检查默认关闭，只取 GitHub release 的 tag，不换二进制。
- 抽查未发现写死的云访问密钥或 Telegram bot token。这不是全库密钥扫描。

## 供应链

结论：892 个已钉版本的 Go、npm、PyPI 包没有 `MAL-` 通告。这不等于依赖源码已确认无恶意。执行引擎被替换到 BaaRai/Norma，模块代理上的 git 提交与本单读到的 tag 一致。详见 [supply-chain.md](supply-chain.md)。

## 功能与使用（未实测）

结论：README 的主路径在源码里都有入口。几处默认值与文档不一致。下表全部是静态对照。

| 宣称 | 实现 | 对照 |
|---|---|---|
| 自托管、模型无关的自主渗透平台（README 起首） | `cmd/artex`，前端在 `web/`，内嵌需构建进 `server/webui/dist` | 已实现 |
| `docker compose up -d --build` 从本仓库构建，打开 localhost:8787，首次用 setup token（README 第 51–63 行） | `docker-compose.yml` 本地构建；`/api/auth/init` 校验 setup token；令牌在 stderr | 已实现 |
| 发布镜像 `ghcr.io/baarai/artex`，v0.7.0 还不能拉（README 第 70–72 行） | `docker-compose.ghcr.yml` 第 6–8、32 行，与注释一致 | 已实现。本单未 pull |
| 页面一键替换二进制 | `selfupdate/` 目录不存在。`ARTEX_UPDATE_CHECK` 默认关，只比较 tag | 未见实现。升级改为 `update.sh` 的 git pull 加本地重建 |
| 智能体工具、证据和审批（README 第 33–40 行） | planner/worker、流量库、拦截规则、目标门、预算环境变量 | 已实现。目标门和预算默认关 |
| 浏览器扩展把已登录流量送进实例（README 第 37 行） | `extension/`，发到操作者填写的 URL | 已实现。权限见 B-06 |
| `./dev.sh` 前端在 5173（README 第 984 行） | `dev.sh` 第 23 行这么写；`next dev` 未写端口 | 未见实现 |
| Norma SDK 来自 Autumn-27/norma（README 第 1000 行） | `go.mod` 第 83 行替换为 BaaRai/Norma v0.4.12 | 不符 |
| AGPL-3.0，网络服务要提供源码（README 第 1105–1111 行） | `LICENSE` 为 AGPL-3.0 正文。GitHub API 许可证字段一致 | 已实现。未逐文件清点版权头 |

入口与配置（未实测）：

- 容器：复制 `.env.example` 后 `docker compose up -d --build`。宿主端口由 `ARTEX_BIND_ADDR` 控制，默认 127.0.0.1。
- 源码更新：`./update.sh` 可选 `git pull --ff-only`，再构建镜像或本地二进制。不从 Release 下载并替换正在运行的文件。
- 开发：`./dev.sh`。它把后端绑到 `:8787`，并声明隔离会降级。
- 口令：首次在 `/setup` 提交 setup token 与口令。登录名仍是 `ARTEX`。重置脚本是 `reset-password.sh`，本单未执行。
- 典型工作流（只按代码串起来）：准备 Postgres 与 LLM 配置，启动服务，用日志里的 token 设密，写入模型，创建任务。worker 经记录代理和 Bash/Python 工具访问目标。未配置 LLM 时不能按文档完成自主探索。

## 编译与部署要求（未实测）

结论：构建入口是 `build.sh`、带 `embedui` 的 `go build`，以及多阶段 Dockerfile。文档没有 GPU 或内存下限。下面没有一次实际构建。

- 语言：Go `1.26.11`（`go.mod` 第 3 行）。Dockerfile 的 Go 镜像钉到 `golang:1.26.11-bookworm` 的 digest。前端 Node 22，锁文件里的 Next 为 16.4.6。PostgreSQL 镜像为 `postgres:16-alpine` 加 digest。流量索引仍用 SQLite。
- 发布工作流：五个程序包（linux/amd64、linux/arm64、darwin/amd64、darwin/arm64、windows/amd64），镜像 linux/amd64 与 linux/arm64，产物有 SHA256SUMS、CycloneDX SBOM 和 GitHub provenance attestation。可选 Docker Hub。本单没有核对已发布产物的签名是否真能验证。
- 外网：运行期要能访问所配的模型 API。更新检查打开时访问 `api.github.com`。Web 搜索打开时按后端访问 DuckDuckGo、Brave、Tavily 或 Keenable。构建期访问 npm、Go 模块代理、GitHub Releases、nodejs.org、PyPI，以及 bbot 的额外安装。`install.sh` 在缺少 Docker 时可能访问 get.docker.com。
- 硬件：README、Compose 和 Dockerfile 都没有写 GPU 或内存下限。未找到即未覆盖，不补数字。
- 文档与代码不符：开发端口 5173；README 的 Norma 仓库与 `replace` 不一致；`dev.sh` 的监听地址与二进制默认不一致。

## 未覆盖

- 动态运行、安装、构建、Compose 启动、攻击请求：未做。
- 镜像层和 apt 包的具体版本：未拉取，因此 apt 包的 CVE 未核实。
- Norma 自 v0.4.3 起 54 个文件、约 4100 行新增：抽读了 Bash、WebFetch、WebSearch 和 URL，未逐行读完。
- `go.sum` 的 zip 哈希：未执行 `go mod verify`。只核对了模块代理 `.info` 里的 git 提交。
- 私库 ruce-b/artex-0315-audit：未核实。
- Autumn-27/ARTEX 已 404，未读。GitHub 星数与 fork 数只记录 API 返回值，未核来源。
- README 的每一句、每个 i18n 字符串：未逐条对照。
