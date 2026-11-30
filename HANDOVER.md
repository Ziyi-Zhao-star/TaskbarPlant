# TaskbarPlant 项目交接说明

## 1. 项目概况

- **是什么**：Windows 桌面电子盆栽。在任务栏上方的桌面自由区域养像素风花盆，可拖拽、弹跳、旋转、浇水、干枯、多盆共存；有完整的天气系统（雨 / 雪 / 云 / 积水 / 积雪）和隐藏调试模式。
- **仓库**：https://github.com/Ziyi-Zhao-star/TaskbarPlant （分支 `main`）
- **版本**：v3.8.4（**注意：v3.8.4 尚未 commit / push**，v3.8.3 是最后一个已打 tag 的版本）
- **许可**：MIT（`LICENSE`）
- **署名**：代码由 DeepSeek（v1.0~v3.5）与 GLM（v3.6 起）联合生成，人负责提需求、定方向、判断对不对
- **技术栈**：单个 `TaskbarPlant.cpp`（约 3700 行），纯 Win32 + GDI+ + 自写 2D 物理，无第三方库、无外部素材（像素全部代码绘制）
- **产物**：`TaskbarPlant.exe`（约 390 KB，静态链接，双击即用，免安装）
- **维护节奏**：作者上学中，每周末更新一次，考试周暂停

## 2. 目录结构（均为仓库根目录下的相对路径）

```text
TaskbarPlant/
├─ TaskbarPlant.cpp      # 全部源码（唯一源文件）
├─ TaskbarPlant.exe      # 编译产物，随源码一起提交
├─ build.bat             # 简易构建脚本
├─ README.md             # 中文说明：图鉴 / 使用 / 技术实现 / 版本记录 / Linux 移植同步说明
├─ LICENSE               # MIT
├─ .gitignore            # 忽略 ini、Plants/、*.lnk、*.o
├─ assets/plants/*.png   # README 图鉴用的 17 张植物图（英文命名，提交到仓库）
└─ Plants/               # 运行时手动导出目录（已被忽略）
```

运行时生成但**不入库**：`TaskbarPlant.ini`（exe 同目录的本机配置）、`Plants\`（导出图片）。

## 3. 核心实现要点

1. **分层透明窗口**：`WS_EX_LAYERED | TOOLWINDOW | TOPMOST | NOACTIVATE` + `UpdateLayeredWindow` + 32bpp 预乘 DIB。窗口只铺工作区（不覆盖任务栏）。
2. **脏矩形增量重绘**：每帧算 `SpriteBounds()`（当前帧 ∪ 上一帧 ∪ HUD / 提示条 / 天气层 / 揪出的云块）→ `ClearRect` → GDI+ 绘制 → `PremultiplyRect` → 提交。全屏逐帧全清太慢，这是性能关键。
3. **像素画**：`PIX = 4.0f` 网格吸附；`FillPixelEllipse`、`DrawPixelLeaf`（v3.7 重绘：收尖、叶尖下垂、叶底阴影）、`DrawBentStem` 全部按 4px 栅格化；`SmoothingModeNone + CompositingModeSourceCopy + PixelOffsetModeHalf`。美学参数用了黄金分割（叶位 1/φ² 与 1/φ、竹竿 φ 链 158/98/61、樱花侧冠 1/φ）。
4. **花盆刚体**：重力 2400、弹跳 0.42；可停在任务栏和窗口标题栏上（`EnumWindows` 按 z 序找承托面）；阴影只在拿起 / 半空时显示。
5. **植物与水分**：17 种植物；水分按 `g_drySeconds` 线性蒸发，低于 0.40 掉枯叶；浇水 2.2s 动画。
6. **摆动手感（v3.6 起）**：阻尼弹簧 72 / 4.6（偏软、欠阻尼）+ 常年微风 `WindForce()`（两列正弦叠加 + 包络，每盆风相位错开）；降水时风力放大 3.2 倍。
7. **天气系统（v3.7 起）**：
   - **区域**：`RebuildWeatherZones()` 按花盆 x 聚类（空隙 > 240px 分簇），**每个物理帧随花盆当前位置重算**（拖拽实时跟随）；无花盆则无天气。
   - **调度**：晴天每 20 秒掷骰子（35% 雨 / 17% 雪），降水强度 `g_precip` 以 dt×0.6 平滑渐变；雨雪切换时清空另一种粒子。
   - **云带（v3.8.2 定稿）**：一条连续云带盖住每个区域的整个落雨面，底边 = 雨雪出生点 `z.top`；灰蓝云体 + 受光高光 + 底部阴影。
   - **雨**：70 条上限，出生 y = `z.top + rand()%5`（贴云底），画在花盆后面，碰到植株顶补水 +0.012 并接触溅起；落进地面归入积水。
   - **雪**：150 片上限；地面积雪、植物冠层积雪（`PlantSnowSpots()` 每种植物的真实顶点表）、盆沿雪条；**融雪速度按"雪是否接触水"判定**（v3.8.3）：贴积水（> 0.5px）0.55/s 快速化成水，干燥晴天 0.08/s 慢融；融雪 0.8 倍汇入积水再蒸发。
   - **积水**：最深 6px 半透明水面，花盆砸进去溅水花。
- **揪云朵（v3.8.4，表面张力重做）**：按住云带往外拖揪出一块云——云块被弹簧拽着走（快速甩动会滞后）；云颈是"液桥"轮廓（两头粗中间细、每 3px 一椭圆、中段最细只到 3.6px 不收成发丝），刚分离（约 70px）即当场崩断（云颈仅在重叠区 <52px 内短暂可见）：云块抖动收圆、云带断口起涟漪；松手距揪出点 < 140px 欠阻尼弹回融合（带过冲 + 涟漪），否则渐隐上浮消散。状态 `CloudGrab g_cgrab`（pinched / neck / wob / recoil），逻辑全部平台无关。
8. **布局持久化（v3.8.3 重做，重要）**：ini 里的布局 = 上一次**编辑模式点「保存」**时的快照 `g_savedLayout`；每盆绑定槽位 `Pot::slot`（ini 恢复 = 槽位号，运行时新放 = -1）。自动保存 / 退出保存**只回写水分**，位置数量大小永远不动。写盘遍历快照而非 `g_pots`。
9. **ini 格式**（exe 同目录）：

```text
# TaskbarPlant: plant x y scale moisture
dry 1800
12 2423.8 1368.0 1.000 0.856
```

10. **编辑模式 HUD + 隐藏调试模式**：右键菜单 →「编辑模式」出顶部工具条（新花盆 / 干枯档位循环 / 保存 / 完成）；右键菜单底部**版本号连点 7 次**（菜单保持打开、静默计数、3 秒超时清零）开调试工具条：干枯 / 下雨 / 下雪 / 关闭。关闭调试不留任何持久状态。
11. **图片导出**：菜单「导出植物图片」手动触发，17 张透明 PNG 到 `Plants\`；启动不再自动导出。

## 4. 编译方法

**首选 WinLibs GCC**（winget 包 `BrechtSanders.WinLibs.POSIX.UCRT`，装完其 `mingw64\bin` 加入 PATH 即可）：

```powershell
g++ -std=c++17 -O2 -municode -mwindows TaskbarPlant.cpp -o TaskbarPlant.exe `
  -lgdiplus -lgdi32 -luser32 -ldwmapi -static -s
```

**MSYS2 UCRT64 的坑（2026-11-28 起）**：本机 msys2 全套工具链（cc1plus / as / gcc 驱动）被系统级策略**禁止写任何文件**（cmd、bash 可写，唯独它们不行，换任何 TMP 目录都报 Permission denied，原因不明，疑似 Windows 安全策略变动）。已改用 WinLibs 编译，产物一致。若要用回 msys2，先排查 Windows 安全中心近期的设置变化。旧编译命令（UCRT 目录加 PATH 那套）见 git 历史。

编译后要**重启进程**才能看到效果（旧进程还跑着旧 exe），且 pull / rebase / 链接前先 `taskkill /IM TaskbarPlant.exe /F`。

## 5. 上传 / 发布 GitHub 的步骤

仓库远端 `origin`（HTTPS）已配置。本机 git 访问 GitHub 需要加 `-c http.schannelCheckRevoke=false`（schannel 离线吊销检查必失败），例如：

```powershell
git -c http.schannelCheckRevoke=false fetch origin
git add -A
git commit -m "feat: ..."
git -c http.schannelCheckRevoke=false pull --rebase origin main   # 远端有新提交时（先杀进程！）
git -c http.schannelCheckRevoke=false push origin main
git tag -a vX.Y.Z -m "..."
git -c http.schannelCheckRevoke=false push origin vX.Y.Z
```

Release 发布：`gh` CLI 本机不可用，且 **PAT 严禁进命令行**（安全策略会拦截）。做法：GitHub 网页 → Releases → Draft a new release → 选已有 tag → 标题 / 描述（可参考仓库里的 `RELEASE-NOTES-v*.md`）→ 附件上传仓库里的 `TaskbarPlant.exe`（保证与源码提交一致）→ Publish。

版本记录：v3.6.0（+4 植物 / 微风 / 软弹簧）→ v3.7.0（叶片重绘 / 天气系统）→ v3.8.0~3.8.2（调雨量 / 云带 / 积雪落点 / 调试模式 / 分区降水 / 黄金分割）→ v3.8.3（紧急修复：布局只在编辑模式保存 / 实时天气区域 / 雨雪贴云底 / 雪遇水即融）→ v3.8.4（揪云朵（表面张力手感）/ HUD 文字黑边修复，**待发布**）。

## 6. 已知坑（接手时最容易踩）

1. **截图验证分层窗口**：`PrintWindow` / 截屏对 `WS_EX_LAYERED` 拿不到内容；验证画面要用"仪器化构建"——复制源码，在 `Present()` 末尾把 `g_bits` 合成底色写成 24bpp BMP 再转 PNG 查看。右键菜单是普通弹窗可直接抓。
2. **高 DPI**：验证脚本先 `SetProcessDPIAware()`，否则 150% 缩放下坐标不对。
3. **PowerShell 5.1 编码**：按 ANSI 读无 BOM 的 UTF-8 脚本，中文会乱码——验证脚本一律纯 ASCII。
4. **GDI 文字写进 DIB**：GDI `DrawTextW` 不写 alpha。另外 **GDI+ 抗锯齿文字在 `CompositingModeSourceCopy` 下会把整个字形格写成不透明黑底**（v3.8.4 修的"按钮文字黑边"就是它）——文字绘制前必须切 `SourceOver`。
5. **工具链**：msys2 写文件被系统策略拦截（见第 4 节）；git 需要 `-c http.schannelCheckRevoke=false`；编译 / 启动常驻进程可能需要禁用沙箱。
6. **Bash 脚本里 heredoc + TMP 导出**：先跑 heredoc 再导出 Windows 风格 TMP，否则 bash 自身创建临时文件失败。
7. **`.gitignore` 已排除** `TaskbarPlant.ini`、`Plants/`、`*.lnk`、`*.o`，别误提交个人配置。
8. **assets/plants 图鉴**：用户可能手动删除该目录，删除后不要再自动重建，先确认意图。

## 7. 已知待办 / 可扩展方向

- 缺社区物料：README 顶部演示 GIF、GitHub About 描述与 Topics 标签。
- 编辑模式没有网格吸附 / 对齐；干枯时间只能档位循环，不能任意输入。
- 未做多显示器坐标持久化（换显示器 / 分辨率后花盆会被夹回）。
- Linux 移植版（朋友的仓库）：README「Linux 移植同步说明」章节覆盖 v3.6 ~ v3.8.4 的完整照搬清单（弹簧参数、WindForce、`PlantSnowSpots` 表、天气区域 / 云带 / 揪云朵、持久化快照结构），全部平台无关。
- v3.8.4 发布后记得提醒朋友同步；下一次周末更新前先确认 v3.8.4 已 push / 打 tag。
