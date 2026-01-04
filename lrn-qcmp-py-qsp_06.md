# 5 非局域游戏：实现多量子比特模拟器

本章涵盖

+   使用 QuTiP Python 包和张量积编程多量子比特模拟器

+   通过模拟实验结果来识别量子力学与我们对宇宙观察的一致性证明

在上一章中，我们学习了非局域游戏以及我们如何利用它们来验证我们对量子力学的理解。我们还学习了如何表示多个量子比特的状态以及什么是*纠缠*。

在本章中，我们将深入研究一个新的 Python 包 QuTiP，它将使我们能够更快地编程量子系统，并为模拟量子力学提供一些内置的酷特性。然后我们将学习如何使用 QuTiP 来编程多量子比特模拟器，并看看这如何（或没有！）改变我们量子比特的三个主要任务：状态制备、操作和测量。这将使我们能够完成第四章中 CHSH 游戏的实现！

## 5.1 QuTiP 中的量子对象

QuTiP（Python 中的量子工具箱，[www.qutip.org](http://www.qutip.org)）是一个特别有用的包，它提供了内置支持，用于将状态和测量分别表示为 bra 和 ket，并构建矩阵来表示量子操作。正如`np.array`是 NumPy 的核心一样，我们所有的 QuTiP 使用都将围绕`Qobj`类（简称*量子对象*）展开。这个类封装了矢量和矩阵，提供了额外的元数据和有用的方法，这将使我们的模拟器更容易改进。图 5.1 展示了从矢量创建`Qobj`的示例，其中它跟踪了一些元数据：

+   `data`保存表示`Qobj`的数组。

+   `dims`是我们量子寄存器的大小。我们可以将其视为跟踪我们处理量子比特的方式。

+   `shape`保存了我们用来创建`Qobj`的原对象的维度。它类似于`np.shape`属性。

+   `type`是`Qobj`所表示的内容（状态= `ket`，测量= `bra`，或算子= `oper`）。

![图 5-1](img/5-1.png)

图 5.1 QuTiP Python 包中`Qobj`类的属性。在这里，我们可以看到诸如`type`和`dims`属性，这些属性帮助我们和包跟踪关于我们的量子对象的元数据。

让我们尝试导入 QuTiP 并请求它执行 Hadamard 运算；请参见列表 5.1。

注意：确保你在正确的`conda env`中运行程序；更多信息请参阅附录 A。

列表 5.1 QuTiP 对 Hadamard 运算的表示

```
>>> from qutip.qip.operations import hadamard_transform
>>> H = hadamard_transform()
>>> H
Quantum object: dims = [[2], [2]], shape = (2, 2), type = oper, isherm = True
Qobj data =
[[ 0.70710678  0.70710678]
 [ 0.70710678 -0.70710678]]
```

注意，QuTiP 会打印出有关每个 `Qobj` 实例的诊断信息，包括数据本身。例如，这里的 `type = oper` 告诉我们 `H` 代表一个算子（我们之前看到的矩阵的更正式的术语）以及 `H` 所表示算子的维度信息。最后，`isherm = True` 的输出告诉我们 `H` 是一种特殊矩阵的例子，称为 *厄米算子*。

我们可以通过传递 Python 列表到 `Qobj` 初始化器中，以与创建 NumPy 数组相同的方式创建新的 `Qobj` 实例。

列表 5.2 从表示量子比特状态的向量创建 `Qobj`

```
>>> import qutip as qt
>>> ket0 = qt.Qobj([[1], [0]])                                   ❶
>>> ket0
Quantum object: dims = [[2], [1]], shape = (2, 1), type = ket    ❷
Qobj data =
[[1.]
 [0.]]
```

❶ 创建 Qobj 实例和数组之间的一个关键区别是，当我们创建 Qobj 实例时，我们总是需要两层列表。外层列表是新的 Qobj 实例中的行列表。

❷ QuTiP 打印出有关新量子对象的大小和形状的元数据，以及新对象中包含的数据。在这种情况下，新 Qobj 的数据有两行，每行有一列。我们将其识别为用于编写 |0〉 状态的向量或 kets。

练习 5.1：创建其他状态的 Qobj

你会如何创建一个表示 |1〉 状态的 `Qobj`？对于 |+〉 或 |−〉 状态呢？如果你需要，可以回查第 2.3.5 节，了解这些状态所代表的向量。

练习解答

本书所有练习的解答都可以在配套代码仓库中找到：[`github.com/crazy4pi314/learn-qc-with-python-and-qsharp`](https://github.com/crazy4pi314/learn-qc-with-python-and-qsharp)。只需进入你所在章节的文件夹，并打开名为练习解答的 Jupyter 笔记本。

QuTiP 通过提供大量简写来帮助我们处理量子计算中需要用到的对象。例如，我们也可以通过使用 QuTiP 的 `basis` 函数来创建前一个示例中的 `ket0`；参见列表 5.3。`basis` 函数接受两个参数。第一个参数告诉 QuTiP 我们想要一个量子比特状态：对于单个量子比特是 `2`，因为表示它所需的向量的长度。第二个参数告诉 QuTiP 我们想要哪个基态。

列表 5.3 使用 QuTiP 简单创建 |0〉 和 |1〉

```
>>> import qutip as qt
>>> ket0 = qt.basis(2, 0)                                       ❶
>>> ket0
Quantum object: dims = [[2], [1]], shape = (2, 1), type = ket   ❷
Qobj data =
[[1.]
 [0.]]
>>> ket1 = qt.basis(2, 1)                                       ❸
>>> ket1
Quantum object: dims = [[2], [1]], shape = (2, 1), type = ket
Qobj data =
[[0.]
 [1.]]
```

❶ 将 `2` 作为第一个参数传递，表示我们想要一个单个量子比特，并将 `0` 作为第二个参数传递，因为我们想要 |0〉

❷ 注意，这里的输出与上一个示例完全相同。

❸ 我们也可以通过传递 1 而不是 0 来构造表示 |1〉 的量子对象。

...基？

正如我们之前所看到的，状态 |0〉 和 |1〉 构成了一个单量子比特的 *计算基*。QuTiP 函数 `basis` 的名字来源于这个定义，因为它使得量子对象可以表示计算基状态。

天地之间还有比我们的量子比特更多的事情。

我们可能觉得必须告诉 QuTiP 我们想要一个量子比特有点奇怪。毕竟，我们还能想要什么？实际上，相当多（是的，双关语非常有意）！

除了比特之外，还有许多其他方式可以表示经典信息，例如 *三进制*，它有三个可能值。然而，当我们编写程序时，我们通常不会看到使用除比特之外的其他方式来表示经典信息，因为选择一个约定并坚持下去非常有用。尽管如此，在电信系统等特定领域，除了比特之外的事物仍然有其用途。

以完全相同的方式，量子系统可以具有任何数量的不同状态：我们可以有量子三比特、量子四比特、量子五比特、量子十七比特等等，统称为量子 *d*its。虽然在某些情况下，使用量子 *d*its 而不是量子比特来表示量子信息可能很有用，并且可以具有一些非常有趣的数学属性，但量子比特为我们提供了进入量子编程所需的一切。

练习 5.2：使用 qt.basis 对多个量子比特进行操作

你如何使用 `qt.basis` 函数创建一个处于 |10〉 状态的两个量子比特寄存器？如何创建 |001〉 状态？请记住，`qt.basis` 的第二个参数是我们之前看到的计算基态的索引。

QuTiP 还提供了一些不同的函数来创建量子对象以表示幺正矩阵。例如，我们可以通过使用 `sigmax` 函数来创建 *X* 矩阵的量子对象。

列表 5.4 使用 QuTiP 创建 *X* 矩阵的对象

```
>>> import qutip as qt
>>> qt.sigmax()
Quantum object: dims = [[2], [2]], shape = (2, 2), type = oper, isherm = True
Qobj data =
[[0\. 1.]
 [1\. 0.]]
```

正如我们在第二章中看到的，`sigmax` 的矩阵表示 180° 的旋转（图 5.2）。

![图 5-2](img/5-2.png)

图 5.2 在 |0〉 状态下对量子比特执行 NOT 操作的量子等效可视化，使量子比特处于 |1〉 状态

QuTiP 还提供了一个名为 `ry` 的函数来表示旋转任意角度，而不是像 `x` 操作那样旋转 180°。我们在第二章中考虑旋转 |0〉 的任意角度 *θ* 时看到了 `ry` 所表示的操作。参见图 5.3 以复习我们现在所知道的 `ry` 操作。

![图 5-3](img/5-3.png)

图 5.3 QuTiP 函数 `ry` 的可视化，它对应于围绕量子比特的 *Y*-轴（指向页面直接外侧）的变量旋转 *θ*

现在我们已经掌握了一些单量子比特操作，我们如何在 QuTiP 中轻松模拟多量子比特操作？我们可以使用 QuTiP 的 `tensor` 函数快速使用张量积来创建我们的多量子比特寄存器和操作，正如我们在列表 5.5 中所展示的。

注意：由于单位矩阵通常用字母 *I* 表示，许多科学计算包使用 `eye` 这个名字作为双关语来指代单位矩阵。

列表 5.5 QuTiP 中的张量积

```
>>> import qutip as qt
>>> from qutip.qip.operations import hadamard_transform
>>> psi = qt.basis(2, 0)                                            ❶

>>> phi = qt.basis(2, 1)                                            ❷
>>> qt.tensor(psi, phi)
Quantum object: dims = [[2, 2], [1, 1]], shape = (4, 1), type = ket
Qobj data =
[[ 0.]                                                              ❸
 [ 1.]
 [ 0.]
 [ 0.]]
>>> H = hadamard_transform()                                        ❹

>>> I = qt.qeye(2)                                                  ❺

>>> qt.tensor(H, I)                                                 ❻
Quantum object: dims = [[2, 2], [2, 2]], shape = (4, 4),
➥ type = oper, isherm = True
Qobj data =
[[ 0.70710678  0\.          0.70710678  0\.        ]
 [ 0\.          0.70710678  0\.          0.70710678]
 [ 0.70710678  0\.         -0.70710678  0\.        ]
 [ 0\.          0.70710678  0\.         -0.70710678]]
```

❶ 将 psi 设置为表示 |*Ψ*〉 = |0〉

❷ 将 phi 设置为表示 |*ϕ*〉 = |1〉

❸ 在调用张量积之后，QuTiP 告诉我们|*Ψ*〉 ⊗ |*ϕ*〉 = |0〉 ⊗ |1〉 = |01〉中每个经典标签的振幅，使用与列表 4.3 相同的顺序。

❹ 将 H 设置为表示之前讨论过的 Hadamard 算符

❺ 我们可以使用 QuTiP 提供的 qeye 函数来获取一个表示单位矩阵的 Qobj 实例的副本，这是我们第一次在列表 4.8 中看到的。

❻ 表示量子操作的幺正矩阵通过张量积以与状态和测量相同的方式组合。

我们可以使用一个常见的数学技巧来证明应用状态和操作的张量积是如何工作的。比如说我们想要证明这个陈述：

如果我们对一个状态应用一个幺正算符，然后取张量积，我们将得到与应用张量积然后幺正算符相同的答案。

在数学上，我们会说对于任何幺正算符*U*和*V*以及任何状态|*Ψ*〉和|*ϕ*〉，(*U*|*Ψ*〉) ⊗ (*V*|*ϕ*〉) = (*U* ⊗ *V*) (|*Ψ*〉 ⊗ |*ϕ*〉)。我们可以使用的数学技巧是从左侧减去右侧。我们应该得到 0。我们将在以下列表中尝试这样做。

列表 5.6 在 QuTiP 中验证张量积

```
>>> (
...     qt.tensor(H, I) * qt.tensor(psi, phi) -         ❶
...     qt.tensor(H * psi, I * phi)                     ❷
... )
Quantum object: dims = [[2, 2], [1, 1]], shape = (4, 1), type = ket
Qobj data =
[[ 0.]                                                  ❸
 [ 0.]
 [ 0.]
 [ 0.]]
```

❶ 我们试图证明的语句的右侧，其中我们使用*H*和*I*作为*U*和*V*：(*U* ⊗ *V*) (|*Ψ*〉 ⊗ |*ϕ*〉)。

❷ 我们试图证明的语句的左侧，其中我们使用*H*和*I*作为*U*和*V*：(*U*|*Ψ*〉) ⊗ (*V*|*ϕ*〉)。

❸ 哈哈！如果它们的差为 0，则等式的两边是相等的。

注意：有关 QuTiP 中所有内置状态和操作的列表，请参阅[`qutip.org/docs/latest/guide/guide-basics.html#states-and-operators`](http://qutip.org/docs/latest/guide/guide-basics.html#states-and-operators)。

### 5.1.1 升级模拟器

目前的目标是使用 QuTiP 将我们的单量子位模拟器升级为具有 QuTiP 一些特性的多量子位模拟器。我们将通过向第二章和第三章的单量子位模拟器添加一些功能来实现这一点。

我们需要对模拟器从之前章节所做的最显著的改变是，我们不能再为每个量子位分配一个状态。相反，我们必须为设备中的整个*寄存器*分配一个状态，因为一些量子位可能彼此*纠缠*。让我们开始进行必要的修改，以将状态的概念分离到设备级别。

注意：要查看我们之前编写的代码以及本章的示例，请参阅本书的 GitHub 仓库：[`github.com/crazy4pi314/learn-qc-with-python-and-qsharp`](https://github.com/crazy4pi314/learn-qc-with-python-and-qsharp)。

为了复习，我们有两个用于我们的模拟器的文件：接口（interface.py）和模拟器本身（simulator.py）。设备接口（`QuantumDevice`）定义了与实际或模拟量子设备交互的方式，在 Python 中，它是一个对象，允许我们分配和释放量子位。

在接口中，我们不需要为 `QuantumDevice` 类添加任何新功能来模拟我们的 CHSH 游戏，因为我们仍然需要分配和释放量子比特。我们可以在 `Qubit` 类中添加功能，这个类与我们的 `SingleQubitSimulator` 一起在 simulator.py 中提供。

现在我们需要考虑，如果我们从 `QuantumDevice` 分配一个 `Qubit`，我们的接口中是否需要做出任何改变。在第二章中，我们看到了 Hadamard 操作对于在 QRNG 中旋转量子比特到不同基是有用的。让我们在此基础上添加一个新的方法到 `Qubit`，以便量子程序可以发送一种新的旋转指令，我们将需要使用量子策略来执行 CHSH。

列表 5.7 interface.py：添加新的 `ry` 操作

```
class Qubit(metaclass=ABCMeta):
    @abstractmethod
    def h(self): pass

    @abstractmethod
    def x(self): pass  

    @abstractmethod
    def ry(self, angle: float): pass      ❶

    @abstractmethod
    def measure(self) -> bool: pass

    @abstractmethod
    def reset(self): pass
```

❶ 抽象方法 ry，它通过一个角度参数来指定量子比特绕 *Y*- 轴旋转多远

这样就应该涵盖了我们需要对 `Qubit` 和 `QuantumDevice` 接口进行的所有更改，以便与 Eve 进行 CHSH 游戏。我们需要解决我们需要对 simulator.py 进行哪些更改，以便它能够分配、操作和测量多量子比特状态。

我们实现 `QuantumDevice` 的 `Simulator` 类的主要变化是需要属性来跟踪它有多少个量子比特以及寄存器的整体状态。下一个列表显示了这些变化以及分配和释放方法的更新。

列表 5.8 simulator.py：多量子比特 `Simulator`

```
class Simulator(QuantumDevice):                     ❶
    capacity: int                                   ❷
    available_qubits: List[SimulatedQubit]          ❸
    register_state: qt.Qobj                         ❹
    def __init__(self, capacity=3):         
        self.capacity = capacity         
        self.available_qubits = [                   ❺
            SimulatedQubit(self, idx)         
            for idx in range(capacity)         
        ]         
        self.register_state = qt.tensor(            ❻
            *[         
                qt.basis(2, 0)         
                for _ in range(capacity)         
            ]         
        )         
    def allocate_qubit(self) -> SimulatedQubit:     ❼
        if self.available_qubits:
            return self.available_qubits.pop()

    def deallocate_qubit(self, qubit: SimulatedQubit):
        self.available_qubits.append(qubit)
```

❶ 我们将名称从 SingleQubitSimulator 更改为 Simulator，以表明它更通用。这意味着我们可以用它来模拟多个量子比特。

❷ 更通用的 Simulator 类需要一些属性，首先是容量，它表示它可以模拟的量子比特数量。

❸ available_qubits 是一个包含 Simulator 正在使用的量子比特的列表。

❹ register_state 使用新的 QuTiP Qobj 来表示整个模拟器的状态。

❺ 列表推导式允许我们通过调用具有容量范围的索引的 SimulatedQubit 来创建一个可用量子比特的列表。

❻ register_state 通过取与模拟器容量相等的 |0〉 状态的多个复制品的张量积来初始化。The *[...] notation 将生成的列表转换为 qt.tensor 的参数序列。

❼ allocate_qubit 和 deallocate_qubit 方法与第三章中的相同。

不要窥视盒子，凡人！

正如我们使用 NumPy 来表示模拟器的状态一样，我们新升级的模拟器的 `register_state` 属性使用 QuTiP 来预测每个指令如何转换了我们的寄存器状态。然而，当我们编写量子程序时，我们是在列表 5.7 中给出的接口上进行操作的，这个接口没有提供任何让我们访问 `register_state` 的方式。

我们可以将模拟器视为一种封装了状态概念的 *黑盒*。如果我们的量子程序能够查看这个盒子内部，它们将能够通过复制信息的方式作弊，这是由不可克隆定理所禁止的。这意味着为了使量子程序正确，我们无法查看模拟器以查看其状态。

在本章中，我们将稍微作弊一下；但在下一章中，我们将修复这个问题，以确保我们的程序可以在实际的量子硬件上运行。

我们还将在我们的 `Simulator` 中添加一个新的 *私有* 方法，允许我们对设备中的特定量子比特应用操作。这将使我们能够在量子比特上编写方法，将操作发送回模拟器以应用于整个量子比特寄存器的状态。

提示：Python 对保持方法或属性为私有并不严格，但我们将在这个方法名前加上下划线来表示它仅用于类内部。

列表 5.9 simulator.py：为 `Simulator` 添加一个额外的方法

```
def _apply(self, unitary: qt.Qobj, ids: List[int]):               ❶
        if len(ids) == 1:                                         ❷
            matrix = qt.circuit.gate_expand_1toN(
                unitary, self.capacity, ids[0]
            )
        else:
            raise ValueError("Only single-qubit unitary matrices are supported.")

        self.register_state = matrix * self.register_state        ❸
```

❶ 私有方法 _apply 接收一个表示要应用的可逆操作的 Qobj 类型的输入单元，以及一个表示我们想要应用操作的 available_qubits 列表中索引的整数列表。目前，这个列表将只包含一个元素，因为我们目前只在我们的模拟器中实现单量子比特操作。我们将在下一章中放宽这个限制。

❷ 如果我们想要对一个寄存器中的量子比特应用单量子比特操作，我们可以使用 QuTiP 生成所需的矩阵。QuTiP 通过将我们的单量子比特操作的矩阵应用于正确的量子比特，并在其他地方应用 𝟙 来完成这项工作。这是由 gate_expand_1toN 函数自动完成的。

❸ 现在我们有了要乘以整个寄存器状态的正确矩阵，我们可以相应地更新寄存器的值。

让我们来看看 `SimulatedQubit` 的实现，这是一个表示我们如何模拟单个量子比特的类，前提是我们知道它是一个具有多个量子比特的设备的一部分。单量子比特和多量子比特版本的 `SimulatedQubit` 之间的主要区别在于，我们需要每个量子比特记住其“父”设备和在该设备中的位置或 `id`，这样我们才能将状态与寄存器关联起来，而不是与每个量子比特关联。这很重要，正如我们将在下一节中看到的，当我们想要测量多量子比特设备中的量子比特时。

列表 5.10 simulator.py：在多量子比特设备上执行单量子比特操作

```
class SimulatedQubit(Qubit):
    qubit_id: int
    parent: "Simulator"

    def __init__(self, parent_simulator: "Simulator", id: int):   ❶
        self.qubit_id = id
        self.parent = parent_simulator

    def h(self) -> None:
        self.parent._apply(H, [self.qubit_id])                    ❷

    def ry(self, angle: float) -> None:
        self.parent._apply(qt.ry(angle), [self.qubit_id])         ❸

    def x(self) -> None:
        self.parent._apply(qt.sigmax(), [self.qubit_id])
```

❶ 要初始化一个量子比特，我们需要父模拟器的名称（以便我们能够轻松关联）和量子比特在模拟器寄存器中的索引。`__init__` 然后设置这些属性并将量子比特重置到 |0〉 状态。

❷ 要实现 H 操作，我们要求 SimulatedQubit 的父对象（它是一个 Simulator 实例）使用 _apply 方法生成表示对整个寄存器操作的矩阵，然后更新寄存器状态。

❸ 我们还可以将 QuTiP 中的参数化 qt.ry 操作传递给 _apply 以旋转我们的量子比特绕 Y 轴旋转一个角度“angle”。

太好了！我们几乎完成了升级我们的模拟器以使用 QuTiP 并支持多个量子比特的工作。我们将在下一节中处理在多量子比特状态上模拟测量的工作。

### 5.1.2 测量：我们如何测量多个量子比特？

提示：本节是本书中最具挑战性的部分之一。如果第一次阅读时它没有太多意义，请不要担心。

在某种程度上，测量多个量子比特的工作方式与我们习惯于测量单量子比特系统的方式相同。我们仍然可以使用 Born 定律来预测任何特定测量结果的可能性。例如，让我们回到我们已经看到几次的 (|00〉 + |11〉) / √2 状态。如果我们测量处于该状态的一对量子比特，我们会以相等的概率得到“00”或“11”作为我们的经典结果，因为它们都有相同的振幅：1 / √2。

同样，我们仍然要求如果我们连续两次测量相同的寄存器，我们得到相同的答案。例如，如果我们得到“00”的结果，我们知道量子比特被留在 |00〉 = |0〉 ⊗ |0〉 状态。

然而，如果我们不测量整个量子寄存器而只测量其一部分，这会变得有点复杂。让我们看看几个例子，看看这是如何工作的。再次以 (|00〉 + |11〉) / √2 为例，如果我们只测量第一个量子比特并且得到“0”，我们知道我们下次测量时需要得到相同的答案。这种情况只能通过观察第一个量子比特上的“0”导致状态转换为 |00〉 来实现。

另一方面，如果我们测量处于 |+〉 状态的一对量子比特中的第一个量子比特会发生什么？首先，回顾一下当以向量形式表示时 |+〉 看起来是什么样子是有帮助的。

列表 5.11 使用 QuTiP 表示 |++〉 状态

```
>>> import qutip as qt
>>> from qutip.qip.operations import hadamard_transform
>>> ket_plus = hadamard_transform() * qt.basis(2, 0)                ❶
>>> ket_plus
Quantum object: dims = [[2], [1]], shape = (2, 1), type = ket       ❷
Qobj data =
[[0.70710678]
 [0.70710678]]
>>> register_state = qt.tensor(ket_plus, ket_plus)                  ❸
>>> register_state
Quantum object: dims = [[2, 2], [1, 1]], shape = (4, 1), type = ket
Qobj data =                                                         ❹
[[0.5]
 [0.5]
 [0.5]
 [0.5]]
```

❶ 首先将 |+〉 写作 *H*|0〉。在 QuTiP 中，我们使用 hadamard _ 变换函数 _ 来获取一个 Qobj 实例以表示 H，我们使用 basis(2, 0) 来获取一个表示 |0〉 的 Qobj。

❷ 我们可以打印出 ket_plus 来获取该向量中的元素列表；就像之前一样，我们称这些元素中的每一个为一个振幅。

❸ 为了表示状态 |+〉，我们使用 |+〉 = |+〉 ⊗ |+〉。

❹ 这个输出告诉我们 |++〉 对于四个计算基态 |00〉、|01〉、|10〉 和 |11〉 都有相同的振幅，正如 ket_plus 对于计算基态 |0〉 和 |1〉 的振幅相同。

假设我们测量第一个量子比特并得到“1”的结果。为了确保我们下次测量时得到相同的结果，测量后的状态不能在 |00〉 或 |01〉 上有任何振幅。如果我们只保留 |10〉 和 |11〉（我们之前计算的向量的第三行和第四行）上的振幅，那么我们得到的状态就变成了 (|10〉 + |11〉) / √2。

√2 从哪里来的？

我们包括了一个√2，以确保当我们测量第二个量子比特时，所有测量概率的总和仍然为 1。为了使 Born 规则有意义，我们总是需要每个振幅平方的总和加起来为 1。

尽管如此，我们还可以用另一种方式来表示这个状态，我们可以使用 QuTiP 来检查这一点。

列表 5.12 使用 QuTiP 表示|1+〉状态

```
>>> import qutip as qt
>>> from qutip.qip.operations import hadamard_transform
>>> ket_0 = qt.basis(2, 0)
>>> ket_1 = qt.basis(2, 1)
>>> ket_plus = hadamard_transform() * ket_0       ❶
>>> qt.tensor(ket_1, ket_plus)
Quantum object: dims = [[2, 2], [1, 1]], shape = (4, 1), type = ket
Qobj data =
[[0\.        ]
 [0\.        ]
 [0.70710678]
 [0.70710678]]
```

❶ 回想一下，我们可以将|+〉写成*H*|0〉。

这告诉我们，如果我们只保留与测量第一个量子比特得到“1”结果一致的状态|+〉的部分，那么我们得到|1〉 = |1〉 ⊗ |+〉。也就是说，在这种情况下，第二个量子比特根本没有任何变化！

练习 5.3：测量另一个量子比特

在我们的两个量子比特从|++〉状态开始的例子中，假设我们测量了第二个量子比特。检查一下，无论我们得到什么结果，第一个量子比特的状态都不会发生变化。

为了更普遍地弄清楚测量寄存器的一部分意味着什么，我们可以使用线性代数中的另一个概念，即*投影器*。

定义 A *投影器*是状态向量（括号中的“ket”或|+〉部分）和测量（括号中的“bra”或〈+|部分）的乘积，它代表我们的要求：如果*发生*某种测量结果，那么我们必须转换到一个与该测量一致的状态。

见图 5.4，了解单量子比特投影器的快速示例。在多个量子比特上定义投影器的工作方式完全相同。

![图片](img/5-4.png)

图 5.4 单量子比特状态的投影器作用示例

在 QuTiP 中，我们通过使用`.dag()`方法（简称为*dagger*，这是对图 5.4 中看到的数学符号的回溯）来写出与基相对应的共轭。幸运的是，即使数学运算不是那么直接，在 Python 中编写起来并不那么糟糕，正如我们接下来可以看到的。

列表 5.13 simulator.py：测量寄存器中的单个量子比特

```
def measure(self) -> bool:
        projectors = [                                                     ❶
            qt.circuit.gate_expand_1toN(                                   ❷
                qt.basis(2, outcome) * qt.basis(2, outcome).dag(),
                self.parent.capacity,
                self.qubit_id
            )
            for outcome in (0, 1)
        ]
        post_measurement_states = [
            projector * self.parent.register_state                         ❸
            for projector in projectors
        ]
        probabilities = [                                                  ❹
            post_measurement_state.norm() ** 2
            for post_measurement_state in post_measurement_states
        ]
        sample = np.random.choice([0, 1], p=probabilities)                 ❺
        self.parent.register_state = post_measurement_states[sample].unit()❻
        return bool(sample)

    def reset(self) -> None:                                               ❼
        if self.measure(): self.x()
```

❶ 使用 QuTiP 制作一个投影器列表，每个可能的测量结果一个。

❷ 如列表 5.9 所示，使用 gate_expand_1toN 函数将每个单量子比特投影器扩展为作用于整个寄存器的投影器

❸ 使用每个投影器来挑选出与每个测量结果一致的状态部分

❹ 每个投影器选择的长度（在 QuTiP 中用.unit()方法表示）告诉我们每个测量结果的可能性。

❺ 一旦我们得到了每个结果的概率，我们可以使用 NumPy 来选择一个结果。

❻ 使用 QuTiP 内置的.unit()方法确保测量概率的总和仍然为 1

❼ 如果测量的结果是|1〉，那么使用 x 指令翻转会将其重置回|0〉。

## 5.2 CHSH：量子策略

现在我们已经扩展了我们的模拟器以处理多个量子比特，让我们看看我们如何模拟一个基于*量子*的策略，这将使玩家的获胜概率高于任何经典策略！见图 5.5，以提醒如何玩 CHSH 游戏。

![图片](img/5-5.png)

图 5.5 CHSH 游戏，一个有两个玩家和一个裁判的非定域游戏。裁判以比特值的形式向每个玩家提出问题，然后每个玩家必须想出如何回应裁判。如果玩家们的响应的布尔异或与裁判问题的经典与相同，则玩家获胜。

现在，你和 Eve 有了量子资源，让我们从最简单的方法开始：你们每个人从同一个设备中分配到一个量子比特。我们将使用我们的模拟器来实现这个策略，所以这并不是真正测试量子力学，更多的是测试我们的模拟器是否与量子力学一致。

注意：我们无法模拟玩家真正非定域性，因为模拟器部分需要通信来模拟量子力学。以这种方式忠实模拟量子游戏和量子网络协议暴露了许多有趣的经典网络拓扑问题，这些问题远远超出了本书的范围。如果您对更多用于量子网络而不是量子计算的模拟器感兴趣，我们建议查看 SimulaQron 项目([www.simulaqron.org](http://www.simulaqron.org))以获取更多信息。

让我们看看如果我们每个人从一个单量子比特开始，并且这些量子比特处于（|00〉 + |11〉）/ √2 状态，这是我们在这章中看到几次的状态，我们和 Eve 能有多经常获胜。不用担心如何准备这种状态；我们将在第六章中学习如何做到这一点。现在，让我们看看一旦我们有了这些量子比特，我们能用它们做什么。

使用这些量子比特，我们可以为我们在本章开头看到的 CHSH 游戏形成一个新的量子策略。窍门是我们和 Eve 可以在从裁判那里得到各自的消息后对各自的每个量子比特应用操作。

事实上，`ry`对于这种策略非常有用。它让我们和 Eve 在裁判要求我们输出相同答案（00、01 和 10 情况）的频率上稍作权衡，以便在需要输出不同答案（11 情况）时表现得更好，如图 5.6 所示。

![](img/5-6.png)

图 5.6 通过旋转量子比特赢得 CHSH 游戏。如果我们从裁判那里得到一个`0`，我们应该将我们的量子比特旋转 45°；如果我们得到一个`1`，我们应该将我们的量子比特旋转 135°。

从这个策略中我们可以看到，我们和 Eve 在测量之前对各自的量子比特要做什么都有一个相当简单、直接的规定。如果我们从裁判那里得到一个`0`，我们应该将我们的量子比特旋转 45°；如果我们得到一个`1`，我们应该将我们的量子比特旋转 135°。如果您喜欢表格方法来处理这个策略，表 5.1 展示了总结。

表 5.1 我们和 Eve 根据从裁判那里接收到的输入比特对我们量子比特进行的旋转。注意，它们都是`ry`旋转，只是角度不同（转换为弧度用于`ry`）。

| 裁判的输入 | 我们的旋转 | Eve 的旋转 |
| --- | --- | --- |
| 0 | `ry(90 * np.pi / 180)` | `ry(45 * np.pi / 180)` |
| 1 | `ry(0)` | `ry(135 * np.pi / 180)` |

如果这些角度看起来是随机的，请不要担心。我们可以使用我们新的模拟器来检查它们是否有效！下一个列表使用我们添加到模拟器中的新功能来编写量子策略。

列表 5.14 chsh.py：一个使用两个量子比特的量子 CHSH 策略

```
import qutip as qt
def quantum_strategy(initial_state: qt.Qobj) -> Strategy:
    shared_system = Simulator(capacity=2)                   ❶
    shared_system.register_state = initial_state
    your_qubit = shared_system.allocate_qubit()             ❷
    eve_qubit = shared_system.allocate_qubit()

    shared_system.register_state = qt.bell_state()          ❸
    your_angles = [90 * np.pi / 180, 0]                     ❹
    eve_angles = [45 * np.pi / 180, 135 * np.pi / 180]

    def you(your_input: int) -> int:
        your_qubit.ry(your_angles[your_input])              ❺
        return your_qubit.measure()                         ❻

    def eve(eve_input: int) -> int:                         ❼
        eve_qubit.ry(eve_angles[eve_input])
        return eve_qubit.measure()

    return you, eve                                         ❽
```

❶ 要开始量子策略，我们需要创建一个 QuantumDevice 实例，我们将在这个实例中模拟我们的量子比特。

❷ 我们可以将标签分配给每个量子比特，就像我们将它们分配给共享系统一样。

❸ 我们稍微作弊一下，将我们的量子比特的状态设置为纠缠态（|00〉 + |11〉）/ √2。我们将在第六章中看到如何从头开始制备这个状态，以及为什么制备这个状态的函数被称为 bell_state。

❹ 我们和欧娃需要根据裁判的输入进行的旋转角度

❺ 玩 CHSH 游戏的策略始于我们根据裁判输入的经典比特旋转我们的量子比特。

❻ 我们策略返回的经典比特值是我们测量量子比特时得到的比特值。

❼ 欧娃的策略与我们的类似；她只是对初始旋转使用了不同的角度。

❽ 就像我们的经典策略一样，quantum_strategy 返回一个表示我们和欧娃各自行动的函数元组。

现在我们已经实现了 `quantum_strategy` 的 Python 版本，让我们看看我们使用 CHSH 游戏的 `est_win_probability` 函数可以赢多少次。

列表 5.15 运行 CHSH 使用我们的新 `quantum_strategy`

```
>>> est_win_probability(quantum_strategy)    ❶
0.832
```

❶ 当你尝试这个时，你可能得到略多于或少于 85%，因为获胜概率是在幕后使用二项分布估计的。对于这个例子，我们预计误差条约为 1.5%。

列表 5.15 中估计的 83.2% 的获胜概率高于我们使用任何经典策略所能获得的概率。这意味着我们和欧娃可以比任何其他经典玩家更频繁地赢得 CHSH 游戏——太棒了！然而，这个策略展示的是像（|00〉 + |11〉）/ √2 这样的态是量子力学提供的重要资源的一个例子。

注意，像（|00〉 + |11〉）/ √2 这样的态被称为 *纠缠*，因为它们不能写成单个量子比特态的张量积。随着我们的深入，我们将看到更多纠缠的例子，但纠缠是我们能够在编写量子程序时使用的最神奇和有趣的事情之一。

正如我们在本例中所见，纠缠使我们能够在我们想要从量子系统中获取有用信息时，创建可以利用的数据相关性。

光速仍然是一个东西

如果你读过关于相对论的内容（如果你没有，没关系），你可能听说过不可能以超过光速的速度发送信息。从我们目前对纠缠的了解来看，量子力学似乎违反了这一点，但事实上，纠缠*永远*不能单独用来发送我们选择的消息。我们总是需要在使用纠缠的同时发送其他东西。这意味着光速仍然限制了信息在宇宙中传播的速度——谢天谢地！

纠缠远非奇怪或奇怪，它是我们关于量子计算已经学到的内容的直接结果：它是量子力学*线性*的直接后果。如果我们能够准备一个处于|00〉状态和|11〉状态的二量子比特寄存器，那么我们也可以准备一个这两个状态的线性组合状态，例如（|00〉 + |11〉）/ √2。

由于纠缠是量子力学线性的直接结果，CHSH 游戏也为我们提供了一个很好的方法来检查量子力学是否真的正确（或者我们的数据所能显示的最好）。让我们回到列表 5.15 中的胜率。如果我们进行一个*实验*，并且看到大约 83.2%的胜率，这告诉我们我们的实验不可能完全是经典的，因为我们知道经典策略最多只能赢 75%的时间。这个实验在历史上已经进行了很多次，也是我们了解我们的宇宙不仅仅是经典的原因之一——我们需要量子力学来描述它。

注意：在 2015 年，CHSH 游戏中的两个玩家相隔超过一公里！

自测试：非局域游戏的应用

这暗示了非局域游戏的一个应用：如果我们能够与 Eve 一起玩并赢得一个非局域游戏，那么在这个过程中，我们必须已经构建了一些我们可以用来发送量子数据的东西。这种洞察力导致了一些被称为*量子自测试*的想法，其中我们让设备的一部分与其他部分玩非局域游戏，以确保设备正常工作。

本章中我们编写的模拟器为我们提供了观察那些实验如何工作的所有必要信息。现在我们可以继续使用量子力学和量子比特来做一些很酷的事情，同时我们知道量子力学确实是我们的宇宙运作的方式。

## 摘要

+   我们可以使用 QuTiP 包来帮助我们处理张量积和其他我们需要在 Python 中编写多量子比特模拟器的计算。

+   QuTiP 中的`Qobj`类跟踪了我们想要模拟的状态和算符的许多有用属性。

+   我们和 Eve 可以使用量子策略来玩 CHSH 游戏，在我们开始玩游戏之前，我们共享一对纠缠量子比特。

+   通过将 CHSH 游戏编写成一个量子程序，我们可以证明使用纠缠量子比特对的玩家比只使用经典计算机的玩家赢的次数更多，这与我们对量子力学的理解是一致的。
