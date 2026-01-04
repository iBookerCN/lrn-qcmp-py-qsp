# 附录 A 安装所需软件

几乎任何项目的开始都涉及在您的计算机上找到或设置开发环境。本附录帮助您准备在线使用本书的示例（使用 Binder 或 GitHub Codespaces），或者安装您可以在本地使用的 Python 环境和 Microsoft 量子开发工具包。如果您遇到问题，请查看使用量子开发工具包的最新文档([`docs.microsoft.com/azure/quantum/install-overview-qdk`](https://docs.microsoft.com/azure/quantum/install-overview-qdk))，并在本书的存储库上提交问题([`github.com/crazy4pi314/learn-qc-with-python-and-qsharp`](https://github.com/crazy4pi314/learn-qc-with-python-and-qsharp))。

## A.1 在线运行示例

如果您想尝试本书中的示例而不安装任何东西，有两个很好的选择：

+   Binder ([mybinder.org](http://mybinder.org))，一个用于探索托管 Jupyter Notebooks 的免费服务

+   GitHub Codespaces，一个云托管开发环境

### A.1.1 使用 Binder

要使用 Binder，只需访问[`mybinder.org/v2/gh/crazy4pi314/learn-qc-with-python-and-qsharp/master`](https://mybinder.org/v2/gh/crazy4pi314/learn-qc-with-python-and-qsharp/master)。这可能需要几分钟，但 Binder 将启动一个新的 Jupyter Notebook 安装，其中包括您需要的 Python 包和 Q#支持。

警告：Binder 服务仅用于探索，在约 20 分钟的无操作后将会*删除*您的更改。虽然 Binder 是一个很好的入门方式，但如果您想继续开发量子程序，使用 GitHub Codespaces 或在您的机器上本地安装 Python 和量子开发工具包将很有帮助。

### A.1.2 使用 GitHub Codespaces

在撰写本文时，GitHub Codespaces 处于早期预览阶段，请访问[`github.com/features/codespaces`](https://github.com/features/codespaces)。有关如何使用 Codespaces 中的代码示例的说明，请查看该书的示例存储库[`github.com/crazy4pi314/learn-qc-with-python-and-qsharp`](https://github.com/crazy4pi314/learn-qc-with-python-and-qsharp)。

## A.2 使用 Anaconda 本地安装

在本书的第一部分，我们大量使用 Python 作为探索量子编程的工具，而在第二部分和第三部分，我们则同时使用 Python 和 Q#。这样做，我们依赖于量子开发工具包和几个 Python 库，这些库使得编写科学程序更加容易。因此，在本地安装时，使用科学软件发行版，如*Anaconda 发行版*([anaconda.com](https://anaconda.com))来帮助管理 Python 和其他科学编程工具会更容易。

### A.2.1 安装 Anaconda

要安装 Anaconda，请按照[`docs.anaconda.com/anaconda/install`](https://docs.anaconda.com/anaconda/install)中的说明操作。

警告 在撰写本文时，Anaconda 发行版附带 Python 2.7 或 3.8。Python 2.7 于 2020 年 1 月正式停止支持，仅提供兼容性原因。本书假设使用 Python 3.7 或更高版本，因此请确保您安装的 Anaconda 版本提供 Python 3。

### A.2.2 使用 Anaconda 安装软件包

软件包是我们在尝试学习或开发新代码时协作和节省时间的好方法。它们是收集相关代码并将其打包以便于在其他机器上共享的方式。我们可以使用所谓的 *包管理器* 在我们的机器上安装软件包，Python 有几种常见的包管理器选项。我们可能会选择一个管理器而不是另一个，因为每个管理器都有自己的软件包列表，而我们想要安装的软件包可能只被某个特定的管理器所知（取决于作者如何部署它）。让我们首先查看作为 Anaconda 部分安装的已安装包管理器。

默认情况下，Anaconda 附带两个包管理器：pip 和 conda。鉴于我们已经安装了 Anaconda，conda 包管理器具有一些额外的 pip 功能，使其成为包管理的良好默认选择。conda 支持在安装软件包时自动安装依赖项；它还有 *环境* 的概念，这对于为每个正在工作的项目创建专门的 Python 沙盒非常有帮助。一个好的通用策略是在软件包可用时使用 conda 安装软件包，在其他情况下使用 pip 安装软件包。

注意 conda 包管理器可以与大多数常见的命令行环境一起使用。但要在 PowerShell 中使用 conda，您需要版本 4.6.0 或更高版本。要检查您的版本，请运行 `conda --version`。如果您需要更新，请运行 `conda update conda`。

Conda 环境

我们可能会遇到这样的情况，即我们为两个不同的项目需要的软件包相互冲突。为了帮助隔离项目，Anaconda 发行版提供了 `conda env` 作为管理多个 *环境* 的工具。每个环境都是 Python 的一个完全独立的副本，只包含特定项目或应用所需的软件包。环境甚至可以使用彼此不同的 Python 版本，一个环境使用 2.7，另一个使用 3.8。环境对于与他人协作也非常有用，因为我们可以向队友发送一个单独的小文本文件，即 environment.yml，告诉他们的 `conda env` 如何创建一个与我们完全相同的环境。

更多信息，请参阅 [`docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html`](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)。

按照那个策略，让我们首先创建一个新的环境，包含你需要的包。本书的代码示例，可以在 [`github.com/crazy4pi314/learn-qc-with-python-and-qsharp`](https://github.com/crazy4pi314/learn-qc-with-python-and-qsharp) 找到，包含一个名为 environment.yml 的文件，它告诉 conda 你在新环境中需要哪些包。从本书的代码库中克隆或下载代码，然后在你的首选命令行中运行以下命令：

```
conda env create -f environment.yml
```

此命令使用 `conda-forge` 通道的包创建了一个名为 `qsharp-book` 的新环境，并将 Jupyter Notebook、Python（版本 3.6 或更高）、Jupyter 的 IQ# 内核、IPython 解释器、NumPy、Matplotlib 绘图引擎和 QuTiP 安装到新环境中。conda 包管理器会提示你确认将要安装的包列表。要继续，请按“y”然后按 Enter，然后拿一杯咖啡。

提示：在 [`github.com/crazy4pi314/learn-qc-with-python-and-qsharp`](https://github.com/crazy4pi314/learn-qc-with-python-and-qsharp) 提供的 environment.yml 文件中安装的 `qsharp` 包，提供了 Python 和量子开发工具包（你将在下一步安装）之间的集成。

一旦 conda 完成了新环境的创建，让我们来试一下。要测试你的新环境，首先激活它：

```
conda activate qsharp-book
```

一旦激活了 `qsharp-book` 环境，`python` 命令应该调用该环境中安装的版本。要检查这一点，你可以打印出你环境中 `python` 命令的路径。运行 `python`，然后在 Python 提示符下运行以下命令：

```
>>> import sys; print(sys.executable)
C:\Users\Chris\Anaconda3\envs\qsharp-book\python.exe     ❶
```

❶ 你可能看到不同的路径，这取决于你的系统

如果你成功创建了环境，你可以使用它，无论是通过命令行使用 IPython，还是在浏览器中使用 Jupyter Notebook。要开始使用 IPython，从你的命令行运行 `ipython`（确保首先激活 `qsharp-book`）：

```
$ ipython
In [1]: import qutip as qt
In [2]: qt.basis(2, 0)
Quantum object: dims = [[2], [1]], shape = (2, 1), type = ket
Qobj data =
[[1.]
 [0.]]
```

如果你想要了解更多关于使用 NumPy 的信息，请继续阅读第二章。如果你想要了解更多关于使用 QuTiP 的信息，请继续阅读第五章。如果你想要了解量子开发工具包，请继续阅读此处。

更多信息

+   Anaconda 文档：[`docs.anaconda.com/anaconda`](https://docs.anaconda.com/anaconda)

+   NumPy 文档：[`numpy.org`](http://numpy.org)

+   Jupyter Notebook 文档：[`jupyter-notebook.readthedocs.io/en/stable/notebook.html`](https://jupyter-notebook.readthedocs.io/en/stable/notebook.html)

## A.3 安装量子开发工具包

提示：量子开发工具包的安装说明的最新版本可以在[`docs.microsoft.com/azure/quantum/install-overview-qdk`](https://docs.microsoft.com/azure/quantum/install-overview-qdk)找到。为了使用本书提供的代码示例，请确保在遵循量子开发工具包安装指南时安装 Python 和 Jupyter Notebook 支持。

微软的量子开发工具包是一套用于使用和编程 Q#（一种新的量子编程语言）的工具。如果你使用 Anaconda 安装了 Python 环境，那么你可以通过 conda 开始使用量子开发工具包：

```
conda install -c quantum-engineering qsharp
```

如果你更愿意使用 Q#与独立程序或不在 conda 环境中使用，那么你可以按照本节中的说明在你的计算机上本地安装量子开发工具包。

注意：本书侧重于使用 Visual Studio Code，但量子开发工具包也可以通过遵循正文中的命令行说明与任何其他文本编辑器一起使用。量子开发工具包还可以通过使用[`marketplace.visualstudio.com/items?itemName=quantum.DevKit`](https://marketplace.visualstudio.com/items?itemName=quantum.DevKit)扩展与 Visual Studio 2019 或更高版本一起使用。

使用从设置 Python 环境开始的 Visual Studio Code 安装，你需要做一些事情才能使用 C#、Python 和 Jupyter Notebook 与量子开发工具包一起使用：

1.  安装.NET Core SDK。

1.  安装 Q#的项目模板。

1.  安装 Visual Studio Code 的量子开发工具包扩展。

1.  安装 Jupyter Notebook 的 Q#支持。

1.  安装 Python 的`qsharp`包。

完成这些操作后，你将拥有编写和运行 Q#量子程序所需的一切。

认识.NET

回答.NET 是什么的问题比以前复杂了一些。历史上，*.NET*是*.NET Framework*的合理简称，它是任何.NET 语言（最著名的是 C#、F#和 Visual Basic .NET）的虚拟机和编译器基础设施。.NET Framework 仅适用于 Windows，但第三方重实现（如 Mono）存在于其他平台，包括 macOS 和 Linux。

然而，几年前，微软和.NET 基金会开源了一种名为.NET Core 的新.NET 版本。与.NET Framework 不同，.NET Core 是开箱即用的跨平台。.NET Core 也小得多，大部分功能被分离到可选包中。这使得在同一台机器上拥有多个.NET Core 版本以及引入新的.NET Core 功能而不会出现兼容性问题变得容易得多。

然而，.NET 分为 Framework 和 Core 的分支也带来了一些问题。为了使 .NET Core 作为跨平台编程环境工作得更好，.NET 标准库中的一些内容在方式上与 .NET Framework 不完全兼容。为了解决这个问题，.NET 基金会引入了 .NET Standard 的概念，这是一组由 .NET Framework 和 .NET Core 提供的 API。然后可以使用 .NET Core SDK 为 .NET Core 或 .NET Standard 创建库，并为 .NET Core 构建应用程序。Quantum 开发工具包中提供的许多库都针对 .NET Standard，这样 Q# 程序就可以从传统的 .NET Framework 应用程序或使用 .NET Core SDK 构建的新应用程序中使用。

从现在开始，最新的 .NET 版本被称为 “.NET 5”，尽管它是 .NET Core 3.1 之后的下一个版本。在 .NET 5 中，只有一个 .NET 平台，而不是 .NET Framework、.NET Core 和 .NET Standard，这减少了大量的混淆。更多详情请查看 [`devblogs.microsoft.com/dotnet/introducing-net-5/`](https://devblogs.microsoft.com/dotnet/introducing-net-5/)。

然而，目前来说，.NET Core 3.1 仍然是 .NET 平台最新的 *长期支持版本*，这使得它成为在下一个长期支持版本 .NET 6 发布之前编写稳定生产软件的最佳选择。因此，Quantum 开发工具包是编写为使用 .NET Core SDK 3.1。

### A.3.1 安装 .NET Core SDK

要安装 .NET Core SDK，请访问 [`dotnet.microsoft.com/download/dotnet-core/3.1`](https://dotnet.microsoft.com/download/dotnet-core/3.1) 并从页面顶部附近的选择中选取您的操作系统。在标记为“构建应用程序—SDK”的部分下，下载适用于您操作系统的安装程序，然后您就可以开始了！

### A.3.2 安装项目模板

可能与您习惯的不同的一点是，.NET 开发围绕着一个名为 *项目* 的概念，该概念指定了如何调用编译器来生成新的二进制文件。例如，一个 C# 项目 (`*.csproj`) 文件告诉 C# 编译器应该构建哪些源文件，需要哪些库，开启或关闭哪些警告等。以这种方式，项目文件的工作方式类似于 makefile 或其他构建管理系统。最大的区别在于 .NET Core 上的项目文件如何引用库。

Q# 重新使用此基础设施，以便轻松获取量子程序的新库，例如在 [`docs.microsoft.com/azure/quantum/user-guide/libraries/additional-libraries`](https://docs.microsoft.com/azure/quantum/user-guide/libraries/additional-libraries) 列出的库，或者社区开发者提供的 [`qsharp.community/projects/`](https://qsharp.community/projects/) 中的库。使用此基础设施，一个 Q# 项目文件可以指定一个或多个对 NuGet.org 上的 *packages* 的引用，这是一个软件库的包仓库。每个包可以提供多个不同的库。当构建依赖于 NuGet 包的项目时，.NET Core SDK 会自动下载正确的包，然后使用该包中的库来构建项目。

从量子编程的角度来看，这允许将量子开发工具包作为少数几个 NuGet 包进行分发，这些包可以安装到机器上，也可以安装到每个项目中。这使得在不同的项目上使用量子开发工具包的不同版本或仅包含特定项目所需的组件变得容易。为了帮助您开始使用一组合理的 NuGet 包，量子开发工具包提供了创建新项目的模板，这些模板引用了您所需的一切。

提示：如果您更喜欢在 IDE 中工作，量子开发工具包的 Visual Studio Code 扩展（见下文）也可以用来创建新项目。

要安装项目模板，请在您喜欢的终端中运行以下命令：

```
dotnet new -i "Microsoft.Quantum.ProjectTemplates"
```

安装项目模板后，您可以通过再次运行 `dotnet new` 来使用它们：

```
dotnet new console -lang Q# -o ProjectName       ❶
```

❶ 请确保将“ProjectName”替换为您想要创建的项目名称。

### A.3.3 安装 Visual Studio Code 扩展

一旦您从 [`code.visualstudio.com/`](https://code.visualstudio.com/) 安装了 Visual Studio Code，您就需要量子开发工具包扩展来获取对 Q# 的编辑器支持，包括自动完成、内联语法错误突出显示等。

要安装扩展，请打开一个新的 Visual Studio Code 窗口，并按 Ctrl-Shift-X（Windows 和 Linux）或 ⌘-Shift-X 打开扩展侧边栏。在搜索栏中输入 `Microsoft Quantum Development Kit` 并点击安装按钮。Visual Studio Code 安装扩展后，安装按钮会变为重新加载按钮。点击它以关闭 Visual Studio Code 并重新打开您的窗口，此时已安装量子开发工具包扩展。或者，按 Ctrl-P 或 ⌘-P 打开“转到”调色板。在调色板中输入 `ext install quantum.quantum-devkit-vscode` 并按 Enter。

在任何情况下，一旦安装了扩展，要使用它，请打开一个包含您想要工作的 Q# 项目的文件夹（Ctrl-Shift-O 或 ⌘-Shift-O）。此时，您应该拥有开始使用量子开发工具包进行编程所需的一切！

更多信息

+   量子开发工具包文档：[`docs.microsoft.com/azure/quantum/`](https://docs.microsoft.com/azure/quantum/)

+   使用 `dotnet` 命令：[`docs.microsoft.com/dotnet/core/tools/dotnet`](https://docs.microsoft.com/dotnet/core/tools/dotnet)

+   使用 Visual Studio Code 入门：[`code.visualstudio.com/docs/introvideos/basics`](https://code.visualstudio.com/docs/introvideos/basics)

### A.3.4 为 Jupyter Notebook 安装 IQ#

从你喜欢的命令行运行以下命令：

```
dotnet tool install -g Microsoft.Quantum.IQSharp
dotnet iqsharp install
```

小贴士 在某些 Linux 安装中，你可能需要运行 `dotnet iqsharp install --user`。

这使得 Q# 可作为 Jupyter Notebook 的语言使用，例如第七章中使用的那些。
