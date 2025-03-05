## RStudio freezes when loading the plot3d package (macOS)

If RStudio freezes when loading the plot3d package, you will need to download and install Xquartz from [https://www.xquartz.org/](https://www.xquartz.org/). Please follow the directions in the Xquartz Installer. After installing Xquartz, restart RStudio. The problem should be fixed.

Xquartz is a graphics library that the plot3d package uses to render plots. It's unclear why some students have to download and install Xquartz separately, but it likely has to do with changes made in newer versions of macOS. 