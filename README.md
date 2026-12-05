# Video Enhancement Tool / 视频增强工具

> **License / 许可:** Original code authored by bennix: **GPL-3.0-only**.
> Upstream and third-party material retain their original terms and notices.
> See [LICENSE](LICENSE) and [LICENSING.md](LICENSING.md) for the current licensing scope.


This project provides a Python script for enhancing video quality using super-resolution techniques.

本项目提供了一个使用超分辨率技术来提高视频质量的Python脚本。

## Features / 功能

- Upscales video resolution by 4x using ESPCN model
- Supports various video formats
- Automatic model download

- 使用ESPCN模型将视频分辨率提高4倍
- 支持多种视频格式
- 自动下载模型

## Requirements / 依赖

- Python 3.6+
- OpenCV
- NumPy
- MoviePy

## Installation / 安装

1. Clone this repository / 克隆此仓库
   ```
   git clone https://github.com/yourusername/video-enhancement-tool.git
   cd video-enhancement-tool
   ```

2. Install dependencies / 安装依赖
   ```
   pip install opencv-python numpy moviepy
   ```

## Usage / 使用方法

1. Place your input video in the project directory / 将输入视频放在项目目录中
   Make sure this filename is iput.mp4/ 确保文件名是input.mp4

2. Run the script / 运行脚本
   ```
   python videoenhance.py
   ```

3. The enhanced video will be saved as "enhanced_output.mp4" / 增强后的视频将保存为"enhanced_output.mp4"

## How it works / 工作原理

The script uses the ESPCN (Efficient Sub-Pixel Convolutional Neural Network) model for super-resolution. It processes the video frame by frame, enhancing each frame's resolution before reconstructing the video.

该脚本使用ESPCN（高效亚像素卷积神经网络）模型进行超分辨率处理。它逐帧处理视频，在重建视频之前提高每一帧的分辨率。

## License / 许可证

Original code authored by bennix is licensed under GPL-3.0-only 

本项目中 bennix 原创代码采用 GPL-3.0-only 

## Acknowledgments / 致谢

- ESPCN model from [TF-ESPCN](https://github.com/fannymonori/TF-ESPCN)
- OpenCV for image processing
- MoviePy for video handling

- ESPCN模型来自[TF-ESPCN](https://github.com/fannymonori/TF-ESPCN)
- 使用OpenCV进行图像处理
- 使用MoviePy处理视频

## Official distribution territory and assumption of risk

**Worldwide distribution excluding the European Economic Area (EEA).** The maintainer offers this non-commercial community release outside the EEA. The maintainer distributes this release free of charge, does not display advertisements in it, and does not collect or monetize users’ personal data in connection with its distribution. The EEA comprises the Member States of the European Union, Iceland, Liechtenstein and Norway. The maintainer does not offer official installers, system images, pre-built binaries, binary updates or support to persons located in the EEA. If you are located in the EEA, please do not download these materials from the maintainer’s official distribution channels.

**Source code and future releases.** The license accompanying each version governs that version. For any future version expressly released under separate terms excluding the EEA, persons located in the EEA must not download, clone or compile the covered source code to the extent provided by those terms and permitted by applicable law. This notice preserves rights already granted, including rights under applicable open-source and third-party licenses.

**Disclaimer and user responsibility.** To the fullest extent permitted by applicable law, the software and associated materials are provided “as is,” without warranty of any kind. Users assume the risks of their own acquisition, compilation, installation and use, and are responsible for complying with laws applicable to their conduct. Back up important data, isolate experimental workflows and verify automated output. To the fullest extent permitted by law, the maintainer disclaims liability for loss of data, damage to systems or other loss arising from such use. Mandatory statutory rights and liability that cannot lawfully be excluded remain unaffected.
