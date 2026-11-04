# Lecture 7 选择题 · 对易关系、时间演化与谐振子

> 共 30 题：概念辨析 13 题、计算 11 题、材料应用 6 题。覆盖对易子代数与正则对易关系、相容性与 CSCO、测量顺序、广义不确定关系与最小不确定态、时间演化与守恒量、谐振子升降算符、矩阵元与选择定则、级数解法对照、相干态、多模式与声子。每题附答案与解析。

## 第 01 题 · 概念

设 $A,B,C$ 为任意算符，下列对易子恒等式中正确的是？

A. $[A,BC]=[A,B]C+[A,C]B$
B. $[A,BC]=[A,B]C+B[A,C]$
C. $[A,BC]=A[B,C]+B[A,C]$
D. $[A,BC]=[A,B]+[A,C]$

> **答案**：B
>
> **解析**：$[A,BC]=ABC-BCA$，插入 $BAC-BAC$ 即得 $[A,B]C+B[A,C]$。$B$ 必须留在第二项的左边，漏写或位置写错都是最常见的代数错误。推论：$[x,p^2]=[x,p]p+p[x,p]=2i\hbar p$。

## 第 02 题 · 辨析

为什么位置算符与动量算符只能是无穷维矩阵？

A. 因为它们的本征值是连续的，连续谱只能由无穷维矩阵表示
B. 因为平面波无法归一化，有限维基放不下
C. 因为 $\mathrm{tr}(XP-PX)=0$ 而 $\mathrm{tr}(i\hbar I)=i\hbar N\ne0$，与 $[x,p]=i\hbar$ 矛盾
D. 因为有限维矩阵都是厄米的，而 $x$ 与 $p$ 不厄米

> **答案**：C
>
> **解析**：有限维矩阵的迹满足循环不变性，$\mathrm{tr}(XP-PX)=\mathrm{tr}(XP)-\mathrm{tr}(PX)=0$；但若 $[x,p]=i\hbar$，两边取迹得 $\mathrm{tr}(i\hbar I)=i\hbar N$（$N$ 为维数）非零。矛盾说明有限维矩阵不可能满足正则对易关系——这是位置、动量谱连续性的深层代数原因（"迹矛盾"四环节：循环不变性→代入→$i\hbar N\ne0$→必须无穷维）。

## 第 03 题 · 概念

三维空间中位置与动量的对易关系是？

A. $[x_i,p_j]=i\hbar\delta_{ij}$，且 $[x_i,x_j]=[p_i,p_j]=0$
B. $[x_i,p_j]=i\hbar\varepsilon_{ijk}x_k$
C. $[x_i,p_j]=i\hbar$，与方向无关
D. $[x_i,p_j]=i\hbar\delta_{ij}$，但 $[x_i,x_j]\ne0$

> **答案**：A
>
> **解析**：只有同一方向的共轭对不对易，不同方向的位置与动量相容（如 $[x,p_y]=0$）。$x$ 各分量之间、$p$ 各分量之间也都对易。这正是 $L_z=xp_y-yp_x$ 等角动量分量有明确定义的前提。

## 第 04 题 · 计算

由 $[x,p]=i\hbar$ 可推出 $[x,f(p)]$ 等于？

A. $i\hbar f'(x)$
B. $-i\hbar f'(x)$
C. $i\hbar f(p)$
D. $i\hbar f'(p)$

> **答案**：D
>
> **解析**：将 $f(p)$ 按幂级数展开，逐项用 $[x,p^n]=i\hbar\,n\,p^{n-1}$，求和即 $[x,f(p)]=i\hbar f'(p)$。注意是 $f$ 对 $p$ 求导，不是对 $x$。类似地 $[p,g(x)]=-i\hbar g'(x)$，负号在这一条。

## 第 05 题 · 辨析

关于"两个厄米算符对易 $\Leftrightarrow$ 存在共同本征基"的定理，下列说法正确的是？

A. 只要 $[A,B]=0$，$A$ 的每一个本征态都自动是 $B$ 的本征态
B. 若 $A$ 有简并本征值，需要在简并子空间内把 $B$ 对角化，才能选出一组共同本征态
C. 该定理只对非简并情形成立
D. 该定理要求 $A$ 与 $B$ 的谱都连续

> **答案**：B
>
> **解析**：由 $[A,B]=0$ 得 $A(B|a\rangle)=B(A|a\rangle)=a(B|a\rangle)$，即 $B|a\rangle$ 仍在 $A$ 的本征值 $a$ 的子空间内。若该子空间简并（维数大于 1），$B|a\rangle$ 不必正比于 $|a\rangle$，需在子空间内把 $B$ 对角化；$g=1$ 时 $|a\rangle$ 本身就是共同本征态。"当且仅当"两个方向都要会证。

## 第 06 题 · 概念

关于完备相容观测量集（CSCO），下列说法错误的是？

A. CSCO 中的算符两两对易
B. CSCO 的共同本征态必须非简并，即本征值组唯一标记态
C. CSCO 的成员个数固定为 3 个
D. 氢原子取 $\hat H,L^2,L_z$ 为 CSCO，计入自旋后需再加 $S_z$

> **答案**：C
>
> **解析**：CSCO 的大小随体系自由度增长，并不固定。三维势箱用 $H_x,H_y,H_z$；氢原子（不含自旋）用 $\hat H,L^2,L_z$；含自旋的电子要再加 $S_z$，得 $|n,l,m,m_s\rangle$ 四个量子数（化学电子排布的 $(n,l,m_l,m_s)$ 正源于此）。判定要点："两两对易 + 本征值组唯一标记态"两条缺一不可。

## 第 07 题 · 计算

对 $|+z\rangle$ 依次做 $S_z$、$S_x$、$S_z$ 三次测量（均取 $+$ 结果），相应的投影算符复合 $P_{+z}P_{+x}P_{+z}$ 等于？

A. $\frac12 P_{+z}$
B. $\frac14 P_{+z}$
C. $P_{+z}$
D. $\frac12 P_{+x}$

> **答案**：A
>
> **解析**：$P_{+z}P_{+x}P_{+z}=\langle+z|P_{+x}|+z\rangle\,P_{+z}=|\langle+x|+z\rangle|^2P_{+z}=\frac12P_{+z}$。中间因子 $1/2$ 就是"穿过 $S_x$ 测量后仍存活为 $|+z\rangle$ 的概率幅模方"。去掉中间的 $S_x$ 测量，复合投影回到 $P_{+z}$——"看一眼"本身是有物理代价的操作。

## 第 08 题 · 辨析

证明 $\sigma_A\sigma_B\ge\frac12|\langle[A,B]\rangle|$ 的关键步骤中，取虚部的原因是？

A. 实部恒为零，取虚部才有非零贡献
B. 只有虚部能写成对易子的平均值，$\mathrm{Im}\langle f|g\rangle=\langle[A,B]\rangle/2i$
C. 虚部大于实部，给出的下界更紧
D. 因为 $\langle f|g\rangle$ 本身是纯虚数

> **答案**：B
>
> **解析**：构造偏差矢量 $|f\rangle=(A-\langle A\rangle)|\psi\rangle$、$|g\rangle=(B-\langle B\rangle)|\psi\rangle$，Schwarz 不等式给出 $\sigma_A^2\sigma_B^2\ge|\langle f|g\rangle|^2\ge(\mathrm{Im}\langle f|g\rangle)^2$。而 $\mathrm{Im}\langle f|g\rangle=(\langle f|g\rangle-\langle g|f\rangle)/2i=\langle[A,B]\rangle/2i$，只有虚部携带对易子信息。右边取模是因为 $\langle[A,B]\rangle$ 为纯虚数（厄米算符对易子的平均值必为纯虚数）。

## 第 09 题 · 辨析

关于不确定关系中的标准差 $\sigma_A$，下列说法正确的是？

A. 它是测量仪器的分辨率极限
B. 它是单次测量读数的误差
C. 它是测量对体系造成的扰动
D. 它是同一制备态重复测量的统计涨落，$\sigma_A^2=\langle A^2\rangle-\langle A\rangle^2$，与仪器精度无关

> **答案**：D
>
> **解析**：$\sigma_A$ 描述制备态本身的内禀涨落：同一制备重复无穷多次，读数分布的宽度。仪器再精密，涨落依然存在。"不确定关系是因为仪器不够好"是经典误读；测量扰动是另一层次的问题（误差-扰动关系），不能直接塞进 $\sigma$——$\sigma$ 是无扰动态的属性。

## 第 10 题 · 计算

广义不确定关系取等号的条件是偏差矢量成比例，对 $x$ 与 $p$ 求解该条件得到？

A. 平面波 $e^{ipx/\hbar}$
B. 洛伦兹函数
C. 高斯波包 $\psi\propto\exp[-(x-x_0)^2/4\sigma^2]\,e^{ip_0x/\hbar}$
D. 谐振子的第 2 激发态

> **答案**：C
>
> **解析**：等号条件 $(x-\langle x\rangle)|\psi\rangle=i\lambda(p-\langle p\rangle)|\psi\rangle$。记 $\langle x\rangle=x_0$、$\langle p\rangle=p_0$，代入 $p=-i\hbar\partial_x$：$(x-x_0)\psi=i\lambda(-i\hbar\partial_x-p_0)\psi=\lambda\hbar\,\psi'-i\lambda p_0\psi$，移项化为对数导数 $\psi'/\psi=(x-x_0)/\lambda\hbar+ip_0/\hbar$，积分得 $\psi\propto\exp[-(x-x_0)^2/(2\lambda\hbar)]\,e^{ip_0x/\hbar}$，令 $2\lambda\hbar=4\sigma^2$ 即 $\psi\propto\exp[-(x-x_0)^2/4\sigma^2]\,e^{ip_0x/\hbar}$——高斯包乘平面波相位。谐振子基态恰好是高斯函数，因此 $\sigma_x\sigma_p=\hbar/2$——基态就是最小不确定态，绝非偶然。压缩态则把圆捏成椭圆：一方向更尖、另一方向更扁，面积（乘积）不变。

## 第 11 题 · 应用

关于压缩态，下列说法正确的是？

A. 压缩态把 $\sigma_x$ 压到 $\hbar/2$ 以下、$\sigma_p$ 相应膨胀，乘积仍为 $\hbar/2$，LIGO 用它压低引力波测量的相位噪声
B. 压缩态可以同时压低两个方向的涨落，从而突破海森堡极限
C. 压缩态只存在于理论中，尚未在实验上实现
D. 压缩态的总涨落乘积可以小于 $\hbar/2$

> **答案**：A
>
> **解析**：压缩态是"牺牲一边保乘积"：一个方向的涨落被压到极小，另一方向相应膨胀，乘积保持 $\hbar/2$（理想情形）。LIGO 自 2019 年起注入压缩光，压低相位涨落方向以提高干涉仪灵敏度（PRL 123, 231107 (2019)）。"突破 $\hbar/2$"的说法是错误的——测不准从限制变成了可调度的资源，但乘积底线不变。

## 第 12 题 · 计算

定态哈密顿量 $\hat H$ 不含时，态随时间演化 $|\psi(t)\rangle=U(t)|\psi(0)\rangle$，演化算符为？

A. $U(t)=e^{iHt/\hbar}$
B. $U(t)=e^{-iHt/\hbar}$
C. $U(t)=e^{-Ht/\hbar}$
D. $U(t)=e^{-iH/\hbar t}$

> **答案**：B
>
> **解析**：代入薛定谔方程 $i\hbar\partial_t|\psi\rangle=H|\psi\rangle$ 验证：$i\hbar\cdot(-iH/\hbar)e^{-iHt/\hbar}|\psi(0)\rangle=H|\psi(t)\rangle$。指数上的 $i$ 保证 $U$ 幺正、概率守恒。注意 $e^{-H/kT}$（无 $i$）不是幺正的，是统计权重——两者形式相似、性质完全不同。

## 第 13 题 · 概念

海森堡绘景中算符的演化规则是？

A. $A_H(t)=U(t)A\,U^\dagger(t)$
B. $A_H(t)=A\,U(t)$
C. $A_H(t)=U^\dagger(t)A\,U(t)$，且 $dA_H/dt=(i/\hbar)[H,A_H]$
D. $A_H(t)=U(t)A$

> **答案**：C
>
> **解析**：海森堡绘景把演化"挂"在算符上：$A_H=U^\dagger AU$，态不动。对 $U=e^{-iHt/\hbar}$ 求导即得运动方程 $dA_H/dt=(i/\hbar)[H,A_H]$——形式上正是经典哈密顿方程的量子版。注意对易子顺序是 $[H,A_H]$，写成 $[A_H,H]$ 差一个负号。两种绘景的平均值公式严格相同。

## 第 14 题 · 计算

力学量 $A$ 平均值随时间变化的普遍公式为？

A. $d\langle A\rangle/dt=\langle[A,H]\rangle$
B. $d\langle A\rangle/dt=(i/\hbar)\langle[H,A]\rangle$
C. $d\langle A\rangle/dt=\langle\partial A/\partial t\rangle$
D. $d\langle A\rangle/dt=(i/\hbar)\langle[H,A]\rangle+\langle\partial A/\partial t\rangle$

> **答案**：D
>
> **解析**：第一项来自态演化，第二项是算符显含时间的直接贡献。代 $A=x$ 得 $d\langle x\rangle/dt=\langle p\rangle/m$，代 $A=p$ 得 $d\langle p\rangle/dt=-\langle V'(x)\rangle$——埃伦费斯特定理的普遍形式，也是作业第 1 题的推导工具。

## 第 15 题 · 辨析

力学量 $G$ 是守恒量的充分必要条件是？

A. $[G,H]=0$ 且 $G$ 不显含时间
B. $[G,H]=0$，显含时间与否无所谓
C. $G$ 不显含时间即可
D. $\langle G\rangle$ 不随时间变化

> **答案**：A
>
> **解析**：把两个条件代入平均值演化公式，两项都为零。更强的结论：$[G,H]=0$ 时 $G$ 与 $H$ 有共同本征基，各本征值分量的概率分布都不随时间变——守恒的不只是平均值，还有整个分布。两个条件缺一不可：显含时间的驱动场对应的量就不守恒。

## 第 16 题 · 辨析

对称变换 $U=e^{-i\theta G/\hbar}$ 满足 $U^\dagger HU=H$（做了变换物理不变）等价于？

A. $[G,H]=i\hbar$
B. $G$ 是厄米算符
C. $[G,H]=0$，即对称变换的生成元守恒
D. $G$ 与 $H$ 不对易

> **答案**：C
>
> **解析**：把 $U=e^{-i\theta G/\hbar}$ 展开到一阶：$U^\dagger HU=(1+i\theta G/\hbar)H(1-i\theta G/\hbar)=H+(i\theta/\hbar)[G,H]$，要求等于 $H$ 即得 $[G,H]=0$。这是诺特定理的量子力学版本：每一种对称性都送一个守恒量（平移→动量、转动→角动量、时间平移→能量、空间反演→宇称）。

## 第 17 题 · 辨析

关于守恒量与定态，下列说法正确的是？

A. 守恒量与定态是同一个概念
B. 守恒量是力学量的性质（$[G,H]=0$，与态无关）；定态是态的性质（$|\psi\rangle$ 是 $H$ 的本征态）——两个概念正交
C. 定态中所有力学量的平均值都随时间变化
D. 非定态中守恒量的概率分布必然随时间变化

> **答案**：B
>
> **解析**：守恒量对一切态都有不随时间变的分布（只要与 $H$ 对易且不显含时间）；定态中一切不含时力学量的分布都不变。非定态中守恒量（如自由粒子的动量）的分布依然不变——所以两者正交，不能混用。辨析题常客，用"性质归属"一句话对仗作答。

## 第 18 题 · 辨析

若体系存在两个互不对易的守恒量 $G_1,G_2$（都与 $H$ 对易但 $[G_1,G_2]\ne0$），则？

A. 能级必然非简并
B. 两个守恒量无法同时测量，体系物理矛盾
C. 能级一定连续
D. 能级一般简并

> **答案**：D
>
> **解析**：$H$ 的本征态可以取 $G_1$ 的本征态，也可以取 $G_2$ 的本征态；因 $[G_1,G_2]\ne0$，两组态不重合，同一能量对应多个不同态。典型例子：氢原子中 $L_x,L_y,L_z$ 都与 $H$ 对易但互不对易，导致 $l$ 重简并。注意"只对易不守恒、只守恒不对易"都不行——关键词是"互不对易的守恒量"。

## 第 19 题 · 计算

谐振子升降算符 $a=\sqrt{\frac{m\omega}{2\hbar}}(x+\frac{ip}{m\omega})$、$a^\dagger=\sqrt{\frac{m\omega}{2\hbar}}(x-\frac{ip}{m\omega})$，其基本对易关系为？

A. $[a,a^\dagger]=-1$
B. $[a,a^\dagger]=i\hbar$
C. $[a,a^\dagger]=1$
D. $[a,a^\dagger]=N$

> **答案**：C
>
> **解析**：展开 $[a,a^\dagger]=\frac{m\omega}{2\hbar}(-\frac{i}{m\omega}[x,p]+\frac{i}{m\omega}[p,x])$，代入 $[x,p]=i\hbar$、$[p,x]=-i\hbar$：$\frac{m\omega}{2\hbar}[(-\frac{i}{m\omega})(i\hbar)+(\frac{i}{m\omega})(-i\hbar)]=\frac{m\omega}{2\hbar}(\frac{\hbar}{m\omega}+\frac{\hbar}{m\omega})=1$。这是谐振子代数解法的出发点，推导必须能现场完成（两次对易子展开、系数归一）——"送分题也是送命题"。

## 第 20 题 · 辨析

谐振子能级 $E_n=(n+\frac12)\hbar\omega$ 的推导中，确定能级下界的关键论证是？

A. 波函数在无穷远必须趋于零
B. $\langle N\rangle=\langle a^\dagger a\rangle=\|a|\psi\rangle\|^2\ge0$，本征值不能无限下降，阶梯在 $a|0\rangle=0$ 处触底
C. 能量本征值必须是实数
D. 势能必须大于等于零

> **答案**：B
>
> **解析**：$\langle N\rangle$ 是 $a|\psi\rangle$ 的模方（注意是模方，不是普通期望值），非负。若本征值可无限下降，会与非负性矛盾，故阶梯必有底。设触底态为 $|0\rangle$，$a|0\rangle=0$，于是 $N|0\rangle=0$，$E_0=\hbar\omega/2$。零点能是"阶数非负"这条几何事实的必然产物。对照角动量：一组态上下都有界（$-j\le m\le j$），谐振子只有下界。

## 第 21 题 · 计算

升降算符对能量本征态的作用为？

A. $a^\dagger|n\rangle=\sqrt{n+1}\,|n+1\rangle$，$a|n\rangle=\sqrt n\,|n-1\rangle$
B. $a^\dagger|n\rangle=n\,|n+1\rangle$，$a|n\rangle=(n-1)|n-1\rangle$
C. $a^\dagger|n\rangle=|n+1\rangle$，$a|n\rangle=|n-1\rangle$
D. $a^\dagger|n\rangle=\sqrt{n!}\,|n+1\rangle$，$a|n\rangle=\sqrt{(n-1)!}\,|n-1\rangle$

> **答案**：A
>
> **解析**：系数由归一化确定：$\|a^\dagger|n\rangle\|^2=\langle n|aa^\dagger|n\rangle=\langle n|(N+1)|n\rangle=n+1$，所以 $a^\dagger|n\rangle=\sqrt{n+1}|n+1\rangle$；同理 $a|n\rangle=\sqrt n|n-1\rangle$。这两个公式是计算一切谐振子矩阵元的万能钥匙；$|n\rangle=(a^\dagger)^n|0\rangle/\sqrt{n!}$ 的 $\sqrt{n!}$ 也常被误写。

## 第 22 题 · 辨析

谐振子电偶极跃迁的选择定则是 $\Delta n=\pm1$，其原因是？

A. 光子只能携带 $\hbar\omega$ 的能量
B. 能级是等间距的
C. 跃迁算符 $x$ 是厄米的
D. $x=\sqrt{\hbar/2m\omega}\,(a+a^\dagger)$ 只含单级升降算符，$\langle n'|x|n\rangle\ne0$ 仅当 $n'=n\pm1$

> **答案**：D
>
> **解析**：电偶极跃迁矩阵元正比于 $\langle n'|x|n\rangle$，而 $x$ 是 $a$ 与 $a^\dagger$ 的线性组合，只能升降一级。注意适用条件：电偶极 + 谐振子势；非谐项（$x^3,x^4$）会打开 $\Delta n=\pm2,\pm3$ 等泛频通道。$x$ 是"单级梯子"，$x^2$ 是"双级梯子"。

## 第 23 题 · 计算

谐振子第 $n$ 个本征态中 $\langle x^2\rangle$ 与维里定理？

A. $\langle x^2\rangle=(\hbar/2m\omega)n$，$\langle V\rangle=E_n/3$
B. $\langle x^2\rangle=(\hbar/2m\omega)(2n+1)$，且 $\langle T\rangle=\langle V\rangle=E_n/2$
C. $\langle x^2\rangle=(\hbar/2m\omega)(2n+1)$，且 $\langle T\rangle=2\langle V\rangle$
D. $\langle x^2\rangle=(\hbar/m\omega)(n+\frac12)$，且 $\langle T\rangle=\langle V\rangle$

> **答案**：B
>
> **解析**：$(a+a^\dagger)^2=a^2+aa^\dagger+a^\dagger a+a^{\dagger2}$。对角元：$a^2$、$a^{\dagger2}$ 项改变量子数 2 个单位，贡献为零；$\langle n|aa^\dagger|n\rangle=\langle n|N+1|n\rangle=n+1$，$\langle n|a^\dagger a|n\rangle=n$，合计 $2n+1$。于是 $\langle x^2\rangle=(\hbar/2m\omega)(2n+1)$，$\langle V\rangle=\frac12 m\omega^2\cdot\frac{\hbar}{2m\omega}(2n+1)=\frac12(n+\frac12)\hbar\omega=E_n/2$，动能同值——维里定理，与经典谐振子时间均分完全同构。

## 第 24 题 · 辨析

谐振子本征态中 $\langle n|x^3|n\rangle=0$，其本质原因是？

A. 数值巧合，算出来恰好为零
B. $x^3$ 是非厄米算符
C. $x^3$ 连接 $\Delta n=\pm1,\pm3$ 的态，永远到不了对角；根子是被积函数的奇宇称
D. 谐振子势的对称性使三阶矩定义不明确

> **答案**：C
>
> **解析**：$x^3\propto(a+a^\dagger)^3$ 展开后各项改变量子数 $\pm1,\pm3$，没有 $\Delta n=0$ 的对角贡献。深层原因是 $|n\rangle$ 具有确定宇称，$x^3$ 奇宇称，偶宇称态夹奇宇称算符的期望必为零。这是结构性的（奇宇称），不是"恰好为零"。

## 第 25 题 · 计算

谐振子本征态中 $\langle n|x^4|n\rangle$ 等于？

A. $\frac{3\hbar^2}{4m^2\omega^2}(2n^2+2n+1)$
B. $\frac{\hbar^2}{4m^2\omega^2}(2n+1)$
C. $\frac{3\hbar^2}{4m^2\omega^2}n^2$
D. $\frac{\hbar^2}{m^2\omega^2}(2n^2+2n+1)$

> **答案**：A
>
> **解析**：$x^4=(\hbar/2m\omega)^2(a+a^\dagger)^4$。展开的 16 项中只有含 2 个 $a$、2 个 $a^\dagger$ 的 6 项对角元非零，逐项用 $a|n\rangle=\sqrt n\,|n-1\rangle$、$a^\dagger|n\rangle=\sqrt{n+1}\,|n+1\rangle$ 计算，得 $n(n-1)$、$n^2$、$n(n+1)$、$n(n+1)$、$(n+1)^2$、$(n+1)(n+2)$，求和 $=6n^2+6n+3$。于是 $\langle n|x^4|n\rangle=(\hbar/2m\omega)^2(6n^2+6n+3)=\frac{3\hbar^2}{4m^2\omega^2}(2n^2+2n+1)$。这就是 $x^4$ 非谐项一级微扰修正能级的核心矩阵元（作业第 3 题）。

## 第 26 题 · 计算

谐振子 $|\psi(0)\rangle=\frac{1}{\sqrt2}(|0\rangle+|1\rangle)$ 演化后？

A. $\langle x\rangle(t)$ 恒为零，定态与叠加态一样静止
B. $\langle x\rangle(t)=(\hbar/2m\omega)\cos\omega t$（振幅漏了根号）
C. $\langle x\rangle(t)=\sqrt{\hbar/2m\omega}\,\cos 2\omega t$（频率是能级差的 2 倍）
D. $\langle x\rangle(t)=\sqrt{\hbar/2m\omega}\,\cos\omega t$，概率密度形状随时间变化（两态叠加的特征）

> **答案**：D
>
> **解析**：时间依赖全部来自交叉项：$\langle x\rangle(t)=\frac12(\langle0|x|1\rangle e^{-i\omega t}+\langle1|x|0\rangle e^{+i\omega t})=\langle0|x|1\rangle\cos\omega t$，代入 $\langle0|x|1\rangle=\sqrt{\hbar/2m\omega}$。振幅是基态特征长度量级，无经典对应参数。定态 $\langle x\rangle=0$（$x$ 连 $\Delta n=\pm1$ 无对角元）；两态叠加的概率密度形状随时间变，与相干态"形状不变、中心平移"形成对照。

## 第 27 题 · 辨析

谐振子的级数解法中，无穷级数若不截断将按 $e^{+\xi^2/2}$ 发散，截断条件给出？

A. $\varepsilon=2n$，即 $E_n=n\hbar\omega$
B. $\varepsilon=n+\frac12$，即 $E_n=(n+\frac12)\hbar\omega$
C. $\varepsilon=2n+1$，即 $E_n=(n+\frac12)\hbar\omega$
D. $\varepsilon=2n+2$，即 $E_n=(n+1)\hbar\omega$

> **答案**：C
>
> **解析**：令渐近行为 $u(\xi)\sim e^{-\xi^2/2}$，余下幂级数需在某阶截断成多项式（厄米多项式），截断条件为 $\varepsilon=2n+1$，即 $E_n=(n+\frac12)\hbar\omega$。不截断时级数高阶行为 $\sim e^{+\xi^2/2}$，波函数不可归一。级数法与代数法殊途同归——两种语言（波函数 vs 算符）的对接点。

## 第 28 题 · 辨析

关于相干态 $a|\alpha\rangle=\alpha|\alpha\rangle$，下列说法错误的是？

A. 它是非厄米算符 $a$ 的本征态，$\alpha$ 是复数
B. 相干态是能量本征态，粒子数确定
C. 光子数服从泊松分布，$\Delta n=|\alpha|$，相对涨落 $1/|\alpha|$
D. 演化后 $\alpha(t)=\alpha e^{-i\omega t}$，包络形状不变、中心做经典简谐运动，是激光的量子模型

> **答案**：B
>
> **解析**：相干态不是能量本征态（它是 $a$ 的本征态，而 $a$ 非厄米），它是能量本征态按泊松权重的叠加：$|\alpha\rangle=e^{-|\alpha|^2/2}\sum_n\frac{\alpha^n}{\sqrt{n!}}|n\rangle$。平均粒子数 $|\alpha|^2$，涨落 $\Delta n=|\alpha|$。演化只是相位旋转，波包形状不变——"最接近经典"的量子态。

## 第 29 题 · 概念

多模式（多个独立谐振子）量子化后？

A. $[a_k,a_{k'}^\dagger]=\delta_{kk'}$，$[a_k,a_{k'}]=[a_k^\dagger,a_{k'}^\dagger]=0$，态用占据数 $|n_1,n_2,\dots\rangle$ 标记
B. $[a_k,a_{k'}^\dagger]=\delta_{kk'}$，但不同模式的产生算符之间不对易
C. $[a_k,a_{k'}^\dagger]=0$，不同模式之间也对易
D. 多模式体系的哈密顿量不再能写成各模式之和

> **答案**：A
>
> **解析**：每个模式有自己的升降算符，不同模式之间全对易，只有同一模式满足 $[a_k,a_k^\dagger]=1$。总哈密顿量 $H=\sum_k\hbar\omega_k(a_k^\dagger a_k+\frac12)$，态由各模式占据数标记。这就是"晶体振动 = 无穷多独立振子"到声子图像的代数基础。

## 第 30 题 · 应用

关于声子光谱的选择定则，下列说法正确的是？

A. 红外活性要求极化率变化，拉曼活性要求偶极矩变化
B. 硅的一阶声子既是红外活性又是拉曼活性
C. 同核双原子分子的振动对红外和拉曼都静默
D. 红外活性要求振动改变偶极矩（极性晶体如 GaAs 的光学声子），拉曼活性要求改变极化率（Si 的 520 cm⁻¹ 峰）；同核晶体 Si 一阶红外静默、拉曼可见

> **答案**：D
>
> **解析**：红外吸收需要振动偶极矩变化（极性材料），拉曼散射需要极化率变化（同核材料也可，如 Si、TMD 的 A1g/E2g 峰）。Si 的一阶声子红外静默但拉曼可见（约 520 cm⁻¹，对应声子能量约 64 meV）。N2、O2 无纯转动红外谱但拉曼可测——同一判据的两处应用。
