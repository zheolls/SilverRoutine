# 无头模式开发与回归测试

`python -m svhp headless` 是源码版的测试入口，适合开发者和自动化脚本绕开 GUI，复现指定任务、检查事件并保留运行记录。入口见 [headless.py](../src/svhp/headless.py)，发行版 `SilverRoutine.exe` 使用独立的 GUI 启动参数。

| 要验证的改动 | 优先运行 | 能确认什么 |
| --- | --- | --- |
| 参数、编排、急停、状态输出 | [test_headless.py](../tests/test_headless.py) | 模拟帧源和 OCR 下的执行分支、事件与返回值 |
| 旅馆门牌定位、角色身高与视角变化 | [test_hilbert_door_tracking.py](../tests/test_hilbert_door_tracking.py) | 定位与跟踪算法的回归用例 |
| CLI 到任务计划的完整链路 | 单帧离线演练 | 参数解析、起始画面识别、计划动作 |
| 移动、按 F、切房、结算 | 单轮实机验证 | 键鼠输入后游戏状态是否按预期变化 |

## 1. 准备独立测试目录

以下示例在仓库根目录用 PowerShell 7.3+ 执行。Python 3.12 环境首次同步可用 `uv sync --extra dev --extra wgc`。按改动范围选择测试文件。

```powershell
$py = ".\.venv\Scripts\python.exe"
& $py -X utf8 -m pytest tests/test_headless.py
& $py -X utf8 -m pytest tests/test_hilbert_door_tracking.py
```

每次复现使用新目录，避免读到上次的进度。后续示例共用这个终端中的变量。

```powershell
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
$run = Join-Path $PWD ".tmp\headless\$([guid]::NewGuid().ToString('N'))"
$data = Join-Path $run "data"
New-Item -ItemType Directory -Path $data -Force | Out-Null
git rev-parse HEAD | Set-Content "$run\commit.txt"
'[]' | Set-Content "$data\stamina_targets.json" -Encoding utf8
& $py -X utf8 -m svhp headless status --data-dir $data --no-windows > "$run\status.json"
$s = Get-Content "$run\status.json" -Raw | ConvertFrom-Json
$s | Format-List version, data_dir, prefs
$s.activities.hilbert | Format-List
```

- 每次调用都传 `--data-dir`。缺少 `stamina_targets.json` 时会回退到默认数据目录，示例用空数组固定为内置副本列表。`--no-windows` 跳过窗口枚举，此时忽略 `game_running`。
- 复现特定配置时，只复制相关的 `launcher_prefs.json`、`pipelines.json` 或 `activities\hilbert.json` 到相同相对路径，再查一次 `status`。记录本地未提交改动、输入样本和预期结果。请勿提交真实账号信息、未脱敏截图或本机配置。

## 2. 离线验证 CLI

下面生成一张只含大世界按键提示的合成图。复现真实 OCR 问题时，可将 `$frame` 换成已脱敏的完整客户区截图。命令行离线演练需要 `--image`，输入后端强制使用 `DryRunInput`。

```powershell
$frame = Join-Path $run "hud.png"
@'
import sys
from PIL import Image, ImageDraw, ImageFont

im = Image.new("RGB", (1920, 1080))
font = ImageFont.truetype("C:/Windows/Fonts/msyh.ttc", 26)
ImageDraw.Draw(im).multiline_text((1730, 862), "功能轮盘\n冲刺\n缓行\n跳跃", font=font, spacing=14)
im.save(sys.argv[1])
'@ | & $py -X utf8 - $frame
```

批量跑两个单项任务，每个任务分别保留 JSONL 和标准错误。这里针对合成图断言任务进入计划阶段，并且只计划按一次 Esc。

```powershell
foreach ($task in "hilbert", "estate") {
    $log = Join-Path $run "$task.jsonl"
    & $py -X utf8 -m svhp headless run $task --data-dir $data --dry-run --image $frame --json-events > $log 2> "$run\$task.stderr.txt"
    $code = $LASTEXITCODE
    $events = @(Get-Content $log | ForEach-Object { $_ | ConvertFrom-Json -ErrorAction Stop })
    $last = $events[-1]
    $planned = $events | Where-Object { $_.event -eq "step" -and $_.task_id -eq $task -and $_.status -eq "planned" }
    if ($code -ne 0 -or $events[0].event -ne "ready" -or -not $planned -or
        $last.event -ne "done" -or -not $last.ok -or -not $last.dry_run -or
        $last.planned_actions.Count -ne 1 -or $last.planned_actions[0].kind -ne "press" -or
        $last.planned_actions[0].key -ne "ESC") {
        throw "$task 回归失败，查看 $log 和对应的 stderr 文件"
    }
    $last.summary
}
```

单帧演练到任务计划为止。`run hilbert --image` 不会进入找门或战斗循环。给算法补用例时，参考 [门牌跟踪测试](../tests/test_hilbert_door_tracking.py)。给执行器补用例时，可调用 `run_headless_task`，用 `source_override`、`ocr_override` 和 `emit=events.append` 注入帧源、OCR 和事件收集器，并显式设置 `dry_run=True`、`data_dir=tmp_path`。

## 3. 如何判定通过

| 观察项 | 判定方式 |
| --- | --- |
| 正常返回 | 退出码 `0`，末条事件为 `done` 且 `ok=true`。继续核对任务、步骤和业务结果 |
| 运行错误 | 退出码 `1`。检查 `error_type`、`message` 和最后一个 `step`。缺少结束事件或 JSON 解析失败时保留 stderr，按失败处理 |
| 急停 | 退出码 `2`，末条事件为 `error` 且 `stop_requested=true`。参数解析失败也可能返回 `2`，不能单凭退出码判为急停 |
| 耗时对比 | 固定输入、分辨率、任务参数和截图后端，按相同模式比较 `duration_s`。离线演练耗时只覆盖识别和计划阶段 |

`--json-events` 输出逐行 JSON，`log` 可穿插在步骤之间。省略该参数时只返回最终结果。`daily` 在大世界截图上可直接返回计划，不能要求所有任务都有 `step` 事件。测断点时显式准备 `daily_progress.json`，`--resume` 只适用于日常或仅含不重复日常步骤的编排。

## 4. 单轮实机验证，以旅馆为例

**本节会发送真实键鼠输入并改变游戏进度。** 独立目录只能隔离本地配置和记录。请在已登录、未锁屏的管理员桌面会话中手动打开游戏，停在大世界，保持窗口可见，暂停其他自动化任务。`--no-launch` 仅接管已开的游戏。按 F8 急停，或从另一进程创建下方输出的停止文件。

```powershell
$live = & $py -X utf8 -m svhp headless status --data-dir $data | ConvertFrom-Json
$live.running_windows | Format-Table
if (-not $live.is_admin -or $live.running_windows.Count -ne 1 -or -not $live.running_windows[0].ok) {
    throw "检查进程权限、游戏窗口数量和客户区尺寸"
}
$stop = Join-Path $run "stop.flag"
Write-Output "停止文件 $stop"
$opts = $live.activities.hilbert | Select-Object play_mode, max_rounds, tier_name, difficulty, door_preset
$opts.play_mode = "full_run"
$opts.max_rounds = 1
$json = $opts | ConvertTo-Json -Compress
$json | Set-Content "$run\params.json"
& $py -X utf8 -m svhp headless run hilbert --data-dir $data --no-launch --source wgc --params-json $json --stop-file $stop --json-events 2> "$run\live.stderr.txt" | Tee-Object -FilePath "$run\live.jsonl"
$code = $LASTEXITCODE
```

传入自定义旅馆参数时，缺失的层级、难度和选门策略会恢复程序默认值，示例显式保留这三项。战斗预设与住宿激励沿用测试目录中的旅馆配置。实机前核对奖励策略，开启住宿激励可能消耗精力。测试命令不加 `--close-game`，以便保留失败现场。

**通关验收**要核对房间是否推进到 12/12、是否按配置处理奖励、退房并回到大世界。旅馆遇到部分异常会把停止原因写入 `summary`，住宿中止也可能计入轮数。仅凭 `done` 或“完成 1 轮”无法确认通关。

复现找门问题时，记录房号、角色、镜头缩放、客户区尺寸，以及门牌识别、首次出现 F 提示、实际交互和切房的先后顺序。保留失败前后的日志和脱敏画面，便于区分定位偏差、交互漏检和切房超时。
