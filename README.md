# 映简 / Clairframe

映简是基于 Carefree 2.6（轻尘）改造的 PotPlayer 皮肤。它让播放画面保持简洁，同时把字幕、音轨、倍速和全屏切换放在底栏。

## 功能

- 七档播放速度，支持 0.5×、0.75×、1.0×、1.25×、1.5×、2.0× 和 3.0×，并高亮当前档位。
- 有多个字幕或音轨可选时，显示对应入口。窗口缩窄时，底栏按优先级收起控件，并在需要时把播放时间移到进度条上方。
- 视频界面显示分辨率和文件格式，音频界面显示码率和格式。
- 支持视频、音频和音频迷你模式。迷你模式保留曲目标题和基本播放控制。

## 安装与设置

1. 将 `Clairframe.dsf` 放进 PotPlayer 安装目录下的 `Skins` 文件夹。也可以将源码文件夹放入 `Skins` 直接使用，确保 `VideoSkin.xml` 和 `Title.txt` 位于该文件夹的第一层。
2. 在 PotPlayer 中右键打开菜单，从皮肤列表选择 **映简**（**Clairframe**）。
3. 按 **F5** 打开选项，依次进入 **基本 → 进阶皮肤 → 在画面上输出皮肤 → 方式**，选择 **使用 Direct3D 11**。如果皮肤显示加载提示，请检查这一设置。

## 从源码打包

在仓库目录执行以下命令，可将 `v1.0` 标签中的运行文件打包为 `Clairframe.dsf`。

```sh
git archive --format=zip --output=Clairframe.dsf v1.0
```

## 致谢

映简基于 Carefree 2.6（轻尘）。Carefree 的皮肤源码注明，其基础是 FlyDonkey 的 theSimpleThing2 Black [noBorder]。
