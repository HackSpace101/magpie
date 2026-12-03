# 私有 fork 说明：改动、同步和编译

这份文档讲这个 fork 和上游 [yetone/magpie](https://github.com/yetone/magpie) 有什么不同，以及怎么自动同步上游、怎么编译。

**部署请看 [Docker 部署](deploy-docker.md)。**

---

## 1. 这个 fork 改了什么

**改了两处，都在插件宿主的并发上：代码里是 Go 的插件流并发，Docker 部署里是 Bun 的 HTTP 并发。**

| | 上游 | 这个 fork |
| --- | --- | --- |
| 插件供应商同时在途的请求数（所有插件、所有账号合计） | 128，写死，不能配置 | 代码默认 **2048**（Docker 部署设成 8192），可用 `MAGPIE_PLUGIN_STREAMS` 调整 |
| Bun 的 `fetch` 同时发出的 HTTP 请求数 | 256（Bun 默认），不能配置 | Docker 部署默认 **4096**，可用 `BUN_CONFIG_MAX_HTTP_REQUESTS` 调整 |

Go 的改动在两个新文件里，没有改上游原有的任何一行：

- `internal/plugin/stream_limit_fork.go`：启动时把 `streamBudget` 设为“并发数 × 每个流的窗口（512KB）”
- `internal/plugin/stream_limit_fork_test.go`：保证这个改动一直生效（同步时也会跑）

Bun 的并发上限没有改代码，由 Docker 部署脚本写进容器环境（`deploy/docker/magpie.sh` 生成的 `compose.yaml`）。

此外：

- **删掉了上游的整个 `.github`**（上游的工作流、issue 模板、UI 预览工具），只留下这个 fork 自己的两个工作流：`fork-sync.yml`（同步上游）和 `fork-build.yml`（手动编译）；
- `.fork/`：同步用的脚本 `sync.sh`、fork 自有路径清单 `owned`，以及 `upstream`（记录当前 `main` 基于上游的哪个提交）；
- `deploy/docker/magpie.sh`：Docker 一键部署和升级脚本（用法见 [deploy-docker.md](deploy-docker.md)）；
- 这份文档和部署文档。

### 1.1 `MAGPIE_PLUGIN_STREAMS`

| 值 | 效果 |
| --- | --- |
| 不设置 | 2048（Docker 部署的 compose 设成 8192） |
| 1 到 65536 之间的整数 | 就用这个数 |
| 0、负数、小数、非数字 | 当作没设置，用 2048（Docker 部署是 8192） |
| 大于 65536 | 按 65536 算 |

改完要重启 magpie 才生效。

**内存**：这个数决定的是“读取跟不上时最多积压多少数据”，不是启动时就分配的内存。代码默认 2048 时，最坏情况下积压的上限约 1GB；Docker 部署默认 8192 时约 4GB（再加 base64 编码多出来约三分之一）。正常情况下流会被及时读走，实际占用远小于这个数。另外，每个在途请求的请求体在 Go 和 Bun 两边各有几份拷贝，大请求体（几百 KB）乘以上千个并发，要留出足够内存。

### 1.2 `BUN_CONFIG_MAX_HTTP_REQUESTS`

Bun 的 `fetch` 默认同时最多发 **256** 个 HTTP 请求，超出的在 Bun 里排队。插件供应商的请求全部由插件宿主（Bun 进程）发出，所以上游的网关并发实际上先被这个 256 卡住，`MAGPIE_PLUGIN_STREAMS` 调多大都到不了。

这个 fork 的 Docker 部署把容器里的 `BUN_CONFIG_MAX_HTTP_REQUESTS` 设为 4096：

| 值 | 效果 |
| --- | --- |
| 不设置 | Docker 部署写 4096；直接跑 magpie 时仍是 Bun 默认的 256 |
| 1 到 65535 | 就用这个数 |
| 大于 65535 | Bun 按 65535 算 |

用 `sudo magpiectl install --http-requests N`，或改 `.env` 里的 `BUN_CONFIG_MAX_HTTP_REQUESTS`，重启后生效。它只作用于插件宿主（`bun run`），`bun add/update` 等下载命令仍用 Bun 自己的安装并发。

### 1.3 能承受多大的流量

插件供应商的理论上限：

```
最大 RPM ≈ 并发数 × 60 ÷ 平均每个请求的秒数
```

| 平均每个请求多长时间 | 上游（128） | 这个 fork 的 Docker 默认值（8192） |
| --- | --- | --- |
| 10 秒 | 约 768 RPM | 约 49152 RPM |
| 30 秒 | 约 256 RPM | 约 16384 RPM |
| 60 秒 | 128 RPM | 约 8192 RPM |

（直接跑 magpie、不设 `MAGPIE_PLUGIN_STREAMS` 时是 2048，上表按比例约四分之一。）

这只是并发名额给出的天花板。放开以后，下一个瓶颈可能是：

- **Bun 只有一个进程、一个线程**：插件的所有 JS 处理都在一个 CPU 核上完成；
- 账号很多、token 刷新很频繁时，账号文件 `plugin-auth.json` 的读写；
- 用量记录、网关自身对每个请求的处理开销。

所以**上线前请用接近真实的流量压测一次**（见 [部署文档第 5 节](deploy-docker.md#5-设置)），重点看 Bun 进程的 CPU。

### 1.4 没有改的

- **网关请求钩子**（带 `onRequest` 一类网关钩子的插件）也有一个 128 的上限，写在 `internal/plugin/host.js` 的 `GATEWAY_RUN_LIMIT` 里。超过时，那个请求会跳过钩子、照常转发，而不是失败。只用供应商插件的话，碰不到这个限制。
- **网关这一层的限流**（每个账号的并发、排队、RPM 等）还是 magpie 原来的机制，默认都不限制，按需配置（见 [部署文档第 5 节](deploy-docker.md#5-设置)）。

---

## 2. GitHub 仓库的首次设置

### 2.1 先确认仓库是否公开

GitHub 上从公开仓库 fork 出来的仓库**只能是公开的**，你的改动、工作流和文档别人都能看到。如果你需要真正私有：

1. 在 GitHub 上新建一个**私有**仓库（不要用 Fork 按钮）；
2. 把这个仓库的代码推上去：
   ```bash
   git remote add private git@github.com:<你>/<私有仓库>.git
   git push private main
   ```
3. 之后在私有仓库里按下面的步骤设置。两个工作流都是按 URL 拉取上游的，不依赖 fork 关系。

另外，私有仓库的 Actions 有免费分钟数限制（编译一次大约要几分钟到十几分钟），公开仓库没有。

### 2.2 启用 Actions

打开仓库的 **Actions** 页面，点击启用。只会看到两个工作流：**Fork sync** 和 **Fork build**。

上游的工作流（测试、发布、Docker 镜像、通知同步等）已经从这个 fork 里删掉了，以后同步时也不会带进来（见 3.1），所以不需要逐个停用。

### 2.3 不需要任何 token

两个工作流都只用 GitHub 自动提供的 `GITHUB_TOKEN`，**不需要你创建或存放任何个人 token**。

原因：`GITHUB_TOKEN` 唯一不能推送的，是修改了 `.github/workflows/` 下文件的提交。而同步做出的提交**从来不碰 `.github`**（见 3.1），所以它可以推送。

`GITHUB_TOKEN` 只在每次运行期间有效，运行结束就失效，也只能访问这一个仓库。

**以后如果你自己要改这两个工作流**，在本地改好后用你自己的 git 推送就行，同步不会覆盖它们。

### 2.4 第一次手动同步

Actions → **Fork sync** → **Run workflow**。成功以后，`main` 上会多一个 `sync: yetone/magpie@xxxxxxxxxxxx` 的提交，说明里有上游对应的提交链接，以及这次同步的变更对比链接。如果已经是最新的，日志会显示 `nothing to do`。

---

## 3. 自动同步上游

### 3.1 它做什么

**Fork sync** 每 6 小时运行一次（UTC 每天 0、6、12、18 点的第 17 分），也可以随时手动运行：

1. 拉取上游 `main` 的最新提交（只拉一层，不拉上游的 tag）。
2. 用 `.fork/sync.sh` 做一个新提交，它的内容是：
   - **上游最新的全部文件**，包括新增、修改和删除；
   - **去掉上游的 `.github`**：上游的工作流永远不会进入你的仓库，也就不会在你的仓库里运行；
   - **加上这个 fork 自有的路径**（列在 `.fork/owned` 里），用的是你仓库里的版本，上游同名的文件会被忽略；
   - 更新 `.fork/upstream`，记下这次基于上游的哪个提交。
3. 如果内容和现在的 `main` 完全一样，说明已经是最新的，直接结束。
4. 检查这个新提交：
   - `go vet -tags nogui ./internal/plugin`
   - `go build -tags nogui .`
   - 这个 fork 自己的测试，确认 2048 的上限还在
5. 全部通过才推送到 `main`。

这种做法**不会产生合并冲突**，因为 fork 的改动只在它自己的路径里。代价是：你的 `main` 不再包含上游的逐条提交历史，每次同步只有一个提交。想看上游这段时间改了什么，点提交说明里的 `Changes:` 链接，会在上游仓库里打开两次同步之间的对比。

只要有任何一步失败（编译失败、测试失败、推送被拒），**就什么都不推送**，`main` 保持原样，并自动开一个带 `fork-sync` 标签的 issue（已经有打开的就在下面追加评论）。GitHub 也会给你发运行失败的邮件。

### 3.2 以后要加自己的改动

规则只有一条：**改动放在新文件里，并把路径加进 `.fork/owned`。**

如果直接改上游已有的文件，下一次同步会用上游的版本把它覆盖掉。确实需要改上游的某个文件时，先想办法改成"新增一个文件"（像这次放开 128 那样，在新文件里用 `init()` 调整），实在做不到再单独处理。

### 3.3 同步失败怎么办

先看 issue 里的运行日志：

**情况一：fork 的测试失败**（`TestForkHostTakesMoreThanUpstreamsStreams` 等）。说明上游改了插件宿主，比如改了 `streamBudget` 或 `streamWindow` 的名字或用法。去看上游 `internal/plugin/host.go` 里现在怎么定义并发上限，相应地修改 `stream_limit_fork.go`，用你自己的 git 推送，再运行一次 Fork sync。

**情况二：编译失败。** 通常是上游 main 本身暂时编译不过，等上游修好以后，下一次定时同步会自动通过。也可能是上游删除或改名了这个 fork 的代码所依赖的东西，处理方式同情况一。

**情况三：推送被拒。** 一般是同步期间你正好往 `main` 推了提交，再运行一次就好。如果提示没有修改工作流的权限，说明哪个工作流文件被改了，检查 `.fork/owned` 里是否还有 `.github`。

问题解决以后，手动运行一次 **Fork sync**，确认成功后关掉对应的 issue。

### 3.4 什么时候升级部署

同步只会更新代码，**不会自动更新你正在运行的网关**。部署的版本完全由你控制：需要的时候运行一次 **Fork build**，再按 [部署文档第 4 节](deploy-docker.md#4-升级和回滚) 升级。考虑到上游一天可能有上百个提交，建议：

- 固定一个版本上线，不要每次同步都升级；
- 隔几天或一周，挑低峰时段升级一次；
- 升级前看一眼上游最近的提交，有没有和你用的功能相关的改动。

---

## 4. 手动编译

Actions → **Fork build** → **Run workflow**，有四个选项：

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `targets` | `linux/amd64 linux/arm64` | 要编译的二进制，`GOOS/GOARCH` 用空格分隔。也可以加 `darwin/arm64`、`windows/amd64` 等。留空就不编译二进制 |
| `docker` | 开 | 同时构建 Docker 镜像，推送到 GHCR |
| `docker_arm64` | 关 | 镜像也构建 arm64 版本（用的是 GitHub 的 `ubuntu-24.04-arm` 机器） |
| `tests` | 开 | 编译前先跑 `go vet` 和 `internal/plugin` 的全部测试 |

编译的是 magpie 的**纯终端版本**（`-tags "nogui packedassets"`），不带桌面窗口，但**带完整的 Web 界面**（界面文件打包进了二进制）。它能运行网关、`magpie web` 和 `magpie serve --web`，以及所有命令行功能。

### 4.1 产物

- **二进制**：发布在仓库的 **Releases** 里，tag 就是版本号，包括 `magpie-gateway-linux-amd64` 等文件和 `SHA256SUMS`。Release 不占用 Actions 的存储额度。linux/amd64 的二进制在编译后还会做一次冒烟测试：启动网关和 Web 界面，确认都能响应。
- **Docker 镜像**：`ghcr.io/<你的用户名小写>/magpie-gateway:<版本>` 和 `:latest`。运行摘要里有完整的 `docker pull` 命令。

### 4.2 版本号，以及为什么它不会自己更新

版本号的格式是 `v0.1.1900-12-gabc123456-fork.1a2b3c4`，依次是：上游最近的发布 tag、当前基于的上游提交（`.fork/upstream`）在那之后的提交数、那个上游提交的哈希，最后是 `-fork.` 加上你仓库里这次编译的提交。

找不到上游 tag 时（比如访问不了上游），会退回成 `v0.0.0-0-g<上游哈希>-fork.<提交>`。

这个格式对 magpie 来说表示“从源码编译的版本”。**magpie 只有正式发布版才会自动更新**（`internal/update/update.go` 的 `Released`），所以这个 fork 的编译产物**永远不会把自己更新成上游的官方版本**（否则你的改动就没了），也不会发送使用统计。上面两种格式我都用 `Released` 实际检查过。

### 4.3 拉取 GHCR 镜像

GHCR 上新建的镜像默认是私有的。两种做法：

- **设成公开**：GitHub 个人主页 → **Packages** → `magpie-gateway` → **Package settings** → **Change visibility**。
- **保持私有，服务器上登录**：生成一个只有 `read:packages` 权限的 classic token，然后：
  ```bash
  echo <token> | docker login ghcr.io -u <你的用户名> --password-stdin
  ```

### 4.4 本地编译（可选）

```bash
go run ./build/assetpack internal/gui/assets internal/gui/assets.zip
up=$(cat .fork/upstream)
V="v0.0.0-0-g${up:0:9}-fork.$(git rev-parse --short=7 HEAD)"
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -tags "nogui packedassets" -trimpath \
  -ldflags "-s -w -X main.version=$V" -o magpie-gateway-linux-amd64 .
```

本地编译用的是退回格式的版本号，同样不会自动更新。

---

## 5. 部署

**部署单独写在 [Docker 部署](deploy-docker.md) 里。** 一句话版本：

```bash
curl -fsSLO https://raw.githubusercontent.com/HackSpace101/magpie/main/deploy/docker/magpie.sh
sudo bash magpie.sh install --public <服务器IP>    # 安装：纯 IP 加 HTTP，自动调好系统参数
sudo magpiectl upgrade                                  # 以后升级
```

脚本在 [`deploy/docker/magpie.sh`](../../deploy/docker/magpie.sh)，已经列在 `.fork/owned` 里，同步上游时不会被覆盖。
