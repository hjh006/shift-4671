# Shift · 游戏手柄　#4671　原交付核验

[时间轴总览](https://github.com/hjh006/shift-4671/releases/download/v1.0.0/Shift-4671-Timeline.jpg)　[静音母版](https://github.com/hjh006/shift-4671/releases/download/v1.0.0/Shift-4671-Master.mp4)　[镜头表](https://github.com/hjh006/shift-4671/blob/7c51cf7aa5e0c3039549dd20ec095a6c875b85fd/shotlist.csv)　[文件清单](https://github.com/hjh006/shift-4671/blob/7c51cf7aa5e0c3039549dd20ec095a6c875b85fd/manifest.json)　[原摘要表](https://github.com/hjh006/shift-4671/blob/7c51cf7aa5e0c3039549dd20ec095a6c875b85fd/SHA256SUMS)

从 [v1.0.0 的 19 个附件](https://github.com/hjh006/shift-4671/releases/tag/v1.0.0) 取 [Suite.zip](https://github.com/hjh006/shift-4671/releases/download/v1.0.0/Shift-4671-Suite.zip) 和 [Volumes.csv](https://github.com/hjh006/shift-4671/blob/7c51cf7aa5e0c3039549dd20ec095a6c875b85fd/Volumes.csv) 中的 14 份 Frames ZIP。解压到同一空目录，保留子目录。另有直接预览、成片和摘要。GitHub 自动生成的 Source code ZIP 只含仓库索引。原发布标签对应 [提交 7c51cf7aa5](https://github.com/hjh006/shift-4671/commit/7c51cf7aa5e0c3039549dd20ec095a6c875b85fd)，公开索引见 [固定树](https://github.com/hjh006/shift-4671/tree/7c51cf7aa5e0c3039549dd20ec095a6c875b85fd)。附件以 [19 条 SHA-256](release-sha256.txt) 为准。

## 1　画面与动作

从 0 秒开始计时，帧号从 1 开始，帧区间含两端。播放器取样时可用 (帧号 − 1) ÷ 24。

| 时间 | 镜头与帧 | 核对位置 |
|---|---|---|
| 00:00–00:04 | S01 · 1–96 | 全貌转摇杆，左杆帽上移并于第 77 帧释放至托台。 |
| 00:04–00:09 | S02 · 97–216 | 右杆帽于第 136 帧释放。面键与上壳分层展开，观察胶膜、板件与轴的对应位置。 |
| 00:09–00:14 | S03 · 217–336 | 上壳、方向键、按键及摇杆帽回装。第 300 帧释放下方面键，检查限位及回弹。 |

## 2　工程、镜头与模拟

每镜均有独立相机、程序材质和内嵌刚体烘焙。新进程重新采样的相机矩阵分别有 96、120、120 个不同值。三个场景的缓存起止与镜头一致。每镜原生缓存副本、矩阵和烘焙记录在 03_cache/S01 至 S03。

三镜分别对左右帽和按键采用 Bullet 刚体代理。分解定位及复装路径有关键帧控制，回弹施力以向上加速度近似。09_evidence/Assembly.json 的 13 个检查项均为 true，计入夹具的对象数为 477，下方面键行程约 0.046 场景单位。可复查同目录下的 Travel.csv、Clearance.csv 与 SocketAndShell.json。间隙只涵盖指定界面和采样帧，未做连续碰撞认证或实物功能测试。

## 3　通用核验入口

[复验步骤](REPRODUCE.md) · [实测字段与摘要](actual.json) · [按文件对应的来源和使用范围](authorization-index.json)

## 4　可编辑性与迁移边界

在 Linux x86_64 的干净目录用 Blender 4.3.2 出厂启动参数、禁止自动运行脚本，重新打开 `01_project/Shift.blend`。未发现链接库或未打包的外部文件图像，输出目录为相对路径。核对到 Cycles CPU、AgX、每帧采样上限 22、1280 × 720、24 fps 和 RGB 16 位 PNG。本次在独立目录执行原包 Inspect.py 与 MotionCheck.py，均正常退出。烘焙与矩阵 6 份，动作结果 9 份，全部与原交付逐字节相同。

原 09_evidence/Rerender.csv 含 1、48、49、96、97、156、157、216、217、276、277、336 帧的迁移重渲记录。12 对 RGB48LE 摘要相同，最大通道差均为 0。 本轮只核对这些既有记录，没有重新渲染，亦未验证另一台物理机或其他 Blender 版本。原工程 SHA-256 为 `5ef0aab8dfcf9707f8d387dcd38a53cbf7c150e797a28d2af128f6a5274f3258`。

## 5　目录与完整性

从原件解压目录读取 01_project 原生工程，02_assets 有资源说明，03_cache 依照第 2 节使用。04_render/S01、S02、S03 按绝对帧号排列。05_edit/Assembly.blend 通过相对路径引用全部 336 帧，重新打开已逐条检查。05_edit/encode.sh 提供编码步骤。06_audio/README.md 说明没有音频。07_output/Master.mp4 为静音母版。08_preview 含整片小样、各镜 Contact.jpg、Preview.mp4 及 match 同帧图。

清单中 438 条文件名、大小和 SHA-256 均匹配。加上 manifest.json 共 439 条摘要均通过，再计入 SHA256SUMS 本身，原件合计 440 个文件。后加的网页说明不计入原件。三百三十六张 PNG 编号连续、位深和块 CRC 均通过。逐帧解码母版及原图到 96 × 54 RGB24 比较，对应帧绝对误差均值 2.07239/255，最大单帧均值 2.18654/255。这是缩小后的一致性抽查，不能证明有损编码逐像素相同。

## 6　来源、署名及约定用途

[原权属记录](https://github.com/hjh006/shift-4671/blob/7c51cf7aa5e0c3039549dd20ec095a6c875b85fd/RIGHTS.md) · [原清单](https://github.com/hjh006/shift-4671/blob/7c51cf7aa5e0c3039549dd20ec095a6c875b85fd/BOM.csv) · [逐文件对照](authorization-index.json)

本次制作采用 AI 辅助编程、自建几何、程序材质、动画与刚体解算，经原生剪辑及编码得到成片。原 [RightsFiles.csv](https://github.com/hjh006/shift-4671/blob/7c51cf7aa5e0c3039549dd20ec095a6c875b85fd/RightsFiles.csv) 的 437 条对应关系已核实。该表与 manifest.json 的摘要在 SHA256SUMS 内，摘要表自身的哈希见 actual.json。原 BOM 单列制作工具，Pillow 内置字形仅用于预览标注，未分发字体文件。没有另附外部商标、模型、实拍或音乐资产。 仅限现有有效约定及实际可授予权利范围内的本次商业广告验收、编辑、制作与展示。 本页作为对应原文件的技术索引，未另附新签署的合同，未增加独占、转让、再许可或模型训练权。第三方工具信息和预览标注以原说明为准。

## 7　时长

本片共 336 帧，24 fps 下 14.000 秒，最后一帧于 13.958333 秒开始。三镜时长依次为 4、5、5 秒。结算仍以原订单约定为准。

## 8　确认范围

上述为原文件及可复验记录。画面观感、实际设备的可移植性和最终接受由委托方核对，本文不代表平台重新评分或买方已确认。
