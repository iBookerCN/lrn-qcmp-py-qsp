# 7 改变概率：Q#简介

本章涵盖

+   使用量子开发工具包用 Q#编写量子程序

+   使用 Jupyter Notebook 与 Q#一起工作

+   使用经典模拟器运行 Q#程序

到目前为止，我们使用 Python 来实现自己的软件栈来模拟量子程序。如果你还记得，图 2.1（再次出现作为图 7.1），是一个很好的模型，说明了我们编写的程序如何与量子模拟器和作为量子开发者使用和构建的设备交互。

![图片](img/7-1.png)

图 7.1 我们如何使用量子计算机的心理模型。图的上半部分是量子计算机的一般模型。鉴于我们在这本书中使用本地模拟器，下半部分代表我们正在构建和使用的部分。

在接下来的内容中，我们将编写更复杂的量子程序，这些程序将受益于通过在 Python 中嵌入我们的软件栈难以实现的专业语言特性。特别是当我们探索量子算法时，拥有一种专门为量子编程量身定制的语言是非常有帮助的。在本章中，我们将开始使用 Q#，这是量子开发工具包中包含的微软为量子编程定制的领域特定语言。

## 7.1 介绍量子开发工具包

量子开发工具包提供了一种新的语言 Q#，用于编写量子程序并使用经典资源进行模拟。用 Q#编写的量子程序通过将量子设备视为一种加速器来运行，类似于我们可能在图形卡上运行代码的方式。

提示：如果你曾经使用过 CUDA 或 OpenCL 这样的图形卡编程框架，这个模型非常相似。

让我们来看看图 7.2 中的 Q#软件栈。

![图片](img/7-2.png)

图 7.2 在经典计算机上的 Microsoft 量子开发工具包软件栈。我们可以编写一个由函数和操作组成的 Q#程序，引用我们想要包含的任何 Q#库。然后，宿主程序可以协调我们的 Q#程序与目标机器（例如，在我们的计算机上本地运行的模拟器）之间的通信。

一个 Q#程序由操作和函数组成，这些操作和函数指导量子和经典硬件执行某些操作。Q#还提供了许多库，其中包含许多有用的预定义操作和函数，可以在我们的程序中使用。

一旦编写了 Q#程序，我们需要一种方法让它将指令传递给硬件。一个经典程序有时被称为*驱动程序*或*宿主程序*，它负责分配目标机器并在该机器上运行 Q#操作。

量子开发工具包包括一个名为 IQ#的 Jupyter Notebook 插件，它通过自动提供宿主程序来简化 Q#的入门。在第九章中，我们将看到如何使用 Python 编写宿主程序，但在此阶段，我们将专注于 Q#。有关设置 Q#环境以与 Jupyter Notebook 一起使用的说明，请参阅附录 A。

使用 Jupyter Notebook 的 IQ#插件，我们可以使用两种不同的目标机器来运行 Q#代码。第一个是`QuantumSimulator`目标机器，它与我们所开发的 Python 模拟器非常相似。它将比我们的模拟量子比特的 Python 代码快得多。

第二个是`ResourcesEstimator`目标机器，它将允许我们估计运行它需要多少量子比特和量子指令，而无需完全模拟它。这在我们查看本书后面的较大 Q#程序时，将特别有用，因为它可以帮助我们了解运行 Q#程序所需资源的情况。

为了了解一切是如何工作的，让我们先写一个纯经典的 Q#“hello, world”应用程序。首先，通过在终端中运行以下命令来启动 Jupyter Notebook：

```
jupyter notebook
```

这将在我们的浏览器中自动打开一个新标签页，显示我们的 Jupyter Notebook 会话的主页。从“新建”↓菜单中选择 Q#来创建一个新的 Q#笔记本。将以下内容输入笔记本的第一个空单元格中，然后按 Ctrl-Enter 或⌘-Enter 来运行：

```
function HelloWorld() : Unit {            ❶
    Message("Hello, classical world!");   ❷
}
```

❶ 定义了一个新的函数，该函数不接受任何参数，并返回空元组，其类型写为 Unit。

❷ 告诉目标机器收集诊断信息。QuantumSimulator 目标机器将所有诊断信息打印到屏幕上，因此我们可以使用类似于 Python 中的 print 的 Message。

你应该得到一个类似于图 7.3 的图形。

![](img/7-3.png)

图 7.3 使用 IQ#和 Jupyter Notebook 入门。在这里，一个名为`HelloWorld`的新 Q#函数被定义为 Jupyter Notebook 的第一个单元格，该函数的模拟结果在第二个单元格中。

提示：与 Python 不同，Q#使用分号而不是换行符来结束语句。如果你遇到了很多编译错误，请确保你记得你的分号。

你应该得到一个响应，表明`HelloWorld`函数已成功编译。要运行新函数，我们可以在新的单元格中使用`%simulate`命令。

列表 7.1 在 Jupyter 中使用`%simulate`魔法命令

```
In [2]: %simulate HelloWorld
Hello, classical world!
```

一点经典的魔法

`%simulate`命令是一个*魔法命令*的例子，因为它实际上不是 Q#的一部分，而是对 Jupyter Notebook 环境的指令。如果你熟悉 Jupyter 的 IPython 插件，你可能已经使用过类似的魔法命令来告诉 Jupyter 如何处理 Python 绘图功能。

在这本书中，我们使用的所有魔法命令都以`%`开头，以便于与 Q#代码区分开来。

在这个例子中，`%simulate`为我们分配了一个目标机器，并将一个 Q#函数或操作发送到那个新目标机器。在第九章中，我们将看到如何使用 Python 主机程序而不是使用 Jupyter Notebook 来完成类似的事情。

Q#程序被发送到模拟器，但在这个情况下，模拟器只是运行经典逻辑，因为还没有量子指令需要担心。

练习 7.1：更改问候语

将`HelloWorld`的定义改为包含你的名字而不是“经典世界”，然后再次使用`%simulate`运行你的新定义。

练习题解

本书中的所有练习题解都可以在配套代码仓库中找到：[`github.com/crazy4pi314/learn-qc-with-python-and-qsharp`](https://github.com/crazy4pi314/learn-qc-with-python-and-qsharp)。只需进入你所在章节的文件夹，然后打开提及练习题解的 Jupyter 笔记本。

## 7.2 Q#中的函数和操作

现在我们已经用 Jupyter Notebook 启动了量子开发工具包，让我们用 Q#编写一些量子程序。回到第二章，我们看到了如何使用量子比特一次生成一个经典比特的随机数。回顾这个应用是开始使用 Q#的好地方，尤其是随机数在玩游戏时很有用。

### 7.2.1 在 Q#中使用量子随机数生成器玩游戏

很久以前，在卡美洛，莫甘娜分享了我们玩游戏的爱。作为一个聪明且技能远超她那个时代的数学家，莫甘娜甚至有时会把她游戏中的一部分用到量子比特上。有一天，当兰斯洛特爵士在树下睡觉时，莫甘娜把他困住，并挑战他玩一个小游戏：他们每个人都必须尝试猜测测量莫甘娜量子比特的结果。

同一个量子比特的两个方面？

在第二章中，我们看到了如何通过准备和测量量子比特一次生成一个经典比特的随机数。也就是说，量子比特可以用来实现*硬币*。我们将在本章使用同样的想法，把硬币看作是一种允许用户“抛掷”它并获得一个随机比特的接口。也就是说，我们可以通过准备和测量量子比特来实现硬币接口。

如果沿着*Z*-轴测量的结果是 0，那么兰斯洛特赢得游戏并可以回到桂妮薇尔那里。但如果结果是 1，那么莫甘娜就赢了，兰斯洛特必须留下来再玩一次。注意这与我们之前的 QRNG 程序有相似之处。就像在第二章中一样，我们将测量一个量子比特来生成随机数，这次是为了玩游戏。当然，莫甘娜和兰斯洛特可以抛一个更传统的硬币，但那样有什么乐趣呢？

这里是莫甘娜小游戏步骤：

1.  准备一个处于|0〉状态的量子比特。

1.  应用 Hadamard 操作（回想一下，单位算子*H*将|0〉转换为|+〉，反之亦然）。

1.  在*Z*-轴上测量量子比特。如果测量结果是 0，那么兰斯洛特可以回家。否则，他必须留下来再玩一次！

坐在咖啡馆里看着世界过去，我们可以用我们的笔记本电脑通过在 Q#中编写量子程序来预测莫甘娜与兰斯洛特的游戏会发生什么。与之前我们写的`HelloWorld`函数不同，我们的新程序需要与量子比特一起工作，所以让我们花点时间看看如何使用量子开发工具包来做这件事。

我们在 Q#中与量子比特交互的主要方式是通过调用代表量子指令的*操作*。例如，Q#中的`H`操作代表我们在第二章中看到的 Hadamard 指令。为了了解这些操作是如何工作的，了解 Q#操作和我们在`HelloWorld`示例中看到的函数之间的区别是有帮助的：

+   Q#中的*函数*代表*可预测*的经典逻辑：像数学函数（`Sin`、`Log`）这样的东西。函数在给定相同的输入时总是返回相同的输出。

+   Q#中的*操作*代表可能具有*副作用*的代码，例如采样随机数或发出修改一个或多个量子比特状态的量子指令。

这种分离有助于编译器确定如何自动将我们的代码作为更大量子程序的一部分进行转换；我们将在后面了解更多关于这一点。

函数与操作的区别的另一种视角

另一种思考函数和操作之间区别的方式是，函数计算事物但不能导致任何事物*发生*。无论我们多少次调用平方根函数`Sqrt`，我们的 Q#程序都不会有任何改变。相比之下，如果我们运行`X`操作，那么一个`X`指令就会被发送到我们的量子设备，这会导致设备状态的改变。根据`X`指令应用的初始量子比特状态，我们可以通过测量量子比特来知道`X`指令已被应用。因为在这种意义上函数不*做*任何事情，所以我们可以根据相同的输入精确预测它们的输出。

一个重要的后果是，函数不能调用操作，但操作可以调用函数。这是因为我们可以有一个不一定可预测的操作调用一个可预测的函数，我们仍然可能有一个可能或不可能可预测的东西。然而，一个可预测的函数不能调用一个可能不可预测的操作并仍然保持可预测。

随着我们在整本书中使用 Q#函数和操作，我们将更多地了解它们之间的区别。

由于我们希望量子指令影响我们的量子设备（以及 Lancelot 的命运），Q#中的所有量子操作都被定义为操作（因此得名）。例如，假设 Morgana 和 Lancelot 使用 Hadamard 指令将他们的量子比特准备在|+〉状态。然后我们可以通过将第二章中的量子随机数生成器（QRNG）示例作为 Q#操作编写来预测他们游戏的结局。

这个操作可能会有副作用...

当我们想要向目标机器发送指令以对我们的量子位执行某些操作时，我们必须从操作中这样做，因为发送指令是一种 *副作用*。也就是说，当我们运行一个操作时，我们不仅仅是计算某物：我们是在 *做* 某事。运行一个操作两次并不等同于运行一次，即使两次都得到了相同的输出。副作用不是确定性的或可预测的，因此我们不能使用函数来发送操纵我们的量子位的指令。

在列表 7.2 中，我们正是这样做的，从编写一个名为 `GetNextRandomBit` 的操作开始，以模拟 Morgana 游戏的每一轮。请注意，由于 `GetNextRandomBit` 需要与量子位一起工作，它必须是一个操作而不是一个函数。我们可以使用 `use` 语句向目标机器请求一个或多个新的量子位。

在 Q# 中分配量子位

`use` 语句是请求目标机器提供量子位的唯一两种方式之一。在 Q# 程序中，我们可以有的 `use` 语句数量没有限制，除了每个目标机器可以分配的量子位数量。

在包含 `use` 语句的块的末尾（即 `operation`、`for` 或 `if` 体）中，量子位会返回到目标机器。通常，量子位在操作体的开始时以这种方式分配，因此一种思考 `use` 语句的方式是确保每个分配的量子位都“属于”特定的操作。这使得在 Q# 程序中“泄漏”量子位成为不可能，这对于量子位可能是实际量子硬件上非常昂贵的资源来说非常有帮助。

如果我们需要对量子位的释放有更多的控制，`use` 语句也可以可选地后面跟一个块，用 `{` 和 `}` 表示。在这种情况下，量子位在块的末尾而不是在操作的末尾释放。

Q# 还提供了一种分配量子位的方式，称为 *借用*。与使用 `use` 语句分配量子位不同，`borrow` 语句让我们可以借用不同操作拥有的量子位，而无需知道它们开始时的状态。在这本书中，我们不会看到很多借用，但 `borrow` 语句与 `use` 语句非常相似，它使得我们不可能忘记我们已经借用了量子位。

按照惯例，所有量子位在我们得到它们后立即处于 |0〉 状态，我们向目标机器承诺，在块的末尾将它们放回 |0〉 状态，以便它们可以为需要它们的下一个操作做好准备。

列表 7.2 Operation.qs：Q# 模拟 Morgana 游戏的一轮

```
operation GetNextRandomBit() : Result {     ❶
    use qubit = Qubit();                    ❷
    H(qubit);                               ❸
    return M(qubit);                        ❹
}
```

❶ 声明一个操作，因为我们想使用量子位并返回一个测量结果给调用者

❷ Q# 中的 `use` 关键字请求目标机器提供一个或多个量子位。在这里，我们请求一个类型为 Qubit 的单个值，并将其存储在新的变量 qubit 中。

❸ 在调用 H 之后，量子位处于 *H*|0〉 = |+〉 状态。

❹ 使用 M 操作在 *Z*-基下测量我们的量子比特。结果将是零或一，概率相等。测量后，我们可以将经典数据返回给调用者。

在这里，我们使用 `M` 操作在 *z*-基下测量我们的量子比特，并将结果保存到我们之前声明的 `result` 变量中。由于量子比特的状态是 |0〉 和 |1〉 的等概率叠加，`result` 将是 `Zero` 或 `One`，概率相等。

独立 Q# 应用程序

我们也可以像 QRNG 一样编写 Q# 应用程序作为独立应用程序，而不是从 Python 或 IQ# 笔记本中调用它们。为此，我们可以指定量子应用程序中的一个 Q# 操作作为 *入口点*，然后当我们从命令行运行应用程序时，它会自动调用。

对于这本书，我们将坚持使用 Jupyter 和 Python 来与 Q# 一起工作。但请查看[`github.com/crazy4pi314/learn-qc-with-python-and-qsharp/tree/master/ch07/Qrng`](https://github.com/crazy4pi314/learn-qc-with-python-and-qsharp/tree/master/ch07/Qrng) 中的示例，了解如何编写独立的 Q# 应用程序。

在列表 7.2 中，我们还看到了 Q# 中打开 *命名空间* 的第一个例子。与 C++ 和 C# 中的命名空间或 Java 中的包类似，Q# 命名空间有助于保持函数和操作的有序。例如，在列表 7.2 中调用的 `H` 操作是在 Q# 标准库中定义的 `Microsoft.Quantum.Intrinsic.H`；也就是说，它位于 `Microsoft.Quantum.Intrinsic` 命名空间中。要使用 `H`，我们可以使用它的完整名称 `Microsoft.Quantum.Intrinsic.H`，或者使用 `open` 语句使一个命名空间中的所有操作和函数可用：

```
open Microsoft.Quantum.Intrinsic;     ❶
```

❶ 使 Microsoft.Quantum.Intrinsic 中提供的所有函数和操作在 Q# 笔记本或源文件中使用时可用，无需指定它们的完整名称。

小贴士：在 Jupyter Notebook 中编写 Q# 时，Q# 标准库中的 `Microsoft.Quantum.Intrinsic` 和 `Microsoft.Quantum.Canon` 命名空间会自动为我们打开，因为它们在大多数 Q# 代码中都会用到。例如，当我们之前调用 `Message` 函数时，该函数是由 Q# 内核自动打开的 `Microsoft.Quantum.Intrinsic` 命名空间提供的。要检查 Q# 笔记本中打开了哪些命名空间，我们可以使用 `%lsopen` 魔法命令。

练习 7.2：生成更多比特

使用 `%simulate` 魔法命令运行 `GetNextRandomBit` 操作几次。你得到的是预期的结果吗？

接下来，我们将看到兰斯洛特需要多少轮才能得到他回家的 `Zero`。让我们编写一个操作来玩直到我们得到一个 `Zero`。由于这个操作模拟了玩 Morgana 的游戏，我们将称之为 `PlayMorganasGame`。

小贴士：所有 Q# 变量默认都是不可变的。

列表 7.3 Operations.qs：使用 Q# 模拟 Morgana 游戏的多轮游戏

```
operation PlayMorganasGame() : Unit {
    mutable nRounds = 0;                    ❶
    mutable done = false;
    repeat {                                ❶
        set nRounds = nRounds + 1;
        set done =
            (GetNextRandomBit() == Zero);   ❸
    }
    until done;                             ❹

    Message($"It took Lancelot {nRounds}
    ➥ turns to get home.");                ❺
}
```

❶ 使用可变关键字声明一个变量来指示已通过多少轮。我们可以稍后使用“设置”关键字来更改此变量的值。

❷ Q# 允许操作使用重复直到成功（RUS）循环。

❸ 在我们的循环内部，我们调用我们之前编写的 QRNG 作为 GetNextRandomBit 操作。我们检查结果是否为零，如果是，则将“完成”设置为 true。

❹ 如果我们得到一个零，那么我们可以停止循环。

❺ 我们再次使用消息来将轮数打印到屏幕上。为此，我们使用 `$""` 字符串，它允许我们通过在字符串内部使用 `{}` 占位符将变量包含在诊断消息中。

小贴士 Q# 中用 `$""` 标记的字符串称为*插值字符串*，其工作方式与 Python 中的 `f""` 字符串非常相似。

列表 7.3 包含一个名为重复直到成功（RUS）循环的 Q# 控制流。与`while`循环不同，RUS 循环还允许我们指定一个“修复”操作，如果退出循环的条件未满足，则运行该操作。

我们何时需要重置量子比特？

在 Q# 中，当我们使用 `use` 分配一个新的量子比特时，我们向目标机器承诺在释放之前将其放回 |0〉 状态。乍一看，这似乎是不必要的，因为目标机器可以在量子比特释放时重置其状态——毕竟，我们经常在操作或 `use` 块的末尾调用 `Reset` 操作。确实，当量子比特被测量时，这会自动发生，就在它被释放之前！

重要的是要注意，`重置`操作是通过在*Z*基中进行测量，并在测量返回`One`时使用`X`操作翻转量子比特来工作的。在许多量子设备中，测量比其他操作要昂贵得多，因此如果我们能避免调用`重置`，我们就可以降低量子程序的成本。特别是考虑到中期设备的限制，这种优化对于使量子程序具有实际用途至关重要。

在本章的后面部分，我们将看到一些示例，其中我们知道量子比特在需要释放时所处的状态，这样我们就可以“取消准备”量子比特而不是对其进行测量。在这些情况下，我们没有最终的测量，因此 Q# 编译器不会为我们添加自动重置，从而避免了可能昂贵的测量操作。

我们可以使用`%simulate`命令运行这个新操作，其方式与`HelloWorld`示例非常相似。当我们这样做时，我们可以看到兰斯洛特需要停留多长时间：

```
In []: %simulate PlayMorganasGame
It took Lancelot 1 turns to get home.
Out[]: ()
```

看起来兰斯洛特那次运气不错！或者也许是不幸，如果他无聊地在卡美洛的桌子旁闲逛。

深入探讨：打开与导入

初看起来，Q# 中的 `open` 语句可能非常类似于 Python、JavaScript 或 TypeScript 中的 `import` 语句。`open` 和 `import` 都使库中的代码可用于我们的程序和应用程序。主要区别在于，使用 `open` 语句打开命名空间只是这样做：它打开一个命名空间并使其可用，但它不会导致任何代码运行，也不会改变我们的代码编译和查找库的方式。

从原则上讲，我们可以不使用单个 `open` 语句编写每个 Q# 程序，通过显式地使用每个函数和操作的完整名称（包括其命名空间）来引用它们（即调用 `Microsoft.Quantum.Intrinsic.H` 而不是仅仅 `H`）。从这个意义上讲，`open` 语句类似于 C++ 或 C# 中的 `using` 语句，F# 中的 `open` 语句，以及 Java 中的 `import` 语句。

相比之下，Python、JavaScript 和 TypeScript 中的 `import` 不仅使库中的名称可用于我们的代码，还会导致那些库的部分运行。当一个 Python 模块首次导入时，Python 解释器使用模块的名称来查找该模块的定义位置，然后运行该模块及其初始化代码。通常，为了使用这些模块，我们需要首先使用 pip 或 conda 等工具安装一个或多个 *包*，对于 Python 包或 npm 对于 JavaScript 和 TypeScript。

同样的概念可以用来将新的库添加到我们的 Q# 程序中，使用 *NuGet 包管理器*。在一个 Q# 笔记本中，`%package` 命令指示 Q# 内核下载一个给定的 Q# 库并将其添加到我们的会话中。例如，当我们打开一个新的笔记本时，Q# 标准库会自动从 nuget.org 上的 `Microsoft.Quantum.Standard` 包下载并安装([`www.nuget.org/packages/Microsoft.Quantum.Standard`](https://www.nuget.org/packages/Microsoft.Quantum.Standard))。同样，当编写命令行 Q# 应用程序时，运行 `dotnet add package` 会将所需的元数据添加到我们的项目 Q# 编译器中，以便找到我们需要的包。

更多详情，请查看量子开发工具包文档，[`docs.microsoft.com/azure/quantum/user-guide/libraries/additional-libraries`](https://docs.microsoft.com/azure/quantum/user-guide/libraries/additional-libraries)。

## 7.3 将操作作为参数传递

假设在我们对 Morgana 的游戏中，我们感兴趣的是以非均匀概率采样随机比特。毕竟，Morgana 没有承诺 Lancelot 他们测量的量子比特是如何准备的；如果她用带有他们量子比特的偏硬币而不是公平硬币来让他玩得更久，她可以让他玩得更久。

修改 Morgana 的游戏最简单的方法是，而不是直接调用 `H`，将表示 Morgana 为游戏做准备的操作作为输入。要接受一个操作作为输入，我们需要编写输入的 *类型*，就像我们可以编写 `qubit : Qubit` 来声明类型为 `Qubit` 的输入 `qubit` 一样。操作类型由从输入类型到输出类型的粗箭头 (`=>`) 表示。例如，`H` 的类型是 `Qubit => Unit`，因为 `H` 接受单个量子比特作为输入，并返回一个空元组作为其输出。

提示：在 Q# 中，函数用细箭头 (`->`) 表示，而操作用粗箭头 (`=>`) 表示。

列表 7.4 使用操作作为输入预测 Morgana 的游戏

```
operation PrepareFairCoin(qubit : Qubit) : Unit {
    H(qubit);
}

operation GetNextRandomBit(
        statePreparation : (Qubit => Unit)                 ❶
) : Result {
    use qubit = Qubit();
    statePreparation(qubit);                               ❷
    return Microsoft.Quantum.Measurement.MResetZ(qubit);   ❸
}
```

❶ 我们为 GetNextRandomBit 添加了一个新的输入，称为 statePreparation，表示我们想要用来准备作为硬币使用的状态的运算。在这种情况下，Qubit => Unit 是任何接受单个量子比特并返回空元组类型 Unit 的运算的类型。

❷ 在 GetNextRandomBit 中，作为 statePreparation 传递的运算可以像任何其他运算一样调用。

❸ Q# 标准库提供了 Microsoft.Quantum.Measurement.MResetZ，以便在一步中测量和重置量子比特。在这种情况下，MResetZ 操作与上一个例子中的 return M(qubit); 语句做的是同样的事情。区别在于 MResetZ 总是重置其输入量子比特，而不仅仅是当它在释放量子比特之前使用时。我们将在本章后面更多地了解这个操作，以及如何调用此操作时使用更短的名字。

练习 7.3：GetNextRandomBit 的类型

我们新定义的 `GetNextRandomBit` 的类型是什么？

输入元组，输出元组

Q# 中的所有函数和操作都接受单个 *元组* 作为输入，并返回单个 *元组* 作为输出。例如，声明为 `function Pow(x : Double, y : Double) : Double {...}` 的函数接受一个 `(Double, Double)` 类型的元组作为输入，并返回一个 `(Double)` 类型的元组作为其输出。这是因为一个称为 *单元素元组等价性* 的属性。对于任何类型 `'T'`，包含单个 `'T'` 的元组 `('T)` 与 `'T'` 本身等价。在 `Pow` 的例子中，我们可以将输出视为一个等价于 `Double` 的元组 `(Double)`。

![图片](img/7-unnumb-1.png)

使用单个输入和单个输出的操作表示

考虑到这一点，返回无输出的函数或操作可以被视为返回一个没有元素的元组，`()`。这种元组的类型称为 `Unit`，类似于其他基于元组的语言，如 F#。如果我们将元组视为一种盒子，那么这与 C、C++ 或 C# 中的 `void` 不同，因为那里仍然有 *一些东西*：一个空盒。

在 Q# 中，我们总是返回一个盒子，*即使那个盒子是空的*。在 Q# 中没有“无”的意义。有关更多详细信息，请参阅 Isaac Abraham 所著的 *Get Programming with F#*（Manning，2018）的第 7.2 节。

![](img/7-unnumb-2.png)

`Unit`与`void`

在列表 7.4 中，我们看到`GetNextRandomBit`将其输入`statePreparation`视为一个“黑盒”。了解 Morgana 的态准备策略的唯一方法就是运行它。

换句话说，我们不想对`statePreparation`做任何表明我们知道它做什么或它是什么的事情。`GetNextRandomBit`与`statePreparation`交互的唯一方式是通过调用它，并传递一个`Qubit`来对其操作。

这允许我们重用`GetNextRandomBit`中的逻辑，以处理 Morgana 可能用来给 Lancelot 制造一些麻烦的许多不同类型的态准备程序。例如，假设她想要一个三分之四返回`Zero`，四分之一返回`One`的偏硬币。我们可能会运行以下内容来预测这种新策略。

列表 7.5 将不同的态准备策略传递给`PlayMorganasGame`

```
open Microsoft.Quantum.Math;                          ❶

operation PrepareQuarterCoin(qubit : Qubit) : Unit {
    Ry(2.0 * PI() / 3.0, qubit);                      ❷
}
```

❶ Microsoft.Quantum.Math 命名空间提供了如 Sin、Cos、Sqrt 和 ArcCos 等经典数学函数以及 PI()等常量。

❷ Ry 操作实现了 Y 轴旋转。Q#使用弧度而不是度来表示旋转，因此这是一个围绕 Y 轴的 120°旋转。

Ry 操作实现了我们在第二章中看到的 Y 轴旋转。因此，当我们在列表 7.5 中将量子比特的状态旋转 120°时，如果量子比特从|0〉状态开始，那么它将量子比特准备在状态*Ry*(120°)|0〉 = √3/4 |0〉 + √1/4 |1〉。结果，当我们测量量子比特时观察到 1 的概率是√1/4² = 1 / 4。

我们可以使这个例子更加通用，允许 Morgana 为她（通过共享量子比特实现的）的硬币指定任意偏置。

列表 7.6 将操作传递以实现任意的硬币偏置

```
operation PrepareBiasedCoin(
    morganaWinProbability : Double, qubit : Qubit
) : Unit {
    let rotationAngle = -2.0 * Arccos(
        Sqrt(1.0 - morganaWinProbability));     ❶
    Ry(rotationAngle, qubit);
}

operation PrepareMorganasCoin(qubit : Qubit)
: Unit {                                        ❷
     PrepareBiasedCoin(0.62, qubit);
}
```

❶ 确定旋转输入量子比特的角度，以获得看到 One 作为结果的正确概率。这需要一点三角学知识；有关详细信息，请参阅下一侧边栏。

❷ 这个操作具有正确的类型签名（Qubit => Unit），我们可以看到 Morgana 在每个回合获胜的概率是 62%。

解析三角函数

正如我们多次看到的，量子计算广泛地处理旋转。为了确定我们旋转所需的角，我们依赖于三角学（字面上，“三角形的研究”）：这是描述旋转角度的数学分支。例如，正如我们在第二章中看到的，绕 Y 轴旋转|0〉角度θ会导致状态 cos(–θ / 2) |0〉 + sin(–θ / 2) |1〉。我们知道我们需要选择θ，使得 cos(–θ / 2) = ![](img/equation_7-1.png)，这样我们就能得到 62%的 One 结果概率。这意味着我们需要“反转”余弦函数来确定θ需要是多少。

在三角学中，余弦函数的倒数是反余弦函数，写作 arccos。对 cos(–*θ* / 2) = ![](img/equation_7-1.png) 的两边取反余弦，我们得到 arccos(cos(–*θ* / 2)) = arccos(![](img/equation_7-1.png))。我们可以消去 arccos 和 cos，找到一个旋转角度，得到我们需要的值，–*θ* / 2 = arccos(![](img/equation_7-1.png))。

最后，我们将两边乘以 –2 来得到列表 7.6 第 4 行使用的方程。我们可以在以下图中直观地看到这个论点。

![](img/7-unnumb-3.png)

Morgana 如何选择 *θ* 来控制游戏。她选择的 *θ* 越接近 *π*，Morgana 就能越长时间让可怜的 Lancelot 玩下去。

然而，这多少有些令人不满意，因为操作 `PrepareMorganasCoin` 引入了很多样板代码，只是为了锁定输入参数 `morganaWinProbability` 传递给 `PrepareBiasedCoin` 的 `0.62` 值。如果 Morgana 改变她的策略，使其具有不同的偏差，那么使用这种方法，我们需要另一个样板操作来表示它。退一步来看，让我们看看 `PrepareMorganasCoin` 实际上 *做什么*。它从一个操作 `PrepareBiasedCoin : (Double, Qubit) => Unit` 开始，并通过锁定 `Double` 参数为 `0.62` 来将其包装成一个类型为 `Qubit => Unit` 的操作。也就是说，它通过将输入值固定为 `0.62` 来移除了 `PrepareBiasedCoin` 的一个参数。

幸运的是，Q# 提供了一种方便的缩写方式来创建新的函数和操作，通过锁定一些（但不是全部！）输入。使用这种缩写，称为 *偏应用*，我们可以将列表 7.6 中的 `PrepareMorganasCoin` 重写为一个更易读的形式：

```
let flip = GetNextRandomBit(PrepareBiasedCoin(0.62, _));
```

`_` 表示 `PrepareBiasedCoin` 的输入部分 *缺失*。我们说 `PrepareBiasedCoin` 已经被部分应用。而 `PrepareBiasedCoin` 的类型是 `(Double, Qubit) => Unit`，因为我们填充了输入的 `Double` 部分，`PrepareBiasedCoin(0.62, _)` 的类型变为 `Qubit => Unit`，使其与我们对 `GetNextRandomBit` 的修改兼容。

提示：Q# 中的偏应用与 Python 中的 `functools.partial` 和 Scala 中的 `_` 关键字类似。

另一种思考偏应用的方式是将其视为通过特化现有函数和操作来创建新函数和操作的方法。

列表 7.7 使用偏应用来特化一个操作

```
function BiasedPreparation(headsProbability : Double)
: (Qubit => Unit) {                   ❶
    return PrepareBiasedCoin(
        headsProbability, _);         ❷
}
```

❶ 输出类型是一个操作，它接受一个量子比特并返回空元组。也就是说，BiasedPreparation 是一个创建新操作的功能！

❷ 通过传递 `headsProbability` 但为目标量子比特留空（_），创建新的操作。这给我们一个操作，它接受单个量子比特并填充空白。

提示：在列表 7.7 中，我们将 `PrepareBiasedCoin(headsProbability, _)` 作为其自身的值返回，就像我们可能从具有 `Int` 输出类型的函数或操作中返回 `42` 一样。在 Q# 中，函数和操作与 `42`、`true` 和 `(3.14, "hello")` 都是 Q# 中的值，就像 Python 函数 `(lambda x: x ** 2)` 是 Python 中的值一样。正式地说，我们在 Q# 中说函数和操作是 *一等* 值。

可能会有些令人困惑，`BiasedPreparation` 从一个函数返回一个操作，但这与之前描述的函数和操作之间的划分完全一致，因为 `BiasedPreparation` 仍然是可预测的。特别是，`BiasedPreparation(p)` 对于给定的 `p` 总是返回相同的操作，无论我们调用函数多少次。我们可以通过注意到 `BiasedPreparation` 只部分应用操作但从不调用它们来确保这一点。

练习 7.4：部分应用

部分应用适用于函数和操作！尝试编写一个函数 `Plus`，它将两个整数 `n` 和 `m` 相加，并编写另一个函数 `PartialPlus`，它接受一个输入 `n` 并返回一个函数，该函数将 `n` 加到其输入上。

*提示*：您可以使用以下代码片段作为模板开始：

```
function Plus(n : Int, m : Int) : Int {
    // fill in this part
}

function PartialPlus(n : Int) : (Int -> Int) {
    // fill in this part

```

## 7.4 在 Q# 中玩 Morgana 的游戏

准备好一等操作和部分应用后，我们现在可以制作一个更完整的 Morgana 的游戏版本。

Q# 标准库

量子开发工具包附带各种标准库，我们将在本书的其余部分看到这些库。例如，在列表 7.8 中，我们使用了一个 `MResetZ` 操作，它既测量量子比特（类似于 `M`），又将其重置（类似于 `Reset`）。此操作由 `Microsoft.Quantum.Measurement` 命名空间提供，这是量子开发工具包附带的主要标准库之一。

可以在该命名空间中找到所有操作和函数的完整列表，请参阅 [`docs.microsoft.com/qsharp/api/qsharp/microsoft.quantum.measurement`](https://docs.microsoft.com/qsharp/api/qsharp/microsoft.quantum.measurement)。不过，现在不必过于担心它；随着我们的深入，我们将看到更多的 Q# 标准库。

列表 7.8 完整的 Q# 列表，用于偏置的 `PlayMorganasGame`

```
open Microsoft.Quantum.Math;                           ❶
open Microsoft.Quantum.Measurement;

operation PrepareBiasedCoin(winProbability : Double, qubit : Qubit)     
: Unit {
    let rotationAngle = 2.0 * Arccos(
        Sqrt(1.0 - winProbability));                   ❷
    Ry(rotationAngle, qubit);
}

operation GetNextRandomBit(statePreparation : (Qubit => Unit)) 
: Result {
    use qubit = Qubit();
    statePreparation(qubit);                           ❸
    return MResetZ(qubit);                             ❹
}

operation PlayMorganasGame(winProbability : Double) : Unit {
    mutable nRounds = 0;
    mutable done = false;
    let prep = PrepareBiasedCoin(
        winProbability, _);                            ❺
    repeat {
        set nRounds = nRounds + 1;
        set done = (GetNextRandomBit(prep) == Zero);
    }
    until done;

    Message($"It took Lancelot {nRounds} turns to get home.");
}
```

❶ 打开 Q# 标准库中的命名空间，以帮助进行经典数学和测量量子比特

❷ 旋转角度选择硬币的偏差。

❸ 使用我们传递的操作作为状态准备，并将其应用于量子比特。

❹ MResetZ 操作定义在我们在示例开头打开的 Microsoft.Quantum.Measurement 命名空间中。它测量在 *Z*-基下的量子比特，然后应用将量子比特返回到 |0〉 状态所需的操作。

❺ 使用部分应用来指定状态准备过程中的偏差，但不指定目标量子比特。虽然 `PrepareBiasedCoin` 有类型 (Double, Qubit) => Unit，但 `PrepareBiasedCoin(0.2, _)` “填充”了两个输入中的一个，留下一个类型为 Qubit => Unit 的操作，正如 EstimateBias 所期望的那样。

为 Q# 函数和操作提供文档

可以通过在函数或操作声明之前编写小型的、特别格式化的文本文档（在 `///` 注释中）来为 Q# 函数和操作提供文档。这些文档使用 Markdown 编写，Markdown 是一种简单的文本格式化语言，在 GitHub、Azure DevOps、Reddit 和 Stack Exchange 等网站上使用，并由 Jekyll 等网站生成器使用。当我们将鼠标悬停在函数或操作的调用上时，会显示 `///` 注释中的信息，并且可以使用这些信息来创建类似于 [`docs.microsoft.com/qsharp/api/`](https://docs.microsoft.com/qsharp/api/) 中的 API 参考。

`///` 注释的不同部分通过如 `/// # Summary` 这样的部分标题来指示。例如，我们可以使用以下内容来记录 7.8 列表中的 `PrepareBiasedCoin` 操作：

```
/// # Summary
/// Prepares a state representing a coin with a given bias.
///
/// # Description
/// Given a qubit initially in the |0〉 state, applies operations
/// to that qubit such that it has the state √p |0〉 + √(1 - p) |1〉,
/// where p is provided as an input.
/// Measurement of this state returns a One Result with probability p.
///
/// # Input
/// ## winProbability
/// The probability with which a measurement of the qubit should return One.
/// ## qubit
/// The qubit on which to prepare the state √p |0〉 + √(1 - p) |1〉.
operation PrepareBiasedCoin(
        winProbability : Double, qubit : Qubit
) : Unit {
    let rotationAngle = 2.0 * Arccos(Sqrt(1.0 - winProbability));
    Ry(rotationAngle, qubit);
}
```

当使用 IQ# 时，我们可以通过使用 `?` 命令来查找文档注释。例如，我们可以在输入单元格中运行 `X?` 来查找 `X` 操作的文档。

对于完整的参考，请参阅

[`docs.microsoft.com/azure/quantum/user-guide/language/statements/iterations#documentation-comments`](https://docs.microsoft.com/azure/quantum/user-guide/language/statements/iterations#documentation-comments)。

为了估计特定状态准备操作的偏差，我们可以重复运行 `PlayMorganasGame` 操作，并计算我们得到多少次 `Zero`。让我们选择一个 `winProbability` 值，并使用该值运行 `PlayMorganasGame` 操作，看看兰斯洛特会卡住多久：

```
In []: %simulate PlayMorganasGame winProbability=0.9     ❶
It took Lancelot 5 turns to get home.
```

❶ 我们可以通过指定在要模拟的操作名称之后来使用 `%simulate` 命令将输入传递给操作。

尝试使用不同的 `winProbability` 值进行实验。注意，如果 Morgana 真的改变了天平，我们可以确认兰斯洛特将需要相当长的时间才能回到圭尼维尔：

```
In []: %simulate PlayMorganasGame winProbability=0.999
It took Lancelot 3255 turns to get home.
```

在下一章中，我们将通过回到卡美洛来找到我们第一个量子算法的例子：Deutsch–Jozsa 算法。

## 摘要

+   Q# 是由微软提供的开源量子开发工具包的一部分量子编程语言。

+   Q# 中的量子程序被分解为表示经典和确定逻辑的 *函数*，以及可能产生副作用（如向量子设备发送指令）的 *操作*。

+   函数和操作是 Q# 中的第一类值，可以作为输入传递给其他函数和操作。我们可以利用这一点来组合量子程序的不同部分。

+   通过在我们的程序中传递 Q# 操作，我们可以将第二章中的 QRNG 示例扩展，允许传递准备其他状态的操作，除了 |+〉；这反过来又允许生成有偏的随机数。
