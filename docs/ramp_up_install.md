# 安装

大多数用户可能已经安装了 LabVIEW，若尚未安装，可前往 NI 官网[下载免费的 LabVIEW Community 版](https://www.ni.com/en/shop/labview/select-edition/labview-community-edition.html)进行学习。Community 版包含 Professional（专业版）的全部能力，生成程序没有水印；但授权范围有限：只限个人、非商业、非工业用途，不得用于学位授予机构（如高校）的教学和研究。超出这个范围，就需要购买付费版。

付费版分 Base、Full、Professional 等版本，各版本区别和购买方式见 NI 官网的[版本选择页面](https://www.ni.com/en/shop/labview/select-edition.html)（价格以官网为准，本书不列）。付费版可先试用 7 天；授权自 2024-11-18 起有订阅和永久两种方式可选。

下载 Community 版需注册 NI 账号，在官网右上角点击“Create an Account”即可免费创建。软件下载安装后还需要用到这个账号进行激活。

## 位数与界面语言

中文读者选版本时要先弄清位数和界面语言的关系：2026 Q1 起，64 位版才开始提供简体中文界面；在此之前，中文界面只有 32 位版，64 位版只有英文等界面。新装的话，优先装新版 64 位，既能用中文界面，也少受内存上限的限制。

位数一旦选定，要注意配套一致：工具包、调用的 DLL、以及生成的程序所用的 LabVIEW Runtime，都必须与 LabVIEW 的位数匹配（32 位程序配 32 位 DLL 和 Runtime，64 位同理），混用会直接报错。32 位 LabVIEW 本身只能运行在 64 位 Windows 上（靠系统兼容层运行），这一点安装时不用担心，担心的是上面说的配套问题。

## Windows 环境安装

在 Windows 上，安装过程非常标准化。下载在线安装程序后，会自动安装 NI Package Manager (NIPM)。NIPM 是 NI 的软件管理中心，后续的 LabVIEW 主程序、工具包以及硬件驱动程序（如 NI-VISA, DAQmx）都通过它进行管理。只需按照提示一步步点击“下一步”即可完成。

## Linux 环境安装

Linux 发行版本众多，LabVIEW 只官方支持其中一部分。自 2023 Q1 起，Linux 版的推荐装法是通过 NI 官方的发行版包源（feeds）安装：先按 NI 官网对应版本的说明，把 NI 的包源加入系统的包管理器，再用系统包管理器安装 LabVIEW，这样依赖关系和后续更新都由包管理器处理。官方支持的发行版包括 Ubuntu、RHEL、openSUSE，具体到哪个发行版版本配哪个 LabVIEW 版本，要以 NI 官网的支持矩阵为准，安装前先核对一遍，不要照着旧教程的版本号硬套（本书里涉及版本号的地方一律用 20xx 占位）。

装好之后，LabVIEW 的安装目录形如 `/usr/local/natinst/LabVIEW-20xx-64`（xx 代表版本号），在该目录运行 `./labviewcommunity` 即可启动 Community 版。系统启动菜单项保存在 `/usr/share/applications/` 下，形如 labview64-20xx.desktop；如果菜单项启动不了，可以用文本编辑器打开它，检查 Exec 一行指向的路径与实际安装目录是否一致，例如：`Exec=/usr/local/natinst/LabVIEW-20xx-64/labviewcommunity %F`。

![images_2/image18.png](images_2/image18.png "Linux 系统的开始菜单")

> 附注（非官方折腾手段）：如果用的是 Deepin 等非官方支持的 Debian 系发行版，网上流传一种把安装包里的 .rpm 用 alien 转成 .deb 再用 dpkg 安装的办法（`sudo apt-get install alien` 后在 rpm 目录运行 `sudo alien *.rpm --scripts`，删掉名字带 “i386” 的 32 位包，再 `sudo dpkg -i *.deb`）。这种办法风险不小：转换可能缺依赖、绕过了包签名校验，硬件驱动和包源更新也接不上，出了问题没有官方解决方案。只建议在纯软件学习时临时试试，不要用于项目开发；项目开发请务必选用官方支持的操作系统。

## macOS 环境安装

macOS 上的情况比较特殊：商业版 LabVIEW for macOS 止于 2023 Q3，2025 Q3 起 macOS 上只有 Community 版。也就是说，在 Mac 上可以用 Community 版学习和做个人项目，但没有可购买的商业版。在 Apple Silicon（M 系列芯片）的机器上下载时，注意选择与机器架构对应的 Community 版安装包；授权范围与其它平台的 Community 版相同（个人、非商业、非工业，不得用于学位授予机构的教学和研究）。

## 启动向导

LabVIEW 启动后的欢迎界面如下（截图以 LabVIEW 2021 为例，新版界面布局已有变化，不必与截图逐项对照），可以选择新建或是打开已有的文件：

![images_2/w_20211203094255.png](images_2/w_20211203094255.png "LabVIEW 启动画面")

如果选择新建，LabVIEW 会提供一些模板以便快速开始一个项目：

![images_2/w_20211203093945.png](images_2/w_20211203093945.png "创建新项目或 VI")
