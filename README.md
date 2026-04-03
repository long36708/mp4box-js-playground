# mp4box-js-playground

基于 MP4Box.js 的 MP4 文件解析测试工具

## 项目简介

本项目用于演示如何使用 MP4Box.js 在浏览器端解析 MP4 文件，读取视频的元数据信息，包括：

- 基本信息（文件名、大小、时长、品牌等）
- 轨道信息（视频轨、音频轨、字幕轨等）
- 编码格式（编解码器、分辨率、帧率、采样率等）
- **总帧数**（视频轨道的样本数）
- **解析耗时统计**（性能分析）

## 功能特性

### 支持的封装格式（Container Formats）

MP4Box.js 支持所有基于 **ISO Base Media File Format (ISO BMFF, ISO/IEC 14496-12)** 的文件格式，包括但不限于：

- **.mp4** - MPEG-4 Part 14（最常用）
- **.m4v** - MPEG-4 Video（Apple 视频容器）
- **.m4a** - MPEG-4 Audio（纯音频容器）
- **.mov** - QuickTime File Format
- **.3gp / .3gpp** - 3GPP Multimedia Files
- **.3g2 / .3gpp2** - 3GPP2 Multimedia Files
- **.avif** - AV1 Image File Format
- **.heic / .heif** - High Efficiency Image File Format
- **.mj2 / .mjp2** - Motion JPEG 2000
- **.caf** - Core Audio Format（部分支持）

### 支持的视频编码格式（Video Codecs）

MP4Box.js 可以解析以下视频编码格式的元数据：

- **H.264 / AVC** - `avc1`, `avc3`（最广泛支持）
- **H.265 / HEVC** - `hvc1`, `hev1`
- **AV1** - `av01`
- **VP8** - `vp08`, `vp8 `
- **VP9** - `vp09`, `vp9 `
- **MPEG-4 Visual** - `mp4v`
- **MPEG-2 Video** - `mp2v`
- **Motion JPEG** - `mjpa`, `mjp2`

### 支持的音频编码格式（Audio Codecs）

MP4Box.js 支持以下音频编码格式的元数据解析：

- **AAC** - `mp4a`（最常用，包括 LC、HE、HE v2 等配置）
- **AC-3 / Dolby Digital** - `ac-3`
- **EC-3 / Dolby Digital Plus** - `ec-3`
- **MP3** - `.mp3`, `mpa `（部分支持）
- **Opus** - `Opus`
- **Vorbis** - `vorb`
- **FLAC** - `fLaC`
- **ALAC** - `alac`（Apple Lossless）
- **AMR** - `samr`, `sawb`（窄带/宽带 AMR）
- **EVRC** - `sevc`（CDMA 增强可变速率编解码器）

### 支持的字幕/文本格式

- **WebVTT** - `wvtt`
- **TTML** - `stpp`
- **Text** - `text`
- **Subtitles** - `sbtl`

## 技术栈

- **Vue 3.5** - 渐进式 JavaScript 框架
- **Vite 8.0** - 下一代前端构建工具
- **UnoCSS** - 即时按需原子 CSS 引擎
- **mp4box.js** - JavaScript 版 MP4Box 工具，用于浏览器端 MP4 处理

## 快速开始

```bash
# 安装依赖
pnpm install

# 启动开发服务器
pnpm dev
```

## 参考链接

- [MP4Box.js 官方文档](https://github.com/gpac/mp4box.js)
- [MP4Box.js 在线演示](https://gpac.github.io/mp4box.js/)
- [文件检查工具](https://gpac.github.io/mp4box.js/test/filereader.html)
- [GPAC 项目](https://gpac.wp.imt.fr/)

## 注意事项

1. **文件大小限制**：由于浏览器内存限制，建议解析的文件不超过 2GB
2. **渐进式解析**：MP4Box.js 支持渐进式解析，无需等待整个文件加载完成
3. **moov 盒位置**：如果 moov 盒位于文件末尾（unfasted），需要先下载整个文件才能获取完整信息
4. **编码识别**：某些特殊或专有的编码格式可能无法正确识别，会显示为 `--`

## 可查看 moov box 位置

https://gpac.github.io/mp4box.js/test/filereader.html
