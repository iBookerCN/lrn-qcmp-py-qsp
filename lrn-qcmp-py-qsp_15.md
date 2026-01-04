# 12 使用量子计算机进行算术

本章涵盖

+   使用 Q#数值库进行编程

+   实现 Shor 算法以分解整数

+   认识量子计算对安全基础设施的影响

在第十一章中，我们使用了 Grover 算法中的一种量子编程技术——振幅放大，来加速搜索非结构化数据集。虽然对于较小的数据集来说，Grover 的搜索方法并不是最有效的方法，但当我们着眼于解决更大和更大的问题时，我们的量子方法提供了明显的优势。在本章的最后，我们将利用本书中开发的所有技能来处理最著名的量子算法之一：Shor 算法。我们将实现 Shor 算法，并展示它如何在我们尝试分解大整数时给我们带来优势。虽然这可能不是最有意思的任务，但分解整数的难度实际上支撑着我们当前的大部分加密基础设施。

## 12.1 将量子计算分解为安全性

在本书的第一部分，我们看到了量子概念如何应用于使用量子密钥分发等技术安全地发送数据。尽管如此，没有 QKD，关键数据也一直在互联网上秘密共享。互联网被用来共享支付数据、个人健康数据和约会偏好，甚至用来组织政治运动。在本章中，我们将探讨经典计算机如何保护我们的隐私，以及量子计算如何改变我们决定使用哪些工具来保护我们的数据的方式。

注意：现在我们有了用量子计算机解决更难问题的工具，本章的场景比我们之前的大部分游戏和场景都要复杂一些。如果一开始事情没有弄明白，请不要担心：慢慢来，仔细阅读。我们保证这会物有所值！

首先，让我们看看使用经典计算机保护数据的最先进技术。实际上，在经典数学中存在许多不同的问题，其中一些非常容易解决（例如，“2 + 2 等于多少？”），而另一些则非常困难（例如，“P 是否等于 NP？”）。在这两个极端之间，我们得到一些问题，除非有人给我们提示，否则它们很难解决。在这种情况下，它们变得容易解决。这些问题往往看起来更像*谜题*，可以用于隐藏数据：我们必须知道秘密提示或使用大量的计算时间来解决它们。

小贴士：在第三章中，我们看到了量子密钥分发，这是一种依靠量子力学而不是谜题来安全分享信息的好方法。尽管如此，我们可能并不总是能将量子比特发送给我们的朋友，因此理解如何使用谜题来安全且私密地交流仍然很重要。

正如我们将在本章后面看到的那样，分解数字可以是这些密码学算法可以依赖的谜题之一，以实现安全性。目前正在使用许多非常重要的算法和密码学协议，它们依赖于分解大数难题的难度。如果你猜到量子计算机可以帮助我们分解大数，你就在正确的道路上。

进入 *Shor 算法*。使用经典计算机，我们可以将寻找整数因子的难题或谜题简化为解决一种关于在模运算（也称为 *时钟运算*，我们将在本章后面看到更多）中使用函数重复速度的谜题。如果我们使用 Shor 算法，估计函数重复速度正是我们可以在量子计算机上轻松解决的谜题。让我们深入研究 Shor 算法的步骤，然后看看如何使用它的一个例子：

*场景：分解整数* *N*

*假设我们正在尝试分解整数* *N*，*并且我们事先知道* *N* *恰好有两个质因数。使用 Q#实现 Shor 算法来分解* *N*。

同余数和半同余数

作为一项有用的术语，我们说两个除了 1 以外没有其他公因数的数是 *互质数*。例如，15 和 16 都不是质数，但就它们彼此而言，15 和 16 是互质的。

同样，我们说一个恰好有两个质因数的数是 *半同余数*。例如，15 是半同余数，因为 15 = 3 × 5，并且因为 3 和 5 都是质数。另一方面，28 不是半同余数，因为 28 = 4 × 7 = 2 × 2 × 7。在考虑密码学时，半同余数经常出现，因此在我们的场景中通常假设这一点是有用的。

我们可以执行算法 12.1 中的步骤（如图 12.1 所示的流程图），结合我们在第九章和第十章中学到的相位估计知识以及一些经典数学，来找到 *N* 的因子。

模运算小组

在算法 12.1 中，我们需要一个额外的经典数学运算符：模运算符。如果你之前没有见过这个运算符，不要担心；我们将在本章后面更详细地介绍它。

*算法 12.1：使用 Shor 算法分解整数的伪代码*

1.  选择一个随机整数 *g*，我们称之为 *生成器*。

1.  通过确定生成器 *g* 和 *N* 是否互质来检查生成器是否意外地是一个因子。如果它们共享一个公因数，那么我们就有了一个新的 *N* 因子；否则继续执行算法的其余部分。

1.  使用迭代相位估计来找到经典函数 *f*(*x*) = *g^x* mod *N* 的 *频率*。频率告诉我们当 *x* 增加时，*f* 多快会回到相同的值。

1.  使用一个称为 *连分数展开* 的经典算法，将上一步中的频率转换为周期 (*r*)。周期 *r* 应该具有这样的性质，即对于所有输入 *x*，*f*(*x*) = *f*(*x* + *r*)。

1.  如果我们找到的周期*r*是奇数，则回到步骤 1 并做出新的猜测。如果*r*是偶数，则进入下一步。

1.  要么是*g*^(*r*/2) − 1，要么是*g*^(*r*/2) + 1 与*N*共享一个因子。

注意：在算法 12.1 中，需要注意的是，只有第 3 步涉及任何量子计算。Shor 算法的大部分步骤最适合经典硬件，并展示了量子硬件可能会如何被使用。也就是说，量子硬件和算法作为量子经典算法的*子程序*工作得很好。

![](img/12-1.png)

图 12.1 将 Shor 算法表示为流程图。为了分解整数*N*，Shor 算法使用相估计和量子计算机来找到另一个整数 a 的幂在模*N*下的函数的周期。经过一些经典的后处理，这个周期可以用来找到*N*的因子。

现在我们已经看到了 Shor 算法的步骤，列表 12.1 展示了最终实现可能的样子。操作`FactorSemiprimeInteger`是算法的入口点：它接受我们想要分解的整数作为输入，并返回它的两个因子。

列表 12.1 分解半素整数 Q#代码

```
operation FactorSemiprimeInteger(number : Int) : (Int, Int) {
    if (number % 2 == 0) {                                            ❶
        Message("An even number has been given; 2 is a factor.");
        return (number / 2, 2);
    }
    mutable factors = (1, 1);
    mutable foundFactors = false;

    repeat {
        let generator = DrawRandomInt(3,number - 2);                  ❷

        if (IsCoprimeI(generator, number)) {
            Message($"Estimating period of {generator}...");
            let period = EstimatePeriod(generator, number);           ❸
            set (foundFactors, factors) = MaybeFactorsFromPeriod(     ❹
                generator, period, number
            );
        } else {
            let gcd = GreatestCommonDivisorI(number, generator);
            Message(
                $"We have guessed a divisor of {number} to be " +
                $"{gcd} by accident. Nothing left to do."
            );
            set foundFactors = true;
            set factors = (gcd, number / gcd);
        }
    }
    until (foundFactors)                                              ❺
    fixup {
        Message(
            "The estimated period did not yield a valid factor, " +
            "trying again."
        );
    }
    return factors;                                                   ❻
}
```

❶ 首先检查我们是否被要求分解一个偶数，因为在这种情况下 2 必须是因子

❷ 按照算法 12.1 的第 1 步，我们选择一个随机数来定义我们用来分解“数字”的周期函数。

❸ 在本章中，我们学习如何编写一个 EstimatePeriod 操作来处理算法 12.1 的第 3 步和第 4 步，使用我们关于相估计所学的知识。

❹ 一旦我们得到了周期，我们就可以使用算法 12.1 的第 5 步和第 6 步来猜测“数字”的因子；我们将在本章后面写 MaybeFactorsFromPeriod。

❺ 如果出现问题（例如，我们的发生器有一个奇数周期），我们使用重复/直到循环再次尝试。

❻ 返回我们使用量子程序找到的“数字”的两个因子

幸运不是一切，但它可以有所帮助！

在列表 12.1 中，我们在继续 Shor 算法的其余步骤之前，使用`IsCoprimeI`来检查`generator`是否是`number`的因子。如果我们真的很幸运，那么`generator`已经是因子，在这种情况下我们不需要量子计算机来帮助分解`number`。

虽然我们在笔记本电脑或台式机上可以模拟的小例子中可能经常幸运，但随着“数字”变大，偶然猜对正确因子的难度越来越大，因此 Shor 算法几乎总是非常有帮助。

由于这是本书的最后一章，我们拥有了理解列表 12.1 中发生的事情所需的全部量子概念；唯一缺少的是将我们所学内容与分解半素数问题相联系的经典部分，以及一些有用的 Q# 库的部分，这些部分可以帮助我们。如前所述，这里只使用了一步量子技术，它是通过创建一个实现我们想要学习的经典函数的或然函数来实现的。通过使用叠加态，应用或然函数，并进行相位估计，我们可以了解经典函数的性质：在这里，是周期。在本章的其余部分，我们将详细讲解算法 12.1，并涵盖运行 Shor 算法所需的最后几块拼图。我们需要理解算法 12.1 的第一块拼图是经典数学中称为 *模数算术* 的一部分，所以让我们开始吧！

## 12.2 将模数数学与分解相联系

一种寻找可用于安全环境中的谜题的方法是观察模数算术是如何工作的。与普通算术不同，在模数算术中，一切就像时钟上的小时一样循环回来。例如，如果有人问我们在 11 点之后两小时是什么时间，如果我们回答说“13 点”，我们可能会得到一个非常奇怪的表情。更有可能的是，那个人希望得到一个像“1 点”这样的答案——也就是说，如果他们不使用 24 小时制的话。

使用模运算，我们可以通过以下方式表达这个想法：11 + 2 = 1 mod。在这个等式中，mod 12 表示我们希望任何超过 12 的数都循环回到起点，如图 12.2 所示。

![图片](img/12-2.png)

图 12.2 使用时钟来理解模数运算。当进行“mod *N*”的加法和乘法运算时，我们可以将正常的数线想象成被 *N* 个小时环绕的时钟面。就像 11 点过两小时是 1 点一样，当在 mod 12 下工作时，11 + 2 = 1。

当算术可以像这样循环时，确定不同的计算起点可能会变得困难。如果我们处理的是普通实数，例如，如果我们已知 *a* 和 *a^b*，那么计算 *b* 是很容易的；我们可以通过对 *a^b* 取对数来找到 *b*。如果我们尝试在模数算术中解决相同的问题，它可能会很快变得复杂。例如，当计算 mod 21 时，5 的幂是 1, 5, 4, 20, 16, 17, 1，……。表面上，5, 4 和 16 不像是同一个数的幂，更不用说按递增顺序排列了，当我们从取模 21 的指数反向工作时，我们需要检查的起点可能更多。

练习 12.1：11 的幂

当计算 mod 21 时，11 的幂是多少？需要多长时间才能循环回到 11⁰ = 1？

在最后取模 21 是否重要，或者是否在每一步都计算模数？

*提示*：Python 或 Q# 都非常适合这个任务，因为两者都定义了模运算符 `%`。

练习解答

本书中的所有练习题解答都可以在配套代码仓库中找到：[`github.com/crazy4pi314/learn-qc-with-python-and-qsharp`](https://github.com/crazy4pi314/learn-qc-with-python-and-qsharp)。只需进入我们当前章节的文件夹，然后打开名为练习题解答的 Jupyter notebook。

观察到给定 *a^b* mod *N* 求解 *b* 是困难的这一事实，已经给我们提供了一个可以用来隐藏一些数据的谜题！这个谜题通常被称为**离散对数问题**。如果爱丽丝想与我们分享一个秘密，我们可以先公开地同意一个小的数字，比如 *g* = 13，和一个大的数字，比如 *N* = 71。然后我们各自随机选择一个秘密数字：假设爱丽丝选择了 *a* = 4，而我们选择了 *b* = 5。爱丽丝随后发送给我们 *g^a* mod *N* = 19，而我们发送回 *g^b* mod *N* = 34。如果我们计算 (*g^a*)^(*b*) mod *N* = 19⁵ mod 71 = 45 和爱丽丝计算 (*g^b*)^(*a*) mod 71 = 34⁴ mod 71 = 45，我们都会得到相同的数字，但窃听者必须解决我们之前看到的时钟跳跃谜题才能计算出结果（见图 12.3）。由于 *g^(ab)* = 45 是我们和爱丽丝都知道但其他人不知道的数字，我们可以使用 *g^(ab)* 作为密钥，利用我们在第三章中学到的知识来隐藏我们的信息。

警告：不要在家中尝试

这个协议的许多技术条件超出了本书的范围。选择 *g* 和 *N* 不当可能会破坏这种技术提供的任何安全性，使经验丰富的攻击者轻易破解。自己这样做也很容易引入错误，所以请仅将其视为一个概念示例！

如果你对使用这类谜题来保护数据安全的实际方面感兴趣，Niels Ferguson、Bruce Schneier 和 Tadayoshi Kohno 的《密码学工程》（Wiley，2010）是一本很好的书，你可以从中继续学习。

![图片](img/12-3.png)

图 12.3 使用离散对数问题作为谜题来隐藏秘密信息。在这里，我们与爱丽丝分享的信息受到保护，如果某人难以计算撤销模运算操作，如指数函数，那么这些信息就是安全的。

与 QKD 不同，这种共享秘密数据的方式（称为**迪菲-赫尔曼协议**）依赖于我们和爱丽丝使用的谜题在没有窃听者可以访问的提示下难以解决的假设。如果有人可以有效地解决像为 *a* 给定 *g* 和 *N* 求解 *g^a* mod *N* 这样的谜题，那么我们的数据几乎就是公开的。

另一个常用于保护数据的谜题是 *RSA 算法*，它使用更高级的经典数学将分解大整数变成一个谜题。正如我们可以通过解 *g^a* mod *N* 来破解 Diffie–Hellman，我们也可以通过解 *N* = *pq* 来破解 RSA，给定只有 *N*。在 RSA 谜题中，我们称 *N* 为 *公钥*，因子 *p* 和 *q* 为 *私钥*；如果我们能够轻松地分解 *N*，我们就可以仅通过公钥获得私钥。考虑到这一点，我们可以使之前的情况更加精确：

*场景：破解 RSA*

*假设我们知道一个公钥* *N*。使用 Q# 实现 Shor 算法来分解 *N* 以恢复私钥 *p* 和 *q*。

破解它，直到我们成功

与前几章的场景相比，这个场景可能显得有点 ... 恶劣。然而，在实践中，理解对我们保持数据安全所使用的工具和协议的攻击是至关重要的，这样我们才能相应地调整我们的方法。如果我们使用像 RSA 这样的加密算法来保护数据，那么在该算法上实施量子攻击可以帮助我们了解攻击者需要多大的量子设备来破坏我们的数据。毕竟，有从“RSA 完全没问题”到“我们应该感到恐慌”的各种说法；区分这些极端需要了解攻击者所需的资源。

换句话说，通过探索一个让我们暂时扮演攻击者角色的场景，我们可以了解成功攻击 RSA 需要多少量子计算能力。我们将在本章末尾回到这个话题，但就目前而言，像攻击者一样思考是有帮助的。了解量子计算机如何攻击经典密码学是一个很好的场景，可以练习应用我们的量子计算技能！

尽管如此，使用这个例子时仍需谨慎。量子计算对信息安全的影响取决于我们对经典算法的假设、量子算法的改进、量子硬件发展的进展、我们需要前向保密持续多长时间，以及许多其他此类担忧。不幸的是，要充分涵盖所有这些内容以做出关于如何最佳部署密码学的负责任决策，需要的空间比这本书剩下的空间要多，因此我们建议记住，本章中的 RSA 场景只是一个例子，而不是对该主题的完整分析。

结果表明，尽管 Diffie–Hellman 和 RSA 看起来非常不同，我们仍然可以使用一些经典数学将 RSA 分解难题转化为另一个例子，即当我们执行模运算时如何快速在时钟面上移动（Diffie–Hellman 难题）。然后，我们可以使用第十章中学到的知识在量子计算机上轻松解决这个问题。让我们快速通过一个使用 Shor 算法分解小整数的例子，以便我们可以看到所有这些部分是如何工作的。

### 12.2.1 使用 Shor 算法分解的例子

Shor 算法列出的步骤可能看起来非常抽象，所以在我们深入探讨它们是如何工作之前，让我们尝试一个例子，使用我们之前学到的关于模运算的知识。比如说，我们想要分解的数是 21；真实的 RSA 公钥将会大得多，但为了手动计算方便，我们还是用 21。请相信我们——这样可以使数学问题简单得多。

这里是算法 12.1 分解 21 的步骤：

1.  选择一个随机整数作为生成器；让我们假设我们使用 11。

1.  我们可以验证，由于 11 与 21 没有公共因子，我们可以将其用作下一步的生成器。

1.  很遗憾，我们无法在脑海中完成量子步骤，因此我们使用 Q#迭代相位估计操作来估计通过应用实现经典函数 *f*(*x*) = 11^(*x*) mod 21 的或然函数产生的相位。它返回一个相位 *ϕ*，我们可以通过以下方程将其转换为频率 427：(*ϕ* * 2⁹)) / 2*π*。

1.  我们在 427 上使用连分数算法来猜测周期可能是什么。手动计算，我们得到周期的估计值为 6。

1.  我们找到的周期是偶数，因此我们可以继续到下一步。

1.  使用周期 6，我们得到 11^(6/2) − 1 mod 21 = 7 或者 11^(6/2) + 1 mod 21 = 9 与 21 有公共因子。我们可以检查并验证每个可能性，以确认 7 确实是 21 的因子。

练习 12.2：寻找公共因子

尝试从上一个过程中的第 6 步开始，但使用 35 作为要分解的数，17 作为生成器，12 作为周期。检查从第 6 步得到的答案中，是否有任何一个或两个与 35 有公共因子。

使用 Python 或 Q#，尝试用 *N* = 143，*g* = 19，和周期 *r* = 60 进行相同的操作。

*注意*：在下一节中，我们将看到如何使用经典计算机轻松分解一个数，当给定另一个与其共享一些因子的数时。

虽然分解像 21、35 或 143 这样小的数需要做很多工作，但完全相同的过程也适用于更大的整数，例如我们在尝试解决 RSA 算法用于保护数据的难题时可能会遇到的整数。

本章的其余部分将详细说明每个步骤，并展示它们如何协同工作以分解整数。为了启动这个过程，让我们看看周期查找如何帮助我们分解整数，以及我们如何可以使用 Q#来实现这种经典数学。

## 12.3 经典代数和分解

在心中考虑使用 Shor 算法的具体例子，我们可以看到经典算术和代数如何帮助利用量子计算。在深入探讨算法的核心量子部分之前，了解经典部分为什么有助于分解整数是有帮助的。

我们可能从代数中记得，对于任何数 *x*，*x*² − 1 = (*x* + 1)(*x* − 1)。实际上，这在模（时钟）算术中同样适用。如果我们发现生成器 *g* 的周期 *r* 是偶数，

+   那就意味着存在一个整数 *k* ...

+   使得 *g^r* = *g*^(2*k*) mod *N* = 1。

从每一侧减去 1，我们得到 (*g*^(2*k*) − 1) mod *N* = 0，

+   因此，使用 *x*² − 1 = (*x* + 1)(*x* − 1) 可以给我们带来...

+   (*g^k* + 1)(*g^k* − 1) mod *N* = 0。

这有什么关系呢？如果我们有 *x* mod *N* = 0，那么这告诉我们 *x* 是 *N* 的倍数。回想一下时钟的类比，0，12，24，36 等等都等于零模 12。换句话说，如果 *x* mod *N* = 0，那么存在某个整数 *y* 使得 *x* = *yN*。利用这一点和周期，我们知道存在某个整数 *y* 使得 (*g^k* + 1)(*g^k* − 1) = *yN*。如果 *g^k* − 1 或 *g^k* + 1 是 *N* 的倍数，我们并没有学到多少；但在任何其他情况下，它告诉我们 *g^k* − 1 或 *g^k* + 1 必须与 *N* 共享一个因子。

为了确定 *g^k* − 1 或 *g^k* + 1 是否与 *N* 共享一个因子，我们可以计算每个猜测与 *N* 的最大公约数（GCD）。使用称为欧几里得算法的技术，在经典计算机上这样做是直截了当的。

注意：由于最大公约数（GCD）在经典计算中非常容易计算，为什么我们需要量子计算机来帮助分解？在 Shor 算法的这个阶段，我们已经将潜在的因子缩小到两个非常好的猜测，并且只使用 GCD 在这些猜测上进行。如果我们没有将事情缩小到如此好的程度，我们就需要在许多许多更多的猜测上使用 GCD，才有可能找到 *N* 的因子。即使最大公约数（GCD）的确定如此简单，我们仍然需要一种好方法来首先将其缩小到一组好的猜测。

在 Q# 中，我们可以使用 `GreatestCommonDivisorI` 函数来计算最大公约数（GCD），如列表 12.2 所示，其中代码在 Q# Jupyter Notebook 中运行。我们可以通过以下方式检查是否从 `GreatestCommonDivisorI` 获得了正确的输出：从两个以质因数乘积表示的整数开始：例如，*a* = 2 × 3 × 113 和 *b* = 2 × 3 × 5 × 13。由于这两个整数只共享 2 和 3 作为因子，它们的最大公约数应该是 2 × 3 = 6。

Q# 标准库文档

如同往常，列表 12.2 以 `open` 语句开始，允许我们使用 Q# 标准库中提供的函数和操作。在这种情况下，计算两个整数 GCD 的 Q# 函数位于 `Microsoft.Quantum.Math` 命名空间中，因此我们首先打开该命名空间以使该功能可用。同样，我们需要打开 `Microsoft.Quantum.Diagnostics` 命名空间来使用测试我们新 `GcdExample` 函数所需的事实和断言。

要查看 Q# 标准库中可用的完整列表，请查看 [`docs.microsoft.com/en-us/qsharp/api/`](https://docs.microsoft.com/en-us/qsharp/api/) 以获取完整参考。

列表 12.2 查找两个整数的最大公约数

```
In [1]: open Microsoft.Quantum.Math;
        open Microsoft.Quantum.Diagnostics;

        function GcdExample() : Unit {                       ❶
            let a = 2 * 3 * 113;
            let b = 2 * 3 * 5 * 13;
            let gcd = GreatestCommonDivisorI(a, b);          ❷
            Message($"The GCD of {a} and {b} is {gcd}.");

            EqualityFactI(gcd, 6, "Got the wrong GCD.");     ❸
        }
Out[1]: - GcdExample
In [2]: %simulate GcdExample                                 ❹
The GCD of 678 and 390 is 6.
Out[2]: ()
```

❶ 这个函数是一个简单的测试案例，用来查看 GCD 的工作原理。

❷ 要计算 GCD，我们调用之前打开的 Microsoft.Quantum.Math 命名空间中的 GreatestCommonDivisorI。 

❸ 使用 EqualityFactI 函数来确认我们得到的答案符合预期（2 × 3 = 6）

❹ 如同往常，我们可以使用 %simulate 在模拟器上运行函数或操作。在这里，我们得到空输出 ()，因为 GcdExample 返回的是类型为 Unit 的输出。

Q# 中的输入类型和命名约定

注意 `GreatestCommonDivisorI` 名称末尾的 `I`。这告诉我们 `GreatestCommonDivisorI` 在 `Int` 类型的输入上工作。当实际使用 Shor 算法时，*N* 将比我们能够放入普通 `Int` 值的数值大得多，因此 Q# 还提供了一个名为 `BigInt` 的其他类型来帮助。

要处理 `BigInt` 输入，Q# 还提供了 `GreatestCommonDivisorL` 函数。为什么是 `L` 而不是 `B`？在这种情况下，`L` 代表“长”，有助于区分以`B`开头的其他类型，例如 `Bool`。

这个约定也适用于 Q# 标准库的其余部分。例如，我们之前使用的等式事实比较了两个整数，因此被称为 `EqualityFactI`。比较两个大整数的对应事实被称为 `EqualityFactL`，而比较两个 `Result` 值的事实被称为 `EqualityFactR`。

练习 12.3：最大公约数

35 和 30 的最大公约数是多少？这能帮助你找到 35 的因子吗？

*提示*：将此视为上一个练习的第 2 步。

将所有内容综合起来，如果我们有了生成器的周期，以下列表展示了我们如何在 Q# 中使用它来编写 `MaybeFactorsFromPeriod`。函数名以“maybe”开头，因为找到的周期可能不会满足了解数的信息所必需的条件。

列表 12.3 operations.qs：从周期计算可能的因子

```
function MaybeFactorsFromPeriod(
    generator : Int, period : Int, number : Int)                   ❶
: (Bool, (Int, Int)) {                                             ❷
    if period % 2 == 0 {                                           ❸

        let halfPower = ExpModI(generator,
            period / 2, number);                                   ❹

        if (halfPower != number - 1) {                             ❺
            let factor = MaxI(                                     ❻
                GreatestCommonDivisorI(halfPower - 1, number),
                GreatestCommonDivisorI(halfPower + 1, number)
            );
            return (true, (factor, number / factor));
        } else {
            return (false, (1, 1));
        }
    } else {
        return (false, (1, 1));
    }
}
```

❶ 要从周期计算可能的因子，我们需要为要分解的数 *N*、周期 *r* 和生成器提供输入。

❷ 如果 *g*^(*r*/2) + 1 或 *g*^(*r*/2) − 1 是 *N* 的倍数，我们就无法找到任何因子，需要再次尝试。布尔输出让调用者知道需要重试。

❸ 如果周期是奇数，我们不能使用 *x*² − 1 = (*x* + 1)(*x* − 1) 的技巧，所以我们首先检查周期是否为偶数。

❹ Microsoft.Quantum.Math.ExpModI 函数返回形式为 *g*^x mod *N* 的模算术指数。我们可以利用这个函数来找到给定 *g*、*r* 和 *N* 的情况下 *g*^(*r*/2) mod *N*。

❺ 检查 *g*^(*r*/2) + 1 是否是 *N* 的倍数，因此我们知道可以安全地继续

❻ 最大公约数告诉我们我们的猜测中是否有一个与 *N* 有公共因子。如果我们的猜测没有公共因子，最大公约数返回 1。这检查了两个猜测，并取了除了 1 以外的任何结果。

现在我们知道了如何将周期转换为潜在的因子，让我们看看 Shor 算法的核心：使用相位估计来估计生成器的周期。为此，我们将使用本书其余部分所学的内容以及一些新的 Q# 操作，在量子计算机上进行算术运算。让我们开始吧！

深入探讨：这里看看欧几里得

之前，我们使用了 Q# 标准库中提供的 `GreatestCommonDivisorI` 函数来计算两个整数的最大公约数。这个函数通过使用欧几里得算法，递归地尝试将一个整数除以另一个整数，直到没有余数为止。

假设我们想要找到两个整数 *a* 和 *b* 的最大公约数。我们通过找到两个额外的整数 *q* 和 *r*（简称“商”和“余数”）来开始欧几里得算法，使得 *a* = *qb* + *r*。使用整数除法指令找到 *q* 和 *r* 是直截了当的，所以在经典计算机上这一步并不太难。在那个点上，如果 *r* = 0，我们就完成了：*b* 是 *a* 和它自己的除数，所以不可能有一个更大的公约数。如果不是，我们知道 *a* 和 *b* 的最大公约数也必须是 *r* 的除数，因此我们可以通过找到 *b* 和 *r* 的最大公约数来递归。最终，这个过程必须结束，因为我们正在寻找的整数的最大公约数会随着我们的进行而越来越小，但永远不会变成负数。

为了使事情更加具体，我们可以通过以下表格来处理列表 12.2 中的示例。

使用欧几里得算法求 678 和 390 的最大公约数

| *a* | *b* | *q* | *r* |
| --- | --- | --- | --- |
| 678 | 390 | 1 | 288 |
| 390 | 288 | 1 | 102 |
| 288 | 102 | 2 | 84 |
| 102 | 84 | 1 | 18 |
| 84 | 18 | 4 | 12 |
| 18 | 12 | 1 | 6 |
| 12 | 6 (答案) | 2 | 0 (完成) |

## 12.4 量子算术

到目前为止，我们已经看到了 Q#标准库的许多不同部分，而本章的重点是算术，因此介绍一些由 Q#的数值库提供的`Microsoft.Quantum.Arithmetic`命名空间中的函数和操作是有意义的。正如你可能猜到的，这个命名空间提供了许多有用的函数、操作和类型，这些都可以简化在量子系统中进行算术运算。特别是，我们可以使用支持像`BigEndian`（最低有效位在左侧）和`LittleEndian`（最低有效位在右侧）这样的多量子位寄存器编码的添加和乘法等操作的实现。让我们看看使用 Q#数值库添加两个整数的示例代码。

注意：在 samples 仓库中的 Q#笔记本（[`github.com/crazy4pi314/learn-qc-with-python-and-qsharp`](https://github.com/crazy4pi314/learn-qc-with-python-and-qsharp)）中，所有这些片段都已为你编写出来！

首先，由于数值包默认没有加载，我们需要使用魔法命令`%package`请求 Q#内核加载它。`%package`魔法命令将一个新的包添加到我们的 IQ#会话中，使得该包实现的函数、操作和用户定义的类型在我们的会话中可用。

为了简化操作，我们还可以关闭显示来自诊断输出（如`DumpMachine`）的小振幅，如下一个列表所示。

列表 12.4 在 IQ#中加载包和设置首选项

```
In [1]: %package Microsoft.Quantum.Numerics                        ❶
Adding package Microsoft.Quantum.Numerics: done!
Out[1]: - Microsoft.Quantum.Standard::0.15.2101125897              ❷
        - Microsoft.Quantum.Standard.Visualization::0.15.2101125897
        - Microsoft.Quantum.Numerics::0.15.2101125897
In [2]: %config dump.truncateSmallAmplitudes = "true"              ❸
Out[2]: "true"
```

❶ 使用`%package`加载 Microsoft.Quantum.Numerics 包，该包提供了用于处理由量子位寄存器表示的数字的额外操作和函数。

❷ 运行`%package`后，IQ#会报告我们当前 IQ#会话中可用的包。你的版本号可能会有所不同。

❸ `%config`魔法命令设置我们当前 IQ#会话的各种首选项。例如，我们可以使用`%config`来告诉`DumpRegister`和`DumpMachine`可调用对象省略每个状态向量中具有非常小振幅的部分。这使得在多个量子位上可视化状态变得容易得多，因为打印出每个计算基态可能会很快变得难以控制。

小贴士：当我们从 Jupyter Notebooks 内部使用 Q#时，IQ#内核提供了几个其他魔法命令来帮助我们编写量子程序，除了我们之前看到的`%simulate`、`%package`和`%config`等命令之外。要获取完整列表，请查看[`docs.microsoft.com/qsharp/api/iqsharp-magic`](https://docs.microsoft.com/qsharp/api/iqsharp-magic)上的文档。

### 12.4.1 使用量子位进行加法

现在，让我们编写一个示例，演示在量子比特寄存器编码整数时如何将两个整数相加。列表 12.5 使用`AddI`操作将两个量子寄存器的内容相加。此列表使用 Q#标准库提供的`LittleEndian` UDT 来标记每个量子比特寄存器都应解释为使用小端编码（也称为*最低有效顺序*）的整数。也就是说，当将`LittleEndian`寄存器解释为整数时，将最低量子比特索引视为最低有效位。例如，为了表示整数 6 作为小端表示法中的三量子比特量子态，我们写|011〉，因为 6 = 0 × 2⁰ + 1 × 2¹ + 1 × 2² = 2 + 4。

列表 12.5 使用数值库将量子比特编码的整数相加

```
In [3]: open Microsoft.Quantum.Arithmetic;
        open Microsoft.Quantum.Diagnostics;
        open Microsoft.Quantum.Math;

        operation AddCustom(num1 : Int, num2 : Int) : Int {
            let bitSize = BitSizeI(MaxI((num1, num2))) + 1;   ❶
            use reg1 = Qubit[bitSize];
            use reg2 = Qubit[bitSize];
            let qubits1 = LittleEndian(reg1);                 ❷
            let qubits2 = LittleEndian(reg2);                 ❷

            ApplyXorInPlace(num1, qubits1);                   ❸
            ApplyXorInPlace(num2, qubits2);

            Message("Before addition:");
            DumpRegister((), reg2);

            AddI(qubits1, qubits2);                           ❹

            Message("After addition:");
            DumpRegister((), reg2);

            ResetAll(reg1);                                   ❺
            return MeasureInteger(qubits2);
        }
Out[3]: - AddCustom
```

❶ 我们的数据寄存器必须足够大，以便能够存储两个整数可能的最大和。最多，我们需要的位数比表示最大输入所需的位数多一位。

❷ 表示我们希望将 reg1 和 reg2 解释为整数，使用小端编码表示

❸ 将整数的 LittleEndian 表示准备到量子比特寄存器中，因为*x* ⊕ 0 = *x*，无论*x*是 0 还是 1

❹ 使用从数值包加载的操作 AddI，我们可以将两个输入寄存器 qubits1 和 qubits2 表示的整数相加

❺ 重置第一个寄存器，以便可以释放它，然后测量寄存器以获得结果

我们可以在图 12.4 中看到运行此代码片段的输出。

![图片](img/12-4.png)

图 12.4 使用数值库在量子比特寄存器中编码的整数相加的输出

### 12.4.2 使用叠加态的量子比特进行乘法

我们已经看到了如何在 Q#中进行一些基本的模运算，但像我们的大多数量子算法一样，除非我们使用独特的量子属性/操作，否则我们只是进行了一次非常、非常昂贵的计算。在本节中，我们将利用我们可以有量子比特在数字的*叠加态*中的事实来帮助我们获得使 Shor 算法工作所需的优势。幸运的是，`AddI`和许多其他类似的算术操作可以在叠加态中工作：这是我们将在本章下一部分使用相位估计进行这些算术操作时需要使用的属性。在跳到那之前，玩一玩在叠加态中加法或乘法整数的含义可能会有所帮助。

在这里，我们看到如何通过使用`MultiplyByModularInteger`作为示例来应用我们关于叠加在算术中的知识。很快，我们将使用相同的操作来构建稍后用于 Shor 分解算法所需的预言机，所以这是一个相当实用的应用。

首先，让我们看看我们可以用来准备一个寄存器以两个整数的叠加态的操作。列表 12.6 展示了如何使用我们在上一节中学到的`ApplyXorInPlace`操作和第九章中的`Controlled`函子来完成这一操作。

正如我们通过其他 `Controlled` 的使用所看到的，当控制寄存器处于全 1 状态（|11⋅⋅⋅1〉）时，受控操作会执行某些操作。列表 12.6 通过使用 `X` 操作将 |0〉 状态映射到 |1〉 状态，而不是使用 `X` 操作来控制零状态。通过将 `X` 的调用放在 `within`/`apply` 块中，我们确保 Q# 在我们应用受控操作后撤销我们的 `X` 调用。

提示 使用 `within`/`apply` 的这种方式实现了与我们在第十一章中使用的 `ControlledOnInt` 函数非常相似的功能，这也是该函数在 Q# 标准库中实现的方式。

列表 12.6 准备一个整数叠加的寄存器

```
open Microsoft.Quantum.Arithmetic;
open Microsoft.Quantum.Diagnostics;
open Microsoft.Quantum.Math;

operation PrepareSuperpositionOfTwoInts(                    ❶
    intPair : (Int, Int),
    register : LittleEndian,
) : Unit is Adj + Ctl {
    use ctrl = Qubit();
    H(ctrl);                                                ❷

    within {
        X(ctrl);                                            ❸
    } apply {
        Controlled ApplyXorInPlace(                         ❹
            [ctrl],
            (Fst(intPair), register)
        );
    }
    Controlled ApplyXorInPlace(                             ❺
        [ctrl],
        (Snd(intPair), register)
    );
    (ControlledOnInt(Snd(intPair), Y))(register!, ctrl);    ❻
}
```

❶ 接收一个寄存器和一对整数，并以 LittleEndian 编码准备该寄存器，使其处于这些整数的叠加态

❷ 准备我们的控制量子比特处于 |+〉 = (|0〉 + |1〉) / √2 状态，以便当我们随后对该量子比特进行控制操作时，它们也处于叠加态

❸ 如前所述，在 within/apply 块中使用 X 允许我们控制 |0〉 状态而不是 |1〉 状态。

❹ 为控制寄存器添加一个新的输入（参见第九章）。另一个输入是一个元组，包含原始参数：我们想要准备为状态的整数，以及我们想要在该寄存器上准备该状态的寄存器。

❺ 对 intPair 中的第二个整数执行相同操作，并将其编码在寄存器中，作为受控于 ctrl 量子比特的状态

❻ 通过使用 Y 操作旋转，并在我们的控制量子比特处于 |1〉 状态时进行控制，向我们的叠加态的两个分支之一添加一些相位

提示 在这种情况下不需要 `Y` 操作，但它有助于我们了解受控 `Y` 操作施加的相位如何传播到后续步骤。

一旦我们有一个表示两个整数叠加的量子寄存器，我们就可以在该叠加上应用其他算术操作。在下面的列表中，例如，我们使用 `DumpMachine` 可调用函数来查看当使用 Q# 标准库提供的 `MultiplyByModularInteger` 操作时，我们的寄存器状态如何变化。

列表 12.7 使用数值库在叠加中进行乘法

```
operation MultiplyInSuperpositionMod(
    superpositionInts : (Int, Int),
    multiplier : Int,
    modulus : Int
) : Int {
    use target = Qubit[BitSizeI(modulus - 1)];                   ❶
    let register = LittleEndian(target);
    PrepareSuperpositionOfTwoInts(superpositionInts, register);  ❷

    Message("Before multiplication:");
    DumpMachine();

    MultiplyByModularInteger(                                    ❸
        multiplier, modulus, register
    );

    Message("After multiplication:");
    DumpMachine();

    return MeasureInteger(register);                             ❹
}
```

❶ 我们需要做的第一件事是分配一个足够大的寄存器。在这里，由于我们正在进行模乘法，寄存器必须能够持有的最大可能值是模数 - 1。

❷ 使用列表 12.6 中定义的操作来准备我们的目标寄存器，使其处于整数的叠加态

❸ 数值包提供了 MultiplyByModularInteger 函数，它接受一个 LittleEndian 寄存器，并将其乘以经典乘数，模一个给定的模数。

❹ 测量一个寄存器，并返回由该寄存器表示的经典 Int

如果我们在示例笔记本中运行列表 12.6 和 12.7 中的代码，我们会看到图 12.5 所示的输出：在乘法之前，寄存器正确地显示了 2 和 3 的叠加，然后显示乘法之后的 1 和 6 的叠加。我们期望正确的输出是什么？如果我们像平常一样乘法，应该是 6 和 9；但由于我们在模 8 的算术中进行运算，9 是 1。当我们测量该寄存器时，我们有一半的时间得到 6，另一半时间得到 1，因为它们处于相等的叠加状态，正如我们可以从图 12.5 中描述的状态振幅条中看到的那样。

![](img/12-5.png)

图 12.5 乘以 2 和 3 的叠加模 8 的输出

练习 12.4：模乘法

假设你已将寄存器准备在 1 / √2 (|2〉 + |7〉) 状态，每个基态表示一个以小端编码的整数。在用 5 模 9 乘法之后，你的寄存器将处于什么状态？写一个 Q# 程序，使用 `DumpMachine` 来确认你的答案。

练习 12.5：附加题

如果你运行与上一练习相同的程序，但尝试用 3 乘以模 9，你会得到一个错误。为什么？

*提示*：考虑你在第八章中学到的关于经典函数必须满足的条件，以便它能够被量子或然子表示。如果你卡住了，答案将在下面提供，使用 [`rot13.com`](https://rot13.com) 轻微隐藏。

*答案*：Zhygvcylvat ol guerr zbq avar vf abg erirefvoyr. Sbe vafgnapr, obgu bar gvzrf guerr naq sbhe gvzrf guerr zbq avar tvir mreb, rira gubhtu bar naq sbhe nera’g rdhny zbq avar. Fvapr pynffvpny shapgvbaf unir gb or erirefvoyr va beqre gb or ercerfragrq ol dhnaghz bcrengvbaf, gur `ZhygvcylOlZbqhyneVagrtre` envfrf na reebe va guvf pnfr.

注意：注意我们在这里做了什么：我们使用量子程序乘以由量子寄存器表示的整数和经典整数。计算完全在量子设备上完成，不使用任何测量；这意味着当我们的寄存器以叠加状态开始时，*乘法也在叠加中进行*。

### 12.4.3 Shor 算法中的模乘法

现在我们已经看到了一些数值库，让我们回到分解场景。算法 12.1 中我们需要进行一些模运算并利用数值库的主要地方是步骤 3 和 4（下面重复）。我们可以实现三个操作来简化 Shor 算法中这些步骤的实现，并帮助我们分解整数。

我们可以从本章示例代码中查看的第一个操作实现了算法 12.1 的步骤 3，即 `EstimateFrequency` 操作（列表 12.8）。

*算法 12.1，步骤 3 和 4（Shor 算法分解整数的伪代码）*

1.  使用迭代相位估计来找到经典函数 *f*(*x*) = *a^x* mod *N* 的 *频率*。频率告诉我们当 *x* 增加时，*f* 多快会回到相同的值。

1.  使用一个名为**连分数展开**的经典算法将前一步骤中的频率转换为周期（*r*）。周期*r*应该具有这样的性质：对于所有输入*x*，*f*(x) = *f*(x + *r*)。

提示：此操作使用 Q#标准库中提供的相位估计操作，我们在第十章中已经看到过。如果您需要复习，请回到第九章了解相位估计的概述，或回到第十章了解如何使用标准库运行相位估计。

列表 12.8 operations.qs：使用相位估计学习生成器的频率

```
operation EstimateFrequency(
    inputOracle : ((Int, Qubit[]) => Unit is Adj+Ctl),
    nBitsPrecision : Int,
    bitSize : Int)
: Int {
    use register = Qubit[bitSize];                                ❶

    let registerLE = LittleEndian(register);                      ❷
    ApplyXorInPlace(1, registerLE);                               ❸

    let phase = RobustPhaseEstimation(                            ❹
        nBitsPrecision,
        DiscreteOracle(inputOracle),                              ❺
        registerLE!
    );
    ResetAll(register);                                           ❻

    return Round(                                                 ❼
        (phase * IntAsDouble(2 ^ nBitsPrecision)) / (2.0 * PI())
    );
}
```

❶ 由于这是使用量子比特的主要步骤，我们需要分配一个足够大的寄存器来表示模数。

❷ 新分配的寄存器必须指定如何编码它将要表示的整数，因此我们可以使用 LittleEndian UDT 来包装我们新分配的寄存器。

❸ 接收一个整数，并将其与第二个参数提供的寄存器中存储的整数进行异或运算。由于 registerLE 从 0 开始，这会将寄存器准备为 1。

❹ 使用 RobustPhaseEstimation（见第十章）学习 inputOracle 的相位，并传递一个量子寄存器和我们想要估计的相位精度的位数。

❺ 将 inputOracle 包装在 DiscreteOracle UDT 中，使 RobustPhaseEstimation 清楚地知道我们希望 inputOracle 被解释为或门。

❻ 一旦完成相位估计，就重置寄存器中的所有量子比特。

❼ 我们估计的相位就是相位本身。此方程将其转换为频率：（相位 * 2^(nBitsPrecision) − 1) / *π*。

现在我们已经掌握了`EstimateFrequency`的框架，我们可以看看实现此算法所需的或门的操作。`ApplyPeriodFindingOracle`操作正是这样：一个结构类似于函数*f*(power) = generator^(power) mod modulus 的或门的操作。下一个列表显示了`ApplyPeriodFindingOracle`的实现。

列表 12.9 operations.qs：实现函数*f*的或门

```
operation ApplyPeriodFindingOracle(
    generator : Int, modulus : Int, power : Int, target : Qubit[])
: Unit is Adj + Ctl {
    Fact(                                              ❶
        IsCoprimeI(generator, modulus),
        "The generator and modulus must be co-prime."
    );
    MultiplyByModularInteger(                          ❷
        ExpModI(generator, power, modulus),            ❸
        modulus,
        LittleEndian(target)                           ❹
    );
}
```

❶ 对提供的生成器和模数进行一些输入检查，确保它们互质。

❷ 与列表 12.7 中的相同。这里，它帮助这个或门将目标寄存器中表示的整数乘以*f*(power) = generator^(power) mod modulus。

❸ Microsoft.Quantum.Math 还提供了 ExpModI 函数，它允许我们轻松计算*f*(power) = generator^(power) mod modulus。

❹ LittleEndian 告诉我们，ApplyPeriodFindingOracle 函数所接受的量子比特寄存器是以小端编码方式解释为整数的。

前两个操作构成了算法 12.1 的第 3 步的基础。现在我们需要一个操作来处理第 4 步，即将生成器的估计频率转换为周期。以下列表中的 `EstimatePeriod` 操作正是这样做的：给定一个 `generator` 和一个 `modulus`，它重复使用 `EstimateFrequency` 估计频率，并使用连分数算法确保估计的频率产生一个有效的周期。

列表 12.10 operations.qs：从频率估计周期

```
operation EstimatePeriod(generator : Int, modulus : Int) : Int {
    Fact(                                                             ❶
        IsCoprimeI(generator, modulus),                               ❷
        "`generator` and `modulus` must be co-prime"
    );

    let bitSize = BitSizeI(modulus);                                  ❸
    let nBitsPrecision = 2 * bitSize + 1;                             ❹
    mutable result = 1;                                               ❺
    mutable frequencyEstimate = 0;

    repeat {                                                          ❻
        set frequencyEstimate =
            EstimateFrequency(                                        ❼
                ApplyPeriodFindingOracle(                             ❽
                    generator, modulus, _, _
                ),
                nBitsPrecision, bitSize
            );

        if frequencyEstimate != 0 {                                   ❾
            set result =
                PeriodFromFrequency(                                  ❿
                    frequencyEstimate, nBitsPrecision,
                    modulus, result
                );
        } else {
            Message("The estimated frequency was 0, trying again.");
        }
    }
    until ExpModI(generator, result, modulus) == 1                    ⓫
    fixup {
        Message(                                                      ⓬
            "The estimated period from continued fractions failed, " +
            "trying again."
        );
    }
    return result;
}
```

❶ 对提供的生成器和模数是否互质进行一些输入检查。

❷ Microsoft.Quantum.Math 命名空间中的 IsCoprimeI 函数简化了检查生成器和模数是否互质的操作。

❸ 一个量子比特寄存器需要存储的最大整数是模数，因此我们使用 BitSizeI 来帮助计算位数，使得模数 ≤ 2^({# of bits})。

❹ 要使用浮点数来表示 *k*/*r*（其中 *r* 是周期，*k* 是另一个整数），我们需要足够的精度位来近似 *k*/*r*：即比表示 *k* 和 *r* 所需的位数多一位。

❺ 结果可变变量跟踪我们在重复“repeat”块时的当前最佳周期猜测。

❻ 重复频率估计步骤，直到我们有足够的周期估计值可以继续前进。

⓬ 调用我们之前查看的 EstimateFrequency 操作，并传递适当的参数。

❽ 部分应用 ApplyPeriodFindingOracle 以确保 EstimateFrequency 可以将其应用于正确的幂和寄存器值

❾ 如果频率估计值为 0，则需要再次尝试，因为那不是一个合理的周期（1/0）。如果我们得到 0，那么“repeat”块将再次运行，因为在这种情况下“until”条件不满足。

❿ 捕获算法 12.1 的第 4 步，该步骤使用 Q# 标准库中的连分数算法从频率计算周期。

⓫ 重复频率估计和周期计算，直到我们得到一个周期，使得生成器结果模模数等于 1。

⓬ 如果“until”条件未满足，则运行修复块，它只是发出一条消息，表示它将再次尝试。

通过这个最后的操作，我们拥有了完全实现 Shor 算法所需的所有代码！在下一节中，我们将把它们全部放在一起，并探讨这个整数分解算法的含义。

## 12.5 将一切整合

我们现在已经学习和实践了编写和运行 Shor 算法所需的所有技能。Shor 算法的量子部分相当熟悉，这得益于我们在第九章和第十章中关于相位估计的学习；并且我们解决了将分解数字和寻找生成器周期联系起来的经典代数问题。这并非易事——你应该为自己的量子之旅走到这一步而感到自豪！

连分数收敛

你可能已经注意到了 Shor 算法中发生的一个其他经典数学问题，我们还没有涉及。特别是，在继续之前，我们在相位估计的输出上调用`PeriodFromFrequency`函数：

```
function PeriodFromFrequency(
    frequencyEstimate : Int, nBitsPrecision : Int,
    modulus : Int, result : Int) 
: Int {
    let continuedFraction = ContinuedFractionConvergentI(
        Fraction(frequencyEstimate, 2^nBitsPrecision), modulus
    );
    let denominator = AbsI(Snd(continuedFraction!));
    return (denominator * result) / GreatestCommonDivisorI(
        result, denominator
    );
}
```

这是因为相位估计并没有告诉我们我们确切需要什么。它不是告诉我们我们的函数围绕时钟旋转需要多长时间（函数的周期），而是告诉我们我们的函数围绕这个时钟旋转有多快：更像是频率。不幸的是，我们不能像取频率的倒数来回到我们的周期一样做，因为我们正在寻找一个整数的周期。因此，如果我们得到频率估计为*f*，我们需要在*f*/2*n*附近搜索最接近的分数形式*N*/*r*来找到我们的周期*r*。

这是一个完全经典的算术问题，幸运的是，它已经通过一种称为**连分数收敛**的技术得到了很好的解决。这个解决方案通过`ContinuedFractionConvergentI`函数在 Q#标准库中提供，使得从相位估计得到的估计值到关于函数周期的某些信息变得容易转换。

让我们花点时间回顾一下我们在本章开头看到的`FactorSemiprimeInteger`操作，考虑到我们现在所学的知识。如果你需要复习，请查看图 12.6。

![图片](img/12-6.png)

图 12.6 将 Shor 算法表示为流程图。为了分解整数*N*，Shor 算法使用相位估计和量子计算机来找到函数的周期，该函数使用模运算 mod*N*对另一个整数*a*的幂进行运算。经过一些经典的后处理，该周期可以用来找到*N*的因子。

列表 12.11 operations.qs：使用 Shor 算法分解半素数整数

```
operation FactorSemiprimeInteger(number : Int) : (Int, Int) {
    if number % 2 == 0 {                                           ❶
        Message("An even number has been given; 2 is a factor.");
        return (number / 2, 2);
    }
    mutable factors = (1, 1);                                      ❷
    mutable foundFactors = false;                                  ❸

    repeat {
        let generator = DrawRandomInt(
                3, number - 2);                                    ❹

        if IsCoprimeI(generator, number) {                         ❺
            Message($"Estimating period of {generator}...");
            let period = EstimatePeriod(
                generator, number);                                ❻
            set (foundFactors, factors) =
                MaybeFactorsFromPeriod(                            ❼
                    generator, period, number
                );
        } else {
            let gcd = GreatestCommonDivisorI(
                number, generator);                                ❽
            Message(
                $"We have guessed a divisor of {number} to be " +
                $"{gcd} by accident. Nothing left to do."
            );
            set foundFactors = true;
            set factors = (gcd, number / gcd);
        }
    }
    until foundFactors                                             ❾
    fixup {                                                        ❿
         Message(
            "The estimated period did not yield a valid factor, " +
            "trying again."
        );
    }
    return factors;                                                ⓫
}
```

❶ 检查要分解的整数是否为偶数。如果是，那么 2 是一个因子，我们可以提前停止。

❷ 使用可变变量`factors`来跟踪我们在算法步骤中找到的“number”的因子。

❸ 使用可变标志`foundFactors`来跟踪我们在算法步骤中是否找到“number”的因子。

❹ 实现算法 12.1 中的步骤 1，使用`DrawRandomInt`在 1 到“number”-1 的范围内选择一个随机整数作为我们的生成器。

❺ 算法 12.1 中的步骤 2，其中我们验证生成器是否与我们要分解的整数互质；如果不是，则“else”子句处理返回两个之间的公共因子。

❻ 覆盖算法 12.1 中的步骤 3 和 4。它返回一个通过从 EstimatePeriod 内部的频率估计中计算出的连分数得到的周期。

❼ 使用代数将估计的周期转换为可能是因子的整数。有时它可能失败，因此它还返回一个 Bool 值，指示是否成功。

❽ 处理这种情况：我们在一开始猜测的生成器与我们要分解的数有一个公共因子。

❾ 添加重复前面块的持续时间条件。这里我们希望继续寻找，直到找到我们想要的因子。

❿ 在重复主循环之前告诉程序要做什么。这里它让我们知道我们的 Q#程序将再次尝试。

⓫ 返回输入整数的因子元组

如果我们在 IQ#笔记本中运行此操作以分解 21，它看起来是这样的。

列表 12.12 运行`FactorSemiprimeInteger`的输出

```
In [1]: open IntegerFactorization;        ❶

        operation Factor21() : (Int, Int) {
            return FactorSemiprimeInteger(21);
        }

Out[1]: - Factor21

In [2]: %simulate Factor21
        We have guessed a divisor of 21 to be 3 by accident. Nothing left to do.
Out[2]: (3, 7)

In [3]: %simulate Factor21
        Estimating period of 19...
        The estimated period from continued fractions failed, trying again.
Out[3]: (7, 3)

In [4]: %simulate Factor21
        Estimating period of 17...
        The estimated period did not yield a valid factor, trying again.
        We have guessed a divisor of 21 to be 3 by accident. Nothing left to do.
Out[4]: (3, 7)
```

❶ 要在笔记本中调用`FactorSemiprimeInteger`操作，编写一个新的操作来提供输入 21 是有帮助的。

每次我们的代码都正确地返回了 21 的质因子：3 和 7。操作运行了三次，以展示我们可能得到的一些不同结果。在`In [2]`中，当我们尝试猜测一个生成器时，我们的`DrawRandomInt`调用最终返回了一个与 21 不互质的整数。因此，我们能够使用`GreatestCommonDivisorI`找到分解。在`In [3]`中，我们的`DrawRandomInt`选择了一个生成器 19，然后必须运行两次频率估计以确保连续分数算法成功。在最后的运行中，`In [4]`，周期查找任务完成了一轮，但没有产生正确的因子；当它尝试选择一个新的生成器时，意外地猜测了一个因子。

注意：鉴于在模拟器或小型硬件设备上运行的局限性，我们将在选择生成器时经常猜测正确的因子。我们也会在小整数上更频繁地运气不佳，猜测像 1 这样的平凡因子。随着我们试图分解的数字的增加，这些边缘情况发生的频率会降低。

使用笔记本电脑、台式机或云中的模拟器，我们可能无法使用 Shor 算法分解任何特别大的数字。例如，在经典计算机上模拟 Shor 算法来分解 30 位数字将非常具有挑战性，但在 1992 年，40 位数字已经被认为在抵御经典分解算法方面严重不足。这可能会让人觉得 Shor 算法毫无用处，但它真正告诉我们的是，使用经典计算机模拟大型量子程序很难；我们在第四章和第五章中看到了为什么是这样的情况。

事实上，由于相同的算法适用于更大的数字（例如，使用 4096 位密钥来保护个人数据并不过度，例如），这些数字通常用于在线保护数据，理解 Shor 算法和其他类似量子算法的工作原理可以帮助我们欣赏现代加密应用中涉及的假设以及我们未来还需要什么。

隐私的下一步是什么？

考虑到我们对 Shor 算法的了解，可能会觉得保护我们健康记录到聊天记录的密码学似乎已经注定要失败。幸运的是，既有量子技术（如我们在第三章中了解到的量子密钥分发）和旨在抵抗如 Shor 算法等算法的新经典技术。后者被称为*后量子密码学*，是当前许多研究探索的主题。

事实上，Q#可以通过使理解需要多少量子计算机来攻击特定的密码系统变得更加容易，在密码学研究领域发挥重要作用。例如，谷歌的研究人员最近使用 Q#和 Python 改进了 Shor 算法中模乘步骤的成本，这帮助他们估计，使用当前的量子算法攻击合理的 RSA 实例需要 2000 万个量子位。同样，[`github.com/Microsoft/grover-blocks`](https://github.com/Microsoft/grover-blocks)是使用 Q#理解 Grover 算法（第十一章）如何影响对称密钥算法（如 AES）的一个很好的例子。

在这两种情况下，Q#是理解攻击者需要多少量子计算能力来破坏当前密码系统的宝贵工具。结合对量子算法和硬件将继续以多快速度改进的假设，对攻击者能够购买的量子计算能力的假设，以及对 RSA 等算法需要保持安全多长时间以保证我们隐私的要求，使用 Q#开发的理解可以帮助我们认识到当前密码系统需要多快被替换。像信息安全中的任何事物一样，保证隐私不受量子攻击者侵犯是一个非常复杂的话题，更不用说没有简单答案了。幸运的是，像 Q#和量子开发工具包这样的工具有助于使问题变得更容易处理。

^a Craig Gidney, “Asymptotically Efficient Quantum Karatsuba Multiplication” (2018), [`arxiv.org/abs/1904.07356`](https://arxiv.org/abs/1904.07356).

^b Craig Gidney 和 Martin Ekerå, “How to Factor 2048-bit RSA Integers in 8 Hours Using 20 Million Noisy Qubits (2019), [`arxiv.org/abs/1905.09749`](https://arxiv.org/abs/1905.09749).

## 摘要

+   现代密码学通过隐藏数学难题来保护秘密，这些难题对经典计算机来说很难解决，例如分解数字。大型量子计算机可以用来分解数字，这改变了我们对密码学的看法。

+   模算术推广了时钟指针的运动方式：例如，在 27 小时制的时钟面上，25 + 5 等于 3。

+   恰好有两个质因数的整数被称为*半素数*，可以通过使用量子计算机解决模算术问题和相位估计来分解。

+   Q#数值库为在量子计算机上处理模整数提供了有用的函数和操作。

+   Shor 算法结合了在量子计算机上进行的经典预处理和后处理，以及相位估计，以快速使用模运算分解整数。

## 总结

在我们告别之前，回顾一下我们在本书中学到的各种技能是如何在这一章中汇聚起来，帮助我们理解量子计算机在现实世界中的应用是非常有帮助的。在第一部分，我们学习了如何描述和模拟量子计算机的基础知识，以及使量子计算独特的量子效应。在第三章，我们学习了如何使用单个量子比特和叠加来通过量子密钥分发安全地共享加密密钥。在第 4 至 6 章，我们通过纠缠多个量子比特来玩游戏并在量子设备周围移动数据。我们甚至使用 Python 构建了自己的量子模拟器来实施这些游戏并了解帮助我们描述量子效应的数学。

在掌握了所有这些基础知识之后，在第二部分，我们开始编写量子算法来帮助卡美洛的船员玩游戏。在第七章，我们学习了 Q#，这是一种专门设计用来轻松编写量子计算机程序的编程语言。在第八章，我们实现了 Deutsch–Jozsa 算法来选择新的国王，但在这个过程中，我们也学习了或然以及它们如何帮助我们评估量子程序中的经典函数。在第九章，我们还开发了我们的相位估计程序，在那里我们学习了如何操纵相位并使用相位回弹来检查我们的量子程序中的操作。

拥有新的量子开发技术工具箱，我们解决了量子计算中最激动人心的应用之一。在第十章，我们学习了哈密顿量模拟以及我们如何可以使用量子计算机中的量子系统来模拟各种化学物质中的能级。在第十一章，我们实现了 Grover 算法，通过振幅放大在非结构化数据中搜索信息。在这一章中，我们使用了从 Q#诊断函数和操作到相位估计的一切，以及从`within`/ `apply`块到经典函数的或然表示，在量子计算机上分解数字。利用本书中其他部分学到的知识，Shor 算法的难点主要在于连接分解数字问题到周期查找问题的**经典**部分。

尽管这本书并没有涵盖量子计算的所有内容——毕竟，自 1985 年以来已经发生了许多事情！——但你所学到的知识为你提供了继续学习、探索和推动量子计算前进所需的一切。使用 Python 和 Q#共同，你拥有了参与计算领域最激动人心的进步的工具，帮助你同行和同事与你一起学习，并建立一个能够将量子计算用于良好目的的社区。去享受乐趣吧！

接下来是什么？

虽然关于量子计算总有更多东西要学习，但你现在已经有了一切，可以开始使用 Python 和 Q#共同开发量子应用。如果你对学习和在量子计算方面做更多的事情感兴趣，以下是一些资源，可以帮助你迈出下一步：

+   *Q# 社区*（qsharp.community）—围绕 Q#量子编程的开源社区，包括博客、代码仓库和在线聚会

+   *微软量子文档*（[`docs.microsoft.com/azure/quantum/`](https://docs.microsoft.com/azure/quantum/)）—与量子开发套件相关的所有内容的完整参考文档

+   *arXiv*（arxiv.org）—科学论文和手稿的在线存储库，包括大量关于量子计算的研究

+   *《单元基金》*（unitary.fund）—一个非营利组织，为开源量子软件提供补助金和财务支持，以及我们可承担的开源项目的精美建议

+   *量子开源基金会*（[www.qosf.org](http://www.qosf.org)）—开发开源量子软件的基金会，包括当前项目列表和进一步学习的资源

+   *量子计算伦理*（qcethics.org）—量子计算伦理的资源

+   *Q-Turn*（q-turn.org）—包容性的量子计算会议系列

+   *《量子算法动物园》*（quantumalgorithmzoo.org）—已知量子算法列表，包括每个算法的论文链接

+   *《量子计算：轻松入门》*（Jack D. Hidary, Springer, 2019）—关于我们在本书中学到的量子算法背后的数学的更多细节

许多大学和学院也提供了一些课程或研究项目，这些项目可能在你继续探索量子计算时对你感兴趣。无论你决定如何继续，我们都希望你能享受乐趣，并努力使量子计算社区变得更加美好！
