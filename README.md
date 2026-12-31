# AutoMerge · 短剧集成流水线总控（官方安装包发布页）

把短剧的「抓取 / 链接解析 → 下载全集与合并 → 比例转换与去 BGM → AI 生成封面图与英文标题」串成一条自动化流水线：一部剧一个独立成品文件夹，支持手动勾选、一键批量并发与全自动挂机，同时支持 **TikTok 短剧**、**红果短剧（App 免登录）** 与 **抖音短剧**。

> **本仓库为官方公开发布页（AutoMerges）**：只提供使用说明与编译好的安装包（Releases），**不提供、不上传任何源代码与打包脚本**。
>
> **授权说明（重要）**：总控本身不替代上游授权。本工具必须配合**已激活授权的 ReelPorter（下载合并 :8765）**与 **VARC（比例转换 :9527）** 才能运行。两款上游软件都在各自服务内部强制校验授权（Ed25519 签名 + 机器码绑定），未授权时所有核心接口直接返回 403。因此**未获得上游授权的用户无法使用本流水线执行解析、下载、合并、比例转换与生封面标题**，也无法通过修改总控绕过。

## 最新版本下载（v1.4.0 · 四平台）

所有历史安装包见 [Releases 页面](https://github.com/kmitwone/AutoMerges/releases)。SHA256 校验文件：[checksums.txt](https://github.com/kmitwone/AutoMerges/releases/latest/download/checksums.txt)。

| 平台 | 安装压缩包（推荐） | 单文件裸程序（备选） | 启动方式 |
| --- | --- | --- | --- |
| **Windows 64 位（推荐）** | [AutoMerge-v1.4.0-win-x64.zip](https://github.com/kmitwone/AutoMerges/releases/latest/download/AutoMerge-v1.4.0-win-x64.zip) | [AutoMerge.exe](https://github.com/kmitwone/AutoMerges/releases/latest/download/AutoMerge.exe) | **推荐双击 `一键启动全部服务.vbs`**：完全无黑窗口，一步同时拉起上游服务与总控；停止用 `一键停止全部服务.bat` |
| **Linux x86_64** | [AutoMerge-v1.4.0-linux-x64.tar.gz](https://github.com/kmitwone/AutoMerges/releases/latest/download/AutoMerge-v1.4.0-linux-x64.tar.gz) | [AutoMerge-linux-x64](https://github.com/kmitwone/AutoMerges/releases/latest/download/AutoMerge-linux-x64) | 解压后 `chmod +x` 并运行 `./start-all.sh` 一键全启（或 `./start.sh` 只启动总控） |
| **macOS · Apple 芯片 (M1/M2/M3/M4)** | [AutoMerge-v1.4.0-macos-arm64.tar.gz](https://github.com/kmitwone/AutoMerges/releases/latest/download/AutoMerge-v1.4.0-macos-arm64.tar.gz) | [AutoMerge-macos-arm64](https://github.com/kmitwone/AutoMerges/releases/latest/download/AutoMerge-macos-arm64) | 先执行一次 `chmod +x AutoMerge *.sh && xattr -cr .`，再运行 `./start-all.sh` |
| **macOS · Intel 芯片** | [AutoMerge-v1.4.0-macos-x64.tar.gz](https://github.com/kmitwone/AutoMerges/releases/latest/download/AutoMerge-v1.4.0-macos-x64.tar.gz) | [AutoMerge-macos-x64](https://github.com/kmitwone/AutoMerges/releases/latest/download/AutoMerge-macos-x64) | 同上，先 `xattr -cr .` 去除隔离属性再启动 |

> 提示：GitHub 自动附带的 `Source code (zip)` 只打包了本仓库的这份 `README.md` 说明，不含任何程序源码。下载安装请直接使用上表中的压缩包或单文件程序。
>
> macOS 说明：程序已做 ad-hoc 签名但未做苹果官方公证，首次运行若被 Gatekeeper 拦截，执行 `xattr -cr .`（或右键 →「打开」）即可。

### v1.4.0 更新亮点

- **新增「抖音短剧」渠道**：抓取平台新增抖音（16 个栏目，默认榜单热剧 `dy_billboard`，支持上线时间筛选与排序），支持「导入抖音累计库」、手动粘贴抖音链接解析入池、补查抖音时长、批量并发「仅抖音」筛选，以及命令行 `--platform douyin`。
- **抖音 Cookie 独立隔离**：「参数设置」新增独立的「抖音 Cookie」输入框。抖音链路只使用抖音 Cookie（留空则先免登录尝试），**绝不自动拿 TikTok Cookie 代替**，避免污染抖音请求。
- **彻底修复满屏 Terminal 黑窗口**：此前后台用 `pythonw.exe` 运行 ReelPorter 后，其健康检查每隔几秒探测 `ffmpeg`、`node` 等工具版本时会新申请控制台，被 Win11 默认终端 Windows Terminal 弹成大量「Terminal」窗口。v1.4.0 通过启动级 `CREATE_NO_WINDOW` 子进程钩子彻底拦截所有子进程窗口（含 Playwright 驱动），实测一键全启、反复启停与高频健康轮询全程窗口数为 **0**。
- **适配上游最新版本**：推荐搭配 **抓取助手 v2.2.0+**（新增抖音渠道）、**ReelPorter v1.1.1+**（新增抖音解析下载）、**VARC v1.1.11+**。
- **问题修复**：修复命令行 `--stop-all` 报 `key is not defined` 的问题；上游服务冷启动就绪等待上限提升至 120 秒，减少误报超时。

---

## 一、运行前必须准备的环境（缺一不可）

本软件是「流水线调度总控」，本身不包含下载器、合并器与视频转码模型，必须在本机配合以下上游工具运行：

### 1. 必装核心上游（必须在线且已授权激活）

| 上游工具 | 端口 | 作用 | 下载与授权 | 额外要求 |
| --- | --- | --- | --- | --- |
| **ReelPorter（下载合并）** | `8765` | 解析短剧目录、下载分集、合并全集（红果下载后自动解密，抖音解析下载） | [ReelPorters Releases](https://github.com/kmitwone/ReelPorters/releases) | **必须完成授权激活**；抓 **TikTok** 需要有可用的 TikTok Cookie（ReelPorter 历史任务里会自动复用，也可在总控「参数设置」手动粘贴）；**红果 App 免登录不需要 Cookie**；**抖音**优先免登录，遇网页风控时在总控「抖音 Cookie」填登录 Cookie |
| **VARC（视频比例转换）** | `9527` | 16:9 模糊填充比例转换、去 BGM 只留人声、AI 生封面图与标题 | [VARCS Releases](https://github.com/kmitwone/VARCS/releases) | **必须完成授权激活**；在 VARC「AI 封面与标题 → API 分组配置」里配好**文本模型**与**生图模型**的 Base URL / Key / Model 并保存 |

- 未授权时：ReelPorter 与 VARC 的所有核心业务接口都会返回 `403 license_required`，总控也会直接拦截「加入流水线、批量并发、解析入池、自动抓取、切换全自动挂机」等操作，页面顶部会出现红色「流水线未解锁」横幅和「去授权」按钮。
- 上游目录自动识别：支持源码目录、ReelPorter 便携/安装版（`python/python.exe`）、VARC 打包版（`VARC.exe`）、抓取助手打包版（`CNSdramas.exe`）。可自动查找总控同级及父目录下的同名文件夹；找不到时可在总控网页「**参数设置 → 上游服务目录**」直接填写各工具所在文件夹（即时生效），或在启动前设置环境变量指定：
  - `AUTOMERGE_SCRAPER_DIR`（抓取助手目录）
  - `AUTOMERGE_REEL_DIR`（ReelPorter 目录）
  - `AUTOMERGE_VARC_DIR`（VARC 目录）

### 2. 可选上游：短剧抓取助手（端口 `8788`，可不启动）

- **不启动抓取助手不影响流水线运行**：可以直接在总控第 1 步用「手动输入解析地址」粘贴链接解析入池、导入本地累计库，再手动或批量跑流水线。
- **需要「开始抓取到候选池」自动抓取时才启动**：抓取助手本身也需要在线且已授权（使用抖音抓取建议升级到 v2.2.0 及以上），未授权时自动抓取按钮不可用。
- 顶部状态徽标颜色统一规则：**绿色 = 已授权，橙色 = 在线但未授权，红色 = 离线**。

### 3. 磁盘空间参考

一部约 46 集的短剧：合并原片约 `0.5 GB`，16:9 H.264 成片约 `2.5 GB`。成品归档到一部一文件夹后，旧路径下的合并原片与封面中间文件会自动永久删除（不进回收站，可在参数设置中调整）。

---

## 二、快速上手

1. **下载并激活上游工具**：从上方 Releases 安装 **ReelPorter（8765）** 与 **VARC（9527）**，至少各自启动激活一次授权（VARC 需配好 AI 模型 Key）。**平时无需再分别双击启动它们**，交给总控统一启动即可。
2. **一键启动全部（不占用多个黑窗口）**：
   - 解压 AutoMerge 安装包。Windows 直接双击 **`一键启动全部服务.vbs`**（完全无黑窗口）或 **`一键启动全部服务.bat`**（窗口约 3 秒自动关闭）：自动在后台隐藏并行启动抓取助手(8788，可选)、ReelPorter(8765)、VARC(9527) 和总控(9600)，只打开一个总控网页 `http://127.0.0.1:9600`。
   - 若只打开了总控，也可点网页右上角「**一键启动全部**」按钮（上游全部后台隐藏运行、不弹黑窗口），旁边「**停止上游**」可停止三个上游服务而保留总控网页。
   - 需要彻底全部退出时，Windows 双击 **`一键停止全部服务.bat`**；macOS / Linux 执行 `./stop-all.sh`。也可在终端用 `AutoMerge.exe --start-all [--no-scraper]` 和 `AutoMerge.exe --stop-all [--keep-hub]`。
   - 首次打开若提示未授权或离线：确认 ReelPorter、VARC 安装目录能被识别（必要时在「参数设置 → 上游服务目录」手动指定），然后按提示点「去授权」激活，再点「重新检查授权」。
3. 看总控顶部授权横幅：
   - **绿色「✓ 流水线已解锁」**：可以正常使用手动、批量并发和全自动挂机模式。
   - **红色「流水线未解锁」**：按提示点「去授权」打开对应核心服务原生页面完成激活，再点「重新检查授权」。
4. 切换模式（页面顶部）：**手动勾选模式** 或 **全自动挂机模式**（切换全自动同样要求核心两服务已授权）。
5. 让短剧进入候选池（第 1 步，任选其一）：
   - **手动输入解析地址（推荐，无需抓取助手）**：在常驻输入框每行粘贴一个链接（支持 TikTok 链接、红果 `https://hongguoduanju.com/player/<id>` / `series_id=` 链接、抖音 `https://www.douyin.com/series/...`、`/video/...`、带 `modal_id=` 的链接或分享短链，可混贴自动识别平台），点「解析并加入候选池」，自动解析出剧名、原封面、集数和总时长并默认勾选。解析失败的行会保留并显示原因，方便改完重试。
   - **自动抓取到候选池**：需抓取助手在线且已授权。平台可选 **TikTok / 红果（App 免登录）/ 抖音短剧**；抖音支持 16 个栏目与上线时间筛选，三个平台的表单参数分开记忆。
   - **导入累计库 / 历史批次**：导入本地累计库（含抖音累计库）不要求抓取助手在线。
6. 候选池管理：
   - 表格带「**总时长**」列（如 `35分57秒`、`1小时45分`），历史缺失时长可点「补查缺失时长」或行内补查；合并完成后也会自动回填精确总时长。
   - 支持搜索、按平台标签区分（蓝=TikTok、红=红果、紫=抖音）、全选/反选。
   - **批量删除已勾选**（按钮实时显示选中数量）和**清空候选池**：只移除候选列表记录，**不删除磁盘上的视频文件**，也不影响已在运行的任务卡片。
7. 加入流水线开跑（第 2、3 步）：
   - 勾选候选后点「将选中短剧加入流水线」。
   - 或用「**一键批量并发面板**」：直接设置**并发槽位（1–4 部同时下载/合并）**、批量来源（已勾选 / 全部 / 手动链接）、平台筛选（含「仅抖音」）、最少集数和本次部数，一键批量开跑。
8. 任务卡片与清理：
   - 每张卡片对应一部剧，显示平台、总时长、当前步骤（解析 → 下第 1 集 → 全集合并 / 比例转换 / 生封面标题）与进度，支持单步失败重试、取消。
   - 因核心服务未授权被拦截暂停的排队任务，在完成授权后点卡片上的「恢复执行」即可继续。
   - 点「**清理已结束卡片（同步清空候选池）**」：会清理已结束的任务卡片，**并自动把候选短剧池内的旧数据一并清空**（不会删除已归档到成品目录的成片、封面与标题文件）。
9. 成品位置：默认在总控程序同级目录的 `output/` 文件夹下（可在总控「参数设置 → 成品输出根目录」查看和修改），一部剧一个独立文件夹，包含合并转换后的成片、AI 封面图与中英文标题文案。配置保存在程序同级目录的 `data/` 下。

### 默认参数说明

- 比例默认 `16:9`、模糊填充，**模糊填充强度默认 `65`**。
- **「去 BGM 只保留人声」默认已勾选**。
- 默认编码 `h264_nvenc`（有 N 卡时走 GPU 加速），可在「参数设置」里修改。
- 成品合并完成后，旧目录下的源原片和封面中间文件默认自动永久删除（不进回收站）。

---

## 三、常见问题

| 现象 | 原因与解决办法 |
| --- | --- |
| 页面顶部红色横幅「流水线未解锁」，点加入流水线提示 403 `service_license_required` | ReelPorter（8765）或 VARC（9527）未启动或未授权激活。点徽标或横幅上的「去授权」按钮打开对应服务原生页面激活，再点「重新检查授权」。抓取助手未启动不影响流水线。 |
| 「开始抓取到候选池」按钮是灰色点不动 | 抓取助手（8788）处于离线或未授权状态。这是设计如此：自动抓取需要抓取进程。可点旁边「启动抓取助手」并授权，或直接用「手动输入解析地址」粘贴链接解析入池（无需抓取助手）。 |
| 解析 TikTok 失败或返回 401/403 | TikTok Cookie 失效。在 ReelPorter 里重新登录/更新 Cookie，或在总控「参数设置」里粘贴新的 TikTok Cookie。红果 App 通道免登录不受此影响。 |
| 抖音手动解析提示「这个短剧没能读出剧集列表」或 `douyin_series_empty` | 抖音网页整剧展开未登录时触发了平台安全验证。打开总控「参数设置 → 抖音 Cookie」，粘贴已登录 `douyin.com` 的完整 Cookie 保存后重试；也可优先用带 `modal_id=` 或 `/video/` 的抖音链接（免登录解析成功率更高），或直接从抖音累计库导入（自带官方总时长）。抖音链路不会使用 TikTok Cookie。 |
| 生封面或标题失败 | 检查 VARC（9527）里是否已配置并保存好可用的文本模型和生图模型 API Key；修复后点对应步骤「重试」即可，不需要重新下载视频。 |
| 双击 `AutoMerge.exe` 后浏览器没自动打开 | 手动在浏览器输入 `http://127.0.0.1:9600`。若提示端口被占用，说明总控已经在后台运行（直接访问即可，或用 `一键停止全部服务.bat` 关闭后再启动）。 |
| 弹出大量「Terminal」黑窗口或黑框 | 请务必使用 **v1.4.0 及以上版本** 并通过 `一键启动全部服务.vbs` 启动；v1.4.0 已拦截 ReelPorter 工具探针子进程的控制台创建，无需再单独双击上游软件的黑框启动脚本。若上游目录没被自动识别，在网页「参数设置 → 上游服务目录」填上它的解压/安装文件夹即可。 |
| 一键脚本（bat / sh）在特殊终端环境下 Python 一闪而退 | v1.2.1 起启动脚本与总控内部拉起子进程已自动清除宿主环境变量里的 `PYTHONPATH` / `NODE_OPTIONS` 干扰（仅注入总控自有的无窗口目录）；请使用官方压缩包内附带的启动脚本启动。 |

---

## 四、命令行一键脚本（安装包内附带，免装 Node.js）

安装压缩包内附带一键批处理脚本，直接调用二进制内置的 CLI 运行（压缩包内不含任何 `.js` 源码文件，也不需要电脑安装 Node.js）：

- **Windows**：`一键批量并发.bat`、`一键手动执行.bat`
- **Linux / macOS**：`一键批量并发.sh`、`一键手动执行.sh`（首次先 `chmod +x *.sh`）

也可以在终端直接调用二进制（参数完全一致）：

```bash
# Windows 命令提示符
.\AutoMerge.exe --pipeline-cli --help
.\AutoMerge.exe --pipeline-cli --mode batch --platform hongguo --concurrency 2 --count 3 --yes

# macOS / Linux
./AutoMerge --pipeline-cli --help
./AutoMerge --pipeline-cli --mode batch --concurrency 2 --count 5 --yes
```

常用参数：

- `--mode batch|manual`：`batch` 一键批量并发（默认）；`manual` 手动执行菜单或指定任务步骤重试
- `--concurrency N`：并发槽位数 `1–4`（同时下载合并几部，默认 2）
- `--count N`：本次处理部数（默认 5，`0` 为不限）
- `--min-ep N`：最少集数过滤（默认 1）
- `--source latest|library|history`：候选来源（上次批次 / 本地累计库 / 指定历史批次 `--job-id <批次ID>`）
- `--platform tiktok|hongguo|douyin`：指定候选平台（`hongguo` 为红果 App 免登录抓取，`douyin` 为抖音渠道）
- `--links "链接1\n链接2"` 或直接粘贴链接 / 传 `--file links.txt`：按手动链接批量执行
- `--run-id <任务ID> --steps convert`：手动重跑指定任务的指定步骤
- `--yes`（或 `-y`）：跳过交互确认；`--help`：查看完整帮助

> 一键脚本同样执行核心服务授权预检：ReelPorter 与 VARC 未在线或未授权会直接报错退出，不会提交任务；`--source latest` 自动抓取来源还会额外要求抓取助手在线且已授权。
