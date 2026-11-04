# Lecture 5 选择题 · 量子态、算符与测量

> 共 30 题：概念辨析 14 题、计算 9 题、框架应用 7 题。覆盖 Hilbert 空间与态矢量、左右矢与内积、基与展开、外积与算符、位置与动量表象、幺正算符、平移算符与动量、厄米算符与可观测量、本征值问题、投影算符、测量公设、二维态空间与 Pauli 矩阵、任意方向自旋、序列 SG 实验、三块偏振片。每题附答案与解析。

## 第 01 题 · 概念

关于 Hilbert 空间中的态矢量，下列说法正确的是？

A. $|\psi\rangle$ 与 $c|\psi\rangle$（$c\ne0$）代表同一个纯态；归一化后，相差整体相位 $e^{i\gamma}$ 的两个态不可区分
B. $|\psi\rangle$ 与 $2|\psi\rangle$ 代表两个不同能量本征值的态
C. 整体相位是可观测的物理量
D. 态矢量的长度可以任意取值，不影响任何计算

> **答案**：A
>
> **解析**：$|\psi\rangle$ 与 $c|\psi\rangle$ 是"同一个箭头"，只有方向（相对相位、各分量之比）承载物理信息——整体相位无物理意义。归一化后长度固定为 1。这是"为什么只有相对相位重要"的出发点。

## 第 02 题 · 计算

左矢是右矢的对偶。若 $c$ 为复数，则 $(c|\alpha\rangle)^\dagger$ 等于？

A. $c\langle\alpha|$
B. $c^*\langle\alpha|$
C. $|c|\,\langle\alpha|$
D. $-c^*\langle\alpha|$

> **答案**：B
>
> **解析**：左矢构造是**反线性**的：系数取复共轭，保证 $\langle\alpha|\alpha\rangle$ 为实数。$c|\alpha\rangle$ 对应 $c^*\langle\alpha|$——漏掉共轭是最高频错误。右矢是列矢量，左矢是共轭转置（行矢量），内积是行乘列。

## 第 03 题 · 概念

内积的共轭对称性指的是？

A. $\langle\alpha|\beta\rangle=\langle\alpha|\beta\rangle^*$
B. $\langle\alpha|\beta\rangle=-\langle\beta|\alpha\rangle$
C. $\langle\alpha|\beta\rangle=\langle\beta|\alpha\rangle^*$，由此 $\langle\alpha|\alpha\rangle$ 为实数且非负
D. $\langle\alpha|\beta\rangle=\langle\beta|\alpha\rangle$

> **答案**：C
>
> **解析**：共轭对称 $\langle\alpha|\beta\rangle=\langle\beta|\alpha\rangle^*$ 是复数版"点积对称"；它保证 $\langle\alpha|\alpha\rangle=\langle\alpha|\alpha\rangle^*$，即模方为实数（且 $\ge0$），概率诠释才有意义。注意内积对右矢线性、对左矢**反**线性。

## 第 04 题 · 概念

态 $|\psi\rangle=\sum_n c_n|n\rangle$ 在正交归一基 $\{|n\rangle\}$ 下的展开系数与物理意义是？

A. $c_m=\langle m|\psi\rangle$；归一化条件 $\sum_n|c_n|^2=1$ 表明 $|c_n|^2$ 是测得第 $n$ 个结果的概率
B. $c_m=\langle\psi|m\rangle$
C. $c_m=|\langle m|\psi\rangle|$
D. $|c_n|$ 是概率，$|c_n|^2$ 是概率密度

> **答案**：A
>
> **解析**：用 $\langle m|$ 左乘展开式即得 $c_m=\langle m|\psi\rangle$（注意系数在 $\langle m|\psi\rangle$，不是 $\langle\psi|m\rangle$——两者互为复共轭）。$|c_n|^2$ 是 Born 统计诠释的矢量版；基的来源是厄米算符的本征矢（能量本征态、自旋本征态等）。

## 第 05 题 · 概念

外积 $|\alpha\rangle\langle\beta|$ 是一个什么数学对象？

A. 一个复数
B. 一个线性算符：作用在 $|\gamma\rangle$ 上得到 $|\alpha\rangle\langle\beta|\gamma\rangle$——先投影到 $\beta$ 取出分量，再放到 $\alpha$ 方向上
C. 一个右矢
D. 一个归一化常数

> **答案**：B
>
> **解析**：右矢 × 左矢 = 算符（列 × 行 = 矩阵），左矢 × 右矢 = 复数（行 × 列 = 内积）——方向不要搞反。Dirac 记号精髓是结合律：$(|\alpha\rangle\langle\beta|)|\gamma\rangle=|\alpha\rangle(\langle\beta|\gamma\rangle)$。

## 第 06 题 · 辨析

两个算符乘积的厄米共轭满足？

A. $(AB)^\dagger=A^\dagger B^\dagger$
B. $(AB)^\dagger=-B^\dagger A^\dagger$
C. $(AB)^\dagger=(A^\dagger B^\dagger)^{-1}$
D. $(AB)^\dagger=B^\dagger A^\dagger$——顺序必须反转

> **答案**：D
>
> **解析**：$(AB)^\dagger=B^\dagger A^\dagger$，忘记反序是最常见扣分点。分量式为 $(A^\dagger)_{mn}=A_{nm}^*$。推论：$(\hat A|\alpha\rangle)$ 对应的左矢是 $\langle\alpha|\hat A^\dagger$。

## 第 07 题 · 概念

为什么可观测量必须对应厄米算符？

A. 厄米算符的矩阵是实数矩阵
B. 厄米算符都是对角矩阵
C. 测量结果必须是实数；"任何态下平均值都是实数"当且仅当算符厄米——厄米性保证本征值（可能的测量读数）为实数
D. 厄米算符作用在波函数上不改写波函数

> **答案**：C
>
> **解析**：逻辑链：测量结果 ∈ ℝ → 平均值 $\langle\psi|\hat A|\psi\rangle$ 对一切态为实 → $\hat A^\dagger=\hat A$ → 本征值为实数。$\hat x$、$\hat p$、$\hat H$ 都是厄米算符；$\dfrac{d}{dx}$ 不是（对照记忆：$\hat p=-i\hbar\dfrac{d}{dx}$ 是）。

## 第 08 题 · 辨析

基的选取与物理结果的关系是？

A. 基的选法是唯一的，否则物理结果不唯一
B. 基的选法不唯一（简并子空间内可任意换正交基），但物理结果（如 $P_a|\psi\rangle$、概率）与选法无关
C. 只有能量本征态才能当基
D. 基必须由位置本征态构成

> **答案**：B
>
> **解析**：有简并时，简并子空间内的正交基可以任意旋转，但子空间本身唯一——投影 $P_a|\psi\rangle$（对简并本征值 $a$ 的投影）不变。这正是投影算符 $P_a=\sum|a_i\rangle\langle a_i|$ 比单个本征矢更本质的原因。

## 第 09 题 · 概念

位置本征态的"归一化"方式是？

A. $\langle x|x'\rangle=\delta(x-x')$，完备性 $\int|x\rangle\langle x|\,dx=1$——求和换成积分，Kronecker δ 换成 Dirac δ
B. $\langle x|x'\rangle=\delta_{xx'}$
C. $\langle x|x'\rangle=1$
D. 位置本征态可以像束缚态一样归一化为 1

> **答案**：A
>
> **解析**：连续谱的"正交归一"由 δ 函数表述：$\langle x|x'\rangle=\delta(x-x')$。完备性关系中求和换积分。$|x\rangle$ 是"宽度趋于零的波包"的极限，不可归一化——只能是理想化数学工具（见第 10 题）。

## 第 10 题 · 辨析

关于位置本征态 $|x'\rangle$ 与动量本征态 $|p'\rangle$，下列说法正确的是？

A. 它们是归一化的物理态
B. 它们是能量本征态
C. 它们可以用普通常数归一化
D. 它们不可归一化，不是物理态；δ 归一化只是数学工具，真实测量分辨率总是有限的

> **答案**：D
>
> **解析**：$\langle x|x'\rangle=\delta(x-x')$ 在 $x=x'$ 发散，说明 $|x'\rangle$ 不是平方可积的物理态。可归一化波包由连续本征态叠加构成。考题常问"$|x\rangle$ 是物理态吗"——答"不是，是理想化极限"。

## 第 11 题 · 概念

波函数 $\psi(x)$ 在 Dirac 符号下的身份是？

A. 态矢量本身
B. 概率密度
C. 分量 $\psi(x)=\langle x|\psi\rangle$；$\hat x$ 在位置表象中的作用是"乘以 $x$"：$\langle x|\hat x|\psi\rangle=x\psi(x)$
D. 位置算符的本征值

> **答案**：C
>
> **解析**：$\psi(x)=\langle x|\psi\rangle$ 是态矢量投到位置基上的"坐标读数"，逆变换 $|\psi\rangle=\int\psi(x)|x\rangle\,dx$。注意 $\hat x$ 在位置表象中是**乘以 $x$**（不是微分），而 $\hat p$ 才是 $-i\hbar\partial/\partial x$。

## 第 12 题 · 计算

位置基与动量基之间的变换函数（"旋转矩阵"）是？

A. $\langle x|p\rangle=e^{ipx/\hbar}$
B. $\langle x|p\rangle=\dfrac{1}{\sqrt{2\pi\hbar}}e^{ipx/\hbar}$，且 $\langle p|x\rangle=\langle x|p\rangle^*$，指数符号相反
C. $\langle x|p\rangle=\dfrac{1}{\sqrt{2\pi\hbar}}\cos(px/\hbar)$
D. $\langle x|p\rangle=\delta(p-x)$

> **答案**：B
>
> **解析**：插入完备性 $\int|x\rangle\langle x|dx=1$ 得 $\varphi(p)=\int\langle p|x\rangle\psi(x)dx$——傅里叶变换原来就是"换基"。归一化因子 $1/\sqrt{2\pi\hbar}$ 的位置可用 δ 函数归一验证；$\langle x|p\rangle$ 与 $\langle p|x\rangle$ 互为复共轭。

## 第 13 题 · 概念

位置表象与动量表象的波函数互为傅里叶变换，这一事实说明？

A. 傅里叶变换就是"换基"：$\psi(x)$ 与 $\varphi(p)$ 是同一个态矢量在两套连续基下的分量；平均值 $\langle A\rangle=\langle\psi|\hat A|\psi\rangle$ 与表象无关
B. 位置表象比动量表象更基本
C. 两种波函数描述两个不同的粒子
D. 傅里叶变换只是一种计算技巧，没有物理意义

> **答案**：A
>
> **解析**：$\langle x|p\rangle=e^{ipx/\hbar}/\sqrt{2\pi\hbar}$ 是连接两套坐标系的"旋转矩阵"。实空间越局域，动量空间越弥散——不确定关系的另一种说法。计算 $\langle A\rangle$ 时选方便的基即可，结果不依赖选择。

## 第 14 题 · 辨析

关于幺正算符，下列说法正确的是？

A. 幺正算符就是满足 $U^2=1$ 的算符
B. 幺正算符的本征值为任意实数
C. 只有时间演化算符才是幺正的
D. 定义是 $\hat U^\dagger\hat U=\hat U\hat U^\dagger=1$；它保持内积，本征值模为 1（$e^{i\theta}$）；厄米生成元 $\hat A$ 给出幺正算符 $e^{i\hat A}$

> **答案**：D
>
> **解析**：幺正是 $U^\dagger U=1$ 不是 $U^2=1$。$\langle U\alpha|U\beta\rangle=\langle\alpha|\beta\rangle$——长度与夹角不变，概率守恒；换基、平移、时间演化都由幺正算符实现。"生成元厄米 ⇒ 变换幺正"是第 7 讲时间演化（$e^{-iHt/\hbar}$）的预演。

## 第 15 题 · 计算

由无穷小平移 $\hat T(dx)=1-\dfrac{i\hat p\,dx}{\hbar}$ 可以推出？

A. $\hat p=-i\hbar\partial/\partial x$ 是人为规定的
B. $[\hat x,\hat p]=-i\hbar$
C. 动量是空间平移的生成元：位置表象中 $\hat p=-i\hbar\dfrac{\partial}{\partial x}$，且 $[\hat x,\hat p]=i\hbar$；有限平移 $\hat T(a)=e^{-i\hat p a/\hbar}$
D. $[\hat x,\hat T(dx)]=0$

> **答案**：C
>
> **解析**：与泰勒展开 $\psi(x-dx)=\psi(x)-dx\,\partial_x\psi$ 比较，读出 $\hat p=-i\hbar\partial_x$——动量算符形式从平移对称性"推导"出来（诺特定理的量子版雏形）。态右移 $a$ 时坐标读数左移：$\langle x|\hat T(a)|\psi\rangle=\psi(x-a)$，注意符号方向。

## 第 16 题 · 辨析

在动量表象中，位置算符 $\hat x$ 的作用形式是？

A. 乘以 $x$
B. $\hat x=i\hbar\dfrac{\partial}{\partial p}$（与位置表象中 $\hat p=-i\hbar\dfrac{\partial}{\partial x}$ 角色互换；符号因约定而异，须与所用教材一致）
C. $\hat x=-i\hbar\dfrac{\partial}{\partial p}$
D. $\hat x$ 在动量表象中无定义

> **答案**：B
>
> **解析**：动量表象中 $\hat p$ 乘 $p$、$\hat x=i\hbar\partial/\partial p$——位置与动量的"角色互换"是表象对称性的体现。符号与教材约定有关，本讲义采用 $\hat x=i\hbar\partial/\partial p$；用 $\langle x|p\rangle=e^{ipx/\hbar}/\sqrt{2\pi\hbar}$ 验证：$\langle p|\hat x|\psi\rangle=i\hbar\partial_p\varphi(p)$。

## 第 17 题 · 辨析

算符指数函数 $e^{\hat A}$ 由幂级数定义。关于 $e^{\hat A+\hat B}$ 与 $e^{\hat A}e^{\hat B}$，下列说法正确的是？

A. 一般 $e^{\hat A+\hat B}\ne e^{\hat A}e^{\hat B}$，仅当 $[\hat A,\hat B]=0$ 时相等
B. 恒有 $e^{\hat A+\hat B}=e^{\hat A}e^{\hat B}$
C. 恒有 $e^{\hat A+\hat B}=e^{\hat A}+e^{\hat B}$
D. 二者只在 $\hat A=\hat B$ 时相等

> **答案**：A
>
> **解析**：$e^{\hat A}e^{\hat B}=e^{\hat A+\hat B+\frac12[\hat A,\hat B]+\cdots}$（BCH 公式），对易子不为零时多出一串修正项。算符乘法不可交换但满足结合律——对易子衡量"先 A 后 B"与"先 B 后 A"的差别。

## 第 18 题 · 概念

"一个算符在任何态下的平均值都是实数"与厄米性的关系是？

A. 两者无关
B. 平均值实是厄米性的充分条件，但不是必要条件
C. 两者等价："平均值对一切态为实 ⟺ $\hat A^\dagger=\hat A$"——这是"可观测量 ⟺ 厄米算符"的逻辑根据
D. 只有厄米算符的本征值才可能为实数，但平均值实的要求更强

> **答案**：C
>
> **解析**：$\langle\psi|\hat A|\psi\rangle=\langle\psi|\hat A|\psi\rangle^*$ 对一切 $|\psi\rangle$ 成立，极化恒等式可推出 $\langle\phi|\hat A|\psi\rangle=\langle\hat A\phi|\psi\rangle$，即厄米性。反过来厄米性显然保证平均值实。本征值实是"平均值实"在特殊态（本征态）上的体现。

## 第 19 题 · 辨析

关于算符乘积的厄米性，下列说法正确的是？

A. 两个厄米算符之积一定厄米
B. $\hat x\hat p$ 是厄米算符
C. $i[\hat A,\hat B]$ 一般不是厄米算符
D. $\hat x\hat p$ 不厄米（$(\hat x\hat p)^\dagger=\hat p\hat x\ne\hat x\hat p$），对称化组合 $\hat x\hat p+\hat p\hat x$ 厄米；$i[\hat A,\hat B]$（$\hat A,\hat B$ 厄米）总是厄米

> **答案**：D
>
> **解析**：$(AB)^\dagger=B^\dagger A^\dagger=BA$，故两厄米算符之积厄米 ⟺ 二者对易。$i[\hat A,\hat B]$ 取伴随：$(i[\hat A,\hat B])^\dagger=(-i)([\hat A,\hat B])^\dagger=(-i)(-[\hat A,\hat B])=i[\hat A,\hat B]$——$i\to-i$ 与对易子反号的双重翻转是常考小题。

## 第 20 题 · 概念

厄米算符本征值问题的关键性质是？

A. 本征值可以是复数
B. 本征值为实数；属于**不同**本征值的本征矢相互正交；本征矢完备（$\sum_a|a\rangle\langle a|=1$）；简并本征矢间的正交需用 Gram–Schmidt 构造
C. 本征矢自动正交，无需构造
D. 厄米算符的本征矢只有有限个

> **答案**：B
>
> **解析**：正交性证明 $(a-a')\langle a'|a\rangle=0$ 只在 $a\ne a'$ 时成立——简并子空间内的正交性是"人工构造"出来的（基不唯一但子空间唯一）。对照记忆："厄米 ⇒ 本征值实"与"幺正 ⇒ 本征值模 1"。

## 第 21 题 · 概念

投影算符 $P_n=|n\rangle\langle n|$ 满足？

A. $P_n^2=P_n$（幂等）且 $P_n^\dagger=P_n$（厄米）；它没有逆算符——投影丢掉信息故不可逆
B. $P_n^2=0$
C. $P_n^2=2P_n$
D. $P_n$ 是幺正算符

> **答案**：A
>
> **解析**：$P_n^2=|n\rangle\langle n|n\rangle\langle n|=P_n$（用到归一化）。$P_n$ 把 $|\psi\rangle$ 中沿 $|n\rangle$ 的成分抽出来、其余丢弃，丢信息所以不可逆（对照：幺正变换才可逆）。测得 $n$ 的概率 $|\langle n|\psi\rangle|^2=\langle\psi|P_n|\psi\rangle$。

## 第 22 题 · 概念

量子测量公设的"三件套"是？

A. 可能结果、概率、平均值
B. 本征值、波函数、算符
C. 测量 $\hat A$ 的可能结果是本征值；得 $a$ 的概率 $P(a)=\langle\psi|P_a|\psi\rangle$（非简并时 $|\langle a|\psi\rangle|^2$）；测量后态坍缩为 $P_a|\psi\rangle/\sqrt{P(a)}$
D. 初态、末态、跃迁矩阵元

> **答案**：C
>
> **解析**：三件套：可能结果（本征值谱）、概率（投影平均值）、测后态（投影 + 重新归一化）。平均值两种算法一致：$\langle A\rangle=\langle\psi|\hat A|\psi\rangle=\sum_a a\,P(a)$。坍缩是公设的一部分，不是从其他原理推出的。

## 第 23 题 · 辨析

测量后态写为 $P_a|\psi\rangle/\sqrt{P(a)}$，其中除以 $\sqrt{P(a)}$ 的作用是？

A. 使态变为本征态
B. 消除整体相位
C. 这是数学记号，没有物理意义
D. 重新归一化——投影后的 $P_a|\psi\rangle$ 模长是 $\sqrt{P(a)}$ 而不是 1，须除以它才能作为新的态矢量（最常漏的一步）

> **答案**：D
>
> **解析**：$\langle\psi|P_a|\psi\rangle=P(a)$，所以 $P_a|\psi\rangle$ 的模方是 $P(a)$，不是 1。漏掉 $\sqrt{P(a)}$ 会导致后续概率计算出错。非简并时测后态就是 $|a\rangle$（相差一个无物理意义的整体相位）。

## 第 24 题 · 计算

自旋 1/2 的一般态 $|\psi\rangle=a|+\rangle+b|-\rangle$，$a,b$ 为复数。扣除归一化与整体相位后，独立实参数有？

A. 3 个
B. 2 个（对应 Bloch 球上的 $\theta$ 和 $\phi$）
C. 1 个
D. 4 个

> **答案**：B
>
> **解析**：$a,b$ 共 4 个实数 − 归一化条件 1 个 − 整体相位 1 个 = 2 个实参数。单位球面上每点对应一个纯自旋态：北极 $|+\rangle$、南极 $|-\rangle$、赤道是 $\pm x,\pm y$ 态。"为什么是 2 不是 3"是经典数参数题。

## 第 25 题 · 计算

$S_x$ 的本征态（以 $S_z$ 本征态 $|+\rangle,|-\rangle$ 为基）是？

A. $|\pm x\rangle=\dfrac{1}{\sqrt2}(|+\rangle\pm|-\rangle)$
B. $|\pm x\rangle=\dfrac{1}{\sqrt2}(|+\rangle\pm i|-\rangle)$
C. $|+x\rangle=|+\rangle$，$|-x\rangle=|-\rangle$
D. $|\pm x\rangle=\cos\frac\pi4|+\rangle\mp\sin\frac\pi4|-\rangle$

> **答案**：A
>
> **解析**：系数模由"SG z 后接 SG x 两束各半"定为 $1/\sqrt2$；相对相位由"SG x 后接 SG y 也各半"进一步确定：$|\pm y\rangle=\dfrac{1}{\sqrt2}(|+\rangle\pm i|-\rangle)$——x 与 y 的差别纯粹是相对相位 $i$。四组本征态要能默写。

## 第 26 题 · 计算

Pauli 矩阵满足的代数关系是？

A. $\sigma_x\sigma_y=-\sigma_z$
B. $\sigma_i^2=0$
C. $\sigma_i^2=1$，$\sigma_x\sigma_y=i\sigma_z$（下标按 $x\to y\to z$ 轮换；反序变号）
D. $\sigma_x\sigma_y=\sigma_z$

> **答案**：C
>
> **解析**：$\sigma_x^2=\sigma_y^2=\sigma_z^2=1$；$\sigma_x\sigma_y=i\sigma_z$，轮换成立、反序变号（$\sigma_y\sigma_x=-i\sigma_z$）。由此得 $[S_x,S_y]=i\hbar S_z$——$S_x$ 与 $S_z$ 不对易，没有共同本征态，不能同时取确定值。$[S_i,S_j]=i\hbar\varepsilon_{ijk}S_k$ 将在第 8 讲升级为角动量普遍代数。

## 第 27 题 · 计算

由 $S_i=\dfrac{\hbar}{2}\sigma_i$ 与 Pauli 矩阵代数，自旋分量间的对易关系是？

A. $[S_x,S_y]=0$
B. $[S_x,S_y]=iS_z$
C. $[S_x,S_y]=\hbar S_z$
D. $[S_x,S_y]=i\hbar S_z$

> **答案**：D
>
> **解析**：$[\tfrac{\hbar}{2}\sigma_x,\tfrac{\hbar}{2}\sigma_y]=\dfrac{\hbar^2}{4}\cdot2i\sigma_z=i\hbar S_z$。$\hbar$ 因子要写对。三个分量两两不对易——自旋没有"三个方向同时确定"的态。

## 第 28 题 · 计算

处于 $|+n\rangle=\cos\dfrac{\theta}{2}|+\rangle+e^{i\phi}\sin\dfrac{\theta}{2}|-\rangle$ 时，测量 $S_z$ 得 $+\hbar/2$ 的概率为 $\cos^2(\theta/2)$。$\theta=60°$ 时该概率为？

A. $1/2$
B. $3/4$
C. $1/4$
D. $1$

> **答案**：B
>
> **解析**：$\cos^2(60°/2)=\cos^2 30°=3/4$。注意半角：是 $\cos^2(\theta/2)$ 不是 $\cos^2\theta$——自旋 1/2 的标志性特征，也是"旋量"名字的来历（态转动 2π 后变号，4π 才复原）。$\theta=90°$ 时概率 $1/2$，与序列 SG 实验一致。

## 第 29 题 · 辨析

序列 SG 实验：SG z 取 + 束 → SG x 取 + 束 → 第三次测 $S_z$。结果与解释是？

A. 第三次仍全部为 +（第一次测量的信息被保留）
B. 第三次全部为 −
C. 第三次结果不确定，与第二次测量无关
D. 第三次 $\pm$ 各占一半——中间的 $S_x$ 测量使态坍缩为 $|+x\rangle=(|+\rangle+|-\rangle)/\sqrt2$，抹掉了原来的 $S_z$ 信息；若第二个装置不挡束并相干重组，态仍为 $|+\rangle$，第三次全为 +

> **答案**：D
>
> **解析**："挡住一束"（投影测量，破坏相干）与"两束都保留并重组"（幺正演化，保全相干）的对比是理解坍缩 vs 幺正演化的核心。$|\langle\pm|+x\rangle|^2=1/2$。联合概率 $\frac12\times\frac12=\frac14$ 与条件概率 $\frac12$ 要分清。

## 第 30 题 · 计算

三块偏振片实验：水平偏振片与竖直偏振片之间插入 45° 偏振片，透射率变为？

A. 0（正交偏振片仍不透光）
B. $1/2$
C. $|\langle V|D\rangle|^2|\langle D|H\rangle|^2=\dfrac12\times\dfrac12=\dfrac14$——插入一次"测量"反而让光透过去了
D. 1

> **答案**：C
>
> **解析**：$|D\rangle=\dfrac{1}{\sqrt2}(|H\rangle+|V\rangle)$，两步投影概率各 $1/2$，总透射率 $1/4$。偏振片就是"光学 SG 装置"（投影算符）。推广：$N$ 块渐变片（每块转 $90°/N$）透射率 $\cos^{2N}(\pi/2N)$，$N=10$ 约 0.78，$N\to\infty$ 趋于 1——量子叠加最著名的桌面演示。
