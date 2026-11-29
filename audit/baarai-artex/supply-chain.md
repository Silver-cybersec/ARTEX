# 供应链

对象：BaaRai/ARTEX `becc47a58fa8859274a9fcd5cd9e599173f5445b`。对照原版 RuoJi6/ARTEX `6bbeac588d04e4640ca1655b81666e3c411ac0d6`，并参考 a05a886 与 253a8eea。查询时间 2026-11-30 01:43–01:50 香港时间（UTC+8；OSV 起点 2026-11-29T17:43:29Z）。未安装依赖，未执行 `go mod download`、`npm ci` 或 `pip install`。

结论：已查询的锁文件版本里没有恶意包通告。执行引擎被显式替换到维护者自己的仓库，抽读没有看到隐藏回传。镜像里五个 Python 包有已知漏洞通告，可利用性未验证。浮动的 apt 包和未拉下的镜像层不能写成安全。

## 依赖是否恶意

结论：7a 为未发现恶意包通告。不能写成已确认无恶意。

- 查询面：`go.mod` 的选定模块（Norma 用 replace 后的坐标）、`web/package-lock.json` 的直接与传递版本、Dockerfile 里 `==` 钉死的 PyPI 包、`requirements-bbot.lock` 的 68 个包，再加上 playwright 三个钉死版本和 `go-mitmproxy` 1.9.2 与 1.9.5。合计去重后主批量 892 个，追加 6 个。接口 `https://api.osv.dev/v1/querybatch`。返回的 id 里 `MAL-` 为 0。
- 未审计这些包的源码，也没有重算 `go.sum` 的 zip 哈希。没有通告只说明 OSV 在该时刻没有把这些版本标成恶意包。
- 仿冒名：Go 与 npm 的新增或换版本模块使用上游原名，或使用维护者账号下的 `github.com/BaaRai/Norma`。没有看到把流行包名改一个字母的依赖。`replace` 是显式的，不是同名抢注。
- 安装钩子：`web/package.json` 有 `prepare: husky`。镜像构建的前端步骤是 `npm ci --ignore-scripts`（Dockerfile 第 20 行）。本地不带该参数的 `npm ci` 会跑 husky。本单没有执行它，也没有把 hook 脚本读成恶意；只确认钩子存在。
- 非官方源：`go.mod` 没有 `GOPROXY` 覆盖。npm 锁文件没有自定义 registry 字段被本单标成异常。PyPI 包走 Dockerfile 的默认 pip。bbot 的 `--install-all-deps` 会在构建时再接触索引，这是未钉死的输入，见第 5 项。

### 二开相对原版新增或换版本的直接依赖

结论：逐个看过坐标和 OSV。没有一条被标成恶意。Norma 的替换是维护分叉，不是仿冒。

| 依赖 | 原版 RuoJi6 HEAD | 二开 | OSV | 判断 |
|---|---|---|---|---|
| `github.com/Autumn-27/norma` | v0.4.3，无 replace | require v0.4.11，replace 为 `github.com/BaaRai/Norma v0.4.12` | 该模块不在 OSV 的公开漏洞坐标里，查询无意义，改读源 | 已确认是维护者仓库。见下 |
| `github.com/aws/aws-sdk-go-v2` 及 S3、config、credentials 等 | 无 | 直接依赖，版本在 `go.mod` 第 7–13 行 | 这些选定版本无通告 | 未发现恶意通告。用途是可选 S3 归档，默认 local |
| `github.com/andybalholm/brotli` | 间接 v1.2.1 | 直接 v1.2.7 | 无通告 | 未发现恶意通告 |
| `github.com/gorilla/websocket` | 间接 v1.5.3 | 直接伪版本 `v1.5.4-0.20240701034025-d67f41855da4` | 无通告 | 未发现恶意通告。伪版本指向 2024-07 的上游提交，不是陌生域名 |
| `github.com/klauspost/compress` | v1.18.6 | v1.20.2 | 无通告 | 未发现恶意通告 |
| `github.com/lqqyt2423/go-mitmproxy` | v1.9.5 | v1.9.2 | 1.9.2 与 1.9.5 均无通告 | 相对原版是降版本。未发现恶意通告，也未读两个 tag 的差异 |
| `golang.org/x/crypto` | v0.58.0 | v0.59.0 | 无通告 | 未发现恶意通告 |
| `golang.org/x/net` | v0.61.0 | v0.62.0 | v0.62.0 无通告。GO-2026-6860 与 GO-2026-6866 的修复版本就是 0.62.0 | 原审计 F-07 的受影响版本已不在选定版本上 |
| `golang.org/x/text` | v0.43.0 | v0.44.0 | 无通告 | 未发现恶意通告 |
| `mvdan.cc/sh/v3` | v3.10.0 | v3.14.1 | 无通告 | 未发现恶意通告 |
| Go 语言版本 | 1.26.10 | 1.26.11 | 不作为包查询 | 补丁版本上升 |
| npm 直接依赖名 | 见原版 `web/package.json` | 没有新增包名；删掉一批 UI 库；`next` 从 `^16.2.9` 到锁文件 16.4.6 | next@16.4.6 无通告 | 未发现新的 npm 包名。原审计时 next@16.2.9 有多条 GHSA，当前锁定版本这次没有返回 |

Norma 的核对：

- `go.mod` 第 6 行仍写 `github.com/Autumn-27/norma v0.4.11`，第 83 行 replace 到 `github.com/BaaRai/Norma v0.4.12`。构建选用的是后者。
- 模块代理 `https://proxy.golang.org/github.com/!baa!rai/!norma/@v/v0.4.12.info` 返回 Origin 提交 `6f8b270a424f028cd4657b6a91dd92277b13163b`，ref `refs/tags/v0.4.12`，时间 2026-11-27T20:40:54Z，即 2026-11-28 04:40:54 香港时间。与本单克隆的 tag 一致。
- Autumn-27/Norma 仍然公开。v0.4.3 仍是 `320ae32989da97dd91469bb89164cbfe87d83d5d`，与 2026-11-26 原审计记录一致。两边在 v0.4.4（`70d12d96de11030137b968e7637385fb09529109`）之后分叉。BaaRai 相对 Autumn-27 当前 HEAD 是 50 个文件的差异，不是把模块换成无关项目。
- 相对 v0.4.3，Bash 的改动是始终设置环境（`tool/bash.go`）。新增 URL 在 WebSearch：DuckDuckGo、Brave、Tavily、Keenable。Keenable 只在后端名为 `keenable` 时使用，并发送 `X-Keenable-Title`。没有在 Bash 路径里看到固定的回传地址。未逐行读完约 4100 行新增。
- 模块路径仍是 `github.com/Autumn-27/norma`，许可证文件仍是 Apache-2.0。README 却把链接指到 Autumn-27/norma。读者按文档看到的仓库，不是构建拉到的仓库。

AWS SDK 的用途在 `archivestore/s3.go`。`ARTEX_ARCHIVE_STORAGE` 为空或 `local` 时不创建客户端。S3 端点必须是 HTTPS，回环才允许 HTTP。没有写死的桶名。

## 已知漏洞

结论：7b 为已确认有通告，且只对钉死版本成立。apt 与未拉取的镜像层是未核实。不要把「OSV 没返回」写成「没有漏洞」。

2026-11-30 01:43 香港时间，主批量 892 个版本里 22 个有通告，`MAL-` 为 0。Go 选定模块（含 `golang.org/x/net v0.62.0`、`github.com/golang-jwt/jwt/v5 v5.3.1`）不在这 22 个里。next@16.4.6 不在这 22 个里。

镜像内、会进入运行环境的通告：

| 包 | 版本 | 通告 | 修复版本 | 影响说明（OSV 摘要，未复现） |
|---|---|---|---|---|
| requests | 2.32.3 | GHSA-9hjg-9r4m-mvj7 | 2.32.4 | 恶意 URL 可导致 .netrc 凭据泄露 |
| lxml | 5.3.0 | GHSA-vfmq-68hx-4jfw | 6.1.0 | 默认解析配置下可对本地文件做 XXE |
| urllib3 | 2.2.3 | GHSA-2xpw-w6gg-jr37 等 16 条 | 其中压缩流一条的修复版本为 2.6.0 | 流式接口处理高度压缩数据。其余 id 未逐条摘摘要 |
| jinja2 | 3.1.4 | GHSA-cpwx-vrp4-4pq7 等 | 3.1.6 | 沙箱通过 attr 过滤器选中 format |
| dnspython | 2.8.0（bbot 锁） | GHSA-45c3-73f7-pv4m | 2.9.0 | `from_wire_parser` 可消耗过量 CPU |

这些包由 Dockerfile 第 179–187 行和 `requirements-bbot.lock` 装进镜像，供智能体脚本或 bbot 使用。本单没有证明平台自身的 Go 代码调用了有缺陷的函数。

锁文件里、生产静态导出不加载的通告：

- `@modelcontextprotocol/sdk@1.29.0` 有 6 条 GHSA，其中 GHSA-22jm-h49p-29qw 的修复版本是 1.32.0。它是 devDependency `shadcn@4.12.0` 的依赖，并带上 `hono@4.12.27`。发布路径是 `NEXT_EXPORT=1` 的静态文件，由 Go 提供页面，不运行 shadcn CLI。通告已确认，部署中的 Go 进程不加载这些包。
- 其余 npm 传递依赖（undici、qs、body-parser、fast-uri、ip-address、js-yaml、brace-expansion、browserslist、minimatch、postcss-selector-parser、proxy-addr、zod、systeminformation）同样只存在于 `web/package-lock.json`。未逐条判断它们是否被打进静态资源。不把它们计成已确认的服务端高危。

未查询或不能查询：

- Dockerfile `apt-get install` 的发行版包没有版本钉。不知道构建当天解析到哪一个版本，CVE 未核实。
- `npm install -g` 的 playwright 三个版本已另查，OSV 无通告。浏览器二进制由 `playwright install` 下载，没有在 Dockerfile 里写 digest，那些浏览器构建未查询。
- 基础镜像 digest 已记录，层内的 OS 包未扫描。
- `bbot --install-all-deps` 在锁文件之外安装的包没有清单，未查询。

## 八项

### (a) 清单与 lockfile，含间接

结论：未发现问题（清单存在且可解析）。这不是「依赖无漏洞」。

- Go：`go.mod` 与 `go.sum`。间接模块列在第二个 `require` 块。Norma 的真实坐标在 `replace`。
- npm：`web/package-lock.json`，lockfileVersion 3。直接依赖 37 个，传递版本约 709 个额外坐标，已一并查询。
- Python：镜像内 8 个 `==` 钉死的包，另有 `requirements-bbot.lock`（68 个包，带 `--hash`）。bbot 的模块额外依赖不在锁里。
- 无子模块（没有 `.gitmodules`）。

### (b) 版本钉、校验和、git/URL 直装

结论：可疑。应用锁文件是钉死的，镜像构建仍有无校验和的下载。

- Go 与 npm 锁、bbot 锁、基础镜像 digest、侦察二进制的 SHA-256、sqlmap 与 nuclei-templates 的提交号：有钉。
- `install.sh` 第 91 行 `curl -fsSL https://get.docker.com | sh`：无校验和。
- Dockerfile 第 284 行全局 npm 包只钉版本。第 257 行 bbot 额外依赖无独立哈希。playwright 浏览器无 digest。
- 没有 `go get` 某个 URL 的依赖行。websocket 使用伪版本，来源仍是 `github.com/gorilla/websocket`。

### (c) 仿冒名、安装钩子、非官方源

结论：未发现仿冒名。安装钩子存在但镜像构建忽略脚本。非官方源未发现。

- 见上文「依赖是否恶意」。
- husky 的 `prepare` 是钩子。镜像前端构建使用 `--ignore-scripts`。

### (d) 镜像来源、tag、digest

结论：默认 Compose 已钉 digest 并改为本地构建。GHCR 覆盖文件仍是浮动 tag。层内容未核实。

- `docker-compose.yml` 第 3 行把 `postgres:16-alpine` 钉到文件中的 sha256 digest。应用镜像 `build` 自本仓库，标签 `artex:local`。不再引用已消失的第三方命名空间。
- Dockerfile：`node:22-bookworm-slim`、`golang:1.26.11-bookworm`、`debian:bookworm-slim`、`python:3.12-slim-bookworm` 都带 `@sha256`。
- `docker-compose.ghcr.yml` 第 17 行 postgres 无 digest，第 32 行 `ghcr.io/baarai/artex:${ARTEX_IMAGE_TAG:-latest}`。注释写明 v0.7.0 还没有对应发布。
- CI 的 Postgres 服务镜像是 `postgres:16-alpine`，无 digest（`.github/workflows/ci.yml` 第 57 行）。只用于 CI。
- 未拉层，不能写成层内包已安全。

### (e) 子模块、下载脚本、curl|bash、运行时拉取

结论：可疑。没有子模块。安装脚本和镜像构建仍有管道或运行时索引。产品运行时的远程拉取默认关闭。

- 无 git 子模块。
- `install.sh` 第 91 行管道执行 get.docker.com，仅限文件里列出的发行版 id。
- 构建期：GitHub Releases 上的 nuclei、httpx、subfinder、katana、ffuf、dalfox（校验和写在 Dockerfile 里，不信任对方的 checksums 文件）、sqlmap 与 nuclei-templates 的浅克隆、nodejs.org 的官方 tarball（digest 写在 Dockerfile 里）、pip、npm、`bbot --install-all-deps`、`playwright install`。
- 运行时默认不拉取更新、不打开 Web 搜索。打开之后的端点见差异章的外联表。nuclei 设置了 `DISABLE_NUCLEI_TEMPLATES_PUBLIC_DOWNLOAD=true`（Dockerfile 第 221–222 行），避免运行时改写烤进镜像的模板。
- 模型、插件、MCP 服务器的 URL 由操作者配置，没有写死一个会在启动时执行的远程工具。

### (f) CI

结论：未发现危险触发或未钉的 Action。发布流程在工作流文本里有证明，本单没有对已发布文件做验证。

- 三个工作流里的 `uses:` 都是 40 位提交 SHA，旁边有版本注释。没有 `pull_request_target`。
- `release.yml` 在 tag `v*` 和 `workflow_dispatch` 上运行。权限包含 `contents: write`、`id-token: write`、`attestations: write`、`packages: write`。有 SHA256SUMS、Syft CycloneDX 和 `actions/attest-build-provenance`。镜像推到 ghcr.io，Docker Hub 需要变量 `DOCKERHUB_ENABLED=true` 和对应密钥。
- `bot.yml` 使用 `GITHUB_TOKEN` 和可选的 `DEEPSEEK_API_KEY`。密钥出现在环境变量里，没有写进仓库。议题正文会在密钥存在时离开 GitHub，见 B-07。
- `ci.yml` 含 `golang/govulncheck-action`。本单没有运行该工作流，不把它的历史结果写成「已通过」。
- CI 里的 Postgres 口令是测试值，只存在于工作流，不进入发布镜像的默认配置。不抄录。

### (g) OSV / GHSA / 恶意包库

结论：7a 未发现恶意包通告。7b 已知漏洞已按包列出。没查到的范围见上文「未查询」。

- 7a：892 + 6 个版本，`MAL-` 计数为 0。时间 2026-11-30 01:43 香港时间起。
- 7b：22 个锁文件坐标有 GHSA 或 PYSEC 或 GO 以外的 id。对部署有意义的是镜像 Python 五行。Go 选定版本这次没有返回。GHSA 编号来自 OSV 记录，没有另开一套未交叉的 GHSA 搜索。
- 原版 F-07：`golang.org/x/net` 的两条通告修复于 0.62.0。二开 `go.mod` 第 23 行就是 v0.62.0。本次查询该版本无通告。
- 原版 F-08：next@16.2.9 的多条 GHSA 不再落在锁定的 16.4.6 上。传递依赖里仍有通告，生产路径不运行 Next 服务器。

### (h) 主要依赖维护状态

结论：抽查的核心模块在 2026-11 仍有提交。未对每一个传递依赖做维护者调查。

- BaaRai/Norma v0.4.12：2026-11-28 04:40 香港时间。Autumn-27/Norma 当前 HEAD 是 2026-11-24 18:19 香港时间，两边已分叉，上游没有消失。
- AWS SDK 版本号在 1.47 / 1.33 这一代，是官方模块。未单独打开每个子模块的提交日期。
- next 16.4.6、React 19.2.7：锁文件中的当前线版本。OSV 对这两个锁定版本无通告。
- `go-mitmproxy` 停在 1.9.2，原版已经是 1.9.5。两边 OSV 都无通告。维护取舍未核实，只确认版本更旧。
- jwt v5.3.1、pgx v5.10.0、sqlite v1.52.0：与原版相同或同代。OSV 对二开选定版本无通告。
