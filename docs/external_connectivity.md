# 调用其它外部程序或组件

LabVIEW 还可以连接或调用多种其它的外部程序与组件，而且相对来说比调用 DLL 更容易。

## Python

如果需要学习 Python 编程语言，推荐这个网页：https://py.qizhen.xyz。

### 安装 Python

LabVIEW 调用 Python 的代码，只能使用 Python 自己的解释器，所以必须要在电脑上安装 Python。需要注意的是，不同年份版本的 LabVIEW 支持的 Python 版本范围不同，而且这个范围一直在变：

| LabVIEW 版本 | 支持的 Python 版本 |
| --- | --- |
| 2018 | 引入 Python 节点 |
| 2021 | Python 3.6～3.9（移除了对 Python 2.7 的支持） |
| 2023 Q1 | 新增 Python 3.10；同时新增 Open Anaconda Python Session、Open Venv Python Session 两个节点 |
| 2025 Q1 | 新增 Python 3.11、3.12，支持范围为 Python 3.9～3.12 |
| 2026 Q3 | 新增 Python 3.13、3.14，支持范围为 Python 3.9～3.14 |

注意 Python 3.11、3.12 是 2025 Q1 才加入支持的，更早的 LabVIEW（包括 2023 Q3）并不能调用它们。新建项目时应选当前 LabVIEW 支持范围内、且 Python 官方仍在维护的版本，不要再用已经结束维护的老版本。

务必查阅 NI 官方的 LabVIEW 与 Python 版本兼容表，或已安装的 LabVIEW 自述文件，确认当前 LabVIEW 版本所支持的 Python 版本范围，再据此创建环境。为了避免环境冲突，强烈建议使用专业的工具来管理所需的库和环境。Python 最常用的环境管理工具是 Conda。在开源社区中最流行的包含 Conda 和 Python 的安装包是 [Miniconda](https://docs.conda.io/en/latest/miniconda.html )，和 [Anaconda](https://www.anaconda.com/ )。Miniconda 比较精简，安装包只包含了最核心的库，其它库可等到需要时再安装。它适合入门级的 Python 用户。Anaconda 的安装包比 Miniconda 大了大约十倍，包含了几乎所有常用的库，适合有大硬盘空间的用户使用。

下载安装包时，需要注意它是 64-bit 还是 32-bit 的。这个设置必须与 LabVIEW 相同，也就是 64-bit LabVIEW 只能调用 64-bit Python。软件下载后，直接安装即可。

在 Linux 上安装 Conda 后，Conda 在打开终端时就会自动启动。这时，用户会发现终端提示符的格式与之前不同了。如果不希望自动启动 Conda，可以使用如下命令将其关闭： 

```sh
conda config --set auto_activate_base false
```

在 Windows 上，需要通过 Conda 安装包创建的开始菜单启动带有 Conda 的 PowerShell，或命令行窗口。比如，在开始菜单里找到“Anaconda Prompt”，然后点击它启动 Conda。

我们需要为 LabVIEW 调用的 Python 程序创建一个新的环境，以避免它与其它 Python 程序有冲突。创建新环境使用 conda create 命令，同时为新的环境起名为 lv，并设置新环境中 Python 的版本。下面以 Python 3.12 为例（LabVIEW 2025 Q1 及更高版本支持；如果用的是更早的 LabVIEW，请先按上表查兼容范围，再选一个受支持的版本）：

```sh
(base) qizhen@deep:~$ conda create --name lv python=3.12
```

使用 conda env list 命令可以列出所有已创建的环境。并且显示出每个环境所在的文件夹路径。我们需要记住这个路径，在配置 LabVIEW 调用 Python 代码时，会用到这一路径。

```sh
(base) qizhen@deep:~$ conda env list
# conda environments:
#
base                  *  /home/qizhen/anaconda3
lv                       /home/qizhen/anaconda3/envs/lv
```

上面列出的两个环境中，lv 是新建的，base 是默认的环境。对新创建的环境进行配置或测试，需要首先切换到新环境。运行 conda activate 命令进行切换：

```sh
(base) qizhen@deep:~$ conda activate lv
(lv) qizhen@deep:~$ 
```

可以看到，命令提示中的环境名 (base) 已经被切换为 (lv) 了。接下来我们就可以配置当前的环境，比如使用 pip 命令安装 Python 的库，或者运行某段 Python 代码。


### 调用 Python 的方法

在 LabVIEW 2018 之前，只能通过调用 EXE 的方式，把 Python 解释器当作一个应用程序启动起来，再通过设置命令行参数的方式来运行相应的 Python 程序。其它脚本语言的程序也可以通过此方式来调用。由于 Python 越来越普及，LabVIEW 在 2018 之后增加了三个专用于调用 Python 程序的节点。

![images_2/z113.png](images_2/z113.png "调用 Python")

这三个节点分别是：
* Open Python Session： 用于启动 Python 解释器。它有两个参数，一是“Python version”，表示 Python 解释器的版本，必须落在当前 LabVIEW 支持的范围内（见上表）。上图是笔者早年用 LabVIEW 2021 时的截图，当时只支持 Python 3.6～3.9，所以填的是 3.9；现在新建程序应按自己的 LabVIEW 版本填受支持的版本，例如 3.11 或 3.12。另一个参数是“Python path”，表示 Python 解释器的位置。如果电脑上安装了多个 Python 解释器，或多个环境，一定要选择那个为 LabVIEW 准备的那个 Python 解释器的路径。
* Python Node： 用于调用一个 Python 代码中的函数。输入“module path”是被调用 Python 程序的文件路径；“function name”是 被调用的 Python 程序的函数名。这个节点下部可拉伸的部分，用于设置传递给 Python 函数的参数，以及读取 Python 函数的返回值。Python Node 的配置方法比调用 DLL 简单，可以使用链接的常量或控件来指定参数的数据类型，当然这些数据类型必须与 Python 程序中的设置保持一致。
* Close Python Session： 调用结束后，用于关闭 Python 解释器。

自 LabVIEW 2023 Q1 起，打开会话还有两个更省事的节点：Open Anaconda Python Session 和 Open Venv Python Session。它们分别直接按 Anaconda 环境、Python venv 虚拟环境来启动解释器，省去了手工填写解释器路径和版本号的麻烦。用 Conda 管理环境时优先用前者，用 venv 时用后者；普通的 Open Python Session 则适用于直接指定某个解释器安装的场合。

### 编写一个测试 VI

每次创建一个 Python 程序文件（*.py 文件），写好相应的函数，再回到 LabVIEW 中去调用，是比较麻烦的。为了更方便的做演示，笔者希望直接在 VI 程序框图上写 Python 代码，然后运行。对此，只需要稍微改造一下上图中的 LabVIEW 代码：

![images_2/z114.png](images_2/z114.png "直接运行 Python 代码")

Python 代码的函数被写在一个字符串常量中。程序运行时，先把代码保存到一个临时生成的 .py 文件中，然后调用 Python Node 运行刚刚保存的 .py 文件就可以把字符串常量中的 Python 函数运行起来了。如果字符串常量中的 Python 代码中只有一个函数，那么我们可以使用上图程序中的[“匹配正则表达式”节点（Match Regular Expression）](data_string#正则表达式)，把 Python 函数的函数名自动提取出来。

对于上面的这段代码，如果把它做成一个子 VI，然后把 Python 代码作为输入，这样使用起来就更方便了。制作这样子 VI 的难点在于“Python Node”所需的输入输出是可变的，我们能制作一个参数数量和数据类型可变的子 VI 吗？就像“Python Node”这样？答案是肯定的，但是它比普通子 VI 制作起来要更复杂一些。有兴趣的读者可以参考 [XNode](oop_xnode) 一节。

制作 XNode 比较复杂，我们这里选用一个简单的折中方案：把除了 Python Node 和 Close Python Session 之外的所有节点都放入一个子 VI：

![images_2/z115.png](images_2/z115.png "装载 Python 代码字符串的子 VI")

这样，演示 VI 会变得更加简洁：

![images_2/z116.png](images_2/z116.png "调用 Python 代码演示 VI")

#### 工程实践建议：

上述“即时生成 .py 文件”的方法非常适合快速演示和测试简短代码。但在开发大型工程项目时，不建议在生产环境中使用这种方式。频繁的磁盘读写会降低性能，且动态生成的临时文件会让错误调试变得非常困难。建议将成熟的 Python 代码保存为独立的 .py 模块文件，并在 LabVIEW 中通过路径直接调用。


### 输入输出参数设置

上图 VI 中的 Python 代码非常简单，它只有一个名为 my_add 的函数：

```python
def my_add(a, b):
	return a + b
```

函数有两个输入参数： a 和 b。函数返回 a+b 的值。因此，在 LabVIEW 程序中，把整数 2 和 3 输入给这个 Python 函数时，函数的返回结果是 5。

Python 的变量和输入输出参数可以是动态类型的，也就是说，在 Python 代码中不需要预先定义变量的数据类型，Python 解释器会在运行时检查变量的数据类型是否合法。所以，对于同样一段 Python 代码，LabVIEW 可以采用不同的输入输出参数类型。比如，把实数 2.6 和 3.7 传递给同样一个 Python 函数，函数的返回值为 6.3。

![images_2/z117.png](images_2/z117.png "使用实数参数")

字符串也行：把字符串 “2” 和 “3” 传递给同样一个 Python 函数，函数的返回值为字符串 “23”，也就是把两个输入字符串衔接起来。

![images_2/z118.png](images_2/z118.png "使用字符串参数")

数组也可以：行为与字符串类似，返回值是把输出两个数组衔接起来。把数组 [2, 3] 和 [4, 5] 传递给同样一个 Python 函数，函数的返回值是数组 [2， 3， 4， 5]。

![images_2/z119.png](images_2/z119.png "使用数组参数")

甚至簇也行，但是行为和预期的也许不太一样。

LabVIEW 的簇传递给 Python 时，会被转换为元组（Tuple）。自 LabVIEW 2021 起，如果簇中的元素都带有标签（label），它还会被转换为命名元组（NamedTuple）：在 Python 代码中既可以通过下标（如 x[0]）访问元素，也可以通过簇元素的标签名（如 x.element_name）来访问，可读性好得多。反过来，元素没有标签的簇只能得到普通元组，想用命名元组就必须先给每个元素加上标签。

元组与数组比较类似，简单来说，元组可以看做是一个不可变的数组。元组的“+”运算也与数组的运算相似，都是把两个输入数据衔接在一起。因此，把拥有两个元素的簇 (2, 3) 和 (4, 5) 传递给同样一个 Python 函数，函数的返回值是一个拥有 4 个元素的簇： (2, 3, 4, 5)。

![images_2/z120.png](images_2/z120.png "使用簇参数")

在上述的程序中，如果传入的两个参数具有不同的数据类型，比如一个参数是实数，另一个是字符串，那么 Python 解释器在运行时，会发现实数与字符串无法进行“+”操作，从而报错。

在 Python 代码中可以为变量添加建议数据类型，比如下面的代码，输入参数的建议数据类型是字符串：

```python
def string_concat(a: str, b: str) -> str:
	return a + b
	
print(string_concat(2, 3))
```

但是，建议数据类型毕竟只是“建议”，即便把整数作为参数传给这个函数，Python 解释器也并不会报错。（Python 中有专用的工具和开发环境，可以检查报告这种类型错误，所以在 Python 代码中加入建议数据类型是有意义的。） LabVIEW 在调用这个函数时，也同样可以输入其他类型数据而不出错。

如果 Python 函数参数的类型是数值、字符串或簇（在 Python 中是 tuple），那么这些参数就是通过值传递的，Python 函数内部的任何操作都不会改变这些参数在函数外部的值。在 Python 函数内部，如果得到了某个数值、字符串或元组类型的数据，是不能够通过输出参数的方式，把这些数据传递给 VI 的，只能通过返回值把它们从 Python 传递到 LabVIEW。数组（在 Python 中对应 list）也一样要遵守 LabVIEW 的数据流规则：Python 函数可以在内部修改这个 list，但修改后的结果必须经由 Python Node 上配置的输出端子或返回值送回 LabVIEW，后文还会专门说明。比如下面这个 VI：

![images_2/z121.png](images_2/z121.png "使用数组输出")

它调用了一个叫做 append_array 的 Python 函数，函数没有返回值。函数有两个输入，分别是字符串数组 a，和字符串 b。在 Python 函数内部，对两个输入数据都做了改变，首先把 b 复制一份在衔接起来，如果 b 的输入值是 "pig"，在操作后，b 在函数内的值就变成了 "pigpig"。接下来又把字符串 b 追加在数组 a 后面。如果 a 的输入值是 ["dog", "cat"]，在操作之后，就会变成是 ["dog", "cat", "pigpig"]。

运行上图的 VI，控件 a out 中的数据是 ["dog", "cat", "pigpig"]，能看到 Python 函数内部对数组 a 的改变——但这不是因为数组是“传引用”的，而是因为 Python Node 上为 a 配置了输出端子并连接到了 a out，修改后的数据是从这个输出端子流出来的。输入数据 b 是一个字符串，Python 函数内部对它的改变不会输出出来，所以控件 b out 中的数据与输入相同，仍然是 "pig"。

Python 允许函数有多个返回值，比如运行下面的程序，将会得到 x = 5; y = "pig":

```python
def return_both(a, b) -> str:
	return a, b
	
x, y = return_both(5, "pig")
```

返回多个数据只是为了书写方便，但它本质上相当于 Python 函数只返回了一个类型为 tuple 的数据 (5, "pig")。在 LabVIEW 中，可以使用簇来接收 tuple 数据。运行下面的 VI，就会看到簇控件 "return value" 中的数据为 (5, "pig")：

![images_2/z122.png](images_2/z122.png "返回多个数据")

LabVIEW 调用 Python 函数只能传递以上介绍到的几种简单数据类型，复杂类型，比如类、map 等是无法直接传递给 Python 函数的。如果需要处理复杂类型的数据，可以把复杂数据类型拆解成简单数据类型再传递，或者把复杂类型数据平化成 [JSON 或 XML](data_string) 再传递。


#### 关于数组和可变对象的数据传递

数组在 Python 中对应 list。Python 语言本身是“传对象引用”的，list 又是可变对象（Mutable），函数内部用 append 之类的方法改动它，看起来像是“传引用”。但在 LabVIEW 这一侧，数据要在 LabVIEW 数组和 Python list 之间转换，整个调用必须符合 LabVIEW 的数据流规则。

因此，如果你在 Python 函数内部修改了传入的数组，必须在 LabVIEW 的 Python Node 上配置对应的输出端子（Output）或返回值（Return value），并把该输出端子连接到后续程序中，才能在 LabVIEW 中获取到修改后的数据。

这不是像 C 语言指针那样“原地修改”LabVIEW 输入控件的值；LabVIEW 依然遵循“左进右出”的数据流原则。如果只连接输入而不连接输出，LabVIEW 后续代码中的数组将保持原样，不会被 Python 代码改变。

### 应用实例

大多数可以用 Python 实现的功能，仅用 LabVIEW 也能实现。但是，Python 仍然具有一些明显优势，最重要的一点是 Python 拥有强大的开源社区。开源社区为 Python 贡献了海量的开源免费资源包（或者库函数），其中一些资源还是其它任何语言上都无法找到的，比如在人工智能领域，主流的深度学习框架（如 PyTorch）都以 Python 作为主要接口，相关的模型、工具和社区资源也大多先在 Python 生态里出现。（PyTorch 起源于 Lua 语言的 torch 库，但 torch 已经停止开发了。）

我们挑选一个小功能演示一下 LabVIEW 调用 Python 代码：生成 QRCode。LabVIEW 本身不具备生成 QRCode 的功能，它只能通过包装某些开源库来实现这一功能。Python 拥有这样的开源库，比如 Python 的 qrcode 库。首先在 Python 环境中，使用 pip 命令安装这个库（下面的输出是笔者早年在 Python 3.9 环境中的记录，现在按受支持的版本创建环境后，包的版本号会有所不同，步骤不变）：

```
(base) qizhen@deep:~$ conda activate lv
(lv) qizhen@deep:~$ pip install qrcode[pil]
Collecting qrcode[pil]
  Downloading qrcode-7.3.1.tar.gz (43 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 43.5/43.5 kB 2.7 MB/s eta 0
00:00
  Preparing metadata (setup.py) ... done
Collecting pillow
  Downloading Pillow-9.2.0-cp39-cp39-manylinux_2_28_x86_64.whl (3.2 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 3.2/3.2 MB 4.4 MB/s eta 0:0
:00
Building wheels for collected packages: qrcode
  Building wheel for qrcode (setup.py) ... done
  Created wheel for qrcode: filename=qrcode-7.3.1-py3-none-any.whl size=40386 sha256=ff22258cd1a100
c88e4636b93a077a5ad0319933e434e098140210242f0637c
  Stored in directory: /home/qizhen/.cache/pip/wheels/93/54/16/55cec87f8d902ed84b94ab8fdb7e89ae1158
06e130bc83b03
Successfully built qrcode
Installing collected packages: qrcode, pillow
Successfully installed pillow-9.2.0 qrcode-7.3.1
(lv) qizhen@deep:~$ 
```

Python 中很多图像处理相关的函数都是用到了 pillow，一个图像处理库。所以，在安装 qrcode 的同时也安装了 pillow。

安装好所需的库，我们就可以编写一个 VI，让它通过 Python 代码去调用这个 qrcode 库了：

![images_2/z123.png](images_2/z123.png "生成 QRCode 的程序")

在这个演示 VI 中，有一个名为 gen_qrcode 的 Python 函数，它的功能就是调用 qrcode 库函数来生成一个 QRCode。在这个简单演示中，所有设置，比如 QRCode 的尺寸、风格等都采用了默认值，所以代码极其简洁。这个 Python 函数有两个输入参数，一个是 QRCode 的内容，演示程序中使用了本书的主页网址作为内容；另一个参数是生成 QRCode 的保存位置，演示中生成了一个临时文件来保存它。VI 在生成 QRCode 后，又把它显示在了 VI 前面板的图片控件上：

![images_2/z124.png](images_2/z124.png "生成的 QRCode")

现在可以扫码打开本书的主页了。



## ActiveX

先说明本节的定位：ActiveX 是 Windows 平台上的遗留技术。本节保留它，是为了维护老系统、以及调用 Office 自动化这类至今仍以 COM 为接口的服务，而不是推荐在新项目中选用它。几个标志性的退役时间点：Flash 已于 2020 年底终止支持，Internet Explorer 已于 2022 年 6 月退役，Windows Media Player 的 ActiveX 控件也随那一代 Windows 生态一同老去。早年靠 ActiveX 往前面板里塞网页、Flash 动画、媒体播放器的做法，今天都不应再照搬：浏览网页请改用 LabVIEW 2026 Q1 起提供的原生 Web Browser 前面板控件（见下文），其余需求也应先找原生控件或 .NET 方案。

使用 ActiveX 还有两个硬约束：它只在 Windows 上可用；控件的位宽必须与 LabVIEW 一致，32 位 LabVIEW 只能加载 32 位 ActiveX 控件，64 位 LabVIEW 只能加载 64 位的，许多老控件只有 32 位版本，这也是老程序难以迁移到 64 位 LabVIEW 的常见原因之一。

### ActiveX 控件

提起 ActiveX，一般是指基于标准 COM 接口来实现对象连接与嵌入的 ActiveX 控件。ActiveX 控件最早是针对微软的 Internet
Explorer 设计的。通过定义容器（调用 ActiveX 控件的程序）和组件（ActiveX 控件）之间的接口规范，用户可以很方便地在多种容器中使用 Active 控件，而不必修改控件的代码。ActiveX 控件支持网页通过脚本和控件交互，产生更加丰富的效果。

后来，ActiveX 规范被更广泛地应用到了各种软件领域。越来越多的软件采用了这一规范，并制作出了大量功能丰富的 ActiveX 控件。使用 LabVIEW 来制作一个 ActiveX 控件也许理论上可行，但操作起来非常麻烦，至今还未看到有人这样做过。早年在 LabVIEW 中使用 ActiveX 控件相当方便，网页浏览、Flash 动画播放等功能都是这样加上去的；但如上所述，这些用法所依赖的 Flash、IE 等平台已经退役，今天只剩下维护老程序时还会遇到。

本书的目的主要是介绍 LabVIEW 语言，有关 ActiveX 的规范及其控件的内容可以参考有关书籍。假如仅仅作为 ActiveX 控件的使用者，那就用不着去详细学习 ActiveX 的规范，只要知道需要用到的控件有哪些方法属性，并且会实际使用就可以了。

### 使用 ActiveX 控件

使用 ActiveX 控件首先需要在 VI 的前面板上创建一个 ActiveX 容器，该控件在控件选板“新式 -\> 容器”中。在 ActiveX 容器控件的右键菜单中选择“插入 ActiveX 对象”，LabVIEW 即会列出所有的可被使用的 ActiveX 控件：

![选择 ActiveX 对象](images/image366.png)


选中一个控件，就可以把它放置在 VI 前面板上的 ActiveX 容器中了。但是，并非所有在“选择 ActiveX 对象”对话框中列出的 ActiveX 控件都可以直接在 LabVIEW 中使用。有些 ActiveX 控件是有版权的，需要得到它的生产厂家的授权后，才可以使用。

#### 浏览网页

现在要在前面板上浏览网页，首选 LabVIEW 2026 Q1 起提供的原生 Web Browser 前面板控件：它由 LabVIEW 自己提供，不依赖 IE 内核，能正常渲染现代网页，也没有 ActiveX 的位宽和注册问题。下面的 ActiveX 做法只作为维护老程序时的参考保留。

老做法是利用 IE 提供的 ActiveX 控件浏览网页：先在 VI 的前面板上放置一个 ActiveX 容器，然后插入“Microsoft Web Browser”控件。这个控件是 IE 内核，IE 已于 2022 年 6 月退役，许多现代网页在它里面无法正常显示，也不该再把它放进新程序。

在新版的 LabVIEW 中，已经把一些常用的 ActiveX 控件和.NET 控件放置在了控件选板上（位于“.NET 与 ActiveX”控件选板），它包括网页浏览控件、Windows Media Player 等，可以直接选择使用：

![使用 ActiveX 的控件选板](images/image367.png)

这些控件是由其它公司提供的 ActiveX 和 .NET 控件，并不是由 LabVIEW 提供的。维护老程序、需要浏览网页时，调用“WebBrowser”控件的“Navigate”方法就可以了（新程序请改用上面说的原生 Web Browser 控件）：

![调用浏览器控件的“浏览”方法](images/image368.png)

运行调用了“Navigate”方法的程序，被浏览的网页就会出现在页面上：

![浏览网页的界面](images/image369.png)

这里需要注意的是，ActiveX 控件通常都提供了大量的属性和方法。如果想了解这些属性和方法的使用，需要查看这个 ActiveX 控件的帮助文档。如果无法找到相关文档，可以联系 ActiveX 控件的生产厂家以寻求帮助。

#### 播放 mp3 音乐（遗留示例）

Windows Media Player ActiveX 控件具有媒体播放的功能，这是早年常见的用法；该控件随旧版 Windows 生态一同老去，新程序不应再依赖它，这里仅作为维护老程序的示例保留。下图是使用 Windows Media Player ActiveX 控件的 VI 前面板：

![使用 Windows Media Player ActiveX 控件的 VI 前面板](images/image370.png)

程序框图如下：

![实现媒体播放的程序框图](images/image371.png)



### ActiveX 控件的事件

ActiveX 控件除了属性和方法之外，还可能会产生一些事件。以“Microsoft Toolbar Control”（工具条）控件为例，当用户点击工具条上的按钮时，它会产生一个“Button Click”事件。

LabVIEW 的事件结构无法捕获这些事件，但是可以通过回调 VI（专门用于处理这个事件的 VI）的形式来处理这些事件。此时，需要使用函数选板中的“互联接口 -\>ActiveX-\> 事件回调注册”节点来注册 ActiveX 事件的回调 VI。

事件回调注册节点有三个输入参数：“事件”、“VI 引用”和“用户参数”。在使用这个节点时，首先需要把 ActiveX 控件传递给“事件”参数，然后在这个参数的下拉框中选取需要处理的事件。比如，我们需要处理的是“Toolbar”控件的“ButtonClick”事件：

![选择 ActiveX 的事件](images/image373.png)

选取了事件之后，就要考虑是否需要传递某些用户参数。事件回调注册函数的“用户参数”，默认采用变体数据类型，它可以接收用户指定的任何类型的数据，使用者可以根据自己的需传把某些数据递给回调 VI。比如，假设回调 VI 需要记录主 VI 的名字，就可以把主 VI 的名字（一个字符串）作为用户参数传递给这个事件回调注册函数的“用户参数”。回调 VI 在被调用时，就会得到这个传递进来的数据。 

在我们的示例中，我们打算实现这样的功能，在“oolbar”控件产生“ButtonClick”后，它的回调 VI 抛出一个对应的 LabVIEW 用户自定义事件，以便在主程序的循环事件结构中处理相关的事件。这样可以在代码一处集中处理所有的事件，提高程序可读性。因此，我们需要把用户自定义事件相关的引用传递给回调 VI，所以这里的用户参数就是这个用户自定义事件。示例中使用的 Event 类和相关VI，以及回调 VI 的使用在[界面程序](pattern_ui#回调-vi)一节中有详细的介绍。

设置好用户参数，鼠标右键点击“VI 引用”参数，即可为这个事件创建一个回调 VI：

![创建回调 VI](images/image374.png)

新创建出的回调 VI 没有任何程序代码，但是，事件相关的输入参数已经被放置在 VI 上了，它们包括：“事件通用数据”、“控件引用”、“事件数据”和“用户参数”：

![刚创建的回调 VI 的前面板与框图](images/image375.png)
![刚创建的回调 VI 的前面板与框图](images/image376.png)


事件数据是 ActiveX 控件产生事件时，同事件一起发出的数据。在“Toolbar”控件产生“ButtonClick”事件时，它同时发出的数据是按钮的引用。通过这个按钮的引用，我们可以得到按钮的相关信息，比如我们在程序中需要用到的按钮的 “Key（标签）”。

我们的回调 VI 所要做的工作，就是得到被点击的按钮，然后抛出一个以按钮标签为名的 LabVIEW 用户自定义事件。程序中未使用到的输入参数也不能删除，仍旧保留在框图中即可。

![事件处理程序](images/image377.png)


经过这个简单的回调函数的处理，ActiveX 控件的事件，被转换成了 LabVIEW 的用户自定义事件。这样，就可以在主程序的循环事件结构中添加相关的处理代码了：

![主程序中处理 Stop 按钮被按下的分支](images/image378.png)


### ActiveX 文档

Microsoft Office 等软件提供的服务，可以让它们的文档通过 ActiveX 容器在其它应用程序中显示出来。这样的文档就是 ActiveX 文档。在 LabVIEW 中的 ActiveX 容器中，除了插入控件，也可以插入 ActiveX 文档，比如选择插入一个图表文档：

![插入图表 ActiveX 文档](images/image379.png)


与 ActiveX 控件不同，ActiveX 文档不能通过 LabVIEW 程序来修改。在 ActiveX 文档的鼠标右键上选择“编辑对象”，文档相关的编辑器就会被打开（比如 Microsoft Office），必须通过这个编辑器来编辑相关的文档：

![图表 ActiveX 文档的编辑器](images/image380.png)


编辑好了的 ActiveX 文档的效果如下图所示：

![使用图表 ActiveX 文档](images/image381.png)



### ActiveX 自动化

ActiveX 在广义上是指微软公司的整个 COM 架构。LabVIEW 可以通过 ActiveX 自动化来调用那些基于 COM 架构提供出来的、而又没有对应的 ActiveX 控件的服务。

由于没有对应的控件，LabVIEW 就不能直接从控件得到这个 ActiveX 对象的引用。因此，需要使用“互联接口 -\>ActiveX-\> 打开自动化”函数来创建一个 ActiveX 对象并得到它的引用。使用这个函数时，需要为创建的 ActiveX 对象指定类型：首先把打开自动化拖到程序框图上，然后为其“自动化引用句柄”输入创建一个常量，再用右键点击创建出来的常量，为其选择 ActiveX 类：

![创建 ActiveX 对象](images/image382.png)


假如我们需要使用微软提供的文本朗读服务，我们需要选择 ActiveX 对象对话框中，选择“Microsoft Speech Object Library”类型库，再选择“ISpeechVoice”对象：

![选择 ActiveX 对象对话框](images/image383.png)

这样，我们就创建了一个 ActiveX 对象。在后续的程序中可以使用属性节点和调用节点来设置 ActiveX 对象的属性或调用方法。调用“ISpeechVoice”的“Speak”方法，可以让计算机把一段文本朗读出来。例如，运行下图中的程序，可以让计算机读出“I love LabVIEW!”这句话。

![朗读文本](images/image384.png)


## .NET

.NET 是微软提供的一套软件开发平台，市面上有大量的 .NET 类库和服务可供调用。在 LabVIEW 中使用 .NET 对象的方法与 ActiveX 类似（构造、属性、方法、事件），但先要分清两条完全不同的线，选错了线，程序集根本加载不进来：

| | .NET Framework 4.8 | .NET 8 |
| --- | --- | --- |
| 定位 | Windows 上的遗留运行时，微软只做维护 | 现代跨平台运行时，仍在演进 |
| LabVIEW 支持 | 长期以来一直支持 | 2024 Q3 预览，2025 Q1 起在 Windows 上正式支持，2026 Q3 扩展到 Linux |
| 前面板容器 | 支持：.NET 容器里放 WinForms 控件 | 不支持：前面板 .NET 容器至今只有 .NET Framework 4.8 / WinForms 这一条线 |
| 典型用途 | 维护老程序、往前面板上放现成的 WinForms 控件 | 在框图上调用现代类库（数据处理、通信、第三方 SDK 等） |

也就是说，往前面板上嵌入 .NET 控件，用的仍是 .NET Framework 4.8 和 WinForms；想用 .NET 8 的类库，则是在框图上通过 .NET 节点调用，不涉及前面板容器。两条线的程序集不能混用：为 .NET Framework 编译的程序集不能在 .NET 8 会话里加载，反之亦然，引用之前先确认程序集的目标框架。

在框图上调用 .NET 对象，常用的是“互联接口 -\> .NET”选板上的几个节点：Constructor Node 创建对象，Property Node 读写属性，Invoke Node 调用方法，事件则用 Register Event Callback 节点注册回调 VI（与 ActiveX 事件回调的用法类似，回调里把通知转成 LabVIEW 用户事件再交给事件结构处理）。用完之后要用 Close Reference 关闭引用。更完整的说明见[网络服务、.NET 与 ActiveX 接口](vi_server_for_net)一节。

下面这个例子是前面板容器的用法，属于 .NET Framework / WinForms 那条线，而且已经过时，仅作维护参考：.NET 库中也有网页浏览控件，在 VI 的前面板上放置一个 .NET 容器，然后插入“System.Windows.Forms”程序集中的“WebBrowser”控件：

![选择网页浏览.NET 控件](images/image385.png)

然后调用它的“Navigate”方法，即可浏览一个网页：

![浏览网页](images/image386.png)

需要提醒的是，这个 WinForms WebBrowser 控件内部是 IE 内核，属于遗留组件，IE 已于 2022 年 6 月退役，现代网页在其中多半无法正常显示。新程序要在前面板上浏览网页，请使用 LabVIEW 2026 Q1 起的原生 Web Browser 前面板控件，不要再用这个控件。

## EXE

借助“互联接口 -\> 库与可执行程序 -\> 执行系统命令”VI，可以在 LabVIEW 程序中调用另一个应用程序。这个 VI 通过命令行的方式打开 LabVIEW 之外的某个应用程序或系统命令，比如在 LabVIEW 中打开网页浏览器软件去浏览某个网页，打开记事本显示某个文本文件等。

下图中的例子是在 LabVIEW 中打开记事本软件的程序框图。

![调用其它应用程序](images/image387.png)

其它使用执行系统命令的示例可参考 `[LabVIEW]\examples\comm` 目录中的 Calling System Exec VI。

