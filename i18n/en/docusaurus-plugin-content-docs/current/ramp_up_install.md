# Install

Most readers probably have LabVIEW installed already, but if you don't, NI offers a free [LabVIEW Community Edition](https://www.ni.com/en/shop/labview/select-edition/labview-community-edition.html) that is perfect for learning on your own. It has the full capability of the Professional Edition, but the license is narrow: personal, non-commercial, non-industrial use only, and it does not cover teaching or research at degree-granting institutions. If your use falls outside that scope, you need a paid edition (Base, Full, or Professional); see NI's [edition comparison](https://www.ni.com/en/shop/labview/select-edition.html). Paid editions offer a 7-day trial, and since November 18, 2024 NI has sold both subscription and perpetual licenses.

To download it, you will need to create a free NI account by clicking 'Create an Account' in the top-right corner of the NI website. You will also use this account to activate the software after installation.

On Windows, installation is managed by the NI Package Manager (NIPM). When you run the installer, NIPM will ask you to select the components you want to install. For beginners, the default **LabVIEW Core** is sufficient. You can safely deselect additional hardware drivers (such as NI-DAQmx or NI-VISA) and specialized toolkits to save considerable disk space. After making your selections, follow the installation wizard to complete the setup, then log in with your NI account to activate the software.

### 32-Bit or 64-Bit, and Language

Unless you have a specific reason not to, install the 64-bit edition; it is the one NI develops first these days. The important rule is consistency: LabVIEW, its toolkits and drivers, any DLLs you call, and the LabVIEW Runtime Engine used to run built applications must all match in bitness—a 64-bit LabVIEW cannot load a 32-bit DLL or toolkit, and vice versa. Note also that 32-bit LabVIEW itself only runs on 64-bit Windows; there is no supported install on 32-bit Windows anymore.

Language and bitness used to interact: the Simplified Chinese UI was available only in the 32-bit edition for a long time. That changed with 2026 Q1, which added a 64-bit Simplified Chinese edition, so Chinese-speaking readers no longer have to choose between a Chinese interface and 64-bit.

### macOS

LabVIEW's macOS story has changed direction more than once. Commercial LabVIEW for macOS ended with 2023 Q3, but macOS support did not simply stop: since 2025 Q3, LabVIEW on macOS is available again as the Community Edition only, running on Apple Silicon. So on a Mac you can learn and experiment with the free edition, but for commercial work you should plan on Windows or Linux. Installation uses the standard `.dmg` package from the NI website.

### Linux

Since 2023 Q1, NI has provided official Linux package feeds for the supported distributions—Ubuntu, Red Hat Enterprise Linux (RHEL), and openSUSE—so on a supported distribution installation is straightforward: add NI's repository package for your distribution, then install LabVIEW with the standard package manager (`apt` on Ubuntu, for example). Supported distribution versions change over time, so check NI's LabVIEW support matrix for your LabVIEW version before you start, and prefer a listed combination, especially for anything beyond learning.

:::caution

The `alien` conversion described below is an old workaround for unsupported Debian-based distributions where only `.rpm` packages were at hand. It is not an NI-supported installation method, converted packages can break in subtle ways, and with the official feeds available it should rarely be necessary. Treat it as a last resort for learning, not as a setup to rely on.

:::

If you are running an unsupported Debian-based distribution and only have access to the `.rpm` packages, you can convert them to `.deb` format using the `alien` package conversion tool.

First, install `alien`:

```sh
sudo apt-get install alien
```

Next, extract the downloaded LabVIEW installation package. Navigate to the `rpm` subdirectory and convert the packages to `.deb` format. Since some RPMs are for legacy 32-bit systems, you can delete any files containing `i386` in their names before running:

```sh
sudo alien *.rpm --scripts
```

Finally, run the following command to install all the .deb packages:

```sh
sudo dpkg -i *.deb
```

LabVIEW will be installed in `/usr/local/natinst/LabVIEW-20xx-64` (where `xx` represents the version year). You can launch it by running `./labviewcommunity` from that directory.

The start menu shortcut included in the installation package might not work out of the box on some Debian distributions:

![images_2/image18.png](../../../../docs/images_2/image18.png "Linux system program start menu")

Linux desktop shortcuts are stored in `/usr/share/applications/`. Find the file named `labview64-20xx.desktop`, open it in a text editor, and update the `Exec` line to (replacing `20xx` with your version year, e.g. `LabVIEW-2021-64`): `Exec=/usr/local/natinst/LabVIEW-20xx-64/labviewcommunity %F`. This will enable launching LabVIEW directly from your system's application menu.

While using an officially supported OS is critical for commercial work, troubleshooting these configurations is a great way to deepen your technical knowledge during the learning phase.

The LabVIEW 2021 startup screen looks like this, offering options to create a new file or open existing ones:

![images_2/w_20211203094255.png](../../../../docs/images_2/w_20211203094255.png "LabVIEW startup screen")

If you choose to start a new project, LabVIEW provides several templates to help you begin quickly:

![images_2/w_20211203093945.png](../../../../docs/images_2/w_20211203093945.png "start a new project or VI")
