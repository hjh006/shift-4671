# #4671　复核路径与实际观察

原件从[固定来源](https://github.com/hjh006/shift-4671/releases/tag/v1.0.0)取得。使用 Linux x86_64、Python 3.12.16、Blender 4.3.2、FFmpeg / ffprobe 7.1.6-0+deb13u1。以下为可复制的步骤，目录准备命令因下载方式可变。实际复查用独立目录和 Python 读取每个文件摘要。结果见 [actual.json](actual.json)。禁止直接在已交付目录重新渲染，以免覆盖原帧。

### 核对分卷

核验文件夹放入本页同目录下的 release-sha256.txt 及 v1.0.0 的全部 19 个具名附件。使用新目录，避免与历史文件合并。先核对压缩包，再解压。

~~~sh
set -eu
sha256sum -c release-sha256.txt
mkdir original
for f in Shift-4671-Suite.zip Shift-4671-Frames-*.zip
do
    unzip -nq "$f" -d original
done
cd original
~~~

### 检查原件及媒体

进入原件根目录，路径下应直接存在 manifest.json 和 SHA256SUMS。仅对原始交付清单执行下面的检查。

~~~sh
set -eu
sha256sum -c SHA256SUMS
sha256sum manifest.json SHA256SUMS 01_project/Shift.blend
for file in 07_output/Master.mp4 08_preview/Preview.mp4 08_preview/S01/Preview.mp4 08_preview/S02/Preview.mp4 08_preview/S03/Preview.mp4
do
    ffprobe -v error -count_frames -show_entries stream=codec_type,codec_name,height,width,duration,nb_read_frames,avg_frame_rate,sample_rate,channels -of json "$file"
done
~~~

本次通过 439 条 SHA-256，母版逐个计数均为 336 帧。manifest.json 的 SHA-256 为 `f7c4772a3f497fb7c305d752813c3cb8e0e63ecaaf910d12508857c35487df05`，SHA256SUMS 自身为 `73ee590dd3ffb827f914a3f8012e07ad314e08970d69e1aeda34b9c17c36f1a0`。

### 按镜头读回原缓存与动作

先核对原脚本哈希，再在空输出目录执行原包脚本。两个输出目录均使用绝对路径，防止错误解析工作目录。命令默认在含有 manifest.json 的目录中运行。

~~~sh
set -eu
ROOT="$(pwd -P)"
OUT="$(mktemp -d)"
for name in Inspect MotionCheck
do
    blender --factory-startup -noaudio -t 3 -b -Y "$ROOT/01_project/Shift.blend" --python-exit-code 1 -P "$ROOT/09_evidence/$name.py" -- "$OUT/$name"
done
for scene in S01 S02 S03
do
    for file in Matrices.csv simulate_bake_report.json
    do
        cmp "$OUT/Inspect/$scene/$file" "03_cache/$scene/$file"
    done
done
for file in Assembly.json Clearance.csv Contact.csv FullViews.csv Parts.csv SocketAndShell.json Stack.csv Travel.csv WorldMatrices.csv
do
    cmp "$OUT/MotionCheck/$file" "09_evidence/$file"
done
~~~

本次两次 Blender 检查的退出码均为 0。新生成结果按字节核验 15/15 一致。以下三行取自原脚本本轮标准输出。

~~~text
AUDIT PASS S01 1 96 476 1 96 frames in memory (16 KiB). 5ef0aab8dfcf9707f8d387dcd38a53cbf7c150e797a28d2af128f6a5274f3258
AUDIT PASS S02 97 216 476 1 120 frames in memory (20 KiB). 5ef0aab8dfcf9707f8d387dcd38a53cbf7c150e797a28d2af128f6a5274f3258
AUDIT PASS S03 217 336 476 1 120 frames in memory (20 KiB). 5ef0aab8dfcf9707f8d387dcd38a53cbf7c150e797a28d2af128f6a5274f3258
~~~

### 重开场景和剪辑路径

将下面的只读代码存入原件目录以外的 CheckScene.py，将 CHECK 设为其绝对路径。按以下方式重新打开，记录见 actual.json 的 blender 字段。多场景切换后，须在对应场景的依赖图上读取求值矩阵。直接读取非当前场景的相机原始对象可能取得停留在第一帧的矩阵。

~~~sh
set -eu
for project in 01_project/Shift.blend 05_edit/Assembly.blend
do
    blender --factory-startup -noaudio -t 2 -b -Y "$PWD/$project" --python-exit-code 1 -P "$CHECK"
done
~~~

~~~python
import bpy, json, pathlib
from pathlib import Path
root=Path(bpy.data.filepath).parent.parent
assert bpy.app.version[:3]==(4,3,2)
data=[]
for sc in sorted(bpy.data.scenes,key=lambda s:s.frame_start):
    r=sc.render
    assert r.resolution_percentage==100 and (r.resolution_x,r.resolution_y,r.fps,r.fps_base)==(1280,720,24,1.0)
    detail=dict(scene=sc.name,first=sc.frame_start,last=sc.frame_end)
    if sc.sequence_editor and sc.sequence_editor.sequences:
        strips=sorted(sc.sequence_editor.sequences,key=lambda s:s.frame_final_start)
        frames=[]
        for s in strips:
            assert s.type=='IMAGE' and s.directory.startswith('//')
            folder=Path(bpy.path.abspath(s.directory)).resolve()
            assert folder.is_relative_to(root.resolve())
            start=s.frame_final_start
            assert len(s.elements)==s.frame_final_end-start
            for f,elem in enumerate(s.elements,start):
                assert elem.filename==f'F_{f:04d}.png' and (folder/elem.filename).is_file()
                frames.append(f)
        assert frames==list(range(1,337))
        detail.update(strips=len(strips),sequence_images=len(frames))
    else:
        assert not bpy.data.libraries
        assert not [m for m in bpy.data.images if m.source=='FILE' and not m.packed_file]
        assert sc.camera and sc.camera.animation_data
        assert (r.image_settings.file_format,r.image_settings.color_mode,r.image_settings.color_depth)==('PNG','RGB','16')
        assert r.filepath.startswith('//')
        poses=set()
        bpy.context.window.scene=sc
        for f in (sc.frame_start,(sc.frame_start+sc.frame_end)//2,sc.frame_end):
            with bpy.context.temp_override(scene=sc,view_layer=sc.view_layers[0]):
                sc.frame_set(f)
                dg=bpy.context.evaluated_depsgraph_get()
                assert dg.scene_eval.name==sc.name
                poses.add(tuple(round(c,6) for row in sc.camera.evaluated_get(dg).matrix_world for c in row))
        assert len(poses)>1
        cache=sc.rigidbody_world.point_cache if sc.rigidbody_world else None
        detail.update(camera_poses=len(poses),output=r.filepath,meshes=sum(o.type=='MESH' for o in sc.objects),materials=len(bpy.data.materials),engine=r.engine,device=sc.cycles.device,samples=sc.cycles.samples,transform=sc.view_settings.view_transform,look=sc.view_settings.look,rigid_baked=bool(cache and cache.is_baked),cache=cache.info if cache else None)
    data.append(detail)
print('CHECKED '+json.dumps(data,ensure_ascii=False))
~~~

### 独立时间线对照

在同一原件根目录用 Python 执行以下只读片段。FFmpeg 先完整解码，再按帧序对照缩图。每个数值为三个 RGB 通道在 8 位量程的平均绝对差。缩图和摘要依赖解码器版本。此检查辅助发现明显错位，不能排除每一个局部细节或极小时间差。

~~~python
from pathlib import Path
import hashlib,subprocess,json
def decode(item):
    return subprocess.check_output(['ffmpeg','-v','error','-xerror','-threads','2',*item,'-map','0:v:0','-filter_threads','1','-vf','scale=96:54:flags=area,format=rgb24','-threads','1','-f','rawvideo','-'],timeout=120)
def check(d):
    frame_bytes=96*54*3
    def frame_absmeans(a,b):
        assert len(a)==len(b)==frame_bytes*336
        return [sum(abs(x-y) for x,y in zip(a[p:p+frame_bytes],b[p:p+frame_bytes]))/frame_bytes for p in range(0,len(a),frame_bytes)]
    png=decode(['-framerate','24','-pattern_type','glob','-i',str(d/'04_render/*/*.png')])
    digest=hashlib.sha256(png).hexdigest()
    out={}
    for m in sorted((d/'07_output').glob('*.mp4')):
        v=decode(['-i',str(m)])
        means=frame_absmeans(png,v)
        out[m.name]=dict(count=len(means),PNG_RGB24_96x54_SHA256=digest,MP4_RGB24_96x54_SHA256=hashlib.sha256(v).hexdigest(),mean_MAE=round(sum(means)/len(means),5),max_frame_MAE=round(max(means),5),peak_frame=means.index(max(means))+1)
    return out
if __name__=='__main__':print(json.dumps(check(Path('.')),indent=2))
~~~
