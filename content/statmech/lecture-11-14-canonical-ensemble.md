# 正则系综热力学公式完整推导

> **课程**：材料学中的量子与统计
> **对照**：Lecture 11–14 课件 · 整体重排版
> **教师**：王江涛（北京大学材料科学与工程学院）
> **整理说明**：本页为 55 页 PDF《正则系综完整推导_整合版》的网页版，逐页转录、公式统一用 LaTeX 重排。统计物理笔记整理 · 2026 年 11 月 26 日初版 · 11 月 29 日扩充 · 12 月 1 日整体重排。

从玻尔兹曼分布到 Sackur–Tetrode 公式
—— 八个公式的逐行推导、理想气体实弹检验
均分与维里定理 · 麦克斯韦分布与泻流 · 少能级系统与磁性
量子振子与固体热容 · 涨落、点缺陷与拉曼测温

## 目录

**第一部分　正则系综八个公式的完整推导**

- 〇、地基：正则分布是怎么来的
- 一、第 2 式：按能级分组的配分函数
- 二、第 1 式：经典极限与相格、N! 因子
- 三、工具：吉布斯熵公式
- 四、第 3 式：内能 U 与能量涨落
- 五、识别温度：$\beta = 1/(kT)$
- 六、第 4 式：自由能 F
- 七、dF 全微分：第 5 式压强 p、第 6 式化学势 μ
- 八、第 7 式：熵的两种写法与自洽检验
- 九、第 8 式：$S = k\ln\Omega$ 与逻辑闭环
- 十、自由能极小原理：正则分布的唯一最优性
- 全链条总览表

**第二部分　单原子理想气体实弹检验**

- 一、模型与出发点
- 二、计算配分函数 Z（含高斯积分完整证明）
- 三、内能 U 与能量均分
- 四、自由能 F
- 五、压强 p 与理想气体状态方程
- 六、化学势 μ（导数与差分双重核对）
- 七、熵 S：三条路线会师 Sackur–Tetrode
- 八、独立复算：微正则 $S = k\ln\Omega$（含 n 维球体积推导）
- 九、收尾检验：能量涨落与吉布斯佯谬
- 十、拓展：重力场中的气柱（Lecture 13 练习 3）
- 结果总表

**第三部分　能量均分定理、维里定理与速度分布的普适性**

- 一、设定：哈密顿量的平方项分解
- 二、广义均分定理 $\langle p_i\,\partial H/\partial p_i\rangle = kT$ 的完整证明（分部积分）
- 三、应用到平方项：每个二次项 ½kT
- 四、清点自由度：单原子、双原子与量子冻结
- 五、维里定理：非理想气体的入口
- 六、实际气体的速度分布仍是麦克斯韦分布

**第四部分　麦克斯韦分布与泻流**

- 一、从正则分布到麦克斯韦速度分布
- 二、速率分布与三个特征速率（含 $\langle v\rangle$ 完整推导）
- 三、练习：二维气体（Lecture 13 练习 2）
- 四、泻流：$\Gamma = p/\sqrt{2\pi mkT}$ 的完整计算与核对
- 五、泻流分子束的统计（Lecture 13 练习 1，2kT 两条路线）
- 六、泻流的两个应用：Graham 定律与漏气指数衰减
- 七、碰壁数数值例：单分子层形成时间与超高真空

**第五部分　少能级系统与局域磁矩**

- 一、系统配分函数何时可以因子化（定域 vs 非定域）
- 二、单粒子玻耳兹曼分布与平均占据数
- 三、实弹例一：三能级系统的平均占据（Lecture 12 练习 1）
- 四、实弹例二：二能级系统与肖特基热容（Lecture 12 练习 2）
- 五、局域磁矩：磁化强度与居里定律（Lecture 14 练习 3）
- 六、极化度：电子自旋与核自旋的悬殊
- 七、顺磁盐的绝热去磁：用熵制冷
- 八、铜二聚体：交换作用改变游戏规则（Bleaney–Bowers）

**第六部分　量子振子与固体热容**

- 一、量子谐振子：全书共同地基（Z、$\langle\varepsilon\rangle$、C、$\langle n\rangle$ 一次推完）
- 二、双原子分子 I：振动热容与 N₂/O₂ 摩尔热容对表
- 三、双原子分子 II：转动求和、积分与欧拉–麦克劳林修正
- 四、爱因斯坦模型与金刚石数值例
- 五、德拜模型：频谱、截止频率与德拜温度（铜声速例）
- 六、德拜热容：高温平台与低温 $T^3$ 律

**第七部分　能量涨落与材料科学应用**

- 一、$C_V > 0$ 的统计证明：平衡为什么稳定
- 二、实弹例：金纳米颗粒的能量涨落
- 三、补充例：分子集中到半边的概率（Lecture 11）
- 四、玻耳兹曼因子与点缺陷 I：肖脱基空位的完整推导
- 五、玻耳兹曼因子与点缺陷 II：弗仑克尔缺陷
- 六、Arrhenius 图与铝、铜中的平衡空位浓度
- 七、拉曼测温：光谱里的玻耳兹曼因子

- 二、实弹例：金纳米颗粒的能量涨落
- 三、补充例：分子集中到半边的概率（Lecture 11）
- 四、玻耳兹曼因子与点缺陷 I：肖脱基空位的完整推导
- 五、玻耳兹曼因子与点缺陷 II：弗仑克尔缺陷
- 六、Arrhenius 图与铝、铜中的平衡空位浓度
- 七、拉曼测温：光谱里的玻耳兹曼因子

## 第一部分　正则系综八个公式的完整推导

> **整条逻辑骨架**（先看森林再看树）：热库论证 → 正则分布 → 配分函数 $Z$（量子求和式 = 第 2 式；经典积分式 = 第 1 式）→ 由 $Z$ 求出 $U$（第 3 式）→ 用熵的统计定义识别 $\beta = 1/(kT)$ → 得 $F$（第 4 式）→ 由 $dF$ 的全微分得 $p$、$\mu$（第 5、6 式）→ 熵的两种写法（第 7 式）→ 回到微正则极限 $S = k\ln\Omega$（第 8 式）。起点与终点咬合，无循环论证。八式立稳之后，第十节再从变分角度补一块基石：正则分布是使自由能取极小的唯一分布。

### 〇、地基：正则分布是怎么来的

物理设定：系统 S 与一个巨大的热库 R 接触，二者合起来是孤立系统，总能量固定：

$$
E_{\text{tot}} = E_s + E_R = \text{常数}
$$

其中 $E_s$ 是系统处于某个微观态 s 时的能量。热库极大，所以任何时刻 $E_s \ll E_{\text{tot}}$。

第一步：等概率原理。孤立总系统的每个可及微观态等概率。系统处于微观态 s 时，热库还可以处在 $\Omega_R(E_{\text{tot}} - E_s)$ 个微观态中的任意一个。所以系统处于 s 的概率正比于热库的微观态数：

$$
P_s \propto \Omega_R(E_{\text{tot}} - E_s)
$$

第二步：对 **$\ln\Omega_R$** 做泰勒展开。因为 $E_s \ll E_{\text{tot}}$，把 $\ln\Omega_R$ 在 $E_{\text{tot}}$ 处展开（对 $\ln\Omega$ 展开而不是对 $\Omega$ 展开，是因为 $\ln\Omega$ 是广延量、行为光滑，$\Omega$ 本身大得离谱）：

$$
\ln\Omega_R(E_{\text{tot}} - E_s) = \ln\Omega_R(E_{\text{tot}}) - \left(\frac{\partial \ln\Omega_R}{\partial E_R}\right)_{E_{\text{tot}}} E_s + \frac{1}{2}\left(\frac{\partial^2 \ln\Omega_R}{\partial E_R^2}\right)_{E_{\text{tot}}} E_s^2 - \cdots
$$

第三步：扔掉二阶项。定义热库参数（注意它只依赖热库，与系统无关）：

$$
\beta \equiv \left(\frac{\partial \ln\Omega_R}{\partial E_R}\right)_{E_{\text{tot}}}
$$

二阶导数是 $\beta$ 对能量的变化率。热库热容量 $C_R \to \infty$，吸收 $E_s$ 这点能量温度几乎不变，所以二阶项 $\propto E_s^2/C_R \to 0$，可以严格忽略（第九节会定量看到这一点）。于是：

$$
\ln\Omega_R(E_{\text{tot}} - E_s) = \ln\Omega_R(E_{\text{tot}}) - \beta E_s
$$

两边取指数：

$$
\Omega_R(E_{\text{tot}} - E_s) = \Omega_R(E_{\text{tot}})\, e^{-\beta E_s}
$$

第四步：归一化。$\Omega_R(E_{\text{tot}})$ 是与 s 无关的常数，吸收进比例系数：

$$
P_s = \frac{e^{-\beta E_s}}{Z}, \qquad Z \equiv \sum_s e^{-\beta E_s}
$$

归一化条件 **$\sum_s P_s = 1$** 恰好定出 Z。这就是正则分布，Z 就是配分函数（对微观态求和）。

> **通俗理解**：热库像一家无限大的银行。系统想"借"能量 $E_s$，银行每借出一份能量，自己可支配的"花法数"就按指数减少 e 的负 $\beta E_s$ 次方倍。所以系统能量越高的状态，被银行"批准"的概率指数压低。$\beta$ 就是银行的"吝啬程度"——后面会证明它正是 $1/(kT)$：温度越高，银行越慷慨。

### 一、第 2 式：按能级分组 $Z = \sum_l \Omega_l \exp(-\beta E_l)$

上面 Z 是对微观态 s 求和。但很多微观态能量相同：设能级 $E_l$ 上有 $\Omega_l$ 个简并微观态。把求和按能量分组——先对同一能级内的态求和（每个态贡献相同的玻尔兹曼因子，共 $\Omega_l$ 个），再对能级求和：

$$
Z = \sum_s e^{-\beta E_s} = \sum_l \left(\sum_{s \in \text{能级 } l} e^{-\beta E_l}\right) = \sum_l \Omega_l\, e^{-\beta E_l}
$$

完毕。注意区分：微观态求和权重是 **1**，能级求和权重是简并度 **$\Omega_l$**。系统处于能级 $E_l$（不问哪个具体态）的概率是：

$$
P_l = \frac{\Omega_l\, e^{-\beta E_l}}{Z}
$$

> **通俗理解**：统计"每种票价有多少人买"，不用一个个数人，直接数"这个票价档位 × 档内人数"。$\Omega_l$ 就是每个票价档的人数。

### 二、第 1 式：经典极限 $Z = \frac{1}{N!\, h^{Nr}} \int \exp(-\beta E(p,q))\, d\Omega$

这一步要回答：量子求和怎么变成经典相空间积分？为什么冒出来 **h 的 Nr 次方**和 **$N!$**？

第一步：数一数动量空间里一个量子态占多大地方。取边长 L 的立方盒子（体积 $V = L^3$），用周期性边界条件，自由粒子波函数：

$$
\psi(\mathbf{r}) \propto e^{i\mathbf{p}\cdot\mathbf{r}/\hbar}, \qquad \psi(x+L, y, z) = \psi(x, y, z)
$$

周期性要求 e 的 $i p_x L/\hbar$ 次方等于 1，即：

$$
p_x = \frac{2\pi\hbar}{L} n_x, \qquad n_x = 0, \pm 1, \pm 2, \dots
$$

y、z 同理。所以动量本征态在动量空间里排成格子，相邻态间距为 **$2\pi\hbar/L$**，每个量子态占据的动量空间体积：

$$
\left(\frac{2\pi\hbar}{L}\right)^3 = \frac{(2\pi\hbar)^3}{V} = \frac{h^3}{V}
$$

（用了 **$h = 2\pi\hbar$**。）于是动量在 $d^3p$ 内的量子态数：

$$
\frac{d^3p}{h^3/V} = \frac{V\, d^3p}{h^3} = \frac{d^3q\, d^3p}{h^3} \qquad (\text{对位置积分后})
$$

结论：相空间中每体积 **$h^3$** 对应一个量子态。这就是"相格"，h 是量子力学留下的最小分辨率。

第二步：推广到 **N** 个粒子。每个粒子 r 个自由度（通常 **r = 3**），总相空间维数 **2Nr**。半经典近似（能级间距 $\ll kT$，量子求和可用积分代替）下：

$$
\sum_{\text{微观态}} \longrightarrow \frac{1}{h^{Nr}} \int d\Omega, \qquad d\Omega = \prod_{i=1}^{Nr} dp_i\, dq_i
$$

第三步：全同粒子修正 **$N!$**。经典积分把"粒子 1 在 A 处、粒子 2 在 B 处"和"粒子 1 在 B 处、粒子 2 在 A 处"当成两个不同的点，但全同粒子交换后是同一个物理态。N 个粒子有 **$N!$** 种排列，每个物理态被重复数了 **$N!$** 次，必须除掉：

$$
\boxed{Z = \frac{1}{N!\, h^{Nr}} \int e^{-\beta E(p,q)}\, d\Omega}
$$

两个因子各司其职：**h 的 Nr 次方**负责"积分 → 数态"的单位换算，**$N!$** 负责全同粒子去重。（缺了 $N!$ 会导致吉布斯佯谬——熵不再是广延量，两瓶同种气体混合熵会凭空增加，第二部分第九节现场演示。）

> **通俗理解**：量子世界像马赛克画，经典积分是把它当连续照片。h 的 Nr 次方告诉你"一平方米照片对应多少块马赛克"；$N!$ 提醒你"双胞胎互换位置不算新照片"。

### 三、工具：吉布斯熵公式 $S = -k \sum_s P_s \ln P_s$

后面推 F 和 S 都要用它，所以先完整推出来。出发点是玻尔兹曼原理（对孤立系统）**$S = k\ln W$**，加上熵的可加性。

构造：取 $\mathcal{N}$ 个（$\mathcal{N} \to \infty$）互相独立、宏观条件相同的系统副本组成一个大系综。设每个副本处于态 s 的概率为 $P_s$，则大系综中处于态 s 的副本数为 $\mathcal{N}P_s$。把"哪个副本在哪个态"看作微观细节，这种分布对应的排列方式数（多项式系数）：

$$
W = \frac{\mathcal{N}!}{\prod_s (\mathcal{N}P_s)!}
$$

取对数并用斯特林公式 **$\ln n! \approx n\ln n - n$**（n 大时）：

$$
\ln W = \ln\mathcal{N}! - \sum_s \ln(\mathcal{N}P_s)!
$$

$$
\ln W = (\mathcal{N}\ln\mathcal{N} - \mathcal{N}) - \sum_s \left[\mathcal{N}P_s \ln(\mathcal{N}P_s) - \mathcal{N}P_s\right]
$$

把 $\ln(\mathcal{N}P_s) = \ln\mathcal{N} + \ln P_s$ 拆开：

$$
\ln W = \mathcal{N}\ln\mathcal{N} - \mathcal{N} - \ln\mathcal{N}\sum_s \mathcal{N}P_s - \mathcal{N}\sum_s P_s \ln P_s + \sum_s \mathcal{N}P_s
$$

用归一化 **$\sum_s P_s = 1$**，第一项和第三项抵消，第二项和第五项抵消：

$$
\ln W = -\mathcal{N}\sum_s P_s \ln P_s
$$

除以副本数（熵可加，$\mathcal{N}$ 个独立副本的总熵是单系统的 $\mathcal{N}$ 倍）：

$$
S = \frac{k\ln W}{\mathcal{N}} = -k\sum_s P_s \ln P_s
$$

这就是吉布斯熵。检验：若 $\Omega$ 个态等概率 **$P_s = 1/\Omega$**，则 **$S = -k\cdot\Omega\cdot(1/\Omega)\ln(1/\Omega) = k\ln\Omega$**，回到玻尔兹曼公式，自洽。

> **通俗理解**：熵度量"平均而言你有多猜不准系统处在哪个态"。所有态等可能时最猜不准（熵最大）；只有一个态确定发生（P = 1，ln 1 = 0）时完全猜得准，熵为零。

### 四、第 3 式：$U = -\partial_\beta \ln Z$

内能就是能量的系综平均：

$$
U = \langle E\rangle = \sum_s E_s P_s = \frac{1}{Z}\sum_s E_s\, e^{-\beta E_s}
$$

关键观察：能级 $E_s$ 由系统的力学（体积 V、粒子数 N）决定，与温度无关。所以固定 V、N 时，对 β 求导只打在指数上：

$$
\frac{\partial Z}{\partial \beta} = \frac{\partial}{\partial \beta}\sum_s e^{-\beta E_s} = \sum_s (-E_s)\, e^{-\beta E_s} = -\sum_s E_s\, e^{-\beta E_s}
$$

对比 U 的表达式，分子恰好差一个负号：

$$
\boxed{U = -\frac{1}{Z}\frac{\partial Z}{\partial \beta} = -\frac{\partial \ln Z}{\partial \beta}}
$$

（最后一步是链式法则 **$\partial\ln Z/\partial\beta = (1/Z)\,\partial Z/\partial\beta$**。）证毕。

顺手多推一个后面要用的结果——能量涨落。再对 β 求一次导：

$$
\frac{\partial^2 \ln Z}{\partial \beta^2} = \frac{\partial}{\partial \beta}\left(\frac{1}{Z}\frac{\partial Z}{\partial \beta}\right) = \frac{1}{Z}\frac{\partial^2 Z}{\partial \beta^2} - \frac{1}{Z^2}\left(\frac{\partial Z}{\partial \beta}\right)^2
$$

而：

$$
\frac{1}{Z}\frac{\partial^2 Z}{\partial \beta^2} = \frac{1}{Z}\sum_s E_s^2\, e^{-\beta E_s} = \langle E^2\rangle, \qquad \frac{1}{Z^2}\left(\frac{\partial Z}{\partial \beta}\right)^2 = \langle E\rangle^2
$$

所以：

$$
\frac{\partial^2 \ln Z}{\partial \beta^2} = \langle E^2\rangle - \langle E\rangle^2 = \langle(\Delta E)^2\rangle
$$

即 **lnZ 的二阶导数 = 能量方差**。第九节靠它证明 **$S = k\ln\Omega$**。

> **通俗理解**：Z 是"总账本"，β 是"吝啬旋钮"。拧一下旋钮，账本变化多快，恰好暴露出系统平均收了多少能量——因为每一档能量对旋钮的敏感度正比于它自己的能量。求导就像"审账"。

### 五、识别温度：$\beta = 1/(kT)$

（这一步很多讲义跳过，但它是 **F = −kT lnZ** 里那个 T 的出生证明，必须推。）

把正则分布代入吉布斯熵。先算 $\ln P_s$：

$$
\ln P_s = \ln\frac{e^{-\beta E_s}}{Z} = -\beta E_s - \ln Z
$$

代入 $S = -k\sum_s P_s \ln P_s$：

$$
S = -k\sum_s P_s\left(-\beta E_s - \ln Z\right) = k\beta\sum_s P_s E_s + k\ln Z\sum_s P_s
$$

用 **$\sum_s P_s E_s = U$** 和 **$\sum_s P_s = 1$**：

$$
S = k\beta U + k\ln Z \tag{5.1}
$$

固定 **V、N**（能级不动，Z 和 U 都只是 β 的函数），对 β 求全导数：

$$
\frac{dS}{d\beta} = kU + k\beta\frac{dU}{d\beta} + k\frac{d\ln Z}{d\beta}
$$

第四节已证 **$d\ln Z/d\beta = -U$**，代入后第一项和第三项精确抵消：

$$
\frac{dS}{d\beta} = kU + k\beta\frac{dU}{d\beta} - kU = k\beta\frac{dU}{d\beta}
$$

两边同乘 dβ，得到极其干净的关系：

$$
dS = k\beta\, dU \qquad (V, N \text{ 固定})
$$

而热力学对温度的定义是：

$$
\frac{1}{T} \equiv \left(\frac{\partial S}{\partial U}\right)_{V,N}
$$

两式一比：

$$
k\beta = \frac{1}{T} \quad\Longrightarrow\quad \boxed{\beta = \frac{1}{kT}}
$$

热库论证里那个抽象的"吝啬参数"β，至此被认定为热力学温度。这也说明为什么两个系统热接触达到平衡时温度相等——它们共享同一个热库的 β。

### 六、第 4 式：$F = -kT\ln Z$

自由能的定义（勒让德变换，把 S 换成 T 作自变量）：

$$
F \equiv U - TS
$$

把式 (5.1) 的 **S = kβU + k lnZ** 代入，并用 **kβ = 1/T**：

$$
F = U - T\left(k\beta U + k\ln Z\right) = U - T\cdot\frac{U}{T} - kT\ln Z
$$

前两项抵消：

$$
\boxed{F = -kT\ln Z}
$$

这是整个框架的枢纽：Z 里装着系统的全部热力学信息，而 F 是把它翻译成热力学语言的"总接口"——后面的 p、μ、S 全是对 F 求导。

> **通俗理解**：内能 U 是系统的全部家产，但其中 TS 这部分是"混乱税"——被无序度抵押掉了，等温过程里取不出来。F 就是税后真正能拿去做功的钱。而它居然只由一个数 lnZ 决定。

### 七、dF 的全微分：第 5 式 p 与第 6 式 μ

热力学基本方程（第一定律 dU = δQ + δW，准静态过程 δQ = TdS，功含体积功和化学功）：

$$
dU = T\,dS - p\,dV + \mu\,dN
$$

对 F = U − TS 取微分（乘积法则）：

$$
dF = dU - T\,dS - S\,dT
$$

代入 dU：

$$
dF = (T\,dS - p\,dV + \mu\,dN) - T\,dS - S\,dT
$$

TdS 项抵消：

$$
dF = -S\,dT - p\,dV + \mu\,dN
$$

这说明 F 的天然自变量是 **(T, V, N)**，且全微分的三个系数就是三个偏导数：

$$
S = -\left(\frac{\partial F}{\partial T}\right)_{V,N}, \qquad p = -\left(\frac{\partial F}{\partial V}\right)_{T,N}, \qquad \mu = \left(\frac{\partial F}{\partial N}\right)_{T,V}
$$

#### 第 5 式：$p = kT\, \partial_V \ln Z$

把 F = −kT lnZ 代入压强公式（T 固定，可以提到求导号外）：

$$
\boxed{p = -\left(\frac{\partial F}{\partial V}\right)_{T,N} = -\frac{\partial}{\partial V}\left(-kT\ln Z\right) = kT\left(\frac{\partial \ln Z}{\partial V}\right)_{T,N}}
$$

微观验证（说明这个 p 真的是力学压强）：体积改变时能级移动，系统对外做功来自能级对体积的导数，压强是广义力的平均：

$$
p = \left\langle -\frac{\partial E_s}{\partial V}\right\rangle = \frac{1}{Z}\sum_s \left(-\frac{\partial E_s}{\partial V}\right) e^{-\beta E_s}
$$

另一边直接对 Z 求 V 的导数（这次求导打在能级上）：

$$
\left(\frac{\partial Z}{\partial V}\right)_{T,N} = \sum_s \left(-\beta\frac{\partial E_s}{\partial V}\right) e^{-\beta E_s}
$$

于是：

$$
kT\frac{\partial \ln Z}{\partial V} = \frac{kT}{Z}\sum_s \left(-\beta\frac{\partial E_s}{\partial V}\right) e^{-\beta E_s} = \frac{1}{Z}\sum_s \left(-\frac{\partial E_s}{\partial V}\right) e^{-\beta E_s} = p
$$

（用了 **kTβ = 1**。）两条路殊途同归，公式的力学含义坐实。

> **通俗理解**：把盒子撑大一点，能级整体下移（粒子在箱子里的"台阶"变矮），Z 变大。Z 对体积多敏感，气体推活塞就多有劲——这就是压强。

#### 第 6 式：$\mu = \partial_N F$

由 dF 的第三个系数直接得到：

$$
\boxed{\mu = \left(\frac{\partial F}{\partial N}\right)_{T,V} = -kT\left(\frac{\partial \ln Z}{\partial N}\right)_{T,V}}
$$

N 本来是整数，"求导"的严格含义是差分。等温等容下加一个粒子：

$$
\mu \approx F(N+1,T,V) - F(N,T,V) = -kT\left[\ln Z_{N+1} - \ln Z_N\right] = -kT\ln\frac{Z_{N+1}}{Z_N}
$$

$N \gg 1$ 时差分趋于导数。物理含义清晰：**$\mu$ 是在温度、体积不变时，往系统里塞进一个新粒子所需付出的自由能——所以叫化学势，它驱动粒子在相与相之间流动（粒子从 $\mu$ 高处流向 $\mu$ 低处，直到相等）**。

> **通俗理解**：$\mu$ 是"入场费"。会场（系统）越挤、越热，再进一个人的代价就越不同；两个会场门开着时，人会自动流动直到两边入场费持平。

### 八、第 7 式：$S = (U-F)/T = k(\ln Z - \beta\,\partial_\beta \ln Z)$

第一段纯粹是 $F \equiv U - TS$ 的移项：

$$
F = U - TS \implies TS = U - F \implies S = \frac{U-F}{T}
$$

第二段代入两个已证结果 $U = -\partial_\beta \ln Z$ 和 $F = -kT\ln Z = -(1/\beta)\ln Z$：

$$
S = \frac{U-F}{T} = k\beta\,(U-F) = k\beta U - k\beta F
$$

逐项算：

$$
k\beta U = -k\beta\,\frac{\partial \ln Z}{\partial \beta}, \qquad -k\beta F = -k\beta\cdot\left(-\frac{1}{\beta}\ln Z\right) = k\ln Z
$$

相加：

$$
\boxed{S = k\left(\ln Z - \beta\,\frac{\partial \ln Z}{\partial \beta}\right) = k\left(\ln Z - \beta\,\frac{Z_\beta}{Z}\right)}
$$

其中 $Z_\beta$ 就是 $\partial Z/\partial \beta$——这正是笔记上写的那个形式，逐字吻合。

自洽性检验：第七节从 dF 得到过 $S = -(\partial F/\partial T)$，两条路必须给出同一个 $S$。验证如下。对 $F = -kT\ln Z$ 求 $T$ 的偏导（乘积法则，两项）：

$$
\frac{\partial F}{\partial T} = -k\ln Z - kT\,\frac{\partial \ln Z}{\partial T}
$$

$\ln Z$ 通过 $\beta$ 依赖 $T$，用链式法则，先算两个因子：

$$
\frac{\partial \ln Z}{\partial \beta} = -U, \qquad \beta = \frac{1}{kT} \;\Rightarrow\; \frac{d\beta}{dT} = -\frac{1}{kT^2}
$$

相乘：

$$
\frac{\partial \ln Z}{\partial T} = \frac{\partial \ln Z}{\partial \beta}\cdot\frac{d\beta}{dT} = (-U)\left(-\frac{1}{kT^2}\right) = \frac{U}{kT^2}
$$

代回：

$$
-\frac{\partial F}{\partial T} = k\ln Z + kT\cdot\frac{U}{kT^2} = k\ln Z + \frac{U}{T}
$$

而第 7 式给出的 $S = (U-F)/T = U/T + k\ln Z$。**两者完全一致**。

> **通俗理解**：熵有两种算法——"（总家产 − 税后财产）÷ 温度"，即被抵押掉的那部分除以温度；或者"账本本身的大小 $\ln Z$，减去能量平均值的贡献"。两种算法对得上，说明整个体系没有内部矛盾。

### 九、第 8 式：$S = k\ln\Omega$

这一式要分两步：先证微正则系综下**严格成立**，再证正则系综在热力学极限下**回到它**。

#### 9.1 微正则系综：严格等式

孤立系统，能量固定在 $E$，可及微观态共 $\Omega(E)$ 个。等概率原理：

$$
P_s = \frac{1}{\Omega}, \qquad s = 1, 2, \ldots, \Omega
$$

代入吉布斯熵（第三节已证）：

$$
S = -k\sum_{s=1}^{\Omega} P_s \ln P_s = -k\sum_{s=1}^{\Omega} \frac{1}{\Omega}\ln\frac{1}{\Omega}
$$

被加项与 $s$ 无关，共 $\Omega$ 项：

$$
S = -k\cdot\Omega\cdot\frac{1}{\Omega}\cdot(-\ln\Omega) = \boxed{k\ln\Omega}
$$

这就是玻尔兹曼公式（刻在他墓碑上的那个）。

#### 9.2 正则系综 → 微正则：能量分布是一根极窄的针

正则系统的能量不固定，那 $S = k\ln\Omega$ 凭什么还成立？答案：**能量的相对涨落在宏观尺度下趋于零，正则系统实际上"就是"一个能量为 $U$ 的微正则系统**。逐行证明：

**第一步：写出能量的概率分布。**按能级分组（第一节），系统能量取 $E$ 的概率：

$$
P(E) = \frac{\Omega(E)\,e^{-\beta E}}{Z}
$$

**两个因子打架**：$\Omega(E)$ 随 $E$ 暴涨（态数越来越多），玻尔兹曼因子随 $E$ 暴跌。乘积必然在中间某处形成尖峰。

**第二步：找峰位。**令指数上的函数：

$$
f(E) \equiv \ln\Omega(E) - \beta E
$$

极大值条件：

$$
f'(E^*) = \left(\frac{\partial \ln\Omega}{\partial E}\right)_{E^*} - \beta = 0 \implies \left(\frac{\partial \ln\Omega}{\partial E}\right)_{E^*} = \beta
$$

用 $S(E) = k\ln\Omega(E)$ 和热力学定义 $\partial S/\partial E = 1/T$，左边正是系统自身在能量 $E^*$ 处的 $1/(kT_{\text{自身}})$。所以峰位条件就是：**系统自身温度 = 热库温度**，即 $E^*$ 就是热平衡内能 $U$。

**第三步：峰有多宽——在峰位展开到二阶。**$f'(E^*) = 0$，泰勒展开：

$$
f(E) = f(E^*) + \frac{1}{2}f''(E^*)(E-E^*)^2 + \cdots
$$

计算 $f''$。注意 $\partial\ln\Omega/\partial E$ 就是系统自身的 $\beta(E) = 1/(kT(E))$，用链式法则：

$$
f''(E^*) = \frac{\partial \beta(E)}{\partial E} = \frac{d\beta}{dT}\cdot\frac{dT}{dE} = \left(-\frac{1}{kT^2}\right)\cdot\frac{1}{C_V} = -\frac{1}{kT^2 C_V}
$$

（$dT/dE = 1/C_V$ 就是热容的定义取倒数。）代回：

$$
P(E) \propto \exp\left[f(E^*) - \frac{(E-E^*)^2}{2kT^2 C_V}\right]
$$

这是标准高斯分布，方差：

$$
\sigma_E^2 = kT^2 C_V
$$

顺带核对第四节的结果：那里证过能量方差等于 $\partial^2 \ln Z/\partial \beta^2 = -\partial U/\partial \beta$，链式法则：

$$
-\frac{\partial U}{\partial \beta} = -\frac{\partial U}{\partial T}\cdot\frac{dT}{d\beta} = -C_V\cdot(-kT^2) = kT^2 C_V
$$

**两条独立路线给出同一方差。**

**第四步：相对宽度趋于零。**广延性：$U \propto N$，$C_V \propto N$，所以：

$$
\frac{\sigma_E}{U} = \frac{\sqrt{kT^2 C_V}}{U} \propto \frac{\sqrt{N}}{N} = \frac{1}{\sqrt{N}}
$$

对 $N$ 约 $10^{23}$，相对涨落约 $10^{-12}$——能量分布是一根宽度可忽略的针。**这也回头严格辩护了第〇节扔掉泰勒二阶项的做法**：那里的展开参数正是热库的 $1/(T^2 C_R)$，$C_R \to \infty$ 时确实为零。

**第五步：用高斯峰算 Z。**把对能级的求和近似为对 $E$ 的积分（能级间距 $\ll$ 峰宽，宏观下成立），用高斯积分公式：

$$
\int_{-\infty}^{\infty} e^{-ax^2/2}\,dx = \sqrt{\frac{2\pi}{a}}, \qquad a = \frac{1}{kT^2 C_V}
$$

得到：

$$
Z = \sum_E \Omega(E)\,e^{-\beta E} \approx e^{f(E^*)}\sqrt{2\pi kT^2 C_V}
$$

取对数：

$$
\ln Z = \ln\Omega(E^*) - \beta E^* + \frac{1}{2}\ln\left(2\pi kT^2 C_V\right)
$$

**第六步：代入熵公式，收尾。**用第 7 式 $S = k(\ln Z + \beta U)$，且 $U = E^*$（到可忽略的涨落精度）：

$$
S = k\left[\ln\Omega(E^*) - \beta E^* + \frac{1}{2}\ln(2\pi kT^2 C_V)\right] + k\beta U
$$

$-k\beta E^*$ 与 $+k\beta U$ 抵消：

$$
S = k\ln\Omega(U) + \frac{k}{2}\ln\left(2\pi kT^2 C_V\right)
$$

估量修正项：$C_V \propto N$，所以修正项是 $O(\ln N)$ 量级；主项 $k\ln\Omega \propto N$ 是 $O(N)$ 量级。除以 $N$ 取热力学极限：

$$
\frac{S}{N} = \frac{k\ln\Omega(U)}{N} + O\left(\frac{\ln N}{N}\right) \xrightarrow{N\to\infty} \frac{k\ln\Omega(U)}{N}
$$

修正项每个粒子分到的份额趋于零。所以在热力学意义下：

$$
\boxed{S = k\ln\Omega}
$$

**逻辑闭环**：整条推导从玻尔兹曼原理（热库的 $S = k\ln\Omega$、等概率原理）出发，走到最后发现正则系综的熵在宏观极限下恰好回到 $S = k\ln\Omega$——起点和终点咬合，无循环论证（第五节的 $\beta = 1/(kT)$ 是独立识别出来的，不预设结论）。

> **通俗理解**：正则系统虽然名义上"能量随便涨落"，但它的能量分布像一根扎在 $U$ 处的针——宽度只有百亿分之一。既然实际上只在一个能量附近活动，它和"能量钉死在 $U$"的孤立系统就没有可观测的区别，熵自然都等于"该能量下状态数的对数"。三种熵写法（$k\ln\Omega$、$-k\sum P\ln P$、$k(\ln Z - \beta\,\partial_\beta \ln Z)$）是同一件事的三副面孔。

### 十、自由能极小原理：正则分布是唯一的自由能最小分布

**问题**：前九节从热库论证得到了正则分布。但换个角度问：在所有满足归一化的概率分配方案里，正则分布有什么"最优"性质？答案：**它让自由能最小**。这一节完整证明（课件 Lecture 12 第 6 页，汪志诚习题 9.2）。

**第一步：对任意分布定义自由能泛函。**设 $\{P_s\}$ 是任意一组概率（只要求 $P_s \ge 0$ 且归一化，不必是正则分布）。用它的平均能量和吉布斯熵（第三节）构造：

$$
\mathcal{F}[P] \equiv \sum_s P_s E_s + kT\sum_s P_s \ln P_s = \langle E\rangle_P - T\,S[P]
$$

这正是 $F \equiv U - TS$ 的形式，只是 $U$、$S$ 都按"这个候选分布"来算。目标：证明

$$
\mathcal{F}[P] \ge \mathcal{F}[P^{\mathrm{can}}] = -kT\ln Z, \qquad \text{等号当且仅当 } P_s = P_s^{\mathrm{can}}\ \forall s
$$

**第二步：把能级用正则概率反解出来。**正则分布取对数：

$$
\ln P_s^{\mathrm{can}} = -\beta E_s - \ln Z
$$

移项解出 $E_s$（用 $kT\beta = 1$）：

$$
E_s = -kT\left(\ln P_s^{\mathrm{can}} + \ln Z\right)
$$

**第三步：代入泛函，逐项整理。**

$$
\mathcal{F}[P] = \sum_s P_s\left[-kT\ln P_s^{\mathrm{can}} - kT\ln Z\right] + kT\sum_s P_s\ln P_s
$$

$\ln Z$ 与 $s$ 无关，用归一化 $\sum P_s = 1$ 提出来：

$$
\mathcal{F}[P] = -kT\ln Z + kT\sum_s P_s\left(\ln P_s - \ln P_s^{\mathrm{can}}\right) = -kT\ln Z + kT\sum_s P_s\ln\frac{P_s}{P_s^{\mathrm{can}}}
$$

第一项正是正则自由能 $F = -kT\ln Z$（第六节）。于是全部问题归结为证明**相对熵非负**：

$$
D(P\|P^{\mathrm{can}}) \equiv \sum_s P_s\ln\frac{P_s}{P_s^{\mathrm{can}}} \ge 0
$$

**第四步：先证引理 $\ln x \le x - 1$（$x > 0$）。**令 $g(x) = x - 1 - \ln x$，求导：

$$
g'(x) = 1 - \frac{1}{x}, \qquad g''(x) = \frac{1}{x^2} > 0
$$

$g'$ 在 $x = 1$ 处为零，$g''$ 恒正，所以 $x = 1$ 是全局极小点，极小值 $g(1) = 1 - 1 - \ln 1 = 0$。故 $g(x) \ge 0$，即 $\ln x \le x - 1$，等号当且仅当 $x = 1$。

**第五步：用引理收网。**把引理用在 $x = P_s^{\mathrm{can}}/P_s$ 上（对 $P_s > 0$ 的项；$P_s = 0$ 的项贡献 $0$，不影响）：

$$
-D = \sum_s P_s\ln\frac{P_s^{\mathrm{can}}}{P_s} \le \sum_s P_s\left(\frac{P_s^{\mathrm{can}}}{P_s} - 1\right) = \sum_s P_s^{\mathrm{can}} - \sum_s P_s = 1 - 1 = 0
$$

所以 $D \ge 0$。等号要求每一项都取等，即 $P_s^{\mathrm{can}}/P_s = 1$ 对所有 $s$ 成立。证毕：

$$
\boxed{\mathcal{F}[P] = F_{\mathrm{can}} + kT\,D(P\|P^{\mathrm{can}}) \ge F_{\mathrm{can}}}
$$

**物理含义**：热力学说"定 $T$、$V$、$N$ 时平衡态使 $F$ 极小"——这里从统计层面证明了它：所有可能的概率分配中，正则分布唯一地兑现这个极小值。**这也给出实用的近似方法**：如果真实分布算不动，就限定一族试探分布（含若干可调参数），在族内求 $\mathcal{F}[P]$ 的极小——**这就是平均场理论的骨架**（相互作用系统部分会用到）。

> **通俗理解**：把每种概率分配方案想成一份"预算案"，$\mathcal{F}[P]$ 是这份方案的总成本。大自然只批准成本最低的那份，而热库论证告诉我们获批的正是正则分布。任何偏离都得多付一笔"信息税" $kT\cdot D$——$D$ 度量你的方案与正确答案差多远，差得越多税越重，且永不为负。

### 全链条总览：8 式各自的角色

| 公式 | 角色 | 来源 |
| --- | --- | --- |
| $Z = (1/N!h^{Nr})\int e^{-\beta E}\,d\Omega$ | 经典配分函数 | 量子求和 + 相格 $h^{Nr}$ + 全同去重 $N!$（第二节） |
| $Z = \sum_l \Omega_l e^{-\beta E_l}$ | 量子配分函数（按能级） | 微观态求和按简并度分组（第一节） |
| $U = -\partial_\beta \ln Z$ | 内能 | 对 β 求导打在指数上（第四节） |
| $F = -kT\ln Z$ | 自由能＝总接口 | 吉布斯熵 + $\beta=1/(kT)$ + $F\equiv U-TS$（第三、五、六节） |
| $p = kT\,\partial_V \ln Z$ | 压强 | $-\partial F/\partial V$，微观上是能级随体积移动的广义力（第七节） |
| $\mu = \partial_N F$ | 化学势 | dF 的第三个系数，加一个粒子的自由能代价（第七节） |
| $S = (U-F)/T = k(\ln Z - \beta Z_\beta/Z)$ | 熵 | F 定义移项 + 代入 U、F（第八节） |
| $S = k\ln\Omega$ | 熵的微观本体 | 等概率 + 吉布斯熵；正则经高斯尖峰回归（第九节） |

**一句话记忆**：**Z 是唯一需要"算"的东西**，其余七个公式全是对 **lnZ 求导或移项**——对 $\beta$ 求导得 $U$，乘 $-kT$ 得 $F$，对 $V$ 求导得 $p$，对 $N$ 求导得 $\mu$，组合起来得 $S$，而 $S$ 的微观本质是 $k\ln\Omega$。

## 第二部分　单原子理想气体实弹检验

> **目标**：只用第 1 式作为输入，把 Z 算出来，然后让 U、F、p、μ、S 逐个从公式里"掉出来"，最后用微正则的 $S = k\ln\Omega$ 独立复算一遍熵，两条路必须给出同一个 Sackur–Tetrode 公式。全程逐行，不跳步。第十节把同一套机器拓展到重力场中的气柱（Lecture 13 练习 3），看势能如何进入配分函数。

### 一、模型与出发点

单原子理想气体：$N$ 个全同、无相互作用的粒子，质量 $m$，装在体积 $V$ 的盒子里，每个粒子 $3$ 个平动自由度（$r = 3$）。哈密顿量只有动能：

$$
E(p,q) = \sum_{i=1}^{N} \frac{\mathbf{p}_i^2}{2m} = \sum_{i=1}^{N} \frac{p_{ix}^2 + p_{iy}^2 + p_{iz}^2}{2m}
$$

代入第 1 式（$Nr = 3N$）：

$$
Z = \frac{1}{N!\,h^{3N}} \int e^{-\beta \sum_i \mathbf{p}_i^2/2m}\, d^{3N}q\; d^{3N}p
$$

关键结构：指数上没有坐标（无相互作用、无外场），且动能是各分量的平方和——所以整个积分能拆成一堆独立因子的乘积。

### 二、把 Z 算出来

#### 2.1 坐标积分

被积函数不含 $q$，每个粒子的坐标积分就是盒子体积：

$$
\int_{\text{盒子}} d^3 q_i = V
$$

$N$ 个粒子相互独立：

$$
\int d^{3N}q = V^N
$$

#### 2.2 动量积分：高斯积分的完整证明

指数拆开后，动量部分是 $3N$ 个形式完全相同的一维积分的乘积：

$$
\int e^{-\beta \sum p^2/2m}\, d^{3N}p = \left( \int_{-\infty}^{\infty} e^{-\beta p^2/2m}\, dp \right)^{3N}
$$

一维高斯积分没有初等原函数，标准技巧是平方后转极坐标。令：

$$
I = \int_{-\infty}^{\infty} e^{-ax^2}\, dx, \qquad a \equiv \frac{\beta}{2m} > 0
$$

平方，写成二重积分：

$$
I^2 = \int_{-\infty}^{\infty} e^{-ax^2}\, dx \int_{-\infty}^{\infty} e^{-ay^2}\, dy = \iint_{\mathbb{R}^2} e^{-a(x^2+y^2)}\, dx\, dy
$$

转极坐标 $x^2 + y^2 = r^2$，面积元 $dx\,dy = r\,dr\,d\theta$：

$$
I^2 = \int_0^{2\pi} d\theta \int_0^{\infty} e^{-ar^2}\, r\, dr = 2\pi \int_0^{\infty} e^{-ar^2}\, r\, dr
$$

换元 $u = r^2$，$du = 2r\,dr$：

$$
I^2 = 2\pi \cdot \frac{1}{2} \int_0^{\infty} e^{-au}\, du = \pi \left[ -\frac{e^{-au}}{a} \right]_0^{\infty} = \frac{\pi}{a}
$$

开方（$I$ 大于 $0$）：

$$
I = \sqrt{\frac{\pi}{a}} = \sqrt{\frac{2\pi m}{\beta}} = \sqrt{2\pi m k T}
$$

#### 2.3 组装

$$
Z = \frac{1}{N!\,h^{3N}} \cdot V^N \cdot \left( \sqrt{2\pi m k T} \right)^{3N} = \frac{V^N}{N!} \left( \frac{2\pi m k T}{h^2} \right)^{3N/2}
$$

定义热德布罗意波长（粒子的量子"模糊斑"尺寸）：

$$
\lambda \equiv \frac{h}{\sqrt{2\pi m k T}}
$$

则：

$$
\boxed{Z = \frac{V^N}{N!\,\lambda^{3N}} = \frac{1}{N!} \left( \frac{V}{\lambda^3} \right)^N}
$$

结构解读：$V/\lambda^3$ 是"盒子里装得下多少个量子模糊斑"，即单粒子可及的有效状态数（核对第 2 式：单粒子配分函数正是 $V/\lambda^3$）；$N$ 次方是 $N$ 个独立粒子；$N!$ 去重。

#### 2.4 取对数（后面全靠它）

用斯特林公式 $\ln N! = N\ln N - N$（$N$ 约 $10^{23}$，误差 $O(\ln N)$ 可忽略）：

$$
\ln Z = N\ln V - \ln N! - 3N\ln\lambda = N\ln V - N\ln N + N - 3N\ln\lambda
$$

$$
\boxed{\ln Z = N \left[ \ln \frac{V}{N\lambda^3} + 1 \right]}
$$

> **通俗理解**：Z 数的是"全体粒子有多少种摆法"。每个粒子有 $V/\lambda^3$ 个"格子"可选，N 个人各自选，再除以 $N!$ 因为双胞胎互换不算新摆法。$\lambda$ 随温度升高变短——越热，格子越细，可选的摆法越多。

### 三、$U = -\partial_\beta \ln Z$ → 能量均分

对 $\beta$ 求导必须回到 $\beta$ 的原始形式（$\lambda$ 里藏着 $T$，别被它骗了）：

$$
\ln Z = N\ln V - \ln N! + \frac{3N}{2} \ln \frac{2\pi m}{\beta} - 3N\ln h
$$

只有第三项含 $\beta$，且 $\ln(1/\beta) = -\ln\beta$：

$$
\frac{\partial \ln Z}{\partial \beta} = \frac{3N}{2} \cdot \frac{\partial}{\partial \beta} \left( -\ln\beta \right) = -\frac{3N}{2\beta}
$$

所以：

$$
\boxed{U = -\frac{\partial \ln Z}{\partial \beta} = \frac{3N}{2\beta} = \frac{3}{2} N k T}
$$

每个粒子 $3$ 个平方项，每项分到 $kT/2$——能量均分定理在这个例子里被显式验证。顺手得到热容（后面查涨落要用）：

$$
C_V = \left( \frac{\partial U}{\partial T} \right)_{V,N} = \frac{3}{2} N k
$$

### 四、$F = -kT\ln Z$

直接代入 2.4 的结果：

$$
\boxed{F = -kT\ln Z = -NkT \left[ \ln \frac{V}{N\lambda^3} + 1 \right]}
$$

用数密度 $n = N/V$ 改写（检查广延性）：

$$
F = NkT \left[ \ln \left( n\lambda^3 \right) - 1 \right]
$$

$F = N\ \times$（只含强度量 $n$、$T$ 的函数）——$F$ 正比于 $N$，是标准广延量。这已经是 $N!$ 在起作用的信号（第九节细看）。

### 五、$p = kT\,\partial_V \ln Z$ → 理想气体状态方程

$\ln Z$ 中含 $V$ 的只有 $N\ln V$ 一项：

$$
\left( \frac{\partial \ln Z}{\partial V} \right)_{T,N} = \frac{N}{V}
$$

$$
p = kT \cdot \frac{N}{V} \quad \Longrightarrow \quad \boxed{pV = NkT}
$$

理想气体状态方程从纯统计力学推出，没有任何额外假设。

### 六、$\mu = \partial_N F$

对 $F = -kT[N\ln V - N\ln N + N - 3N\ln\lambda]$ 求 $N$ 的偏导，逐项来（$T$、$V$ 固定，$\lambda$ 只依赖 $T$ 所以是常数）：

$$
\begin{aligned}
\frac{\partial}{\partial N} \left( N\ln V \right) &= \ln V \\
\frac{\partial}{\partial N} \left( -N\ln N \right) &= -\ln N - N \cdot \frac{1}{N} = -\ln N - 1 \\
\frac{\partial}{\partial N} \left( N \right) &= 1, \qquad \frac{\partial}{\partial N} \left( -3N\ln\lambda \right) = -3\ln\lambda
\end{aligned}
$$

四项相加，$-1$ 与 $+1$ 抵消：

$$
\frac{\partial \ln Z}{\partial N} = \ln V - \ln N - 3\ln\lambda = \ln \frac{V}{N\lambda^3}
$$

$$
\boxed{\mu = -kT \frac{\partial \ln Z}{\partial N} = kT \ln \left( n\lambda^3 \right)}
$$

用差分定义独立核对（第 6 式的严格含义）：

$$
\frac{Z_{N+1}}{Z_N} = \frac{V^{N+1}}{(N+1)!\,\lambda^{3(N+1)}} \cdot \frac{N!\,\lambda^{3N}}{V^N} = \frac{V}{(N+1)\lambda^3}
$$

$$
\mu = -kT \ln \frac{Z_{N+1}}{Z_N} = -kT \ln \frac{V}{(N+1)\lambda^3} \approx kT \ln \left( n\lambda^3 \right) \quad (N \gg 1)
$$

两条路一致。经典气体 $n\lambda^3 \ll 1$，所以 $\mu$ 小于 $0$：往稀薄气体里加粒子不但不用交"入场费"，系统还倒贴（熵增红利）。

### 七、$S = (U-F)/T$ → Sackur–Tetrode 公式

$$
S = \frac{U-F}{T} = \frac{1}{T} \left[ \frac{3}{2} NkT + NkT \left( \ln \frac{V}{N\lambda^3} + 1 \right) \right]
$$

提出 $NkT/T = Nk$：

$$
\boxed{S = Nk \left[ \ln \frac{V}{N\lambda^3} + \frac{5}{2} \right]}
$$

这就是 **Sackur–Tetrode 公式**。$5/2 = 3/2$（能量项）$+\ 1$（斯特林项）。

再用第 7 式的另一副面孔核对 $S = k(\ln Z + \beta U)$：

$$
S = k \left[ N\ln \frac{V}{N\lambda^3} + N + \frac{1}{kT} \cdot \frac{3}{2} NkT \right] = Nk \left[ \ln \frac{V}{N\lambda^3} + \frac{5}{2} \right] \checkmark
$$

再用热力学路线核对 $S = -(\partial F/\partial T)$。先把 $F$ 中的 $T$ 依赖全部显式化。由 $\lambda$ 正比于 $T$ 的负二分之一次方：

$$
\ln \frac{V}{N\lambda^3} = \ln \frac{V}{N} - 3\ln h + \frac{3}{2} \ln(2\pi m k) + \frac{3}{2} \ln T \equiv A + \frac{3}{2} \ln T
$$

（$A$ 与 $T$ 无关。）于是：

$$
F = -NkT \left[ A + \frac{3}{2} \ln T + 1 \right]
$$

乘积法则求导：

$$
\frac{\partial F}{\partial T} = -Nk \left[ A + \frac{3}{2} \ln T + 1 \right] - NkT \cdot \frac{3}{2T} = -Nk \left[ A + \frac{3}{2} \ln T + \frac{5}{2} \right]
$$

$$
S = -\frac{\partial F}{\partial T} = Nk \left[ \ln \frac{V}{N\lambda^3} + \frac{5}{2} \right] \checkmark
$$

三条路线（$(U-F)/T$、$k(\ln Z + \beta U)$、$-\partial F/\partial T$）给出同一个熵，框架内部完全自洽。

> **通俗理解**：熵 = "每个粒子平均有多少格子可选"的对数，再加常数。盒子越大格子越多（$\ln V$），人越多每人分到的地盘越小（$-\ln N$），越热格子越细（$-3\ln\lambda$ 随 $T$ 增大）。

### 八、独立复算：微正则 $S = k\ln\Omega$

上面全部走的是正则路线。现在换一条完全独立的路：直接数能量壳层里的微观态数 $\Omega(E)$，用 $S = k\ln\Omega$ 算熵，看是否落回 Sackur–Tetrode。这需要 $3N$ 维球的体积，先把它完整推出来。

#### 8.1 n 维球体积（用高斯积分技巧，不背公式）

设 $n$ 维半径 $R$ 的球表面积为 $S_n$ $R$ 的 $n-1$ 次方（$S_n$ 是单位球表面积）。考虑积分：

$$
J = \int_{\mathbb{R}^n} e^{-|\mathbf{x}|^2}\, d^n x
$$

算法一：按坐标分解，用第二节结果（$a = 1$）：

$$
J = \left( \int_{-\infty}^{\infty} e^{-x^2}\, dx \right)^n = \pi^{n/2}
$$

算法二：按球壳分解，半径 $r$ 处壳层体积 $S_n$ $r$ 的 $n-1$ 次方 $dr$：

$$
J = \int_0^{\infty} S_n\, r^{n-1} e^{-r^2}\, dr
$$

换元 $t = r^2$，$dr = dt/(2\sqrt{t})$：

$$
J = \frac{S_n}{2} \int_0^{\infty} t^{n/2-1} e^{-t}\, dt = \frac{S_n}{2}\, \Gamma\left( \frac{n}{2} \right)
$$

（最后一步是 $\Gamma$ 函数的定义。）两式相等：

$$
S_n = \frac{2\pi^{n/2}}{\Gamma(n/2)}
$$

球体积 = 表面积从 $0$ 积到 $R$：

$$
V_n(R) = \int_0^R S_n\, r^{n-1}\, dr = \frac{S_n R^n}{n} = \frac{2\pi^{n/2} R^n}{n\,\Gamma(n/2)} = \frac{\pi^{n/2} R^n}{\Gamma(n/2+1)}
$$

（用了 $\Gamma(x+1) = x\Gamma(x)$。）检验 $n = 3$：$\Gamma(5/2) = (3/2)(1/2)\sqrt{\pi} = 3\sqrt{\pi}/4$，得 $V_3 = 4\pi R^3/3$，正是普通球体积。

#### 8.2 数态

能量不超过 $E$ 的相空间区域：坐标随便跑（贡献 $V$ 的 $N$ 次方），动量被限制在：

$$
\sum_{i=1}^{3N} p_i^2 \le 2mE
$$

这是 $3N$ 维动量空间中半径 $\sqrt{2mE}$ 的实心球。所以能量不超过 $E$ 的总态数：

$$
\Sigma(E) = \frac{V^N}{N!\,h^{3N}} \cdot \frac{\pi^{3N/2} (2mE)^{3N/2}}{\Gamma(3N/2+1)} = \frac{V^N}{N!\,\Gamma(3N/2+1)} \left( \frac{2\pi m E}{h^2} \right)^{3N/2}
$$

壳层 $[E, E+\Delta E]$ 内的态数（$\Omega$ 是态密度）：

$$
\Omega(E)\,\Delta E = \frac{d\Sigma}{dE}\,\Delta E = \Sigma(E) \cdot \frac{3N}{2} \frac{\Delta E}{E}
$$

取对数：

$$
\ln \left[ \Omega(E)\Delta E \right] = \ln \Sigma(E) + \ln \frac{3N\,\Delta E}{2E}
$$

第二项是 $O(\ln N)$，而第一项正比于 $N$（马上看到）。热力学极限下除以 $N$ 后修正消失——用球体积还是球壳算熵，结果一样（这也说明熵对 $\Delta E$ 的选取不敏感）。以下就用 $\ln\Sigma$ 代替 $\ln\Omega$。

#### 8.3 取对数 + 斯特林，逐项展开

$$
\ln\Sigma = N\ln V - \ln N! + \frac{3N}{2}\ln\frac{2\pi mE}{h^2} - \ln\Gamma\left(\frac{3N}{2}+1\right)
$$

两处斯特林（$\ln\Gamma(x+1) \approx x\ln x - x$，$x = 3N/2 \gg 1$）：

$$
\ln N! = N\ln N - N
$$

$$
\ln\Gamma\left(\frac{3N}{2}+1\right) = \frac{3N}{2}\ln\frac{3N}{2} - \frac{3N}{2}
$$

代入：

$$
\ln\Sigma = N\ln V - N\ln N + N + \frac{3N}{2}\ln\frac{2\pi mE}{h^2} - \frac{3N}{2}\ln\frac{3N}{2} + \frac{3N}{2}
$$

合并：第一、二项合成 $N\ln(V/N)$；两个对数项合成 $(3N/2)\ln(4\pi mE/3Nh^2)$；常数项 $N + 3N/2 = 5N/2$：

$$
S = k\ln\Omega = Nk\left[\ln\frac{V}{N} + \frac{3}{2}\ln\frac{4\pi mE}{3Nh^2} + \frac{5}{2}\right]
$$

#### 8.4 代入 $E = U$，对表

微正则自己的温度定义先自检：

$$
\frac{1}{T} = \frac{\partial S}{\partial E} = Nk\cdot\frac{3}{2}\cdot\frac{1}{E} \implies E = \frac{3}{2}NkT\ \checkmark
$$

与正则的 U 一致。把 $E = (3/2)NkT$ 代入对数内部：

$$
\frac{4\pi mE}{3Nh^2} = \frac{4\pi m}{3Nh^2}\cdot\frac{3}{2}NkT = \frac{2\pi mkT}{h^2} = \frac{1}{\lambda^2}
$$

于是：

$$
\frac{3}{2}\ln\frac{1}{\lambda^2} = -3\ln\lambda
$$

$$
S = Nk\left[\ln\frac{V}{N\lambda^3} + \frac{5}{2}\right]
$$

与第七节正则路线的 **Sackur–Tetrode** 逐字相同。两条独立路线（正则求导 **vs** 微正则数态）在热力学极限下精确会师——这就是第 8 式 $S = k\ln\Omega$ 与第 7 式等价性的实弹验证。

### 九、两个收尾检验

#### 9.1 能量涨落：那根"针"有多细

$$
\langle(\Delta E)^2\rangle = kT^2 C_V = kT^2\cdot\frac{3}{2}Nk = \frac{3}{2}N(kT)^2
$$

$$
\frac{\sigma_E}{U} = \frac{\sqrt{3N/2}\ kT}{(3/2)NkT} = \sqrt{\frac{2}{3N}}
$$

$N = 10^{23}$ 时约 $2.6\times10^{-12}$。正则气体的能量确实是一根扎在 U 上的针，第八节两条路线能对上正是靠这个。

#### 9.2 $N!$ 的必要性：吉布斯佯谬现场演示

假如没有 $N!$，则 $\ln Z = N\ln(V/\lambda^3)$，重复第七节得：

$$
S_{\text{错}} = Nk\left[\ln\frac{V}{\lambda^3} + \frac{3}{2}\right]
$$

把系统加倍（$N \to 2N$，$V \to 2V$，T 不变），广延量应满足 $S(2N, 2V) = 2S(N, V)$。检验：

$$
S_{\text{错}}(2N, 2V) = 2Nk\left[\ln\frac{2V}{\lambda^3} + \frac{3}{2}\right] = 2S_{\text{错}}(N, V) + 2Nk\ln 2
$$

凭空多出 **$2Nk\ln 2$**——同种气体和自己"混合"竟然产生混合熵，这就是吉布斯佯谬。而正确公式里是 $\ln(V/N)$：V、N 同时加倍时它是强度量、纹丝不动，S 严格加倍。**$N!$ 不是装饰，是熵广延性的保命符。**

适用条件顺带明确：经典近似要求 $n\lambda^3 \ll 1$（格子远多于人，量子简并不可见）。此时 $\mu = kT\ln(n\lambda^3)$ 小于 0；当 $n\lambda^3$ 趋近 1，$\lambda$ 逼近粒子间距，玻色/费米统计接管，本套经典公式失效。

### 十、拓展：重力场中的气柱（Lecture 13 练习 3）

题目：截面积 A、高 H 的气柱处在重力场中，温度 T，N 个分子。求内能与热容。

第一步：单粒子配分函数。能量 $\varepsilon = p^2/2m + mgz$，坐标积分里水平方向给 A，竖直方向带玻耳兹曼权重：

$$
Z_1 = \frac{1}{h^3}\int e^{-\beta p^2/2m}\,d^3p \int_0^H e^{-\beta mgz}\,dz\cdot A = \frac{A}{\lambda^3}\cdot\frac{1 - e^{-\beta mgH}}{\beta mg}
$$

（动量积分是本部分第二节的老结果 $(2\pi m/\beta)^{3/2}/h^3 = 1/\lambda^3$；竖直积分是初等指数积分。）记 $x \equiv \beta mgH = mgH/(kT)$：

$$
\ln Z_1 = \ln\frac{A}{\lambda^3} - \ln(\beta mg) + \ln\left(1 - e^{-x}\right)
$$

第二步：内能，逐项求导。$\lambda^3 \propto \beta^{3/2}$ 贡献 $(3/2)NkT$；$-\ln\beta$ 贡献 $NkT$；最后一项：

$$
\frac{\partial}{\partial\beta}\ln\left(1 - e^{-\beta mgH}\right) = \frac{mgH\,e^{-x}}{1 - e^{-x}} = \frac{mgH}{e^x - 1}
$$

合并（$U = -N\partial_\beta \ln Z_1$）：

$$
\boxed{U = \frac{5}{2}NkT - \frac{NmgH}{e^x - 1},\qquad x = \frac{mgH}{kT}}
$$

第三步：热容。$dx/dT = -x/T$，对第二项链式求导：

$$
C_V = \frac{dU}{dT} = \frac{5}{2}Nk - Nk\,\frac{x^2 e^x}{\left(e^x - 1\right)^2}
$$

第四步：两个极限的物理核对。弱重力/高温 $x \ll 1$：展开 $e^x - 1 \approx x + x^2/2$，

$$
\frac{NmgH}{e^x - 1} \approx \frac{NmgH}{x}\left(1 - \frac{x}{2}\right) = NkT - \frac{NmgH}{2}
$$

$$
U \approx \frac{3}{2}NkT + \frac{NmgH}{2},\qquad C_V \approx \frac{3}{2}Nk
$$

气柱近似均匀，质心在 $H/2$，势能就是 $NmgH/2$ ✓。强重力/低温 $x \gg 1$：第二项指数消失，

$$
U \to \frac{5}{2}NkT,\qquad C_V \to \frac{5}{2}Nk
$$

分子被压在底部形成"指数大气" $n(z) \propto e^{-mgz/kT}$（玻耳兹曼分布的直接展示），平均高度 $\langle z\rangle = kT/mg$，势能贡献 $NkT$——动能 $(3/2)NkT$ + 势能 $NkT$ = $(5/2)NkT$ ✓。重力场像给系统加了一个"势能口袋"，它的高度由温度自己决定。

> **通俗理解**：重力把气体往下摁，温度把气体往上摊。摁赢了（$x$ 大），气体贴地形成一层"指数雾"，雾的厚度 $kT/mg$ 随温度线性长高——势能口袋也按 $kT$ 领钱；摊赢了（$x$ 小），气体均匀充满整个柱子，势能就是普通的"重心在中间"。内能公式把这场拔河的两个结局都写在里面。

### 结果总表

| 量 | 结果 | 用到的公式 |
| --- | --- | --- |
| Z | $V^N/(N!\lambda^{3N})$，$\lambda = h/\sqrt{2\pi mkT}$ | 第 1 式（高斯积分 + 斯特林） |
| U | $(3/2)NkT$ | 第 3 式 |
| F | $-NkT[\ln(V/N\lambda^3) + 1]$ | 第 4 式 |
| p | $NkT/V$（理想气体方程） | 第 5 式 |
| μ | $kT\ln(n\lambda^3)$，小于 0 | 第 6 式（导数与差分双重核对） |
| S | $Nk[\ln(V/N\lambda^3) + 5/2]$（Sackur–Tetrode） | 第 7 式，三种算法互验 |
| S（独立路线） | $k\ln\Omega$，$3N$ 维球壳数态 $\to$ 同一公式 | 第 8 式 |

整套框架在理想气体上全链路通过：一个高斯积分 + 一次斯特林，八个公式全部兑现，且正则/微正则两条独立路线给出同一个熵。

## 第三部分　能量均分定理、维里定理与速度分布的普适性

> **本部分主线**：对任意经典哈密顿量，只要某个变量以平方项出现、且系数与该变量无关，这个平方项的平均能量就恰好是 $kT/2$。证明工具只有一个：**分部积分 + 边界项为零**（第一、二节）。第三节应用到平方项，第四节点自由度并引出量子冻结。第五节把广义均分定理对全部坐标求和，得到**维里定理**——非理想气体的入口；第六节证明动量因子与坐标因子在正则权重中分离，**任何经典系统的速度分布都是麦克斯韦分布**，与相互作用无关。

### 一、设定：哈密顿量的平方项分解

把系统的哈密顿量按笔记的写法分解（$a_i$、$b_i$ 是系数，$H'$ 是其余部分）：

$$
H(p,q) = \sum_i a_i\,p_i^2 + \sum_i b_i\,q_i^2 + H'(p_j,q_j)
$$

条件（证明哪里用到哪条，后面会标出）：

**（1）**系数 $a_i$ 与 $p_i$ 本身无关（可以依赖其他坐标或动量）；$H'$ 不含 $p_i$。对 $q_i$ 同理。

**（2）**$a_i$ 大于 0（动能类平方项，保证无穷远处被压住）。

**（3）**经典近似成立：能级间距 $\ll kT$，求和可换成相空间积分。

目标（广义能量均分定理）：

$$
\left\langle p_i\,\frac{\partial H}{\partial p_i}\right\rangle = kT
$$

### 二、完整证明

#### 2.1 平均值的写法

正则系综中任意力学量的经典平均（第一部分的框架；配分函数前的 $1/N!h^{Nr}$ 在分子分母中相消，所以不写）：

$$
\left\langle p_i\,\frac{\partial H}{\partial p_i}\right\rangle = \frac{\displaystyle\int p_i\,\frac{\partial H}{\partial p_i}\,e^{-\beta H}\,d\Omega}{\displaystyle\int e^{-\beta H}\,d\Omega}
$$

这正是笔记上那个带 $1/Z$ 的积分式。

#### 2.2 关键恒等式：把 $\partial H/\partial p_i$ 换成对指数的求导

链式法则直接给出：

$$
\frac{\partial}{\partial p_i}\,e^{-\beta H} = -\beta\,\frac{\partial H}{\partial p_i}\,e^{-\beta H}
$$

移项（这是整个证明的支点）：

$$
\frac{\partial H}{\partial p_i}\,e^{-\beta H} = -\frac{1}{\beta}\,\frac{\partial}{\partial p_i}\left(e^{-\beta H}\right)
$$

#### 2.3 只盯 $p_i$ 那一个积分：分部积分

其余 $2Nr-1$ 个积分变量都是"旁观者"，先单独处理 $p_i$ 的积分（笔记中"仅考虑"框住的那一步）。代入恒等式：

$$
\int_{-\infty}^{\infty} p_i\,\frac{\partial H}{\partial p_i}\,e^{-\beta H}\,dp_i = -\frac{1}{\beta}\int_{-\infty}^{\infty} p_i\,\frac{\partial}{\partial p_i}\left(e^{-\beta H}\right)dp_i
$$

分部积分，取 $u = p_i$，$dv = \partial(e^{-\beta H})/\partial p_i\,dp_i$，则 $du = dp_i$，$v = e^{-\beta H}$：

$$
\int_{-\infty}^{\infty} p_i\,\frac{\partial}{\partial p_i}\left(e^{-\beta H}\right)dp_i = \left[p_i\,e^{-\beta H}\right]_{-\infty}^{+\infty} - \int_{-\infty}^{\infty} e^{-\beta H}\,dp_i
$$

边界项为零（条件 **2** 在此用上）：当 $|p_i| \to \infty$ 时，H 中含有 $a_i\,p_i^2$ 项且 $a_i$ 大于 0，其余部分不含 $p_i$，所以 $e^{-\beta H}$ 至多按 e 的负 $\beta a_i\,p_i^2$ 次方（高斯）衰减，压死 $p_i$ 的线性增长：

$$
\lim_{|p_i|\to\infty} p_i\,e^{-\beta H} = 0 \implies \left[p_i\,e^{-\beta H}\right]_{-\infty}^{+\infty} = 0
$$

（笔记里写的"边"就是这个边界项；规范的写法是 $p_i\,e^{-\beta H}$ 在 $\pm\infty$ 处取零，前面带系数 $-1/\beta$。）于是：

$$
\int_{-\infty}^{\infty} p_i\,\frac{\partial H}{\partial p_i}\,e^{-\beta H}\,dp_i = -\frac{1}{\beta}\left(0 - \int_{-\infty}^{\infty} e^{-\beta H}\,dp_i\right) = \frac{1}{\beta}\int_{-\infty}^{\infty} e^{-\beta H}\,dp_i
$$

#### 2.4 放回全积分，收尾

把 $p_i$ 积分的结果放回分子，其余变量的积分原样拼回：

$$
\int p_i\,\frac{\partial H}{\partial p_i}\,e^{-\beta H}\,d\Omega = \frac{1}{\beta}\int e^{-\beta H}\,d\Omega
$$

分子恰好是分母的 $1/\beta$ 倍：

$$
\left\langle p_i\,\frac{\partial H}{\partial p_i}\right\rangle = \frac{1}{\beta} = \boxed{kT}
$$

对 $q_i$ 完全同样的证明（条件换成 $b_i$ 与 $q_i$ 无关、边界处势能压住）给出 $\langle q_i\,\partial H/\partial q_i\rangle = kT$。更一般地，对任意相空间变量 $x_i$（p 或 q 均可），同一套分部积分给出：

$$
\left\langle x_i\,\frac{\partial H}{\partial x_j}\right\rangle = \delta_{ij}\,kT
$$

> **通俗理解**：分部积分干的事是"把求导从指数身上转移到 $p_i$ 身上"。转移过程中甩出的边界项，被高斯因子在无穷远处摁死；剩下的那一项恰好是归一化积分本身。所以答案与 H 的具体细节无关——只要无穷远处压得住，就必得 $kT$。这就是"均分"如此普适的原因。

### 三、应用到平方项：每个二次项 ½kT

由条件（1），$a_i$ 与 $H'$ 都不含 $p_i$，对分解式求导只剩自己那一项：

$$
\frac{\partial H}{\partial p_i} = 2a_i\,p_i
$$

代入广义均分定理：

$$
\langle p_i\cdot 2a_i p_i\rangle = \left\langle 2a_i\,p_i^2\right\rangle = kT
$$

两边除以 **2**：

$$
\boxed{\langle a_i p_i^2\rangle = \frac{1}{2}kT}
$$

同理，对坐标平方项：

$$
\langle b_i q_i^2\rangle = \frac{1}{2}kT
$$

结论：哈密顿量中每一个独立的平方项，平均分到 **$kT/2$** 的能量。这正是笔记最后两行（$\langle 2a_i p_i^2\rangle = kT$ 与 $\langle a_i p_i^2\rangle = \frac{1}{2}kT$）以及 $H$ 分解式下方那些 $\frac{1}{2}kT$ 标注的含义。

> **通俗理解**：温度是"热运动预算"，每个二次型"储物口袋"（一个方向的动能、一个弹簧的势能……）都无权多占，一律平分 $kT/2$。口袋的形状（系数 $a_i$、$b_i$）不影响份额——质量大的粒子口袋深，但分到的钱一样多，所以速度反而小。

### 四、清点自由度：单原子、双原子与量子冻结

单原子理想气体：$H$ 只有 **$3N$** 个动能平方项，直接清点：

$$
U = 3N\cdot\frac{1}{2}kT = \frac{3}{2}NkT
$$

与第二部分从高斯积分硬算的结果完全一致——均分定理是那条路的快捷方式。

双原子分子（经典极限下）：平动 **3** 个平方项 + 转动 **2** 个平方项（绕两个垂直轴）+ 振动 **2** 个平方项（动能一个、势能一个），共 **7** 个：

$$
U = \frac{7}{2}NkT, \qquad C_V = \frac{7}{2}Nk
$$

量子冻结：均分定理的前提是经典近似（能级间距 $\ll kT$）。转动能级间距对应**几十 K**，振动能级间距对应**几千 K**，所以温度升高时 $C_V$ 走"阶梯"：低温只有平动 **$(3/2)Nk$**，室温解锁转动 **$(5/2)Nk$**，高温才解锁振动 **$(7/2)Nk$**。自由度不是"不存在"，而是被量子效应"冻住"了——均分定理只对解冻的口袋发钱。

### 五、维里定理：非理想气体的入口

第二节的广义均分定理 $\langle x_i\,\partial H/\partial x_j\rangle = \delta_{ij}kT$ 对坐标也成立。对全部 **$3N$** 个坐标求和：

$$
\sum_{i=1}^{3N}\left\langle q_i\frac{\partial H}{\partial q_i}\right\rangle = 3NkT
$$

哈密顿方程给 **$\partial H/\partial q_i = -\dot{p}_i = -F_i$**（力），所以（写成矢量形式）：

$$
\sum_{i=1}^{N}\langle\mathbf{r}_i\cdot\mathbf{F}_i\rangle = -3NkT
$$

力分两部分：器壁的约束力 + 分子间作用力。**器壁部分**：分子对壁的压强是 $p$，壁对分子的反作用力沿内法向，作用在壁面元 $dA$ 上为 $-p\,\hat{\mathbf{n}}\,dA$。把求和换成壁面积分，再用高斯定理（**$\nabla\cdot\mathbf{r} = 3$**）：

$$
\sum_i\langle\mathbf{r}_i\cdot\mathbf{F}_i^{\text{壁}}\rangle = -\oint p\,\mathbf{r}\cdot\hat{\mathbf{n}}\,dA = -p\int_V\nabla\cdot\mathbf{r}\,dV = -3pV
$$

代回：

$$
-3pV + \left\langle\sum_i\mathbf{r}_i\cdot\mathbf{F}_i^{\text{间}}\right\rangle = -3NkT
$$

$$
\boxed{pV = NkT + \frac{1}{3}\left\langle\sum_i\mathbf{r}_i\cdot\mathbf{F}_i^{\text{间}}\right\rangle}
$$

这就是**维里定理**（克劳修斯）：理想气体无分子间力，第二项为零，回到 **$pV = NkT$**。**对势情形**：分子间力成对出现（牛顿第三定律 **$\mathbf{F}_{ji} = -\mathbf{F}_{ij}$**），逐对合并：

$$
\mathbf{r}_i\cdot\mathbf{F}_{ij} + \mathbf{r}_j\cdot\mathbf{F}_{ji} = (\mathbf{r}_i - \mathbf{r}_j)\cdot\mathbf{F}_{ij} = \mathbf{r}_{ij}\cdot\mathbf{F}_{ij}
$$

中心对势 **$\varphi(r)$** 给力 **$\mathbf{F}_{ij} = -\varphi'(r_{ij})\,\hat{\mathbf{r}}_{ij}$**，于是：

$$
pV = NkT - \frac{1}{3}\left\langle\sum_{i<j} r_{ij}\,\varphi'(r_{ij})\right\rangle
$$

分子动力学模拟就是用这个公式从轨迹算力压强的；对第二项做系综平均的密度展开，得到实际气体的位力展开（相互作用系统部分）。吸引为主时 **$\varphi' > 0$**、第二项为负——压强低于理想值，这正是范德瓦尔斯修正的微观来源。

> **通俗理解**：均分定理说"每个坐标口袋领 $kT$"，把 $3N$ 个口袋的账合起来，左边是"力×位置"的总账（维里），右边是 $3NkT$。器壁那份账恰好等于 $-3pV$，剩下的就是分子间力的账——理想气体两讫，实际气体多一笔"人情往来"（吸引减压强、排斥加压强）。一条恒等式把宏观压强和微观作用力焊在一起。

### 六、实际气体的速度分布仍是麦克斯韦分布

**问题**：有相互作用时，麦克斯韦分布还成立吗？答案出人意料地干净：**成立**（课件第 **17** 页，汪志诚习题 **9.7**）。

**证明**：一般哈密顿量动能与势能分离：

$$
H = \sum_{i=1}^{N}\frac{p_i^2}{2m} + U(\mathbf{q}_1,\dots,\mathbf{q}_N)
$$

正则权重因此因子化——动量因子与坐标因子之积，动量因子又是各分子因子之积：

$$
e^{-\beta H} = \left(\prod_{i=1}^{N}e^{-\beta p_i^2/2m}\right)\cdot e^{-\beta U(\mathbf{q})}
$$

求分子 **1** 的动量边缘分布：把其余 **$N-1$** 个分子的动量和**全部**坐标积掉。坐标积分（位形积分）与分子 **1** 的动量无关，其余动量积分各自独立，全部变成公共常数：

$$
P(\mathbf{p}_1) \propto e^{-\beta p_1^2/2m}\underbrace{\left[\prod_{i\ge 2}\int e^{-\beta p_i^2/2m}\,d^3p_i\right]\int e^{-\beta U}\,d^{3N}q}_{\text{与 }\mathbf{p}_1\text{ 无关}} \propto e^{-\beta p_1^2/2m}
$$

归一化后就是麦克斯韦分布，**与 $U$ 的具体形式完全无关**。三个推论：

（**1**）任何经典系统（气体、液体、固体）每个动量平方项的平均都是 $\frac{1}{2}kT$——均分定理对动能部分无条件成立（第二节的证明也没用到 $U$ 的形式）。

（**2**）分子动力学模拟用动能定义温度 **$T = 2\langle E_k\rangle/(3Nk)$**，依据就在这里：哪怕势能面复杂到算不动，动量分布永远是那个高斯。

（**3**）相互作用只改变坐标的分布——结构、关联、相变全在位形积分里。这就是为什么相互作用系统的理论都围着位形积分转。

> **通俗理解**：相互作用是"位置的游戏"：谁挨着谁、谁吸引谁，都写在势能里。但速度账户和位置账户在玻耳兹曼因子里是两本独立的账——不管位置那边玩得多花，速度这边永远按麦克斯韦的规矩发钱。所以测温度看动能就够了，这也是模拟物理学家的定心丸。

## 第四部分　麦克斯韦分布与泻流

> **本部分主线**：先从正则分布推出麦克斯韦速度分布（第一节），积掉方向得速率分布与三个特征速率（第二节），顺手做完二维气体（第三节）；再在器壁上开小孔，算泻流通量 $\Gamma = p/\sqrt{2\pi mkT}$（第四节），讨论泻流分子束的 $v$ 加权统计（第五节，平均能量 $2kT$ 两条独立路线），以及 Graham 定律与漏气指数衰减（第六节）；最后用碰壁数做数值例——为什么表面科学必须超高真空（第七节）。

### 一、从正则分布到麦克斯韦速度分布

第一部分已证：单个微观态的概率正比于 **$e$** 的负 **$\beta E$** 次方。理想气体无相互作用，单粒子能量就是动能，用 **$p = mv$** 换到速度变量：

$$
f_3(\mathbf{v})\,d^3v = C\,e^{-\beta m v^2/2}\,d^3v, \qquad v^2 = v_x^2 + v_y^2 + v_z^2
$$

定归一化常数 **$C$**：三个方向各自是第二部分证过的高斯积分（$a = \beta m/2$）：

$$
\int_{-\infty}^{\infty}e^{-\beta m v_x^2/2}\,dv_x = \sqrt{\frac{2\pi}{\beta m}}
$$

三个方向相乘，要求总积分为 **1**：

$$
C\left(\sqrt{\frac{2\pi}{\beta m}}\right)^3 = 1 \implies C = \left(\frac{\beta m}{2\pi}\right)^{3/2}
$$

这就是麦克斯韦速度分布：

$$
f_3(\mathbf{v}) = \left(\frac{\beta m}{2\pi}\right)^{3/2}e^{-\beta m v^2/2}
$$

一维边缘分布：只关心 $v_x$，把 $v_y$、$v_z$ 积掉（各贡献一个归一化好的高斯积分，等于 **1**）：

$$
f_1(v_x) = \sqrt{\frac{\beta m}{2\pi}}\,e^{-\beta m v_x^2/2}
$$

### 二、麦克斯韦速率分布与三个特征速率

从速度分布到速率分布。上一节已从正则分布推出麦克斯韦速度分布：

$$
f_3(\mathbf{v}) = \left(\frac{m}{2\pi kT}\right)^{3/2}e^{-m v^2/2kT}
$$

只问速率大小、不问方向时，把方向积掉。球坐标下 **$d^3v = v^2\sin\theta\,dv\,d\theta\,d\varphi$**，角度部分积分给 **$4\pi$**：

$$
F(v)\,dv = 4\pi\left(\frac{m}{2\pi kT}\right)^{3/2}v^2 e^{-m v^2/2kT}\,dv
$$

记 **$a \equiv m/(2kT)$**。后面反复用到三个半区积分，全部从第二部分的高斯积分 **$I(a) = \sqrt{\pi/a}$** 对参数 **$a$** 求导生成（求导打在参数上，指数掉下一个 **$-x^2$**）：

$$
\int_0^\infty v^2 e^{-a v^2}\,dv = \frac{1}{2}\left(-\frac{d}{da}\right)\sqrt{\frac{\pi}{a}} = \frac{\sqrt{\pi}}{4}a^{-3/2}
$$

$$
\int_0^\infty v^4 e^{-a v^2}\,dv = \frac{1}{2}\left(-\frac{d}{da}\right)\frac{\sqrt{\pi}}{2}a^{-3/2} = \frac{3\sqrt{\pi}}{8}a^{-5/2}
$$

（第一式用了全区间积分的一半；第二式再求一次导。另有换元 **$u = v^2$** 直接得到的两个：**$\int_0^\infty v e^{-av^2}\,dv = 1/(2a)$**，**$\int_0^\infty v^3 e^{-av^2}\,dv = 1/(2a^2)$**，**$\int_0^\infty v^5 e^{-av^2}\,dv = 1/a^3$**。）

归一化自检：**$4\pi(m/2\pi kT)^{3/2}\cdot\sqrt{\pi}/4\cdot a^{-3/2} = 4\pi\cdot(a/\pi)^{3/2}\cdot\sqrt{\pi}/(4a^{3/2}) = 1$** ✓。

最概然速率 **$v_p$**：$F(v)$ 的峰位。对 **$v^2 e^{-av^2}$** 求导（乘积法则）：

$$
\frac{d}{dv}\left(v^2 e^{-a v^2}\right) = (2v - 2av^3)e^{-a v^2} = 0 \implies v_p = \frac{1}{\sqrt{a}} = \sqrt{\frac{2kT}{m}}
$$

平均速率 **$\langle v\rangle$**：用速率分布加权平均（两个积分上面都已给出：**$\int_0^\infty v^3 e^{-av^2}dv = 1/(2a^2)$**，**$\int_0^\infty v^2 e^{-av^2}dv = (\sqrt{\pi}/4)a^{-3/2}$**）：

$$
\langle v\rangle = \frac{\int_0^\infty v^3 e^{-a v^2}\,dv}{\int_0^\infty v^2 e^{-a v^2}\,dv} = \frac{1/(2a^2)}{(\sqrt{\pi}/4)a^{-3/2}} = \frac{2}{\sqrt{\pi a}} = \sqrt{\frac{8kT}{\pi m}}
$$

方均根速率 **$v_{\mathrm{rms}}$**：先算 **$\langle v^2\rangle$**：

$$
\langle v^2\rangle = \frac{\int_0^\infty v^4 e^{-a v^2}\,dv}{\int_0^\infty v^2 e^{-a v^2}\,dv} = \frac{3\sqrt{\pi}/8}{\sqrt{\pi}/4}a^{-1} = \frac{3}{2a} = \frac{3kT}{m}
$$

$$
v_{\mathrm{rms}} = \sqrt{\langle v^2\rangle} = \sqrt{\frac{3kT}{m}}
$$

独立核对：能量均分（第三部分）给 **$\frac{1}{2}m\langle v^2\rangle = (3/2)kT$**，同一结果 ✓。三个速率排序（公共因子 **$\sqrt{kT/m}$**）：

$$
v_p : \langle v\rangle : v_{\mathrm{rms}} = \sqrt{2} : \sqrt{8/\pi} : \sqrt{3} \approx 1.414 : 1.596 : 1.732
$$

速率分布不对称（高速尾巴长），所以平均值被尾巴拉得比峰位高，方均根再高一层。

数值例（**0 ℃** 氮气）：**$m = 28.0\times1.66\times10^{-27}\ \mathrm{kg} = 4.65\times10^{-26}\ \mathrm{kg}$**，**$T = 273\ \mathrm{K}$**，**$kT = 3.77\times10^{-21}\ \mathrm{J}$**：

$$
v_p \approx 403\ \mathrm{m/s}, \qquad \langle v\rangle \approx 454\ \mathrm{m/s}, \qquad v_{\mathrm{rms}} \approx 493\ \mathrm{m/s}
$$

室温气体分子以喷气式客机的速度乱飞——只是方向杂乱、平均位移为零。

实验验证简史（课件第 **5** 页）：施特恩（**1920**，旋转装置测银原子束平均速率）、蔡特曼（**1931**，旋转圆筒沉积法测铋）、葛正权（**1934**，改进蔡特曼法）、米勒与库什（**1955**，螺旋槽速度选择器测钾、铊，与理论精确符合）。注意分子束里的速率分布带 **$v$** 权重、比容器内偏快——第五节专门算。

> **通俗理解**：速率分布像一场马拉松的完赛时间分布——有个最常见成绩（$v_p$），平均成绩被慢尾巴拖高一点（$\langle v\rangle$），而"能量视角"的平均（$v_{\mathrm{rms}}$）对快者加权更重、再高一点。三个速率不是三个矛盾的答案，是同一分布的三种问法。

### 三、练习：二维气体（Lecture 13 练习 2）

题目：表面活性物质分子在液面上作二维自由运动。求速度分布、速率分布与三个特征速率。

**第一步：速度分布。**能量只有两个方向的动能，正则权重 $e^{-\beta m(v_x^2+v_y^2)/2}$，归一化是两个一维高斯（第二部分）之积：

$$
f_2(\mathbf{v}) = C\,e^{-m(v_x^2+v_y^2)/2kT}, \qquad C\left(\sqrt{\frac{2\pi kT}{m}}\right)^2 = 1 \implies C = \frac{m}{2\pi kT}
$$

**第二步：速率分布。**二维极坐标面积元 **$d^2v = 2\pi v\,dv$**（对比三维的 **$4\pi v^2\,dv$**）：

$$
F_2(v) = \frac{m}{2\pi kT}\cdot 2\pi v\,e^{-av^2} = 2a\,v\,e^{-av^2}, \qquad a = \frac{m}{2kT}
$$

归一化：**$2a\cdot 1/(2a) = 1$** ✓。**第三步：最概然速率。**

$$
\frac{d}{dv}\left(v e^{-av^2}\right) = \left(1 - 2av^2\right)e^{-av^2} = 0 \implies v_p = \frac{1}{\sqrt{2a}} = \sqrt{\frac{kT}{m}}
$$

**第四步：平均速率。**

$$
\langle v\rangle = \frac{\displaystyle\int_0^\infty v^2 e^{-av^2}\,dv}{\displaystyle\int_0^\infty v e^{-av^2}\,dv} = \frac{\sqrt{\pi}/4\cdot a^{-3/2}}{1/(2a)} = \frac{\sqrt{\pi}}{2\sqrt{a}} = \sqrt{\frac{\pi kT}{2m}}
$$

**第五步：方均根速率。**

$$
\langle v^2\rangle = \frac{\displaystyle\int_0^\infty v^3 e^{-av^2}\,dv}{\displaystyle\int_0^\infty v e^{-av^2}\,dv} = \frac{1/(2a^2)}{1/(2a)} = \frac{1}{a} = \frac{2kT}{m} \implies v_{\mathrm{rms}} = \sqrt{\frac{2kT}{m}}
$$

核对均分定理：**$\tfrac{1}{2}m\langle v^2\rangle = kT = 2\times\tfrac{1}{2}kT$**，两个平方项各分一半 ✓。与三维对照：

| 量 | 二维 | 三维 |
| --- | --- | --- |
| 速率分布形状 | $v\,e^{-av^2}$ | $v^2\,e^{-av^2}$ |
| $v_p$ | $\sqrt{kT/m}$ | $\sqrt{2kT/m}$ |
| $\langle v\rangle$ | $\sqrt{\pi kT/2m}$ | $\sqrt{8kT/\pi m}$ |
| $v_{\mathrm{rms}}$ | $\sqrt{2kT/m}$ | $\sqrt{3kT/m}$ |

> **通俗理解**：液面上的分子只在"广场"里跑，不进"楼"。自由度少一个，速率分布的幂次就低一阶（$v$ 而不是 $v^2$），特征速率整体小一截——但每个方向分到的 $\tfrac{1}{2}kT$ 一分不少，均分定理按"口袋"数发钱，不管广场还是大楼。

### 四、泻流：$\Gamma = p/\sqrt{2\pi mkT}$ 的完整计算

#### 4.1 物理设定与泻流条件

体积 $V$ 的容器内有 $N$ 个分子的理想气体（数密度 $n = N/V$），壁上开面积为 $A$ 的小孔，孔外是真空。成立条件：

（1）孔径 $\ll$ 平均自由程（**Knudsen 条件**）：分子是"一个一个独立溜出去"的，不是成群涌出的流体——这才叫泻流而不是喷流。

（2）孔足够小，漏出缓慢，容器内部始终维持平衡态，麦克斯韦分布随时适用。

（3）壁薄，分子穿孔不碰壁。

#### 4.2 泻流通量 $\Gamma$ 的完整计算

取孔面法向为 $x$ 轴。**$dt$** 时间内能穿过孔的分子，必须（i）速度朝向孔（**$v_x$** 大于 0），（ii）位于以孔为底、长为 $v_x\,dt$ 的斜柱体内。柱体体积 **$A v_x\,dt$**，其中速度在 $d^3v$ 内的分子数 **$n f_3\,d^3v\cdot A v_x\,dt$**。对 $v_x$ 大于 0 的全部速度积分，得单位时间单位面积的通量：

$$
\Gamma = n\int_{v_x>0} v_x\,f_3(\mathbf{v})\,d^3v = n\int_0^\infty v_x\,f_1(v_x)\,dv_x
$$

（$v_y$、$v_z$ 已积掉，各为 1。）代入 **$f_1$**，记 **$a = \beta m/2$**：

$$
\Gamma = n\sqrt{\frac{\beta m}{2\pi}}\int_0^\infty v_x\,e^{-av_x^2}\,dv_x
$$

**半区积分：**换元 **$u = v_x^2$，$du = 2v_x\,dv_x$**：

$$
\int_0^\infty v_x\,e^{-av_x^2}\,dv_x = \frac{1}{2}\int_0^\infty e^{-au}\,du = \frac{1}{2a} = \frac{1}{\beta m}
$$

代回：

$$
\Gamma = n\sqrt{\frac{\beta m}{2\pi}}\cdot\frac{1}{\beta m} = \frac{n}{\sqrt{2\pi\beta m}}
$$

用 $\beta = 1/(kT)$：

$$
\boxed{\Gamma = n\sqrt{\frac{kT}{2\pi m}}}
$$

这就是笔记第一行"$\Gamma = n\langle v_x\rangle$（只取正向）$\times A$"的严格版本：$\langle v_x\rangle$ 的半区平均恰好等于 $\sqrt{kT/2\pi m}$。穿过面积 $A$ 的总漏率：

$$
\frac{dN}{dt} = -\Gamma A
$$

#### 4.3 换成压强：笔记方框里的公式

第二部分已推出理想气体状态方程 $p = nkT$，即 $n = p/(kT)$。代入：

$$
\Gamma = \frac{p}{kT}\sqrt{\frac{kT}{2\pi m}} = p\cdot\frac{\sqrt{kT}}{kT}\cdot\frac{1}{\sqrt{2\pi m}} = \boxed{\frac{p}{\sqrt{2\pi mkT}}}
$$

（用了 $\sqrt{kT}/kT = 1/\sqrt{kT}$。）这正是笔记方框中的结果：泻流通量只由压强、温度、分子质量决定。同温同压下，越重的分子漏得越慢（分母 $\sqrt{m}$）。

> **通俗理解**：门口每秒挤出去多少人，取决于"人多密"（$n$）和"朝门跑得多快"（正向 $v_x$ 的平均）。换成压强语言后，同压下轻分子跑得快、补位勤，所以漏得快——氢气瓶比氮气瓶漏得快，就是这个 $\sqrt{m}$。

#### 4.4 核对：$\Gamma = \frac{1}{4}n\langle v\rangle$

教科书常写 $\Gamma = n\langle v\rangle/4$。代入第二节完整算出的平均速率 $\langle v\rangle = \sqrt{8kT/\pi m}$：

$$
\frac{1}{4}n\langle v\rangle = \frac{n}{4}\sqrt{\frac{8kT}{\pi m}} = n\sqrt{\frac{8kT}{16\pi m}} = n\sqrt{\frac{kT}{2\pi m}} = \Gamma\ \checkmark
$$

两种写法一致。因子 ¼ 的来源：½ 来自"只有一半分子朝墙跑"，另 ½ 来自"斜着跑的分子通量按 $\cos\theta$ 打折"的角度平均。

### 五、泻流分子束的统计（Lecture 13 练习 1）

**题目**：分子从小孔射出形成分子束，求束中分子的平均速率、方均根速率与平均能量。

**第一步：束中的速率分布。**第四节已说明：通量带权重 **$v_x$**（跑得快的优先出门）。把 **$v_x = v\cos\theta$** 代入并对半球方向积分（$\int\cos\theta\sin\theta\,d\theta\,d\varphi = \pi$），束中速率分布正比于 **$v\cdot F(v)$**：

$$
F_{\text{束}}(v) \propto v^3 e^{-av^2}
$$

归一化（**$\int_0^\infty v^3 e^{-av^2}\,dv = 1/(2a^2)$**）：

$$
F_{\text{束}}(v) = 2a^2\,v^3 e^{-av^2}
$$

**第二步：平均速率。**

$$
\langle v\rangle_{\text{束}} = \frac{\displaystyle\int_0^\infty v^4 e^{-av^2}\,dv}{\displaystyle\int_0^\infty v^3 e^{-av^2}\,dv} = \frac{3\sqrt{\pi}/8\cdot a^{-5/2}}{1/(2a^2)} = \frac{3\sqrt{\pi}}{4\sqrt{a}} = \frac{3\pi}{8}\,\langle v\rangle \approx 1.18\,\langle v\rangle
$$

（最后一步代入 **$\langle v\rangle = 2/\sqrt{\pi a}$** 相比。）**第三步：方均根速率。**

$$
\langle v^2\rangle_{\text{束}} = \frac{\displaystyle\int_0^\infty v^5 e^{-av^2}\,dv}{\displaystyle\int_0^\infty v^3 e^{-av^2}\,dv} = \frac{1/a^3}{1/(2a^2)} = \frac{2}{a} = \frac{4kT}{m} \implies v_{\mathrm{rms},\text{束}} = 2\sqrt{\frac{kT}{m}}
$$

**第四步：平均能量。**

$$
\langle E\rangle_{\text{束}} = \frac{1}{2}m\langle v^2\rangle_{\text{束}} = \frac{1}{2}m\cdot\frac{4kT}{m} = 2kT
$$

束中分子比容器内（$(3/2)kT$，第三部分）更热、更快——施特恩实验测的正是这个偏快的分布，分析数据必须用 $F_{\text{束}}$ 而不是 $F$。而且泻流会让剩余气体降温：快者先逃，留者变冷（蒸发制冷的微观机制同理）。

**独立核对：分量加权法。**不用速率分布，直接在速度空间按通量加权计算。把 **$v^2 = v_x^2 + v_y^2 + v_z^2$** 拆成三项：**$v_y^2$、$v_z^2$** 与通量权重 **$v_x$** 无关，各自独立平均（高斯二阶矩 **$\langle v_y^2\rangle = kT/m$**）；**$v_x^2$** 项带权重：

$$
\langle E\rangle_{\text{束}} = \frac{\displaystyle\int_{v_x>0}\frac{1}{2}mv^2\,v_x\,f_3\,d^3v}{\displaystyle\int_{v_x>0} v_x\,f_3\,d^3v}, \qquad \frac{\displaystyle\int_0^\infty v_x^3\,e^{-av_x^2}\,dv_x}{\displaystyle\int_0^\infty v_x\,e^{-av_x^2}\,dv_x} = \frac{1/(2a^2)}{1/(2a)} = \frac{1}{a} = \frac{2kT}{m}
$$

（两个积分第二、四节都已算过。）合并三项：

$$
\langle E\rangle_{\text{束}} = \frac{m}{2}\left(\frac{2kT}{m} + \frac{kT}{m} + \frac{kT}{m}\right) = 2kT\ \checkmark
$$

两条独立路线会师同一个 **2kT**。

> **通俗理解**：小孔是个"偏心采样器"：快分子单位时间撞孔次数多，被抽进分子束的概率大。所以束是容器的"快者精选集"——平均速率高 18%，平均能量从 1.5kT 涨到 2kT。做分子束实验忘了这个加权，测出来的"温度"会系统性偏高。

### 六、泻流的两个应用

#### 6.1 Graham 定律与同位素分离

同温同压下两种气体的泻流率之比：

$$
\frac{\Gamma_1}{\Gamma_2} = \sqrt{\frac{m_2}{m_1}}
$$

轻的同位素优先漏出——铀同位素分离（UF₆ 气体扩散法）的每一级分离系数就来自这个 $\sqrt{m}$，尽管单次只有约 0.4% 的差别，串级放大后可用。

#### 6.2 容器漏气：压强指数衰减

孔外真空，容器内 $N(t)$ 随时间减少。把 $\Gamma$ 的 $n$ 形式代入漏率方程，并用 $n = N/V$：

$$
\frac{dN}{dt} = -\Gamma A = -\frac{N}{V}\sqrt{\frac{kT}{2\pi m}}\,A
$$

整理成标准的一阶线性方程（$T$ 恒定）：

$$
\frac{dN}{N} = -\frac{A}{V}\sqrt{\frac{kT}{2\pi m}}\,dt
$$

两边积分（左边从 $N_0$ 到 $N$，右边从 0 到 $t$）：

$$
\ln\frac{N(t)}{N_0} = -\frac{t}{\tau}, \qquad \tau \equiv \frac{V}{A}\sqrt{\frac{2\pi m}{kT}}
$$

取指数，并用 $p \propto N$（$T$、$V$ 固定）：

$$
\boxed{p(t) = p_0\,e^{-t/\tau}}
$$

特征时间 $\tau$ 正比于 $V/A$（容器大、孔小则漏得慢）、正比于 $\sqrt{m}$（重分子漏得慢）、反比于 $\sqrt{T}$（热分子漏得快）。真空系统的检漏与抽气曲线分析用的就是这条指数。

### 七、碰壁数数值例：单分子层形成时间与超高真空

第四节推出碰壁数（与泻流通量同一公式）：

$$
\Gamma = \frac{1}{4}n\langle v\rangle = \frac{p}{\sqrt{2\pi mkT}}
$$

数值代入（**$0^\circ\mathrm{C}$、1 atm** 氮气）：

$$
\begin{aligned}
n &= \frac{p}{kT} = \frac{1.013\times10^5}{3.77\times10^{-21}} = 2.69\times10^{25}\ \mathrm{m}^{-3} \\
\Gamma &= \frac{1}{4}\times 2.69\times10^{25}\times 454 \approx 3.0\times10^{27}\ \mathrm{m}^{-2}\mathrm{s}^{-1}
\end{aligned}
$$

每平方米每秒被砸三千万亿亿次。单分子层形成时间（课件第 7 页例题）：设表面吸附位密度 $N_s \approx 10^{19}\ \mathrm{m}^{-2}$（约每平方纳米一个位），碰到干净表面的分子全部吸附，盖满一层需要：

$$
t = \frac{N_s}{\Gamma}
$$

$\Gamma \propto p$，逐个气压算（300 K 量级同一数量级）：

| 气压 | $\Gamma$ ($\mathrm{m}^{-2}\mathrm{s}^{-1}$) | 单层时间 $t$ | 场景 |
| --- | --- | --- | --- |
| 1 atm $\approx 10^5\ \mathrm{Pa}$ | $3\times10^{27}$ | $\approx 3\ \mathrm{ns}$ | 大气环境 |
| $10^{-6}\ \mathrm{Torr} \approx 1.3\times10^{-4}\ \mathrm{Pa}$ | $4\times10^{18}$ | $\approx 2.5\ \mathrm{s}$ | 普通高真空 |
| $10^{-8}\ \mathrm{Pa}$ | $3\times10^{14}$ | $\approx 9\ \mathrm{h}$ | 超高真空（UHV） |

（与课件估值 **3 ns / 约 3.5 s / 约 10 h** 同量级，差别来自 $N_s$ 与温度的取整。）**结论**：大气中干净表面几纳秒就被盖满——表面科学（XPS、STM、分子束外延）必须在 $10^{-8}$ Pa 量级的超高真空里做，才能保表面数小时干净。曝露量单位朗缪尔：**1 L = $10^{-6}$ Torr·s**，按上表约相当于一个单层的曝露（吸附系数为 1 时）。

> **通俗理解**：气体分子是永不停歇的"弹幕"。大气压下单层吸附只要 3 纳秒——你刚把表面擦干净，它已经"脏"了。真空泵的本质不是抽走空气，是给表面实验买时间：气压每降一个量级，干净时间多一个量级。

## 第五部分　少能级系统与局域磁矩

> **本部分主线**：系统层面的框架立好后，降到单粒子层次与定域系统：（1）$Z$ 什么时候能拆成单粒子 $Z_1$ 的乘积——定域 $Z_1^N$ 与非定域 $Z_1^N/N!$，原因各不相同（第一节）；（2）把系统分布边缘化，得到单粒子玻耳兹曼分布（第二节）；（3）两个最小实弹例：三能级占据（第三节）与二能级肖特基热容（第四节）；（4）局域磁矩正是 $\Delta = 2\mu B$ 的二能级系统——磁化强度与居里定律（第五节）、电子与核自旋极化度的悬殊（第六节）、绝热去磁制冷（第七节）、交换作用改变规则的铜二聚体（第八节，相互作用系统的第一瞥）。Lecture 12 练习 1–2 与 Lecture 14 练习 3 在此逐行做完。

### 一、系统配分函数与单粒子配分函数：何时可以因子化

第一部分里 $Z$ 一律对全系统微观态求和。但课件（Lecture 12 第 4、9 页）强调：实际问题常想用一个粒子的配分函数把 $Z$ 拼出来。这一步**有条件**，条件不同结论差一个 $N!$。先定义单粒子配分函数：

$$
Z_1 = \sum_l \omega_l\, e^{-\beta\varepsilon_l}
$$

其中 $\varepsilon_l$ 是**单粒子**能级，$\omega_l$ 是它的简并度——注意与第一部分的系统能级 $E_l$、系统简并度 $\Omega_l$ 区分：两个层次的"态"绝不能混。

#### 1.1 定域系统：$Z = Z_1^N$，没有 $N!$

**定域**指粒子被钉在可区分的格点上（晶体中的原子、顺磁固体中的磁矩），"格点 A 上的粒子"和"格点 B 上的粒子"**天然可分辨**——位置就是它们的身份证。设近独立（无相互作用），系统的一个微观态由每个格点粒子各处在哪个单粒子态给出：

$$
s = (l_1, l_2, \ldots, l_N), \qquad E_s = \varepsilon_{l_1} + \varepsilon_{l_2} + \cdots + \varepsilon_{l_N}
$$

代入系统配分函数，指数上的求和变成指数的乘积：

$$
Z = \sum_{l_1}\sum_{l_2}\cdots\sum_{l_N} e^{-\beta(\varepsilon_{l_1}+\cdots+\varepsilon_{l_N})} = \sum_{l_1}\sum_{l_2}\cdots\sum_{l_N} \prod_{i=1}^{N} e^{-\beta\varepsilon_{l_i}}
$$

每个求和号只打在自己那个因子上（其余因子对该求和是常数，可以提到求和号外）：

$$
Z = \left(\sum_{l_1} e^{-\beta\varepsilon_{l_1}}\right)\left(\sum_{l_2} e^{-\beta\varepsilon_{l_2}}\right)\cdots\left(\sum_{l_N} e^{-\beta\varepsilon_{l_N}}\right) = \boxed{Z_1^N}
$$

**为什么不除 $N!$？**交换两个粒子意味着交换两个格点的占据——格点可分辨，交换后是**不同的**微观态（A 处激发、B 处基态 $\neq$ A 处基态、B 处激发），本来就该分别计数。$N!$ 去重只针对"交换后是同一个态"的全同自由粒子。

#### 1.2 非定域稀薄气体：$Z = Z_1^N/N!$，经典极限下才成立

气体粒子到处跑，没有格点身份证，交换全同粒子不产生新态。第一部分第二节已用相格论证给出：

$$
Z = \frac{Z_1^N}{N!}, \qquad Z_1 = \frac{1}{h^3}\int e^{-\beta\varepsilon(p,q)}\, d^3q\, d^3p = \frac{V}{\lambda^3}
$$

**适用条件必须写清**：这个除法在经典极限（$n\lambda^3 \ll 1$，**平均占据数远小于 1**）下才精确到主导阶。严格地说，$Z_1^N$ 里"两个粒子占同一个单粒子态"的项交换后不变、不该被 $N!$ 整除——但稀薄条件下这类项占比可忽略，除法成立。当 $n\lambda^3 \to 1$，波包重叠、交换对称性接管（Lecture 9：玻色子对称、费米子反对称），必须改用玻色/费米统计逐态计数，$Z_1^N/N!$ **失效**。

#### 1.3 有相互作用：不能因子化

若哈密顿量含粒子间相互作用能，$E_s$ 不再是单粒子能量之和，指数拆不开，上面的乘积结构崩溃——只能老老实实对系统态求和（或做集团展开、平均场等近似）。三种情形对照：

| 系统类型 | 配分函数 | 关键原因 | 典型例子 |
| --- | --- | --- | --- |
| 定域近独立粒子 | $Z = Z_1^N$ | 格点可分辨，交换是新态 | 顺磁盐、晶格振子、二能级缺陷 |
| 非定域稀薄经典气体 | $Z = Z_1^N/N!$ | 全同去重；需 $n\lambda^3 \ll 1$ | 常温常压理想气体 |
| 相互作用 / 量子简并 | 不能因子化 | 能量不可加 / 交换对称性 | 真实气体、金属电子气、低温玻色气 |

> **通俗理解**：$Z_1$ 是"一个人的选择清单"。住固定宿舍（定域）时，N 个人的总方案数就是清单的 N 次方——张三住 101 李四住 102 与反过来是两种安排。住自由旅馆（气体）时房间不记名，双胞胎互换不算新方案，得除 N!；但旅馆快住满（量子简并）时，"谁跟谁挤一间"的量子规则变得重要，简单除法就不够了。

### 二、单粒子玻耳兹曼分布与平均占据数

从系统分布降维到单粒子分布（课件第 8 页；先有系统正则分布，再谈单粒子概率，顺序不能反）。以定域系统为例：问"格点 1 上的粒子处在单粒子态 l 的概率"。把其余 $N-1$ 个粒子的所有可能状态求和（边缘化）：

$$
P(\text{粒子 1 在态 } l) = \frac{\displaystyle\sum_{l_2}\cdots\sum_{l_N} e^{-\beta(\varepsilon_l+\varepsilon_{l_2}+\cdots+\varepsilon_{l_N})}}{Z_1^N} = \frac{e^{-\beta\varepsilon_l}\, Z_1^{N-1}}{Z_1^N} = \frac{e^{-\beta\varepsilon_l}}{Z_1}
$$

若能级 $\varepsilon_l$ 有 $\omega_l$ 个简并态，不问具体哪个态时乘上简并度：

$$
P_l = \frac{\omega_l\, e^{-\beta\varepsilon_l}}{Z_1}
$$

这就是**单粒子玻耳兹曼分布**。N 个粒子每个都服从它，所以能级 $l$ 上的平均粒子数：

$$
\langle n_l\rangle = N P_l = \frac{N\,\omega_l\, e^{-\beta\varepsilon_l}}{Z_1}
$$

**自检**：总粒子数守恒必须自动成立：

$$
\sum_l \langle n_l\rangle = \frac{N}{Z_1}\sum_l \omega_l e^{-\beta\varepsilon_l} = \frac{N}{Z_1}\cdot Z_1 = N\ \checkmark
$$

内能随之"掉出来"（与第一部分第 3 式同构，只是降到单粒子层次）：

$$
U = N\langle\varepsilon\rangle = \frac{N}{Z_1}\sum_l \varepsilon_l\,\omega_l\, e^{-\beta\varepsilon_l} = -N\,\frac{\partial \ln Z_1}{\partial \beta}
$$

（最后一步与第一部分第四节的求导逐字同理：$\partial Z_1/\partial\beta = -\sum_l \varepsilon_l\,\omega_l\, e^{-\beta\varepsilon_l}$。）**适用边界**：以上结果只对定域独立粒子或稀薄经典气体成立；简并量子气体的 $\langle n_l\rangle$ 要换成玻色/费米分布，不能直接套。

> **通俗理解**：先算"全班所有排座方案"（系统 Z），再问"张三坐第一排的概率"——把其他所有人的坐法全部加总抹掉，剩下的就是张三自己的玻耳兹曼权重。能级越低、简并度越大，坐的人越多；温度越高，高层座位越有人气。

### 三、实弹例一：三能级系统的平均占据（Lecture 12 例题 + 练习 1）

**题目**：单粒子能级 $0$、$\varepsilon$、$2\varepsilon$，均不简并（$\omega = 1$）。令 $x \equiv e^{-\beta\varepsilon}$，求 $Z_1$、三个占据概率与平均能量；取 $x = 1/2$、$N = 7$ 个定域粒子时给出平均占据数。

**第一步：配分函数**。三个能级各贡献一项：

$$
Z_1 = e^{-\beta\cdot 0} + e^{-\beta\varepsilon} + e^{-\beta\cdot 2\varepsilon} = 1 + x + x^2
$$

**第二步：占据概率**。逐个代入单粒子玻耳兹曼分布：

$$
P_0 = \frac{1}{1+x+x^2}, \qquad P_1 = \frac{x}{1+x+x^2}, \qquad P_2 = \frac{x^2}{1+x+x^2}
$$

**第三步：代入 $x = 1/2$**。（$x = e^{-\varepsilon/kT} = 1/2$ 对应温度 $kT = \varepsilon/\ln 2$。）

$$
Z_1 = 1 + \frac{1}{2} + \frac{1}{4} = \frac{7}{4}
$$

$$
P_0 = \frac{1}{7/4} = \frac{4}{7}, \qquad P_1 = \frac{1/2}{7/4} = \frac{2}{7}, \qquad P_2 = \frac{1/4}{7/4} = \frac{1}{7}
$$

**归一化自检**：$4/7 + 2/7 + 1/7 = 1$ ✓。$N = 7$ 个粒子的平均占据数：

$$
\langle n_0\rangle = 7\cdot\frac{4}{7} = 4, \qquad \langle n_1\rangle = 7\cdot\frac{2}{7} = 2, \qquad \langle n_2\rangle = 7\cdot\frac{1}{7} = 1
$$

正是课件上"4、2、1"的分布。**第四步：平均能量**。直接加权：

$$
\langle\varepsilon\rangle = 0\cdot\frac{4}{7} + \varepsilon\cdot\frac{2}{7} + 2\varepsilon\cdot\frac{1}{7} = \frac{4\varepsilon}{7}
$$

**第五步：用求导公式独立核对**。回到 β 的原始形式（x 里藏着 β，别被它骗了）：

$$
\frac{\partial \ln Z_1}{\partial \beta} = \frac{1}{Z_1}\frac{\partial}{\partial\beta}\left(1 + e^{-\beta\varepsilon} + e^{-2\beta\varepsilon}\right) = \frac{-\varepsilon e^{-\beta\varepsilon} - 2\varepsilon e^{-2\beta\varepsilon}}{1+x+x^2} = -\frac{\varepsilon(x+2x^2)}{1+x+x^2}
$$

$$
\langle\varepsilon\rangle = -\frac{\partial \ln Z_1}{\partial\beta} = \frac{\varepsilon(x+2x^2)}{1+x+x^2} \xrightarrow{x=1/2} \frac{\varepsilon(1/2+1/2)}{7/4} = \frac{4\varepsilon}{7}\ \checkmark
$$

两条路一致。**平均值的含义（课件特别强调）**：**4、2、1 是系综平均**，不是每次测量都出现的占据——7 个粒子的小系统瞬时占据会明显涨落，可能这次量到 5、1、1。平均值是大量重复测量的中心，不是单次结果的承诺。

> **通俗理解**：三层楼，票价 $0$、$\varepsilon$、$2\varepsilon$，"温度"决定大家手头多宽裕。$x = 1/2$ 时每上一层人数减半：4 人住底层、2 人住中层、1 人住顶层。但这是"长期平均入住率"——某一天顶层完全空着或挤了 3 个人都不奇怪。

### 四、实弹例二：二能级系统与肖特基热容（Lecture 12 练习 2）

**题目**：$N$ 个独立定域粒子，每个只有能级 $0$ 和 $\Delta$（不简并）。求 $Z$、$U$、$C_V$，并分析热容峰。物理原型：磁场中顺磁离子的两个自旋取向、晶体中的两态缺陷。

**第一步：配分函数**。定域系统（第一节），无 $N!$：

$$
Z_1 = 1 + e^{-\beta\Delta}, \qquad Z = Z_1^N = \left(1 + e^{-\beta\Delta}\right)^N
$$

**第二步：内能**，逐行求导。

$$
U = -\frac{\partial \ln Z}{\partial \beta} = -N\,\frac{\partial}{\partial\beta}\ln\left(1 + e^{-\beta\Delta}\right) = -N\cdot\frac{-\Delta e^{-\beta\Delta}}{1 + e^{-\beta\Delta}} = \frac{N\Delta\, e^{-\beta\Delta}}{1 + e^{-\beta\Delta}}
$$

分子分母同乘 $e^{\beta\Delta}$，化成标准形式：

$$
\boxed{U = \frac{N\Delta}{e^{\beta\Delta} + 1}}
$$

**极限自检**：$T \to 0$ 时 $\beta\Delta \to \infty$，分母爆炸，$U \to 0$（全体冻结在基态）；$T \to \infty$ 时 $\beta\Delta \to 0$，$e^{\beta\Delta} \to 1$，$U \to N\Delta/2$（两个能级平分秋色，各占一半）。

**第三步：热容**，链式法则逐行来。令 $x \equiv \beta\Delta = \Delta/(kT)$，则 $U = N\Delta/(e^x+1)$，且：

$$
\frac{dx}{dT} = -\frac{\Delta}{kT^2} = -\frac{x}{T}
$$

先对 x 求导（商的求导法则，分子是常数）：

$$
\frac{dU}{dx} = N\Delta\cdot\frac{d}{dx}\left(e^x + 1\right)^{-1} = -N\Delta\,\frac{e^x}{\left(e^x + 1\right)^2}
$$

链式相乘：

$$
C_V = \frac{dU}{dT} = \frac{dU}{dx}\cdot\frac{dx}{dT} = \left(-N\Delta\,\frac{e^x}{(e^x+1)^2}\right)\left(-\frac{x}{T}\right) = \frac{N\Delta x}{T}\cdot\frac{e^x}{(e^x+1)^2}
$$

用 $\Delta/T = kx$ 收尾：

$$
\boxed{C_V = Nk\,\frac{x^2 e^x}{\left(e^x + 1\right)^2}, \qquad x = \frac{\Delta}{kT}}
$$

**第四步：两端行为**。低温 $x \gg 1$：$e^x+1 \approx e^x$，

$$
C_V \approx Nk\, x^2 e^{-x} = Nk\left(\frac{\Delta}{kT}\right)^2 e^{-\Delta/kT} \to 0
$$

指数压死幂次——能隙 $\Delta$ 把热激发"冻住"（对照第三部分的量子冻结）。高温 $x \ll 1$：$e^x \approx 1$，

$$
C_V \approx Nk\,\frac{x^2}{4} \to 0
$$

两端都趋于零，中间必有极大——这就是**肖特基（Schottky）峰**。注意高温行为与谐振子（第六部分第一节）的鲜明对照：谐振子高温 $C_V \to Nk$（能量无上界，均分定理发钱），二能级系统高温 $C_V \to 0$（只有两个能级，布居饱和后再升温也吸不进能量）。

**第五步：峰位**，逐行求极值。对 $\ln C_V$ 求导更省力（ln 单调，极值点相同）：

$$
\begin{aligned}
\ln C_V &= \text{常数} + 2\ln x + x - 2\ln\left(e^x + 1\right) \\
\frac{d\ln C_V}{dx} &= \frac{2}{x} + 1 - \frac{2e^x}{e^x + 1} = 0
\end{aligned}
$$

整理后两项（通分）：

$$
1 - \frac{2e^x}{e^x+1} = \frac{e^x + 1 - 2e^x}{e^x+1} = \frac{1 - e^x}{1 + e^x} = -\tanh\frac{x}{2}
$$

（最后一步用了双曲正切的定义 $\tanh(y) = (e^{2y}-1)/(e^{2y}+1)$，取 $y = x/2$。）于是峰位条件：

$$
\frac{2}{x} = \tanh\frac{x}{2} \quad\Longleftrightarrow\quad x\tanh\frac{x}{2} = 2
$$

这是超越方程，数值解 $x^* \approx 2.40$。换算回温度：

$$
kT_{\text{峰}} = \frac{\Delta}{x^*} \approx 0.417\,\Delta, \qquad C_V^{\max} \approx 0.44\, Nk
$$

**第六步：熵**，用第 7 式核对第三定律。$S = k(\ln Z + \beta U)$：

$$
S = Nk\left[\ln\left(1 + e^{-x}\right) + \frac{x}{e^x + 1}\right]
$$

$T \to 0$（$x \to \infty$）：两项都趋于 0，$S \to 0$——基态唯一，完美符合第三定律。$T \to \infty$（$x \to 0$）：$\ln(1+1) = \ln 2$，第二项趋于 0，

$$
S \to Nk\ln 2
$$

正是"每个粒子两个等概率选择"的玻耳兹曼熵 $k\ln 2^N$。

**材料应用**：顺磁离子在晶场/磁场中的能级劈裂、玻璃与晶体中的两态缺陷，都会在低温热容上叠加一个肖特基峰。测出峰位 $T_{\text{峰}}$ 就能反推能级间距 $\Delta \approx 2.40\, kT_{\text{峰}}$——量热学成了能谱学。

> **通俗理解**：每个粒子只有"楼下/楼上"两个住处，楼梯高 $\Delta$。太冷爬不上去（$C \to 0$）；太热楼上楼下早就各住一半，再加热也挪不出新花样（$C \to 0$）。只有温度与楼梯高度"门当户对"（$kT \approx 0.42\Delta$）时，升温才能最有效地把人口从楼下搬到楼上——吸热最猛，热容冲出一个驼峰。谐振子则是一架无限层的楼梯，永远搬得动，所以高温热容不回头。

### 五、局域磁矩：磁化强度与居里定律（Lecture 14 练习 3）

**模型**：磁性离子定域在格点上、相距远、相互作用忽略（定域系统 $Z = Z_1^N$，第一节）。总角动量量子数 $1/2$，磁矩在磁场中两个取向，能量 $\mp\mu B$（平行/反平行）：

$$
Z_1 = e^{\beta\mu B} + e^{-\beta\mu B} = 2\cosh(\beta\mu B)
$$

**平均磁矩**：直接加权（平行态磁矩 $+\mu$，反平行 $-\mu$）：

$$
\langle\mu\rangle = \frac{\mu e^{\beta\mu B} - \mu e^{-\beta\mu B}}{e^{\beta\mu B} + e^{-\beta\mu B}} = \mu\tanh\left(\frac{\mu B}{kT}\right)
$$

（也可用 $\langle\mu\rangle = (1/\beta)\,\partial\ln Z_1/\partial B$ 核对：$\partial\ln 2\cosh(\beta\mu B)/\partial B = \beta\mu\tanh(\beta\mu B)$，同结果。）**磁化强度**（$n_0$ 为离子数密度）：

$$
\boxed{M = n_0\,\mu\tanh\left(\frac{\mu B}{kT}\right)}
$$

**弱场极限** $x = \mu B/kT \ll 1$：$\tanh x \approx x$，

$$
M \approx \frac{n_0\mu^2}{kT}\,B, \qquad \chi = \frac{n_0\mu^2}{kT} \propto \frac{1}{T}
$$

**居里定律**：磁化率与温度成反比（SI 单位制下 $\chi = \mu_0 n_0\mu^2/kT$，差一个真空磁导率约定）。**强场极限** $x \gg 1$：$\tanh \to 1$，$M \to n_0\mu$ 饱和——全体磁矩列队完毕。

**熵**：用第 7 式 $S = k(\ln Z + \beta U)$，$U = -N\mu B\tanh x$：

$$
S = Nk\left[\ln\left(2\cosh x\right) - x\tanh x\right], \qquad x = \frac{\mu B}{kT}
$$

**零场** $x = 0$：$S = Nk\ln 2$（每个磁矩两个等概率取向）；$x \to \infty$：$\ln 2\cosh x \approx x$、$x\tanh x \approx x$，$S \to 0$（完全极化，只剩一个态）。（整理注：原 PDF 此处误作 $\ln 2\cosh x \approx x - \ln 2$；由 $\ln(2\cosh x) = \ln(e^x + e^{-x}) \to x$ 可知应为 $\approx x$，方能与同句 $S \to 0$ 自洽。）此式与第四节肖特基熵公式等价（代入 $\Delta = 2\mu B$、把能量零点平移 $\mu B$ 即逐项相同），不再重推。**关键结构**：$S$ 只通过组合 $B/T$ 依赖外界——这是第七节绝热去磁的全部秘密。

**与第四节的连接**：这正是二能级系统（$\Delta = 2\mu B$）——磁热容就是肖特基峰，**峰位 $kT \approx 0.417\times 2\mu B$**。一个模型，两副面孔：量热看峰，磁学看 tanh。

> **通俗理解**：每个磁矩是一枚指南针，磁场想让它列队，温度想让它乱指。tanh 就是这场拔河的比分：弱场高温时混乱赢，磁化与 B/T 成正比（居里定律）；强场低温时列队赢，饱和。熵只认 B/T 这个比值——磁场翻倍与温度减半对"混乱度"的效果一模一样。

### 六、极化度：电子自旋与核自旋的悬殊

**极化度** $P \equiv \tanh(\mu B/kT)$ 就是两个布居的相对差。它只依赖 $\mu B/kT$——降温与加磁场等效。

**电子自旋**（$\mu = \mu_B = 9.274\times 10^{-24}$ J/T）：$B = 1$ T、$T = 300$ K：

$$
x = \frac{9.274\times 10^{-24}\times 1}{1.381\times 10^{-23}\times 300} = 2.24\times 10^{-3} \implies P \approx 0.22\%
$$

$1$ T、$1$ K：$x = 0.672$，$P = \tanh(0.672) \approx 59\%$；$5$ T、$1$ K：$x = 3.36$，$P \approx 99.8\%$——低温强场下电子自旋几乎完全列队。

**核自旋（质子）**：磁矩约为电子的 $1/658$（核磁子小三个量级）。$1.5$ T、$310$ K（医用 MRI 条件）：

$$
x = \frac{2.24\times 10^{-3}\times 1.5}{658}\cdot\frac{300}{310} \approx 4.9\times 10^{-6} \implies P \approx 5\times 10^{-6}
$$

$9.4$ T、$300$ K（$400$ MHz 谱仪）：$P \approx 3.2\times 10^{-5}$。**百万分之几的极化度**——NMR 信号正比于 $P$，这就是核磁共振谱仪和医用 MRI 都拼命用强磁场的原因：信号太弱，只能靠 $B$ 硬拉。动态核极化（DNP）技术则在低温下先把电子自旋极化到接近 1，再把这份高极化"转账"给核自旋，信号增强几个量级。

> **通俗理解**：极化度是"列队率"。电子磁矩大，1 T 室温就能列队千分之二；核磁矩小 658 倍，同样条件只列队百万分之五。MRI 图像的信噪比本质上是在数这百万分之几的"多余指南针"——所以磁体越做越强，或者干脆低温"作弊"（DNP）。

### 七、顺磁盐的绝热去磁：用熵制冷

**原理**：第五节已证 $S = S(B/T)$。等熵过程 $S$ 不变 $\implies$ $B/T$ 不变：

$$
\frac{B_i}{T_i} = \frac{B_f}{T_f} \implies \boxed{T_f = T_i\,\frac{B_f}{B_i}}
$$

磁场降多少倍，温度就降多少倍——降温比例与初始温度无关，一路按比例下探。

**两步操作**（课件第 15 页）：

（1）**等温磁化**：顺磁盐与热浴（液氦）接触，加磁场 $B_i$。磁矩列队、熵从 $Nk\ln 2$ 往下掉，放出的热 $Q = T_i\,\Delta S$ 排进热浴。

（2）**绝热去磁**：断开热浴，缓慢减小磁场到 $B_f$。熵不变，磁矩要重新混乱化，但重新混乱所需的能量只能从晶格振动里抽——晶格降温，$T_f = T_i B_f/B_i$。

**下限**：离子间偶极相互作用相当于一个内场 $b$，磁场降到 $b$ 以下就不再"有效去磁"，最低温度 $T_{\min} \approx T_i\cdot b/B_i$。想更冷？**换核自旋系统**：核磁矩小、内场也小，但要在核系统里达到同样的熵变化，温度得先低到电子系统的约 $1/2000$——核去磁是毫开量级的门票。1933 年吉奥克与麦克杜格尔首次用绝热去磁拿到 1 K 以下温度，开启了低温物理的磁制冷时代。

> **通俗理解**：把熵想成"混乱的存款"，存在自旋取向里。磁场是抽水机：等温时把混乱抽走倒进热浴；然后关阀门（绝热）撤抽水机，自旋要恢复混乱只能"花自己的钱"——从晶格热运动里提款，晶格账户（温度）随之缩水。B/T 是混乱度的唯一密码，所以磁场减半、温度减半，童叟无欺。

### 八、铜二聚体：交换作用改变游戏规则（Bleaney–Bowers）

**背景**（课件第 16 页）：一水合乙酸铜中两个 $\mathrm{Cu}^{2+}$（各 $S = 1/2$）靠得很近，交换作用不可忽略——第五节"独立磁矩"的前提破产。两个自旋 $1/2$ 耦合成**单重态**（$S = 0$，无磁矩，基态）与**三重态**（$S = 1$，有磁矩，高出 $\Delta$），实验定出 $\Delta/k \approx 410$ K。

**第一步：配分函数与三重态占比**。零场下（单重态 1 个态、三重态 3 个态）：

$$
Z_{\text{二聚体}} = 1 + 3e^{-\beta\Delta}, \qquad f_{\text{三重态}} = \frac{3e^{-x}}{1+3e^{-x}}, \qquad x = \frac{\Delta}{kT}
$$

$77$ K（液氮）：$x = 410/77 = 5.32$，$f = 3e^{-5.32}/(1+3e^{-5.32}) \approx 1.4\%$——绝大多数二聚体"磁沉默"。

**第二步：磁化率**。只有三重态有磁矩，磁场中它劈裂为 $\Delta - g\mu_B B\,m$（$m = 0, \pm 1$）：

$$
Z(B) = 1 + e^{-\beta\Delta}\left(1 + 2\cosh(\beta g\mu_B B)\right)
$$

每个二聚体的平均磁矩（对 $B$ 求导，弱场展开 $\sinh y \approx y$、$\cosh y \approx 1$）：

$$
\langle\mu\rangle = \frac{1}{\beta}\frac{\partial \ln Z}{\partial B} = \frac{2g\mu_B\,e^{-\beta\Delta}\sinh(\beta g\mu_B B)}{Z} \approx \frac{2(g\mu_B)^2\beta\,e^{-\beta\Delta}}{1+3e^{-\beta\Delta}}\,B
$$

乘二聚体数密度 $n_d$，得 **Bleaney–Bowers** 公式：

$$
\boxed{\chi = \frac{2n_d(g\mu_B)^2}{kT}\cdot\frac{1}{e^{\Delta/kT}+3}}
$$

**两个极限**：低温 $x \gg 1$，分母 $e^x$ 爆炸，$\chi \to 0$（单重态基态无磁性——与独立磁矩的居里发散 $1/T$ 截然相反！）；高温 $x \ll 1$，$e^x \to 1$，$\chi \to n_d(g\mu_B)^2/(2kT)$，回到两个独立自旋的居里行为。

**第三步：磁化率峰位**。$\chi \propto x/(e^x+3)$（$x = \Delta/kT$），对 $x$ 求导置零（商法则）：

$$
\frac{d}{dx}\frac{x}{e^x+3} = \frac{(e^x+3) - xe^x}{(e^x+3)^2} = 0 \implies e^x(1-x) + 3 = 0
$$

数值解 $x \approx 1.60$，于是 $T_{\max} = \Delta/(1.60k) = 410/1.60 \approx$ **256 K**，与课件一致。热容则是带简并度 3 的肖特基型：$U = N\Delta\cdot 3e^{-x}/(1+3e^{-x})$，求导得

$$
C = Nk\,x^2\,\frac{3e^{-x}}{\left(1+3e^{-x}\right)^2}
$$

峰位条件（对 $\ln C$ 求导，记 $y = 3e^{-x}$）：$2/x = (1-y)/(1+y)$，数值解 $x \approx 2.85$，$T \approx 410/2.85 \approx$ **144 K**，同样与课件一致。$\chi$ 峰与 $C$ 峰温度不同（**256 K vs 144 K**），因为磁化率多带一个 $1/T$ 因子——同一个能级结构，两种响应各有峰位。

**意义**：Bleaney 与 Bowers（1952）用这个模型解释了乙酸铜的反常磁化率。它是"相互作用改变低温响应"的最干净例子：独立磁矩低温 $\chi \propto 1/T$ 发散，耦合二聚体低温 $\chi \to 0$。下一讲（相互作用系统与相变）的全部内容，都可以看作把这个故事放大到宏观。

> **通俗理解**：两个自旋"结婚"后基态是自旋抵消的单重态——低温下整对"磁隐身"，磁化率不升反降；只有热激发拆出三重态才显磁性。所以磁化率随温度先升（三重态增多）后降（1/T 居里因子），出现驼峰。测峰位就能反推"婚姻的结合能" Δ——磁化率测量成了分子磁学的能谱学。

## 第六部分　量子振子与固体热容

> **本部分主线**：量子谐振子是分子振动、晶格振动与声子布居的共同地基——第一节把 $Z$、$\langle\varepsilon\rangle$、$C$、$\langle n\rangle$ 一次完整推完，后面各节直接引用不再重推：双原子分子振动热容与 $\mathrm{N}_2/\mathrm{O}_2$ 对表（第二节）、转动配分函数与欧拉–麦克劳林修正（第三节）；然后进入固体——爱因斯坦模型（单一频率，第四节）与德拜模型（弹性波频谱，第五、六节），高温同归杜隆–珀替、低温分道扬镳（指数 vs $T^3$）。金刚石与铜的数值例逐个复算。

### 一、量子谐振子：全书共同地基（Lecture 14 练习 1）

**为什么单列一节**：量子谐振子是后面四个应用的共同地基——双原子分子振动（第二节）、爱因斯坦模型（第四节）、德拜模型（第五、六节）、拉曼测温（第七部分第七节）。这里把配分函数、平均能量、热容与平均声子数一次完整推完，后面各处直接引用。

**题目**：能级 $\varepsilon_n = (n+\tfrac{1}{2})\hbar\omega$，$n = 0, 1, 2, \ldots$，非简并。求 $Z_1$、$\langle\varepsilon\rangle$、$C$，说明零点能是否贡献热容，并求平均量子数（声子布居）。

**第一步：配分函数，等比级数逐项求和**。公比 $e^{-\beta\hbar\omega} < 1$，级数收敛：

$$
Z_1 = \sum_{n=0}^{\infty} e^{-\beta(n+1/2)\hbar\omega} = e^{-\beta\hbar\omega/2}\sum_{n=0}^{\infty}\left(e^{-\beta\hbar\omega}\right)^n = \frac{e^{-\beta\hbar\omega/2}}{1-e^{-\beta\hbar\omega}}
$$

**第二步：平均能量，对 $\beta$ 逐行求导**。

$$
\begin{aligned}
\ln Z_1 &= -\frac{\beta\hbar\omega}{2} - \ln\left(1-e^{-\beta\hbar\omega}\right)\\
\frac{\partial \ln Z_1}{\partial \beta} &= -\frac{\hbar\omega}{2} - \frac{\hbar\omega\,e^{-\beta\hbar\omega}}{1-e^{-\beta\hbar\omega}}\\
\langle\varepsilon\rangle &= -\frac{\partial \ln Z_1}{\partial \beta} = \frac{\hbar\omega}{2} + \frac{\hbar\omega}{e^{\beta\hbar\omega}-1}
\end{aligned}
$$

第一项是零点能（与 T 无关），第二项是热激发。

**第三步：热容**。令 $x \equiv \beta\hbar\omega = \hbar\omega/(kT)$，链式法则（$dx/dT = -x/T$）：

$$
\frac{d\langle\varepsilon\rangle}{dx} = -\frac{\hbar\omega\,e^x}{(e^x-1)^2}, \qquad C = \frac{d\langle\varepsilon\rangle}{dx}\cdot\frac{dx}{dT} = k\,\frac{x^2 e^x}{(e^x-1)^2}
$$

N 个独立振子乘 N：$C = Nk\,x^2 e^x/(e^x-1)^2$。**两个极限**：高温 $x \ll 1$，$e^x-1 \approx x$，$C \to Nk$（均分定理：动能势能两个平方项各 ½kT）；低温 $x \gg 1$，$C \approx Nk\,x^2 e^{-x} \to 0$（指数冻结）。与肖特基峰（第五部分第四节）对照：谐振子能级无上界，高温饱和在 Nk 而不是回落。

**第四步：零点能不贡献热容，但贡献内能**。$\hbar\omega/2$ 与 T 无关，求导即杀——量热计看不见它；但它影响结合能、晶格常数与同位素效应（重同位素 ω 小、零点能低、键更"紧"）——结构测量看得见。

**第五步：高温展开，回到均分定理**。$x \ll 1$ 时用 $e^x-1 = x + x^2/2 + x^3/6 + \cdots$ 做长除（逐项展开到一阶）：

$$
\frac{1}{e^x-1} = \frac{1}{x}\cdot\frac{1}{1+x/2+x^2/6+\cdots} = \frac{1}{x}\left(1-\frac{x}{2}+\frac{x^2}{12}+\cdots\right) = \frac{1}{x}-\frac{1}{2}+\frac{x}{12}+\cdots
$$

$$
\langle\varepsilon\rangle = \frac{\hbar\omega}{2} + \hbar\omega\left(\frac{1}{x}-\frac{1}{2}+\frac{x}{12}\right) = kT + \frac{(\hbar\omega)^2}{12kT} + \cdots
$$

零点能恰好被展开的 −½ 项抵消，主导项 kT = 2 × ½kT——动能、势能两个平方项各领一份（第三部分）。低温 $x \gg 1$ 则 $\langle\varepsilon\rangle \to \hbar\omega/2 + \hbar\omega e^{-x}$，热激发指数冻结。

**第六步：平均占据数——玻色–爱因斯坦形式**。把平均能量写成 $\langle\varepsilon\rangle = \hbar\omega/2 + \hbar\omega\langle n\rangle$，平均量子数（对晶格振动即平均声子数）：

$$
\langle n\rangle = \frac{\sum_n n\,e^{-\beta n\hbar\omega}}{\sum_n e^{-\beta n\hbar\omega}} = -\frac{1}{\hbar\omega}\frac{\partial}{\partial\beta}\ln\frac{1}{1-e^{-\beta\hbar\omega}} = \frac{e^{-\beta\hbar\omega}}{1-e^{-\beta\hbar\omega}} = \boxed{\frac{1}{e^{\beta\hbar\omega}-1}}
$$

（零点能项与 n 无关不贡献；中间一步用了第二步已算出的 $\partial_\beta \ln(1-e^{-\beta\hbar\omega}) = \hbar\omega e^{-\beta\hbar\omega}/(1-e^{-\beta\hbar\omega})$，与第一部分第四节的求导逐字同理。）这正是玻色–爱因斯坦布居：量子数可取任意非负整数、声子数不守恒（化学势为零），正则结果自动给出玻色形式。高温 $\langle n\rangle \approx kT/\hbar\omega \gg 1$（经典波），低温 $\langle n\rangle \approx e^{-\beta\hbar\omega} \to 0$（冻结）。

> **通俗理解**：量子振子有个"底薪"（零点能），不管多冷都照发，但底薪不随温度变，所以热容（内能对温度的导数）看不见它。高温时量子台阶细得看不出来，振子退化成经典的"两个口袋各领 ½kT"；低温时台阶太高爬不动，只剩底薪。平均声子数则是"账户余额"——越热余额越多，拉曼测温读的就是这个余额。

### 二、双原子分子 I：振动热容与 N₂/O₂ 摩尔热容对表

第三部分清点了双原子分子的 7 个平方项并定性说了量子冻结。振动的配分函数与热容已在第一节完整推出，单个振动自由度直接取 $x = \theta_v/T$（$\theta_v \equiv \hbar\omega/k$ 为振动特征温度）：

$$
C_{\text{vib}} = Nk\,\frac{x^2 e^x}{(e^x-1)^2}, \qquad x = \frac{\theta_v}{T}
$$

常温 $x \gg 1$ 振动全冻结，温度接近 $\theta_v$ 才开始"解锁"。下面对表实验。

理想气体焓 $H = U + pV = U + NkT$，所以定压热容（Mayer 关系）：

$$
C_p = \frac{dH}{dT} = C_V + Nk
$$

双原子分子：平动 $(3/2)Nk$ + 转动 $Nk$（已全激发）+ 振动项，摩尔量（$N = N_A$，$N_A k = R$）：

$$
C_{p,m} = \frac{7}{2}R + R\,\frac{x^2 e^x}{(e^x-1)^2}, \qquad x = \frac{\theta_v}{T}
$$

代入 $\theta_v(\text{N}_2) = 3340$ K、$\theta_v(\text{O}_2) = 2230$ K，与 NIST-JANAF 热化学表对照：

| 温度 | N₂ 计算 | N₂ 表值 | O₂ 计算 | O₂ 表值 |
| --- | --- | --- | --- | --- |
| 298 K | 29.11 | 29.12 | 29.36 | 29.38 |
| 1000 K | 32.63 | 32.70 | 34.68 | 34.87 |

单位 J/(mol·K)。室温下振动项几乎为零（N₂ 的 $x = 11.2$，$e^{-x} \sim 10^{-5}$），$C_p \approx (7/2)R = 29.10$；1000 K 时 N₂ 振动激发分子约占 $e^{-3.34} \approx 3.5\%$，O₂ 因 $\theta_v$ 更低激发更早、热容爬得更快。一个配分函数 + 两个特征温度，把热化学表算到千分位——这是统计物理最漂亮的对表之一。

**均分定理的失败清单**（课件第 13 页，量子理论的请柬）：原子内电子激发能 $\gg kT$，对热容零贡献；双原子振动常温冻结；低温 **$H_2$** 转动逐渐冻结（热容比 $\gamma$ 从 **197 K** 的 **1.453** 升向 **92 K** 的 **1.597**，逼近单原子的 **$5/3$**）；固体热容低温趋于零（本部分第五、六节德拜模型解决）；辐射场无穷多自由度导致紫外灾难（量子统计解决）。经典均分只对"解冻"的自由度发钱。

> **通俗理解**：分子内部的振动和转动是两种"价目表"不同的储物口袋：转动便宜（$\theta_r$ 几 K 到几十 K），室温早就买通；振动昂贵（$\theta_v$ 几千 K），室温买不起、钱全被冻在门外。热容随温度的"阶梯"就是口袋逐个解锁的过程；**$N_2/O_2$** 热容表与公式的千分位吻合，说明这张价目表（能级）是真的。

### 三、双原子分子 II：转动——求和、积分与欧拉–麦克劳林修正

转动能级与简并度（Lecture 11 量子描述）：

$$
\varepsilon_J = \frac{\hbar^2}{2I} J(J+1) = k\theta_r\, J(J+1), \qquad \omega_J = 2J+1, \qquad \theta_r \equiv \frac{\hbar^2}{2Ik}
$$

$$
Z_{\mathrm{rot}} = \sum_{J=0}^{\infty} (2J+1)\, e^{-\theta_r J(J+1)/T}
$$

**同核分子**（**$H_2$、$N_2$**）转 **$180^\circ$** 复原，量子态数减半，除以对称数 **$\sigma = 2$**；异核 **$\sigma = 1$**。**高温近似** **$T \gg \theta_r$**：能级间距 **$\ll kT$**，求和换积分。换元 **$u = J(J+1)$**，**$du = (2J+1)dJ$** 恰好吃掉简并度因子：

$$
Z_{\mathrm{rot}} \approx \frac{1}{\sigma} \int_0^\infty (2J+1) e^{-\theta_r J(J+1)/T} dJ = \frac{1}{\sigma} \int_0^\infty e^{-\theta_r u/T} du = \frac{T}{\sigma\theta_r}
$$

修正有多小？用欧拉–麦克劳林公式把求和与积分的差算出来。记 **$a \equiv \theta_r/T$**，**$f(J) = (2J+1)e^{-aJ(J+1)}$**：

$$
\sum_{J=0}^{\infty} f(J) = \int_0^\infty f\, dJ + \frac{f(0)}{2} - \frac{f'(0)}{12} + \frac{f'''(0)}{720} - \cdots
$$

逐个算端点值（求导用乘积法则，**$g(J) = -aJ(J+1)$**）：

$$
\begin{aligned}
f(0) &= 1, \qquad f'(J) = \left[2 - a(2J+1)^2\right] e^g \;\Rightarrow\; f'(0) = 2-a \\
f''(J) &= -a(2J+1)\left[6 - a(2J+1)^2\right] e^g \\
f'''(0) &= -a\left[2(6-a) - 4a\right] + a^2(6-a) = -12a + O(a^2)
\end{aligned}
$$

代入组装：

$$
Z_{\mathrm{rot}}\, \sigma = \frac{1}{a} + \frac{1}{2} - \frac{2-a}{12} + \frac{-12a}{720} + \cdots = \frac{1}{a} + \frac{1}{3} + \frac{a}{15} + O(a^2)
$$

$$
\boxed{Z_{\mathrm{rot}} = \frac{1}{\sigma}\left(\frac{T}{\theta_r} + \frac{1}{3} + \frac{\theta_r}{15\,T} + \cdots\right)}
$$

**数值检验（HCl，300 K，$\theta_r = 15.1$ K）**：直接数值求和得 **$Z_{\mathrm{rot}} = 20.20$**；纯积分 **$T/\theta_r = 19.87$**，偏低 **1.7%**；加上 **1/3** 后 **20.20**，与精确求和一致——修正项的威力看得见。

**转动热容**：取对数并展开（**$\ln(1+\varepsilon) \approx \varepsilon - \varepsilon^2/2$**）：

$$
\ln Z_{\mathrm{rot}} = \ln \frac{T}{\sigma\theta_r} + \frac{\theta_r}{3T} + \frac{1}{90}\left(\frac{\theta_r}{T}\right)^2 + \cdots
$$

**$U = -N\partial_\beta \ln Z$**（**$\theta_r/T = k\theta_r\beta$**），逐项求导得 **$U = NkT - Nk\theta_r/3 - Nk\theta_r^2/(45T)$**；中间的常数项不依赖 T，对热容零贡献：

$$
C_{\mathrm{rot}} = Nk\left[1 + \frac{1}{45}\left(\frac{\theta_r}{T}\right)^2 + \cdots\right]
$$

常温下修正 **~$10^{-5}$** 量级（**HCl 300 K**），转动热容就是经典的 **$Nk$**。**布居峰**：哪个 **$J$** 上分子最多？对 **$(2J+1)e^{-aJ(J+1)}$** 求导置零：

$$
2 = a(2J+1)^2 \;\Longrightarrow\; J_{\max} \approx \sqrt{\frac{T}{2\theta_r}} - \frac{1}{2}
$$

HCl 300 K：$J_{\max} \approx 2.7$，即 **$J = 3$** 能级布居最多（数值核对：**$J=2$** 权重 **3.70**，**$J=3$** 权重 **3.83**，**$J=4$** 权重 **3.29**）。红外吸收谱带的转动谱线强度分布正比于这个布居——谱线强度包络先升后降，峰位直接读出温度。

**特征温度表**（课件）：$\theta_r$：**$H_2$** **85 K**、HCl **15 K**、**$N_2$** **2.9 K**——除 **$H_2$** 外常温转动全激发；$\theta_v$：**$N_2$** **3340 K**、**$O_2$** **2230 K**——常温振动全冻结。量子冻结不是开关而是渐变，特征温度就是"解冻温度"。

### 四、爱因斯坦模型与金刚石数值例

**模型**（课件第 3 页）：固体中 **$N$** 个原子的热运动看成 **$3N$** 个独立振子，爱因斯坦假设频率全部相同（**$\omega_E$**）。振子定域在格点，**$Z = Z_1^{3N}$**，直接用第一节结果：

$$
U = 3N\left[\frac{\hbar\omega_E}{2} + \frac{\hbar\omega_E}{e^{\beta\hbar\omega_E} - 1}\right], \qquad C_V = 3Nk\, \frac{x^2 e^x}{(e^x - 1)^2}, \quad x = \frac{\theta_E}{T}, \; \theta_E \equiv \frac{\hbar\omega_E}{k}
$$

**高温** **$T \gg \theta_E$**：**$C_V \to 3Nk = 3R$**（摩尔），**杜隆–珀替定律**从量子模型里掉出来。**低温** **$T \ll \theta_E$**：**$C_V \approx 3Nk\, x^2 e^{-x} \to 0$**，振子冻结在基态——解决了经典均分的"固体热容不随温度变"与实验的矛盾。但实测低温热容按 **$T^3$** 趋于零，比指数慢——爱因斯坦模型降得太快，病根在"单一频率"假设（第六节德拜修复）。

**数值例：金刚石**（课件第 4 页，汪志诚取 **$\theta_E = 1320$ K** 拟合实验）。振动能量：

$$
\hbar\omega_E = k\theta_E = 8.617 \times 10^{-5}\ \mathrm{eV/K} \times 1320\ \mathrm{K} \approx 114\ \mathrm{meV}
$$

换算波数（除以 **$hc/k = 1.4388\ \mathrm{cm\cdot K}$**）：**$\tilde{\nu} = 1320/1.4388 \approx 917\ \mathrm{cm}^{-1}$**。角频率与弹性常量（碳原子质量 **$m = 12.0 \times 1.66 \times 10^{-27}\ \mathrm{kg}$**）：

$$
\omega_E = \frac{k\theta_E}{\hbar} = 1.73 \times 10^{14}\ \mathrm{s}^{-1}, \qquad \kappa = m\omega_E^2 \approx 596\ \mathrm{N/m}
$$

近 **600 N/m** 的"弹簧"——碳原子轻而共价键极强，这就是金刚石硬的微观画像。热容逐点复算（摩尔量 **$3R = 24.94\ \mathrm{J/(mol\cdot K)}$**）：

| **T (K)** | **$x = \theta_E/T$** | **$C_V$ 计算 J/(mol·K)** | **备注** |
| --- | --- | --- | --- |
| 298 | 4.43 | 5.98 | 实测约 **6.1**，室温远低于 **$\theta_E$**，大部分振子仍冻结 |
| 443 | 2.98 | 12.49 | 恰达 **$3R$** 的一半 |
| 1000 | 1.32 | 21.6 | 接近经典平台 |

**与拉曼的对照**（对接第三讲与你的研究方向）：金刚石的一阶拉曼峰在 **$1332\ \mathrm{cm}^{-1}$**，高于这里的 **$917\ \mathrm{cm}^{-1}$**。不矛盾——拉曼测的是布里渊区中心的光学支频率（偏高），爱因斯坦 **$\theta_E$** 是拟合热容的平均频率；真实频谱有分布，这正是德拜模型要面对的。

> **通俗理解**：爱因斯坦把晶体想成 **3N** 个一模一样的"单音叉"。高温每个音叉都响（**3R**），低温全哑（指数趋零）。方向对了，但真实晶体是一支乐队：低频"大提琴"（长波声学波）在很冷时仍然拉得动——所以真实热容低温降得比单音叉慢。金刚石 $\theta_E$ 高达 **1320 K**，室温对它来说是"严寒"，热容只有经典值的四分之一。

### 五、德拜模型：频谱、截止频率与德拜温度

**第一步：简正振动**。$N$ 个原子在平衡位置附近微振动，势能展开到二阶是位移的二次型；对角化（简正坐标）后化为 **3N** 个独立谐振子，各有各的频率。量子化后每个简正振动的能量量子 **$\hbar\omega$** 叫**声子**——声子数不守恒（化学势为零），布居就是第一节推过的玻色形式 **$\langle n\rangle = 1/(e^{\beta\hbar\omega}-1)$**。计算内能需要知道**频谱**：频率全部相同 = 爱因斯坦；德拜给出更真实的频谱。

**第二步：弹性波模式计数**。德拜把固体当连续弹性介质，简正振动就是弹性波：一支纵波（声速 **$c_l$**）+ 两支横波（**$c_t$**，两种偏振）。仿照第二部分的相格计数，波矢空间每个模式占 **$(2\pi)^3/V$**，波矢大小不超过 **$k$** 的模式数（每支）：

$$
N(k) = \frac{V}{(2\pi)^3} \cdot \frac{4\pi k^3}{3} = \frac{V k^3}{6\pi^2}
$$

用 **$\omega = ck$** 换到频率，求导得态密度，三支相加：

$$
g(\omega) = \frac{dN}{d\omega} = \frac{V\omega^2}{2\pi^2}\left(\frac{1}{c_l^3} + \frac{2}{c_t^3}\right)
$$

**第三步：截止频率**。真实晶体只有 **3N** 个简正振动，连续介质频谱不能无限延伸——德拜硬截断在 **$\omega_D$**：

$$
\int_0^{\omega_D} g(\omega)\, d\omega = \frac{V\omega_D^3}{6\pi^2}\left(\frac{1}{c_l^3} + \frac{2}{c_t^3}\right) = 3N
$$

定义平均声速 **$3/\bar{c}^3 \equiv 1/c_l^3 + 2/c_t^3$**（横波慢、权重大），解出：

$$
\boxed{\omega_D = \bar{c}\left(6\pi^2 n\right)^{1/3}, \qquad \theta_D \equiv \frac{\hbar\omega_D}{k}}, \qquad n = N/V
$$

用截止条件消去常数，频谱写成标准形式（后面全靠它）：

$$
g(\omega) = \frac{9N\omega^2}{\omega_D^3} \qquad (\omega \le \omega_D)
$$

**适用范围**：波长远大于原子间距时连续介质近似很好；高频端（波长 ~ 原子间距）真实频谱有范霍夫奇点等结构，德拜谱只是粗糙替身——但低温热容只由低频端决定，所以德拜模型低温反而精确。

**数值例：由声速算铜的德拜温度**（课件第 11 页）。**$c_l = 4760\ \mathrm{m/s}$**，**$c_t = 2325\ \mathrm{m/s}$**，**$\rho = 8.96\ \mathrm{g/cm^3}$**，**$M = 63.55\ \mathrm{g/mol}$**：

$$
n = \frac{\rho N_A}{M} = \frac{8.96 \times 6.022 \times 10^{23}}{63.55}\ \mathrm{cm}^{-3} = 8.49 \times 10^{28}\ \mathrm{m}^{-3}
$$

$$
\frac{3}{\bar{c}^3} = \frac{1}{4760^3} + \frac{2}{2325^3} = 1.68 \times 10^{-10}\ \mathrm{s^3/m^3} \;\Longrightarrow\; \bar{c} \approx 2610\ \mathrm{m/s}
$$

横波项占 **95%**——慢的波模式密（**$g \propto 1/c^3$**），德拜温度主要由横波决定。

$$
\omega_D = 2610 \times \left(6\pi^2 \times 8.49 \times 10^{28}\right)^{1/3} = 4.47 \times 10^{13}\ \mathrm{s}^{-1} \quad (\nu_D \approx 7.1\ \mathrm{THz})
$$

$$
\theta_D = \frac{\hbar\omega_D}{k} \approx 342\ \mathrm{K}
$$

与热容拟合值 **345 K** 相符（汪志诚表 **9.1** 弹性常数法 **332 K**）——声学测量与量热测量隔着整个统计物理握手。**$\theta_D$** 的物理：最高声子的能量温度当量；金刚石最高（键硬、声速快）、铅最低（键软、原子重）。

> **通俗理解**：德拜把晶体当成一块果冻，振动就是果冻里的声波。低频波"房间宽敞"（模式少），高频波"房间密集"（模式多，**$g \propto \omega^2$**），但果冻只有 **3N** 个自由度，装到 **$\omega_D$** 就必须封顶。声速越快、原子越密，封顶频率越高——**$\theta_D$** 就是这块果冻的"最高音"。用耳朵（声速）和用皮肤（热容）量出同一个数，模型就站住了。

### 六、德拜热容：高温平台与低温 $T^3$ 律

**第一步：内能积分**。把每个模式按量子振子计入（零点能并入结合能 **$U_0$**）：

$$
U = U_0 + \int_0^{\omega_D} g(\omega)\, \frac{\hbar\omega}{e^{\beta\hbar\omega} - 1}\, d\omega = U_0 + \frac{9N}{\omega_D^3} \int_0^{\omega_D} \frac{\hbar\omega^3}{e^{\beta\hbar\omega} - 1}\, d\omega
$$

换元 **$x = \beta\hbar\omega$**（**$\omega = xkT/\hbar$**，**$d\omega = kT/\hbar\, dx$**，上限 **$\theta_D/T$**）：

$$
U = U_0 + \frac{9N}{\omega_D^3} \cdot \frac{(kT)^4}{\hbar^3} \int_0^{\theta_D/T} \frac{x^3}{e^x - 1}\, dx = U_0 + 9NkT\left(\frac{T}{\theta_D}\right)^3 \int_0^{\theta_D/T} \frac{x^3}{e^x - 1}\, dx
$$

**第二步：高温极限 $T \gg \theta_D$**。上限 **$x_D = \theta_D/T \ll 1$**，被积函数 **$x^3/(e^x-1) \approx x^3/x = x^2$**：

$$
\int_0^{x_D} x^2\, dx = \frac{x_D^3}{3} \;\Longrightarrow\; U \approx U_0 + 9NkT\left(\frac{T}{\theta_D}\right)^3 \cdot \frac{1}{3}\left(\frac{\theta_D}{T}\right)^3 = U_0 + 3NkT
$$

**$C_V = 3Nk$**，与爱因斯坦模型殊途同归——高温下频谱细节无关紧要，总模式数 **3N** 才重要。

**第三步：低温极限 $T \ll \theta_D$**。上限 **$\to \infty$**，积分变成纯数。把 **$1/(e^x-1)$** 展成等比级数逐项积：

$$
\frac{1}{e^x - 1} = \frac{e^{-x}}{1 - e^{-x}} = \sum_{n=1}^{\infty} e^{-nx}
$$

$$
\int_0^\infty \frac{x^3}{e^x - 1}\, dx = \sum_{n=1}^{\infty} \int_0^\infty x^3 e^{-nx}\, dx = \sum_{n=1}^{\infty} \frac{3!}{n^4} = 6\sum_{n=1}^{\infty} \frac{1}{n^4} = 6 \cdot \frac{\pi^4}{90} = \frac{\pi^4}{15}
$$

（$\int x^3 e^{-nx} dx = 6/n^4$ 分部积分三次即得；$\Sigma n^{-4} = \pi^4/90$ 是标准的 $\zeta(4)$ 值。）于是：

$$
U = U_0 + \frac{3\pi^4}{5} Nk\, \frac{T^4}{\theta_D^3}, \qquad \boxed{C_V = \frac{12\pi^4}{5} Nk\left(\frac{T}{\theta_D}\right)^3 \approx 234\, Nk\left(\frac{T}{\theta_D}\right)^3}
$$

**德拜 $T^3$ 律**。**物理图像**（课件第 10 页）：温度 **$T$** 只能激发 **$\hbar\omega \lesssim kT$** 的模式，激发上限 **$\omega_{\max} \propto T$**；频谱 **$g \propto \omega^2$**，被激发模式数 **$\propto \omega_{\max}^3 \propto T^3$**；每个激发模式携带 **~$k$** 的热容——**$C \propto T^3$**。爱因斯坦模型没有低频模式（全部 **$\omega_E$**），降温时全体一起冻结，所以指数下降过快；德拜的低频声学支永远有"便宜"模式可激发，**$T^3$** 律由此而来。

**金属的低温修正**：**3 K** 以下传导电子的热容 **$\gamma T$**（费米统计，后续讲）超过晶格项，总热容 **$C = \gamma T + AT^3$**。实验上画 **$C/T$** 对 **$T^2$** 是直线：截距给电子系数 **$\gamma$**，斜率给 **$\theta_D$**——低温量热是同时称量"电子气"和"声子气"的天平。

> **通俗理解**：降温像退潮：只有"能量便宜"的长波模式还泡在水里。潮位（**kT**）降一半，露出来的模式数按立方缩水（**$T^3$**），每个模式的热容份额不变——所以热容按 **$T^3$** 退潮。爱因斯坦模型假设所有模式一样贵，退潮时"一刀切"全冻住，降得太猛；真实晶体总有便宜的长波，所以低温热容温柔地按立方律归零。

## 第七部分 能量涨落与材料科学应用

> **本部分主线**（对应课件 Lecture 12 第三节与 Lecture 11 涨落例）：第一部分已经推出能量方差 $= kT^2 C_V$，这里把它用足——（1）$C_V > 0$ 是平衡稳定性的统计证明；（2）金纳米颗粒的涨落数值例：什么时候"正则 $\approx$ 微正则"开始失效；（3）分子集中到半边的概率：数密度涨落的 $1/\sqrt{N}$ 标度；（4）玻耳兹曼因子在材料科学最重要的应用：**点缺陷平衡浓度**（肖脱基与弗仑克尔缺陷的完整推导 + 铝/铜空位数值 + Arrhenius 图）；（5）**拉曼测温**：斯托克斯/反斯托克斯强度比里的玻耳兹曼因子（声子布居直接引用第六部分第一节）——直接对接二维材料拉曼研究。

### 一、$C_V > 0$ 的统计证明：平衡为什么稳定

第一部分第四节证过（两条独立路线）：

$$
\langle(\Delta E)^2\rangle = \frac{\partial^2 \ln Z}{\partial \beta^2} = kT^2 C_V
$$

左边是方差，数学上恒非负；$kT^2 > 0$，所以：

$$
\boxed{C_V \ge 0}
$$

这不是额外假设，而是正则系综的定理。它就是热力学的平衡稳定条件：热容为负的系统（升温反而放热）会在与热库接触时 runaway——温度微升 → 内能降低 → 把能量吐给热库 → 更热……统计力学直接从"方差不能为负"堵死了这种可能。

**相对涨落的普适标度**：广延性 $U \propto N$、$C_V \propto N$，所以：

$$
\frac{\sigma_E}{U} = \frac{\sqrt{kT^2 C_V}}{U} \propto \frac{\sqrt{N}}{N} = \frac{1}{\sqrt{N}}
$$

单原子理想气体代入 $C_V = (3/2)Nk$、$U = (3/2)NkT$（第二部分）：

$$
\frac{\sigma_E}{U} = \sqrt{\frac{2}{3N}}
$$

宏观 $N \sim 10^{23}$ 时约 $10^{-12}$——第一部分第九节"能量针"的定量根据。但 $N$ 小时这根针会变粗，下一节看真实材料。

### 二、实弹例：金纳米颗粒的能量涨落（Lecture 12 例题）

**模型**：金纳米颗粒与环境交换能量，按正则系综处理。固体热容取杜隆–珀蒂值 $C_V = 3Nk$（每原子 **3** 个振动方向、动能势能各 $\tfrac{1}{2}kT$，第三部分的清点；金的德拜温度约 **170 K**，室温 **300 K** 已在经典平台区，近似成立）。于是：

$$
\sigma_E = \sqrt{kT^2 \cdot 3Nk} = \sqrt{3N}\,kT, \qquad \frac{\sigma_E}{U} = \frac{\sqrt{3N}\,kT}{3NkT} = \frac{1}{\sqrt{3N}}
$$

把能量涨落折算成"温度模糊度"（涨落除以热容）：

$$
\Delta T_{\mathrm{eff}} = \frac{\sigma_E}{C_V} = \frac{\sqrt{3N}\,kT}{3Nk} = \frac{T}{\sqrt{3N}}
$$

**第一步：数原子**。金是 fcc 结构，晶格常数 $a = 0.408\ \mathrm{nm}$，每胞 4 个原子，单原子占体积：

$$
v_{\mathrm{atom}} = \frac{a^3}{4} = \frac{(0.408\ \mathrm{nm})^3}{4} \approx 0.017\ \mathrm{nm}^3
$$

直径 $d$ 的球形颗粒 $N = (\pi d^3/6)/v_{\mathrm{atom}}$。逐个算（300 K，$kT = 0.0259\ \mathrm{eV}$）：

$$
N_{2\mathrm{nm}} = \frac{\pi \cdot 2^3/6}{0.017} \approx 250, \qquad N_{10\mathrm{nm}} \approx 3.1 \times 10^4, \qquad N_{1\mathrm{cm}^3} \approx 5.9 \times 10^{22}
$$

**第二步：代公式**。2 nm 颗粒：

$$
\sigma_E = \sqrt{750} \times 0.0259\ \mathrm{eV} \approx 0.71\ \mathrm{eV}, \qquad \frac{\sigma_E}{U} = \frac{1}{\sqrt{750}} \approx 3.7\%, \qquad \Delta T_{\mathrm{eff}} = \frac{300}{\sqrt{750}} \approx 11\ \mathrm{K}
$$

| 体系（300 K） | 原子数 N | $\sigma_E$ | 相对涨落 $1/\sqrt{3N}$ | 温度模糊度 |
| --- | --- | --- | --- | --- |
| 2 nm 金颗粒 | $\approx 250$ | $\approx 0.71\ \mathrm{eV}$ | 3.7% | $\approx 11\ \mathrm{K}$ |
| 10 nm 金颗粒 | $\approx 3.1\times10^4$ | $\approx 7.9\ \mathrm{eV}$ | 0.33% | $\approx 1\ \mathrm{K}$ |
| $1\ \mathrm{cm}^3$ 金块 | $\approx 5.9\times10^{22}$ | $\approx 1.1\times10^{10}\ \mathrm{eV}$ | $2.4\times10^{-12}$ | $\approx 7\times10^{-10}\ \mathrm{K}$ |

**结论**：宏观金块的能量是一根针，正则与微正则无差别；**2 nm** 颗粒的能量有 **3.7%** 的固有模糊、等效温度模糊约 **11 K**——小系统的"温度"本身就不是锐利的量。课件强调的两类系综不等价场合正在于此：纳米颗粒等小系统，以及相变点附近（$C_V$ 发散、涨落关联长度发散）。纳米颗粒熔点降低、熔化温区展宽等现象都要在这幅图像下理解。

> **通俗理解**：一个班的平均分很稳，三个人的小组平均分忽上忽下。颗粒越小，"能量账户"的相对抖动越大——2 nm 金颗粒随时在与环境做相当于自身能量 3.7% 的"随机转账"，它的瞬时温度天然带着 $\pm 11\ \mathrm{K}$ 的毛边。给纳米体系谈"精确温度"，得先想想这根针有多粗。

### 三、补充例：分子集中到半边的概率（Lecture 11 例题 / 作业 4）

能量涨落的"兄弟"是数密度涨落，用最简单的模型看清标度。容器里 $N$ 个独立分子，每个在左半边的概率 1/2。左半边分子数 $N_L$ 服从二项分布：

$$
P(N_L = m) = \binom{N}{m}\left(\frac{1}{2}\right)^N
$$

**平均值**：把 $N_L$ 写成 $N$ 个独立指示变量之和（第 i 个分子在左边记 1，否则 0），每个的期望是 1/2，期望的线性性给出：

$$
\langle N_L\rangle = \sum_{i=1}^{N}\langle X_i\rangle = \frac{N}{2}
$$

**方差**：单个指示变量的方差 $\langle X^2\rangle - \langle X\rangle^2 = 1/2 - 1/4 = 1/4$；独立变量方差相加：

$$
\sigma_{N_L}^2 = \frac{N}{4}, \qquad \sigma_{N_L} = \frac{\sqrt{N}}{2}, \qquad \frac{\sigma_{N_L}}{\langle N_L\rangle} = \frac{1}{\sqrt{N}}
$$

又是 $1/\sqrt{N}$。**极端事件的概率**：全部分子挤到左半边只有一种微观排列：

$$
P(N_L = N) = 2^{-N}
$$

$N = 100$ 时约 $10^{-30}$（已经永远等不到）；$N = 1\ \mathrm{mol}$ 时是 10 的负 $1.8\times10^{23}$ 次方——宇宙年龄里也碰不上一次。气体自发聚到一边不违反力学规律，只是概率小到等于不可能。这正是第二部分吉布斯佯谬讨论的另一面：宏观不可逆性是概率的暴政，不是力学的禁令。

### 四、玻耳兹曼因子与点缺陷 I：肖脱基空位的完整推导

**物理设定**（课件第 17 页；汪志诚习题 7.6）：晶体有 $N$ 个原子。把一个原子从体内格点搬到表面，形成一个空位，耗能 $E_f$（空位形成能）。搬 $n$ 个原子就形成 $n$ 个空位，晶体共 $N+n$ 个格点（体内 $N$ 个 + 表面新增 $n$ 个）。问：温度 $T$ 下平衡空位数是多少？

**第一步：能量与构型数**。能量代价线性：

$$
E(n) = nE_f
$$

$n$ 个空位（等价地：$n$ 个"被搬走的格点"）在 $N+n$ 个格点中的排布方式数：

$$
W(n) = \binom{N+n}{n} = \frac{(N+n)!}{N!\,n!}
$$

**第二步：写自由能**。定域系统，温度给定，用 $F = E - TS$ 与 $S = k\ln W$：

$$
F(n) = nE_f - kT\ln\frac{(N+n)!}{N!\,n!}
$$

**第三步：斯特林展开，逐项写**。$\ln N!$ 与 $n$ 无关是常数；对两个大阶乘用 $\ln m! \approx m\ln m - m$：

$$
\ln W = [(N+n)\ln(N+n) - (N+n)] - \ln N! - [n\ln n - n]
$$

线性项合并：$-(N+n) + n = -N$，也是常数。把所有常数归并到"常数"里：

$$
\ln W = (N+n)\ln(N+n) - n\ln n + \text{常数}
$$

$$
F(n) = nE_f - kT\left[(N+n)\ln(N+n) - n\ln n\right] + \text{常数}
$$

**第四步：对 $n$ 求导（$n \gg 1$ 时视作连续变量），乘积法则逐项**：

$$
\frac{d}{dn}\left[(N+n)\ln(N+n)\right] = \ln(N+n) + (N+n)\cdot\frac{1}{N+n} = \ln(N+n) + 1
$$

$$
\frac{d}{dn}\left[n\ln n\right] = \ln n + 1
$$

两个 +1 相消：

$$
\frac{dF}{dn} = E_f - kT\left[\ln(N+n) - \ln n\right] = E_f - kT\ln\frac{N+n}{n}
$$

**第五步：极值条件**。令导数为零：

$$
E_f = kT\ln\frac{N+n}{n} \quad\Longrightarrow\quad \frac{n}{N+n} = e^{-E_f/kT}
$$

确认是极小（二阶导恒正）：

$$
\frac{d^2F}{dn^2} = -kT\left(\frac{1}{N+n} - \frac{1}{n}\right) = kT\left(\frac{1}{n} - \frac{1}{N+n}\right) > 0 \quad (n > 0)
$$

**第六步：稀薄极限**。实际晶体 $n \ll N$，$N+n \approx N$：

$$
\boxed{\frac{n}{N} \approx e^{-E_f/kT}}
$$

**为什么平衡浓度不是零**？纯能量观点 $n = 0$ 最省；但 $n$ 从 0 增加时构型熵的增益是对数发散的（$dS/dn \propto \ln(N/n) \to \infty$），第一份空位"熵红利"无穷大，必然自发产生。平衡是能量代价与构型熵增益的边际持平——这正是第一部分第十节自由能极小原理在具体材料问题上的落地。

> **通俗理解**：完美晶体像满员的教室，点名册一个不缺。把学生（原子）请到走廊（表面）要交罚金 $E_f$，但"哪几个座位空着"的花样数暴涨。罚金固定、花样对数增长，两边讨价还价的结果：每个座位以 $e^{-E_f/kT}$ 的概率空着。温度越高罚金越"不值钱"，空位越多。

### 五、玻耳兹曼因子与点缺陷 II：弗仑克尔缺陷

**物理设定**（汪志诚习题 7.7）：原子不搬到表面，而是从格点挤进间隙位，一次产生"空位 + 间隙原子"一对，耗能 $E_f$。晶体有 $N$ 个格点、$N'$ 个可用间隙位，形成 $n$ 对。

**第一步**：构型数是两个组合数之积（空位排布与间隙原子排布独立选择）：

$$
W(n) = \binom{N}{n}\binom{N'}{n} = \frac{N!}{n!(N-n)!}\cdot\frac{N'!}{n!(N'-n)!}
$$

**第二步：自由能与斯特林**。

$$
F(n) = nE_f - kT\ln W
$$

拆开 $\ln W$（$\ln N!$、$\ln N'!$ 是常数），对含 $n$ 的三个阶乘逐个用斯特林：

$$
\ln W = \text{常数} - 2(n\ln n - n) - [(N-n)\ln(N-n) - (N-n)] - [(N'-n)\ln(N'-n) - (N'-n)]
$$

线性项合并：$+2n + (N-n) + (N'-n) = N + N'$，是常数。于是：

$$
\ln W = \text{常数} - 2n\ln n - (N-n)\ln(N-n) - (N'-n)\ln(N'-n)
$$

**第三步：求导**。注意 $\dfrac{d}{dn}\left[(N-n)\ln(N-n)\right] = -\ln(N-n) - 1$：

$$
\frac{dF}{dn} = E_f - kT\left[\ln(N-n) + \ln(N'-n) - 2\ln n\right] = E_f - kT\ln\frac{(N-n)(N'-n)}{n^2}
$$

**第四步：极值条件与稀薄极限**。令导数为零：

$$
\frac{n^2}{(N-n)(N'-n)} = e^{-E_f/kT} \xrightarrow{n\ll N,N'} n^2 \approx NN'e^{-E_f/kT}
$$

$$
\boxed{n \approx \sqrt{NN'}\,e^{-E_f/2kT}}
$$

**½ 从哪来**：一份形成能 $E_f$ 买到两个缺陷（空位 + 间隙），摊到每个缺陷头上是 $E_f/2$，所以指数减半、浓度对温度的依赖比肖脱基型"温和"一半（指数的意义上）。两种缺陷谁主导，取决于哪种 $E_f$ 更小——金属中空位型主导（间隙位太挤），离子晶体中弗仑克尔型常见（如 AgBr 的银离子）。

> **通俗理解**：肖脱基是"搬到走廊"，一间空房一份罚金；弗仑克尔是"两人挤一间"，一份罚金同时制造一个空位和一个超员房——买一送一，单件成本减半，指数里的价钱自然除以二。

### 六、Arrhenius 图与铝、铜中的平衡空位浓度（数值实弹）

**Arrhenius 直线**：对肖脱基公式取对数：

$$
\ln\frac{n}{N} = -\frac{E_f}{k}\cdot\frac{1}{T}
$$

以 $\ln(n/N)$ 对 $1/T$ 作图是直线，斜率 $= -E_f/k$——实验测不同温度的缺陷浓度（膨胀计、正电子湮没、电阻率），拟合斜率即得形成能。这是缺陷物理的标准操作。

**数值例**（课件第 18 页）：$E_f(\mathrm{Al}) = 0.67\ \mathrm{eV}$，$E_f(\mathrm{Cu}) = 1.28\ \mathrm{eV}$，$E_f(\mathrm{Au}) = 0.93\ \mathrm{eV}$。用 $k = 8.617\times10^{-5}\ \mathrm{eV/K}$。以铝在熔点 933 K 为例逐行算：

$$
kT = 8.617\times10^{-5}\ \mathrm{eV/K}\times 933\ \mathrm{K} = 0.0804\ \mathrm{eV}
$$

$$
\frac{E_f}{kT} = \frac{0.67}{0.0804} = 8.33, \qquad \frac{n}{N} = e^{-8.33} \approx 2.4\times10^{-4}
$$

| 金属 | $E_f$ (eV) | 温度 | $E_f/kT$ | $n/N \approx e^{-E_f/kT}$ |
| --- | --- | --- | --- | --- |
| Al（熔点） | 0.67 | 933 K | 8.33 | $2.4\times10^{-4}$ |
| Cu（熔点） | 1.28 | 1358 K | 10.94 | $1.8\times10^{-5}$ |
| Au（熔点） | 0.93 | 1337 K | 8.07 | $3.1\times10^{-4}$ |
| Al（室温） | 0.67 | 300 K | 25.9 | $5.5\times10^{-12}$ |
| Cu（室温） | 1.28 | 300 K | 49.5 | $3.1\times10^{-22}$ |

铜的原子数密度约 $8.5\times10^{22}\ \mathrm{cm}^{-3}$，室温平衡空位密度：

$$
8.5\times10^{22}\times3.1\times10^{-22} \approx 27\ \text{个}/\mathrm{cm}^3
$$

一整立方厘米铜里只有约 27 个平衡空位——指数因子对 $E_f/kT$ 的极端敏感（Al 与 Cu 熔点处差一个量级，室温处差十个量级）是缺陷工程的第一课。

**三个实际修正与现象**：

（1）**形成熵**：空位会软化近邻原子的振动，带来额外振动熵 $S_f$。完整的平衡浓度是

$$
\frac{n}{N} = e^{S_f/k}\,e^{-E_f/kT}
$$

$S_f$ 典型取 $1\text{–}3$ 个 $k$，前置因子 $e^1\text{–}e^3 \approx 3\text{–}20$。计入后铝在熔点处约 $10^{-3}$ 量级，与 Simmons–Balluffi 的经典膨胀计实测一致——Arrhenius 图的截距量的正是 $S_f$。

（2）**淬火**：高温快速冷却时，空位来不及扩散到阱（表面、晶界、位错）湮灭，室温下保留过饱和空位。铝合金时效强化的早期阶段、淬火态电阻率升高都靠这批"冻结"的空位加速扩散。

（3）**适用条件**：$n/N \ll 1$、空位间相互作用可忽略（稀薄极限）。浓度高时（如辐照损伤）要做缺陷相互作用修正。

> **通俗理解**：空位浓度是一支"指数温度计"：$E_f/kT$ 这个纯数字每加 1，浓度砍到 $1/e$。铝和铜的形成能只差不到一倍，室温浓度却差十个数量级。淬火就是趁高温"多雇空位"，再突然降温把它们锁在厂里加班——铝合金的时效硬化全靠这批加班工搬运溶质原子。

### 七、拉曼测温：光谱里的玻耳兹曼因子（对接二维材料研究）

**物理图像**（课件第 11 页）：拉曼散射中，入射光子可以产生一个声子（斯托克斯线，散射光红移），也可以吸收一个已有的声子（反斯托克斯线，蓝移）。产生声子随时可以（真空也能"造"激发），吸收声子却要求声子已经存在——所以反斯托克斯强度携带着声子布居的信息，也就携带着温度。

**第一步：声子布居**。频率 $\omega$ 的声子模是量子谐振子，能级 $E_n=(n+\tfrac{1}{2})\hbar\omega$。平均声子数（玻色–爱因斯坦布居：声子数不守恒、化学势为零）已在第六部分第一节从正则分布完整推出，直接引用：

$$
\langle n\rangle=\frac{1}{e^{\beta\hbar\omega}-1}
$$

**第二步：强度比**。斯托克斯过程的速率正比于 $(\langle n\rangle+1)$（末态声子数增强，"造一个"自带 $+1$），反斯托克斯正比于 $\langle n\rangle$（必须先有一个可吸收）。两者之比：

$$
R\equiv\frac{I_{\mathrm{AS}}}{I_{\mathrm{S}}}=\frac{\langle n\rangle}{\langle n\rangle+1}=\frac{\dfrac{1}{e^{\beta\hbar\omega}-1}}{\dfrac{1}{e^{\beta\hbar\omega}-1}+1}=\frac{1}{1+\left(e^{\beta\hbar\omega}-1\right)}=\boxed{e^{-\hbar\omega/kT}}
$$

绕了一圈，回到最朴素的玻耳兹曼因子：反斯托克斯/斯托克斯强度比就是"激发态与基态布居比"。课件说的"正比于声子能级布居之比"即此。

**第三步：数值实弹**（硅）。用波数表示声子能量，定义特征温度 $\theta\equiv hc\tilde{\nu}/k$（$hc/k=1.4388\ \mathrm{cm\cdot K}$）。硅的光学声子 $\tilde{\nu}=520.7\ \mathrm{cm}^{-1}$：

$$
\theta=1.4388\ \mathrm{cm\cdot K}\times 520.7\ \mathrm{cm}^{-1}\approx 749\ \mathrm{K}
$$

$$
R(300\ \mathrm{K})=e^{-749/300}=e^{-2.50}\approx 0.082,\qquad R(600\ \mathrm{K})=e^{-749/600}=e^{-1.25}\approx 0.287
$$

**第四步：测温灵敏度**。对 $\ln R=-\theta/T$ 求导：

$$
\frac{d\ln R}{dT}=\frac{\theta}{T^2}=\frac{749}{300^2}\approx 0.0083\ \mathrm{K}^{-1}
$$

**300 K** 附近每升 **1 K**，比值增大约 **0.8%**——光谱强度比测到百分位精度，温度就能定到 **K 量级**。

**实用注意**：**（1）**严格公式还要乘散射光频率的四次方等仪器/矩阵元因子 $\left((\nu_L+\tilde{\nu})/(\nu_L-\tilde{\nu})\right)^4$，用已知温度的样品标定后消掉；**（2）**激光本身会加热样品——测出的 $R$ 偏高既是信号也是警示，做二维材料（**MoS$_2$**、**WS$_2$** 等 TMD）拉曼时尤其要控制功率，否则"测温度"变成"造温度"；**（3）**空间分辨率约 **1 μm**，正适合测器件热点、激光加热区的局部温度——这是热电偶够不着的尺度，也是拉曼测温在二维材料与器件热管理研究中的价值所在。

> **通俗理解**：斯托克斯是"往银行存一个声子"，随时能办；反斯托克斯是"取一个声子"，账户里得先有存款。存款余额（声子布居）由温度决定，所以"取款业务量 ÷ 存款业务量"就是一支光谱温度计。低温账户空空如也，反斯托克斯几乎消失；越热余额越多，蓝移线越长个子。

---

本文档由课堂笔记整理扩展而成，并对照 QMind「量子与统计」知识库（Lecture 11 微观状态与微正则系综、Lecture 12 正则系综与玻耳兹曼分布、Lecture 13 经典气体的统计应用、Lecture 14 固体热容与局域磁矩，王江涛，PKU MSE；参考汪志诚《热力学·统计物理》§6–§9）补全。2026 年 12 月 1 日整体重排为七部分：第一部分八个公式的逐行推导与自由能极小原理；第二部分单原子理想气体全流程检验与重力场气柱拓展；第三部分能量均分定理、维里定理与速度分布的普适性；第四部分麦克斯韦分布、泻流与分子束统计；第五部分配分函数因子化、少能级系统与局域磁矩；第六部分量子振子统一推导与爱因斯坦/德拜固体热容；第七部分能量涨落、点缺陷与拉曼测温。重复推导已合并：麦克斯韦速度分布、量子振子与声子布居、二能级熵各只完整推导一次，其余各处直接引用。Lecture 12–14 课后练习全部覆盖。所有公式均经 KaTeX 排版。
