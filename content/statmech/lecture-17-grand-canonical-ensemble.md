# 第 17 讲　巨正则系综与粒子交换

> **课程**：材料学中的量子与统计  
> **讲次**：Lecture 17 · 巨正则系综与粒子交换（课件 19 页）  
> **教师**：王江涛（北京大学材料科学与工程学院）  
> **整理**：按课件顺序整理，公式统一用 LaTeX 重排。

---

## 本讲主线

粒子能自由进出系统时，实验控制的是化学势 $\mu$ 而不是粒子数 $N$。巨正则系综以 $(T,V,\mu)$ 为独立变量，让 $E$ 和 $N$ 都涨落；巨配分函数 $\Xi$ 统一给出平均粒子数、内能、压强、熵和巨热力势。

逻辑链：

$$
p
\;\longrightarrow\;
\mu
\;\longrightarrow\;
\mu VT\ \text{分布}
\;\longrightarrow\;
\Xi
\;\longrightarrow\;
\text{热力学量 / 涨落}
\;\longrightarrow\;
\text{吸附、溶解、电池}
$$

---

## 1. 粒子自由进出系统

### 1.1 三类实验，同一种边界条件

| 实验 | 控制量 | 观测量 |
|---|---|---|
| 多孔材料吸附 CO₂ | CO₂ 分压 $p$ | 吸附量 $(\mathrm{mmol\,g^{-1}})$ |
| 金属–氢体系 Pd–H | H₂ 分压 $p$ | H/Pd 原子比 |
| 氧化物薄膜的氧空位 | O₂ 分压 $p$ | 氧空位浓度 |

共同点：$T$、$V$ 固定，粒子自由进出。$N$ 不再由实验直接给定，而由气氛的化学势 $\mu$ 决定。

### 1.2 分压与化学势一一对应

恒温下，理想气体的分压与化学势满足

$$
\mu=\mu^{\circ}+k_BT\ln\frac{p}{p^{\circ}}.
$$

因此

$$
\text{换一个分压}
\quad\Longleftrightarrow\quad
\text{换一组 }(T,V,\mu)\text{ 平衡条件}.
$$

平衡时，样品与气氛的化学势相等：

$$
\mu_{\text{样品}}=\mu_{\text{气氛}}.
$$

### 1.3 $\mu VT$ 系综：三个固定量，两个涨落量

| 固定量 | 实现方式 | 共轭量 |
|---|---|---|
| $T$ | 热浴接触 | $E$ 涨落 |
| $V$ | 刚性壁 | 不涨落 |
| $\mu$ | 与气氛连通 | $N$ 涨落 |

开系的热力学基本方程为

$$
dU=T\,dS-p\,dV+\mu\,dN.
$$

$V$ 固定时 $dV=0$，于是

$$
dU=T\,dS+\mu\,dN.
$$

化学势的物理意义：

$$
\mu=\left(\frac{\partial U}{\partial N}\right)_{S,V},
$$

即在 $S,V$ 不变时，往系统里加一个粒子所需的能量。

> 演示（课件 p4）：8 个独立吸附位，只调高 $\mu$，平衡占据 $8\theta$ 增大；瞬时 $N$ 一直涨落，但长时间平均是 $8\theta$。这正是“$N$ 是随机变量”的直观含义。

---

## 2. 从吸附位到巨配分函数

### 2.1 单个吸附位：两种状态

每个位点最多吸附一个粒子，只有空位和占位两种状态：

| 状态 | $N$ | $E$ | 权重 |
|---|---|---|---|
| 空位 | 0 | 0 | $w_0=1$ |
| 占位 | 1 | $\varepsilon$ | $w_1=e^{-\beta(\varepsilon-\mu)}$ |

其中

$$
\beta=\frac{1}{k_BT}.
$$

### 2.2 单点巨配分函数与占据率

$$
\Xi_1=w_0+w_1=1+e^{-\beta(\varepsilon-\mu)}.
$$

两个状态的概率分别为

$$
P_0=\frac{1}{\Xi_1},
\qquad
P_1=\frac{e^{-\beta(\varepsilon-\mu)}}{\Xi_1}.
$$

占据率

$$
\theta=P_1
=\frac{e^{-\beta(\varepsilon-\mu)}}{1+e^{-\beta(\varepsilon-\mu)}}
=\frac{1}{1+e^{\beta(\varepsilon-\mu)}}
=\frac{1}{1+e^{-\beta(\mu-\varepsilon)}}.
$$

这是费米型占据函数。注意：这里的“费米型”来自每个位点最多放一个粒子的排除，不是量子统计。

- $\mu$ 越高，$w_1/w_0=e^{\beta(\mu-\varepsilon)}$ 越大，$\theta$ 越大；
- $\varepsilon$ 越高，占位所需的能量越高，$\theta$ 越小。

### 2.3 $M$ 个独立位点

$$
\Xi=\Xi_1^M,
\qquad
\bar N=M\theta.
$$

$\theta$ 与位点数 $M$ 无关。

### 2.4 一般形式

$$
P(N,s)=\frac{e^{-\beta(E_{Ns}-\mu N)}}{\Xi},
$$

$$
\Xi=\sum_N\sum_s e^{-\beta(E_{Ns}-\mu N)}.
$$

---

## 3. 粒子源与巨正则分布

### 3.1 系统与源

系统 $S$ 与热源、粒子源 $R$ 接触，复合系统孤立：

$$
E_s+E_r=E^{(0)},
\qquad
N+N_r=N^{(0)}.
$$

系统远小于源，所以源的温度 $T$ 与化学势 $\mu$ 固定。

### 3.2 等概率原理

复合系统每个微观态等概率。系统处于 $(N,s)$ 的概率正比于源的状态数：

$$
P(N,s)\propto \Omega_r\left(N^{(0)}-N,\ E^{(0)}-E_s\right).
$$

### 3.3 对源的熵做一阶展开

$$
\begin{aligned}
\ln\Omega_r\left(N^{(0)}-N,\ E^{(0)}-E_s\right)
\approx\;& \ln\Omega_r(N^{(0)},E^{(0)})\\
&-N\left(\frac{\partial\ln\Omega_r}{\partial N_r}\right)
-E_s\left(\frac{\partial\ln\Omega_r}{\partial E_r}\right).
\end{aligned}
$$

定义

$$
\beta\equiv\left(\frac{\partial\ln\Omega_r}{\partial E_r}\right)_{N_r}
=\frac{1}{k_BT},
$$

$$
\alpha\equiv\left(\frac{\partial\ln\Omega_r}{\partial N_r}\right)_{E_r}
=-\frac{\mu}{k_BT}.
$$

$\alpha$ 的符号来自源的熵微分：

$$
dS_r=\frac{1}{T}dE_r-\frac{\mu}{T}dN_r,
$$

而 $S_r=k_B\ln\Omega_r$，所以

$$
d\ln\Omega_r=\beta\,dE_r-\beta\mu\,dN_r.
$$

### 3.4 巨正则分布

$$
\boxed{
\rho_{Ns}=\frac{1}{\Xi}e^{-\alpha N-\beta E_s}
}
$$

其中

$$
\Xi=\sum_N\sum_s e^{-\alpha N-\beta E_s}.
$$

由于 $\alpha=-\beta\mu$，也可写成

$$
\rho_{Ns}=\frac{1}{\Xi}e^{-\beta(E_s-\mu N)}.
$$

**逻辑链**：

$$
\begin{aligned}
&\text{复合系统孤立 + 等概率}
&&\Rightarrow P\propto\Omega_r,\\
&\text{源很大}
&&\Rightarrow \ln\Omega_r\ \text{只取一阶},\\
&\text{一阶系数}
&&\Rightarrow \beta,\ \alpha=-\beta\mu,\\
&\text{归一化}
&&\Rightarrow
\rho_{Ns}=\frac{1}{\Xi}e^{-\alpha N-\beta E_s}.
\end{aligned}
$$

---

## 4. 巨配分函数的几种写法

### 4.1 与正则配分函数的关系

$$
\Xi=\sum_N e^{-\alpha N}Z_N,
$$

其中 $Z_N$ 是 $N$ 个粒子的正则配分函数。巨正则分布就是对正则分布按粒子数加权求和。

### 4.2 经典表达式

$$
\rho_N(q,p)\,d\Omega
=\frac{1}{\Xi}\frac{e^{-\alpha N-\beta E(q,p)}}{N!h^{Nr}}\,d\Omega,
$$

$$
\Xi=\sum_N\frac{e^{-\alpha N}}{N!h^{Nr}}\int e^{-\beta E}\,d\Omega.
$$

### 4.3 近独立粒子

非定域系统在经典极限下

$$
Z_N=\frac{Z_1^N}{N!},
$$

于是

$$
\Xi=\sum_N\frac{(e^{-\alpha}Z_1)^N}{N!}
=\exp\left(e^{-\alpha}Z_1\right).
$$

理想气体：

$$
\ln\Xi=e^{-\alpha}Z_1=\bar N.
$$

### 4.4 逸度

$$
z\equiv e^{-\alpha}=e^{\beta\mu},
$$

$$
\Xi=\sum_N z^N Z_N.
$$

$z$ 称为逸度（fugacity）。

---

## 5. 巨正则系综的热力学公式

给定 $T,V,\mu$ 时，粒子数与能量都是统计平均值：

$$
\bar N=-\frac{\partial\ln\Xi}{\partial\alpha},
\qquad
U=-\frac{\partial\ln\Xi}{\partial\beta}.
$$

广义力与压强：

$$
Y=-\frac{1}{\beta}\frac{\partial\ln\Xi}{\partial y},
\qquad
p=\frac{1}{\beta}\frac{\partial\ln\Xi}{\partial V}.
$$

熵：

$$
S=k_B\left(
\ln\Xi
-\alpha\frac{\partial\ln\Xi}{\partial\alpha}
-\beta\frac{\partial\ln\Xi}{\partial\beta}
\right).
$$

巨热力势：

$$
J=U-TS-\mu N=-k_BT\ln\Xi.
$$

与 $J=-pV$ 合并得

$$
pV=k_BT\ln\Xi.
$$

---

## 6. 粒子数涨落与系综选择

### 6.1 涨落公式

记 $\Delta N=N-\bar N$，则

$$
\left\langle(\Delta N)^2\right\rangle
=-\frac{\partial\bar N}{\partial\alpha}
=k_BT\left(\frac{\partial\bar N}{\partial\mu}\right)_{T,V}
=\bar N^2\frac{k_BT\kappa_T}{V}.
$$

相对涨落：

$$
\frac{\left\langle(\Delta N)^2\right\rangle}{\bar N^2}
=\frac{k_BT\kappa_T}{V}
\propto\frac{1}{\bar N}.
$$

- 宏观系统 $\sim 1/\sqrt{\bar N}$，可以忽略，三种系综给出相同热力学量；
- 两相共存区与气液临界点上 $\kappa_T$ 发散，粒子数涨落反常增大。

### 6.2 理想气体与泊松分布

单原子理想气体：

$$
\ln\Xi=e^{-\alpha}Z_1,
\qquad
Z_1=V\left(\frac{2\pi m}{h^2\beta}\right)^{3/2}.
$$

热力学量：

$$
\bar N=\ln\Xi,
\qquad
pV=\bar Nk_BT,
\qquad
U=\frac{3}{2}\bar Nk_BT,
$$

$$
\mu=-k_BT\ln\frac{Z_1}{\bar N}.
$$

涨落：

$$
\left\langle(\Delta N)^2\right\rangle=\bar N,
\qquad
\frac{\sqrt{\left\langle(\Delta N)^2\right\rangle}}{\bar N}
=\frac{1}{\sqrt{\bar N}}.
$$

小体积 $v$ 内有 $N$ 个分子的概率服从泊松分布：

$$
P(N)=\frac{\bar N^N}{N!}e^{-\bar N},
\qquad
\bar N=nv.
$$

应用：稀薄气体计数、光子计数、单分子探测的散粒噪声。

### 6.3 例：小体积内的粒子数涨落

在气体中取边长 $L$ 的立方体作为开系，其余部分作为源。

空气（$300\ \mathrm{K}$、$1\ \mathrm{atm}$，$n=2.45\times10^{25}\ \mathrm{m^{-3}}$）：

| 边长 $L$ | 平均粒子数 $\bar N$ | 相对涨落 |
|---|---|---|
| $10\ \mathrm{nm}$ | $\approx 24$ | $20\%$ |
| $100\ \mathrm{nm}$ | $\approx 2.45\times10^{4}$ | $0.64\%$ |
| $1\ \mu\mathrm{m}$ | $\approx 2.45\times10^{7}$ | $0.02\%$ |

液态水（$25^{\circ}\mathrm{C}$）：$nk_BT\kappa_T=0.062$，相对涨落只有理想气体的约四分之一（$\sqrt{0.062}\approx0.25$）。

计算依据：

$$
\left\langle(\Delta N)^2\right\rangle
=\bar N\,nk_BT\kappa_T,
$$

理想气体 $nk_BT\kappa_T=1$。

**意义**：纳米尺度上浓度与密度不再是确定数，分子模拟的取样体积受此限制。

### 6.4 三种系综对照

| 系综 | 给定 | 分布 | 特性函数 |
|---|---|---|---|
| 微正则 | $N,V,E$ | $\rho_s=1/\Omega$ | $S=k_B\ln\Omega$ |
| 正则 | $N,V,T$ | $\rho_s=e^{-\beta E_s}/Z$ | $F=-k_BT\ln Z$ |
| 巨正则 | $\mu,V,T$ | $\rho_{Ns}=e^{-\alpha N-\beta E_s}/\Xi$ | $J=-k_BT\ln\Xi=-pV$ |

宏观系统三者给出相同的热力学量。

数值方法：分子动力学的 NVE、NVT 模拟和巨正则蒙特卡罗（GCMC），分别对应三种系综。

---

## 7. 粒子交换的材料实例

### 7.1 吸附现象与朗缪尔等温线

吸附面上有 $N_0$ 个吸附中心，每个最多吸附一个分子，被吸附分子的能量为 $-\varepsilon_0$。

吸附 $N$ 个分子有 $\binom{N_0}{N}$ 种排法，因此

$$
\Xi=\left(1+e^{-\alpha+\beta\varepsilon_0}\right)^{N_0}.
$$

平均吸附数：

$$
\bar N=-\frac{\partial\ln\Xi}{\partial\alpha}
=\frac{N_0}{e^{\alpha-\beta\varepsilon_0}+1}.
$$

覆盖率：

$$
\theta=\frac{\bar N}{N_0}
=\frac{p}{p+p_0(T)},
$$

其中

$$
p_0=k_BT\left(\frac{2\pi mk_BT}{h^2}\right)^{3/2}
e^{-\varepsilon_0/k_BT}.
$$

两个极限：

- 低压时 $\theta\propto p$；
- 高压时 $\theta\to1$，趋于饱和；
- 温度升高，$p_0$ 变大，吸附量下降。

### 7.2 例：氢在金属中的溶解（西韦特定律）

H₂ 在金属表面解离成两个 H 原子，进入间隙位。一个氢原子的化学势等于氢分子的一半：

$$
\mu_H=\frac{1}{2}\mu_{H_2}
\quad\Longrightarrow\quad
e^{-\alpha_H}\propto p^{1/2}.
$$

占据率：

$$
\theta=\frac{\sqrt{p/p_0}}{1+\sqrt{p/p_0}}.
$$

低压时

$$
\theta\approx\sqrt{\frac{p}{p_0}}\propto p^{1/2}.
$$

这就是西韦特定律（Sieverts' law）：溶解度正比于压强的平方根。压强升高 $100$ 倍，溶解量只增加 $10$ 倍。

材料实例：

- Pd、Ti、Zr 大量吸氢；
- 钢中溶入的氢引起氢脆；
- 储氢合金有平台压强。

对比：若以 H₂ 分子整体占位（不解离），则回到 Langmuir，低压 $\theta\propto p$。**粒子以什么形式进入，决定 $p$ 的幂次。**

### 7.3 锂电池开路电压（课件小结提及）

开路电压由两电极锂化学势差决定：

$$
eV_{\mathrm{OC}}
=\mu_{\mathrm{Li}}^{\text{负极}}
-\mu_{\mathrm{Li}}^{\text{正极}}.
$$

充放电过程就是锂离子在化学势差驱动下从一个电极移动到另一个电极。

---

## 8. 小结

- **开放系统**：给定 $T,V,\mu$，能量和粒子数都可涨落。
- **计算**：巨配分函数 $\Xi$ 统一求平均粒子数、内能和巨热力势。
- **应用**：吸附、溶解与电池电压均涉及粒子交换和化学势平衡。
- **下一讲**：玻色统计与费米统计。

---

## 9. 课后作业

### 9.1 二维吸附

设单原子理想气体与固体吸附面接触达到平衡，被吸附的原子可以在吸附面上作二维运动，其能量为

$$
\frac{p^2}{2m}-\varepsilon_0,
$$

束缚能 $\varepsilon_0>0$。试根据巨正则分布求吸附面上被吸附原子的面密度与气体温度和压强的关系。

### 9.2 理想气体的粒子数

稀薄单原子理想气体

$$
Z_N=\left(\frac{V}{\lambda^3}\right)^N\frac{1}{N!},
$$

求 $\Xi$、平均粒子数与相对涨落。

### 9.3 作业提示

**第 1 题**：把吸附原子看成吸附面上的二维理想气体：

$$
Z_N=\frac{1}{N!}\left(\frac{A}{\lambda^2}\right)^N e^{\beta N\varepsilon_0},
$$

$$
\Xi_s
=\exp\left(e^{-\alpha+\beta\varepsilon_0}\frac{A}{\lambda^2}\right).
$$

面密度

$$
n_s=\frac{\bar N}{A}
=\frac{e^{-\alpha+\beta\varepsilon_0}}{\lambda^2}.
$$

用气相的 $e^{-\alpha}=(p/k_BT)\lambda^3$ 消去 $\alpha$：

$$
n_s=\frac{p}{k_BT}\,\lambda\,e^{\varepsilon_0/k_BT}
\propto p\,T^{-3/2}e^{\varepsilon_0/k_BT}.
$$

**第 2 题**：

$$
\Xi=\exp\left(e^{-\alpha}\frac{V}{\lambda^3}\right),
\qquad
\bar N=\ln\Xi=e^{-\alpha}\frac{V}{\lambda^3},
$$

$$
\frac{\sqrt{\left\langle(\Delta N)^2\right\rangle}}{\bar N}
=\frac{1}{\sqrt{\bar N}}.
$$

---

## 10. 自测题

1. 吸附位是经典粒子，为什么 $\theta$ 长得像费米分布？
2. 为什么宏观系统相对涨落约为 $1/\sqrt{\bar N}$，而临界点附近会“失控”？
3. 同样是吸附，为什么 H 原子给出 $\sqrt{p}$，而 Langmuir 给出 $p$？
