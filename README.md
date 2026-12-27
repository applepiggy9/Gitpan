# Gitpan

> 把 **GitHub 私有仓库** 当作网盘：部署在 **Cloudflare Workers** 上，支持大文件分片上传、在线预览与编辑、音视频播放、文件分享和回收站等功能。

整个服务就是一个文件 `worker.js`，不需要服务器、数据库或对象存储。

**目录**：[功能](#功能) · [2.0.0 更新内容](#200-更新内容对比-010) · [从 0.1.0 升级](#从-010-升级) · [环境变量](#环境变量) · [部署教程](#部署教程) · [Fork 自动更新](#fork-自动跟随上游更新) · [使用说明](#使用说明) · [常见问题](#常见问题) · [限制](#限制与注意事项) · [开发](#开发)

## 功能

- **文件管理**：上传文件 / 文件夹（支持拖拽）、新建文件夹、重命名、移动、复制、删除、搜索、排序、类型筛选；重名时可选自动重命名 / 全部替换 / 跳过 / 取消
- **大文件上传**：按 20 MB 分片、多线程并发；实时显示进度、速度、剩余时间；可取消、重试；上传框可缩小为悬浮球
- **下载**：单文件支持断点续传；少量文件分别下载，数量超过设定值或含文件夹时打包为 ZIP（支持 ZIP64）
- **在线预览与编辑**：图片（可缩放）、视频、音频、PDF、Markdown、代码高亮、在线文本编辑（UTF-8，≤ 2 MB，带语法错误提示）；Word / Excel / PowerPoint 通过微软 Office 在线查看器预览
- **音视频**：自定义视频播放器、带封面和歌词的音频播放器、多线程缓冲、记住播放进度（多设备同步）、缩小为悬浮窗 / 悬浮球继续播放
- **缩略图**：图片、视频首帧、音频内嵌封面
- **分享**：分享链接（有效期、提取码）、直链下载、二维码、随时修改
- **回收站**：保留 1 / 7 / 15 / 30 天或直接永久删除，支持还原
- **界面**：自适应 PC / 手机、深色模式、主题色与渐变、自定义网站标题 / 网盘名称 / 网站图标
- **安全**：访问密码登录（签名 Cookie，30 天）；GitHub Token 只存在于 Worker 环境变量中，不会下发到浏览器

## 2.0.0 更新内容（对比 0.1.0）

### 新功能

| 类别 | 内容 |
| --- | --- |
| 回收站 | 删除默认进入回收站，支持还原、全部还原、永久删除、到期自动清理、缩略图、筛选与排序 |
| 分享 | 直链分享（`/d/…`，30 分钟 ~ 永久）、二维码、修改已创建的分享 |
| 导航 | 底部胶囊导航：文件 / 我的分享 / 回收站 / 设置，手机端可左右滑动切换 |
| 视频 | 全新播放器（MSE + WebCodecs）、播放引擎与缓存线程设置、±10 秒、播放缓存自动清理 |
| 音频 | 全新播放器：封面背景、LRC 歌词点击跳转、倍速、可视化、播放模式（列表循环 / 单曲 / 随机 / 播完即停）、多线程缓冲 |
| 缩小化 | 视频缩成圆角悬浮窗，音频缩成悬浮球，边浏览边播放 |
| 播放进度 | 记住音视频播放位置，多设备同步，可关闭 |
| 预览与编辑 | 图片缩放（滚轮 / 双指，最大 800%）、Markdown 渲染、代码高亮、在线编辑器 |
| 缩略图 | 图片 / 视频 / 音频封面缩略图，可保存在云盘、本地或两者 |
| 上传 | 同时上传文件数与失败重试设置、上传悬浮球、完成提示音（内置 / 本地 / 网盘 / URL）、全部取消 |
| 下载 | 多文件分别下载（阈值可设为 2 / 3 / 5 / 10 或关闭） |
| 个性化 | 主题色与渐变、网盘名称与网站标题分开设置、网站图标裁剪旋转（本地 / 网盘 / URL） |
| 设置 | 设置项搜索、存储类型占用图、缓存管理、性能诊断、恢复默认、“关于” |
| 访问 | GitHub 资源经 Worker 代理读取；音视频与图片读取链路重构，支持缓存与重试 |
| 部署 | Fork 后每天自动同步上游（GitHub Actions） |


### 修复

- 音视频播放链路重构：拖动进度不再重置播放器，加载失败有明确提示和重试，不再无限转圈
- 手机端布局（设置页、播放器控件、对话框、长文件名）重新排版

## 从 0.1.0 升级

数据格式向后兼容：原有的文件、文件夹、网站标题和分享链接可以直接使用，**环境变量不需要改动**。

1. 用新版 `worker.js` 覆盖旧的（控制台粘贴，或 `npx wrangler deploy`），Worker 名称保持不变即可。
2. （推荐）在控制台 **Settings → Triggers → Cron Triggers** 添加 `17 3 * * *`，用于清理回收站。命令行部署会自动添加。

注意事项：

- “删除”现在默认进入回收站（仍占用仓库空间），可在设置中改为直接永久删除
- 进入回收站的项目会解除分享，还原后需要重新分享
- 升级后如果再退回 0.1.0，旧版看不到回收站里的内容
- 如果你部署过 `Gitpan` 的预览版：新版的 Worker 名称是 `gitpan`，命令行部署会新建一个 Worker。想沿用原 Worker，请把 `wrangler.toml` 的 `name` 改回去，或把变量配到新 Worker 上

## 环境变量

| 变量 | 必填 | 说明 | 示例 |
| --- | --- | --- | --- |
| `PASSWORD` | 是 | 访问密码（同时用于签发登录、提取码和 Office 临时链接） | `一串足够长的密码` |
| `NAME` | 是 | 存储仓库所属的 GitHub 用户名或组织名 | `your-name` |
| `REPO` | 是 | 存储仓库名称（也可以写成 `用户名/仓库名`，此时可省略 `NAME`） | `gitpan-storage` |
| `TOKEN` | 是 | GitHub API Token | `github_pat_xxxx` |
| `BRANCH` | 否 | 使用的分支，默认为仓库默认分支 | `main` |
| `MEDIA_CACHE_MB` | 否 | Worker 实例内的音视频块缓存上限（4–64 MB，默认 32） | `32` |
| `GP_UPSTREAM` | 否 | 读取分片的通道：`auto`（默认）/ `contents` / `raw` | `auto` |
| `MEDIA_COALESCE` | 否 | 设为 `0` 关闭跨请求合并读取（仅排查问题时使用） | `1` |
| `GP_LOG` | 否 | 设为 `0` 关闭每次文件请求的日志（日志不含 Token / Cookie） | `1` |

> `PASSWORD` 和 `TOKEN` 请设置为 **Secret（密钥）**，不要提交到代码仓库。修改 `PASSWORD` 会让已登录会话、提取码访问记录和 Office 临时链接失效，分享本身不受影响。

## 部署教程

### 第一步：准备 GitHub 存储仓库和 Token

1. 创建一个**私有仓库**，例如 `gitpan-storage`（空仓库也可以，Gitpan 会自动初始化）。
2. 创建 Token（任选一种）：
   - 推荐 **Fine-grained token**：Settings → Developer settings → Personal access tokens → Fine-grained tokens。*Repository access* 只勾选存储仓库；*Repository permissions → Contents* 设为 **Read and write**
   - 或 **Classic token**：勾选 `repo`

> 存储仓库和本项目的代码仓库是两回事，请分开。

### 第二步：部署（三种方式任选其一）

#### 方式 A：控制台手动粘贴（无需命令行）

1. 登录 [Cloudflare 控制台](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → **Create Worker**，命名（如 `gitpan`）后 **Deploy**
2. 点击 **Edit code**，删除原内容，粘贴本项目 `worker.js` 的全部内容，**Deploy**
3. **Settings → Variables and Secrets** 中添加 `PASSWORD`（Secret）、`NAME`、`REPO`、`TOKEN`（Secret），再次 **Deploy**
4. （推荐）**Settings → Triggers → Cron Triggers** 添加 `17 3 * * *`

#### 方式 B：命令行（wrangler）

需要 Node.js 22.19 或更高版本（新版 wrangler 的要求）。

```bash
git clone https://github.com/dazzlingcomputer/gitpan.git
cd gitpan
npm install
npx wrangler login
npx wrangler secret put PASSWORD
npx wrangler secret put TOKEN
npx wrangler secret put NAME
npx wrangler secret put REPO
npx wrangler deploy
```

部署完成后终端会给出 `https://gitpan.<你的子域>.workers.dev`。

#### 方式 C：Fork + Cloudflare 连接 Git（可自动更新）

1. Fork 本仓库
2. Cloudflare 控制台 → **Workers & Pages** → **Create** → **Import a repository**，选择你的 Fork；部署命令保持 `npx wrangler deploy`，Worker 名称填 `gitpan`
3. 在该 Worker 的 **Settings → Variables and Secrets** 中添加环境变量（`wrangler.toml` 已设置 `keep_vars = true`，重新部署不会清掉它们）
4. 按下一节启用自动同步

绑定自定义域名：Worker → **Settings → Domains & Routes → Add**。部分网络环境访问 `workers.dev` 不稳定，建议绑定。

## Fork 自动跟随上游更新

仓库内置 `.github/workflows/sync-upstream.yml`：**每天检查一次**本项目是否有更新，有更新就合并到你的 Fork。配合方式 C，Cloudflare 会随之自动重新部署。

启用步骤：

1. Fork 后打开你的仓库 → **Actions** → 点击启用工作流（GitHub 默认禁用 Fork 的定时任务）
2. 选择 **Sync Upstream** → 若显示已停用，点 **Enable workflow** → **Run workflow** 测试一次

说明：

- 只做合并，不会强制覆盖你的改动；有冲突时任务失败，请在仓库首页用 **Sync fork** 手动处理
- 尽量不要修改仓库里的文件（变量放在 Cloudflare 控制台），可避免冲突
- 当上游修改了工作流文件时，默认权限无法合并。可创建带 **Contents** 和 **Workflows** 写权限的 Token，添加为仓库 Secret `SYNC_TOKEN`
- 在本功能之前（如 0.1.0 时期）Fork 的仓库里还没有这个工作流，需要先手动点一次 **Sync fork**
- 定时任务的实际执行时间可能比计划晚一些
- 手动粘贴部署（方式 A）不会自动更新，需要重新粘贴 `worker.js`

## 使用说明

- **打开**：单击文件夹进入，单击文件预览；勾选左侧复选框才算选中
- **右下角按钮**：未选中时上传文件 / 文件夹、新建文件夹；选中后重命名、移动、复制、下载、分享、删除
- **左上角图标**：更改网站图标 / 退出登录
- **上传框**：点折叠按钮缩小为悬浮球。任务结束后悬浮球保留：对勾表示完成（或已全部取消），感叹号表示有失败任务；点击展开
- **缩小播放**：预览窗口右上角的最小化按钮。悬浮窗可拖动，点击放大（手机上的点按规则见上文），右上角关闭按钮停止播放

### 分享

勾选内容 → **分享**，设置标题、有效期（1 / 7 / 30 天或永久）、提取码（无 / 随机 / 4–16 位自定义），得到 `https://域名/s/<ID>`。单个文件还可生成直链 `https://域名/d/<令牌>`。在“我的分享”中查看二维码、修改或删除。

- 分享页只读，访问者无法访问分享范围以外的内容
- 删除源文件会同步清理对应分享；删除分享不会删除文件
- 直链无需任何验证即可下载，请谨慎发送

### Office 预览

支持 `doc docx docm xls xlsx xlsm ppt pptx pptm pps ppsx`。Worker 生成 2 小时有效的签名链接交给微软 `view.officeapps.live.com` 渲染，因此需要公网可访问，且**文件内容会被微软服务器读取**。

## 存储结构

```
.gitpan/index.json            文件 / 文件夹索引
.gitpan/config.json           网站配置
.gitpan/shares.json           分享与直链记录
.gitpan/trash.json            回收站
.gitpan/progress.json         媒体播放进度
.gitpan/logo.bin              网站图标
.gitpan/thumbs/               云端缩略图
.gitpan/blobs/<文件ID>/00000   文件分片（每片 ≤ 20 MB）
```

移动 / 重命名只修改索引，复制引用同一批分片。提取码和直链密钥以明文保存在 `shares.json` 中，**请务必保持存储仓库为私有**，也不要手动改动 `.gitpan/`。

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 页面提示“还差一步：配置环境变量” | 变量名拼写有误或尚未生效 |
| 找不到仓库 | 检查 `NAME` / `REPO` 拼写；Fine-grained Token 需勾选该仓库并授予 Contents 读写 |
| TOKEN 无效 / 只读 | 重新生成 Token，权限设为 Read and write |
| 找不到分支 | 检查或删除 `BRANCH` |
| 音视频卡顿 | 首次打开可刷新一次让 Service Worker 接管；需使用 https；在设置中调整缓存线程 |
| 视频只有声音或无法播放 | 浏览器不支持该编码（常见于 HEVC）。Gitpan 不转码，请下载观看 |
| `.mp4` 提示“没有可解析的音视频轨道” | 分片式 MP4（fMP4，常见于浏览器录屏）暂不支持在线播放。可用 `ffmpeg -i in.mp4 -c copy -movflags +faststart out.mp4` 重新封装 |
| 日志出现 `Worker exceeded resource limits` | 超出套餐 CPU / 内存限制，降低缓存线程或升级付费版 |
| 缩略图不显示 | 确认设置中已开启；浏览器无法解码或音频无内嵌封面时显示默认图标 |
| 多文件下载只下载了一个 | 允许浏览器“下载多个文件”，或在设置中关闭分别下载 |
| Actions 同步失败 | 见“Fork 自动跟随上游更新” |

## 限制与注意事项

- **Cloudflare**：免费版每请求最多 50 个子请求、CPU 时间较短，超大文件下载和大文件夹打包可能受限；多线程播放会增加请求次数
- **GitHub**：仓库建议控制在几 GB 以内；删除文件后 Git 历史仍保留数据，仓库体积不会变小；API 有限流；请遵守服务条款
- **安全**：数据没有额外加密，请使用强密码，Token 只授予存储仓库权限
- 上传文件夹时空文件夹不会被创建
- 缩略图在浏览器端生成；音量记忆只保存在本设备

## 开发

`worker.js` 是构建产物，请修改 `src/` 后重新构建。

```bash
npm install
npm run build         # 生成 worker.js
npm run build:check   # 检查 worker.js 与 src/ 是否一致
cp .dev.vars.example .dev.vars && npm run dev   # 本地调试（Office 预览在本地不可用）
```

```
gitpan/
├── worker.js                  单文件 Worker（可直接部署）
├── wrangler.toml
├── .github/workflows/         Fork 自动同步
├── scripts/build-worker.mjs   构建脚本
├── src/
│   ├── core/  sharing/  storage/   后端
│   ├── page/                  页面模板、样式、前端脚本（顺序见 app/order.json）
│   ├── media/player.src.js    视频播放器
│   ├── sw/gp-sw.js            Service Worker
│   └── vendor/acorn.js        语法解析器（MIT）
└── player-src/                播放器可读版
```

## 更新日志

- **2.0.0**：正式版，见上文
- **0.1.0**：删除时同步清理分享，删除前提示
- **0.1.0b**：文件分享、Office 预览
- **0.0.1b**：初始版本

## 许可

MIT
