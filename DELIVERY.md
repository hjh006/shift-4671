# Shift commercial — order #4671 official v1.0.0

**Full fixed release:** https://github.com/hjh006/shift-4671/releases/tag/v1.0.0

The tracked files below mirror the real acceptance manifest, rights and evidence of the released package. The editable source, 336 full rendered images and final video are in the downloadable release assets (not automatic Source code archives). To restore, extract Suite.zip plus all 14 frame volumes into the same directory with preserved relative paths, then run `sha256sum -c SHA256SUMS`. All paths in the following original README refer to this restored package.

# Shift　游戏手柄 · 拆件与复装

一条原创静音产品广告。14.000 秒，24 fps，1280 × 720，336 帧。成片从第 1 帧开始，第 336 帧的呈现时刻为 13.958333 秒。按 14 × 25 元计算为 350 元，平台成交报价 US$48.53。最终验收及结算以客户实际回复与订单记录为准。

## 播放与编辑

1. 解压全部文件到同一空目录，保留相对路径。在根目录用 sha256sum -c SHA256SUMS 逐文件检查。先看 07_output/Master.mp4，低码率预览及逐镜对照图在 08_preview。
2. 用 Blender 4.3.2 打开 01_project/Shift.blend。右上角选择 S01、S02 或 S03。每镜从时间范围首帧开始播放，可在相机视图和时间轴调整镜头。三个区间分别为 1–96、97–216、217–336。原生缓存和备份说明见 03_cache/README.md。
3. 商品材质采用可编辑 Principled BSDF，底色、金属度、粗糙度和微纹在材质节点中调整。每镜 5 盏矩形面积灯，Travelling softbox 的位置和旋转关键帧控制扫光。单次双边滤波由底色及法线引导，未使用 OIDN。1 场景单位对应 50 毫米。
4. 每镜输出至相对路径 //../04_render/S0x/F_，16 位 RGB PNG，Cycles CPU，每像素 22 个采样，AgX / AgX - Medium High Contrast。镜头和缓存保持独立，全部帧为原生渲染。05_edit/Assembly.blend 是使用相对路径的三段原生图像序列剪辑。主版无附加调色或插帧，以同顺序 PNG 直接编码。可在副本中用 sh 05_edit/encode.sh 重做 H.264 主版与四个代理，需要 FFmpeg 含 libx264。
5. 复验从完整副本的根目录执行下列命令。Blender 输出另存，不改交付帧。请选择尚不存在的检查目录。

```sh
blender -b 01_project/Shift.blend --python-exit-code 1 -P 09_evidence/Inspect.py -- review/cache
blender -b 01_project/Shift.blend --python-exit-code 1 -P 09_evidence/MotionCheck.py -- review/motion
blender -b 01_project/Shift.blend --python-exit-code 1 -P 09_evidence/InspectionViews.py -- review/views
blender -b 01_project/Shift.blend -S S01 -o //../review/S01/F_ -f 1,48,96
blender -b 01_project/Shift.blend -S S02 -o //../review/S02/F_ -f 97,156,216
blender -b 01_project/Shift.blend -S S03 -o //../review/S03/F_ -f 217,276,336
ffprobe -v error -count_frames -show_entries stream=codec_name,codec_type,width,height,r_frame_rate,avg_frame_rate,nb_read_frames,duration,pix_fmt,start_time:format=duration -of json 07_output/Master.mp4
```

## 动作与证据

实物参考、尺寸与设计说明见 reference-to-model.md。09_evidence/Views 中有正视、侧视、顶视与分解图，对照图使用同一工程的部件。

S01 左摇杆帽在托盘落位，S02 右摇杆帽轻落并分解上盖、按钮及十字键，S03 反序回装后南键回弹。回程力用向上等效加速度，真实法兰撞限位。精确装配为关键帧。

比较逐件编号、装配与复位世界矩阵、两处镜间衔接，测量摇杆角度、按键行程、限位反弹和指定接口名义净空。离散每帧检查允许求解容差，碰撞最小间距可能有极小负值。未作连续碰撞及制造认证。 每镜编号对象 477，含展示夹具 6。装配及镜间矩阵最大元素差 1.49e-08，南键行程 0.04600，限位回弹 0.00883。 数据见 09_evidence 下的 Assembly.json / Parts.csv / WorldMatrices.csv / Travel.csv / Clearance.csv / Contact.csv / SocketAndShell.json / Stack.csv / FullViews.csv。逐镜数值参见 03_cache。日志摘录保留实际输出，省略机器路径与滚动进度。build.log 是首次烘焙时的场景统计。之后完善了螺柱、接口边缘与握把防滑纹理，并对修订后的模型复查装配、接触和轨迹。 最终工程的物体计数与设置以各镜 simulate_bake_report.json 为准。ImageIntegrity.csv 记录从渲染器输出中移除本机文件路径元数据前后的文件摘要。已检查表内原片及视图 PNG 的 CRC，确认像素数据块逐字节不变。Render.csv 记录逐帧渲染与写出墙钟，包含同机负载差异，不作人工时或其他设备速率保证。

同一云端环境的新进程、独立路径下移入主工程，检查原生缓存、矩阵和网格，重渲首中尾及中点相邻帧共 12 张，解码 RGB48LE 摘要见 09_evidence/Rerender.csv。未实测另一台物理设备。主版为有损 H.264，336 帧 SSIM 平均 0.996092，最低 0.993014。计时与对照方法见 08_preview/Checks.json。协议、权属边界与客户核验见 RIGHTS.md 和 acceptance_matrix.csv。
