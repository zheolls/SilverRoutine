<div align="center">
  <img src="assets/icon/silver_routine.png" width="136" height="136" alt="SilverRoutine 徽标">
  <h1>SilverRoutine</h1>
  <p><strong>《白银之城》开源免费 · 纯视觉日常一条龙与城中玩法桌面助手</strong></p>
  <p>A lightweight, vision-only daily &amp; activities assistant for <em>Silver Palace</em> on Windows (Python 3.12 + PySide6).</p>

  <p>
    <a href="https://github.com/redcoolcol-prog/SilverRoutine/releases/latest">
      <img alt="Release" src="https://img.shields.io/github/v/release/redcoolcol-prog/SilverRoutine?label=Release&color=C9A961">
    </a>
    <a href="https://github.com/redcoolcol-prog/SilverRoutine/releases">
      <img alt="Downloads" src="https://img.shields.io/github/downloads/redcoolcol-prog/SilverRoutine/total?label=Downloads&color=4F7BE0">
    </a>
    <a href="https://github.com/redcoolcol-prog/SilverRoutine/actions/workflows/ci.yml">
      <img alt="CI" src="https://github.com/redcoolcol-prog/SilverRoutine/actions/workflows/ci.yml/badge.svg">
    </a>
    <img alt="Platform" src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-3777AF">
    <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB">
    <a href="LICENSE">
      <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-5EC29A">
    </a>
  </p>

  <p>
    <a href="https://silverroutine.pages.dev"><strong>官方网站与直链下载</strong></a> ·
    <a href="https://github.com/redcoolcol-prog/SilverRoutine/releases/latest">GitHub 最新版</a> ·
    <a href="#界面预览">界面预览</a> ·
    <a href="#核心功能">核心功能</a> ·
    <a href="#下载与更新">下载与更新</a> ·
    <a href="#快速开始">快速开始</a> ·
    <a href="#定时计划与命令行启动">定时与命令行</a> ·
    <a href="docs/ERROR_CODES.md">错误码手册</a>
  </p>

  <sub>纯屏幕像素识别与标准键鼠模拟 · 零内存读写 / 零进程注入 · 全程 <code>F8</code> 秒停 · 如果帮到了你，欢迎点个右上角 ⭐ Star 支持项目更新</sub>
</div>

---

## 项目简介

**SilverRoutine**（代码包名 `svhp`）是一款面向《白银之城》国服 PC 端的轻量级开源纯视觉桌面助手。软件基于 Python 3.12 与 PySide6 构建，采用原创的午夜蓝×鎏金维多利亚侦探风界面（支持切换「液态玻璃」视觉效果）。

全流程仅通过读取游戏窗口客户区画面并模拟常规 Win32 键鼠操作，**不读写游戏内存、不注入 DLL、不篡改网络封包、不绕过反作弊机制**，并在登录、验证码与任何潜在付费/消费入口设立代码级硬拦截。

---

## 界面预览

| 今日行程 · 五步日常与排班 | 任务编排 · 自由串联工作流（Pipeline） |
| :---: | :---: |
| ![今日行程](docs/screenshots/preview-itinerary.png) | ![任务编排](docs/screenshots/preview-pipeline.png) |
| **城中玩法 · 四大独立插槽总览** | **希尔伯特旅馆 · 肉鸽爬塔与速刷** |
| ![城中玩法](docs/screenshots/preview-activities.png) | ![希尔伯特旅馆](docs/screenshots/preview-hilbert.png) |
| **红藤秘弈 · 侦探参谋台 & AI 战略大脑** | **咖啡工坊 · 35 秒极速清票与连刷** |
| ![红藤秘弈](docs/screenshots/preview-crimson-gambit.png) | ![咖啡工坊](docs/screenshots/preview-coffee-workshop.png) |

---

## 核心功能

### 1. 五步日常一条龙（今日行程）

开箱即用，未开游戏时自动拉起官方启动器进大世界，并按序清理全部日常事务：

| 步骤 | 功能说明 | 核心亮点 |
| :---: | :--- | :--- |
| **01** | **历练清体力** | 覆盖 **5 大分类 26 副本**；支持单目标连刷、多副本配额队列、**多套命名预设**、**周历自动排班（周一～周日自动映射预设，支持 `04:00` 跨日刷新与临时手动覆盖）**、外部副本表热覆盖（`data/stamina_targets.json`）及深夜 `0:00` 自动调时 |
| **02** | **城市地产收益** | 自动收取城市地产累计产出、协助一键续派 / 空闲派遣与流动沙龙巡检 |
| **03** | **侦探行令检查** | 核查周经验、纪事一键收经验并回行录补领免费升级奖励（硬拦截付费解锁） |
| **04** | **每日送礼** | 纯视觉零模板依赖自动前往同谋页顺次赠礼；支持指定角色 / 跳过名单 / 满级双帧防误判 / 优先喜欢与专属礼物；**可选「内幕交换」古董币自动补货**（默认关闭，支持金礼优先 / 省币优先、古董币保底留存与单次消费上限） |
| **05** | **待办事项（城中漫游）** | 自动排在每日送礼之后，一轮领完待办任务与左侧 5 档活跃度礼盒（内置半透明遮罩清障与动效延迟复检，杜绝漏领礼盒） |

### 2. 自由任务编排（Pipeline）

- 支持创建并保存最多 **24 套**自定义工作流方案（单方案最多 40 项），可视化拖拽排序、重复添加与单条独立启停。
- 自由串联 **日常事务** 与 **城中玩法**（如 `标准日常 + 咖啡工坊清票 + 希尔伯特旅馆`），每条节点支持继承全局配置（自动联动周历排班）或独立覆写副本、难度与轮数。
- 跨节点自动复位回大世界，全程共享单实例互斥、`F8` 急停与脱敏异常快照。

### 3. 四大「城中玩法」独立插槽

与日常一条龙独立运行、共享窗口唤醒与 `F8` 急停保护：

| 玩法模块 | 运行模式 | 核心能力 |
| :--- | :---: | :--- |
| **希尔伯特旅馆** | 自动脚本 | 支持 **1/12 → 12/12 完整爬塔通关** 与 **第 1 关退本速刷**；自动核验开启简化战斗、响应子弹时间（红光闪避 / 黄光化解）、视觉+流派三选一选卡与重塑、商店补给回血与购物、随机事件抉择、金色传送门寻路及大厅 **「每周报酬 / 积分兑换」** 红点领奖（默认跳过耗精力激励宝箱，绝不点击会员特权） |
| **红藤秘弈** | 副驾 / 自动 | 提供 **纯只读实时算牌浮窗**（零输入不抢焦点、自动贴合游戏窗口）与 **全自动竞秘连刷**；内置 **AI 战略大脑与战局记忆**（商店阶段可接入 OpenAI 兼容模型规划阵容、经济利息、流派转型与换购，结合最近 100 局战局记忆检索 Top-3 相似局；牌桌支持「全程 AI / 仅生死局复核 / 本地精算」三档模式，超时自动降级）与低亮度/护眼色温自适应手牌识别 |
| **咖啡工坊** | 自动脚本 | 右侧货架自校准图标匹配引擎；日常营业支持 **35 秒极速清票**（满杯自动提前结算 + 瞬过火候 QTE）、**一键清完余下空闲行程**（兼容补充溢出 300+ 票券）、指定固定关卡或自动推星与峰值连刷，严禁点击右上角 `+` 号买票 |
| **地图雷达探索** | 纯只读副驾 | 桌面悬浮定位小雷达 + **`F9` 全城交互大地图**（高对比度深墨蓝圆底徽章 + 分类彩色外环 + 4 档图标大小调节）；支持连贯清图自动锁定下一点、悬浮窗吸附游戏窗口、`Alt+PgUp/PgDn` 室内切层与批量标记撤销（仅作本机离线目录查看器，不内置第三方素材） |

### 4. 无人值守全闭环与省心体验

- **冷启动全自动托管**：自动拉起官方启动器进入大世界；内置 **每日首次上线月卡两步自动领取**（硬拦截续费/购买词条）；识别到 **游戏内资源更新或着色器编译** 时自动动态延长等待上限（最长 30 分钟），避免定时任务误超时。
- **手机远程推送与实时查看**：
  - **远程战报推送**（默认关闭 · 零自建服务器）：本机直连 **Server酱 / PushPlus / Bark / 飞书 / 钉钉 / 企业微信 / 自定义 Webhook**，支持多渠道并发、可选 **实时进度播报**、精力临满预警去重、夜间免打扰时段，且配置密钥自动排除在数据备份之外。
  - **手机远程查看**（默认关闭 · 零第三方依赖）：开启后生成 **6 位随机配对码与本机离线二维码**，同 Wi-Fi 或个人组网（如 Tailscale）手机浏览器扫码即可实时查看任务进度、精力预估与强制遮挡左下角 UID 的游戏画面（直接拦截公网访问）。
- **防截屏悬浮日志窗**：基于 Windows 原生 `WDA_EXCLUDEFROMCAPTURE` 对截屏/OCR/录屏完全隐身，叠加真鼠标穿透（不抢焦点、不遮挡点击与识图），支持游戏内透明浮窗与外沿贴边迷你条两种模式。
- **稳健防护与闪退自愈**：
  - **画面捕获兼容模式与自动降级**：默认优先 WGC 后台捕获，引入 WGC 崩溃哨兵与原生崩溃日志，若个别显卡/系统异常退出，下次启动自动切回安全兼容模式（`mss`）防循环闪退。
  - **断点续跑与安全重试**：跨日刷新口径统一、异常单步自动安全重试、一键规范标准 16:9 游戏窗口。
  - **省心电源收尾**：完成后可选保持运行 / 关闭游戏 / 退出软件 / 熄屏 / 休眠（熄屏/休眠前 30 秒防误触倒计时，收尾前同步等待战报推完）。
  - **卷宗与备份**：7 天行动柱状图、精力恢复倒计时与溢出提醒、一键 `.zip` 备份/还原 `data/` 目录（还原前自动留存安全快照）。

---

## 下载与更新

前往官方网站或 GitHub 官方发布页免费下载最新版本：

- **官方网站（中文介绍与国内直链）**：<https://silverroutine.pages.dev>
- **GitHub Releases（全部历史版本）**：<https://github.com/redcoolcol-prog/SilverRoutine/releases>

### 发行包选择

| 发行文件 | 适用场景 | 数据存储位置 |
| :--- | :--- | :--- |
| `SilverRoutine-Setup-<版本>.exe` | **Windows 安装向导（推荐）**：一键安装（默认 `D:\SilverRoutine`），自动创建快捷方式与卸载入口 | 安装目录同级 `data\` |
| `SilverRoutine-Portable-<版本>.zip` | **绿色免安装便携包**：完整解压至任意纯英文非系统受保护目录，双击 `SilverRoutine.exe` 即用 | 解压目录同级 `data\` |
| `SHA256SUMS.txt` | 官方完整性校验文件：可在 PowerShell 执行 `Get-FileHash <文件名> -Algorithm SHA256` 核对 | — |

> **便携版使用提醒**：请务必**完整解压整个 ZIP** 到无 OneDrive 等网盘同步干扰的本地空目录后再运行，切勿在压缩包内直接双击或单独拖出 `SilverRoutine.exe`。手动覆盖升级时请保留原有 `data\` 文件夹（或先在软件内使用「一键备份」）。

### 0 元克制更新与秒级热更

- 启动后后台延迟只读查询最新 Release（不上传任何设备或用户数据），发现新版时仅在顶部展示温和提示条，**绝不弹窗打扰、绝不静默下载**。
- 用户主动点击 **「立即更新」** 后，支持多源加速切源、`HTTP Range` 断点续传、**Ed25519 公钥离线验签 + `SHA256SUMS.txt` 双重校验** 及升级前自动备份 `data\`：
  - 底层运行时未变时，自动优先拉取 **< 1 MB 纯代码轻量补丁包** 实现秒级热更重启（损坏自动回滚内置代码）；
  - 运行时变更时，自动回退按安装版/便携版原地升级；也可在「侦探守则 → 版本更新」配置自定义 HTTPS 加速前缀。

---

## 快速开始

1. **运行程序**：双击桌面快捷方式或 `SilverRoutine.exe`。由于《白银之城》官方启动器与客户端均以管理员权限运行，本程序已配置自动 UAC 提权以防止模拟输入被 Windows UIPI 拦截。
2. **确认游戏画面**：建议游戏客户端保持 **16:9 比例**（推荐 **`1920×1080` 窗口化或无边框**），可在软件「设置」中点击 **「一键规范 16:9 游戏窗口」** 自动适配当前显示器；自动运行期间请勿手动最小化游戏窗口。
3. **一键出发 & 随时急停**：在「今日行程」勾选需要执行的项目（或在「任务编排」选好组合方案），点击 **「开始日常 / 开始方案」** 即可自动拉起游戏并执行；运行中**任意时刻按下 `F8`** 即可立即中止一切键鼠操作。

---

## 定时计划与命令行启动

打包版 `SilverRoutine.exe` 与源码模式 `svhp gui` 均内置 **多定时计划管理**（Windows 任务计划程序一键写入/批量同步）、**单实例防双开互斥锁** 与 **双模式一键试跑**（可在软件 **「设置 → 定时与联动」** 中可视化配置）。

> **AUTO-MAS 聚合调度接入**：本工具已原生支持 **AUTO-MAS** 统一日志镜像（`data/logs/latest.log`）、终结哨兵（`[SVHP:SUCCESS]` / `[SVHP:STOPPED]` / `[SVHP:ERROR]`）与异常关游戏参数（`--close-game-on-error`），并可在定时弹窗一键复制接入参数。完整配置步骤请参阅 **[AUTO-MAS 接入指南](docs/AUTO_MAS_GUIDE.md)**。

<details>
<summary><b>展开查看命令行启动参数与退出码规范</b></summary>

```powershell
# 自动执行「今日行程」日常一条龙，完成后关闭游戏并退出软件（跳过倒计时）
SilverRoutine.exe --run daily --after quit --no-countdown --exit-after

# 自动执行指定「任务编排」方案，完成后关闭游戏并令电脑睡眠
SilverRoutine.exe --pipeline "日常 + 城中玩法" --after sleep --no-countdown --exit-after
```

**常用附加参数**：
- `--resume`：跳过今日已完成的日常步骤（按设定的跨日刷新时刻计算）
- `--no-launch`：不拉起官方启动器，仅接管已打开的游戏窗口
- `--minimized`：启动时最小化主窗口
- `--delay <秒>`：启动后延迟若干秒开始执行

**进程退出码约定**：
| 退出码 | 含义 |
| :---: | :--- |
| `0` | 任务全部成功完成 |
| `1` | 运行异常或环境预检失败 |
| `2` | 用户按下 `F8` 手动急停 |
| `3` | 命令行参数或编排方案名错误 |
| `4` | 已有另一个定时/自动任务实例运行中（单实例互斥拦截） |

> 提示：纯视觉截屏与键鼠模拟需要 Windows 处于**已登录且未锁屏**的交互式桌面会话（锁屏或 Session 0 后台会话无法识图）。

</details>

---

## 常见问题（FAQ）

<details>
<summary><b>1. 首次打开弹出「Windows 已保护你的电脑（SmartScreen）」怎么办？</b></summary>

开源免费版本未购买商业代码签名证书，Windows SmartScreen 会对新发布的未签名 EXE 弹出提示。建议下载后先对照发布页的 `SHA256SUMS.txt` 核对哈希值，确认无误后在提示框点击 **「更多信息」 → 「仍要运行」** 即可放行。
</details>

<details>
<summary><b>2. 为什么开始任务时软件闪退或黑屏？</b></summary>

部分显卡驱动或系统环境下 Windows Graphics Capture（WGC）后台抓屏可能触发原生异常。新版已内置 **WGC 崩溃哨兵与自动降级机制**，若发生异常下次启动会自动切换至兼容模式；你也可以在软件 **「设置 → 画面捕获模式」** 手动切换为 **「兼容模式（mss 前台捕获 · 防闪退）」**。
</details>

<details>
<summary><b>3. 「地图雷达探索」为什么没有自带地图数据？（第三方独立声明）</b></summary>

为了保持仓库纯粹与严格尊重原作者权益，**本仓库与所有发行包均不包含、不打包、不分发任何第三方地图底图、点位坐标或游戏截图素材**。地图雷达仅作为通用的本机离线目录只读查看器运行。

- **独立性声明**：社区开源离线地图项目（如 <https://github.com/Mercynuonuo/gucia-library-map>）为完全独立的第三方作品，**与 SilverRoutine 不存在任何合作、隶属、官方适配或额外数据授权关系**。
- 如需使用该功能，请在严格遵守原项目代码与地图数据各自许可范围的前提下，自行准备本机离线目录，并在软件内 **「城中玩法 → 地图雷达探索」** 绑定本地路径。
</details>

<details>
<summary><b>4. 遇到识别异常或报错，如何快速排查与反馈？</b></summary>

1. 先在软件 **「行动卷宗 → 一键环境体检」** 排查窗口比例、权限与捕获状态；
2. 对照 [错误代码速查手册（`SR-xxxx`）](docs/ERROR_CODES.md) 快速定位原因；
3. 若仍需协助，请点击 **「行动卷宗 → 复制诊断信息」**，并前往 [GitHub Issues](https://github.com/redcoolcol-prog/SilverRoutine/issues/new/choose) 提交反馈。运行异常时软件会在 `.tmp/diagnostics/` 自动保存**已遮挡左下角 UID 的脱敏快照**（`frame.png` + `report.json`），附带上传可大幅加快定位（上传前仍建议复核昵称与隐私）。
</details>

---

## 源码运行与开发

> 普通玩家直接下载上方安装包或便携包即可，无需配置 Python 环境。

开发者可用 `python -m svhp headless` 复现单项任务。参见 [无头模式开发与回归测试](docs/HEADLESS.md)，包含独立测试目录、离线批量演练、JSONL 断言和旅馆实机验收示例。

开发环境要求 **Python 3.12** 与 [uv](https://docs.astral.sh/uv/)：

```powershell
# 1. 克隆并同步依赖（含 GUI、WGC 捕获与测试组件）
uv sync --extra gui --extra wgc --extra dev

# 2. 环境自检与查看全部已注册任务
uv run python -X utf8 -m svhp doctor
uv run python -X utf8 -m svhp list

# 3. 启动图形界面（建议在管理员权限终端中运行）
uv run --extra gui python -X utf8 -m svhp gui

# 4. 命令行直接执行日常一条龙 / 单项任务（如 gift / stamina / hilbert）
uv run python -X utf8 -m svhp run daily

# 5. 运行全量离线快测试（严禁发真输入、不访问真实网络）
uv run --extra gui --extra dev python -X utf8 -m pytest
```

欢迎提交 Issue 反馈与 Pull Request 贡献！参与协作请先阅读 [协作者极简指南](AGENTS.md)。

---

## 致谢与合规免责声明

### 开源组件致谢
感谢以下优秀开源项目为本工具提供底层能力支持：[PySide6](https://doc.qt.io/qtforpython-6/)、[OpenCV](https://opencv.org/)、[RapidOCR](https://github.com/RapidAI/RapidOCR)、[ONNX Runtime](https://onnxruntime.ai/)、[python-mss](https://github.com/BoboTiG/python-mss)、[windows-capture](https://github.com/NiiightmareXD/windows-capture) 与 [Pillow](https://python-pillow.org/)。

### 合规红线与 MIT 开源免责声明

1. **严格技术边界**：仅读取屏幕像素并执行标准 Win32 键鼠模拟；禁止且不包含任何内存读写、DLL 注入、封包篡改、反作弊绕过能力。
2. **资金与账号保护**：遇到账号登录、短信/图形验证码界面自动停止，绝不代填；硬拦截「购买 / 充值 / 解锁 / 晶体 / 稳定剂」及买票 `+` 号等任何潜在消费入口。
3. **F8 全局急停**：实机执行期间全程监听 `F8` 硬件热键，一按即停。
4. **开源免费 · 风险自担**：本项目基于 [MIT License](LICENSE) 开源发布，与《白银之城》游戏官方无任何隶属、合作或授权关系，**严禁任何形式的倒卖、付费打包或有偿代挂**。游戏官方公平运营协议通常禁止第三方自动化工具，本项目按「现状（AS-IS）」提供，不承诺账号安全，因使用本软件产生的一切风险与后果均由使用者自行承担。
