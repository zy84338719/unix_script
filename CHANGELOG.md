# 更新日志

本文件记录 unix_script 项目的显著变更。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/)。

## [Unreleased]

### 性能
- **状态缓存过期不再卡菜单（stale-while-revalidate）**：缓存每 300s 过期一次，
  原来一过期下次开菜单就阻塞重查 10~15s（每隔几分钟卡一次）。现在过期但有旧数据时
  **先拿旧数据开菜单**（图标略旧但不空），后台静默补查（脱离终端、带刷新锁防重复起），
  下一次打开就是新鲜的；**首查**（无缓存）仍诚实阻塞一次。TTL=0（明确关缓存）语义不变。
  配套：缓存落盘改原子写（临时文件 + rename），后台刷新与前台读/单行更新并发时
  读者不会读到写了一半的缓存
- 判据（做过变异自检：去掉 stale 分支 / 忽略锁，对应断言各自变红）：
  stale 灌入 + 后台补查被拉起、刷新锁在不重复起、TTL=0 仍同步阻塞

### 变更
- **vendor/shellkit 全量同步 1.8.0 → 1.15.0**（上游 yi-nology/shellkit@f96ff4f = tag v1.15.0）：
  跨 1.9.0 … 1.15.0；`vendor/shellkit.upstream` 同步点更新到 v1.15.0 的提交，
  清单 `vendor/shellkit.sha256` 按 `tools/check_vendor.sh --update` 重生成（59 个文件）
- **vendor/shellkit 全量同步 1.5.0 → 1.8.0**（上游 yi-nology/shellkit@76b03ab = tag v1.8.0）：
  跨 1.6.0 / 1.6.1 / 1.7.0 / 1.8.0 四个版本。副本侧：POSIX 子集新增设备侧前置批
  五个函数（`os_name` / `os_arch` / `os_is_root` / `os_has_cmd` / `require_cmd`），
  `lib/core` 的 archive / git / http / log / man / net / proc / prompt / scaffold /
  status / trap 随上游同批修正，locale 同步上游新增的 zh_CN / zh_Hant 译文；
  `vendor/shellkit.upstream` 同步点更新到 v1.8.0 的提交（L2 门禁本地复跑通过）
- **vendor/shellkit 全量同步 0.17.0 → 1.5.0**（上游 yi-nology/shellkit@6945a4d = tag v1.5.0）：
  跨了 8 个版本，副本新增 4 个模块（archive / git / proc / vendor）与 POSIX 子集；
  `vendor/shellkit.upstream` 同步点更新到 v1.5.0 的提交
- **vendor/shellkit 全量同步 0.16.0 → 0.17.0**（上游 yi-nology/shellkit@609b1c1，
  含 registry 内存化、fs.sh 所有权清单、CLI --force/--json、i18n locale 批次）；
  新增 `vendor/shellkit.upstream` 钉扎同步点，**CI 新增 vendor 一致性 job（L2）**：
  每次 push 校验副本 == 钉扎的上游提交（钉扎而非 main，上游前进不无故变红）
- **两条环境敏感测试做隔离**（Pi 真机 routing 曾红）：桌面负例改「先 source 再空 PATH
  调 detect_desktop」（os_desktop_env 还把会话二进制当线索，光 unset 环境变量不够）；
  terminal 的 modern-cli 断言按宿主前提分流（该模块部分安装也判 installed）
- 新增 `tools/pi_sync.sh`：Pi 部署副本 git 化（bundle 走 ssh stdin + 远端 checkout -f），
  替代被烂网络卡死的逐文件 scp

## [2.5.0] - 2026-11-12

本版把 fzf 主菜单改成分层导航：导航（搜索/管理/分类）与模块列表不再混在
同一个可搜索列表里 —— 主列表只留导航首页 10 行，模块行全部下沉二级列表。

### 变更
- **fzf 主菜单改成分层导航（用户反馈：导航与模块列表不该混在同一个可搜索列表里）**。
  混排的三个实际问题：导航行污染搜索（搜「服务」「状态」会命中导航行）、
  reverse 布局下导航沉底像杂物、与老版「首页=分类+管理 → 进了才见模块」的分层结构不符。
  现在：
  - **主列表 = 导航首页**（10 行）：`🔍 搜索全部模块` + 4 个管理项 + 5 个分类入口，**不含模块行**
  - **模块行只出现在二级列表**：选分类进该分类（原样）；选 `🔍 搜索全部模块` 进全量模块列表 ——
    跨分类模糊搜索（如直接搜 docker）由这个入口保留，TAB 多选/README 预览/回车执行不变
  - 执行完回到主列表；ESC 返回/退出语义不变
- 顶栏随之更新（点名 `🔍搜索全部`），79 列、80 列终端不截断
- 判据：18d 布局断言重写（主列表 = 搜索+管理+分类、模块行=0、模块段独立成二级且行数=可见模块数）；
  新增「搜索入口 → 全量模块二级列表 → 执行」假 fzf 端到端（含 ESC 不执行）；
  18b 里与 18d 重复的旧布局断言删除（分层后两份会互相打架）

## [2.4.0] - 2026-11-12

本版把菜单响应推进**亚秒级**：2.3.0 消掉 registry 的 awk fork 后残余 3~5s，
根因是调用方 `$( )` —— 每处命令替换 fork 一个子 shell，热路径几十处。
本版热路径全部出参化（`printf -v` 零 fork），输出语义逐字不变。

### 性能
- **菜单再砍一个数量级：build_list Pi 实测 3s → 0.29s**（2.3.0 是 21.7s→3.3s，这是第二段）。
  残余的 3~5s 全在调用方 `$( )` —— 每处命令替换 fork 一个子 shell（高载下实测单次 ~135ms），
  一个菜单热路径有几十处。现在热路径全部**出参化**（`printf -v` 零 fork）：
  - `lib/registry.sh` 新增 `_reg_path_out` / `_reg_get_out` / `_reg_visible_out`；
    `registry_path` / `registry_visible_modules` / `registry_modules_in_category` /
    `registry_categories` 内核改走出参（输出语义逐字不变）
  - `lib/status.sh` 新增 `_uxs_state_out` / `_status_icon_out`（`status_icon` 变薄包装）
  - `lib/menu.sh`：`category_items`、`render_main_page`、`render_category_page` 行内查询出参化
  - `lib/menu_fzf.sh`：`build_list` / `category_rows` / `pick_category` 行构建出参化
- 判据（tests/ci_run.sh 18f，做过变异自检：改回 `$( )` 写法即红）：热路径 7 个函数体里
  不许再出现对每行级字段查询的命令替换；`registry_visible_modules` 这类「列表整体取一次」
  （1 fork/调用）明确不在禁令里

## [2.3.0] - 2026-11-12

本版把「进菜单要等半分钟到一分半」砍到 3~5 秒 —— 根因是 shellkit 的注册表查询
每次 fork 一个 awk（48ms/次），一个菜单要读几百次字段。vendor 同步上游的 registry
内存化实现（扫描时一次读进内存、查询零 fork），语义逐字保持。

### 性能
- **进菜单的等待从 20+ 秒降到 3~5 秒**（根治第一步）：shellkit 的 `registry_get` 原本
  **每次查询 fork 一个 awk**（实测 48ms/次），而一个菜单要读几百次字段 —— `category_items`
  还要每个分类全表扫一遍，build_list 本机实测 **21.7s**、Pi 7s，用户进一次菜单要干等半分钟到一分半。
  现在 vendor 同步 shellkit 的 registry 内存化（扫描时一次 `$(<file)` 读进内存、查询零 fork，
  shellkit 上游 commit d83bd06，quality CI 全绿），本机 build_list 实测 **21.7s → 3.3s**。
  残余的 3~5s 是调用方 `$( )` 命令替换的结构性 fork —— 要进到亚秒需在 UI 层做一次批量预取（后续）
- 顺带：`registry_visible` 的 `$(os_name)` 进程内缓存、平台列表改纯 bash 分词（原 `tr` 也 fork）

## [2.2.0] - 2026-11-12

修掉两个**从老版交互起就一直存在、但一直没人看出来**的问题：fzf 的 README 预览面板
从来没显示过任何内容，以及顶栏把列表位置写死成「顶部」（fzf 用 reverse 布局时就是错的）。

### 修复
- **fzf 的 README 预览面板从来没显示过任何内容**：fzf 把占位符 `{5}` 替换成**shell 单引号包住**的值
  （实测 fzf 0.74.4：`{5}` ⇒ `'services/gitea'`），而预览命令把占位符套在了自己的双引号里
  （`"$UXS_REPO_DIR/{5}/README.md"`）⇒ 路径里多了字面单引号 ⇒ 必然找不到文件
  ⇒ 每行都只显示「（无模块 README）」，而 58 个模块**全都有** README.md。
  现在占位符不再套引号，预览能真读出模块 README；管理项 / 分类行给提示文案而不是回落到仓库根 README。
  （这个坑从 2026-08 的 UX 改造起就在，v1.x / v2.0.0 都带着）
- **fzf 顶栏写死了「顶部」**：fzf 有 `layout=reverse`（列表从下往上渲染，首批行贴着提示符），
  用户机器上管理项与分类入口明明在屏幕**下方**，「顶部」二字直接是错的。
  现在顶栏改成直接点名这些行长什么样（⚙ 状态总览 / 🗑 卸载 / 🔄 更新 / ⟳ 刷新 / ▸ 分类），
  文档里描述位置的说法也一并改成「排在列表最前」

判据（tests/ci_run.sh 18e 两条）：① 模拟 fzf 的占位符替换后，预览命令读出的首行
必须等于该模块 README 的首行（把预览改回老写法即变红）；② 顶栏必须点名管理项与分类入口，
且不得出现「顶部 / 置顶」这类写死位置的措辞。

## [2.1.0] - 2026-11-12

本版把 fzf 交互菜单补回老版 bash 菜单的形状 —— 分类导航 + 四个管理入口 ——
装了 fzf 的机器上 `uxs` 不再退化成「只能装的搜索框」。

CLI 面、退出码、机器可读输出**逐字未变**：变的只是交互菜单里能点到的东西
（多出分类入口与四个管理入口），非交互行为一条没改。

### 新增
- **fzf 模式补上分类导航**：老版 bash 菜单是「先选分类、再选模块」，fzf 接管后只剩一维平铺搜索，
  这条老路整个没了。现在 fzf 列表顶部在四个管理入口之后补了分类入口
  （`▸ 服务 / 装机必备 / 开发环境 / AI工具 / 系统工具`，带「已装/总数」计数），
  选中后弹第二个 fzf 列该分类的模块（TAB 多选、右侧 README 预览），执行完回到主列表；
  一维模糊搜索保留 —— 平铺模块行仍在列表里，两级导航是并行入口，不是替代

### 修复
- **fzf 顶栏没写明列表顶部那几行是什么**：只写「TAB 多选 · 回车执行默认动作」，
  用户看不出顶部四行是管理入口、下面几行是分类入口。现在顶栏写明
  「顶部：管理项 4 行 + 分类入口 ▸ 行」
- **`uxs` 的交互式入口在 fzf 模式下丢了大半**：fzf 接管后列表里只有模块、选中只能执行默认动作（装），
  老版 bash 菜单的「状态总览 / 卸载 / 检查更新 / 刷新缓存」四个管理入口**整个到不了**
  ⇒ `uxs` 退化成「只能装的搜索框」（2026-11-11 用户反馈）。现在四个管理入口补回 fzf 列表顶部
  （与 bash 菜单一一对应），执行完回到选择器可以接着操作
- **`uxs install` / `uxs remove` 不带模块名时没有交互**：一律报用法错退出 2，
  老版「进去就能挑模块」的手感没了。现在交互环境（TTY）下进交互菜单
  （`install` → 主菜单挑模块；`remove` → 交互式卸载菜单）；
  非交互环境（管道 / CI）仍是用法错退出 2，脚本里判「用法错」的行为不变

## [2.0.0] - 2026-11-11

本版把 1.22.0 起引入的破坏性变更正式按 **major** 标记（1.22.0 / 1.22.1 当时按 minor 发布；
已发布的 tag 与 Release 保留不动，不删不改历史），并修掉 CI 全矩阵判红。

### 破坏性变更

- **CLI v2：旧扁平写法全部删除，无兼容期**。命中旧写法即报错退出 **2**（用法错）并给一行迁移指引：

  | 旧写法 | 新写法 |
  |--------|--------|
  | `--list` | `uxs list` |
  | `--list-modules` | `uxs list --full` |
  | `--list-categories` | `uxs list --grouped` |
  | `--status` / `--status-json` | `uxs status` / `uxs status --json` |
  | `--dry-run` / `--no-deps` | `uxs install <模块> --dry-run` / `uxs install <模块> --no-deps` |
  | `check-update` | `uxs update --check` |
  | `export` / `apply` | `uxs export [--out 文件]` / `uxs apply <profile>` |
  | `cli` / `uninstall-cli` | `uxs cli install` / `uxs cli uninstall` |
  | `completions` | `uxs completions [shell]` |
  | `scaffold` / `doctor` / `update` | `uxs scaffold` / `uxs doctor` / `uxs update`（同名分组命令） |

- **删除 `lib/uxs_compat.sh` 转发门面**：12 处纯转发调用点直接改用 shellkit API ——
  `command_exists`→`os_has_cmd`、`emit_status`/`emit_version`/`emit_extra`→`uxs_emit_status`/`uxs_emit_version`/`uxs_emit_extra`、
  `github_latest_tag`→`http_github_latest_tag`、`github_release_asset_url`→`http_github_release_asset`、
  `uxs_os_release`→`os_release_field`、`verify_sha256`→`net_verify`、`version_gt`→`ver_gt`、
  `uxs_with_timeout`/`uxs_func_with_timeout`→`run_timeout`/`run_func_timeout`。**输出与退出码逐字未变**
- **退出码分类统一到 shellkit 口径**：缺命令 / 平台不适用 → `3`，用法错 → `2`，网络失败 → `4`，
  校验失败 → `5`，一般错误 → `1`。**输出文案逐字未变**，变的是脚本里判失败原因的方式

### 修复

- **CI 静态检查全矩阵判红**（ubuntu-latest + debian-12 / centos-stream9 / almalinux-9）：
  `po/messages.sh` 与 `tools/check_i18n_extract.py` 用了 `--flag=_tf:1:sh-printf-format`，
  而 `sh-printf-format` 是 gettext **0.23+** 才有的 flag 名；CI 矩阵里的 gettext 是 0.19 / 0.21 / 0.22，
  见到它直接报「A --flag argument doesn't have the <keyword>:<argnum>:[pass-]<flag> syntax」
  并以非 0 退出 ⇒ 抽取整体失败。改用 `c-format`（printf 占位符语义，gettext 0.19 → 1.0 全版本可用）
- **CI 路由 / 实装 / 国产化矩阵恒红 2 条**：`tests/ci_run.sh` 仍引用 Stage 1 已删除的私有函数
  `_osr_field` ⇒ 「command not found」。改用 shellkit 的 `os_release_field KEY [FILE]`
  （注意参数顺序：KEY 在前）。macOS 会跳过整个发行版块 ⇒ 本地看不出来
- **CI 装依赖三连坑**（都会让整批 job 变红，而与代码无关）：
  - Ubuntu 归档站 DNS 解析不了（`azure.archive.ubuntu.com` / `archive.ubuntu.com`）⇒
    `apt-get update` 拿到不完整索引 ⇒ install 报「Unable to fetch some archives」。
    新增 `tools/ci_install_deps.sh`：**把指不到的源直接换成备用镜像**（只加不减不行 ——
    apt 会对着坏源反复重试、拖到超时；换 URL 则保留原有 Signed-By 与组件配置）
    + 整段重试 3 次 + 给 apt 加超时
  - `pacman -Sy` 是**部分升级**：只同步数据库不升级系统 ⇒ 装包时把 openssl 升到 4.x，
    系统包还依赖 `libcrypto.so=3` ⇒ 「could not satisfy dependencies」。改用 `pacman -Syu`
  - RHEL 系 `curl-minimal` 与 `curl` 冲突 ⇒ dnf 需要 `--allowerasing`

### 其它

- `locale/unix_script.pot` 头部的 `Project-Id-Version` 之前停在 1.21.0，现随版本同步
- AGENTS.md 补两条硬规则：xgettext 的 `--flag` 名必须全版本通用；
  CI 的 Linux 专属断言块，macOS 全绿不代表 CI 全绿

## [1.22.1] - 2026-11-11

### 修复
- `uxs list --full` 的子命令列对 `dev-mirror` 是错的（漏了 `help`）：解析器取的是「第一处含『用法:』的行」，而 dev-mirror 源码里第一处是**注释行**「# 用法: resolve_source <ecosystem>」⇒ 解析不到大括号里的子命令表，退回了粗粒度词表。改成取「**行首**且**含大括号**的用法行」，中文「用法:」与英文「Usage:」都认（文案走 gettext，锚点标记不能钉死在一个语言上）。`ops-kit` 顺带把用法行补全（它的 dispatch 一直有 `install`/`uninstall`，用法行漏写了）⇒ 它的输出逐字未变
## [1.22.0] - 2026-11-11

### 新增
- **文案全量国际化（gettext）**：78 个模块的文案全部改走 `_t` —— msgid 一律英文，译文取迁移前的中文原文（**输出一字未改**）。新增 `tools/check_i18n_extract.sh` 门禁：判据一「源码里每条 msgid 都进了 pot」、判据二「pot 里每条都有非空 zh_CN 译文」—— 专堵 gettext 整条漏抽（静默回落英文、没有任何报错）那类无声缺陷。CI static 阶段接入 5 道 i18n 门禁：漂移（无硬编码中文）/ 串味（译文没串到别的模块）/ 保真（译文与迁移前原文逐字对得上）/ 抽取完整性 / 占位符个数一致

### 修复
- `node_exporter` macOS 重跑不升级（实机复现：10.10.10.99 停留在 v1.9.1，重跑 install 报「安装完成」但版本纹丝不动）：`brew install` 对已安装的 formula 是 no-op（提示 already installed 后 exit 0），`brew services start` 对已运行的服务同理（提示 already started 后 exit 0），两者都不报错，脚本照常报成功。改为已装走 `brew upgrade`（失败回退 `reinstall`），并按服务真实状态 restart/start
- `nvm` 卸载时用中文「nvm 配置」做 `sed` 匹配标记 ⇒ 中文 locale 的用户卸载后 rc 残留永远删不掉。改为只匹配语言无关标识（`NVM_DIR`/`nvm.sh`/`bash_completion`）
- 9 处 `echo "$(_t …)"` 触发 shellcheck SC2005（CI 会红）⇒ 全改 `printf '%s\n'`；另有 4 处跨模块 msgid 撞车（同 msgid 对应不同中文，必有一错）⇒ msgid 改得更具体
- macOS 上 CI routing 有一道断言恒红：正则是 ERE，源码里的字面 `||`（短路符）在 ERE 里是「空分支」—— BSD grep（macOS）直接报 `empty (sub)expression` 退出 2，GNU grep（Linux）却收下 ⇒ 同一份断言在两个平台判据能力不同。改成字符类写法（`[(]…[])` / `[|][|]`），两边行为一致
- **CI 容器矩阵因三道 i18n 门禁判红**（新增门禁要 python3，而 debian / alpine / centos 等精简镜像默认没有）：容器 job 现在装上 `python3` / `git` / `gettext`（`gettext` 供 xgettext/msgfmt 核对 pot 与译文）；同时把「工具没装 ⇒ 本门禁没跑」从**失败**改成**可见的跳过**（门禁退出码 3 + 报告里记 ⏭️ 并写明原因），不让「没跑」冒充「通过」。这条同样覆盖最小镜像的 routing job（那里也跑串味/保真两道门禁）
- `node_exporter` 停止旧服务可能漏掉 brew 装的那份：它在 `/opt/homebrew/bin`，非交互 shell 或别的账号下不在 PATH，原来的 `if ! command -v node_exporter; then return 0` 早返回会直接跳过停服，brew 服务的 9100 与新装进程冲突。改为独立探测 brew 服务状态；且改为**先问「是否继续」再停**，取消安装不会先把服务停了
- `node_exporter` brew 路径读完版本后打印实际装上的版本，并在 brew 落后于官方最新 tag 时显式告警具体差距（`官方最新 vX / brew 当前提供 vY`）——Homebrew Core 同步上游有延迟，不报出来的话「已装到最新版」就是句空头承诺

### 变更
- **CLI 一次性切换到 v2 分组子命令面（旧扁平写法全部删除，无兼容期）**：`--list`→`uxs list`、`--list-modules`→`uxs list --full`、`--list-categories`→`uxs list --grouped`、`--status`→`uxs status`、`--status-json`→`uxs status --json`、`--dry-run`/`--no-deps`→`uxs install <模块> --dry-run`/`--no-deps`、`check-update`→`uxs update --check`、`export`/`apply`→`uxs export [--out 文件]`/`uxs apply <profile>`、`cli`/`uninstall-cli`→`uxs cli install`/`uxs cli uninstall`、`completions`→`uxs completions [shell]`；`scaffold`/`doctor`/`update` 改为同名分组命令。**命中旧写法即报错退出 2（用法错）并给一行迁移指引 —— 不是兼容期，命令照样失败**。新增 `uxs info <模块>`（模块明细：标签/分类/依赖/子命令/适用平台）与 `uxs --list-all`（全量 TSV 清单，含平台不适用）；模块直通 `uxs <模块> [子命令]` 保留（78 个模块名与新命令无一冲突）
- **框架层退出码统一到 shellkit 口径（行为变化）**：未知模块/模块不存在、平台不适用、缺命令 → `3`（前置不满足）；用法错（参数不对、未知子命令）→ `2`；网络失败 → `4`；校验失败 → `5`；一般错误仍为 `1`。状态类子命令（`--status` / `--status-json` / `status`）恒 `0` 的纪律不变。**输出文案逐字未变**，变的只是退出码分类——写脚本判断失败原因时，要从「一律 1」改成按码判断
- `lib/` 的通用能力下沉到 shellkit：仓库内自带 `vendor/shellkit/` 副本（随仓分发，`tools/check_vendor.sh` 三层门禁防漂移），OS/发行版/桌面检测、包管理、服务管理、sha256 校验、下载、超时、i18n、状态契约、模块注册表与依赖拓扑、profile 原语统一走 shellkit 实现；unix_script 只保留 78 个模块的领域逻辑与交互呈现
- 注册表字段不再用 `eval` 动态变量存储（改为 shellkit 的 registry 索引）：`_REG_<模块>_<字段>` 这类内部变量不再存在（`_reg_get` 保留为兼容入口）
- **删掉 `lib/uxs_compat.sh` 转发门面**：Stage 1 为「模块还没迁完」留的过渡层（旧函数名转发给 shellkit）随 78 个模块迁完一并删除。模块里 12 处纯转发的调用点直接改用 shellkit 的 API：`command_exists`→`os_has_cmd`、`emit_status`/`emit_version`/`emit_extra`→`uxs_emit_status`/`uxs_emit_version`/`uxs_emit_extra`、`github_latest_tag`→`http_github_latest_tag`、`github_release_asset_url`→`http_github_release_asset`、`uxs_os_release`→`os_release_field`、`verify_sha256`→`net_verify`、`version_gt`→`ver_gt`、`uxs_with_timeout`/`uxs_func_with_timeout`→`run_timeout`/`run_func_timeout`。**输出与退出码逐字未变**（转发本来就是逐字等价的）
- lib 层只剩两个文件、且都不实现能力：`lib/uxs_platform.sh`（shellkit 的平台/架构/包管理能力 → unix_script 的全局变量口径，以及 unix_script 自己的文案与退出码）、`lib/uxs_status.sh`（状态输出转发到 shellkit 的 `status_*`，只做旋钮名映射 `UXS_STATUS_MODE`→`SHELLKIT_STATUS_MODE`）
- `uxs list --full` 的子命令列改准了：`sys-cmd`/`clash`/`multi-net` 现在报的是模块**真实**支持的子命令（此前报的是启发式兜底列表，例如 `sys-cmd` 的 `all status uninstall`）。起因是 i18n 迁移把几处中文「用法: …」错误文案译成了英文，`module_subcommands` 的锚点匹配（取第一行含 `用法:` 的行）因此命中了真正的用法行而不是错误提示行。行为基线已按新输出重采并更新登记（Linux 基线另用 `debian:12` 容器重采核对，逐字节一致）
- `vendor/shellkit/` 刷新到 **0.16.0**（原副本停在 Stage 1 的快照，落后上游 74 个提交），入库清单 `vendor/shellkit.sha256` 同步重生成（52 个文件）。随副本带进来两处**行为修正**，unix_script 直接受益：
  - `http_github_release_asset` 在「既无 jq 也无 python3」的兜底路径上，原来用贪婪的 `.*` 抓 `browser_download_url`，抓到的是**最后一个**资产的 URL（要 x86_64 却可能给 arm64）⇒ 改为先按逗号拆成一条条资产、再取第一条匹配的
  - `ver_cmp`/`ver_gt` 对非法版本串原来返回 0（等于「判相等」，`ver_gt "invalid" "1.0"` 会判真 ⇒ `check_for_update` 误报「有更新」）⇒ 改为返回 2（用法错），布尔谓词仍判否

## [1.21.0] - 2026-09-20

### 修复
- `bootstrap.sh` 无参数模式尾部崩溃：`$INSTALL_DIR，` 全角逗号紧跟变量，C locale 下 bash 把多字节字符吞进变量名报 unbound variable（2026-09-20 实机报障复现）；全库扫掉同类 21 处（bootstrap/install.sh/lib 与 12 个模块的 `$var，`/`$var（` 写法统一加 `${var}` 花括号；mongodb 文档中转义字面量 `el\$releasever` 刻意保留）
- macOS 菜单/状态查询弹 sudo 密码（实测最多连弹两次）：`service_is_active` 的 darwin 分支与 wireguard status 改 `sudo -n`（凭据已缓存则真查，否则静默按未运行处理，绝不弹窗）；uptime-kuma status 的 `sudo docker ps` 去 sudo（docker CLI 走 socket 本无需提权）——status 查询永不弹密码

### 变更
- 新增 lib helper `install_systemd_unit <unit-name>`（stdin 读 unit 内容 → 写入 `/etc/systemd/system/` → 自动 daemon-reload），7 个模块的手写「`sudo tee` + reload」模式收敛（openlist、node_exporter、gitea、prometheus、frp、nat、clash）；OS 兜底探测提取为 `_uxs_os_type` 与 `uxs_svc` 共用
- `uptime-kuma` 声明 `REQUIRES=docker`：安装时框架自动先装缺失的 docker（与 harbor 同款），不再只报错提示手动安装
- 7 个模块 status 补 `emit_version`（tailscale、ollama、openlist、wireguard、atuin、minikube、zsh_setup）——`--status-json` / 菜单状态批查的 VERSION 列补全；工具集合/配置类模块（modern-cli、terminal 等）无单一版本语义，刻意不加

## [1.20.0] - 2026-09-20

### 新增
- 工具批次③（模块 73→78，services 28→33）：
  - `mariadb` MariaDB 数据库（MySQL 兼容分支；检测到 MySQL 时警告 3306 端口冲突）
  - `mongodb` MongoDB 文档数据库（仅 Linux；官方 GPG key + TUNA 镜像仓库，mongodb-org 8.0，Deb 系按代号白名单）
  - `podman-desktop` 容器/K8s 桌面管理台（macOS brew cask；Linux Flatpak/flathub）
  - `incus` 系统容器/虚拟化管理（LXD 社区分支，仅 Linux；Deb 系 Zabbly 稳定仓，RHEL 系发行版/EPEL 包）
  - `nomad` HashiCorp 工作负载编排（Linux GitHub release zip；macOS brew）

### 变更
- 平台动词收敛 Phase 3 落地：`uxs_svc` 新增 `daemon-reload`（免 unit 参数）/ `disable-now` / `is-enabled` / `list-unit-files`（后两者只读直跑），26 个模块的手写 `systemctl` 全量迁移到 `uxs_svc`——统一 `--dry-run` 语义与参数校验（fail2ban、nginx、cockpit、docker、postgres、redis、grafana、caddy、certbot、tailscale、webmin、1panel、casaos、sys-setup、ollama、clash、nat、ufw、ddns-go、gitea、node_exporter、openlist、prometheus、wireguard、frp、mysql）
- `run_submenu` 清屏加 TTY 守卫：非终端环境（管道驱动/输出捕获）不再输出 clear 转义序列

### 修复
- `uxs_svc` 的 OS 护栏告警改走 stderr、`OS_TYPE` 未初始化时内联 `uname -s` 兜底判定——机器模式（`UXS_STATUS_MODE=machine`）的 stdout 不再被污染，`STATE=` 首行契约稳定；刻意不调 `detect_os()` 兜底：wireguard 等模块以自有实现遮蔽了同名函数，其版本对 apk/pacman/zypper 系统会 `exit 1`，函数内 exit 无法被 `|| true` 拦截
- ops-kit 依赖计数变量与库内数组变量同名，触发新版 shellcheck SC2178/SC2128 告警
- `mysql` 服务名探测重复调用两次 `list-unit-files`，合并为一次
- `wireguard` `wg-quick@${interface}.service` unit 参数补引号（含特殊字符的接口名不再碎裂）
- `caddy` apt 安装路径手写 `apt-get update` 收敛到 `pkg_update`

## [1.19.0] - 2026-08-30

### 新增
- 容器工具批次②（模块 66→73，services 23→28、dev-tools 18→19）：
  - `buildah` OCI 镜像构建工具（仅 Linux，PLATFORMS=linux；macOS 无本地容器存储）
  - `skopeo` 镜像搬运/检查工具（纯 registry 客户端，全平台可用）
  - `kind` Docker 内本地 Kubernetes 集群（REQUIRES=docker；Linux GitHub release 二进制 / macOS brew）
  - `k3s` 轻量级 Kubernetes（PLATFORMS=linux；get.k3s.io 官方脚本，--write-kubeconfig-mode 644）
  - `harbor` 自托管镜像仓库（PLATFORMS=linux，REQUIRES=docker；offline installer 到 /opt/harbor，http 模式，admin 密码非交互随机生成一次性回显）
  - `mysql` MySQL 数据库服务端（Linux 发行版仓库三段回退，服务 enable-now；补齐库内只有 postgres/redis 的缺口）
  - `frp` 内网穿透 frps/frpc（GitHub release 二进制；Linux 附 systemd unit 默认不启用 + /etc/frp 完整配置样例不覆盖）

## [1.18.0] - 2026-08-30

### 新增
- 容器工具批次①（模块 61→66，services 21→23、dev-tools 15→18）：
  - `podman` 无守护进程容器引擎（rootless；Linux 系统仓库含 podman-compose，macOS brew + podman machine 交互初始化），`mirror`/`unmirror` 写 containers 原生 registries 配置实现 docker.io 国内加速；刻意不装 podman-docker 避免与 docker 模块冲突
  - `containerd` 容器运行时（`ctr` 随附）+ `nerdctl` Docker 兼容 CLI（Linux 系统仓库缺包时回退 containerd.io，nerdctl 走 GitHub release；macOS brew 仅 CLI——宿主无法运行 Linux 容器，status 标注 cli-only）
  - `kubectl` Kubernetes 命令行客户端（Linux dl.k8s.io 官方稳定版二进制，macOS brew；卸载默认保留 ~/.kube）
  - `k9s` Kubernetes 终端管理面板（Linux GitHub release 二进制，macOS brew；与桌面版 k7s 互补）
  - `helm` Kubernetes 包管理器（Linux get.helm.sh 官方 tarball，版本经 GitHub API 获取避开 raw.githubusercontent；macOS brew）

## [1.17.0] - 2026-08-29

### 新增
- **平台可见性过滤**：`.manifest` 新增 `PLATFORMS` 声明（linux/darwin，缺省全平台），16 个受限模块补声明；不适用模块默认从**所有出口**隐藏（`--list` / `--list-modules` / `--list-categories` / `search` / 交互菜单（bash 与 fzf）/ 卸载菜单 / `--status` / `--status-json` / `export`）；直接安装不适用模块被框架拦截并给出解释与恢复指引；`apply` profile 跳过本机不适用行（profile 可跨机携带）；`UNIX_SCRIPT_SHOW_ALL=1` 恢复全量显示；绕过入口直调模块时内部平台检查仍生效（纵深防御）

### 修复
- `disk` 就绪分支不再输出 `VERSION=n/a`（此前在预装 parted 的环境拼成 `disk:installed:n/a` 污染 `--status-json`）
- `nerd-font` 两处 `A && B || C` 改 if/else（CI shellcheck 版本报 SC2015）

## [1.16.0] - 2026-08-29

### 新增
- 终端配置增强批次（模块 58→61，dev-tools 12→15）：
  - `terminal` 一键终端全家桶编排：zsh → zsh_setup → modern-cli → nerd-font → atuin，幂等可重跑，`UXS_CONFIG_EXCLUDE` 裁剪环节
  - `atuin` SQLite 化 shell 历史（全量模糊搜索/跨机端到端加密同步；默认纯本地，`UXS_CONFIG_SYNC=1` 开同步，自动 `atuin import auto` 迁移旧历史）
  - `nerd-font` 终端图标字体安装器（macOS brew cask / Linux ~/.local/share/fonts；远程/无头机自动提示跳过——字体由本地终端渲染）
- modern-cli 扩展：+tealdeer（`tldr` 命令例子速查，官方二进制回退）+direnv（目录级 .envrc 自动加载，extras 独立标记块兼容老 rc）

### 修复
- `zsh_setup` 补 `install` 非交互默认入口——此前 `.manifest` 声明 `DEFAULT_ACTION=install` 但模块无该子命令，`./install.sh zsh_setup` 必报"未知命令"退出 1；同时支持 `UXS_CONFIG_FRAMEWORK/THEME`，`EXPORTABLE=framework,theme` 接入 profile 复现
- `uxs_with_timeout` 参数护栏（缺参数/非法秒数 rc=2；秒数 0 直通对齐 GNU timeout）

## [1.15.0] - 2026-08-29

### 新增
- 管理面板批次①（4 个新模块，服务类 17→21）：`1panel`（官方 v2 脚本，透传 `PANEL_*` 非交互安装，info/update 子命令）、`btpanel`（宝塔面板，纯净度预检；`en` 子命令装 aaPanel 国际版）、`webmin`（官方 APT/YUM 仓库直连安装，不依赖 GitHub）、`casaos`（家庭云面板，80 端口冲突预检）

## [1.14.0] - 2026-08-29

### 新增
- `uxs_with_timeout` 可移植超时护栏（perl fork+alarm，rc=124 对齐 GNU timeout）
- `search <关键字>` 命令行模块搜索（名称/别名/描述，多关键字 AND；机器模式 TSV，无匹配退出 1）
- 新手引导：`.manifest` 新增 `NEXT_STEPS` 字段，安装成功后打印「下一步」提示；bootstrap 尾屏精简
- `uxs_func_with_timeout` 函数级超时 + 批查子进程整体 30s 封顶（`UXS_STATUS_MODULE_TIMEOUT`）

### 修复
- `--status-json` 并行批查提速（串行 2 分钟级 → 秒级，实测 93.3s 的 `docker info` 挂起已封顶），单模块故障恒定输出 `:unknown` 不再截断
- ufw status 三级降级链——sudo -n 探测 + systemctl 兜底，杜绝无 TTY 静默中止（顺带修存量 `*active*` 误匹配 inactive）
- doctor 无 TTY 时 sudo 检测按跳过处理；macOS 缺 os-release 降为 INFO
- dry-run 压制 Homebrew auto-update 网络副作用（HOMEBREW_NO_AUTO_UPDATE=1）

## [1.13.0] - 2026-08-29

### 新增
- **支持矩阵联动**：`scripts/support_matrix.sh` 解析 ci.yml 矩阵渲染「支持的操作系统与 CI 状态」表格进 README，`support-matrix` 任务在 main 上自动刷新状态列（最新 run 的 job 结论，[skip ci] 防循环）
- **换源矩阵升级落地（sys-setup，补 v1.11.2/v1.12.0 缺失的 #54）**：sys-setup platform 拆分为 `platform/{debian,rhel,suse,arch,alpine}.sh`（`plat_mirror_preview/apply` + `plat_autoupdate` 接口），AlmaLinux/Rocky/Fedora/openEuler/Anolis 自动换源（镜像站按发行版固定：almalinux/anolis→阿里云、rocky→USTC），deepin/uos 新增，换源前预览确认 + 非交互跳过；arch aarch64 路径修复。注：#54 曾误合入堆叠基底分支而未进 main，本版经 PR #58 救援落地

### 变更
- **CI 容器矩阵换血**：移除 Ubuntu 20.04/22.04、Debian 11、CentOS 7；新增 Ubuntu 26.04；openSUSE Tumbleweed 替换为 Leap 15.6（滚动版上游源持续超时）；国产化 checkout 在 merge ref 已删时回退拉 head 分支
- **ops-kit 单测去 python3 依赖**：`--json` 校验在无 python3 的精简容器回退结构校验（修 #56 引入的容器腿红）

## [1.12.0] - 2026-08-28

### 新增
- **ops-kit 运维工具箱（sys-tools/ops-kit，仅 Linux）**：一站式日常运维，四组子命令——`inspect` 聚合巡检（磁盘空间/SMART 总评/systemd 失败单元/journal 占用/SSH 基线/公网监听/待更新/登录失败，✅⚠️🔴 分级 + 汇总行，`--json` 机器可读，依赖缺失降级"跳过"不中止）；`log` 日志运维（journal 占用概览、`vacuum` 清理、`rotate` 按内置模板生成 logrotate 条目）；`svc` systemd 服务运维（失败单元排查含 journal 尾行、日志查看、启停透传）；`audit` 安全基线自查（SSH 配置核对/公网端口清单/待更新计数，只读并指路 sys-setup ssh / ufw / unattended）。写操作三重护栏：显式参数必填 + 非交互终端拒绝 + 交互 yes 确认，全局 `--dry-run` 支持。主菜单新增子菜单入口（系统工具 → 运维工具箱）。模块数 53 → 54

## [1.11.2] - 2026-08-28

### 修复
- **disk 模块无法经统一入口调用（v1.10.0 起的别名遮蔽）**：`./install.sh disk` 实际落到 disk-usage——其别名 `disk` 在注册表序中先于 disk 模块的正式名命中（`registry_resolve_alias` 单趟逐模块「先比正式名再比别名」，序在先的模块可凭别名遮蔽后续模块名）。三处根治：disk-usage 别名收窄为 `du, disk_usage`（disk 模块冗余的自名别名一并移除）；`registry_resolve_alias` 改为「正式名优先、别名回落」两段解析；routing 阶段新增两条断言（全仓库别名不得与其他模块正式名冲突 + disk/du 解析回归）

## [1.11.1] - 2026-08-28

### 新增
- **磁盘健康诊断升级（sys-tools/disk）**：`disk smart` 从原样输出 smartctl 升级为逐项判读——无参数全盘概览与单盘详情均给出分级结论（✅健康/🟡注意/🔴危险/未知），ATA 判读重映射/待定/不可纠正扇区、NVMe 判读介质错误/备用空间/寿命耗用，机器模式输出 `STATE`/`EXTRA`，SMART 自动探测失败（SAT 层提示）时自动以 `-d ata` 重试；新增 `disk scan` 盘面坏块只读扫描（badblocks 不写盘，实时进度、耗时预估、坏块 LBA 清单与备份/换盘建议）

### 修复
- **disk 护栏拒绝时不再一句笼统话**：`format`/`partition`/`wipe` 等破坏性操作被"使用中"护栏拒绝时，逐条列出具体占用（哪个分区已挂载、哪个是 LVM PV 及其 VG 名、哪个被激活的内核 DM/RAID 持有）与对应解除方法；并解锁死锁——此前旧 LVM PV/swap 残留签名既挡住 format 也挡住能解除它们的 `wipe`，只能手敲 `pvremove`。现 `wipe` 在设备无挂载、无激活占用（内核 holder 判定）时允许清除旧签名；挂载与激活占用仍硬拒绝。顺带补上 disk 模块缺失的 source 守护（单测无法复用纯函数）
- disk 模块两处 shellcheck 0.9 存量报错：`cmd_status` 局部变量与 lib/common.sh 数组同名触发 SC2178/SC2128（改名 miss_tools）；`_disk_format_device` 的 `A&&B||true` 写法触发 SC2015（改 if 形式，行为不变）

## [1.11.0] - 2026-08-28

### 新增
- **disk-usage top 深度下钻 + 交互模式**：`--depth` 一条命令看多层大目录，终端下智能进入交互（序号下钻/`u` 上层/`c` 改数量/`q` 退出），管道与 CI 自动退化为纯输出；`--min-size` 过滤出 M/G 级大条目。顺带修复：含空格路径显示截断、隐藏目录（`~/.cache` 等）漏统计、`sort -h` 跨平台兼容问题；大文件榜改为跟随 `top <路径>` 参数

## [1.10.0] - 2026-08-28

### 新增
- **磁盘管理工具箱（sys-tools/disk）**：列盘 / GPT 分区 / 格式化（ext4·xfs·vfat·exfat·ntfs）/ 挂载·卸载 / fstab 持久化（UUID + 写前备份 + `mount -a` 验证回滚）/ SMART 健康 / 擦除签名（wipefs）；「新盘一键上线」向导（分区→格式化→挂载→fstab 一步到位）；主菜单新增子菜单入口（系统工具 → 磁盘管理）。严格护栏：根盘/启动盘/EFI/swap 及其所在整盘、使用中设备硬拒绝；破坏性操作仅限交互终端且需手动输入完整设备名确认，无 `--yes` 绕过

### 修复
- **换源不彻底（Ubuntu 24.04+/Debian 13 deb822）**：`sys-setup mirror` 只重写 `/etc/apt/sources.list`，而新世代的发行版源实际在 `/etc/apt/sources.list.d/ubuntu.sources`（deb822），导致新旧源并存——同一批索引重复下载、`security.ubuntu.com` 官方源残留、`apt modernize-sources` 提示；现优先重写 deb822 主文件（含 `Signed-By`，security 套件走清华），并停用其余仍指向发行版归档的源文件（重命名为 `.bak.<时间戳>`，apt 自动忽略、可随时改回）；`status` 的镜像检测同步覆盖 `sources.list.d`（此前即使已换源也误报「默认源」）
- **--dry-run 假预览**：`UNIX_SCRIPT_DRY_RUN` 此前无任何模块消费（`dry_run_exec/dry_run_sudo` 零调用），预览模式会真实执行安装，且 `require_sudo` 在无 TTY 时直接报错退出；现 `require_sudo` 在 dry-run 下短路跳过授权，并以同名函数遮蔽 `sudo`（各模块 source common.sh 时自动生效），apt/systemd/写 /etc 等全部 root 操作降级为 `[dry-run]` 打印——无 TTY 环境也可安全预览。注意：少数非 sudo 的用户级操作（如克隆到家目录的工具安装）仍会实际执行，`--help` 已注明

## [1.9.0] - 2026-08-28

### 新增
- 交互菜单双轨重构：fzf 模糊搜索/TAB 多选/README 预览（`UXS_MENU=fzf|bash` 强制切换，无 fzf 自动降级）
- bash 分类两级菜单：状态图标、模块描述、`1,3,5-8` 多选、`/关键字` 过滤
- did-you-mean：未知模块名给出编辑距离建议，不再倾倒模块清单
- `.manifest` 新增 `DESC` 字段（描述单一数据源），`--list-modules` 追加描述列
- 安装状态并行批查 + TTL 跨进程缓存（`UXS_STATUS_CACHE_TTL` / `UXS_STATUS_JOBS`），全量查询 5.4s → ~2s、二次进入秒开
- bash/zsh 补全改为注册表驱动动态生成（新增模块自动进补全）

### 修复
- **子菜单入口分发崩溃**：菜单按 `manage_<HAS_SUBMENU>` 动态分发入口函数，但 sys-setup / dev-mirror / multi-net / process_manager_tool 四个模块的入口函数名与模块名不一致（下划线/缩写），菜单选中即在 `set -e` 下 `command not found` 整体退出；现入口函数名与模块名严格对齐，`menu_exec_actions` 增加 `declare -F` 兜底（缺失时明确提示而非崩溃），CI 增加全量 HAS_SUBMENU ↔ `manage_*` 一致性断言
- 敲错模块名静默失败：`set -e` 下别名未命中导致命令替换失败直接退出，「未知模块」错误从未输出；现输出错误 + did-you-mean 建议
- 弱网环境启动菜单长时间卡顿（GitHub API 请求无超时；现默认 connect 5s / max 10s，`UXS_CURL_TIMEOUT` 可覆盖）
- 补全文件硬编码清单落后注册表 4 个模块（certbot / code-lint / disk-usage / nat）

## [1.8.0] - 2026-08-15

### 新增
- **模块依赖图（阶段 E）**：manifest 新增 `REQUIRES` 字段；`lib/deps.sh` 提供 `resolve_deps`/`topo_sort_all` + 循环依赖检测；安装时自动先装缺失依赖（拓扑序）；`--no-deps`/`UNIX_SCRIPT_NO_DEPS=1` 跳过；`--list-modules` 对有依赖的模块追加 `requires:` 列。minikube 声明 `REQUIRES=docker`
- **配置复现 / profile（阶段 D）**：`lib/profile.sh` 提供 `export_profile`/`apply_profile`；`./install.sh export|apply [--force|--dry-run]` 导出/应用可 git 的纯文本 profile；manifest 新增 `EXPORTABLE` 字段；apply 透传 `UXS_CONFIG_<KEY>` 给模块 install。bun 为 pilot（`EXPORTABLE=registry` + `UXS_CONFIG_REGISTRY`）
- **健壮性地基**：全仓库启用 `set -euo pipefail`；`UXS_DEBUG=1` 透出库内静默 stderr；`lib/common.sh` 新增 `github_latest_tag`（jq 优先 + grep 回退）、`github_release_asset_url`、`verify_sha256`、`uxs_stderr`
- **CI 强制 nounset 门禁**：routing 阶段对每个模块的 status/help 在 `bash -u` 下重跑，防止未定义变量引用静默回退

### 变更
- **去特判化**：shutdown_timer / process_manager_tool 改为符合统一接口（install/uninstall/status/help），删除 install.sh、lib/status.sh、lib/menu.sh、lib/submenus.sh 中 7 处硬编码特判；`dispatch_module`/`dispatch_module_or_passthrough` 改用 `registry_entry_script`（修复原先硬编码 `install.sh` 的潜在 bug）
- **5 个模块补齐 uninstall**：multi-net（≈clear）、sys-cmd（只读 no-op）、docker-image（导出器 no-op）、sys-setup（删 drop-in + 列备份）、zsh_setup（框架卸载 + 清配置）
- **bootstrap 强制同步安全**：`reset --hard` 前对有本地改动的工作区创建 `git stash create` 备份并给出恢复命令，与 `do_self_update` 的 clean-tree 纪律对齐
- **架构检测**：新增 `ARCH_TYPE_LOWER`（统一小写）供新代码使用，`ARCH_TYPE` 保留兼容

### 修复
- **bash 3.2 多字节变量名 bug**：`$var` 紧邻全角字符（如 `）`）时 bash 3.2（macOS 默认）会把多字节吞进变量名导致值丢失；全仓库 121 处改用 `${var}` 花括号
- **wireguard status**：status 路径原先未定义 `$OS`（Linux 上误报 stopped）；修复中曾补调 `detect_os`，但该函数对 apk/pacman/zypper（Alpine/Arch/openSUSE）会 `exit 1` 反致 status 中止——最终改为直接取 `uname -s`，status 绝不因平台不支持而 exit 非零
- **disk-usage status**：裸调 `free`（极简容器无 procps）与 GNU `df --output/-x`（Alpine BusyBox df 不支持）均会中止；改为 `command_exists` 守卫降级 + GNU df 失败回退 plain `df -h`
- **zsh_setup 框架脚本路径**：frameworks/*.sh 的 `source .../lib/common.sh` 路径错误（多了一层 `../`），set -e 下会中止

## [1.7.2] - 2026-08-07

### 新增
- **status 输出契约（双轨）**：所有 52 个模块的 `status` 子命令支持环境变量 `UXS_STATUS_MODE=machine`，输出规范字段 `STATE=`/`VERSION=`/`EXTRA=`（无颜色无 emoji），人类模式默认输出与之前逐字一致
- **状态码有限集**：`not_installed` / `installed:running` / `installed:stopped` / `installed` / `configured` / `not_configured` / `n/a`
- **status 辅助函数**：`lib/common.sh` 新增 `emit_status`/`emit_version`/`emit_extra`/`uxs_is_machine_mode`，供模块作者统一输出
- **机器模式查询 API**：`lib/status.sh` 新增 `module_status_machine()`/`module_status_raw()`，供 status-json / 后续 health / export / apply 复用
- **CI status 契约校验**：`tests/ci_run.sh` routing 阶段新增 `check_status_contract`，校验每个模块 machine 模式首行是合法 `STATE=`（含 P5 特殊模块覆盖）
- **deskflow macOS 支持**：`sys-tools/deskflow` 增加 Homebrew cask 安装路径（`brew tap deskflow/tap` + `brew install --cask deskflow`），平台支持 Linux + macOS

### 变更
- **重写 `show_status_json`**：删除 7 层中文关键词 if-grep 猜测，改为读规范 `STATE=` 字段；输出格式向后兼容（`module:state[:version]`）
- **52 模块 status 迁移**：services/17 + essentials/6 + dev-tools/12 + ai-tools/3 + sys-tools/12 + P5/2 全部改用 `emit_status`，人类模式抽样字节比对一致

### 修复
- **`module_status_machine` P5 分支**：补齐 `UXS_STATUS_MODE=machine` 前缀（与 `module_status_raw` 对称），避免 P5 模块（shutdown_timer/process_manager_tool）返回空状态
- **deskflow SC2015**：`uninstall_deskflow_macos` 里 `A && B || C` 改为 `if` 结构，修复 almalinux-9（shellcheck 0.10.0）CI 静态检查

### 文档
- **AGENTS.md**：新增状态码表和 `UXS_STATUS_MODE` 机器可读 status 协议说明
- **README.md**：全面升级（核心特性、命令选项表格、52 模块按分类列表含别名/平台、AI agent 工作流指引）

## [1.7.1] - 2026-08-05

### 变更
- **目录结构重构**：52 个模块从根目录平铺迁移到分类子目录（`services/`、`essentials/`、`dev-tools/`、`ai-tools/`、`sys-tools/`），根目录从 ~70 项精简到 ~15 项
- **框架路径解析**：`registry.sh` 新增 `PHYSICAL_PATH` 字段和 `registry_path()` API，支持嵌套目录的模块发现与调度
- **杂项脚本归拢**：`check_issues.sh`、`setup_project_shortcuts.sh` 等移入 `scripts/`
- **删除 `npm-mirror` 兼容别名**：不再路由到 `dev-mirror`，直接使用 `./install.sh dev-mirror`
- **删除 `FEATURE_ENHANCEMENT_SUMMARY.md`**（历史文件，信息已在 CHANGELOG 中）
- **模块数更新**：51 → 52（code-lint 纳入 git 跟踪）

## [历史遗留] 曾误编号为 1.8.0（未发布）- 2026-08-05

> 注：该节原标为 `[1.8.0]`，但该版本号从未打 tag 发布（tag 序列为 …v1.6.2 → v1.6.3 → v1.6.4 → v1.7.0…），
> 且 v1.6.3/v1.6.4 在本文件中无独立条目。按内容（38→48 模块、scaffold、doctor 等）推断对应
> v1.6.3/v1.6.4 时期的变更，现重命名以免与真实发布的 [1.8.0]（2026-08-15）冲突。

### 新增
- **10 个新模块**（38 → 48）：nginx、caddy、certbot、redis、postgres、prometheus、grafana、gitea、ufw、restic
- **模块脚手架命令**：`./install.sh scaffold <name>` 一键生成新模块模板（含 .manifest、install.sh、README.md）
- **环境诊断命令**：`./install.sh doctor` 检查 Bash 版本、必要工具、包管理器、磁盘空间、网络连通性、sudo 权限
- **`--list-categories` 命令**：按分类列出所有模块
- **`--dry-run` 预览模式**：仅打印将执行的操作，不实际执行（`./install.sh --dry-run docker`）
- **`completions` 子命令**：`./install.sh completions` 一键安装 Tab 自动补全到 shell 配置
- **Bash / Zsh 自动补全**：`completions/uxs.bash` 和 `completions/uxs.zsh`，支持模块名和子命令补全
- **GitHub Issue 模板**：Bug 报告 + 功能建议模板
- **GitHub PR 模板**：含变更类型、测试矩阵、关联 Issue
- **`.shellcheckrc`**：项目级 shellcheck 配置（统一排除 SC2034/SC2317/SC2329）

### 变更
- **重构 `uninstall.sh` 为注册表驱动**：去掉硬编码模块列表，自动发现所有 .manifest 模块，新增模块无需手动修改卸载脚本

### 文档
- 补全 5 个模块的 README：ddns-go、k7s、node_exporter、wireguard、zsh_setup

## [1.6.2] - 2026-08-01

### 修复
- **bootstrap 无参数不再进交互菜单**：`curl|bash` 无参数时改为更新仓库 → 确保 uxs → 打印 `--status-json` 状态摘要 → 显示使用提示 → 退出。不再触发"检测到非交互环境"警告。

## [1.6.1] - 2026-08-01

### 新增
- **sys-cmd 模块**：系统诊断命令集（cpu/mem/port/ports/disk/du/net/top/logs/all），纯函数封装，自动适配 Linux（ss/netstat/ps/free）与 macOS（lsof/ps/vm_stat/sysctl）。
- **交互菜单版本信息**：菜单头部显示当前版本 + 后台检查远端版本，有更新时醒目提示。
- **菜单管理段 `c) 检查更新`**：显示版本对比，有更新时可一键 `do_self_update`。
- **bootstrap 自动安装 uxs**：`curl|bash` 无参数时自动安装全局命令 uxs 到 `~/.tools/bin`。

### 修复
- **bootstrap `set -u`**：去掉 `set -u`，修复 `curl|bash` 管道模式下偶发 `unbound variable` 报错。

## [1.6.0] - 2026-08-01

### 新增
- **deno 模块**：Deno 运行时（包装 deno.land/install.sh，macOS 优先 brew）
- **pnpm 模块**：Node.js 包管理器（包装 get.pnpm.io/install.sh，macOS 优先 brew）
- **go 模块**：Go 语言环境（官方二进制 tarball，macOS 优先 brew）
- **rust 模块**：Rust 语言环境（rustup 安装器，macOS 优先 brew install rustup）
- **pi 模块**：Pi AI 编程代理框架（pi.dev，多模型/可扩展）
- **dev-enhance 模块**：开发工具增强（Neovim+LazyVim / git 增强 delta diff 高亮 / tmux 配置+tpm）
- **modern-cli 模块**：现代 CLI 工具集（bat/eza/ripgrep/fd/fzf/zoxide/starship + shell 集成）
- **AI agent 友好**：`AGENTS.md`（AI agent 使用说明）+ `--list-modules`（TSV 机器可读模块清单）+ `--status-json`（key:value 状态）+ `NO_COLOR` 环境变量支持
- **模块子命令透传**：`install.sh bun mirror`、`install.sh clash start` 等
- **新服务器一键配置教程**：`docs/NEW_SERVER_GUIDE.md`
- **bun 国内镜像加速**：`bun mirror` / `bun unmirror` 子命令

### 变更
- **macOS brew 优先**：rust/go/node_exporter/dev-tui 在 macOS 上优先用 brew 安装（统一版本/服务/卸载管理）
- **清理 docs/superpowers**：移除无引用的设计笔记遗留
- **CI 排除 SC2317/SC2329**：status 函数间接调用导致的 shellcheck 误报

### 修复
- bootstrap.sh `old_ver` 初始化防御（curl|bash 管道模式偶发 unbound variable）
- bun status registry 解析改用 Parameter Expansion（跨平台兼容 macOS BSD sed）

## [1.5.1] - 2026-08-01

### 新增
- **`bun` 模块**：安装 Bun（JavaScript/TypeScript 运行时与工具链），包装官方脚本 `bun.sh/install`（macOS 优先 brew），用户态安装无需 sudo；接入主菜单开发环境段（选项 19）。
- **Bun 国内镜像加速**：`bun mirror` 一键配置淘宝 npmmirror（写入 `~/.bunfig.toml` + 清缓存），`unmirror` 还原官方源，`status` 显示当前 registry。跨平台实现（awk 重建 `[install]` 段，兼容 macOS BSD 与 Linux GNU sed）。

### 变更
- **4 个遗留模块统一为标准子命令接口**（`install/uninstall/status/help`）：node_exporter、ddns-go、zsh_setup、wireguard。卸载/状态逻辑从 `install.sh` 搬入各模块，删除 `install.sh` 中 178 行内联代码（8 个搬走的函数 + manage_wireguard 子菜单）；`ci_run.sh` 将这 4 个模块从 legacy_mods 移入 new_mods，至此全部 24 个模块统一走标准测试。
- **审计修复**：README 与 show_usage 模块名列表补齐 `docker-image`；CHANGELOG 按 Keep a Changelog 规范重组（版本严格降序）；ci_run.sh "9 模块"过时标签改为动态断言；minikube `print_*` 别名迁移为 common 的 `info/success/warn/error`（全库命名统一）。

### 修复
- **修复 `curl|bash` 无参数时菜单卡死/刷屏的 bug**：stdin 来自管道（非 TTY）时，`interactive_main` 的 `read` 收到 EOF 导致无限循环。现改为检测非 TTY 无参场景，优雅打印帮助+使用提示后退出 0，并引导用户「带参数运行」或「先 clone 再交互运行」。
- **`bootstrap.sh` 完善幂等与日常使用提示**：更新分支增加版本号对比（显示「已是最新 / 已更新 X→Y」）；重写「日常使用」提示，明确「首次与更新同一条 `curl|bash` 命令」+ 常用非交互参数速查。
- README 新增「日常使用（幂等）」小节。
- `install.sh` show_usage 模块名列表补齐 `dev-mirror`。

## [1.5.0] - 2026-07-31

### 新增
- **`docker-image` 模块**：从公网拉取 Docker 镜像并导出为 gzip 压缩 `.tar.gz`（离线分发/备份）；交互式逐步引导（镜像名→目录→文件名），支持批量循环、本地已有时询问、导出摘要（digest/大小/耗时）；接入主菜单（选项 27）。
- **`uxs` 全局命令**：`install.sh cli` 将脚本库安装为全局命令 `uxs`（位于 `~/.tools/bin`，自动配置 bash/zsh/fish 的 PATH），之后可在任意目录 `uxs docker-image` / `uxs --status` 等；`install.sh uninstall-cli` 卸载。

## [1.4.0] - 2026-07-31

### 新增
- **`dev-mirror` 模块**：开发换源加速统一入口，覆盖 npm（+ yarn/pnpm）、Go（GOPROXY）、Rust（cargo）、Python（pip）四大生态；每生态内置多个国内镜像（默认推荐：淘宝/goproxy.cn/清华/清华），支持交互选择、`install all default` 一键批量、自定义 URL；写用户级配置无需 sudo；接入主菜单（选项 15）、状态页、卸载菜单、非交互 CLI。

### 变更
- **合并并删除 `npm-mirror` 模块**：其能力已并入 `dev-mirror` 的 npm 分支。`install.sh npm-mirror` 别名保留以向后兼容（路由到 dev-mirror）。

### 修复
- 修复 CI ubuntu 静态检查（shellcheck 0.8.0）报错：`lib/common.sh` SC2002（useless cat）、`check_dependencies.sh` SC2086（未引用变量）。本地 0.11.0 不报，CI ubuntu 0.8.0 报，已用 docker 复现并验证修复。

## [1.3.1] - 2026-07-31

### 新增
- **一键安装引导脚本 `bootstrap.sh`**：无需手动 clone，`curl -fsSL .../bootstrap.sh | bash` 一行命令即可下载并启动安装菜单；自动克隆到 `~/.local/share/unix_script`，再次运行自动 `git pull` 更新；支持透传参数（`bash -s -- docker`）。
- **`npm-mirror` 模块**：npm/yarn/pnpm 换源加速（默认淘宝 npmmirror），支持腾讯/华为/官方/自定义源，一键切换或还原；接入主菜单（选项 15）、状态页、卸载菜单。

### 变更
- README 与代码中的仓库克隆地址统一改为 HTTPS（原 SSH 地址外部用户无法 clone）。
- `do_self_update` 的重新克隆提示改为 HTTPS 地址。

### 修复
- routing 测试 `install.sh update` 断言不再依赖工作区是否 clean（改用 `</dev/null` 取消 + 对比 HEAD 前后），根治间歇性误报。

## [1.3.0] - 2026-07-31

### 新增
- **远端版本监测与更新提示**：
  - `install.sh` 启动时自动检查 GitHub 最新 release，有新版本在顶部提示（仅提示，不自动改动）。
  - 新增 `check-update` 子命令：主动检查远端版本。
  - 新增 `update` 子命令：安全检查（git 仓库 / origin / 干净工作区 / 非 detached）+ 确认后 `git pull`。
  - 新增 `lib/common.sh` 公共函数：`get_local_version` / `version_gt` / `check_for_update` / `print_update_hint` / `do_self_update`。
  - 环境变量 `UNIX_SCRIPT_NO_UPDATE_CHECK=1` 可关闭启动自动检查。

## [1.2.0] - 2026-07-31

### 新增（吸纳自 origin/main 的独立模块）
- **`minikube/`**：本地 Kubernetes 开发环境（kubectl + minikube）。
  - 纳入 install / check / smoke_test / README 全部文件。
  - 统一为 `source lib/common.sh`（适配别名保留内部 `print_*` 调用），新增 install/uninstall/status/help 子命令分发。
  - 支持 `--yes` 非交互与 `--driver` 驱动选择。
- **`deskflow/`**：键鼠共享（Flatpak，仅 Linux 图形环境）。重写为 common 风格 + 子命令分发 + README。

### 集成
- 主菜单接入 minikube（开发环境，选项 8）与 deskflow（系统工具，选项 11），菜单编号重排。
- 状态页、卸载菜单、`dispatch_module`、`--list`、CI routing 测试同步更新（覆盖 11 个模块）。

### 合并 origin/main（冲突解决）
- 与 origin/main 的扁平化重构（根脚本、`linux/`+`macos/` 双目录、`common/`、迁移文档）整合。
- **以本分支为基底**：保留子目录结构与 `lib/common.sh`，全部冲突（install.sh 内容冲突、7 个 modify/delete、5 个 add/add）按本分支版本解决。
- 远端扁平化文件（`main.sh`/`pm.sh`/`linux/*`/`macos/*`/`common/*`/`MIGRATION_*` 等 42 个）不纳入本分支。
- Docker 镜像换源采用本分支的 `registry`/`mirror` 子命令（不采用远端的 `docker/change_registry.sh`）。

## [1.1.0] - 2026-07-30

### 新增
- **公共函数库** `lib/common.sh`：统一颜色、打印函数（`info/success/warn/error/header/menu`）、平台/架构检测、包管理器检测、权限检查、依赖检查、IP/版本号获取、服务管理封装（systemd/launchd）。
- **新服务模块**：
  - `tailscale/`：基于官方安装脚本封装，支持 Linux（apt/yum/dnf）与 macOS（Homebrew）。
  - `docker/`：Linux 用 get.docker.com 一键安装，可选加入 docker 组；macOS 引导安装 Docker Desktop。
  - `fail2ban/`：仅 Linux，安装并写入保护 sshd 的默认 `jail.local`。
- **一键卸载入口** `uninstall.sh`：支持逐项交互、`--all` 全量卸载、单模块卸载。
- **文档**：`VERSION`、`CHANGELOG.md`、`CONTRIBUTING.md`。
- **`.gitignore`**：忽略 `.DS_Store`、备份文件、`.tools/`、临时下载产物等。

### 变更
- 重写 `check_issues.sh`：优先使用系统 shellcheck 做真实静态检查（与 CI 一致），并对所有脚本做 `bash -n` 语法检查；shellcheck 缺失时回退到 grep 启发式并给出安装指引。
- 重构 `install.sh`（主菜单）：
  - 接入 3 个新模块，菜单编号改为连续（1-9）。
  - 新增非交互命令行：`--help`、`--version`、`--status`、`--list`、`<模块名>` 直接安装。
  - 修复 `manage_process_tool` 用递归改为 `while` 循环，并在每轮重新检测安装状态。
  - 子目录脚本调用改用子 shell `( cd ... && bash ... )`，避免 `set -e` 下工作目录被污染。
  - 卸载菜单新增 Tailscale/Docker/Fail2ban 项，并修复 Zsh 卸载项实际调用 `uninstall_zsh_omz`（此前为死代码）。
- 现有模块（`node_exporter`、`ddns-go`、`wireguard`、`zsh_setup`、`shutdown_timer`）改为 `source lib/common.sh`，统一打印函数命名与颜色码（修复 zsh_setup 中颜色码缺失 ESC 转义的缺陷）。

### 修复
- `install.sh` 主菜单从选项 6 跳到 8 的编号空缺（无选项 7）。
- `install.sh` 中 `uninstall_zsh_omz()` 函数从未被调用的死代码。
- `zsh_setup/install.sh` 颜色码 `[0;31m` 缺少 `\033` 转义前缀。

## [1.0.0] - 2025
- 初始版本：Node Exporter、DDNS-GO、WireGuard、Zsh & Oh My Zsh、自动关机、进程管理工具。
- 统一安装菜单 `install.sh`、ShellCheck CI、快捷访问脚本。
