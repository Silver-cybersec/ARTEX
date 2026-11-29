# 验收矩阵

BaaRai 基准 `becc47a58fa8859274a9fcd5cd9e599173f5445b`（2026-11-29 07:19:15 香港时间）。原版当前 `6bbeac588d04e4640ca1655b81666e3c411ac0d6`。本仓 `a05a886d3da624bd070f9b984025e27dfa82bdb6`。上次审计 `253a8eeac3b278cd4ff383674a31a0edcc34e143`。内容分叉树对应原版 `e6ec56999175509551a1e43a3ee3b053d0941bd9`。矩阵写于 2026-11-30 01:50 香港时间（UTC+8）。OSV 查询起点 2026-11-29T17:43:29Z。

结论：四项受理范围都有静态结论。动态验证、镜像层、私库旧审计和 Norma 的逐行差异不在已覆盖里。

| 需求 | 检查项 | 证据 | 结论 | 未覆盖 |
|---|---|---|---|---|
| 受理 1 仓库与基准 | 默认分支、HEAD、tag、是否 GitHub fork | `git rev-parse baarai/main`；`git ls-remote --tags`；GitHub API `fork: false` | HEAD 仍是派工时的 becc47a。最新 tag v0.7.0 指向 22ae88af，HEAD 在其后。不是 GitHub fork。描述与派工一致 | 未核对星数来源 |
| 受理 2 二开对比 | 树差异与历史关系 | `git merge-base`；444 对提交的树哈希；`git diff --name-status` | 同源续维护。0.3.15 树相同，其后分叉 | GitHub compare 页面未当作证据 |
| 受理 3 特定关切 | 外联、遥测、更新源、后门、鉴权、执行面、依赖 | 见 diff 的外联表与 findings.json | 未发现隐藏回传或仿冒依赖。更新源改为 BaaRai 的 tag 查询。鉴权加强。执行面仍在并降权 | 未做动态请求来证明运行时没有额外连接 |
| 受理 4 交付 | 五份文件只新增在 `audit/baarai-artex/` | 本目录 | 已写。不合并、不改产品文件 | 无 |
| 原版基线顺序 | RuoJi6、Silver、253a8eea、e6ec569 的祖先关系 | `merge-base --is-ancestor` | RuoJi6 包含 Silver 和 253a8eea。BaaRai 与三者提交不共享，与 e6ec569 树共享 | Autumn-27/ARTEX 404，未读 |
| 历史改写 | 签名、作者、树 | `git cat-file -p` 的 gpgsig；`.mailmap`；`update.sh` 第 57 行 | 签名被剥离导致哈希改写。作者未批量替换。树到 0.3.15 一致 | 未验证每一枚签名的密钥 |
| 旧审计复用 | 本仓 PR #6；私库 PR #1 | PR #6 head ac0e3b47 的 `audit/findings.json`；GitHub 对 ruce-b/artex-0315-audit 返回不可见 | PR #6 的 F-01 至 F-10 已对照。私库未核实 | 私库正文 |
| 代码安全 | 高中低；产品能力与部署者风险分开 | findings.json | 高 0，中 5，低 6。镜像内侦察工具算产品能力。默认放行、容器监听、宿主网关算部署者风险 | 未运行隔离自检 |
| 架构 | 组件与信任边界，标出二开新增 | 顶层目录差异；`server/server.go` 路由 | 单管理员 Go 服务。新增 egress、chatbridge、archivestore、extension、目标门。删除 selfupdate | Norma 内部循环未逐行读完 |
| 供应链 (a) | 清单与间接依赖 | go.mod、go.sum、package-lock、requirements-bbot.lock | 清单可解析。892 个版本已查询 | bbot `--install-all-deps` 的额外包没有清单 |
| 供应链 (b) | 版本钉、校验和、URL 直装 | Dockerfile digest 与 SHA-256；install.sh 第 91 行 | 锁文件和部分二进制已钉。get.docker.com 与若干构建下载没有校验和 | 未重算 go.sum |
| 供应链 (c) | 仿冒名、钩子、源 | go.mod replace；package.json prepare | 无仿冒名。husky 钩子在镜像构建中被 `--ignore-scripts` 跳过 | 未执行 husky |
| 供应链 (d) | 镜像 tag 与 digest | docker-compose.yml 第 3 行；docker-compose.ghcr.yml 第 32 行 | 默认文件钉 digest 并本地构建。GHCR 文件用 latest | 未拉层 |
| 供应链 (e) | 子模块、curl\|bash、运行时拉取 | 无 .gitmodules；install.sh；Dockerfile；update_check.go | 无子模块。安装脚本仍有管道。运行时更新与搜索默认关 | 未执行这些脚本 |
| 供应链 (f) | Action SHA、密钥、危险触发、发布签名 | `.github/workflows/*.yml` | Action 都钉了 SHA。无 pull_request_target。工作流文本有 attestation。CI 机器人会在有密钥时把议题送到 DeepSeek | 未对已发布 zip 做 `gh attestation verify` |
| 供应链 (g) 7a | 恶意包 | OSV querybatch，2026-11-30 01:43 香港时间 | 未发现 `MAL-` 通告 | 未读依赖源码，不能写成无恶意 |
| 供应链 (g) 7b | 已知漏洞 | 同一次 OSV；漏洞详情接口抽查修复版本 | 镜像内 requests、lxml、urllib3、jinja2、dnspython 有通告。Go 选定版本与 next@16.4.6 这次无通告 | apt 包版本未知，未查询；未复现通告 |
| 供应链 (h) | 维护状态 | 模块代理时间；Autumn-27/Norma HEAD 时间 | Norma 两边在 2026-11 都有提交。go-mitmproxy 比原版旧一个小版本 | 未调查每个传递模块的维护者 |
| 新增依赖是否恶意 | 相对 RuoJi6 go.mod 与 package.json 的直接差异 | supply-chain.md 的对照表 | AWS SDK、brotli、websocket、compress、sh、x/* 无恶意通告。Norma replace 抽读无隐藏回传 | Norma 新增约 4100 行未逐行读完 |
| 功能与使用 | README 与实现 | REPORT 第「功能与使用」表 | 主路径已实现。一键换二进制未见。开发端口与 Norma 链接不符 | 未实测。README 未逐句对照 |
| 编译与部署 | 版本、硬件、外网 | go.mod 第 3 行；Dockerfile；release.yml | Go 1.26.11，Node 22，Postgres 16。无 GPU 下限。构建与运行都要外网，范围已列出 | 未构建，未测量磁盘和内存 |
| 原高危 selfupdate | 二开是否还替换二进制 | 目录已删除；update_check.go 第 18 行 | 删除。原版当前仍写死 RuoJi6/ARTEX | 未演练升级 |
| 原高危 init | 无令牌能否设密 | auth.go 第 505–532 行；main.go 第 108 行 | 不能。需要 stderr 上的 token。默认绑回环 | 未发送请求 |
| 原高危自定义工具 | Python/Bash 是否还执行 | customtool.go 第 539 行；execpriv.go | 仍执行。Docker root 下降权。非 root 不降权 | 未跑隔离自检 |
| 原高危 install.sh | get.docker.com | install.sh 第 91 行 | 仍管道执行，发行版范围变窄 | 未执行脚本 |
| 原高危 Dockerfile | 远程脚本与浮动 tag | Dockerfile 全文；对比 RuoJi6 Dockerfile 第 21、27 行 | NodeSource 管道已去掉。apt、浏览器、bbot 额外依赖仍浮动 | 未构建镜像 |
| 只读边界 | 不运行、不安装、不扫描目标 | 本目录的方法说明 | 遵守。OSV 与模块代理 `.info` 是只读查询 | 无动态验证 |
| 私库留存 | 是否另存 | 派工写明否 | 未建私库，未向 BaaRai 推送 | 无 |
