# FFmpeg for Windows x64

在 [Actions](https://github.com/isalikai/ff_myself/actions/workflows/build-minimal-ffmpeg.yml) 手动运行 `build-minimal-ffmpeg`，默认分支为 `release/7.1`。默认只上传 Actions 产物。勾选 `publish_release` 才会更新固定的 `ffmpeg-minimal-win64` Release。

下载同次运行的 `ffmpeg-minimal-win64`，整包解压到空目录。保留所有 DLL、`COPYING.GPLv2.txt`、`LICENSE.libvpl.txt` 和 `SOURCES.txt`。后者记录 FFmpeg 源码版本、编译参数及依赖。配置日志单独上传为 `ffmpeg-config-log`。

| 能力 | 组件 |
| --- | --- |
| H.264 编码 | Intel QSV、AMD AMF、NVIDIA NVENC、CPU libx264 |
| 画面输入 | BGRA rawvideo 管道、gdigrab、lavfi、ddagrab |
| 输出 | MP4、分段 MP4、分片 MP4 |

## 验证硬件编码

工作流验证编码器已编入、管道可读取合成帧、CPU 编码可用、运行库完整和 MP4 分片结构。云端能列出编码器不代表实际显卡能启用它。请在安装了对应驱动的 Windows 机器上运行合成画面测试。以下命令不读取桌面。

```powershell
.\ffmpeg.exe -hide_banner -encoders
.\ffmpeg.exe -hide_banner -h encoder=h264_qsv
.\ffmpeg.exe -hide_banner -f lavfi -i "color=size=1920x1080:rate=2" -vf "scale=1920:1080,format=nv12,fps=2" -frames:v 4 -c:v h264_qsv -preset veryfast -bf 0 -async_depth 1 -f null -
.\ffmpeg.exe -hide_banner -f lavfi -i "color=size=1920x1080:rate=2" -frames:v 4 -c:v h264_amf -quality speed -usage lowlatency -f null -
.\ffmpeg.exe -hide_banner -f lavfi -i "color=size=1920x1080:rate=2" -frames:v 4 -c:v h264_nvenc -preset p1 -tune ll -f null -
```

硬件编码还受驱动、显卡型号和输出尺寸限制。硬编不可用时调用方可选 `libx264`。Intel QSV 使用 [Intel VPL 调度库](https://github.com/intel/libvpl)。[MSYS2 UCRT64 的 libvpl 包](https://packages.msys2.org/packages/mingw-w64-ucrt-x86_64-libvpl) 提供 `libvpl-2.dll`，应随整包保留。工位还需要匹配的 Intel 显卡及驱动运行时。

工作流在移除 MSYS2 搜索路径后检查 QSV 注册和 NV12 输入能力，并通过 libx264 验证实际格式转换。请根据上述 QSV 命令的退出码、输出帧数以及正式录制结果判断实机支持。
