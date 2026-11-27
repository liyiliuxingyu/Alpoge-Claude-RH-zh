# Alpöge–Claude 关于黎曼猜想的论证

**The Alpöge–Claude Argument for the Riemann Hypothesis**

Jimmie Adriazola

（亚利桑那州立大学数学与统计科学学院；亚利桑那州立大学 Simon A. Levin 数学、计算与建模科学中心）

2026 年 11 月 26 日 · 2020 数学主题分类：11M26, 11M06, 11G05, 11F27, 11F70, 11F80, 14G40

> 中文翻译。原文：*The Alpöge–Claude Argument for the Riemann Hypothesis*，Jimmie Adriazola，2026-11-26（源码仓库：github.com/jimjamzola/RH-Alpoge-Reconstruction）。

## 摘要

本文依据 Luke Sernau、他在 Anthropic 的同事以及 Claude 所做的 Lean 4 重构，重建了 Levent Alpöge 与 Claude 的行列式论证。Alpöge 的出发点来自 Stepanov：后者通过在每一点处构造具有高重零点的辅助函数，给出了有限域上曲线有理点个数的界。Alpöge 寻求这种重数在整数上的类比。相继的 theta 提升通过在惰性素数处不断提高的整除性提供了这一类比。对长度为 $x$ 的和，Claude 提出了约 $\sqrt{x}$ 个提升构成的链。短整形式平移的格拉姆行列式上界，以及把它们补全为格基所得的下界，给出了光滑化素数和的一个单侧平方根界。对临界线右侧的每个假定零点，Alpöge 选取素数 $d$，使得用勒让德符号 $(\cdot/d)$ 扭曲狄利克雷特征后，和的变换在该零点处仍保留一个极点，而 Landau 定理排除了这种情形。本原狄利克雷 $L$ 函数的函数方程把临界带内位于临界线左侧的零点反射为共轭特征在右侧的零点，于是无零点半平面给出广义黎曼猜想（GRH）。本工作稿给出了向行列式判据的条件归约的书面证明；把其余 Lean 论证转化为“所需算术假设在每一充分大截断处对 theta 提升同时成立”的证明，其工作仍在继续。

---

## 译者说明

- 本文件是该论文的完整中文翻译，由 AI 依据论文公开的 LaTeX 源码逐段译出；章节、定理/命题/引理/推论/假设的编号、公式编号（含自定义标签 (D)、(★) 等）与原文一致。
- 数学式保留原始 LaTeX 记法（`$...$` 与 `$$...$$`），与原文逐字符一致；用支持 LaTeX 的阅读器（或随附的 HTML 版）可正确渲染。
- 参考文献按**首次引用顺序**编号，因此编号与原 PDF 的参考文献表顺序不同，条目内容相同。
- 人名一般保留拉丁原文；经典术语按通行中文译法。译文力求忠实，但不构成对原文数学内容的独立验证；学术引用请以原文为准。

---

## 1 引言

Alpöge 把这一构造追溯到 Stepanov 方法 [1]，并把选取长度约 $\sqrt{x}$ 的提升链以处理长度 $x$ 的 von Mangoldt 和这一想法归功于 Claude [2]。Zhang 刻画了整除性沿链的累积 [3]。Slijepčević 讨论了斜率不等式与 Stepanov 辅助函数的关系 [4]，而 Rubinstein 给出向 zeta 函数的一个加权素数幂估计的归约 [5]。

固定一个狄利克雷特征 $\chi$，并设 $L(\rho,\chi)=0$，其中 $1/2<\Re\rho<1$。对数导数在 $\rho$ 处有极点，但其素数和中的系数不保持固定符号。行列式计数满足 $n\equiv1\pmod{q_0}$ 的素数幂，其权重为非负的 $1-(n/d)$，其中 $d$ 是辅助素数，$(n/d)$ 是勒让德符号。由特征正交性，相应的 Dirichlet 级数是若干对数导数之差的和。某个二次扭曲的零点可能抵消 $\rho$ 处的贡献。我们选取 $d$ 总在固定 $\rho$ 之后进行，以排除这种抵消。

设 $q_0$ 是 $18480$ 的正整数倍，$d$ 是与 $q_0/2-1\pmod{q_0}$ 同余的素数。称 $(q_0,d)$ 为允许对（permissible）。对容许数据 $D$（其主截断为 $x$，§8），记 $m$ 为其提升链的长度，$b$ 为其整权重，$f$ 为其 CM 域的无限位个数。令 $a=xb$，并令 $\mathcal{T}_D$ 为 (2.5) 中定义的带号超出量。行列式界为


$$
m\mathcal{T}_D\le fa(\log b)^5. \tag{D}
$$


**假设 S（每个主截断处的行列式界）.** 对每个允许对 $(q_0,d)$ 与每个 $0<\eta<1/100$，存在 $X_0=X_0(q_0,d,\eta)$，使得对每个整数 $x\ge X_0$，在定理 3.1 于该 $x$ 与 $\eta$ 处构造的族中，至少有一个数据满足 (D)。


**定理 1.1（解析蕴含）.** 设假设 S 成立。则对每个正模数 $q$ 与每个狄利克雷特征 $\chi\bmod q$，$L(s,\chi)$ 在 $\Re s>1/2$ 上非零，$1$ 处的主极点除外。$0<\Re s<1$ 内的每个零点实部均为 $1/2$。$\zeta(s)$ 在负偶数之外的每个零点实部均为 $1/2$。


由命题 2.1，带号超出量在主截断 $x$ 处含一个光滑化余项、在次截断 $x_1$ 处含两个余项，其模数分别为 $q_0$ 与 $1$。等差数列中的素数定理控制次截断。在主截断处，除以 $m\ge\sqrt{x}$ 即得单侧界。素数 $d$（它为 $\rho$ 而选）也给出 Landau 定理 [6,7] 所需的实留数符号。阈值 $X_0$ 可以依赖于这个 $d$，因此论证不需要关于 $\rho$ 高度的一致估计。反之，在 GRH 下，每个容许数据在构造尺度上都满足 $m|\mathcal{T}_D|\le fa(\log b)^5$，其中固定 $(q_0,d,\eta)$ 且截断充分大（推论 7.2）。

为从算术上得到 (D)，我们从短整形式的平移中选取一个独立族。该族的上、下行列式界含有相同的主高度。定理 12.1 在第 9、10.6、11.8 节的假设下将其消去。若在所需的每个截断处都有同一个数据满足这些假设，则推论 12.2 给出假设 S。附录 E 记录了仍被假定的那些估计。

完成该族的代价决定了其两个矩估计所需的精度。在辅助列界与命题 12.3 的其他假设下，同一映射的阶为 $b^{-1}(\log b)^{-A}$ 的规范化误差在 $A>202/\eta$ 时即已足够。A.4–A.6 节构造框架，并在三种分裂情形下由规范化曲线恒等式导出局部 Taylor 见证。D.5 节给出一个整数，它在挠层次上一致地界定奇 Tate 扭曲上闭链。对扭曲 Selmer 多项式的联立构造而言，表示、其标量惯性以及其局部条件都在辅助素数选定之前就已固定（§G.1 与 §G.2）。对 theta 提升的 Hecke 成分验证这些性质，仍属于 §11.8 中假设 R 的一部分。


# 第一部分　从行列式估计到狄利克雷零点


## 2 用行列式度量的超出量

固定如假设 S 中那样的允许对 $(q_0,d)$。于是 $q_0$ 是 $18480$ 的正整数倍，而 $d$ 是与 $q_0/2-1\pmod {q_0}$ 同余的素数。特别地 $d\equiv7\pmod 8$ 且 $(q_0,d)=1$。对模数 $q\ge1$（与 $d$ 互素），记 $\chi_d(n)=(n/d)$ 并定义


$$
\begin{align}
\lambda_{d,q}(n)&=\mathbf 1_{n\equiv1\bmod q}\Lambda(n)(1-\chi_d(n)), \\ R_{d,q}(y)&=\sum_{1\le n\le y}\lambda_{d,q}(n)(1/n-1/y)
             -\frac{\log y}{\varphi(q)}-c_{d,q},\qquad y\ge1. \tag{2.1}
\end{align}
$$

取 $c_{d,q}=G_{d,q}(1)$，其中 $G_{d,q}$ 是 (2.3) 中的对数导数平均。该值为实数，并且是使 $R_{d,q}(y)\to0$ 成立的唯一选择（引理 4.1）。对 $1\le z\le a$，令 $v_z(n)=(a/n-a/z)_+$。于是


$$
\sum_{n\le a}\lambda_{d,q}(n)v_z(n)
 =a\left[R_{d,q}(z)+\frac{\log z}{\varphi(q)}+c_{d,q}\right]. \tag{2.2}
$$

这里 $w_+=\max(w,0)$，且关于 $n$ 的求和从 $1$ 开始。


### 2.1 固定中心化常数

设 $Q\ge1$，并设 $d$ 是与 $Q$ 互素的奇素数。记 $L_\eta(s)=L(s,\eta)$，其中特征在非单位元上作零延拓，欧拉积取在所示层次上。由狄利克雷 $L$ 函数的经典解析延拓与非零性，$\Re s\ge1$ 内唯一的奇点为主特征在 $1$ 处的极点，且该处无零点。为消去此极点，令


$$
D_\eta(s)=
 \begin{cases}
 (s-1)L(s,\eta),&\eta\text{ principal},\\
 L(s,\eta),&\eta\text{ nonprincipal}.
 \end{cases}
$$

每个 $D_\eta$ 都是整函数，且 $D_\eta(1)\ne0$。每个扭曲 $\eta\chi_d$ 在层次 $Qd$ 处非主。由中国剩余定理，它在这样的整数上取值为 $-1$：该整数同余于 $1$ 模 $Q$，且模 $d$ 为二次非剩余。


取 (2.1) 中的权，令


$$
G_{d,Q}(s)=\frac1{\varphi(Q)}\left[
  \sum_{\eta\bmod Q}\left(\frac{D'_{\eta\chi_d}}{D_{\eta\chi_d}}
                             -\frac{D'_\eta}{D_\eta}\right)(s)-1\right]. \tag{2.3}
$$

对 $\Re s>1$，正交性与绝对收敛的对数导数给出


$$
\begin{align}
\sum_{n\ge1}\lambda_{d,Q}(n)n^{-s}
 &=\frac1{\varphi(Q)}\sum_{\eta\bmod Q}
       \left(\frac{L'_{\eta\chi_d}}{L_{\eta\chi_d}}-
             \frac{L'_\eta}{L_\eta}\right)(s) \\ &=G_{d,Q}(s)+\frac{s}{\varphi(Q)(s-1)}. \tag{2.4}
\end{align}
$$

对主特征，$D'_1/D_1=L'_1/L_1+1/(s-1)$。(2.3) 中的常数 $-1$ 补上 $s/(s-1)$ 中剩余的项。(2.3) 中所有对数导数在 $1$ 处正则，且 (2.4) 在 $(1,\infty)$ 上为实值。取极限得 $c_{d,Q}=\Re G_{d,Q}(1)=G_{d,Q}(1)$。


### 2.2 位的计数

在一个容许数据中，CM 域为 $E=\mathbb{Q}(\sqrt{-d},\zeta_{q_1})$，其中 $q_0\mid q_1$，且 $q_0,q_1$ 有相同的素因子。$E$ 的无限位与 $\Phi=(\mathbb Z/q_1)^\times$ 等同，其代表元取为延拓 $\mathbb{Q}(\sqrt{-d})$ 的一个固定嵌入者。记 $\Phi_a$ 为 $1\bmod q_0$ 的完整纤维，$\Phi_b$ 为 $-1\bmod q_0$ 的纤维中指定的稀疏子集。记


$$
A=|\Phi_a|,\quad B=|\Phi_b|,\quad f=|\Phi|=A\varphi(q_0),\quad
 L=\log b,\quad A\le BL.
$$

在 $x\le x_1\le a=xb$ 下，权 $\kappa(\tau)$ 取 $b=a/x$（在 $\Phi_b$ 上）而在其他处取 $a/x_1$。对整数 $t$，令 $u(t)$ 为其类（若它是模 $q_1$ 的单位），否则令其为 $\Phi$ 的单位元。对 $0\le y\le a$，令


$$
\begin{align}
S(y,\tau)&=\sum_{n\le a}\lambda_{d,1}(n)
       \big(y/n-\kappa(u(-n)\tau)\big)_+, \\ S_0&=a\left(\log a-\frac1f\sum_{\tau\in\Phi}\log\kappa(\tau)+c_{d,1}\right),
 &\mathcal{T}_D&=\sum_{\tau\in\Phi_a}\big(S(a,\tau)-S_0\big). \tag{2.5}
\end{align}
$$


**命题 2.1（双截断恒等式）.** 对每个容许数据，


$$
\mathcal{T}_D=a\left\{B\big[R_{d,q_0}(x)-R_{d,q_0}(x_1)\big]+A R_{d,1}(x_1)\right\}. \tag{2.6}
$$


**证明.** 固定 $n$。若 $n\equiv1\bmod q_0$，则它是模 $q_1$ 的单位，乘以 $u(-n)$ 给出从 $\Phi_a$ 到 $-1$ 的纤维的双射。恰有 $B$ 个像属于 $\Phi_b$。若 $n$ 是其他类中的单位，则像纤维与 $\Phi_b$ 不交。若 $n$ 不是单位，则 $u(-n)=1$，且 $\Phi_a$ 与 $\Phi_b$ 不交。因此，对各位求和 $S(a,\tau)$ 得


$$
\sum_{n\le a}\left[A\lambda_{d,1}(n)v_{x_1}(n)
    +B\lambda_{d,q_0}(n)\big(v_x(n)-v_{x_1}(n)\big)\right].
$$

在两个截断处应用 (2.2)。$c_{d,q_0}$ 的两个副本相消。剩余主项之和为


$$
a\left[A(\log x_1+c_{d,1})
       +\frac{B}{\varphi(q_0)}\log(x/x_1)\right].
$$

这等于 $AS_0$，因为 $\sum_{\tau}\log\kappa(\tau)=f\log(a/x_1)-B\log(x/x_1)$ 且 $f=A\varphi(q_0)$。减去 $AS_0$ 即得 (2.6)。∎


**推论 2.2（单个数据）.** 对每个满足逐点估计 (D) 的容许数据 $D$，有


$$
R_{d,q_0}(x)\le\frac{\varphi(q_0)L^6}{m}
               +|R_{d,q_0}(x_1)|+L|R_{d,1}(x_1)|. \tag{2.7}
$$


**证明.** 从 (2.6) 解出 $R_{d,q_0}(x)$，得 $\mathcal{T}_D/(aB)+R_{d,q_0}(x_1)-(A/B)R_{d,1}(x_1)$。由于 $aB>0$，(D) 给出第一项的上界 $(A/B)\varphi(q_0)L^5/m$。利用 $A/B\le L$ 并对两个次截断误差取绝对值。∎


主截断处的 $1/m$ 增益来自 (D)。第 12 节通过在同一提升族上比较行列式，在算术假设下导出 (D)。


## 3 每个大尺度上的容许数据


固定 $q_0>0$，它为 $18480$ 的正倍数，并固定一个素数 $d\equiv q_0/2-1\pmod {q_0}$。于是 $d\equiv7\pmod8$ 且 $(q_0,d)=1$。令 $K=\mathbb Q(\sqrt{-d})$。对每个充分大的指定长度 $x$，我们构造一个容许数据的秩、位权与层次。


**定理 3.1.** 固定 $0<\eta<1/100$。每个充分大的整数 $x$ 都可作为 $(q_0,d)$ 的某个容许数据的长度。取 $L=\log b$ 时，可以取


$$
x_1=\lfloor\exp(x^{\eta/6})\rfloor,\qquad
 x^\eta<L\le x^\eta+1,\qquad \sqrt{x}\le m<2\sqrt{x}. \tag{3.1}
$$

位计数满足 $f=A\varphi(q_0)$ 与 $0<A/B\le L$。特别地最终 $\log x_1\ge x^{\eta/12}$。$x$ 的阈值可以依赖于 $q_0,d,\eta$。


**秩、模数与权.** 记 $Y=\log x$，$W=x^{\eta/6}$。选取 $m=2^u$ 与 $r=3^v$ 分别为不小于 $\sqrt{x}$ 与 $x^5$ 的最小幂。于是 $r<3x^5$。令


$$
s=22u,\quad o=2^s=m^{22},\quad
 \ell_0=3^{\lfloor\log_3s\rfloor+4},\quad
 A=3\ell_0 o,\quad q_1=q_0 A,\quad q_2=(q_0d)^{s+6}.
$$

这里 $27s<\ell_0\le81s$，且最终 $s<22+11Y/\log 2\le32Y$，故 $o,q_1,q_2^2$ 在 $x$ 中多项式有界（固定 $(q_0,d)$ 时）。取 $E=K(\zeta_{q_1})$。其无限位以延拓 $K$ 的一个固定嵌入的嵌入为代表，并以 $\Phi=(\mathbb Z/q_1)^\times$ 为指标。事实上，$K$ 的导子为 $d$，而分圆导子 $d,q_1$ 互素。模 $q_0$ 的约化是满射，其所有纤维的大小均为 $A$，因为 $q_0$ 与 $q_1$ 有相同的素因子。类为 $1\bmod q_0$ 的位组成 $\Phi_a$，大小为 $A$，且 $f=|\Phi|=A\varphi(q_0)$。关于塔及其无限位，见 [塔及其无限位](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Data/FieldsAndPlaces.lean)。

对 $x_1=\lfloor e^W\rfloor$，令 $b$ 为 $q_1x_1$ 的最小倍数，且严格大于 $e^{W^6}$，并令 $a=xb$。由于 $\log(q_1x_1)\le W+O_{q_0,d}(\log x)$，舍入代价至多 $e^{W^6}$（对大的 $x$）。因此


$$
W-1\le\log x_1\le W,\qquad W^6< L\le W^6+1.
$$

这些界给出 $10^6Y\le\log x_1$，$10^6\log x_1\le L$，$(\log x_1)^6\le L$，以及 $100\log L\le Y$。最后一个不等式用到 $100\eta<1$。此外，最终 $\log L$ 超过行列式数据中固定参数常数的 $10^{12}$ 倍。给 $\Phi_b$ 中的位赋权 $b$，其余位赋权 $a/x_1$。两个权都是正整数，且 $a/x_1\le b$ 对大的 $x$ 成立。


**一个大的稀疏纤维子集.** 令 $k=r+1-m$，$t=5r$，$D_*=kt$。行列式估计需要集合 $\Phi_b$，其中的位至少 $A/L$ 个，且都在 $-1\bmod q_0$ 的纤维中，具有如下性质：对所有素数 $p\le D_*$ 与整数 $0<i<j<\ell_0$，不存在三个元素 $\sigma,\tau,\rho$，使得 $\tau/\sigma\equiv\pm p^i$ 与 $\rho/\sigma\equiv\pm p^j$ 模 $q_1$ 中与 $p$ 互素的最大除数成立。符号彼此独立，三个位之间允许重复。记 $B=|\Phi_b|$。

这里 $D_*\ll x^{10}$，$o\ge x^{11}$，故最终 $2\ell_0(D_*+1)<o$。选取整数 $n\ge1$，它关于 $x$ 固定，且充分大使得最终 $o,q_2^2,m\le W^n$。由于 $W$ 最终支配 $Y$ 的每个固定幂，我们还有


$$
W\le o,\qquad(2\ell_0)^n\le W,\qquad
 3\ell_0 n2^n\le W^3 .
$$

令 $H$ 为 $2$ 的满足 $H^n\le o/W$ 的最大幂。则 $H\le W$，$o<W(2H)^n$，且 $(2\ell_0H)^n\le o$。

将 $\{0,\ldots,H-1\}^n$ 中的数字向量按 $2\ell_0H$ 进制编码（参见 [8]）。其中至少 $H^n/(nH^2)$ 个具有相同的平方欧几里得范数。令 $S\subset[0,o)$ 为相应的整数。考虑具有正整数系数 $c,c'$ 的同余


$$
(c+c')e_2\equiv ce_1+c'e_3\pmod o,\qquad
 e_1,e_2,e_3\in S,\quad c,c'>0,\quad c+c'\le2\ell_0 ,
$$

其中两侧的每个数字至多为 $(c+c')(H-1)<2\ell_0H$。故不发生进位。两端均小于 $(2\ell_0H)^n\le o$。因此该同余在每一位上都是等式。中间向量是同一球面上另外两个向量的凸组合，且两个系数均为正。平方范数的严格凸性迫使 $e_1=e_2=e_3$。

令 $g=1+3\ell_0q_0$，并取 $\Phi_b=\{-g^e\bmod q_1:e\in S\}$。若 $v_2(q_0)=v$，则 $v\ge4$，且 $g$ 的阶为 $2^s$（模 $2^{s+v}$），因为逐次平方将 $v_2(g^{2^i}-1)$ 从 $v$ 增至 $v+i$。于是这些位互不相同，且落在指定的纤维中。此外


$$
A=3\ell_0o
 <\frac{H^n}{nH^2}\,(3\ell_0 n2^n)WH^2
 \le B W^6\le BL .
$$

对奇 $p$，两个被禁止的比经平方去符号并取 $j,i$ 次幂后给出 $2j e_2\equiv2(j-i)e_1+2i e_3\pmod o$。故所有指数一致。由于 $2^{s+v}$ 整除 $q_1$ 中与 $p$ 互素的部分，第一个平方比将给出 $p^{2i}\equiv1\bmod 2^{s+1}$。恒等式 $v_2(p^{2i}-1)=v_2(p-1)+v_2(p+1)+v_2(i)$（对奇 $p$）蕴含 $2^s\le (p+1)2i$，与 $o$ 的选取矛盾。对 $p=2$，每个位模 $3\ell_0$ 有相同的剩余，故被禁止的第一个比给出 $4^i\equiv1\bmod 3\ell_0$。但 $4=1+3$ 在该处有阶 $\ell_0$，而 $0<i<\ell_0$。这证明了稀疏性。这些论证是 [稀疏位的构造](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Data/Existence.lean) 中数字球与阶的计算的特殊化。


**两个主层次素数.** 三个层次素数都必须是 $1\bmod q_2^2$。我们用到经典 Siegel–Walfisz 定理的如下推论。对固定的 $C>0$ 与所有充分大的 $W$，若 $1\le Q\le W^C$ 且 $W\le V\le W^C$，则存在素数 $p\equiv1\bmod Q$ 使 $V\le\log p\le V+W$。为看出这一点，令 $Z=e^{V+W}$。则 $Q\le(\log Z)^C$，故加权素数计数 $\sum_{p\le Z,\ p\equiv1\,(Q)}\log p$ 的主项为 $Z/\varphi(Q)$，误差为 $O_C(Z e^{-c_C\sqrt{\log Z}})$。该误差一致地为 $o(Z/\varphi(Q))$。删去 $e^V$ 以下的素数代价至多 $Ve^V=o(Z/\varphi(Q))$，因为 $V,Q$ 是 $W$ 的多项式。我们使用 Montgomery 与 Vaughan [6] 的素权 Siegel–Walfisz 估计。推论 11.19 给出冯·曼戈尔特形式。可读版采用 $Q=(q_0d)^{2(s+6)}$。这些层次上的实特征由固定模数 $(q_0d)^2$ 诱导。无零点区域与 Newman 围道论证于是给出 [受限素数窗口](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/Analytic/Primes.lean)。这里所用的经典估计允许非实效的阈值。

令 $h$ 为 $K$ 的类数。对 $i=0,\dots,h$，放置宽为 $W$、位于 $10L+2iW$ 的对数窗。它们互不相交，且包含于 $[10L,11L]$，因为最终 $(2h+1)W\le L$。上述估计取 $Q=q_2^2$ 时提供 $h+1$ 个不同素数，它们都在 $K$ 中分裂，因为均为 $1\bmod d$。在每个素数上方取一个素理想。其中两个有相同的理想类。对其下方的素数 $p_0,p_1$，第一个理想与第二个理想的共轭之积为主理想。其整生成元 $\alpha$ 满足 $\alpha\bar\alpha=M=p_0p_1$。特别地 $b^{20}\le M\le b^{22}$。


**与权匹配的层次.** 令 $\kappa_*=\exp(f^{-1}\sum_{\tau\in\Phi}\log\kappa(\tau))$，并令 $\delta_E$ 为根判别式。选定 $M$ 后令


$$
V_*=m\log\kappa_*+(m-1)\log(M\delta_E/(2\pi))
                    -\tfrac{15}{2}L .
$$

我们利用 $V_*$ 选取第三个层次素数，它现在已包含所选位的平均权。由于 $E\subseteq\mathbb Q(\zeta_{q_1d})$，根判别式塔不等式与分圆判别式公式给出 $1\le\delta_E\le q_1d\le b$（对所有大的 $x$）。又有 $1\le\kappa_*\le b$。于是最终 $19L\le\log(M\delta_E/(2\pi))\le23L$，且


$$
mL\le V_*\le24mL
$$

由于 $m\ge2$。模数 $q_2^2$ 与 $24mL$ 被 $W$ 的固定幂所界，且 $V_*\ge W$。再次应用素数窗估计，选取素数 $N\equiv1\bmod q_2^2$ 使 $V_*\le\log N\le V_*+W\le V_*+\sqrt L$。由于 $m\to\infty$，最终 $\log N\ge mL>11L$，故 $N$ 与 $p_0$、$p_1$ 不同。最后，$N\equiv1\bmod4$ 是两个整平方之和且 $\sqrt{-1}\in E$。于是 $N=\beta\bar\beta$，其中 $\beta\in\mathcal O_E$。这给出所需的层次与范数生成元 $\alpha$ 与 $\beta$。界 $\log x_1\ge W-1\ge\sqrt W=x^{\eta/12}$（对大的 $W$）完成了定理 3.1 的证明。可读版给出 [容许性的定义与 $V_*$ 的界](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Data/AdmissibleData.lean)，并证明 [给定整数长度下的最终存在性](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Data/Existence.lean)。


## 4 单侧素数定理

(2.7) 中的两个次余项都在 $x_1$ 处取值，其中 $q_0$ 与 $d$ 当 $x\to\infty$ 时固定。由于最终 $\log x_1\ge x^{\eta/12}$，$\log x_1$ 的充分大的负幂吸收这两个误差。


**引理 4.1（中心化与变差）.** 固定奇素数 $d$ 与正整数 $q$，后者与 $d$ 互素。对每个整数 $K\ge1$ 与所有充分大的 $y$，


$$
|R_{d,q}(y)|\le (\log y)^{-K}. \tag{4.1}
$$

对所有 $1\le u\le v$，有


$$
|R_{d,q}(v)-R_{d,q}(u)|\le 13(v-u)/u. \tag{4.2}
$$


**证明.** 记 $A_{d,q}(t)=\sum_{n\le t}\lambda_{d,q}(n)$ 与 $e(t)=A_{d,q}(t)-t/\varphi(q)$。对阶梯函数积分得


$$
R_{d,q}(y)=\int_1^y\frac{e(t)}{t^2}\,dt-c_{d,q}. \tag{4.3}
$$

每个 $n\le y$ 贡献 $\lambda_{d,q}(n)\int_n^y t^{-2}\,dt$。由 $0\le\lambda_{d,q}\le2\Lambda$ 与 Chebyshev 界 $\sum_{n\le t}\Lambda(n)\le6t$，我们有 $|e(t)|\le13t$。在 $[u,v]$ 上积分给出 (4.2)。

对 (4.1)，对模固定整数 $qd$ 的等差数列应用素数定理 [6]。在同余于 $1\bmod q$ 的简化类上，权 $1-\chi_d$ 由中国剩余定理求和为 $\varphi(d)$。在模 $qd$ 的非单位中，只有 $d$ 的幂可以贡献，总权为 $O_d(\log(2t))$。因此对每个固定的 $B>1$，


$$
A_{d,q}(t)=\frac{t}{\varphi(q)}+O_{q,d,B}\big(t/(\log t)^B\big)\qquad(t\ge2).
$$

故 $e(t)t^{-2}$ 在无穷远处可积。对实 $s>1$，分部求和与 (2.4) 给出


$$
s\int_1^\infty e(t)t^{-s-1}\,dt
 =\sum_{n\ge1}\lambda_{d,q}(n)n^{-s}-\frac{s}{\varphi(q)(s-1)}
 =G_{d,q}(s).
$$

由控制收敛令 $s\downarrow1$，得 $\int_1^\infty e(t)t^{-2}\,dt=G_{d,q}(1)=c_{d,q}$。故 $R_{d,q}(y)$ 是尾部积分的负值。取 $B=K+2$ 时该量为 $O_{q,d,K}((\log y)^{-K-1})$，从而对充分大的 $y$ 给出系数为一的 (4.1)。∎


形式化论证由正则化对数导数的定量陶伯型定理得到 (4.1)。这里用到的固定模素数定理由 $\Re s=1$ 附近的经典无零点估计推出。


**定理 4.2（所有实截断）.** 假设 S 成立。对每个 $q_0$、即 $18480$ 的倍数且 $q_0>0$，每个素数 $d\equiv q_0/2-1\pmod{q_0}$ 以及每个 $\varepsilon>0$，存在 $Y=Y(q_0,d,\varepsilon)$ 使得


$$
R_{d,q_0}(y)\le y^{-1/2+\varepsilon}\qquad(y\ge Y). \tag{4.4}
$$


**证明.** 选取 $0<\eta<1/100$ 使 $7\eta\le\varepsilon$，并选取整数 $K\ge24/\eta$。对每个充分大的整数 $x$，假设 S 给出定理 3.1 在 $x$ 处满足 (D) 的一个数据。在该数据上，(3.1) 给出 $m\ge\sqrt{x}$，$L\le2x^\eta$ 与 $\log x_1\ge x^{\eta/12}$。对 $q=q_0,1$，(4.1) 现在给出 $|R_{d,q}(x_1)|\le x^{-2}$。代入 (2.7) 得


$$
\begin{align}
R_{d,q_0}(x)&\le64\varphi(q_0)x^{-1/2+6\eta}
                 +(1+2x^\eta)x^{-2} \\ &\le C x^t,\qquad C=64\varphi(q_0)+3,\quad t=-1/2+6\eta .
\end{align}
$$

因子 $x^{-1/2}$ 来自 $m^{-1}$。对实 $y\ge2$，令 $x=\lfloor y\rfloor$。由于 $x\ge y/2$ 且 $-1\le t\le0$，有 $x^t\le2y^t$，而 (4.2) 将增量上界为 $26/y$。因此对充分大的 $y$，


$$
R_{d,q_0}(y)\le(2C+26)y^t\le y^{t+\eta}\le y^{-1/2+\varepsilon}.
$$ ∎


## 5 变换与其实留数

设 $d$ 为与 $Q$ 互素的奇素数。我们使用整函数 $D_\eta$ 及其来自 (2.3) 的正则化对数导数平均 $G_{d,Q}$。在 $y=e^v$ 下，光滑化余项的梅林变换成为拉普拉斯变换。


**命题 5.1（变换与留数）.** 令 $E(v)=R_{d,Q}(e^v)$，并先对 $\Re s>2$，令


$$
F(s)=\int_0^\infty E(v)e^{(1-s)v}\,dv.
$$

则


$$
F(s)=\frac{G_{d,Q}(s)/s-c_{d,Q}}{s-1}. \tag{5.1}
$$

其亚纯延拓在 $\Re s>0$ 内至多只有单极点，且在 $1$ 处正则。记


$$
n_Q(z)=\sum_{\eta\bmod Q}\operatorname{ord}_z D_\eta,
 \qquad n_{Q,d}(z)=\sum_{\eta\bmod Q}\operatorname{ord}_z D_{\eta\chi_d}.
$$

在正则点处留数为零，对 $\Re z>0$，$z\ne1$，有


$$
\operatorname{Res}_{s=z}F(s)
     =\frac{n_Q(z)-n_{Q,d}(z)}{\varphi(Q) z(1-z)} . \tag{5.2}
$$


**证明.** 对 $n$ 的贡献，积分从 $\log n$ 开始。直接积分给出


$$
\int_{\log n}^\infty (n^{-1}-e^{-v})e^{(1-s)v}\,dv
       =\frac{n^{-s}}{s(s-1)}.
$$

同一积分在 $\Re s$ 处与 $\lambda_{d,Q}(n)\ge0$ 求和后绝对收敛。$v/\varphi(Q)$ 与 $c_{d,Q}$ 的变换分别为 $1/[\varphi(Q)(s-1)^2]$ 与 $c_{d,Q}/(s-1)$。代入 (2.4) 消去双极点并给出 (5.1)。由于 $c_{d,Q}=G_{d,Q}(1)$，$1$ 处的奇点可去。在 $\Re z>0$ 内的其他位置，每个对数导数贡献其整因子的阶。扭曲的阶以正号进入 $G_{d,Q}$，未扭曲的以负号进入。除以 $z(z-1)$ 给出 (5.2)。∎


余项 $E$ 为实且可测。由于 $0\le\lambda_{d,Q}(n)\le2\log n$，与 $\sum_{n\le y}2\log(n)/n$ 比较，给出光滑化之和的界 $O(1+v^2)$（在 $y=e^v$ 处）。于是 $|E(v)|\ll_{d,Q}e^v$ 对 $v\ge0$ 成立。相应的形式化构造见 [整 $L$ 函数](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/Analytic/EntireLFunction.lean) 与 [极点处的素数余项](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeError.lean)。


### 5.1 实轴上的 Landau 论证

为从 $E$ 的上界推出全纯性，我们需要可能存在的实边界极点处留数的符号。如下形式的 Landau 奇点定理使该符号变得明确 [6][7]。


**引理 5.2（单侧 Landau 判据）.** 设 $E$ 在 $[0,\infty)$ 上实值可测，且 $|E(v)|\le Ce^v$。设其如上定义的变换 $F$ 亚纯延拓到 $\Re s>0$，且在该处至多只有单极点。固定 $\beta>0$。若最终 $E(v)\le e^{(\beta-1)v}$ 且


$$
\Re\operatorname{Res}_{s=u}F(s)\ge0
 \quad\text{for each real }u>\beta,
$$

则 $F$ 在 $\Re s>\beta$ 上全纯。


**证明.** 最终上界与初始有界区间上的 $|E(v)|\le Ce^v$ 给出常数 $K\ge1$，使得 $E(v)e^v\le K e^{\beta v}$ 对每个 $v\ge0$ 成立。定义正测度


$$
d\mu(v)=(K e^{\beta v}-E(v)e^v)\,dv
 \qquad(v\ge0).
$$

其拉普拉斯变换 $P(s)=\int e^{-sv}\,d\mu(v)$ 在 $\Re s>\max(2,\beta)$ 上收敛，其中


$$
P(s)=\frac K{s-\beta}-F(s).
$$

右端将 $P$ 亚纯延拓到 $\Re s>0$。令 $\alpha$ 为正积分的收敛横坐标，允许 $\alpha=-\infty$。局部绝对收敛使 $P$ 在 $\Re s>\alpha$ 上全纯。

设 $\alpha>\beta$。$P$ 的延拓在 $\alpha$ 处至多有一个单极点。其留数按假设实部非正，而


$$
\lim_{u\downarrow\alpha}(u-\alpha)P(u)
$$

是非负实数，因为 $P(u)$ 在该处是正积分。该极限等于留数，故留数为零，延拓在 $\alpha$ 处正则。

选取 $r>0$，使延拓在半径 $3r$、中心为 $\alpha$ 的圆盘上全纯，并令 $u=\alpha+r/2$。在收敛半平面内求导给出 $(-1)^kP^{(k)}(u)=\int v^k e^{-uv}\,d\mu(v)$。在 $u$ 处的 Taylor 级数在 $u-r<\alpha$ 处收敛。其在该点的各项非负，故单调收敛给出


$$
\sum_{k\ge0}\frac{r^k}{k!}\int v^k e^{-uv}\,d\mu(v)
   =\int e^{-(u-r)v}\,d\mu(v).
$$

这与 $\alpha$ 的定义矛盾。故 $\alpha\le\beta$，而由亚纯延拓的唯一性，$F=K/(s-\beta)-P$ 在整个 $\Re s>\beta$ 上成立。两项在该处均全纯。∎


因此下一节中的扭曲必须同时控制实轴上的留数以及在拟零点处的留数。


## 6 在指定盒内无零点的二次扭曲


设 $Q$ 为 $8$ 的正倍数，$a_0\bmod Q$ 是满足 $a_0\equiv7\pmod8$ 的单位类。对每个素数 $d\equiv a_0\pmod Q$，令 $\chi_d(n)=(n/d)$。我们将选取 $d$，其时机在固定包含拟零点的盒的高度 $H$ 与左边缘 $\beta$ 之后。


**命题 6.1.** 对 $H\ge0$ 与 $\beta>1/2$，存在素数 $d\equiv a_0\pmod Q$ 使得


$$
L(s,\xi\chi_d)\ne0
 \qquad (\xi\bmod Q,\ \Re s\ge\beta,\ |\Im s|\le H).
$$


只需处理 $1/2<\beta<1$，因为 $\beta=3/4$ 的盒包含所有同高度且 $\beta\ge1$ 的盒。令 $\delta=(\beta-1/2)/9$。一个零点迫使 theta 积分很大。它在二次符号上的平均给出例外素数个数的界。


### 6.1 用截断梅林变换检测

对 $j=0,1$ 与模不超过一的序列 $c(n)$，令


$$
w_j(y)=y^j e^{-\pi y^2},\qquad
 \theta_{j,c}(u)=u^{1/2}\sum_{n\ge1}c(n)w_j(nu),\qquad
 G_j(s)=\tfrac12\pi^{-(s+j)/2}\Gamma((s+j)/2).
$$

于是 $G_j$ 是 $w_j$ 的梅林变换。设 $\chi$ 为导子 $q$、奇偶性 $j$ 的本原非主特征。将 $j$ 在 $\theta$ 中省略，用 $\mu$ 表示 Möbius 函数，并对 $T\ge\sqrt q$，令


$$
J(\chi,T)=\int_{1/T}^{\infty}
       (|\theta_\chi(u)|+|\theta_{\mu\chi}(u)|)\frac{du}{u},\qquad
 M_T(s)=\int_{1/T}^{\infty}\theta_{\mu\chi}(u)u^{s-1/2}\frac{du}{u}.
$$


**引理 6.2.** 对 $T\ge\sqrt q$（高于仅依赖于 $\delta,H$ 的阈值），命题 6.1 的盒中零点 $s$（即 $L(s,\chi)$ 的零点）蕴含 $J(\chi,T)>T^{2\delta}$。


**证明.** 对 $\Re s>1$，逐项积分给出 $G_j(s)L(s,\chi)$（即 $\theta_\chi$ 在 $s-1/2$ 处的梅林变换）。对本原特征的泊松求和给出 $|\theta_\chi(u)|=|\theta_{\bar\chi}(1/(qu))|$。权 $w_j$ 为实，故 $|\theta_{\bar\chi}|=|\theta_\chi|$。于是无穷远处的高斯衰减给出零点处的快速衰减，并将梅林积分延拓到每个 $s$。在 $q^{-1/2}$ 处分裂，并在下段积分中作替换 $u\mapsto1/(qu)$，在 $\Re s=1/2$ 上得到


$$
|G_j(s)L(s,\chi)|\le 2\int_{q^{-1/2}}^\infty|\theta_\chi(u)|\frac{du}{u}
 \le2J(\chi,T),\qquad |M_T(s)|\le J(\chi,T).
$$

在 $\Re s=2$ 上，绝对收敛将 $\mu\chi$ 的完整梅林变换等同于 $G_j(s)/L(s,\chi)$。对 $0<u\le1$，高斯和给出 $|\theta_{\mu\chi}(u)|\ll u^{-1/2}$，故在 $1/T$ 处截断的代价为 $O(T^{-1})$，关于 $\chi$ 与 $\Im s$ 一致。狄利克雷级数一致地界定 $L(2+it,\chi)$，而 $w_j$ 的梅林积分界定 $G_j$（在整个 $1/2\le\Re s\le2$ 上）。因此


$$
F_T(s)=G_j(s)L(s,\chi)M_T(s)-G_j(s)^2
$$

为 $O(T^{-1})$（在 $\Re s=2$ 上）。若 $J(\chi,T)\le T^{2\delta}$，则 $\Re s=1/2$ 上的界给出该直线上的 $F_T(s)\ll T^{4\delta}$。对固定的 $\chi,T$，梅林积分给出带形内的有界全纯函数，且在其边界上连续。三线定理 [9] 现在给出：对 $\beta\le\Re s\le1$，


$$
|F_T(s)|\ll T^{4\delta(1-\omega)-\omega}\le T^{-2\delta},\qquad
 \omega=\frac{\Re s-1/2}{3/2}\ge6\delta .
$$

在 $L(s,\chi)$ 的零点处有 $|G_j(s)|^2\ll T^{-2\delta}$。对 $j=0,1$，gamma 因子在 $1/2\le\Re s\le1$、$|\Im s|\le H$ 上模有正下界，故大的 $T$ 导致矛盾。欧拉积排除 $\Re s>1$ 内的零点。∎


### 6.2 对二次符号的平均

对 $n\ge1$，令 $n^\circ$ 为其奇数部分，并令 $b_v(n)=\bigl(\frac{-v}{n^\circ}\bigr)$，即雅可比符号。对任一种奇偶性、任意 $|\alpha(n)|\le1$ 与 $u\ge1/T$，


$$
\sum_{1\le v\le T^2}|\theta_{j,\alpha b_v}(u)|^2
 \ll_{\delta} T^2u^{-2\delta}. \tag{6.1}
$$

高斯衰减允许在固定的 $u$ 处逐项展开。对一对 $n,m$，特征和为 $\sum_{v\le T^2}b_v(nm)$。当 $(nm)^\circ$ 为平方时，其模数至多为 $T^2$。利用 $|w_j(y)|\ll_A y^{-A}$ 取 $A=1/2+\delta$，给出这对贡献的界 $O_\delta(T^2u^{-2\delta}(nm)^{-1/2-\delta})$。写 $n=2^h t k^2$ 与 $m=2^i t l^2$，其中 $t$ 为奇无平方因子数，$k,l$ 为奇数。对 $h,i$ 求和得到几何级数。$t,k,l$ 的指数均为 $-1-2\delta$，故其余的和收敛。

当 $(nm)^\circ$ 非平方时，$b_v(nm)$ 等于一个固定符号乘以 $v$ 模 $(nm)^\circ$ 的非主特征。Pólya–Vinogradov [6] 给出区间和 $\ll ((nm)^\circ)^{1/2}(1+\log((nm)^\circ))\ll_\delta(nm)^{1/2+\delta/2}$。取 $A=3/2+\delta$ 给出每对 $O_\delta(u^{-2-2\delta}(nm)^{-1-\delta/2})$。对 $n,m$ 求和并利用 $u^{-2}\le T^2$ 即证 (6.1)。

用 $J_j(c,T)$ 表示定义 $J$ 的积分，其中系数为 $c$、奇偶性为 $j$。对 (6.1) 在 $v$ 上应用柯西–施瓦茨不等式，给出绝对值之和的界 $O_\delta(T^2u^{-\delta})$（对 $\alpha$ 与 $\mu\alpha$ 两者）。积分给出


$$
\sum_{v\le T^2,\ v\ge1} J_j(\alpha b_v,T)
 \ll_\delta T^2\int_{1/T}^\infty u^{-\delta-1}\,du
 \ll_\delta T^{2+\delta}. \tag{6.2}
$$


**证明.** [命题 6.1 的证明] 设 $\psi$ 为导子 $M\mid Q$ 的本原特征，它诱导 $\xi\bmod Q$。每个素数 $d\equiv a_0\pmod Q$ 都与 $Q$ 互素，故 $\psi\chi_d$ 是导子 $Md$ 的本原非主特征。联系 $L(s,\xi\chi_d)$ 与 $L(s,\psi\chi_d)$ 的有限欧拉因子在 $\Re s>0$ 内非零。由于 $d\equiv7\pmod8$，有 $\chi_d(2)=1$。二次互反律给出 $\chi_d(n)=b_d(n)$ 对所有 $n\ge1$（包括 $d$ 的倍数）成立。奇偶性 $j$（即 $\psi\chi_d$ 的奇偶性）与 $\psi$ 的奇偶性相反，适用于数列中的每个 $d$。

取充分大的 $X$ 并令 $T=\sqrt{QX}$。对 $d\le X$，导子 $Md$ 至多为 $T^2$。因此盒中 $L(s,\xi\chi_d)$ 的零点由引理 6.2 给出 $J_j(\psi b_d,T)>T^{2\delta}$。方程 (6.2) 将这类素数的个数上界为 $O_{\delta,H,Q}(T^{2-\delta})$。令 $B(X)$ 计数数列中满足如下条件的素数 $d\le X$：某个 $\xi\bmod Q$ 有一个在盒中带零点的扭曲。对 $\varphi(Q)$ 个特征求和得


$$
B(X)\ll_{Q,H,\delta} X^{1-\delta/2}.
$$

二进求和表明例外素数的倒数之和有限。由狄利克雷定理的解析形式 [6]，简化类中素数的倒数之和发散。该类中有无穷多个素数满足命题。∎


形式化论证在最后一步使用权 $(\log d)/d$。例外和仍由同一二进界收敛，而数列上的和发散。泊松变换中的高斯规范化（高斯和的绝对值为 $\sqrt q$）见 [狄利克雷 theta 变换](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/Analytic/DirichletTheta.lean)。加权选取论证见 [二次扭曲选取](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/Analytic/QuadraticTwist.lean)。


## 7 非零性与反射


### 7.1 在拟零点的高度处选取扭曲


**定理 7.1（族判据）.** 设 $8\mid Q$，$Q>0$，并设 $d_0$ 与 $Q$ 互素且 $d_0\equiv7\bmod 8$。固定 $\beta>1/2$。假设对每个素数 $d\equiv d_0\bmod Q$，存在 $Y_d$ 使得


$$
R_{d,Q}(y)\le y^{\beta-1}\qquad(y\ge Y_d).
$$

则对每个特征 $\psi$（模 $Q$）以及每个 $\rho\ne1$（满足 $\Re\rho>\beta$），有 $L(\rho,\psi)\ne0$。


**证明.** 固定 $\rho$，使其满足 $\Re\rho>\beta$、$\rho\ne1$。以 $H=|\Im\rho|$ 应用命题 6.1。它给出素数 $d\equiv d_0\bmod Q$，使得 $n_{Q,d}$ 在 $\Re s\ge\beta$、$|\Im s|\le H$ 上处处为零。特别地 $(d,Q)=1$ 且 $d\equiv7\bmod 8$。对这个 $d$，假设的界给出 $E(v)=R_{d,Q}(e^v)\le e^{(\beta-1)v}$，只要 $e^v\ge Y_d$。

对实 $\beta<u<1$，公式 (5.2) 现在给出留数 $n_Q(u)/[\varphi(Q)u(1-u)]\ge0$。变换在 $1$ 处为正则。对 $u>\max(1,\beta)$，未扭曲的因子也非零，故留数为零。因此引理 5.2 给出 $\Re s>\beta$ 内的全纯性。在 $\rho$ 处留数为零，而 $n_{Q,d}(\rho)=0$ 由 $H$ 的选取得到。于是 (5.2) 给出 $n_Q(\rho)=0$。它是非负阶之和，故 $D_\psi(\rho)\ne0$ 对每个 $\psi\bmod Q$ 成立。由于 $\rho\ne1$，对 $L(\rho,\psi)$ 也有同样的结论。∎


在 [单侧非零性定理](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/Criterion.lean) 中，高度 $H$ 同时决定 $\rho$ 处留数与实轴上符号所需的盒。阈值 $Y_d$ 可以依赖于为该盒选定的素数。


### 7.2 回到原来的模数


**证明.** [定理 1.1 的证明] 固定特征 $\chi\bmod q$，$q\ge1$。在 $\Re s\ge1$ 上经典非零性给出该断言，但 $1$ 处的主极点除外。取 $\rho$ 使其满足 $1/2<\Re\rho<1$，并选取 $1/2<\beta<\Re\rho$。令


$$
Q=18480q,\qquad d_0=Q/2-1=9240q-1 .
$$

这里 $8\mid Q$，$d_0\equiv7\bmod 8$，且 $(d_0,Q)=1$，因为 $d_0$ 为奇数且 $Q=2(d_0+1)$。在假设 S 下，取 $\varepsilon=\beta-1/2$ 的定理 4.2 给出 $R_{d,Q}(y)\le y^{\beta-1}$，对所有充分大的 $y$ 与每个素数 $d\equiv d_0\bmod Q$ 成立。对特征 $\chi_Q$（在层次 $Q$ 处诱导）应用定理 7.1。它给出 $L(\rho,\chi_Q)\ne0$。恒等式


$$
L(s,\chi_Q)=L(s,\chi)\!
 \prod_{\substack{p\mid Q\\p\nmid q}}(1-\chi(p)p^{-s}) \tag{7.1}
$$

在 $\Re s>1$ 内由欧拉积成立，在其他处由亚纯延拓成立。在 $s=\rho$ 处左端非零，故 $L(\rho,\chi)\ne0$。

设 $\psi$ 为诱导 $\chi$ 的本原特征。(7.1) 中从 $\psi$ 的导子应用到 $q$ 的额外欧拉因子在 $\Re s>0$ 内非零，因为 $|\psi(p)p^{-s}|<1$。因此开临界带内 $L(s,\chi)$ 的零点也是 $L(s,\psi)$ 的零点。gamma 因子在带内有限且非零，本原函数方程 [6] 给出 $L(1-s,\bar\psi)=0$。在 $s$ 与 $1-s$ 处的半平面非零性分别给出 $\Re s\le1/2$ 与 $1-\Re s\le1/2$。

对 $q=1$，这给出 $\zeta$ 的半平面断言。设 $\zeta(s)=0$，且该零点不是负偶数。则 $s\ne1$ 且 $s\ne0$，因为 $\zeta(0)=-1/2$。因子 $\pi^{-s/2}\Gamma(s/2)$ 在 $s$ 处有限且非零，故完备 zeta 函数在 $s$ 与 $1-s$ 两处均为零。若 $\Re s<1/2$，则 $\Re(1-s)>1/2$ 且 $1-s\ne1$。gamma 因子在该处有限且非零，故 $\zeta(1-s)=0$，与半平面非零性矛盾。同一断言排除 $\Re s>1/2$。∎


### 7.3 构造尺度上的逆命题


**推论 7.2（行列式判据的强度）.** 假设 S 等价于关于狄利克雷 $L$ 函数的 GRH。在 GRH 下，对固定的允许对 $(q_0,d)$ 与固定的 $0<\eta<1/100$，在 (3.1) 的尺度上的每个容许数据都满足 $m|\mathcal{T}_D|\le fa(\log b)^5$（对每个充分大的整数 $x$）。


**证明.** 定理 1.1 给出正向蕴含。假设 GRH 并取 $Q=1$ 或 $Q=q_0$。记 $\psi(t,\xi)=\sum_{n\le t}\Lambda(n)\xi(n)$。正交性给出


$$
A_{d,Q}(t)=\frac1{\varphi(Q)}
  \sum_{\xi\bmod Q}\bigl(\psi(t,\xi)-\psi(t,\xi\chi_d)\bigr).
$$

第一个和中有一个主特征。第二个和中的每个扭曲由中国剩余定理都是非主的，包括 $Q=1$ 的情形。GRH 下固定层次 $Q,Qd$ 上的素数定理给出 $A_{d,Q}(t)-t/\varphi(Q)\ll_{d,Q}\sqrt{t}\log^2(2t)$ [6]。非本原欧拉因子将相应的本原和改变 $O_{d,Q}(\log(2t))$。由 (4.3) 与引理 4.1，$R_{d,Q}(y)$ 等于这一中心化误差关于 $dt/t^2$ 的尾部积分的负值。于是 $\lvert R_{d,Q}(y)\rvert\ll_{d,Q} y^{-1/2}\log^2(2y)$。

$-1\bmod q_0$ 的纤维有 $A$ 个成员，故其选定的子集满足 $B\le A$。在 $f=A\varphi(q_0)$ 与 $m<2\sqrt{x}$ 下代入 (2.6) 得


$$
\frac{m|\mathcal{T}_D|}{fa}\ll_{d,q_0}\log^2(2x)
       +\sqrt{x/x_1}\log^2(2x_1)=o(L^5).
$$

事实上 $x_1=\lfloor\exp(x^{\eta/6})\rfloor$ 使第二项趋于零，且 $L>x^\eta$。该估计在固定参数下对所有数据一致。定理 3.1 在每个充分大的整数 $x$ 处提供一个数据，从而证明了假设 S。∎


# 第二部分　行列式比较


## 8 数据、带号和与两个格界

对 $q_0$（它是 $18480$ 的正倍数）与素数 $d\equiv q_0/2-1\pmod{q_0}$，记 $P=(q_0,d)$。以下条件指定一个容许数据 $D$（关于 $P$）。定理 3.1 在每个充分大的整数长度处构造这样的数据。关于形式与提升的构造性假设将对每个数据分别施加。


**尺度与位.** 正整数 $x,x_1,b$ 的对数满足


$$
10^{12}C_P\le\log L,\quad L^{100}\le x,\quad x^{10^6}\le x_1,
 \quad x_1^{10^6}\le b,\quad (\log x_1)^6\le L,\qquad L=\log b .
$$

参数常数 $C_P$ 是 [容许性的定义](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Data/AdmissibleData.lean#L50) 中的固定常数。特别地 $C_P\ge64$，且它给出 $|c_K|$ 的界，其中 $c_K=\gamma-\Re(L'/L)(1,\chi_d)$ 与 $\chi_d(n)=(n/d)$。长度 $m$ 是 $[\sqrt x,2\sqrt x]$ 中的正二幂，酉秩 $r$ 是 $[x^5,3x^5]$ 中的正三幂。取 $s=22\log_2 m\le32\log x$，$\ell_0=3^{\lfloor\log_3s\rfloor+4}$，$A=3\ell_0 2^s$，$q_1=q_0A$ 与 $q_2=(q_0d)^{s+6}$，其中 $q_1x_1\mid b$。令 $a=xb$，$K=\mathbb Q(\sqrt{-d})$ 与 $E=K(\zeta_{q_1})$。用延拓 $K$ 的一个固定嵌入的嵌入表示其无限位。它们构成群 $\Phi\simeq(\mathbb Z/q_1)^\times$ 且 $f=|\Phi|$。纤维 $\Phi_a$（在 $1\bmod q_0$ 上）的大小为 $A$。在 $-1$ 的纤维中选取 $\Phi_b$，使 $|\Phi_b|L\ge A$。令 $k=r+1-m$。对每个素数 $p\le k(5r)$ 与 $0<i<j<\ell_0$，不存在 $\sigma,\tau,\rho\in\Phi_b$，使得 $\tau/\sigma\equiv\pm p^i$ 与 $\rho/\sigma\equiv\pm p^j$ 模去掉 $p$ 因子后的 $q_1$ 成立，符号可独立选取。位权 $\kappa(\tau)$ 取 $b$（在 $\Phi_b$ 上），在其他处取 $a/x_1$。

不同的层次素数 $p_0,p_1$ 位于 $[b^{10},b^{11}]$ 中，辅助素数 $N$ 具有下面的对数窗。三者都是 $1\bmod q_2^2$。记 $M=p_0p_1$，$\log\bar\kappa=f^{-1}\sum_\tau\log\kappa(\tau)$，以及 $\mathrm{rd}_E=|\mathrm{disc}(E)|^{1/(2f)}$。存在 $K$ 的一个整数，其与共轭的乘积为 $M$；还存在 $E$ 的一个整数，其相应的乘积为 $N$；这些选择是 $D$ 的一部分。所需的窗为


$$
\log N_-\le\log N\le\log N_-+\sqrt L,\quad
 \log N_-=m\log\bar\kappa+(m-1)\log(M\mathrm{rd}_E/(2\pi))-15L/2 .
$$


**两个标量.** 对 $h\in\mathbb N$，令 $j(h)=\log(h!)+h\log(M/\Omega)$，其中 $\Omega=2\pi e^{c_K}/\mathrm{rd}_E$。令 $u(t)=t\bmod q_1$（若 $t$ 是模 $q_1$ 的单位），否则令 $u(t)=1$。取 $v_+=\max(v,0)$，令


$$
S(y,\tau)=\sum_{1\le\nu\le a}\Lambda(\nu)(1-\chi_d(\nu))
       (y/\nu-\kappa(u(-\nu)\tau))_+,
 \qquad S_0=a(\log a-\log\bar\kappa+c_1).
$$

这里 $c_1=c_{d,1}$ 是 (2.1) 中模为一的中心化常数。具体地 $c_1=\Re[(L'/L)(1,\chi_d)-((s-1)\zeta(s))'/((s-1)\zeta(s))|_{s=1}-1]$，其中 $(s-1)\zeta(s)$ 在 $1$ 处取正则值。于是 $c_1=-c_K-1$。在 (2.5) 的规范化下，带号超出量与共同主高度为


$$
\mathcal{T}_D=\sum_{\tau\in\Phi_a}(S(a,\tau)-S_0),\qquad
 H=mk\sum_{\tau\in\Phi}\bigl(j(\kappa(\tau))-S(\kappa(\tau),\tau)\bigr). \tag{8.1}
$$

记 $U=faL^3$ 与 $V=faL^4$。$S$ 的自变量与这两个和中出现的位集不同。两个行列式估计都恰好使用这个 $H$。


**空间与映射.** 设 $X$ 为定义在正定秩 $k$ 空间 $X_0$ 上、处于指定层次与 Weyl 权的代数形式空间。在 $f$ 个选定位置 $w\mid N$ 的每一处，都有一个中心伸缩平移 $T_w$，其阶整除 $N-1$。分歧源为 $S=\bigcap_w\ker(\sum_{i=0}^{N-2}T_w^i)$。$S(y,\tau)$ 的自变量把这个素数和与该空间区分开来。用 $Y$ 表示秩 $r$ 空间 $Y_0$ 上指定类型的主层次自守形式，配以 Petersson 内积。有限剩余群 $G$ 在 $p_0,p_1$ 的选定位置处通过 $\rho$ 作用。中心好型投影算子 $e_0$ 的像为 $Y_T=e_0Y$。规范化映射的定义域维数为 $d_S=\dim_\mathbb C S$，目标维数为 $d_T=\dim_\mathbb C Y_T$，且 $d_X=\dim_\mathbb C X$。对由所选贝塞尔泛函与点定义的庞加莱映射 $\Pi:X\longrightarrow Y$，全文使用的规范化为


$$
P_g=c_B c_{\rm ss}^{-1}|G|\,e_0\rho(g)\Pi|_S,\qquad g\in G .
$$

跷跷板给出共同单位 $c_{\rm ss}$，而局部整除界在第 9 节确定正有理数 $c_B$。中心性蕴含 $P_g=\rho(g)P_1$。在每个无限位处，$Y_0$ 的符号差为 $(r-m/2,m/2)$：长度为 $m-1$ 的初始串贡献 $m/2-1$ 个双曲对与一条负中心线，此外还有 $k$ 个正方向。链 $\Theta_\xi$ 通过 $m$ 次提升将其好形式取为正定端点空间 $Y_m$ 上的代数形式。

一个 $m$ 重扭曲 $\xi$ 是 $U(1)$ 的零权驯顺自守特征，其容许有限支撑与其共轭不交，且范数与 $MN$ 互素。每个幂 $\xi^j$（$1\le j\le m$）在该支撑的每个位置都具有非平凡驯顺特征。令 $N_\xi$ 为支撑上剩余范数之积。它在 $p$ 处被允许的条件是 $p\nmid N_\xi$。空支撑的平凡扭曲记为 $1$。对等同 $\iota:\mathbb C\simeq\overline{\mathbb Q}_p$，记 $|z|_\iota=|\iota z|_p$，其中 $|p|_p=p^{-1}$ 且 $O_\iota=\{z:|z|_\iota\le1\}$。代数形式的整性是指：每个阿代尔值经逆有限局部作用搬运回来后，都落在整 Weyl 模中。记 $\mathcal I\subset S$ 为对所有 $p,\iota$ 都整的源形式，$\mathcal L_{\xi,\iota}$ 为链末端相应的模。


**指标与余体积平方.** 对有限指标族 $y=(y_i)$（位于 $Y_T$ 中），断言 $\operatorname{IndexLe}(y,\Delta)$ 的量词顺序如下。存在数 $e_p\ge0$，使得 $\sum_{p\in F}e_p\log p\le\Delta$ 对每个有限素数集 $F$ 成立。对每个素数 $p$ 与其上的每个 $\iota$，存在一个方阵 $u_\iota$，它定义在 $O_\iota$ 上、以 $y$ 的指标集为行集，满足


$$
|\det u_\iota|_\iota\ge p^{-e_p},\qquad
 \Theta_\xi\!\left(\sum_j (u_\iota)_{ij}y_j\right)\in\mathcal L_{\xi,\iota}
 \quad\text{for all }i\text{ and all }\xi\text{ allowed at }p. \tag{8.2}
$$

在固定一个等同后，同一组行必须对每个允许的扭曲都适用。

令 $v_\sigma(z)$ 为将 $\sigma\in\operatorname{Aut}(\mathbb C)$ 作用于 $\Theta_1z$ 在端点类代表处的各指定坐标所得的向量。类配对在这些坐标下具有有理正定矩阵 $G_{\rm cl}$。令 $N_\sigma(z)=v_\sigma(z)^*G_{\rm cl}v_\sigma(z)$。则


$$
\operatorname{CovolumeLe}(y,c)\quad\Longleftrightarrow\quad
 \left|\det\bigl(v_\sigma(y_i)^*G_{\rm cl}v_\sigma(y_j)\bigr)_{ij}\right|
       \le e^c\qquad(\sigma\in\operatorname{Aut}(\mathbb C)). \tag{8.3}
$$

格拉姆矩阵是在作用于坐标*之后*形成的，故它对每个域自同构都半正定。即使 $G_{\rm cl}$ 为有理，这一次序也重要，因为任意的 $\sigma$ 可能不与复共轭交换。


**陈述与依赖.** 对固定的容许 $D$，第 9、10.6、11.8 节的假设蕴含逐点行列式估计 (D)。定理 A 与 B 给出一个独立族，其平方余体积小、指标受控。定理 C 适用于同一个族。第 12 节导出该估计并给出假设 S 所需的量词。附录 E 记录仍作为假设的构造步骤。


## 9 短形式与其平移的指数

沿用第 8 节的约定，设 $X_j,Y_j$ 为 $E$ 上的两座厄米特空间塔，$0\le j\le m$。上链作用于正定群 $U(X_j)$，并在顶端限制到 $U(Y_m)$。下链始于 $U(Y_0)$。


**定理 9.1（短形式与指数）.** 
设下面指定的估计 $\mathsf A_{\rm loc}$ 成立。
集合


$$
\mathcal S=\{\phi\in\mathcal I:\ N_\sigma(P_g\phi)
       \le \exp(H-m\mathcal{T}_D+V)\text{ for every }g,\sigma\}
$$


张成 $S$（在 $\mathbb C$ 上）。对任意有限 $t\subseteq G$ 以及任意有限索引族，其中 $y_i=P_{g_i}\phi_i$、$g_i\in t$、$\phi_i\in\mathcal I$，目标格满足


$$
\operatorname{IndexLe}(y,2|t|d_SU). \tag{9.1}
$$


*假设 $\mathsf A_{\rm loc}$。*
为便于独立于形式化工作使用，关于指定数据的以下陈述已经足够。

- 对自由层次赋值，在每位处使用第 9.1 节所指定的整 Weyl 多项式模型及其酉格拉姆范数。所需的短独立列由欧氏转移得出。

- 对所选定的贝塞尔泛函与点，第 9.2 节中的轨道展开、绝对收敛、有限真空分解与终端正定配对以该处所述的系数界成立。对平凡扭曲，相应的单阶段核满足 (9.6)，其中用到行控制函数、CM 周期恒等式、类计数以及推导 (9.9) 时所用的整分支估计。

- 在小非分裂素数处，假定附录 A 中的真空乘积与单曲线输入。在普通素数处，假定标准数据的整规范；在标记素数处，假定第 9.5 节中所用的球转移恒等式、对角邻近规范与边估计。标记素数处的精确平均与留数估计在第 9.7 节中详述。

- 在 $N$ 处，假定移位格的初等因子界、直接数据的规范 $N^{fb}$，以及第 9.5 节中关于分歧源形式的单对粘合与交换恒等式。


第 9.1–9.6 节在这些假设下推出两个断言。第一个断言保留每个短生成元的每个平移。第二个断言允许每个整原像，且族的大小任意。源一致性对照确定了这四条陈述中仍需单独数学证明的输入。


### 9.1 源处的短向量

对源形式 $v$，记 $|v(u)|_{\sigma,\mathrm w}^2$ 为在有限阿代尔点 $u$ 处的值经 $\sigma$ 作用于其坐标后的 Weyl 范数平方。我们在每个层次上把此 Weyl 范数用于系数表示。称 $v$ 是 $B_0$-短的，若其取值在每个有限位处都落在局部 Weyl 格中（即为整），且


$$
|v(u)|_{\sigma,\mathrm w}^2\le B_0\qquad (\sigma\in\operatorname{Aut}(\mathbb C),\ u\in U(X_0)(\mathbb A_f)).
$$

目标范数使用对类的求和。我们只在投影之后取该和。


**自由层次上的短基.** 
我们使用自由层次处形式的短基定理，即每个双陪集处稳定子都平凡的层次。在秩 $k$ 的情形（基域为 CM 域 $E$），设 $D_0$ 为微分中的一个正整数，并设 $J$ 至少为 $kf$ 加上高度低于 $k$ 的列中方格的数目。于是，在所有共轭处逐点范数平方被 $[6D_0(fk)^2]^{6J}$ 所界的整形式张成该层次空间。在初始层次 $D_0=q_1d$ 是容许的，高度低于 $k$ 的列至多有 $fa$ 个方格，而尺度估计为


$$
4^f[6q_1d(fk)^2]^{6(kf+fa)}\le e^U. \tag{9.2}
$$


因此存在张成集 $\mathcal V_0\subset X$，它由 $(e^U/4^f)$-短形式构成。

以下是支撑这一输入的格论证。取双陪集的代表元 $c$。在自由层次处，在代表元 $c$ 处对形式取值，使该空间与系数表示的若干拷贝的直和等同。位于 $c$ 的一个向量可延拓为支撑在其陪集上的形式。其整规范被种子规范所界，其范数平方被种子范数乘以稳定子阶的平方所界，而此处稳定子阶等于一。

在 $c$ 处，需要 $k$ 个独立列，它们位于移动格


$$
L_c=\{y\in E^k:(c^{-1}y)_f\in\widehat{\mathcal O}_E^{\,k}\}.
$$


中。短基估计给出矩阵 $Y_c\in\mathrm{GL}_k(E)$，其各列属于 $L_c$，且每个元素的每个共轭都被 $6D_0(fk)^2$ 所界。对转移论证，使用 $\frac12\operatorname{Tr}_{E/\mathbb Q}\langle\ ,\ \rangle_E$，其所在 Minkowski 空间的实维数为 $h=2fk$。局部地，$c$ 是酉的，标准整格是厄米特自对偶的，且共轭位两两配对。因此 $L_c$ 在整体上是厄米特自对偶的。若 $\mathfrak D$ 是微分，则 $L_c$ 的欧氏对偶格是 $2\mathfrak D^{-1} L_c$：$L_c$ 中一个向量的所有整倍数所满足的迹条件，恰是其各厄米特配对都落在 $2\mathfrak D^{-1}$ 中。于是 $(2/D_0)L_c$ 的对偶是 $D_0\mathfrak D^{-1} L_c\subset L_c$。非零 $y\in L_c$ 的欧氏长度平方，是从全实域到 $\mathbb Q$ 的迹在全正代数整数 $\langle y,y\rangle_E$ 上的取值。它是正整数。因此对偶格的最小值至少为一。

对满欧氏格 $\Lambda$（维数为 $h$），Banaszczyk 转移定理 [10] 给出 $\mu(\Lambda)\lambda_1(\Lambda^*)$ 的界 $h$，尤其给出此处所用的粗糙界 $h^2$。把它应用于 $(2/D_0)L_c$。当格的覆盖半径至多为 $r$ 时，其长度至多 $3r$ 的向量张成实空间。否则，垂直于它们张成空间的长度 $2r$ 的点，其 $r$ 范围内必有格点，该格点必然很短且在该张成空间之外。缩放后得到 $L_c$ 中长度至多 $3D_0 h^2/2=6D_0(fk)^2$ 的实张成向量。它们的 $E$-张成具有满秩，因为秩更小的 $E$-子空间的实 Minkowski 维数小于 $2fk$。选取 $k$ 个独立列，并对每个行列式移位 $c^{e_\tau}$ 使用同样的论证。

在单位根数组上的 Weyl 赋值向量由多项式恒等式张成系数空间。用 $Y_c$ 与移位权重处的行列式因子作用，保持其张成。平移后矩阵的整性与 Weyl 多项式的整系数给出至多为一的局部规范。令 $R_0=6D_0(fk)^2\ge k$。移动单位根数组后，每个元素的模至多为 $kR_0$，其 Hilbert–Schmidt 范数平方至多为 $k^4R_0^2\le R_0^6$。于是多项式部分在范数平方中每个方格至多耗费 $R_0^6$。对行列式理想取短代表元后，行列式因子在每个位处至多耗费 $R_0^{6k}$。这给出范数平方界 $[6D_0(fk)^2]^{6J}$。再按陪集形式延拓，并由 (9.2) 即得 $\mathcal V_0$。对多项式范数估计，在奇异值坐标下 Schur 算子至多把范数平方乘以各奇异值平方取行长度次幂之积。这可由把多项式表示实现于外幂的张量积内部得到。等价地，也可以用算子范数平方取方格数次幂来界定；这在此同样给出 $R_0^{6J}$。

在 $f$ 个选定的位置 $w$ 处（位于层次素数 $N$ 之上），设 $T_w$ 为两两交换的中心平移。令 $r_0=N-1$。该层次给出 $T_w^{r_0}=1$，且


$$
S_w=\sum_{i=0}^{r_0-1}T_w^i,\qquad
 S=\bigcap_w\ker S_w,\qquad R=\prod_w(1-T_w).
$$


**引理 9.2.** 
形式 $R\psi$（其中 $\psi\in\mathcal V_0$）张成 $S$。每个都属于 $\mathcal I$，并满足 $|R\psi(u)|_{\sigma,\mathrm w}^2\le e^U$（对每个 $u,\sigma$）。


**证明.** 
$S_w(1-T_w)=0$ 给出 $R(X)\subset S$。反之，$r_0-S_w=\sum_i(1-T_w^i)$ 在平移的交换代数中被 $1-T_w$ 整除。它在 $S$ 上以 $r_0$ 作用。故 $r_0^f S\subset R(X)$，且 $R(X)=S$。把 $R$ 作用于张成集，即得关于其像的断言。

每个 $T_w$ 通过整阿代尔平移作用，并保持整规范。因此 $(1-T_w)\psi$ 是整的。若共轭后两项的逐点范数都至多 $\sqrt{B_0}$，则其差的范数平方至多 $4B_0$。对 $f$ 个位迭代，把界 $e^U/4^f$ 乘以 $4^f$。对 $S$ 中的形式，所得的有限位整性恰是其属于 $\mathcal I$。 ∎


同样的算子控制维数的变化。被 $T_w$ 固定的向量下降到此平移所扩大的层次。相对指数至少为 $N-1$，因为其前 $N-1$ 个幂给出不同的陪集。在扩大后的自由层次处，每个类的提升数等于相对指数。因此对类赋值给出 $\dim\ker(1-T_w)\le d_X/(N-1)$。对两个自同态，$B$ 把 $\ker(AB)$ 映入 $\ker A$，其核包含于 $\ker B$。迭代与秩-零化度定理现给出


$$
d_S\ge\left(1-\frac f{N-1}\right)d_X\ge d_X/2. \tag{9.3}
$$


这里 $f/(N-1)\le b^{-8}\le1/2$。这个因子二只会在指数计算的末尾出现。


### 9.2 跷跷板与两个标量

固定引理 9.2 中的一个生成元 $\phi=R\psi$。记 $I_\vartheta$ 为主形式上的下链，$B_{\vartheta,\Psi}$ 为带有链数据 $\Psi$ 的复合上提升。扭曲 $\vartheta$ 是 $U(1)$ 的权零自守特征，其驯顺部分恰在一个与其共轭不交、且乘积范数与 $MN$ 互素的有限位集上非平凡。在 $m$ 重扭曲中，其前 $m$ 个正幂在该集合的每个位处都非平凡。下链使用阶段特征 $\mu_j^0\vartheta^j$。对好的目标形式与 $m$ 重扭曲，记 $\Theta_\vartheta$ 为该链在指定终端层次处的取值。我们使用具有如下量词的跷跷板恒等式。


$$
\exists c_{\rm ss}\in\mathbb C^\times\quad\forall\vartheta\quad\exists\Psi_\vartheta
 \quad\forall v\in S,\qquad I_\vartheta(\Pi v)=c_{\rm ss} B_{\vartheta,\Psi_\vartheta}(v).
$$


该数据由有限多个平移真空张量组成，其系数与层次不变性由扭曲指定。跷跷板定理把下链对 Poincaré 级数展开，并把所得的张量实现为这样的组合。我们在固定扭曲下对整个源使用其恒等式。由线性性，对 $z_v=c_{\rm ss}^{-1}\Pi v$ 有


$$
I_1(z_v)=B_{1,\Psi_1}(v)\qquad(v\in S). \tag{9.4}
$$


将下链与任意终端测试形式配对。转置把最后一个提升移到该形式上。展开贝塞尔周期后，一个层次上的积分被替换为其有限商上的求和（以商测度的因子加权）与一个阿基米德积分。重复此操作在顶部留下一个正定配对。阿基米德积分贡献一个与驯顺扭曲无关的公共标量 $c_0$。有限和给出一个由取值后的上链数据构成的张量 $K_\vartheta$。配对与上提升的线性性把这个和拉进提升内部。与每个测试形式相等这一事实，把下链等同于 $c_0$ 倍的上链（对应 $K_\vartheta$）。

对单阶段积分，可以把解析假设分离出来。设 $R_j$ 为当前分次的贝塞尔群，$W_j$ 为前一阶段产生的等变函数。若 $K_j(r,h)$ 表示平移 theta 核，则其贝塞尔周期的轨道展开为


$$
\int_{[R_j]}W_j(r)K_j(r,h)\,dr
 =\sum_{\gamma\in R_{j+1}(F)\backslash U(Y_{j+1})(F)}
          W_{j+1}(\gamma h).
$$


这里 $W_{j+1}$ 是该核的常数项在指定弦轨道上的周期。轨道恒等式及其绝对控制函数是指定分次的输入。为把它应用于速降自守测试形式 $z$，用有理元素约化 $h$。核项的绝对值之和被常数乘以它在该约化点处的 Weil 算子范数所界。该范数为 $O(\operatorname{ht}(h)^{B_*})$，其中 $B_*$ 是某个固定指数；而 $|z(h)|\operatorname{ht}(h)^{B_*}$ 有界。贝塞尔商与自守商具有有限质量。乘积可积，故 Fubini 定理允许穿过两个积分与级数。$z$ 的有理自守性把陪集上的和变成 $W_{j+1}z$ 在 $R_{j+1}(F)\backslash U(Y_{j+1})(\mathbb A)$ 上的一个积分。层次归一化提升的转置在两侧贡献其层次在标准层次中的指数。这证明了迭代中所用的单阶段过渡；其增长与轨道假设属于 $\mathsf A_{\rm loc}$ 的一部分。

更精确地，令 $B=M^{fn_m^2}$。有限陪集展开把 $K_\vartheta=\sum_x r_x C_0 V_x$ 写成粘合平移真空 $V_x$ 之和，其中 $C_0$ 是公共标量。系数 $B^{2m}r_x$ 在扭曲层次之外为整，且在平凡扭曲处 $\sum_x|\sigma r_x|\le B^m$。当 $c_0 C_0\ne0$ 时令 $u=B^{2m}/(c_0C_0)$。否则取 $u=1$ 与零张量。无论哪种情形，$u c_0K_\vartheta$ 都具有层次外整系数、至多 $B^{3m}$ 的平凡扭曲系数和，以及从陪集和继承的层次不变性。把每个平移替换为具有相同真空的支撑代表元。这产生所需的数据与公共单位 $c_{\rm ss}=u^{-1}$。下面展开为普通单提升是第二个展开，作用于这个已经归一化的粘合张量。

标量在取范数之前消去。（[跷跷板恒等式](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/UpperBound/Seesaw/SeesawIdentity.lean)。）复合张量的展开给出一个弱数据 $\Psi'$，使得右端是如下对象在 $Y_m$ 上的限制：$m$ 个从 $X_0$ 到 $X_m$ 的单提升的链之和。该展开对 $v$ 一致。在平凡扭曲处，其共轭系数的 $\ell^1$ 范数至多为 $e^{x^{60}}$。

对 $s\in G$，令 $Q_s z=|G|e_0(sz)$，其中 $e_0$ 是选定的中心幂等元。本节中的归一化映射为


$$
P_s v=c_BQ_s z_v,\qquad c_B\in\mathbb Q_{>0}.
$$


这里 $c_B$ 依赖于有限位整除性。因子 $c_{\rm ss}$ 已在 (9.4) 中消失。


### 9.3 有限增益与链的高度

设 $\mathcal P$ 为素数 $p<x_1$，它们在 $\mathbb Q(\sqrt{-d})$ 中非分裂。对惰性 $p$，取 $I_p$ 为正奇指数、$v_p=1$。对分歧素数，取所有正指数与 $v_d=1/2$。在分裂素数处设 $s_p=0$。令


$$
\begin{align}
s_p(y,\tau)&=v_p\sum_{e\in I_p}(y/p^e-\kappa(u(-p^e)\tau))_+, \\ \gamma_p&=m\left[\sum_{\tau\in\Phi_a}s_p(a,\tau)
                    +k\sum_{\tau\in\Phi}s_p(\kappa(\tau),\tau)\right],
 & \mathfrak g&=\sum_{p\in\mathcal P}\gamma_p\log p .
\end{align}
$$


只有有限多个求和项为正。对惰性素数，$1-\chi_d(p^e)$ 在奇指数处等于二、在偶指数处等于零。对 $p=d$ 它等于一。于是按素数幂重新组合 $\Lambda(n)(1-\chi_d(n))$ 得到


$$
2\mathfrak g=m\sum_{\tau\in\Phi_a} S(a,\tau)+mk\sum_{\tau\in\Phi}S(\kappa(\tau),\tau).
$$


这里 $\gamma_p$ 当 $p\ge x_1$ 时为零，因为 $y\le a$ 且 $\kappa\ge a/x_1$。代入 (8.1) 得到恒等式


$$
H-m\mathcal{T}_D+2\mathfrak g=mA S_0+mk\sum_{\tau\in\Phi}j(\kappa(\tau)). \tag{9.5}
$$


解出大小后，带号超出量的系数是 $-m$。（[局部增益与短生成元](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/UpperBound/Size/ShortColumns.lean)。）它已经出现在每个素数的有限增益中。

我们给出从行、核、分支与层次估计推出受限链估计的过程。设 $J_i$ 为 $j$ 在提升 $i$ 的权图各行长度上的和，$h_0$ 为分支权中的半间隔，并令


$$
C_m=m\biggl[A j(a)+k\sum_{\tau\in\Phi}j(\kappa(\tau))\biggr].
$$


**单个核.** 
设 $n=n_i$、$n'=n_{i+1}$、$q_1=q_0\,\mathrm{towerDeg}$ 为分圆模数，并记 $C$ 为固定参数界。若 $\ell_{\tau h}$ 是行长度且 $\lambda=a+1$，则一个平移真空的 Weyl 算子范数的对数至多为


$$
C(q_1nn'+1)^2+fnn'\log(2\lambda+2)
 +\tfrac12\sum_{\tau,h}\ell_{\tau h}/\lambda+\tfrac12 J_i. \tag{9.6}
$$


为看出阶乘的来源，用对偶格拉姆范数中的单位向量测试 Schur 射流。平方奇异值为 $\rho_{\tau h}$ 的矩阵论证至多贡献 $\prod\rho_{\tau h}^{\ell_{\tau h}}$ 的平方根，再乘以输入范数与测试范数。令 $u=\log(M/\Omega)$。应用 $t^j\le j!e^t$，并取 $t=\rho_{\tau h}e^{-u-1/\lambda}$，可把此平方根界定为


$$
\exp\left(\tfrac12\sum_{\tau,h}
 [\log(\ell_{\tau h}!)+\ell_{\tau h}u+\ell_{\tau h}/\lambda]
 +\tfrac12 e^{-u-1/\lambda}\sum_{\tau,h}\rho_{\tau h}\right).
$$


迹界 $\sum\rho\le e^u(2\lambda+2)R$ 与 $e^{1/\lambda}\ge1+1/\lambda$ 使最后一项至多为 $\lambda R$，其中 $R$ 是射流估计的高斯半径。在射流的高斯积分表示中，指数为 $-\|y\|^2/(2\lambda+2)$ 的残余高斯具有归一化质量 $(2\lambda+2)^{fnn'}$。平移 theta 真空由其一致增长界贡献 (9.6) 的第一项。射流尺度在每个共轭处的模平方为 $M$，这给出公式中的 $u$。这些真空与 Schur 估计对每个共轭都成立。对一个平移真空，共轭系数和至多为一。

(9.6) 中对移动真空的一致估计还可以进一步化简。在秩 $n_*=nn'$ 下，令 $h=2fn_*$ 为其阿基米德坐标空间的实维数，并令 $D_*=h+1$。theta 矩阵系数恒等式用 $\exp(-\pi|x|^2/\sqrt d)$ 在移动正定空间的支撑格上的和来界定真空绝对值的平方。Heisenberg 平移贡献一个相位。对两个格点，其距离平方是其差的厄米特范数到虚二次基域的迹。有限格中逆微分的因子使该迹为整数。虚二次域的实代数整数是有理整数，故不同点的距离至少为一。半径 $1/2$ 的互不相交球则把距离至多 $R$ 的点的数目界定为 $(1+2R)^h$。配方给出


$$
e^{-\pi R^2/\sqrt d}\le e^{\sqrt d D_*^2}e^{-D_* R},\quad
 \sum_x e^{-D_*|x|}
 \le D_*\int_0^\infty(1+2R)^h e^{-D_* R}\,dR
 \le D_*3^h\le e^{3h}.
$$


这里 $1+2R\le3e^R$ 且 $D_*=h+1$。因此真空范数的对数至多为 $(\sqrt d\,D_*^2+3h)/2\le(2d+6)(q_1n_*+1)^2$。为过渡到共轭整真空，利用真空的半线性共轭等于标量 $a_*$ 乘以酉中心平移这一事实。在有限点处取值，并利用有限点共轭 theta 界，可把其不变内积的平方界定为 $\exp(2C_{\rm vac}n_*q_1^2)$。把真空归一化为范数平方一，便得到 $|a_*|\le\exp(C_{\rm vac}n_*q_1^2)$。两个指数之和至多为 $C(q_1n_*+1)^2$，这是由 $C$ 的定义得到的。矩阵系数恒等式、半线性共轭、有限点 theta 界与 Schur 射流的高斯表示是这一推导中的解析输入。

为作显式比较，令 $X_*=\log x$、$Z=\log L$。大小条件给出 $C\le X_*/10^{14}$、$100Z\le X_*$、$q_1\le C e^{11X_*+Z/5}$、$f\le e^{C+11X_*+Z/5}$ 与 $n,n'\le e^{11X_*/2+12}$。第一项被 $4C^3e^{48+44X_*+2Z/5}\le x^{45}$ 所界。第二项被 $2e^{C+24+22X_*+6Z/5}\le x^{23}$ 所界，其中用到 $\log(2a+4)\le2L$。由于 $\ell\le2a$，第三项至多 $fn\le x^{17}$。它们之和至多 $x^{50}$。


**行长度.** 
记 $n_i$ 为 $X_i$ 的秩。在位 $\tau$ 处的图中，比较行长度 $r_{\tau,l}$ 为 $a\mathbf1_{\Phi_a}(\tau)$（当 $l=0$ 时）、$\kappa(\tau)$（当 $0<l<k$ 时），此后为零。图估计把实际长度界定为 $r_{\tau,l}+e_l\le2a$，其中


$$
e_l=h_0^2+\mathbf1_{l=0}(b+a/x_1).
$$


每个额外方格把对数阶乘至多增加 $\log(2a+1)$。由于 $2a+1\le b^2$ 且 $0\le\log(M/\Omega)\le23L$，它至多给射流大小增加 $25L$。对行与位求和得到


$$
J_i\le A j(a)+(k-1)\sum_\tau j(\kappa(\tau))
             +25fL(b+a/x_1+n_i h_0^2).
$$


令 $X_*=\log x$。容许界 $n_i\le n_m\le e^{11X_*/2+12}$、$h_0\le e^{40X_*+25}$ 与 $L\ge10^{12}X_*$ 给出 $n_i h_0^2\le e^{171X_*/2+62}\le b$。又有 $a/x_1\le b$。故总行误差至多 $75mfLb$。由于 $m\le2\sqrt{x}$、$a=xb$ 且 $L\ge128$，这至多 $faL^3/2=U/2$。用 $j(\kappa(\tau))\ge0$ 把 $k-1$ 换成 $k$，即证得


$$
\sum_{i<m}J_i\le C_m+U/2. \tag{9.7}
$$


**层次的选择.** 
令 $w=f^{-1}\sum_\tau\log\kappa(\tau)$、$\Gamma=\log(M\,\mathrm{rd}_E/(2\pi))$，其中 $\mathrm{rd}_E$ 是根判别式。带 $c_1$ 归一化的 CM 周期公式给出 $\log(M/\Omega)=1+c_1+\Gamma$。因此 Stirling 界 $\log(a!)\le a\log a-a+1+\tfrac12\log a$ 与 (8.1) 给出


$$
j(a)-S_0\le a(w+\Gamma)+1+\tfrac12\log a.
$$


层次素数的容许窗口的下端点为 $\log N\ge mw+(m-1)\Gamma-15L/2$。减去 $a\log N$，为此先把前一不等式乘以 $m$。项 $ma(w+\Gamma)$ 相消。由于 $m(1+\tfrac12\log a)\le aL$ 且 $\Gamma\le23L$，我们得到


$$
m[j(a)-S_0]-a\log N
 \le m(1+\tfrac12\log a)+a\Gamma+\tfrac{15}2aL\le32aL.
$$


乘以 $A\le f$ 得到


$$
A\{m[j(a)-S_0]-a\log N\}\le32faL. \tag{9.8}
$$


特别地，由 (9.5)，


$$
C_m-Aa\log N\le H-m\mathcal{T}_D+2\mathfrak g+32faL.
$$


记 $e_\tau$ 为 $X_m$ 与 $Y_m$ 处总权之差。对分支权求和给出 $\sum_\tau e_\tau=Aa-fmh_0$。块嵌入处的分支映射是一个整矩阵乘以 $\prod_\tau\tau(\bar\pi_N)^{-e_\tau}$。该标量的模平方为 $N^{-\sum e_\tau}$，因为 $\pi_N\bar\pi_N=N$。由分支估计，整分支矩阵的算子范数平方至多为 $e^{x^{70}}$。因此，把最后一个形式限制到块嵌入 $Y_m\hookrightarrow X_m$ 上，至多把范数平方界乘以 $\exp(x^{70}-(Aa-fmh_0)\log N)$。

分支矩阵的特殊之处在于其分母的大小。把每个位处的列分为保持高度者与失去底部方格者。若其计数为 $u_h,v_h$，则输出具有 $u_h+v_{h+1}$ 个高度为 $h$ 的列，直到满高度处的行列式幂。指定的交错满足 $u_h=0$（当 $h<k$ 时）。因此在输出图的极端填充中，顶部 $k-1$ 行可以原样楔积（按秩的通常上限）。行置换后其子式的带号乘积，是保留列与缩短列的两个 Weyl 核之积。整 Weyl 拉直恒等式用这些行下方图的钩长数 $c$ 清去该多项式。若 $l$ 界定高度至少为 $k$ 且低于秩的列中输出方格的数目，则钩估计给出 $1\le c\le l^{3l}$。大串低列不给此估计贡献方格。在整多项式恒等式中提取系数，得到缠结算子 $B$，其最高系数为 $c$ 乘以该核之积。

对范数估计，与此构造相关联的两个子式恒等式把输出赋值向量的格拉姆矩阵实现为普通张量向量 $m(y)$ 的格拉姆矩阵，并给出
$\langle v(y),B\xi\rangle=\langle m(y),c E\xi\rangle$，其中 $E$ 把输入等距嵌入该张量空间。非奇异数组处的赋值向量由多项式恒等式张成。写 $B\xi=\sum_y a_yv(y)$ 得 $\|B\xi\|^2=\|\sum a_y m(y)\|^2=\langle\sum a_y m(y),cE\xi\rangle$，故 $\|B\xi\|\le c\|\xi\|$。对这些图取 $l=fn_m^2\,\mathrm{gap}$：至多有 $n_m$ 个有贡献的高度，在每个这样的高度与位处至多有 $\mathrm{gap}$ 列，每列至多有 $n_m$ 个方格。数据尺度给出 $6l\log l\le x^{70}$。这从整拉直、钩与张量恒等式证明了所断言的数据界。这些恒等式是对 $\mathsf A_{\rm loc}$ 的这次使用所需的表示论输入。


**命题 9.3.** 
设 $|v(u)|_{\sigma,\mathrm w}^2\le e^{B_0}$ 在每个源点处成立（对固定的 $\sigma$）。在前述估计下，下面的单核界与类界给出


$$
|B_{1,\Psi_1}(v)(y)|_{\sigma,\mathrm w}^2\le
 \exp(B_0+H-m\mathcal{T}_D+2\mathfrak g+U)\qquad(y\in U(Y_m)(\mathbb A_f)). \tag{9.9}
$$


**证明.** 
在固定平移与类元组处，第 $i$ 个核至多把范数乘以 $\exp(x^{50}+J_i/2)$，且对所有点一致。在每个中间秩处，先界定最大层次的类数、再乘以同余指数，至多给出 $\exp(x^{29}(1+\log q))$ 个类，这里层次包含主层次 $q$。事实上，每个最大层次类至多分裂为 $q^{2f(2n_m)^2}$ 个类，这是通过把其矩阵模 $G$ 约化得到的。对指定层次，这把数目界定为 $\exp(x^{30})$。因此至多有 $\exp(mx^{30})$ 个元组，系数和至多耗费 $\exp(x^{60})$。三角不等式与一致输入界给出限制前范数的上界：


$$
\exp\!\left(B_0/2+mx^{30}+x^{60}+mx^{50}
                     +\tfrac12\sum_{i<m}J_i\right).
$$


将此式平方，应用分支估计，再用 (9.7)。界的对数至多为


$$
B_0+H-m\mathcal{T}_D+2\mathfrak g+U/2+
 \bigl[x^{70}+fmh_0\log N+2(mx^{30}+x^{60}+mx^{50})+32faL\bigr].
$$


为界定方括号，有 $32faL\le U/4$，因为 $L^2\ge128$。对其余项，容许大小界（取 $\lambda=\log L$）给出


$$
f\le e^{11X_*+\lambda/5+C_P},\quad
 m\le e^{X_*/2+2},\quad h_0\le e^{40X_*+25},\quad
 \log N\le e^{X_*/2+\lambda+32}.
$$


这里 $C_P$ 界定固定参数 $(q_0,d)$ 的常数，$C_P\le\lambda$、$\lambda\le X_*/100$，且 $X_*\ge59$。因此 $fmh_0\log N\le e^{52X_*+6\lambda/5+C_P+59}\le x^{54}$。又 $2(mx^{30}+x^{60}+mx^{50})\le6x^{60}\le x^{61}$。计入限制后，它们之和至多 $x^{70}+x^{54}+x^{61}\le x^{71}$。最后，$a=xe^L$ 与 $L\ge10^{12}X_*$ 给出 $x^{71}\le U/4$。方括号至多使用 $U/2$，它与 (9.7) 中的行误差一起恰好凑成整个 $U$。（[单核、分支与复合估计](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/UpperBound/Size/ArchimedeanSize.lean)。）这证明了 (9.9)。 ∎


把 (9.9) 与 (9.4) 应用于引理 9.2 的生成元，给出 $e^{B_1}$ 作为 $I_1(z_\phi)$ 的逐点范数平方界，其中


$$
B_1=H-m\mathcal{T}_D+2\mathfrak g+2U.
$$


一个 $U$ 来自生成元，一个来自链。


### 9.4 投影、舍入与最终范数

目标层次形式 $F$ 在 $\sigma$ 处的范数平方为


$$
\|F\|_\sigma^2=\sum_{[y]}\frac{|F(y)|_{\sigma,\mathrm w}^2}{|\operatorname{Aut}([y])|},
$$


其中和取遍双陪集。第 8 节的目标格在 $F=\Theta_1 z$ 上使用此范数。提升与好投影及平移的相容性把 $Q_s z$ 在 $y$ 处的提升值表示为


$$
I_1(Q_s z)(y)=\sum_{t\in G}|G|e_0(t)\,I_1(z)(y\,\widetilde{ts}),
$$


其中波浪号表示第一块中平移的提升。中心幂等元是同型投影算子之和。特征公式用维数平方之和界定 $|G|\,|\sigma(e_0(t))|$：每个特征值都是单位根之和，而整个正则表示上的维数平方之和为 $|G|$。因此 $|\sigma(e_0(t))|\le1$。对 $z=z_\phi$，由三角不等式、平方并对类求和，便得到


$$
N_\sigma(Q_s z_\phi)\le \#\{[y]\}\,|G|^4 e^{B_1}\le e^{x^{99}+B_1}. \tag{9.10}
$$


这里逆稳定子权至多为一，类数至多为 $e^{x^{30}}$，而群阶界给出 $x^{30}+4\log|G|\le x^{99}$。这是从逐点界到类范数的第一次过渡。

局部整除性定理提供误差 $e_p\ge0$，使得 $\sum_{p\in F}e_p\log p\le U$ 对每个有限 $F$ 成立。令 $\mathcal P'=\mathcal P\cup\{N\}$，并设


$$
q_p=\lfloor\gamma_p-e_p\rfloor,\qquad c_B=\prod_{p\in\mathcal P'}p^{-q_p}.
$$


由于 $N\ge x_1$，$\gamma_N=0$。舍入至多耗费一份 $\log p$（对每个 $p\in\mathcal P'$）。于是


$$
\begin{align}
\log c_B&\le-\mathfrak g+\sum_{p\in\mathcal P'}e_p\log p+\sum_{p\in\mathcal P'}\log p
          \le-\mathfrak g+U+b, \tag{9.11}
\end{align}
$$


其中由容许性得 $\sum_{p\in\mathcal P'}\log p\le\lceil x_1\rceil x_1+\log N\le b$。（[投影、舍入与归一化](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean)。）


**命题 9.4（定理 A(a)）.** 
在 $\mathsf A_{\rm loc}$ 下，以下结论成立。
形式 $\phi\in\mathcal I$ 若满足


$$
N_\sigma(P_s\phi)\le\exp(H-m\mathcal{T}_D+V)\qquad(s\in G,\ \sigma\in\operatorname{Aut}(\mathbb C))
$$


则张成分歧源 $S$。


**证明.** 
对固定的生成元 $\phi=R\psi$，每个 $\sigma$ 都固定 $c_B\in\mathbb Q_{>0}$。提升的线性性与类范数平方的齐性给出 $N_\sigma(P_s\phi)=c_B^2 N_\sigma(Q_s z_\phi)$。由 (9.10) 与 (9.11)，指数被界定为


$$
\begin{align}
x^{99}+B_1+2\log c_B
 &\le x^{99}+H-m\mathcal{T}_D+2\mathfrak g+2U+2(-\mathfrak g+U+b) \\ &=H-m\mathcal{T}_D+x^{99}+4U+2b. \tag{9.12}
\end{align}
$$


对最后的尺度比较，容许不等式 $10^6\log x\le\log x_1$ 与 $10^6\log x_1\le L$ 给出 $x^{99}\le b$。又 $b\le fa$ 且 $L\ge128$，故 $x^{99}+4U+2b\le fa(3+4L^3)\le faL^4=V$。该界对所选生成元的每个平移与共轭都成立。引理 9.2 给出其整性，并在 $\psi$ 取遍 $\mathcal V_0$ 时给出张成。 ∎


### 9.5 使每个与层次互素的扭曲都增益的模

固定 $p$，以及 $\iota$ 取在 $p$ 之上。记 $M_\iota$ 为 $X$ 中整形式构成的模。本小节中，$v_\iota(F)\ge t$ 表示 $F$ 的移动 Weyl 规范在每个有限阿代尔变元处至多为 $p^{-t}$。扭曲 $\vartheta$ 的层次范数为 $Q_\vartheta$。记


$$
h_p=\frac{faL^2}{p}
 \begin{cases}m,&p\equiv\pm1\pmod m,\\1,&\text{otherwise},\end{cases}
 \qquad
 \epsilon_p=\begin{cases}2h_p,&p\in\mathcal P,\\2mfb,&p=N,\\0,&\text{otherwise}.\end{cases}
$$


我们把这些显式误差当作存在性整除估计的见证。已发表的归一化使用一个选定的见证。关于 $c_B$ 的所有推导只用到它的见证性质，因此也适用于已发表的选择。

对同一环境空间中的模 $M',S'$，记 $[M':S']\mid p^j$ 表示：对 $M'$ 中每个有限族，存在行列式整除 $p^j$ 的整方阵，使其所有行组合都属于 $S'$。即使 $S'$ 超出 $M'$，该记号仍有意义。沿线性映射拉回、限制起始模、以及复合两个这样的清除，都以明显的行列式加法代价保持这一性质。对限制到 $S$ 的情形，行组合自动留在 $S$ 中。


**引理 9.5（同时局部清除）.** 
在 $\mathsf A_{\rm loc}$ 的有限位输入下，以下结论成立。
存在 $j\in\mathbb N$ 与模 $S_\iota$，使得


$$
[M_\iota:S_\iota]\mid p^j,\qquad j\le d_X \epsilon_p.
$$


对每个 $v\in S_\iota\cap S$、每个满足 $p\nmid Q_\vartheta$ 的扭曲，以及该扭曲的每个链数据 $\Psi$，有


$$
v_\iota(B_{\vartheta,\Psi}v)\ge\gamma_p-\epsilon_p.
$$


**碰撞的代价.** 
下面是证明中所用的局部射流计算。设 $p\in\mathcal P$，固定阶段 $i<m$，令 $n'=n_{i+1}$，并在集合 $E_0\subseteq\Phi$ 处擦去高度为一的列。令 $l_\tau=a\mathbf1_{\Phi_a\setminus E_0}(\tau)$。用 $c_\tau,b_\tau$ 表示高度为 $2$ 到 $n'-1$ 的列数与方格数（位于 $\tau$ 处）。记 $\tau'=u(-p^e)\tau$，则与素数和相比的贡献为


$$
(l_\tau/p^e-l_{\tau'}-c_{\tau'})_+
 +(b_\tau/p^e-b_{\tau'})_+ -c_\tau/p^e
 \qquad(e\in I_p).
$$


令 $C_p(E_0)=\sum a/p^e$，其中 $e\in I_p$、$\tau,\tau'\in\Phi_a\setminus E_0$。预测的阶段赋值 $D_{p,i}(E_0)$ 包含被擦除方格上的增益。射流估计为


$$
D_{p,i}(E_0)\ge \gamma_p/m-C_p(E_0)
 +v_p|\Phi_a\cap E_0|a/x_1-faL^2/(mp). \tag{9.13}
$$


这里 $v_p$ 是上面定义的一致化子赋值。两个正部分分别记录未配对的长列与其余列的未配对方格。第二个正部分与 $k(\kappa(\tau)/p^e-\kappa(\tau'))_+$ 作比较，其中用到


$$
k\kappa(\tau)\le b_\tau\le k\kappa(\tau)+x^{60},\qquad
 c_\tau\le\kappa(\tau)+x^{60}.
$$


正部分是一李普希茨的。只有低于 $\lceil\log_p\lceil x_1\rceil\rceil$ 的指数才能对所需的权和作出正贡献。该比较在每个位处至多耗费 $2u$，其中 $u=a/(mp)$，这里长-长碰撞按面值 $a/p^e$ 计入。当配对项也长时，减去其长度确实可能耗尽正部分。转而擦去一个长列，则每个被擦除的长位留下剩余 $v_p a/x_1$。把所得的配对和与预测的整除性比较，至多再耗费 $2fu$。阶乘位数损失至多为 $fn'^3(1+\log_p\max(B,1))\le fu$，其中 $B$ 计数高度低于 $n'$ 的方格。因此总误差至多为 $5fu\le faL^2/(mp)$。

为清楚起见，此计数的解析输入是：在用一个标量 $\varpi$ 缩放其变量之后局部真空级数的正规形，其中该标量的赋值为 $1/(p^2-1)$（在惰性素数处）与 $1/(2p-2)$（在 $p=d$ 处）。其整因子乘以配对变量之间配对函数的 Frobenius 幂的指数。具体地，令 $\Gamma_e=\sum_{\tau,h}z_{\tau h}^{p^e}z_{u(-p^e)\tau,h}$，其形式为


$$
F(\varpi z)=W(z)\exp\left(\frac{\varpi^{p+1}}{p}
          \sum_{e,j} a_{ej}\Gamma_e^{p^j}\right),
$$


其中 $W$ 与 $a_{ej}$ 是整的。这些指数在惰性情形为奇数、在分歧情形可包含零。真空级数的分解给出 CM theta 因子之积乘以一个整级数。这些因子的正规形在按周期因子作整缩放后仍然保持。对次数为 $B$ 的导数，在每个矩阵列中作带电荷的方向变换：在任何接触被擦除高度一列的配对对上，其两个行电荷中至少有一个必须为正。这使相关耦合在次数直到 $B$ 的范围内被局部素数整除。缩放后的级数于是到次数 $B$ 具有整系数。撤销链式法则的代价是填充中元素的电荷之和。在导数展开中，在 $\tau'$ 处耦合一个变量消耗 $p^e$ 个幂次（在 $\tau$ 处）。子式乘积强制上述行与列的约束。带电荷单项式估计减去允许的配对的幂次，并对剩余阶乘使用 $\operatorname{ord}_p(t!)=(t-s_p(t))/(p-1)$，其中 $s_p(t)$ 是 $p$ 进制数字和。对数项正是由此进入。附录 A 证明了带电荷框架与系数的推导，起点是单曲线 Frobenius 级数、其整周期缩放与移动真空分解。在 $p=d$ 处，零步配对项减去一个修正；它在每个位处的贡献至多为 $\tfrac12(3a/(dm))\le2a/(dm)$，并已包含在上面第二个 $2fu$ 的允许量中。方程 (9.13) 使用它们针对移动真空在指定列被擦除时的版本。


**证明.** [引理 9.5 的证明]
分四种情形。在远离 $N$ 处，把粘合数据展开为弱链数据。系数在 $p\nmid Q_\vartheta$ 处为整。可以逐个界定平移链，然后取各规范的最大值。阶段界通过相乘传播，而限制到 $Y_m$ 在远离 $N$ 处保持该界。

*在 $\mathcal P\cup\{N\}$ 之外。* 这里 $p\ne d$，$\gamma_p=0$。每个阶段处的标准数据的规范乘子被 $|\overline\pi_M|_p/|\overline\pi_M d|_p=1$ 的一个幂所界。取 $S_\iota=M_\iota$，$j=0$。

*小非分裂、非例外。* 令 $r=\lceil\log_p m\rceil$，并设 $o$ 为 $-p$ 的类在基分圆模数处的阶。例外性要求惰性、$p\not\equiv\pm1\pmod m$ 以及奇 $o\le r$。不擦除时，对 (9.13) 求和给出至少 $\gamma_p-h_p-m C_p(\varnothing)$ 的赋值。由几何级数恒有 $C_p(\varnothing)\le 2fa/p$。对 $p\equiv\pm1\pmod m$，这已给出 $mC_p(\varnothing)\le h_p$。在分歧素数处没有碰撞。对任何其他惰性、非例外且不在这些类中的素数，碰撞需要一个奇倍数 $o$。若发生碰撞，其指数至少为 $r+1$。几何尾至多为 $2fa/p^{r+1}$，且 $p^r\ge m$。因此此处每种情形下都有 $m C_p(\varnothing)\le h_p$。整个模再次适用。此外，对每个小非分裂 $p$，乘以 $p^{j_p}$（其中 $j_p=\lceil 2mfa/p\rceil$）可支付整个 $M_\iota$ 上的粗糙碰撞代价。

*例外。* 固定 $\iota$，取满标记 $\Lambda$（位于 $p$ 之上）。它的素数由长位诱导，与自己的共轭不交，且每个长位诱导 $\Lambda$ 或其共轭中的一个素数。令 $E_\Lambda$ 由诱导 $\Lambda$ 中素数的阿基米德位组成。沿碰撞的奇 Frobenius 步，两个诱导素数是共轭的。因此 $C_p(E_\Lambda)=0$。记


$$
A_w=a\#\{\tau\in\Phi_a:\tau\text{ induces }w\},\qquad
 Y=\prod_{w\in\Lambda}p^{A_w}T_{r,w},\qquad
 S_\iota=Y^mM_\iota+p^{j_p}M_\iota .
$$


这里 $T_{r,w}$ 是来自转移恒等式的秩 $r$ 局部赫克算子。在每个阶段把该乘积的一份从输入移到数据。在每标记素数的分母指数为 $t_p=rf(n_m+r)$ 之后，局部转移展开为邻近数据的整组合。对角邻近项在标记位处对每个低列至多贡献 $r$ 个负赋值单位。因子 $p^{A_w}$ 支付那里的长列。此阶段以 $p$ 为底的对数规范至多增加


$$
|\Lambda|t_p+r\sum_{\tau\in E_\Lambda}c_\tau-D_{p,i}(E_\Lambda).
$$


此情形下 $v_p=1$。对标记位 $\tau$，局部权为 $a/x_1$，至多相差指定的整舍入。若 $p\le m$，低列界与容许尺度给出 $r c_\tau\le a/(mp)+\mathbf1_{\Phi_a}(\tau)a/x_1$。若 $p\ge m$，则 $r=1$，例外性迫使 $o=1$，且所有诱导标记素数的位都在其长位轨道上。同样的界随之成立。求和并把 $|\Lambda|rf(n_m+r)$ 吸收进剩余的 $L^2$ 允许量后，低列转移估计表明前两项之和至多为 $h_p/m+|\Phi_a\cap E_\Lambda|a/x_1$。代入 (9.13) 把增加量界定为 $(2h_p-\gamma_p)/m$。经过 $m$ 个阶段，这证明了关于 $S_\iota$ 的第一个求和项的赋值断言。粗糙碰撞估计证明了关于第二项的断言。超度量不等式证明了关于它们之和的断言。

关于转移分母，设 $q_w=z^2$ 为剩余基数，$t_0$ 为秩增量减一，$T_{e,i}$ 为秩 $n_e$ 处对角线上有 $i$ 个一致化子的球算子。一个提升 $F_e$ 的局部输入是多项式恒等式


$$
H_{e+1}(Z)F_e=R(Z)F_e H_e(z^{t_0+1}Z),\quad
 H_e(Z)=\sum_{i=0}^{n_e}(-1)^iq_w^{\binom i2}T_{e,i}Z^i ,
$$


其中 $R(0)=1$，$R$ 是整的且在支撑上与平移真空无关。这是 $w$ 处球源上的一个恒等式。在整幂级数环中求逆 $R$ 并读出 $Z^i$ 的系数。它把 $z^{(t_0+1)i}q_w^{\binom i2}F_eT_{e,i}$ 表示为 $T_{e+1,i'}F_e$ 的整组合（$i'\le i$）。对 $i\le r$，前因子的 $p$-赋值至多为 $frt_0$，因为 $z=p^h$（当 $2h\le f$ 时），且 $h((t_0+1)i+i(i-1))=h(t_0i+i^2)\le2hrt_0$（对 $i\le r\le t_0$）。在随后每个阶段都不出现更大的指标，故 $j$ 个阶段后 $p^{jfrt_0}$ 足够。把指数增大到 $rf(n_m+r)$ 只引入一个整标量，因为 $jt_0\le n_m$。这从所示球多项式恒等式证明了上面所用的一致转移。

剩下要界定该和的指数。对一个标记素数，诱导 $w$ 或 $\bar w$ 的长位构成一个长度为 $\nu$ 的循环，在两端之间交替，其 Frobenius 幂为 $P_0=p^o$，剩余基数为 $q=P_0^\nu$，且 $A_w=a\nu/2$。使用次数为 $a$、秩为 $k$、块大小为 $r$、例外比例为 $\theta=1/(m^2f)$ 的边初等因子估计。其大小条件为 $0<r\le k/2$、$0<\theta\le1$、$q\ge a^4$ 与 $a\ge(\nu k\log q/\theta)^5P_0^{3r}$，这些在例外轨道情形已验证。在边坐标中，限制到每一端的边并把两个限制配对。两端的行列式损失合计至多耗费 $c_{\rm div}d_X$。中间配对允许一个近似逆，误差至多涉及 $\theta d_X$ 个额外生成元，代价为 $2c_{\rm div}d_X$。加上 $p^{j_p}M_\iota$ 对每个额外生成元至多支付 $j_p$。这里


$$
c_{\rm div}=\nu a\{P_0^{-2r}+r^2/(kP_0)\},\qquad
 3c_{\rm div}\le 12 A_w/(mp).
$$


因此，模 $p^{j_p}$ 的一个缩放算子每维的指数至多为 $12A_w/(mp)+\theta j_p$。这些代价在乘积下相加。事实上，模 $p^{j_p}M_\iota$，先清除到一个算子的像中，提升系数，然后在应用该算子之前再次清除。对 $m$ 份求和并用 $\sum_w A_w\le fa$ 与 $|\Lambda|\le f$ 得到


$$
m\sum_{w\in\Lambda}\{12A_w/(mp)+\theta j_p\}
 \le 14fa/p+1/m\le h_p.
$$


这证明了所断言的余长。对所示关于 $c_{\rm div}$ 的估计，使用 $P_0\ge p$、$P_0^{2r}\ge mp$ 与 $mr^2\le k$。花括号中两项都至多为 $1/(mp)$。为更精确地确定关于中间配对的输入，取 $w_0^2=p$，设 $c_0'$ 为秩 $k$ 的多项式指数，并工作到精度 $w_0^{5\nu c_0'}$。边平均算子在配对中模该精度以 $p^{\nu c_0'}$ 作用。可能的留数缺陷空间的维数乘以抛物（parahoric）陪集数，至多为单项式数目的 $(1+\theta)$ 倍。原点的基承担该数目的第一份。至多剩下比例为 $\theta$ 的额外生成元。第 9.7 节给出低缺陷计数与平均论证。它确定了边分解仍需要的格点估计与局部表示估计。

*层次素数 $N$。* 这里 $\gamma_N=0$。记 $\delta_0$ 为移位对角源格，$U_N$ 为称为上升算子的平移之和。取 $S_\iota$ 为这样的源形式：其在 $U_N^{m/2}$ 下的像在 $\delta_0$ 处为整。若 $d_*$ 是最后一个坐标在系数基与类上的次数和，则坐标的对称性给出 $k d_*\le d_X fa$。从对偶移位格变到移位格至多耗费 $d_*$。事实上，对角缩放把每个单项式乘以 $N$ 的最后坐标幂，故行列式指数是这些次数之和。上升算子把移位整形式送入对偶移位格。逐次拉回变格界。初始变换与 $m/2$ 份至多耗费 $(1+m/2)d_*\le mfb d_X$。对分歧输入，把链成对粘合，在移位格上以 $U_N^{m/2}v$ 替换原输入，并贡献一个规范至多 $N^{mfb}$ 的标量。每个直接提升至多把移位规范增加 $N^{fb}$。最后的限制把该终端移位界带到普通目标规范。总损失至多 $2mfb$，符合要求。
更详细地说，每一对直接阶段来自把粘合核展开为本原末列数据。共享奇秩处的对角移位以相反指数出现并相消。其余对本原向量的和给出其整数基数。把所得的上升算子移到输入上，得到前面各阶段交换标量之积。因此对第 $i$ 对，该标量是粘合标量、一个非负整数以及来自阶段 $0,\ldots,2i+1$ 的交换因子之积。该对的粘合标量规范至多为 $N^{2fb}$，所有交换因子的规范至多为一。对 $m/2$ 对作乘法，在标量上给出 $N^{mfb}$，在输入上给出 $U_N^{m/2}$。本原列恒等式需要源的分歧性。单对局部 Weil 作用及其标量估计是此迭代的输入。 ∎


**误差求和.** 
令 $K=4faL^2\log x_1$。对普通小素数，$\epsilon_p\log p\le K/p$。对 $p\equiv\pm1\pmod m$，写 $p=mc\pm1$、$1\le c\le x_1$。于是 $m/p\le2/c$，给出 $\epsilon_p\log p\le K/c$。层次项满足 $2mfb\log N\le K$，这里用到层次上界与 $a=xb$。把它记到 $c=1$ 上。对给定的 $c$，至多四个条目 $c,mc-1,mc+1,N$ 被计入。因此对每个有限素数集 $F$，


$$
\sum_{p\in F} \epsilon_p\log p\le4K(1+\log x_1)\le faL^3=U . \tag{9.14}
$$


最后的不等式用到由容许尺度得来的 $16\log x_1(1+\log x_1)\le L$。


### 9.6 一个适用于所有允许扭曲的矩阵

使用 (8.2) 的量词。局部矩阵作用于族的原始指标，而整行必须对每个允许的 $m$ 重扭曲都有效，该扭曲的层次范数与 $p$ 互素。


**命题 9.6（定理 A(b)）.** 
在 $\mathsf A_{\rm loc}$ 下工作。
对任意有限平移集 $t$，任意满足 $y_i=P_{g_i}\phi_i$、$g_i\in t$、$\phi_i\in\mathcal I$ 的族都满足 $\operatorname{IndexLe}(y,2|t|d_SU)$。


**证明.** 
固定 $p,\iota$。限制到 $M_\iota\cap S$ 的引理 9.5 与 (9.14) 证明了公共误差见证的存在性。使用所选用的见证 $e_p$（在 $c_B$ 中选定）及其相应的分歧清除模。把其清除性质应用于属于单个平移 $g$ 的原像。其矩阵的行列式赋值至多为 $d_Xe_p$。每个被清除的源行 $v$ 仍保持分歧。对每个允许扭曲，选取该扭曲的跷跷板数据。$z_v$ 的链赋值至少为 $\gamma_p-e_p$，且 $|c_B|_p=p^{\lfloor\gamma_p-e_p\rfloor}$。因此缩放后的链对所有扭曲都是整的。在 $\mathcal P\cup\{N\}$ 之外的素数处，同一公式以零指数成立。

投影与平移保持该断言。事实上，有限群特征公式把每个 $|G|e_0(t')$ 写成特征值乘以整数维数之和，从而是代数整数。提升的第一块平移保持整值，故其整倍数的求和留在格中。由线性性，$y_i$ 的每个被清除行（对这个 $g$）在每个允许提升下都是整的。按每个指标对应一个见证 $g_i$ 划分指标，并把非空部分的矩阵放在对角线上。行列式赋值相加。因此 $\delta_p=|t|d_X e_p$ 同时适用于所有 $\iota$（在 $p$ 之上）。由所选见证预算与 (9.3)，其总对数代价至多 $2|t|d_SU$。空族使用行列式 $1$。 ∎


对从 $P_g\mathcal S$ 中选取的族，阿基米德估计作用于原始向量，而有限位清除作用于同一批带指标的向量。特别地，若这样的 $n$ 个向量独立，Hadamard 不等式在每个共轭处把其未扭曲提升的格拉姆行列式界定为 $\exp(n(H-m\mathcal{T}_D+V))$。


### 9.7 留数维数与例外素数处的平均

保留例外情形的记号。轨道长度受 $m\le o\nu$ 与 $\nu\le f$ 约束。因此在例外素数处有 $q=p^{o\nu}\ge3^m\ge a^4$（$p\ge13$）。对另一个大次数条件，$o\le r$ 与塔尺度推出 $P_0^{3r}\le x_1^{3r^2}\le\sqrt b$。在剩余因子中使用 $\log q\le o\nu\log x_1$。关于 $\nu,k,r,f$ 的容许界给出 $(\nu k\,o\nu\log x_1/\theta)^5\sqrt b\le a$。这验证了两个大次数要求的方向：剩余域支配次数，而次数又支配控制缺陷所需的精度。

下面是留数维数估计的数值部分。在 $\nu$ 个字母的循环中，取次数为 $a$ 的多项式（每组 $k$ 个变量）。记其单项式计数为 $D_a=\binom{a+k-1}{k-1}^{\nu}$。令 $t$ 等于同余精度的缺陷阈值，并令 $E'=4tP_0^{2r}$。设 $s_r$ 为抛物指标，$S_{\rm res}$ 为这样的留数子空间：其经块 Levi 群平移后在缺陷超过 $3t$ 的指数处系数为零。格点估计把 $\dim S_{\rm res}$ 界定为 Levi 旗因子乘以缺陷锥在若干次数板之积中的体积，其中上界次数至多为 $a+E'$。一个次数板在锥中的比例为


$$
\prod_{j=1}^k \frac{q-1}{q^j-1}.
$$


其倒数计数完全旗。选定特别的 $r$ 维空间及其两个块中的旗，至多贡献这么多个旗。因此乘以 $s_r$ 后，旗因子与锥比例相消。用单纯形切片的体积界定每个扩大后的次数板，得到


$$
s_r\dim S_{\rm res}
 \le \exp\bigl(\nu(k-1)E'/a\bigr)
       \left(\frac{a^{k-1}}{(k-1)!}\right)^\nu
 \le (1+\theta)D_a.
$$


事实上，$8\nu ktP_0^{2r}\le\theta a$ 给出 $2\nu(k-1)E'/a\le\theta\le1$，且 $e^z\le1+2z$（对 $0\le z\le1/2$）。这解释了为何是比例 $\theta$（而非每条边一整个维数）进入余长界。此计算中的几何输入是：容许格点被扩大后的次数板所包含，以及所述的锥比例。其精确陈述在一致性对照中。


**中间边配对.** 
在标记素数处的特征零赋值环上工作。记 $w^2=p$、$\nu=2h$、$P_0=p^o$、$c_0=k^2o\nu$（即 $k^2\log_p q$），并固定一个整数精度 $c$，最终取 $5\nu c_0$。沿循环字母，多项式的次数为 $a$（在每组 $k$ 个变量中）。令 $t=3kc$。在大次数范围内，一个一般矩阵中的 Frobenius 替换的次数至多为 $D_*=\nu ak(h+2)P_0^h$，其中 $D_*+k<q$。在每个字母处，选取一般矩阵多项式环上的整泛函 $I_j$，它具有三个性质。它在两个块的 Levi 群的共轭作用下不变。它消去跨边界的行次数（第二块第一行的次数减去第一块最后一行的次数）超过 $2tP_0^h$ 的单项式。对次数至多 $D_*$、且其 Levi 共轭使所有这些系数都落在理想 $J$ 中的多项式，它等于 $p^{c_0}$ 乘以在单位元处的赋值，模 $J$。

这里尺度 $p^{c_0}$ 来自对角权 $p^{c_0}/\binom{d}{\alpha}$，后者处于齐次次数 $d\le D_*$ 中。它们是整的，因为共有 $k^2$ 个元素，且 $p$ 进制进位公式把多项式系数赋值界定为 $k^2\log_p q$（对 $d<q$）。在次数 $d$ 上，该泛函是加权系数算子在张量幂 $(O^k)^{\otimes d}$ 上的迹，减去其在由行次数超过阈值的张量在块 Schur 代数下生成的子模上的迹。全张量幂上的迹由多项式计数给出为单位元处的缩放赋值。对高权单项式，其像落在高权子模中，故两个迹相同。共轭不变性由两个迹中的基变换得到。在所述系数条件下受限迹落在 $J$ 中的剩余断言，用到有限域插值与 $D_*+k\le q$ 时块 Schur 代数的张成性。我们把这个整迹引理保留在局部输入之中。

在子集 $J_0$ 中的字母处用 $I_j$ 收缩一般 Frobenius 替换，在其余字母处用 $p^{c_0}$ 乘单位元赋值来收缩。称所得算子为 $A_{J_0}$。当 $J_0=\varnothing$ 时它等于 $p^{\nu c_0}$ 乘以恒等算子。当除 $j$ 外的所有字母都已收缩时，一般替换上的权估计表明：对模 $w^c$ 存活的系数，


$$
\left|\frac{\text{row weight at }j}{P_0^h}-
    \text{defect of the output monomial at }j+h\right|\le t.
$$


该估计是局部 Frobenius 因子输入。其余每个字母处的 Levi 不变性迫使其两个根权平衡，因此左边只出现自由的那一份。输出缺陷 $>3t$ 迫使行权 $>2tP_0^h$。因此在所有字母都被收缩之后，每个 Levi 平移的每个这样的系数都模 $w^c$ 为零。

为比较 $J_0$ 与 $J_0\cup\{j\}$ 的配对，先把剩余的单矩阵多项式与全边测试向量 $h'$ 配对。若在单矩阵系数的某个 Levi 共轭中存活一个高权单项式，同一不等式迫使缺陷 $>t$。它与 $h'$ 的配对可被 $w^c$ 整除：由转置伴随性，它等于对角配对权乘以 $h'$ 的转置平移中的该系数，而全边深度估计给出该整除性。因此配对多项式的每个高权系数都落在 $(w^c)$ 中。$I_j$ 的第三个定义性质表明，插入 $j$ 在模 $w^c$ 下保持该配对。裂项相消给出


$$
\langle A_{\rm all}h,h'\rangle\equiv p^{\nu c_0}\langle h,h'\rangle
 \pmod {w^c}.
$$


这两个结论解释了为何同一平均既给出留数缺陷界，又给出清除中间边配对所需的同余。


## 10 扩散源形式并选取行列式族


沿用 §8 的记号，令 $Q=\rho(e_0)$ 为好型投影算子，从而 $Y_T=QY$。在完整的源上，与剩余作用相联系的映射为


$$
G=\prod_{i=0}^1\prod_{w\mid p_i\text{ chosen}}\mathrm{GL}_r(\mathbb F_w),
  \qquad B_g=|G|Q\rho(g)\Pi:X\longrightarrow Y_T.
$$

把 $B_g$ 限制到 $S$ 上并乘以定理 9.1 中的非零标量 $c_B c_{\rm ss}^{-1}$，所得映射即为 $P_g$。


**定理 B（扩散）.** 在 §10.6 的假设 F0–F7 下，


$$
d_T>0,\qquad
 |t|d_S\le5d_T\log(1+2b^2),\qquad
  \dim\sum_{g\in t}P_g(S)\ge(1-4/b^2)d_T \tag{10.1}
$$


对某个有限集 $t\subseteq G$ 成立。算术假设给出同一缩放映射上的两个估计 (10.2) 与 (10.3)。


### 10.1 从两个 Hilbert–Schmidt 估计到新的平移


选取源坐标，其指标为（源类，贝塞尔坐标）构成的对（坐标同构包含按格尺度所作的中心平移）。在这些坐标下，$X$ 是非零欧氏空间。在这些坐标下定义 ${\Pi_{\rm sc}}=(\operatorname{vol}(K_{\rm pr})\nu)^{-1/2}\Pi$，其中 $K_{\rm pr}$ 为主层次，$\nu>0$ 为幂幺余体积。体积与余体积均为正。我们使用 Hilbert–Schmidt 范数 $\|C\|_{\rm HS}^2=\operatorname{tr}(C^*C)$。算术论证给出的估计为


$$
\begin{align}
\|Q{\Pi_{\rm sc}}\,\operatorname{pr}_Z\|_{\rm HS}^2
 &\ge \dim Z-5b^{-4}d_X\quad(Z\subset X), \tag{10.2} \\ d_T\sum_{g\in G}\|{\Pi_{\rm sc}}^*\rho(g){\Pi_{\rm sc}}\|_{\rm HS}^2
 &\le |G|(1+9b^{-4})d_X^2. \tag{10.3}
\end{align}
$$

它们向更原始输入的归约见下文。取 $Z=X$，则由 (10.2) 得 $\|Q{\Pi_{\rm sc}}\|_{\rm HS}^2>0$，因为 $b\ge1000$ 且 $d_X>0$。故 $d_T>0$。令 $\epsilon=(8b^2)^{-1}$。容许尺度蕴含 $5b^{-4},9b^{-4}\le\epsilon$ 以及 $0<\epsilon<1/16$。

设 $F\subset Y_T$，$\alpha=\dim F/d_T$，并令 $C_g=\rho(g){\Pi_{\rm sc}}{\Pi_{\rm sc}}^*\rho(g)^*$。由迹的循环性，


$$
\langle C_g,C_h\rangle_{\rm HS}
 =\|{\Pi_{\rm sc}}^*\rho(g^{-1}h){\Pi_{\rm sc}}\|_{\rm HS}^2 .
$$

对两个指标求和并与 $\operatorname{pr}_F$ 作迹配对，得到恒等式


$$
\left\|\sum_g C_g\right\|_{\rm HS}^2
 = |G|\sum_g\|\Pi_{\rm sc}^*\rho(g)\Pi_{\rm sc}\|_{\rm HS}^2,
 \qquad
 \operatorname{tr}(\operatorname{pr}_F C_g)
 = \|\operatorname{pr}_F\rho(g)\Pi_{\rm sc}\|_{\rm HS}^2.
$$

在算子空间中使用柯西–施瓦茨不等式，并结合 (10.3)，给出


$$
\left(\frac1{|G|}\sum_g
     \|\operatorname{pr}_F\rho(g){\Pi_{\rm sc}}\|_{\rm HS}^2\right)^2
 \le\alpha(1+\epsilon)d_X^2 .
$$

由于 $2\sqrt{\alpha(1+\epsilon)}\le\alpha+1+\epsilon$，存在某个 $g$ 满足 $\|\operatorname{pr}_F\rho(g){\Pi_{\rm sc}}\|_{\rm HS}^2 \le(1+\alpha+\epsilon)d_X/2$。令 $Z=(Q\rho(g){\Pi_{\rm sc}})^{-1}F$。在 $Z$ 上，映射 $Q\rho(g){\Pi_{\rm sc}}$ 与 $\operatorname{pr}_F\rho(g){\Pi_{\rm sc}}$ 一致：与 $Y_T$ 正交的分量也与 $F$ 正交。此外 $Q$ 与酉算子 $\rho(g)$ 交换。于是


$$
\dim Z-\epsilon d_X
 \le\|Q{\Pi_{\rm sc}}\operatorname{pr}_Z\|_{\rm HS}^2
 =\|\operatorname{pr}_F\rho(g){\Pi_{\rm sc}}\operatorname{pr}_Z\|_{\rm HS}^2
 \le(1+\alpha+\epsilon)d_X/2.
$$

坐标变换以及把映射乘以非零标量，都保持每个子空间的原像维数。特别地，$Q\rho(g){\Pi_{\rm sc}}$ 与 $B_g$ 的原像维数相等。我们已证明：对每个 $F\subset Y_T$，都存在 $g$ 使得


$$
\dim B_g^{-1}F\le\left(\frac{1+\alpha}{2}
                  +\frac32\epsilon\right)d_X . \tag{10.4}
$$

该论证使用了完整的未投影矩 ${\Pi_{\rm sc}}^*\rho(g){\Pi_{\rm sc}}$，以及对 $Q{\Pi_{\rm sc}}$ 的投影后劣估计。


### 10.2 带基数界的贪心选取


若 $c=d_T-\dim F>16\epsilon d_T$，则对 $F$ 应用 (10.4)。到 $Y_T/F$ 的映射由 $B_g$ 诱导，其核为 $B_g^{-1}F$，因此


$$
\dim(F+B_g(X))-\dim F
 \ge (\tfrac12(1-\alpha)-\tfrac32\epsilon)d_X
 \ge \tfrac25(1-\alpha)d_X.
$$

事实上 $\tfrac12-\tfrac3{32}=\tfrac{13}{32}>\tfrac25$。记 $\lambda=2d_X/(5d_T)>0$。从 $F=0$ 出发，第一步可行，且其增益不超过 $d_T$，故 $\lambda\le1$。在每一步中，若余维数超过 $16\epsilon d_T$，则某个平移可把它降到至多 $(1-\lambda)c\le e^{-\lambda}c$。这样的平移此前不可能被选过（增益为正）。若已达到阈值则停止，否则至多使用


$$
j=\left\lceil\lambda^{-1}\log(1/(16\epsilon))\right\rceil
$$

步。经过 $j$ 步后，缺失的份额至多为 $e^{-j\lambda}\le16\epsilon$；提前停止也已足够。由于 $j\lambda\le1+\log(1/(16\epsilon))$，如此得到的集合 $t$ 同时满足


$$
\begin{align}
|t|d_X&\le\tfrac52(1+\log(1/(16\epsilon)))d_T
 \le5d_T\log(1+2b^2), \tag{10.5} \\ \dim\sum_{g\in t} B_g(X)&\ge(1-16\epsilon)d_T
 =(1-2/b^2)d_T. \tag{10.6}
\end{align}
$$

对 (10.5) 中第二个不等式，利用 $1/(16\epsilon)=b^2/2\le1+2b^2$ 与 $\log(1+2b^2)\ge1$。该论证对所陈述的维数比成立；没有对平移个数作任何隐含的取整。

### 10.3 限制到分歧形式所造成的损失


在 $f$ 个整除 $\pi$ 的位处的标量平移，其阶整除 $N-1$。由 (9.3) 中自由层次的维数计数，定义 $S$ 的交满足


$$
d_X-d_S\le \frac{f}{N-1}d_X\le b^{-8}d_X, \tag{10.7}
$$

这里用到 $f\le b$ 与 $N-1\ge b^9$。

选取线性空间的补 $X=S\oplus C$。对*同一个*集合 $t$，$\sum_g B_g(X)$ 的维数至多为 $\sum_g B_g(S)$ 的维数加上 $|t|\dim C$。由 (10.5) 与 (10.7)，


$$
|t|(d_X-d_S)\le 5 b^{-8}\log(1+2b^2)d_T
 \le (2/b^2)d_T .
$$

最后一个不等式例如可由 $\log(1+2b^2)\le 2b^2$ 与 $b^4\ge5$ 得到。把限制后的映射乘以 $c_Bc_{\rm ss}^{-1}$ 不改变它们的值域。因此


$$
\sum_{g\in t}P_g(S)=\sum_{g\in t}B_g(S),\qquad
 \dim\sum_{g\in t}P_g(S)\ge(1-4/b^2)d_T.
$$

由于 $d_S\le d_X$，(10.5) 也给出 $|t|d_S$ 的界。这就从 (10.2)–(10.3) 证明了 (10.1)。


### 10.4 两个矩估计的算术来源


下面我们进一步追溯 (10.2) 与 (10.3)。使用 $D$ 的填充数据，记 $M=p_0p_1$，并令 $R\subset G=G_0\times G_1$ 为贝塞尔子群的约化。设 $\delta$ 为各局部贝塞尔形式度之积，$\mu$ 为标准正定秩 $r$ 格的亏格的质量。令


$$
I_0=|R|d_X,\qquad I_*=d_X^2/(\delta\mu),\qquad q_g={\Pi_{\rm sc}}^*\rho(g){\Pi_{\rm sc}}.
$$

类代表 $h_c$、截断 $\beta_c$ 与向量贝塞尔函数 $W$ 均取自填充数据。记 $\mathcal A(g;c,c')$ 为矩阵


$$
\sum_{\gamma:\ h_c^{-1}\gamma h_{c'}\in K,\,              \operatorname{red}(h_c^{-1}\gamma h_{c'})=g}
 \int \beta_c(x)\beta_{c'}(\gamma^{-1}x)
             W(x)W(\gamma^{-1}x)^*\,dx .
$$

这里 $K$ 是格稳定化子；积分取在填充模型中实酉群之积上。求和遍历有理点。在以 $(c,i)$ 为指标的源正交基下，$q_g$ 的各块即这些块除以 $\nu$；若内积对第二个变量取线性，则还需逐元素取共轭。特别地 $\|q_g\|_{\rm HS}^2=\nu^{-2}\sum_{c,c'}\|\mathcal A(g;c,c')\|^2$。

给出这一恒等式的展开（unfolding）从两个 Poincaré 级数的 Petersson 积出发，把属于 $(c,i)$ 的级数展开到其种子，并在类点 $h_c$ 处求另一个级数的值，其中该点已按 $g$ 的一个代表作平移。种子的有限支集恰好选出所展示的同余条件，并带有因子 $\operatorname{vol}(K_{\rm pr})$。实同胚的变量替换给出两个截断与贝塞尔函数之积。把两个级数同时乘以 $(\operatorname{vol}(K_{\rm pr})\nu)^{-1/2}$ 便得到因子 $\nu^{-1}$。F1 是周期定义的 $\Pi$ 与该级数的拟合等同，以及规范化种子恒等式与块恒等式。此处所用振幅积分的绝对可和性由 §10.5 中的优控推出。


**贝塞尔子群邻近处.** 记 $r_\psi(g)$ 为这样的算子：其各块来自限制到贝塞尔子群上的同一个振幅和；它是 $R$ 上的酉表示，并在 $R$ 之外取零延拓。下面说明作用与迹如何进入证明。对 $t\in R$，关于列类与 $t^{-1}$ 的一个有理贝塞尔项确定一个新的类，以及贝塞尔坐标的一个酉变换。在该列上的纯贝塞尔和中，新类处的块就是这个酉矩阵（其共轭由内积固定），其余各块全为零。事实上，把该项移到单位块，在那里对两个截断与贝塞尔函数积分得到 $\nu$ 倍的单位。这个单位块规范化与类坐标的变换都属于 F1 中的拟合恒等式。复合两个项变换相当于把它们的矩阵相乘。逆群元素处的块由把有理项换成其逆再取伴随得到。于是 $r_\psi(1)=1$，且 $r_\psi$ 在 $R$ 上是酉的。把同样的变量替换从右侧作用到完整的和上，得到 $q_{gt}=q_g r_\psi(t)$。对 $u\in X$，$d=\rho(t){\Pi_{\rm sc}}u-{\Pi_{\rm sc}}r_\psi(t)u$ 现在满足 ${\Pi_{\rm sc}}^*\rho(g)^{-1}d=0$，对每个 $g$ 均如此；因此它与每个 $\rho(g){\Pi_{\rm sc}}X$ 张成的子空间正交。而它又属于该子空间本身，故 $d=0$。这就证明了 $\rho(t){\Pi_{\rm sc}}={\Pi_{\rm sc}}r_\psi(t)$。令 $E_g=q_g-r_\psi(g)$；于是 $E_{sg}=r_\psi(s)E_g$ 与 $E_{gs}=E_gr_\psi(s)$ 对 $s\in R$ 成立。记 $\Omega_i=R G_i$，其中 $G_i$ 作为一个因子嵌入。所需的定量估计为


$$
\sum_{g\in\Omega_i}\|E_g\|_{\rm HS}^2\le b^{-12}I_0
 \qquad(i=0,1). \tag{10.8}
$$

对 $g\in R$，$E_g=({\Pi_{\rm sc}}^*{\Pi_{\rm sc}}-1)r_\psi(g)$，故其 Hilbert–Schmidt 范数的平方为常数。把 (10.8) 限制到 $R$ 并除以 $|R|>0$，得到


$$
\|{\Pi_{\rm sc}}^*{\Pi_{\rm sc}}-1\|_{\rm HS}^2\le b^{-12}d_X . \tag{10.9}
$$

对每个子空间 $Z\subset X$，


$$
\|{\Pi_{\rm sc}}\operatorname{pr}_Z\|_{\rm HS}^2
 =\dim Z+\operatorname{tr}(\operatorname{pr}_Z({\Pi_{\rm sc}}^*{\Pi_{\rm sc}}-1))
 \ge\dim Z-b^{-6}d_X\ge\dim Z-b^{-4}d_X.
$$

此外 $\|q_1\|_{\rm HS}^2\le(1+b^{-6})^2 d_X\le 2d_X$。

为证明 (10.8)，按链节对各项分组。对约化的一个子集 $\Omega$，令 $\mathcal E(\Omega)$ 为截断振幅范数平方之和，其中对具非零框架判别式的项按链节逐个计算。链节是由 $v,\gamma^{-1}v$ 的类对构成的子模，位于各向同性框架张成空间的正交补模去该张成空间所得的商中，其中 $v$ 与框架张成空间及其 $\gamma$-平移均正交。令 $\operatorname{meetNorm}(g)$ 为框架张成空间与其平移非平凡相交的各位处范数之积。近对计数给出如下界。若 $0<z\le\operatorname{meetNorm}(g)$ 在整个 $\Omega$ 上成立，则


$$
\mathcal E(\Omega)/\nu^2\le (b^{2f}/z)^k I_*;
$$

来自不同链节类或零判别式的误差在规范化截断第二矩中为 $b^{-kf}I_0$，而去掉截断的误差在范数平方中至多为 $b^{-40}I_0$（F2–F4）。在避开非平凡单位根标量陪集的区域上，非贝塞尔项等于剩余项。按链节展开平方，再在所有块构成的空间中取三角不等式，得到


$$
\sqrt{\sum_{g\in\Omega}\|E_g\|_{\rm HS}^2}
 \le\sqrt{\mathcal E(\Omega)/\nu^2}+ b^{-15}\sqrt{I_0}, \tag{10.10}
$$

因为 $kf\ge40$ 且 $2b^{-20}\le b^{-15}$。对 $\Omega_i$，其约化在另一个素数处与某个贝塞尔元素及其共轭相匹配；标量陪集的避开由第一个框架向量得到，而 $z\ge(M/b)^f$ 由层次素数之间的可比较性得到。填充的界 $I_*\le(M/b^6)^{kf}I_0$ 与 $kf\ge40$ 给出


$$
(b^{2f}/z)^k I_*\le b^{-3kf}I_0\le b^{-30}I_0.
$$

于是 (10.10) 的右端至多为 $2b^{-15}\sqrt{I_0}$；平方并利用 $4b^{-30}\le b^{-12}$ 即证得 (10.8)。

**投影到好型的代价.** 在素数 $p_i=q$ 处，$f$ 个域中每个都有 $q$ 个元素。逐素数的良幂等元 $e_i^{\rm pr}$ 是如下标签元组之和：次数为 $r$、在每个位处允许、且至少在一个位处本原。允许是指首一、无平方因子，且在域中不以零或 $M_0$ 次单位根为根，其中 $M_0=q_2$ 是 §8 的排除模数。本原是指不可约且有一个 $q^r-1$ 阶的根。对无平方因子标签的每个不可约因子 $p$，记 $d=\deg p$ 并在 $\mathbb F_{q^d}^\times$ 中选取一个根。这个循环群与其对偶的忠实等同与 $q$ 次幂映射交换，故根的 $d$ 次 Frobenius 轨道给出一个 $d$ 次的特征轨道。由引理 F.3，层次投影算子中所用的 Hall 函数 $\tau_p$ 等于该轨道在正次数规范化下的单盒 Green 特征。Green 定理 [11] 给出其次数 $\prod_{h=1}^{d-1}(q^h-1)$。不同的不可约因子给出不同的轨道。由于标签无平方因子，这些特征的抛物诱导就是由这些轨道之集所指标的不可约特征，每个轨道的分拆为 $(1)$；不同的标签给出不同的特征。按构造，标签函数恰是这个诱导乘积。对因子次数 $d_j$，$\sum_j d_j=r$，由旗计数，诱导抛物子群的指数为 $\prod_{h=1}^r(q^h-1)/\prod_j\prod_{h=1}^{d_j}(q^h-1)$。乘以诱导次数，得到


$$
\chi(1)=\frac{\prod_{h=1}^{r}(q^h-1)}{\prod_j(q^{d_j}-1)},
 \qquad \frac{\chi(1)^2}{|\mathrm{GL}_r(\mathbb F_q)|}
 \ge q^{-r}\prod_{h=1}^r(1-q^{-h})\ge w_q,
 \qquad w_q=(1-r/q)q^{-r}.
$$

于是每个特征幂等元在单位处的正系数至少为 $w_q$。

有 $q^r$ 个次数为 $r$ 的首一多项式；至多 $(1+M_0)q^{r-1}$ 个具有被排除的根。非无平方因子的多项式形如 $p^2h$，其中 $p,h$ 首一且 $\deg h<r$；对 $h$ 的每个可能次数，这样的乘积至多有 $q^{r-1}$ 个。因此允许者的加权计数至少为 $1-\eta$，其中 $\eta=(1+M_0+2r)/q$。本原多项式有 $\varphi(q^r-1)/r$ 个：本原元不可能落在真子域中，且在 Frobenius 作用下的轨道长度为 $r$。对整数 $u$，若它有 $j$ 个不同素因子，则第 $i$ 小的素因子至少为 $i+1$，从而 $\varphi(u)/u\ge\prod_{i=1}^j i/(i+1)=1/(j+1)$；又 $2^j\le u$。于是 $u\le\varphi(u)(1+2\log u)$。对每个首一多项式取权重 $w_q$，非本原多项式的计数至多为 $\exp[-1/(2r(2r\log q+1))]$。把所有 $f$ 个域上的加权计数相乘，再减去没有本原多项式的元组，得到


$$
(1-e_i^{\rm pr})(1)\le1-(1-\eta)^f+
   \exp[-f/(2r(2r\log q+1))]\le f\eta+b^{-9}\le b^{-8}/2.
$$

最后两个不等式是尺度检查：$0\le\eta\le1$、$f\ge 2r(2r\log q+1)\,9\log b$ 与 $f\eta+b^{-9}\le b^{-8}/2$。张量积 $e_0=e_0^{\rm pr}\otimes e_1^{\rm pr}$ 的作用即 $Q$。这解释了为何要同时施加两个良素数条件。

对补幂等元 $x=1-e_i^{\rm pr}$，卷积 $f(g)\mapsto\sum_{t\in G_i}x(t)f(gt)$ 是 $G$ 上算子值函数空间上的正交投影：它是自伴幂等元的群代数作用。把它作用到 $E_g$ 上（后者截断在 $\Omega_i$ 上）。在 $R$ 上其值为 $r_\psi(s)\sum_{t\in G_i}x(t)E_t$。利用 (10.8) 并除以 $|R|$，得到


$$
\left\|\sum_{t\in G_i}x(t)E_t\right\|_{\rm HS}^2\le b^{-12}d_X .
$$

对 $t\in G_i$，另一个素数处的分量是单位。对角贝塞尔项是 $U_{\rm Bes}\rtimes U(X_0)$ 的一个有理元素，它经其类代表共轭后为整元素，并在该另一素数处约化为单位。这里 $U_{\rm Bes}$ 是贝塞尔子群的幂幺根。其中间的 $U(X_0)$-块继承整性与单位约化。由该素数处的自由性，其有理部分为单位。因此对角项仅当 $t$ 属于整幂幺元的像时才可能出现。此时用幂幺代表平移单位块，会把每个对角元素乘以它的约化特征 $\psi_U(t)$。把 $d_X$ 个元素求和得 $\operatorname{tr}r_\psi(t)=d_X\psi_U(t)$，其中 $\psi_U$ 在别处取零延拓。中心性在迹和中把 $\psi_U$ 换为其共轭平均 $\psi_U^\natural$。局部双框架质量估计蕴含


$$
\sum_{g\in G}|\psi_U^\natural(g)|^2\le2 . \tag{10.11}
$$

这是下面的输入 F5。幂等元的自伴性与幂等性给出 $\sum_t|x(t)|^2=x(1)$。由柯西–施瓦茨不等式，贝塞尔迹贡献的绝对值至多为 $d_X\sqrt{(b^{-8}/2)2}=b^{-4}d_X$。余项的迹的绝对值至多为 $\sqrt{d_X}\,b^{-6}\sqrt{d_X}\le b^{-4}d_X$。由于 $\rho(x)$ 是正交投影，


$$
\|\rho(x){\Pi_{\rm sc}}\|_{\rm HS}^2
 =\operatorname{tr}({\Pi_{\rm sc}}^*\rho(x){\Pi_{\rm sc}})\le2b^{-4}d_X.
$$

两个良投影算子交换。它们的乘积所遗漏的范数平方至多为各因子所遗漏者之和（关于其中一个因子作正交分解）。故 $\|(1-Q){\Pi_{\rm sc}}\|_{\rm HS}^2\le4b^{-4}d_X$。在任意子空间 $Z$ 上，把它从 (10.9) 之后的劣估计中减去，即得 (10.2)。

**整体第二矩.** 令 $\beta(g)=\|q_g\|_{\rm HS}^2$。这个非负函数是正型的：它是 §10.1 中算子 $C_g$ 的 Gram 相关。特别地 $\beta(g)\le\beta(1)\le2d_X$。

我们给出把局部主项转化为整体界的有限群论证。在 $p_0$ 上方的选定位处，框架向量是框架张成空间中的非零向量，或其在共轭位处的对偶中的非零向量。对这样的位构成的集合 $T$，令 $K_T\subset G$ 在每个位处固定一个指定的框架向量，并令 $s_T=\sum_{g\in K_T}\beta(g)$。定义 $D_{\rm fix}=b^{6k}$、$C_T=D_{\rm fix}^{-|T|}I_*$ 以及 $x=b^{-4}$。称一个约化是开的，若在 $p_0$ 上方的选定位处，框架配对矩阵的所有相关前主子式非零。开链节估计 (F6) 把 $K_T$ 与开约化之交上的规范化链节矩界定为至多 $(1+x)C_T$。由于 $I_0\le C_T$（由 $b^{11kf}I_0\le I_*$ 得出），且开约化避开标量陪集，故 (10.10) 给出


$$
\sum_{g\in K_T,\,g\text{ open}}\beta(g)
 \le (\sqrt{1+x}+b^{-15})^2 C_T\le(1+4x)C_T.
$$

对在所有 $f$ 个位处的固定子，标量陪集的计数至多为 $M^f|R|$，每项至多为 $2d_X$。尺度界蕴含 $8M^f I_0\le C_T$：用到 $M\le b^{23}$、$8\le b$、$23f+1\le5kf$。在标量陪集之外，$z\ge p_0^f\ge b^{10f}$；链节界至多为 $b^{-2kf}C_T\le C_T/8$，且 $b^{-30}I_0\le C_T/8$。在 (10.10) 中使用 $(u+v)^2\le2(u^2+v^2)$，非标量贡献至多为 $C_T/2$，而标量贡献至多为 $C_T/2$。因此当所有位都固定时 $s_T\le C_T$。

对其他固定子则需要一个有限域估计。设 $\Gamma$ 为有限群，$\beta:\Gamma\to\mathbb R_{\ge0}$ 为正型，$q$ 为剩余域大小，$\pi$ 为 $\Gamma$ 在 $\mathrm{GL}_r(\mathbb F_q)$ 中的表示。假设对两个单射框架映射 $A_0,A_1:\mathbb F_q^j\to\mathbb F_q^r$ 中任一个的任一非零列（第二个框架上的作用取反步），其稳定化子的 $\beta$-质量都至多为 $Y_0$。则


$$
q\sum_{\det(A_1^t\pi(g)A_0)=0}\beta(g)
 \le 2\sum_{\Gamma}\beta(g)+q^{j+r/2}Y_0 . \tag{10.12}
$$

为验证它，取实现正型的向量 $u_g$，即 $\langle u_a,u_b\rangle=\beta(a^{-1}b)$，并取 $\ell^2(\mathbb F_q^r)$ 的 δ 正交基与傅里叶正交基。$\sum_a\delta_{\pi(a)z}\otimes u_a$ 的范数平方等于 $|\Gamma|$ 乘以 $z$ 的稳定化子质量。在傅里叶基中，$\pi(a)^{-t}v$ 处的同一恒等式对偶稳定化子同样成立。交叉内积为 $|\Gamma|q^{-r/2}\sum_g\psi(v^t\pi(g)z)\beta(g)$，其中 $\psi$ 为非平凡加法特征，傅里叶符号作相应选取。柯西–施瓦茨不等式界定其实部，故加权特征和的实部至多为 $q^{r/2}Y_0$，只要 $v=A_1 y,z=A_0 x'$ 均为非零参数向量。对 $Z_g=A_1^t\pi(g)A_0$，加法正交性给出 $\sum_{y\in\mathbb F_q^j}\mathbb E_{x'\in\mathbb F_q^j} \psi(y^t Z_g x')=|\ker Z_g^t|$，其值至少为 $q$（当 $Z_g$ 奇异时）。由于 $\beta(g)\ge0$，把这个逐点下界乘以 $\beta(g)$ 再求和。坐标轴 $y=0$ 与 $x'=0$ 至多花费总质量的两倍；其余配对至多花费 $q^{j+r/2}Y_0$。这就证明了 (10.12)。应用中的权重是 Hilbert–Schmidt 范数的平方，故它满足逐点符号条件。

符号条件在一般陈述中是必要的。让 $S_3$ 通过置换前三个坐标作用在 $\mathbb F_2^4$ 上，并取其符号特征作为 $\beta$。这个一维特征是正型的。每个向量与余向量稳定化子都含有一个对换，因为其前三个坐标中有两个相同。它们的带号质量全为零。取 $j=2$，取 $\operatorname{im} A_0=V=\langle e_1,e_2+e_4\rangle$，并选取 $A_1$ 使 $\ker A_1^t=(12)V$。该子式奇异当且仅当 $gV\cap(12)V\ne0$。比较每个平面中的三个非零向量，得到 $g=1,(12),(123),(132)$。它们的符号之和为二，而总带号质量为零。当 $Y_0=0$ 时，若去掉符号条件，所断言的不等式将写作 $4\le0$。

选取位之集及其框架向量，使 $D_{\rm fix}^{|T|}s_T$ 最大；所有选择都是有限的。由极大性，在 $T$ 之外的位处，当前固定子中每个附加向量或余向量稳定化子的质量至多为 $s_T/D_{\rm fix}$。若 $T$ 已满，则前面关于所有位的界已足够。否则对此类位处的每个前主子式应用 (10.12)；相关框架映射是单射的。尺度不等式 $p_0^{j+r/2}\le D_{\rm fix}$ 对子式大小 $1\le j\le\varrho+1$ 成立，且 $p_0\ge b^{10}$。因此每个奇异子式质量至多为 $3s_T/b^{10}$。非开约化在该位处有一个相关子式为零；$\varrho+1\le b$ 蕴含所有非开约化的质量至多为 $xs_T$。结合开估计，


$$
s_T\le(1+4x)C_T+xs_T\quad\Longrightarrow\quad
 s_T\le(1+9x)C_T
$$

因为 $0\le x\le1/10$ 且 $(1-x)(1+9x)-(1+4x)=x(4-9x)\ge0$。空位集是容许的竞争者，因此


$$
\sum_{g\in G}\|q_g\|_{\rm HS}^2
 \le D_{\rm fix}^{|T|}s_T\le(1+9b^{-4})I_* . \tag{10.13}
$$


**目标维数.** 由 F7，$Y_0$ 上的好形式与终端正定比较空间 $W_m$ 上的好形式维数相同。精确的输入是两个内形式在匹配 Harish–Chandra 参数下的尖点迹比较（下面的 F7）：秩至少为二，无限位个数为偶数，且所需的参数间隙成立。附录 C 证明了对所有允许的赫克算子归约到迹比较及其局部输入。取那里的恒等算子并对好型求和，即得这一维数等式。于是 $d_T$ 至多为正定空间 $W_m$ 上所有主层次形式的维数。该层次是自由的：有理稳定化元在每个位处（至共轭）为整元素，且在 $p_0$ 上方的选定位处同余于单位。其迹减去 $r$ 的范数至多为 $(2r)^{2f}<p_0^f$。被所有选定素数整除迫使迹为 $r$，再由阿基米德酉性即为单位。它在极大层次中的指数为 $|G|$，故类质量公式（或以稳定化子权重计算双陪集映射的自由纤维）给出 $|G|\mu$ 个类。每个类贡献权表示的维数，由 Weyl 次数公式 [12] 以及容许贝塞尔系统中的参数匹配，该维数为 $\delta$：对正定秩 $r$、最高权为 $\lambda$ 的表示，局部次数为 $\prod_{i<j}(\lambda_i-\lambda_j+j-i)/(j-i)$；此处的离散序列形式度在每个位处有相同的参数乘积。因此 $d_T\le |G|\delta\mu$。把 (10.13) 乘以此上界，便消去 $\delta\mu$ 这一分母（它出现在 $I_*$ 中），从而证明 (10.3)。

### 10.5 截断误差与近对求和


下面的计算把解析截断误差与绝对收敛性归结为单个几何分离估计，其中用到 F0 的拟合贝塞尔优控。记 $h=\varrho+1$、$i=r^3f$、$d_0=2hrf$。对阿基米德元组 $y$，令 $u(y)=\prod_v\max(1,\ell(y_v)/b^{6h})$，其中 $\ell(y_v)$ 是 $1+\|s y_v\|$ 在贝塞尔子群上的下确界。固定类 $c$、约化 $g$ 与点 $y$。给导致类 $c'$ 的项赋予权重 $\beta_{c'}(z)$，其中 $z=\gamma^{-1}y$。若 $u(z)\le R$、$R\ge1$，则该截断支集中的框架落在半径为 $\rho=b^{37h}R$ 的球中，该球位于其坐标所成的 $d_0$ 维实空间内。盒性质与刚性输入 F4 表明，在此球中不同的有理框架的坐标距离至少为 $(N\rho)^{-1}$。一个固定框架的总权重至多为一：同一类中具有相同框架与约化的两项，相差一个有理幂幺稳定化元，而该元素对截断所作的平移之和为一。把一个框架平移到原点，并把半径 $(2N\rho)^{-1}$ 的互不相交的球与半径 $2\rho+(2N\rho)^{-1}$ 的球作比较，得到加权计数


$$
C(R)\le(1+4N\rho^2)^{d_0}
     \le (b^{6h^2}R^2)^{d_0}.
$$

事实上 $N\le b^{60h}$、$h\ge23$，且 $134h+1\le6h^2$。由于 $4d_0<i$，分层积分给出


$$
\sum_{c',\gamma}\beta_{c'}(z)u(z)^{-i}
   =i\int_1^\infty C(R)R^{-i-1}\,dR
   \le 2b^{12h^3rf}.
$$

对局部的完整函数与截断函数，拟合优控给出 $\|W_v^{\rm side}(x)\|u_v(x)^{3i}\le w_v(x)\le a_v$ 以及 $a_v\int_{U_{\rm Bes}\backslash G_\infty(v)}w_v\le b^{400r^2}\dim V_v$。每个 $w_v$ 都是幂幺不变的。在两个核不同的轨迹上，$u(y)u(z)\ge b$：某个局部截断在长度 $>b^{6h+2}/2$ 处起作用。对任一个核，在每个自变量处用它备用幂次中的 $2i$ 个，再用 $i$ 个于 $z$ 处。三角不等式把差界定为


$$
2 b^{-2i}\prod_v w_v(y_v)a_v\ u(z)^{-i}.
$$

乘以 $\beta_c(y)\beta_{c'}(z)$，求和并积分。对 $c',\gamma$ 的求和至多花费 $2b^{12h^3rf}$，而对 $\beta_c\prod_v w_v$ 积分会以因子 $\nu$ 展开幂幺变量。差的范数的行和至多为


$$
4\nu b^{-2r^3 f+12h^3rf+400r^2 f}\prod_v\dim V_v
   \le \tfrac12\nu b^{-k^3f}.
$$

事实上 $\prod_v\dim V_v\le b^{2kf}$、$8\le b$，且


$$
12h^3rf+1+400r^2f+2kf+k^3f\le 2r^3f.
$$

对后者用 $12h^3+500\le k<r$：除 $k^3f$ 之外的项至多为 $402r^2f\le r^3f$。若不限制到变化的轨迹上，则去掉因子 $2b^{-2i}$ 的同一优控同时界定完整核与截断核，从而证明积分的绝对可和性。最后，行的范数平方由行和的平方界定，类的个数至多为 $I_0$，且 $|G|b^{40}\le4b^{2k^3f}$。最后一个估计由 $|G|\le M^{r^2 f}$、$M\le b^{23}$ 与 $23r^2f+40\le2k^3f$ 得到。对行求和并除以 $\nu^2$，即得 (10.10) 中使用的误差 $b^{-40}I_0$。


**链节相等与不等的配对.** 一块的平方被相应的项的有序对求和所界定。对同一非零判别式链节中的一对，其第一个代表同时确定约化与链节，故对所有链节平方求和不会带来额外重数。对其余项，先划分为非零判别式链节块与一个零判别式块，再展开平方。保留前者的平方，并用项大小之积界定其余乘积，其中包括零判别式块的整个平方。两种情形下来自两个振幅优控的因子均为 $\nu^2$。

对算术计数，令 $d$ 为配对判别式，$j=k-\dim_E(\mathrm{common\ link})$，$\tau=b^{kf/4}$，并令 $C_p>0$ 为填充的配对计数尺度。几何输入把项大小之积界定为


$$
\frac{B}{\tau^{j+2}C_p d^k}
 \quad\text{if}\quad
 (d\eta)^2\le G_\gamma G_{\gamma'},\quad
 D'\ge\max(H_\gamma,H_{\gamma'}),\quad
 \tau^{j+6}D'/\eta^k\le B .
$$

这里 $G_\gamma$ 是层次规范，$H_\gamma$ 是胞秩矩，二者均针对所指的近代表。判别式倒数的计数为 $\sum_{\text{pairs of corank }j}d^{-k}\le\tau^{j+2}C_p$。余秩至多有 $h^3+1\le\tau$ 个，故求和给出 $\tau B$。对相等链节有 $j\le1,\ \eta=z,\ D'=I_*$：结果为 $\tau^8 I_*/z^k=(b^{2f}/z)^k I_*$。对其余配对，对预算所需的界为 $B=I_0/\tau^{10}$，从而 $\tau B\le b^{-kf}I_0$。F.3 节证明了加权格计数，并把配对计数归结为在给定格上的单项重数。此外还需要各个项大小的规范界与胞秩界。


**开胞腔估计中的系数.** 

对 $T$ 中各位处固定的向量选择，取一个由非零的开链节块构成的有限集合。源的开拓胞参数化给每个块指定：末项 $t'$、其底群（幂幺双陪集参数化所用的子群）中的一个代表 $\sigma$，以及具指定固定子的整位置。它在每个无限位处要求 $|t'|_v^2>N^2$。当最初的 $\varrho$ 个项遍历有限项集时，该块等于由 $w(p,t')\sigma$ 所代表的各双陪集的截断振幅之和，其中 $w(p,t')$ 是该项列表的 Weyl 代表。类对、约化与 $\sigma$ 决定该块，因为 $\sigma$ 决定链节。因此可以在没有标号重数的情况下对平方求和。

记 $S_{\rm bl}$ 为块范数平方之和，$R_{k-1}>0$ 为填充在前一秩处的规范化常数。把各块按 $t'$ 分组后，Siegel 估计为


$$
R_{k-1}^2 S_{\rm bl}\le(1+b^{-6})C_{\rm S} Z.
$$

这里 $C_{\rm S}$ 是缩放后的 Siegel 常数，而 $Z$ 对不同的末项与头对求和，取阿基米德带限核之积的实部，乘以局部末项密度再除以上述中间群的质量比。固定 $t'$ 处的 Gram 恒等式给出此估计中的核。对实现向量固定子的中间群，所需的筛法界为


$$
Z\le\left(\prod_{j=0}^{\varrho}C_{{\rm Pois},j}\right)
 \left[
  \left(\prod_{v}\frac{1+b^{-10}}{\deg_v}\right)
  \frac{1+b^{-6}}{b^{6k|T|}}+
  b^{2403(\varrho+1)^9 f}C_{\rm dec}
 \right],
$$

其中 $C_{{\rm Pois},j}$ 为各阶段的 Poisson 常数，$\deg_v$ 为局部贝塞尔次数，$C_{\rm dec}$ 为填充的衰减常数。特别地，筛法只贡献一个因子 $1+b^{-6}$，它作用于整个固定子集 $T$，包括 $T=\varnothing$ 的平凡情形。在 §F.1 的测度与层次等同下，该处的标量计算把所展示的右端乘以 $(1+b^{-6})C_{\rm S}$ 后界定为 $R_{k-1}^2(1+b^{-4})b^{-6k|T|}I_*\nu^2$。除以 $R_{k-1}^2$，并对非负被加项的有限集合取上确界，即得 F6。F.6 节给出有理参数化。拟合的 Gram/Siegel 估计、其余局部变换估计以及测度的等同，都在 §F.7–F.8 中需要。[形式开胞腔界](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/MainTerm/EnergyEstimate.lean#L631) 的首项系数为 $1+b^{-4}$，当 $T=\varnothing$ 时。对 $T\ne\varnothing$，它带有附加因子 $b^{-6k|T|}$。首项系数对维数结论至关重要。例如，让平凡群作用在把 $d$ 维空间等距嵌入 $2d$ 维空间的嵌入上。每个平移的像相同。像投影的第二矩与其第一矩平方之比（迹按 $2d$ 规范化）等于 $(1/2)/(1/2)^2=2$。具有此常数的矩估计与平移只填满目标一半的情形相容。

### 10.6 扩散的算术假设


为清晰起见，以下各项在各自的证明给出之前都是当前重构的假设。所有填充陈述都针对与 $D$ 相联系的特定容许填充，连同其指定的局部测度、秩、层次与贝塞尔数据；它们并非对任意选取的截断的断言。附录 E 记录了哪些条款在所构造的尺度上已被推出。

- 容许填充的构造，包括拟合的贝塞尔系统、其有限维源坐标（非空指标集）、形式度以及上文所用的尺度不等式。特别地，酉源秩为 $k$，而涉及 $I_0,I_*$ 的比值是填充容许性的一部分，不是线性代数的推论。

- 在拟合层次处的周期到级数的等同、规范化的单位贝塞尔块，以及带有其酉坐标矩阵的有理贝塞尔项的块变量替换。这些给出 §10.4 中的等变性与迹计算。块积分的绝对收敛性由 F0 与 F4 经 §10.5 推出。

- 对任意 $\Omega$ 与正整数 $z$，若 $z\le\operatorname{meetNorm}(g)$ 在整个 $\Omega$ 上成立，则 $\mathcal E(\Omega)\le \nu^2(b^{2f}/z)^k I_*$。这是特定于源的近对格估计，不是一般的第二矩界。

- 按链节展开：若 $\mathcal E(\Omega)\le C\nu^2$，则剩余项的规范化截断矩至多为 $C+b^{-kf}I_0$。尚缺的证明是跨链节的近对大小求和（包括零判别式项），以及避开标量陪集的集合上的项分类。

- 当 $u(z)\le R$ 时，截断支集落在半径为 $\rho=b^{37h}R$ 的框架盒中；该支集上两个不同的有理框架相距至少 $(N\rho)^{-1}$，而固定框架与约化的项落在同一条幂幺轨道中，其截断权重之和至多为一，如 §10.5 所述。F.2 节在拟合模型中给出整坐标、分离性与轨道论证。在所构造的尺度上，该节还构造了约化截断，并对该处指定的层次与尺度证明其分拆恒等式。因此在拟合模型中 F4 成立。

- 对具体的约化幂幺特征的共轭平均界 (10.11)。关于同余子群 $K(M)$ 的局部质量命题为


$$
\int_K\left|\int_K\chi_M(yzy^{-1})\,dy\right|^2dz
 \le2\operatorname{vol}(K)^2\operatorname{vol}(K(M)).
$$

该函数在约化陪集上为常数；在这些互不相交的陪集上积分，随后消去其正体积，即证得 (10.11)。附录 B 由显式的深向量框架界与壳界推出这一积分界。该处陈述的本原局部框架估计仍是输入。

- 对任一固定子 $K_T$ 中的开约化，$\mathcal E(K_T\cap\mathrm{open})\le (1+b^{-4})b^{-6k|T|}I_*\nu^2$。第 10.5 节把这个精确的主项估计归结为所展示的 Siegel 输入与筛法输入。因子 $1+b^{-4}$ 不能换成一个未指定的常数，因为随后的维数论证依赖近乎最优的第二矩。

- 使用 §C 中关于两个内形式的迹输入（取恒等算子），以及拟合贝塞尔形式度与紧 Weyl 次数相等这一点。它们进入 $d_T$ 的界。引理 F.3 提供 §10.4 的坏型权重中的有限特征规范化。


### 10.7 选取一个带指标的族


由定理 9.1，$\mathcal S\subset\mathcal I$ 张成 $S$。固定上面得到的平移集 $t$。线性性给出


$$
F_t=\sum_{g\in t}P_g(S)
 =\operatorname{span}_{\mathbb C}\bigcup_{g\in t}P_g(\mathcal S).
$$

逐个从该并集中选取不属于已选元素张成空间的元素，直到它们的张成等于 $F_t$。其有限维数保证该过程终止。对所得的每个基向量保留一个原像与一个平移：


$$
y_i=P_{g_i}\phi_i,\quad g_i\in t,\quad \phi_i\in\mathcal S,\quad
 1\le i\le n,\qquad (1-4/b^2)d_T\le n=\dim F_t\le d_T . \tag{10.14}
$$

由于 $1-4/b^2\ge 1/2$ 且 $d_T>0$，这给出 $n>0$ 与 $d_T\le2n$。每个选定的原像属于整格，并对每个平移与共轭满足短性界。因此同一组见证对族 $y$ 满足定理 9.1 的两个条款。


## 11 行列式下界估计


设 $W$ 为 §8 中引入的 $Y_0$ 上的好子空间。$Y_0$ 处的阿基米德因子是所指定的离散序列型。用于度量提升向量的代数 Weyl 值模型位于定空间 $Y_m$ 上。我们沿用公共的 $H,U,V,L$，并记


$$
B_0=U/(mk),\qquad
 A_0=\sum_{\tau\in\Phi}
   \bigl(j(\kappa_\tau)-
          S(\kappa_\tau,\tau)\bigr),\qquad H=mk A_0.
$$


其中 $j$ 与 $S$ 如 (8.1) 所示，$k=r+1-m$，且单次提升中的秩差为 $\delta=5r$。有序族的提升总取整条提升链 $\Theta_\eta$。对 $m$ 重扭曲 $\eta$，令 $N_\eta=\prod_{w\in Q(\eta)}q_w$，故 $N_1=1$。在素数 $\ell$ 处，允许的扭曲满足 $(\ell,N_\eta)=1$。下文中的定理 C 用到 §11.8 中的构造假设。


**局部与阿基米德结构.** 使用 §8 中的等同、整模、坐标向量 $v_1(w)$（它是 $\Theta_1w$ 的坐标向量），以及有理度量 $G_{\rm cl}$。记 $\bar\iota=\iota\circ\mathrm{conj}$。所选层次使最终类代表元的稳定化子成为平凡群。事实上，若某个有理酉元素 $u$ 属于层次的某个共轭，则其特征多项式的系数为整数（把它共轭到整阿黛尔矩阵中）。对秩 $h$，代数整数 $h-\operatorname{tr}u$ 仅在 $u=1$ 时为零：在复位处，定酉矩阵可对角化且特征值落在单位圆上，而它们的和只有全为 1 时才能等于 $h$。在所有嵌入下其模至多为 $2h$。该代数整数被 $p_0$ 上方的每个选定位整除，因为共轭后的矩阵在那些位处约化为单位矩阵。容许同余 $p_0\equiv1$（模分圆导子）使 $p_0$ 在 $E$ 中完全分裂：其 Frobenius 固定生成环境分圆域的单位根。这 $2f$ 个素数成共轭对出现。由于 $\pi_M\overline{\pi_M}=p_0p_1$ 且 $p_1\ne p_0$，每一对中恰有一个素数整除 $\pi_M$，重数为 1。于是有 $f$ 个范数为 $p_0$ 的选定素数。若迹差非零，其绝对范数至少为 $p_0^f$，但至多为 $(2h)^{2f}$。秩界 $h\le2n_m$（其中 $n_m=k+m(5r+1)$）与层次界 $p_0>(8n_m)^2$ 使这不可能。提升内积是 Weyl 配对的有限类和。下面给出该和中单项的局部计算。设 $F$ 为 Weyl 模到其列张量中的整嵌入，具有标准正交填充基。$F$ 的一行是相应填充的余子式乘积在标准杨表基下的展开。标准填充给出线性无关的列。Cauchy–Binet 给出 $F S(a)=M(a)F$，其中 $S$ 是 Schur 作用，$M$ 是外幂矩阵的张量。于是正定整格拉姆矩阵 $G_W=F^tF$ 满足 $G_WS(a)=S(a^t)^tG_W$，因为 $M(a^t)=M(a)^t$。实际权重中的每个行列式特征在 $a^t$ 与 $a$ 上取值相同，故该关系对整个权重作用 $\pi$ 成立。


在一个代表元 $g$ 处，令 $a$ 为其关于 $\iota$ 的矩阵组。由酉性，$g^{-1}$ 关于 $\bar\iota$ 的分量是 $a^t$。对在相反等同下为整的向量，由规范定义，$x=\pi(a^t)\bar\iota(u(g))$ 与 $y=\pi(a^{-1})\iota(v(g))$ 具有整坐标。它们的配对 $x^tG_W y$ 由转置关系等于 $\bar\iota(u(g))^tG_W\iota(v(g))$。它是整数。类权重均为 1，故求和得到


$$
u\in\mathcal L_{\eta,\bar\iota},\ v\in\mathcal L_{\eta,\iota}
 \quad\Longrightarrow\quad
 |\langle u,v\rangle|_\iota\le1. \tag{11.1}
$$


平凡扭曲处的同一类和具有度量 $G_{\rm cl}=I_{\rm classes}\otimes G_W$，它给出 (8.3) 中的共轭范数平方。我们在每个等同处使用 (8.2) 中的单个矩阵。对 $\Theta_\eta$ 的单射性，把输入 K 的锐数据单射性断言应用于下三角中的基本箭头。代数到 Petersson 范数转换中的正层次指标与 Weyl 维数蕴含：零代数提升的加权链为零。其权重是非零有限群阶，故逆转单射箭头得到 $W$ 中的零。


### 11.1 带号高度演算


对一族复标量 $u=(u_\iota)$，称 $\operatorname{ht}(u)\le C$，若存在乘子 $q\ne0$、实数 $\alpha$ 与数 $h_\ell\ge0$ 使得


$$
|\sigma q|\le e^\alpha,\qquad |qu_\iota|_\iota\le
 \ell^{h_\ell},\qquad
 \alpha+\sum_{\ell\in F}h_\ell\log\ell\le C. \tag{11.2}
$$


所有自同构、等同与有限素数集都包含在内。这是一个谓词，而非通常的非负高度函数。特别地，$\alpha$ 与 $C$ 可以为负。对乘积而言，把乘子相乘、并把两类指数相加。这证明了上界的可加性，其中允许非负整数次幂。当扭曲被允许时，乘以一族有理指数的幂 $N_{\eta_\iota}^{s_\iota}$ 不改变任何有限界：正实根是 $\iota$-adic 单位，因为某个整数幂是与 $\ell$ 互素的整数 $N_{\eta_\iota}$ 的幂。


若 $\operatorname{ht}(1)\le C$，则 $C\ge0$。事实上乘子 $q$ 是代数的：若它是超越的，则域同构 $\mathbb C\simeq\overline{\mathbb Q}_2$ 可以把它送到具有任意大 $2$-adic 范数的超越元，这与一致界矛盾。为看出延拓断言，两个域都是代数闭域，基数为连续统，且在 $\mathbb Q$ 上的超越次数为连续统；用超越基与代数闭包延拓有理函数域的同构。$\mathbb Q$ 上代数的元素集是可数的，而任何非空的 $2$-adic 球都含不可数多个元素（已包含在 $\mathbb Q_2$ 中某个球的平移内）。于是所要求的超越元存在。令 $K=\mathbb Q(q)$、$d_K=[K:\mathbb Q]$，以及 $R=N_{K/\mathbb Q}(q)\ne0$。$K$ 在有限位或无限位处的所有嵌入都延拓为等同或自同构。因此


$$
\log|R|\le d_K\alpha,\qquad
 \log|R|_\ell\le d_K h_\ell\log\ell.
$$


通常的有理乘积公式，对支撑 $R$ 的分子与分母的有限素数集求和，给出 $0\le d_K C$。特别地，若非零常数 $z$ 满足 $\operatorname{ht}(z)\le C$ 且 $|\sigma z|\le e^{C'}$ 对每个 $\sigma$ 成立，则用乘子 $z$ 把 $z^{-1}$ 的高度界为 $C'$，再相乘得到


$$
0\le C+C'. \tag{11.3}
$$


### 11.2 有限位扭曲的正则族


对每个局部等同，我们需要单个 $m$ 重扭曲 $\eta_\iota$，它对所有 $m$ 个单次提升同时为好，而不是对 $y$ 的每个成员各取一个扭曲、或对每个 $j$ 各取一个。$\eta_\iota$ 与 $\eta_{\bar\iota}$ 之间不要求有任何关系。临界对 $p=(\nu,z)$ 是一个酉特征连同其负的阿基米德权重与驯部分，以及一个整数 $z$，它位于由 $D$ 指定的临界范围内；记


$$
R_p(\vartheta,s)=
 \frac{|L^{S}(z,(\nu\vartheta^s)^{-1})|}
 {|L^{S}(z,\nu^{-1})|},\qquad s=\pm1,
$$


其中分母的 $S$ 由选定位及其共轭组成，分子还包含 $Q(\vartheta)$ 及其共轭。省略因子的变化已计入下面的显式模幂中。当 $s=1$ 时省略 $s$。正比值被看作复标量，因此其共轭不必具有相同大小。分歧对的驯部分恰在选定位处非平凡。令 $J_j(\eta)=\eta^j$，并仅用上标 $j$ 表示扭曲的幂。


所需的正则性如下：


- $(N_{\eta_\iota},\ell)=1$；


- 对每个分歧 $p$、每个 $j$ 与符号 $s$，$\operatorname{ht}(R_p(\eta_\iota^j,s)^{-1})\le x_1$；

- 对每个 $j$，存在非负的对数局部预算 $\beta_{j,\ell}$，满足 $\sum_{\ell\in F}\beta_{j,\ell}\le B_0$。记 $E_{j,\vartheta}$ 为单次提升在 $W_j$ 上的好形式上的像，$P_{j,\vartheta}$ 为其正交投影。存在算子 $\Lambda_\iota$，它作用在 $E_{j,\eta_\iota^j}$ 上，满足 $|\det\Lambda_\iota|_\iota\ge \exp(-d_T r\beta_{j,\ell})$，使得 $\Lambda_\iota P_{j,\eta_\iota^j}$ 把与虚假提升正交的整形式送到该处的整形式。此外，对每个主临界对 $p$（属于提升 $j$），若 $\Xi,\Xi'$ 是其特征提升 $\phi_\iota$ 的检验形式（对每个到 $\mathbb C_\ell$ 的嵌入为整，且在伴随的核中与虚假提升正交），则


$$
|\langle P_{\phi_\iota}\Xi,P_{\phi_\iota}\Xi'\rangle|_\iota
       \le e^{\beta_{j,\ell}}.
$$


这里 $P_\phi$ 是到 $\mathbb C\phi$ 上的投影。


下面把正则性归约到局部算术输入。在固定的 $\ell,\iota$ 处，$W_m$ 上的好 Hecke 特征系构成有限集：它们两两交换的正规 Hecke 算子同时对角化一个有限维空间。对每个 $j$ 与每个这样的系，取其伽罗瓦表示的秩 $r$ 主成分；对每个主临界对，取平凡系的秩一成分。把这两个有限集合合并。对这些集合与分歧对的联立扭曲定理产生 $\eta$，其前 $m$ 个幂具有远离 $\ell$ 的辅助模数、短的整除塞尔默群，以及至多 $\ell^{u_\ell}$ 的反比范数，其中 $G_0$ 是 $\mathrm{GL}_{rt}(k_w)$ 在 $p_0,p_1$ 上方选定位处的阶的乘积，$t=5r$，并且


$$
u_\ell=(4f+3)r v_\ell(G_0)+2^{-\ell}.
$$


在源侧，构造从一个远离 $\ell$ 的选定位出发，使用其驯惯性生成元，在主成分中构造格、并为分歧比构造 Stickelberger 系，同时对全部幂应用联立反分圆扭曲定理，误差为 $2^{-\ell}$。把所得的化身（avatar）与一个自守驯特征等同起来，对每个幂给出相同的模数：该化身在每个辅助位处对每个幂都非平凡。附录 D 用对全部幂都相同的单个单位根组，从联立多项式数据过渡到单个扭曲。该数据的塞尔默与 Stickelberger 构造仍留在 R 中。


在提升生成元张成空间上的一阶同余分母论证把这些塞尔默长度同时用于秩 $r$ 空间与秩一直线。更详细地说，从提升生成元中选取基 $v_i$。一阶同余计算对每个生成元给出一个算子 $G_i$，它在该基下对角，其第 $i$ 个对角元的赋值至多为提升赋值界。每个 $G_i$ 经投影后保持与虚假提升正交的形式上的整模。由于 $\overline{\mathbb Q}_\ell$ 的剩余域无限，整标量系数的组合可以在每个对角位置避免抵消：把每行的元素按其中一个模最大的元素规范化，并避开由其约化定义的有限多个真线性超平面。所得对角算子的每个元素赋值至多为所述界，且由线性性保持整性。乘以 $G_0$ 消去配对的所有稳定化子分母。取特征值之积得到行列式界 $\ell^{-\dim(E)r\,\mathrm{clearingBound}(D,\ell)}$（对直线为秩一情形）。因此在秩一情形下，分母界与配对界控制直线投影本身，而局部预算中的类数因子计入检验形式的规范化。附录 D.3 表明，秩一中心平均恰好把配对改变类因子 $N_0$。逐生成元算子的存在性仍留在 R 中。于是可取


$$
\beta_{j,\ell}=\bigl(\mathrm{clearingBound}(D,\ell)
                     +v_\ell(N_0)\bigr)\log\ell ,
$$


其中 $N_0$ 是所选层次处 $U(1)$ 类的个数。这个选择实际上与 $j$ 无关。


由于 $\sum_{\ell\in F}v_\ell(G_0)\log\ell \le\log G_0$ 且 $\sum_{n\ge2}2^{-n}\log n\le\sum_{n\ge2}n2^{-n}<2$，


$$
\sum_{\ell\in F}u_\ell\log\ell
 \le (4f+3)r\log G_0+2\le x^{999}\le x_1 .
$$


消去界是局部缺陷 $(1+2\delta)u_\ell$、分母误差与 $v_\ell(G_0)$ 之和。应用附录 D 中的缺陷包络与数值估计给出


$$
\begin{align}
\sum_{\ell\in F}\beta_{j,\ell}
 &\le 4\cdot10^6e^{180} f(m/k)bL
 +(1+2\delta)x^{999}+x^{4000}+\log G_0+x^{30} \\ &\le B_0.
\end{align}
$$


分母误差是固定的奇类数界与 $G_0$ 的素赋值的线性组合；源侧把它的和界为 $x^{4000}$，把 $N_0$ 项界为 $x^{30}$。对每个等同选取一个这样的扭曲。取乘子 $1$，局部反比范数由 (11.2) 蕴含第 2 项。此归约中其余局部算术假设在 §11.8 的 R 下指定。


### 11.3 单次提升中的高度增益


固定 $j\in[1,m]$。令 $T_\vartheta$ 表示阶段 $j$ 的 theta 提升，扭曲为 $\vartheta$，限制在秩 $r$ 的厄米特空间 $W_j$ 的好形式上，其符号为 $(k+j-1,m-j)$。由附录 C 中迹比较的恒等算子情形，所有这些源都具有维数 $d_T$。定义 $Z_j(\eta)=\det(T_{\eta^j}^*T_{\eta^j})$。比较算子为


$$
U_\vartheta=G_0 h_j^2 g_\vartheta g_\vartheta^* ,
$$


其中 $g_\vartheta$ 是从较小定空间 $V^\circ$ 上的形式组出发的胶合映射，$h_j$ 是其负 Weyl 形的钩数。令 $A_{\rm gl}=fmbL^2$。输入 G 给出带形式组 $\zeta$ 的跷跷板配对，它等于对核选择 $i$ 求和：固定的非零 $c_i$ 乘以 $y(g)\,F_i(g)\,\theta^\circ(g,\zeta_i)$ 的积分，其中 $F_i$ 是载体因子，$\theta^\circ$ 是互补块核。该公式在乘以 $c'_\vartheta$ 后与扭曲无关。用支撑在单个块中的形式组检验表明，被所得映射消灭的向量与每个这样的乘积配对为零。乘积张成性输入恰恰说明：这样的好向量必为零。特别地，映射 $c_\vartheta' g_\vartheta^*T_\vartheta=\Pi_j$ 与 $\vartheta$ 无关，其中 $\Pi_j$ 单射，且扭曲与未扭曲的 Hecke 值之积的商 $\rho_\vartheta$ 满足 $\rho_\vartheta=|c_1'|^2/|c_\vartheta'|^2\ne0$。因此，对源内积，


$$
T_\vartheta^*U_\vartheta T_\vartheta
 =\rho_\vartheta U^\circ,
 \qquad U^\circ=G_0h_j^2|c_1'|^{-2}\Pi_j^*\Pi_j>0.
$$


记 $C_\vartheta$ 为压缩 $P_{j,\vartheta}U_\vartheta|_{E_{j,\vartheta}}$，并记 $F_\vartheta=\det C_\vartheta$，则有


$$
Z_j(\eta) F_{\eta^j}=\det(U^\circ)\rho_{\eta^j}^{d_T}.
$$


事实上，相对于像的标准正交基，$T^*UT=T^*C T$，故行列式相乘，且 $\det T^*T=|\det T|^2$。由 $U^\circ$ 的正性与单射性，所有因子非零。除以未扭曲的恒等式给出


$$
\frac{Z_j(1)}{Z_j(\eta)}
 =\frac{F_{\eta^j}}{F_1}\rho_{\eta^j}^{-d_T}. \tag{11.4}
$$


**整性比较与共轭范数.** 在形式组空间中取整的紧框架 $(f_a)$，位于类代表元的、在 $\ell$ 上方为整的有理平移处。其框架算子是 $h_j^2 I$；平移后的 Weyl 格中共轭坐标是整数。胶合整性假设把这个框架送到在 $\iota$ 与 $\bar\iota$ 两处、在模数之外均为整的形式。框架恒等式给出


$$
U_\vartheta v=\sum_a G_0
       \langle g_\vartheta f_a,v\rangle\,g_\vartheta f_a .
$$


因子 $G_0$ 消去类稳定化子的阶，故由与 (11.1) 相同的局部 Weyl 配对，对整的 $v$ 系数为整。输出是整的。胶合周期恒等式还蕴含 $U_\vartheta$ 把提升送到与虚假提升正交的形式。

为构造该框架，令 $h=h_j$，并使用刚才为负形描述的填充矩阵 $F$。记 $G_W=F^tF$。设 $B_{ij}=b_i(\partial)b_j(0)$ 为标准余子式多项式的整 Fock 配对。其规范化给出 $G_WB=h I$。事实上，代入 $a$ 与系数微分在 $a$ 的转置下互为伴随，故 $B^tG_W$ 在每个位处与 Schur 表示交换。其不可约最高权模的张量对一般线性群的乘积不可约。因此 Schur 引理使该算子为标量。在最高多项式处求值，它与自身的微分配对为 $h$，其在标准旗上的核值为 $1$，这就确定了该标量。最后的规范化就是 Fock 模型中钩数的定义。对张量基向量 $e_T$，取 $a_T=BF^te_T$。则 $a_T$ 是整的，且 $G_Wa_T=hF^te_T$。于是 $Fa_T=h\,\operatorname{pr}_{\operatorname{im}F}e_T$。标准正交基的投影是像的 Parseval 框架。乘以 $h$ 给出框架常数 $h^2$ 与 $\|a_T\|^2\le h^2$。


若 $a_T$ 是框架向量，而 $u$ 是表示 $\pi(u)$ 的有理酉平移，则把 $a_T$ 换成 $\overline{\pi(u)^{-1}\overline{a_T}}$。这是框架的酉变换：框架算子仍为 $h_j^2 I$。把共轭坐标移回即得原来的整向量。酉表示的格拉姆恒等式在 CM 域上关于坐标及其共轭是有理的，并在每个阿基米德嵌入下保持成立。由于原向量是整的，移动后的共轭范数保持界 $h_j^2$。把每个这样的向量独立地放在有限形式组空间的各块中、其余块取零；逐块求和框架恒等式即得形式组的紧框架。


在平凡扭曲处，使用未平移代表元处的紧框架。其共轭形式组范数平方至多为 $h_j^2$。令 $B$ 为形式组坐标块之集，$I$ 为框架指标；胶合与计数估计为


$$
\|g_1 v\|_\sigma^2\le e^{2A_{\rm gl}}\|v\|_{\sigma,\mathrm{tuple}}^2,\qquad
 |B|(|I|G_0 h_j^2)^2\le e^{2A_{\rm gl}}.
$$


对基数估计，令 $N=|B|$，并令 $C_f$ 为负形的列填充数。框架有 $|I|=NC_f$。输入 G 的类与钩估计给出 $(NG_0)^2\le e^{A_{\rm gl}}$、$C_f,h_j\le e^{x^{999}}$。由于 $N\le e^{A_{\rm gl}/2}$ 且 $6x^{999}\le A_{\rm gl}/2$，


$$
N(NC_fG_0h_j^2)^2\le
    \exp(A_{\rm gl}/2+A_{\rm gl}+6x^{999})\le e^{2A_{\rm gl}}.
$$


对 $S=e^{2A_{\rm gl}}\|v\|_\sigma^2$，由 Cauchy–Schwarz，第 $a$ 个框架成员的共轭系数至多为 $G_0h_j\sqrt S$。（一般自同构把共轭变为其共轭自同构；框架界对两者都成立。）由三角不等式，所得形式组的每一块的范数至多为 $|I|G_0 h_j^2\sqrt S$。对 $B$ 求和平方并再胶合一次，即把 $\|U_1 v\|_\sigma^2$ 界为 $e^{6A_{\rm gl}}\|v\|_\sigma^2$。提升上的投影作用于与虚假提升正交的向量时，对每个共轭范数是压缩的；这用到中心幂等元与 Hecke 多项式核的代数刻画，而非 $\sigma$ 的连续性。于是，若 $v\ne0$ 是 $C_1$ 的特征向量、特征值为 $\lambda$，则 $|\sigma\lambda|^2\|v\|_\sigma^2\le e^{6A_{\rm gl}}\|v\|_\sigma^2$。行列式是特征多项式的根按重数之积，故有


$$
|\sigma F_1|\le e^{3d_T A_{\rm gl}}.
$$


在局部等同处取 $\vartheta=\eta_\iota^j$ 与来自正则性的消去算子。则 $\Lambda_\iota C_\vartheta$ 保持其像的整模。特征向量可以缩放进入该模，且至少有一个搬运坐标的范数为 1：取代表元处（在 $\ell$ 上方为整）的有限多个类值，取局部 Weyl 模型中坐标范数的最大值，并乘以某个达到该最大值的坐标的倒数。因此每个特征值都是整的。由特征值之积与 $\det\Lambda_\iota$ 的界，


$$
|F_{\eta_\iota^j}|_\iota\le e^{d_T r\beta_{j,\ell}}.
$$


在 (11.2) 中取乘子 $F_1$、阿基米德预算 $3d_T A_{\rm gl}$、有限预算 $d_T r\beta_{j,\ell}/\log\ell$。这证明


$$
\operatorname{ht}(F_{\eta_\iota^j}/F_1)
 \le d_T(3A_{\rm gl}+rB_0). \tag{11.5}
$$


**主秩一比值.** $-A_0$ 增益来自秩一计算中下面两个不同的方面。令 $J_0=\sum_\tau j(\kappa_\tau)$、$S_{\Sigma}=\sum_\tau S(\kappa_\tau,\tau)$，故 $A_0=J_0-S_{\Sigma}$。对主对 $p$（属于提升 $j$），令 $\phi_\vartheta$ 为其到 $U(2z)$ 的规范化秩一提升，$\phi_1$ 为未扭曲提升。


为界正常数 $\|\phi_1\|^2$，把它与同秩、空行的平坦对 $q$ 的提升相比较。平凡扭曲处平坦值的整代数部分 $I_q$ 处处为整，且等于 $G_0\mathrm{denomBound}(q)^2\|\phi_{q,1}\|^2$。对固定基域的自同构，单次提升范数公式给出


$$
\log|\sigma\|\phi_{p,1}\|^2|
 =C_\sigma+\epsilon_{p,\sigma}
    +\sum_\tau j(l_\tau),\qquad
 l_\tau=p.\mathrm{negWeight}(\tau)-z\ge\kappa_\tau .
$$


这里该常数对两个对是公共的，$\epsilon_{p,\sigma}\ge-4f$ 且 $\epsilon_{q,\sigma}\le4f$，空行 $l_\tau=0$。共轭的相同模由固定基域的自同构实现。于是对乘子 $I_q/\|\phi_1\|^2$，公共常数抵消，有限预算为零，阿基米德预算至多为 $x^{33}+8f-J_0\le B_0-J_0$。因此


$$
\operatorname{ht}(\|\phi_1\|^2)\le B_0-J_0 . \tag{11.6}
$$


这里用到 $j$ 在所论范围上的单调性，并把固定的类因子与分母因子界为 $e^{x^{33}}$。这些与公共常数范数公式是输入 F 中的数值假设。


对有限侧，令 $s_\ell$ 为 $\ell$ 处局部增益在 $\tau\in\Phi$ 上的和，其计算见下。关键的锐性估计是：存在公共非零标量 $c_0$，满足 $|\sigma c_0|\le e^{B_0}$，且对每个允许的扭曲与等同，存在检验形式 $\Xi$ 满足


$$
|\langle\Xi,\phi_\vartheta\rangle|_\iota
 \ge |c_0 R_{q_2}(\vartheta)|_\iota \ell^{-s_\ell},
 \qquad 2\sum_{\ell\in F}s_\ell\log\ell\le S_{\Sigma} . \tag{11.7}
$$


素数和不等式只是按素数幂重新分组。事实上，令


$$
g_\tau(v)=(1-\chi_K(v))
       (\kappa_\tau/v-\kappa_{-v\tau})_+ .
$$


记号 $-v\tau$ 在 $-v$ 的类与分圆导子互素时使用该类所在的位，否则使用恒等位。权重至少为 $a/x_1$，故 $g_\tau(v)$ 在 $v\ge x_1$ 时为零；所有项非负。为得到局部公式，把每个正指数 $e$ 的系数与局部增益的定义和相比较。在分裂素数处 $1-\chi_K(\ell)^e=0$。在惰性素数处，该系数为 $2$（当 $e$ 为奇数），对偶数 $e$ 为零，且局部素元权重为 $1$。在分歧素数处，该系数为 $1$（对每个 $e$），且局部素元权重为 $1/2$。于是 $2s_\ell=\sum_\tau\sum_{e\ge1}g_\tau(\ell^e)$。由于 $\Lambda(\ell^e)=\log\ell$ 且 von Mangoldt 函数在非素数幂处为零，把该等式对素数求和恰好给出 $S_{\Sigma}$，而限制到有限集只会使其减小。因此素数和的重组不消耗误差。


这里 $q_2$ 是秩四的空行分歧对，带有固定的选定层次驯特征。为说明更锐的 Taylor 输入的来源：秩 $2z$ 指标分裂为大小 $12,4,4,2z-20$ 的块。第一块在有限指示数据处给出权重 $l_\tau\in[\kappa_\tau,\kappa_\tau+x^{42}]$ 的 Taylor 系数；下一块承载 $q_2$，最后两块承载空行，其驯特征之积为类平均所选的特征。锐 Taylor 系数被 $T=M^{12f}c_{\rm vac}\prod_\tau \mathrm{lossProduct}(l_\tau)^2$ 缩放，且 $|\sigma T|\le e^{fmb/k}$。缩放前其局部赋值上界（相对于整真空）为 $s_\ell+2\sum_\tau v_\ell(\mathrm{lossProduct}(l_\tau)) -\sum_\tau v_\ell(l_\tau!)$。乘以阶乘并除以 $T$ 消去两个损失项，剩下 $s_\ell$。缩放后的系数为 $C s(1)$，其中 $s$ 是 $U(1)$ 上的单变量核。

附录 A.3 把关于所有系数的赋值下界与由单个系数提供的赋值上界区分开来。这里需要的是后一方向。


类平均可以显式化。秩一的定类空间是有限阿黛尔点群模有理点与所选层次的有限阿贝尔商 $C$。没有稳定化子。把选定的代表元按恒等类代表元的逆平移，使该代表元变为 $1$。把范一阿黛尔的有限分量送到其秩一矩阵的映射，把有理点送到有理子群，把在选定位处约化为 $1$ 的整伊代尔送到层次中。因此沿该映射拉回 $C$ 的特征，得到权零的驯特征，其导子只可能在选定位处。在有限秩一群元素处其值为原特征，因为该映射与秩一阿黛尔行列式复合为恒等。对特征 $\chi$，作规范化平均 $A_\chi=|C|^{-1}\sum_{g\in C} \chi(g)s(g_{\rm rep})$。特征正交性给出 $\sum_\chi A_\chi=s(1)$；故超度量不等式给出一个特征使 $|A_\chi|_\iota\ge|s(1)|_\iota$。称此平均为 $A_s$。对其余块，令 $W_\psi$ 为两个平坦整代数部分之积，其驯特征之积为所选特征。所有这些乘积的几何平均 $I$ 可以取得与所选特征无关，因为每个分解都遍历整个有限特征群。由乘性，某个分解满足 $|W_\psi|_\iota\ge|I|_\iota$。由相应的平坦界，$I$ 的所有共轭范数至多为 $e^{2x^{34}}$。核配对恒等式为


$$
T I_{q_2} W_\psi(C A_s)
    = N_0^2\langle\Xi,\phi_\vartheta\rangle/R_{q_2}(\vartheta).
$$


取范数，并利用 $|N_0|_\iota\le1$，即证明 (11.7)，其中 $c_0=T I_{q_2} I$；其阿基米德界为 $e^{fmb/k+3x^{34}}\le e^{B_0}$。Taylor 锐性界、具有所示恒等式的块检验形式的存在性，以及平坦整代数估计，是这一论证的实质输入（下文输入 F）。


这里确切的外部结果是[锐检验形式定理](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/OneLift/HeckeValues/TwistedValueHeights.lean#L700)。对固定的主对与秩四伴对，它在该素数、该等同与允许的扭曲之前选取一个非零 $c_0$。在其证明中，次数由负权重与固定位移规定。[达到定理](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/Sharpness/BoundAttained.lean#L381) 提供系数数据；几何平均 $I$（用于 $c_0$）也在局部特殊化之前固定。产生 $W_\psi$ 的指示、平均特征与分解可以依赖于该特殊化。[整核配对定理](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/OneLift/HeckeValues/TwistedValueHeights.lean#L571) 把这些选择实现到所需的检验形式上。这样的选择次序允许在两个等同处使用同一个 $c_0$ 与扭曲。


现在取 $\vartheta=\eta_\iota^j$、$\phi=\phi_\vartheta$、$\rho=R_{q_2}(\vartheta)$，并选取另一个检验形式 $\Xi'$，它位于 $\bar\iota$ 处、对应*同一个* $\vartheta$。由于 $\rho$ 是实的，把两个不等式相乘得到


$$
|\langle\Xi,\phi\rangle\langle\phi,\Xi'\rangle|_\iota
 \ge |c_0\bar c_0\rho^2|_\iota\ell^{-2s_\ell}.
$$


把非零配对积记为 $I_\iota$。直接投影到直线上给出 $\langle P_\phi\Xi,P_\phi\Xi'\rangle=I_\iota/\|\phi\|^2$。由 Hecke 比的秩一范数公式，


$$
\begin{align}
R_p(\vartheta)^{-1}
 &=N_\eta^{2z-1}\frac{\|\phi_1\|^2}{\|\phi\|^2} \\ &=N_\eta^{2z-1}\|\phi_1\|^2
 \langle P_\phi\Xi,P_\phi\Xi'\rangle\rho^{-2}
 \frac{\rho^2}{I_\iota}. \tag{11.8}
\end{align}
$$


模幂之后的第一个因子由 (11.6) 花费 $B_0-J_0$；投影由正则性花费 $B_0$；分歧比花费 $2x_1$。对最后一个因子，取乘子 $c_0\bar c_0$、阿基米德预算 $2B_0$ 与有限预算 $2s_\ell$；等价地，局部范数界为 $\ell^{2s_\ell}$。它至多花费 $2B_0+S_{\Sigma}$。由于 $x_1\le B_0$ 且模幂不花费任何东西，


$$
\operatorname{ht}(R_p(\eta_\iota^j)^{-1})
 \le 6B_0-A_0 . \tag{11.9}
$$


**三个交换的计数与组合.** 比较算子的三个交换积是临界值平方与模幂的乘积。无符号交换特征贡献点 $1\le z\le7(m/2)+k/2$，两个带号平坦特征贡献点 $1\le z\le m$ 与 $1\le z\le m/2$。为主对估计保留点 $7(m/2)<z\le7(m/2)+k/2$。由于 $m$ 与 $k$ 为偶数，这样的点有 $k/2$ 个，另有 $7(m/2)+m+m/2=5m$ 个剩余分歧点。于是交换积之比为 $N_\eta^e(\prod_{a=1}^{k/2}R_{p_a}\prod_{b=1}^{5m} R_{q_b})^2$，其中第二个乘积取指定的符号。这是输入 G 的部分 $L$-值分解；取逆高度后，平方乘积使计数加倍，给出


$$
\operatorname{ht}(\rho_{\eta_\iota^j}^{-1})
 \le k(6B_0-A_0)+10mx_1.
$$


尺度不等式 $3A_{\rm gl}+rB_0+10mx_1+6kB_0\le kLB_0$ 以及 (11.4)、(11.5) 现在证明


$$
\operatorname{ht}\left(\frac{Z_j(1)}{Z_j(\eta_\iota)}\right)
 \le d_T\,k(LB_0-A_0)=d_T\left(\frac{V}{m}-kA_0\right). \tag{11.10}
$$


### 11.4 从单次提升到链

记 $Z(\eta)=\det(\Theta_\eta^*\Theta_\eta)>0$。不能简单地把各单次提升的范数相乘，因为它们的源不同；需要提升三角形范数恒等式与 Hecke 重数相等。在源侧，第 $j$ 个单次提升格拉姆算子是一个常数 $a_j\ne0$ 乘以公共局部扭曲因子 $c_Q$、再乘以其好空间上的 Rallis 算子 $\mathcal R_j(\eta)$。对未规范化的陪集和，记 $R$ 为矩阵系数为 $\sum_\gamma K_\eta(\gamma) \langle x,\gamma y\rangle$ 的算子；$K_\eta$ 是非分歧真空系数。对质量为 $M_{\rm blk}$ 的锐有限块数据，输入 K 所断言的 Petersson Rallis 公式（一般内积公式参见 [13]）给出同一个和乘以 $C_jM_{\rm blk}$，其中 $C_j$ 只依赖于阿基米德数据。后者在驯的权零扭曲线下不变。转换到代数形式要乘以层次的指标与 Weyl 维数。有限质量关系为 $[K_0:J]M_{\rm blk}=\operatorname{gramFactor}/M_Q$；其商是选定位因子乘以 $c_Q$。于是乘以 $R$ 的标量是 $a_j c_Q$，其中 $a_j$ 非零且与扭曲无关。附录 C 的配对级数论证用一个 Hecke 算子把两个 $R$ 分别在 $W_j$ 与 $Y_0$ 上实现出来，并等同它们的两个行列式。为具体起见，记 $w_n$ 为下三角第 $n$ 步中一般线性群的阶，$M_Q$ 为 $Y_1\times\mathrm{RowIndex}$ 矩阵在所选与扭曲模数的剩余环上的个数。第 $i$ 行中的第一箭头格拉姆公式是 $w_0^{-1}C_i M_Q^{-1}\mathcal R_{i+1}$，它被搬运到公共起始空间，其中 $C_i$ 与扭曲无关。这里格拉姆配对是半双线性的。加权三角计算按行长 $n=m-i$ 归纳进行。在零行中加权链是恒等。把第一步的伴随移过 $n-1$ 个后续步骤，会把其标量乘以这些方块中交换常数的乘积。它们的模（相差一个固定范数幂）为 $Q_{i+1,j}$，$i+1<j\le m$；在这个意义下伴随律只贡献模为 1 的标量因子。把配对的第一步上升与下降换为其第一箭头格拉姆公式，即插入 $C_i M_Q^{-1}\mathcal R_{i+1}$。权重由 $w_0w_1^{n-1}/w_{n-1}$ 望远镜式相消至 $w_0w_1^n/w_n$。更明确地说，加权行转移给出因子 $w_0 w_1 w_{n-1}/w_n$，而第一箭头配对贡献 $1/w_0$。于是在零行处，加权链 $u_\eta$ 具有格拉姆配对


$$
\langle u_\eta v,u_\eta v'\rangle
 =\kappa_\eta\frac{w_0w_1^m}{w_m M_Q^m}
    \langle v,\prod_{j=1}^m\mathcal R_j(\eta)v'\rangle,
$$


其中 $\kappa_\eta$ 的模恰含一个因子 $Q_{ij}$，对每个 $1\le i<j\le m$。该归纳用到方块交换与伴随恒等式；它们的算术推导是输入 K 的一部分，而不是任意 theta 提升的恒等式。


从加权 Petersson 模型到最终代数模型的转换，把这个格拉姆形式乘以 Weyl 维数 $h_Y$ 与最终层次的指标。精确的指标计算是


$$
\mathrm{ind}(J_\eta)=C_1 N_\eta^u
     \mathrm{gramFactor}(\eta)^m\frac{w_m}{w_0w_1^m}.
$$


整数 $u$ 与常数 $C_1$ 与 $\eta$ 无关：在选定位处所有群阶固定，而在扭曲位处，块上三角抛物子群的阶等于对角块的一般线性群阶之积乘以 $q_w^{\sum_{a<b}h_a h_b}$（对块大小 $h_a$）。这是通过独立选取每个上非对角矩阵块得到的。此外


$$
\frac{\mathrm{gramFactor}(\eta)}{M_Q}
 = \mathrm{chosenFactor}\,c_Q,\qquad
 c_Q=N_\eta^{r\delta}\prod_{w\in Q(\eta)}
                      \prod_{s=\delta+1}^{\delta+r}(1-q_w^{-s}).
$$


$1-q_w^{-s}$ 之积是秩 $r$ 矩阵在 $(r+\delta)\times r$ 矩阵中所占的比例：以 $q_w^{r+\delta}-q_w^i$ 种方式依次选取独立的列，其中 $0\le i<r$。抛物层次与这些因子的精确匹配是输入 K。把所显示的公式相乘会消去每个 $w_n$ 与 $M_Q^m$，剩下 $h_Y C_1 N_\eta^u \kappa_\eta\mathrm{chosenFactor}^m$ 作为乘以 $c_Q^m$ 的标量。所得的算子恒等式为


$$
\Theta_\eta^*\Theta_\eta
 =c_\eta c_Q^m\prod_{j=1}^m\mathcal R_j(\eta),\qquad
 |c_\eta|=C N_\eta^{e/2}\prod_{1\le i<j\le m}Q_{ij}(\eta),
$$


其中 $C>0,e\in\mathbb Z$ 与 $\eta$ 无关。这里 $Q_{ij}$ 是 $1\le s\le\delta$ 处、关于特征 $\nu_j/\nu_i$ 在扭曲 $\eta^{j-i}$ 下的临界比之积，其中 $\nu_j$ 表示阶段 $j$ 的未扭曲特征。该特征是相邻提升特征之间公共比的幂，并在选定位处分歧。局部三角形恒等式与解析 Rallis 公式通过 K 进入。迹转移用到附录 C 的独立假设。一旦它们成立，就在 $W$ 上取行列式：


$$
Z(\eta)=
 \left(c_\eta/\prod_j a_j\right)^{d_T}\prod_j Z_j(\eta).
$$


公共的 $c_Q^m$ 与所有 Rallis 行列式相消。由于格拉姆行列式为正，取绝对值，并除以平凡扭曲恒等式（所有 $Q_{ij}(1)=1$）：


$$
\frac{Z(1)}{Z(\eta)}=
 \left(N_\eta^{e/2}\prod_{i<j}Q_{ij}(\eta)\right)^{-d_T}
 \prod_{j=1}^{m}\frac{Z_j(1)}{Z_j(\eta)} . \tag{11.11}
$$


每个 $Q_{ij}$ 含 $\delta$ 个分歧比，且 $1\le j-i\le m$，故其逆高度至多花费 $m^2\delta x_1\le b$，然后才取 $d_T$ 次幂。对同样的 $m$ 个扭曲 $\eta_\iota^j$ 求和 (11.10)，并利用 $mkA_0=H$，给出


$$
\operatorname{ht}\left(\frac{Z(1)}{Z(\eta_\iota)}\right)
 \le d_T(b+V-H). \tag{11.12}
$$


### 11.5 短辅助完成


我们需要 $W$ 中的一个辅助张成集，它与 $y$ 无关。该构造产生一个标量 $\gamma(\eta)\ne0$，$\gamma(1)=1$，满足


$$
|\gamma(\eta)|=N_\eta^{e'/2}
       \prod_{i,j=0}^{m-1}T_{ij}(\eta), \tag{11.13}
$$


其中 $e'\in\mathbb Z$ 固定，$T_{ij}(\eta)$ 是 $\delta$ 个比值之积，这些比值关于特征 $\nu_{i+1}\nu_{j+1}$、位于 $\eta^{j+1}$ 处。其驯特征在选定位处非平凡，故每个都是分歧比之积。这些幂现在用 $j+1$，而不是 $j-i$。张成向量 $z$ 满足


$$
\gamma(\eta)\Theta_\eta z\in\mathcal L_{\eta,\iota}
 \ ((N_\eta,\ell)=1),\qquad
 \|\Theta_1z\|_\sigma^2\le\exp(2x_1^2b^2). \tag{11.14}
$$


下面把辅助构造归约到其路径周期恒等式。对最终的网格层空间，用微分中的导子整数应用 §9.1 的短基估计。网格的主层次包含于所选层次，其秩 $h_0$ 至多为 $2n_m$，由上面的论证给出平凡稳定化子。权至多有 $b r^4$ 个盒子。以 $D_0$ 为导子整数，数值特殊化为 $6(h_0 f+b r^4)\log(6D_0(fh_0)^2)\le x^{99}b^2$。经过最后网格顶点处的代数实现搬运后，张成形式的所有共轭值的 Weyl 范数平方至多为 $e^{x^{99}b^2}$。存在固定的满射 $R$，它从该空间映到 $Y_0$ 上的主形式。链末端处对偶 Weyl 向量 $v$ 的配对具有表达式


$$
v^t M_{\rm dual}
    \frac{c_\eta}{c_1}\Theta_\eta R\varphi(g)
    =\beta\,\mathcal P_\eta(\varphi,g,v).
$$


这里该恒等式中的 $\Theta$ 表示所有主形式上的链，$\mathcal P_\eta$ 是末路径周期（其中一个因子是 Weyl 值 delta 形式），而 $|c_\eta/c_1|$ 是 (11.13) 的右端。路径数据通过把第一条路径经过全部 $m^2$ 个转折得到；其标量模相乘。固定的对偶钩数 $h>0$ 控制从配对中的恢复。存在单个整数 $N\ne0$，其大小至多为 $e^{x^{99}b^2}$，它消去整输入上所有允许扭曲的周期分母。平凡扭曲处的周期界为


$$
|\sigma\mathcal P_1(\varphi,g,v)|
 \le e^{x^{200}b^2}\|\sigma v\|_{\rm Weyl}
                  \sqrt{B}
$$

当 $\varphi$ 的每个共轭值的范数平方至多为 $B$ 时。这些是 §11.8 中 Aux 的路径周期与对偶模型输入。把所有输入按固定的 $s\ne0$ 重新缩放：若 $\beta\ne0$，取 $s=hN/\beta$，否则取 $s=1$。缩放后的配对为 $hN\mathcal P_\eta$ 或零。输入 Aux 中的规范化对偶模型具有以下两条性质。整对偶配对矩阵 $M_{\rm dual}$ 在规范化对偶模型中容许一个整矩阵 $C$，满足 $CM_{\rm dual}=hI$。把该配对与第 $i$ 行（属于 $C$）作检验，给出 $h\zeta_i\in h\mathcal O_\iota$，其中 $\zeta$ 为提升值。由于 $h\ne0$，每个坐标都是整的，即使在整除 $h$ 的素数处也是如此。在无穷处，对偶模型把 $v\mapsto v^tM_{\rm dual}\sigma\zeta$ 表示为向量 $w$，且 $\|w\|=\|\sigma\zeta\|$。在共轭之前于 $v=\sigma^{-1}w$ 处求该界。所得不等式为 $\|w\|^2\le hN e^{x^{200}b^2}\sqrt B\,\|w\|$。钩估计 $hN e^{x^{200}b^2}\le e^{x^{201}b^2}$ 给出 Weyl 范数平方至多 $e^{2x^{201}b^2}B$。取 $B=e^{x^{99}b^2}$，这至多为 $e^{x^{202}b^2}$。像 $sR\varphi$ 张成所有主形式，因为 $R$ 是满射。在恒等平移处应用乘以其固定整标量的好投影；它保持提升上的整性，满射到 $W$ 上，并把共轭范数平方的对数增大到至多 $x^{99}+x^{202}b^2\le2x_1^2b^2$。这给出 (11.14)，其中 $\gamma=c_\eta/c_1$。


由 (11.13) 与正则性，对与 (11.12) 中相同的 $\eta_\iota$，我们有


$$
\operatorname{ht}(|\gamma(\eta_\iota)|^{-2})
 \le 2m^2\delta x_1\le b . \tag{11.15}
$$


非零模幂的有限代价为零；这里的系数 2 来自对逆绝对值的平方，与指标修正无关。


### 11.6 行列式比较


**定理 C（以 §11.8 中的几何与算术输入为条件）.** 设 $y_1,\ldots,y_n$ 在 $W$ 中线性无关，$n\ge(1-4/b^2)d_T$，且满足 $\operatorname{IndexLe}(y,\Delta)$ 与 $\operatorname{CovolumeLe}(y,c)$。则


$$
d_T(H-3V)\le c+2\Delta. \tag{11.16}
$$


**证明.** $d_T=0$ 的情形由 $n=0$、空格拉姆行列式（$c\ge0$）与空素数集指标界（$\Delta\ge0$）得到。设 $d_T>0$。把给定的有序族扩充为基 $w=(y_1,\ldots,y_n,z_1,\ldots,z_{n'})$，即从辅助张成集中选取，其中 $n'=d_T-n$。这样的扩充通过过渡到商 $W/\operatorname{span}(y)$ 并从张成集的像中选取基得到。原来的族不变。令


$$
\mathcal G(\eta)=\det(\langle\Theta_\eta w_i,
                            \Theta_\eta w_j\rangle)_{ij}.
$$


从 $W$ 的标准正交基出发作基变换表明 $\mathcal G(\eta)=Z(\eta)\det(\langle w_i,w_j\rangle)$：格拉姆矩阵与其基变换矩阵合同。特别地，$\mathcal G(1)\ne0$ 且 $\mathcal G(1)/\mathcal G(\eta)=Z(1)/Z(\eta)$。


对固定的 $\iota$（位于 $\ell$ 处），使用来自指标假设的矩阵 $U_\iota$ 与 $U_{\bar\iota}$，并在*同一个*扭曲 $\eta=\eta_\iota$ 处同时应用二者，该扭曲在两个等同处都被允许。在拼接族上以块 $A_\iota=\operatorname{diag}(U_\iota,\gamma(\eta)I_{n'})$ 与 $A_{\bar\iota}=\operatorname{diag}(U_{\bar\iota}, \gamma(\eta)I_{n'})$ 作行变换。辅助块不必是 $\mathcal O_\iota$ 上的矩阵：为整的是其提升向量。两个变换后的提升族对其各自的等同都为整。由 (11.1)，它们的混合配对矩阵的所有元素的 $\iota$-范数至多为 1。其行列式为


$$
\overline{\det U_{\bar\iota}}\,\det U_\iota\,
 |\gamma(\eta)|^{2n'}\mathcal G(\eta).
$$


两个指标行列式的范数各至少为 $\ell^{-e_\ell}$，因为共轭把 $\bar\iota$ 送回 $\iota$。利用超度量行列式界给出


$$
\big|\,|\gamma(\eta)|^{2n'}\mathcal G(\eta)\,\big|_\iota
       \le\ell^{2e_\ell}.
$$


因此


$$
\operatorname{ht}(|\gamma(\eta_\iota)|^{2n'}
                    \mathcal G(\eta_\iota))\le2\Delta . \tag{11.17}
$$


两个行列式修正解释了指标上的系数 $2$。


在无穷处，对每个 $\sigma$，由 Fischer 不等式（或通过取外积并把添加的向量投影到第一个张成空间的正交补），拼接共轭框架的格拉姆行列式被其两个块的格拉姆行列式之积界住。对第二个块用 Hadamard 不等式给出


$$
\det\operatorname{Gram}(v_\sigma(w))\le
 e^{c+2n'x_1^2b^2}.
$$


为过渡到标量 $\mathcal G(1)$ 的共轭，我们不能假定 $\sigma$ 与共轭交换。令 $\sigma'=\mathrm{conj}\circ\sigma\circ\mathrm{conj}$。$G_{\rm cl}$ 的有理性给出 $\sigma\mathcal G(1)=\det(v_{\sigma'}(w_i)^*G_{\rm cl} v_\sigma(w_j))$。外幂上的行列式 Cauchy–Schwarz 不等式作用于两个楔积，把其绝对值界为相应两个格拉姆行列式的几何平均。因此


$$
|\sigma\mathcal G(1)|\le e^{c+2n'x_1^2b^2}. \tag{11.18}
$$


在每处 $\iota$，把同一个非零常数分解为


$$
\mathcal G(1)=
 (|\gamma(\eta_\iota)|^{2n'}\mathcal G(\eta_\iota))
 (|\gamma(\eta_\iota)|^{-2})^{n'}
 \frac{Z(1)}{Z(\eta_\iota)} .
$$


应用高度界 (11.17)、(11.15)、(11.12)，然后用 (11.3) 与 (11.18)：


$$
0\le c+2\Delta+n'(2x_1^2b^2+b)+d_T(b+V-H).
$$


辅助向量至多有 $4d_T/b^2$ 个。由容许尺度，有 $4(2x_1^2+b^{-1})\le b$，


$$
n'(2x_1^2b^2+b)\le d_T\,4(2x_1^2+b^{-1})\le d_T b .
$$


不等式 $b\le V$ 于是吸收两个 $d_T b$ 项，从而证明 (11.16)。∎


定理 B 中选出的族通过其原来的 $n$ 个有序列进入这一比较。其见证同时提供最终比较中的未扭曲范数与一致局部修正。


### 11.7 初等尺度检查


原始尺度给出 $L^{100}\le x$、$x^{10^6}\le x_1$、$x_1^{10^6}\le b$、$\log L\ge10^{12}C_P$ 与 $C_P\ge64$。特别地，$L>e^{200}$、$x\ge100$、$b\ge x^{10^{12}}$。源数据给出 $\sqrt{x}\le m\le2\sqrt{x}$、$x^5\le r\le3x^5$、$r/2\le k\le r$、$\delta=5r$、$1\le f\le x^{12}$。于是


$$
B_0=\frac{f x b L^3}{mk}\ge\frac{f bL^3}{6x^{9/2}}
 \ge100f x^{5000},\qquad
 B_0\ge100x_1.
$$


最后一个不等式直接由 $b/x_1\ge x_1^{10^6-1}\ge x^{10^6(10^6-1)}$ 得到。对主导局部缺陷项，它与 $B_0$ 的比至多为 $4(4\cdot10^6e^{180})/L^2<1/2$；正则族预算的其余项满足 $(1+2\delta)x^{999}+x^{4000}+\log G_0+x^{30}\le x^{4001}$，其中用到 $\log G_0\le x^{32}$ 与 $x\ge100$。关于 $\log G_0$ 的同一界给出扭曲误差不等式 $(4f+3)r\log G_0+2\le x^{999}$。对阿基米德乘子，$(fmb/k)/B_0=m^2/(xL^3)\le4/L^3$，故 $fmb/k+3x^{34}\le B_0$，并且也有 $x^{33}+8f\le B_0$。对单次提升比较，把其所需吸收量除以 $kB_0$：


$$
\frac{3fmbL^2+rB_0+10mx_1+6kB_0}{kB_0}
 \le\frac{12}{L}+2+\frac{40}{L^3}+6<L .
$$


又 $2m^2\delta x_1\le120x^6x_1\le b$、$4(2x_1^2+b^{-1})\le12x_1^2\le b$ 与 $b\le fxbL^4=V$。最后 $2x^{201}+x^{99}\le x^{202}$ 与 $x^{99}+x^{202}b^2\le2x_1^2b^2$。这些估计不使用维数下界，也不对主量作符号假设。这些不等式中用到的群阶与类数界在附录 D 中详述。辅助钩估计与盒子估计通过 Aux 进入。


### 11.8 定理 C 的构造假设


定理 C 对容许数据使用以下断言。它们指出其证明在何处使用了高度与行列式论证之外的构造。


- $W_j$ 与 $Y_0$ 上的离散序列空间在附录 C 的假设下满足尖点迹比较。该附录同时推出公共维数 $d_T$ 与公共 Hecke 算子行列式的相等。行列式计算中用到的整配对、坐标度量与稳定化子的平凡性在 §11 中导出。链的单射性用到 K。


- 对每个相关特征系的秩 $r$ 主成分以及伴随的秩一直线，假定 §11.2 中使用的伽罗瓦表示、联立塞尔默与 Stickelberger 多项式数据以及驯实现。假定晶体缺陷被所述包络界住，且一阶同余对每个生成元给出具有所示赋值的消去算子，其中包括对所有检验形式的秩一配对。附录 D 由其所述算术输入导出单位根特殊化、显式缺陷包络和、几何类界与所得的 $B_0$ 预算。这些结论提供 §11.2 的第 1–3 项。


- 对每个 $j$，§11.3 中含有非零 $c_i$ 的周期公式与乘积张成性断言成立。其规范化标量商是交换值比 $\rho_\vartheta=|c'_1|^2/|c'_\vartheta|^2$。胶合把平移后的整框架送到每个在 $\ell$ 上方、与扭曲互素的位处的整形式。胶合后的周期与虚假提升正交，且在该子空间上到提升的投影对每个共轭范数都是压缩的。在平凡扭曲处，胶合不等式的常数平方为 $e^{2A_{\rm gl}}$，其中 $A_{\rm gl}=fmbL^2$；其类、填充与钩估计为 $(|B|G_0)^2\le e^{A_{\rm gl}}$ 与 $C_f,h_j\le e^{x^{999}}$。三个交换因子是指定整数区间上的临界值乘积，带有指定的特征、符号与主对权重条件。这些输入给出 (11.4) 与 (11.5)，并解释 $k/2$ 个选定的主点与 $5m$ 个剩余点。


- 假定 §11.3 中的公共常数对数范数公式、其平坦整代数部分与共轭分母界，以及所述的 Hecke 比秩一公式。在完整的次数范围内对十二维块使用附录 A 的赋值达到估计。假定一致的 Taylor 缩放 $|\sigma T|\le e^{fmb/k}$，且四块恒等式在 $\ell$ 上方为整、与虚假提升正交的形式上实现指定的配对。(11.7) 的证明详述了傅里叶平均、素数幂公式以及在相反等同处因子的相乘。这些假设合起来提供 (11.9) 中的项 $-A_0$。


- 对单次提升与提升三角形的有限锐数据与阿基米德边型，在用到它们的地方假定范围 $2\,\mathrm{rank}(\text{source})<\mathrm{rank}(\text{target})$ 内的单射性与 Petersson 陪集和公式。假定每个格拉姆配对的代数实现（包括其指标与维数）、局部块质量公式，以及提升三角形的方块交换与伴随律，其 $Q_{ij}$ 的模如 §11.4。那里的抛物指标与扭曲因子公式把剩余范数幂固定为与 $\eta$ 无关。于是行列式计算给出整条链的 (11.11)。


- 在网格层使用 §9.1 的公共短基界，并配合 §11.5 的盒子与导子界。假定那里的满射 $R$ 与规范化的首末路径周期恒等式，其乘积模为 (11.13)；平移的 delta 形式检验指定的对偶权。公共分母满足 $1\le N\le e^{x^{99}b^2}$，共轭周期界为 $e^{x^{200}b^2}\|\sigma v\|\sqrt B$。假定规范化对偶 Weyl 配对具有所述的整钩逆与等距阿基米德对偶性，且 $hN e^{x^{200}b^2}\le e^{x^{201}b^2}$；整的好投影具有那里指定的范数平方代价。固定的重新缩放、局部与阿基米德对偶恢复，以及原族的完成，然后给出 (11.14)–(11.15)。


在构造出的族上，F 中的局部 Taylor 估计由 §A.4–A.6 的曲线与框架规范化得到。第 H.1 节处理 R 中的秩一特征。第 H.2 节导出 Aux 中的对偶配对，§H.3 在其单边与周期输入下界住公共分母。每条陈述都针对那里指定的规范化。


## 12 在选定族上的比较


**共同主高度的符号.** 对 $0\le y\le a$，$S(y,\tau)$ 中的被加项在 $\nu>x_1$ 时为零，因为 $\kappa\ge a/x_1$。其他每一项的上界为 $2y\Lambda(\nu)/\nu$。对每个正整数 $h$，$h/\nu\le2\lfloor h/\nu\rfloor$ 在 $\nu\le h$ 时成立。因此


$$
\sum_{\nu\le h}\frac{\Lambda(\nu)}{\nu}
 \le\frac{2}{h}\sum_{\nu\le h}\Lambda(\nu)\lfloor h/\nu\rfloor
 =\frac{2}{h}\log(h!)\le 2\log h.
$$

该等式计数每个不超过 $h$ 的整数的素数幂因子。故 $0\le S(y,\tau)\le4y\log x_1\le yL$。下面给出阿基米德项的一个直接下界，它足以完成相消。由 $\mathrm{rd}_E\ge1$，并由第一个尺度不等式得到 $\log\Omega\le\log(2\pi)+|c_K|\le 2+C_P\le L$。由于 $M\ge b^{20}$，有 $\log(M/\Omega)\ge19L$。对整数 $0\le y\le a$，$j(y)\ge19yL$。以 $y=\kappa(\tau)$ 应用此式并对 (8.1) 求和。由秩与尺度界，$m$ 与 $k$ 均为正。特别地，


$$
H\ge0,\qquad U>0,\quad V>0 . \tag{12.1}
$$

该证明不需要关于 $\mathcal{T}_D$ 符号的任何估计。


**定理 12.1（带号行列式比较）.** 对容许数据 $D$，假设按第 9、10.6、11.8 节所述定理 A、B 与 C 的构造性假设成立。则该数据的带号超出量满足 (D)。


**证明.** 使用集合 $t$ 与 (10.14) 中实际的有序族。向量 $y_i=P_{g_i}\phi_i$ 满足 $g_i\in t$ 与 $\phi_i\in\mathcal S\subset\mathcal I$，其中 $\mathcal S$ 是定理 9.1 的短集。记 $h=H-m\mathcal{T}_D+V$。对固定的 $\sigma$，(8.3) 中的矩阵是列向量 $G_{\rm cl}^{1/2}v_\sigma(y_i)$ 在通常的欧几里得复向量空间中的格拉姆矩阵。格拉姆–施密特给出等于各正交剩余长度平方之积的行列式，因而至多为 $\prod_i N_\sigma(y_i)\le e^{nh}$。线性相关的族行列式为零，也满足同一不等式。这对每个 $\sigma$ 都成立，即使 $h<0$。它证明了 $\operatorname{CovolumeLe}(y,c)$，其中


$$
c=n(H-m\mathcal{T}_D+V). \tag{12.2}
$$

对指标而言，同样的 $\phi_i$ 是整的，见证元仍是 $g_i\in t$。因此指标估计 (9.1) 给出预算 $2|t|d_SU$。(10.1) 中关于 $|t|d_S$ 的界乘以 $2U>0$，给出


$$
2|t|d_SU\le d_TJ,\qquad J=10U\log(1+2b^2). \tag{12.3}
$$

增大 (8.2) 中的预算不会改变局部矩阵，故 $\operatorname{IndexLe}(y,\Delta)$ 在 $\Delta=d_TJ$ 时成立。

这些向量线性无关，且 $(1-4/b^2)d_T\le n\le d_T$，恰为定理 C 的秩假设。其补全后的基保留原来的前 $n$ 列。将 (12.2) 与 (12.3) 代入 (11.16) 得


$$
d_T(H-3V)\le n(H-m\mathcal{T}_D+V)+2d_TJ.
$$

整理后 $H$ 的系数为 $n-d_T\le0$，故得


$$
nm\mathcal{T}_D\le(n-d_T)H+(n+3d_T)V+2d_TJ\le d_T(4V+2J). \tag{12.4}
$$

容许性给出 $L\ge128$ 与 $b\ge3$，从而 $4/b^2\le1/2$。定理 B 给出 $d_T>0$，故 $0<d_T/2\le n\le d_T\le2n$。由于 $4V+2J\ge0$，除以 $n$ 给出 $m\mathcal{T}_D$ 的上界 $2(4V+2J)$。最后 $1+2b^2\le b^3$（对 $b\ge3$），故 $J\le30UL=30V$。由此可得


$$
m\mathcal{T}_D\le2(4+60)V=128faL^4\le faL^5 .
$$ ∎


**推论 12.2（从构造估计到狄利克雷零点）.** 假设对每个允许对 $(q_0,d)$ 与每个 $0<\eta<1/100$，每个充分大的整数 $x$ 都至少容许一个来自定理 3.1 在 $(q_0,d,\eta,x)$ 处构造的数据，使得定理 A、B 与 C 的假设同时成立。则每个狄利克雷 $L$ 函数在 $\Re s>1/2$ 内非零，但 $1$ 处的主极点除外；其在 $0<\Re s<1$ 内的零点都位于 $\Re s=1/2$ 上。特别地，$\zeta(s)$ 的每个非平凡零点的实部为 $1/2$。


**证明.** 固定 $(q_0,d)$ 与 $\eta$。对每个高于这些参数阈值的整数 $x$，选取一个这样的数据 $D$。定理 12.1 恰在这个数据上给出 (D)，其中带号和取 (2.5) 中的，尺度取 (3.1) 中的。这验证了假设 S。定理 1.1 给出所述的非零性与关于零点的断言。∎


只要构造性假设成立，逐点比较也适用于所构造族之外的容许数据。


### 12.1 补全行列式族所需的精度

补全行列式族的代价取决于每个新增列的平方范数。在 §11.5 的界作最后放大之前保留它，可给出两个希尔伯特–施密特估计所需的如下充分精度。


**命题 12.3.** 固定允许参数与 $0<\eta<1/100$。在定理 3.1 的尺度上对充分大的整数 $x$ 进行讨论。假设 $d_X>0$。保留定理 A 的短性与指标结论、限制界 (10.7)，以及定理 C 中用到的配对与链高度估计。假设 §11.5 的辅助张成估计成立，包括其中对投影后共轭平方范数的对数所给的界 $x^{99}+x^{202}b^2$。令


$$
e=\frac{1}{32b x^{202}} .
$$

在 (10.2) 中将 $5b^{-4}$ 换为 $e$，并在 (10.3) 中将 $9b^{-4}$ 换为 $e$。若两个不等式对同一个规范化映射成立，则 $m\mathcal{T}_D\le fa(\log b)^5$。


**证明.** 取 $Z=X$ 的投影下界给出 $d_T>0$。若 $F$ 是好目标的子空间且 $\alpha=\dim F/d_T$，则 §10.1 中的迹平均给出某个平移，其投影迹至多为 $d_X\sqrt{\alpha(1+e)}\le d_X(1+\alpha+e)/2$。对 $F$ 的原像应用下界估计至多损失 $ed_X$，故 (10.4) 在 $\epsilon=e$ 时成立。§10.2 的贪心论证停在余维至多 $16e d_T$ 处，并用到集合 $t$，满足


$$
|t|d_X\le \tfrac52\bigl(1+\log(1/(16e))\bigr)d_T
          \le5\log(1+2b^2)d_T .
$$

事实上，最终 $x^{202}\le b$，因为 $\log b>x^\eta$。由 (10.7)，限制到 $S$ 至多再花费 $5b^{-8}\log(1+2b^2)d_T$ 个维数。该代价至多 $d_T/(2b x^{202})$（对大的 $b$），因为 $x^{202}\le b$。因此短向量基抽取产生一个大小为 $n$ 的独立族，且 $n'=d_T-n\le d_T/(b x^{202})$。

在最后的秩估计之前，对该族应用 §11.6 的分块行列式论证。原来的列贡献 $c+2\Delta$。由 §11.5，每个新增列在无穷位处至多花费 $x^{99}+x^{202}b^2$；由 (11.15)，在有限位处至多花费 $b$。结合 (11.12)，高度不等式为


$$
0\le c+2\Delta+n'(x^{99}+x^{202}b^2+b)+d_T(b+V-H).
$$

新增列的代价除以 $d_T$ 后最终至多 $b+x^{-103}/b+x^{-202}\le V$，因为 $V=f x b(\log b)^4$。又有 $b\le V$，故 $d_T(H-3V)\le c+2\Delta$。$t$ 的基数界给出指标预算 (12.3)，且 $n\ge d_T/2$。代入 (12.2) 并利用符号 $H\ge0$，由 (12.4) 证明 (D)。∎


在固定的 $\eta$ 下，界 $\log b>x^\eta$ 与 $x_1=\lfloor\exp(x^{\eta/6})\rfloor$ 给出 $x^{202}=o(x_1^2)$。因此精度 $(32b x_1^2)^{-1}$ 也已足够。更一般地，令 $L=\log b$。若每个估计中的规范化误差为 $O(b^{-1}L^{-A})$，则对任意 $A>202/\eta$ 都已足够，因为 $x^{202}<L^{202/\eta}$。特别地，$O(b^{-1-\delta})$ 对每个固定的 $\delta>0$ 足够。这些蕴含允许常数依赖于固定参数与指数，并在 $x$ 变化时对所选择的数据有共同界。


# 附录


## A Frobenius 耦合、改变方向的代价与锐射流


固定一个素数 $p$ 与一个域嵌入 $j:\mathbb C\hookrightarrow\mathbb C_p$，用于射流计算。这里 $\mathbb C_p$ 是 $\overline{\mathbb Q}_p$ 的完备化，$v(p)=1$，$\mathcal O$ 表示其赋值环。为把该计算用于 $(p,\iota)$ 处的指数或高度，取


$$
j:\mathbb C\xrightarrow{\ \iota\ }\overline{\mathbb Q}_p
       \lhook\joinrel\longrightarrow\mathbb C_p.
$$

最后一个箭头是等距的。故 $|j(x)|=|\iota(x)|$ 对每个复系数 $x$ 成立，而格系数环为 $j^{-1}(\mathcal O)\subset\mathbb C$。高度比较中的第二个检验形式使用带同一扭曲的 $j\circ\mathrm{conj}$。对非分裂计算，令


$$
(\pi,q,i_0)=
 \begin{cases}
 (p,p^2,p+1)&p\text{ inert in } K,\\
 (\sqrt{-d},p,2)&p=d,
 \end{cases}
 \qquad \rho=\frac{v(\pi)}{q-1},\quad
 \gamma=\frac1{p-1}-\rho .
$$

这两个局部常数与定理 A 中的总素数增益不同。记 $\tau_e=u(-p^e)\tau$，并令 $I^\circ$ 由惰性素数处的奇指数与 $p=d$ 处的全部非负指数组成。


### A.1 从 CM 曲线到变量矩阵

设 $\theta(0)=1$ 为平移后的 CM theta 函数，$g=-\log\theta$。为规范化这条曲线，我们使用如下 CM 输入。在局部级数环中，$T=z+\cdots$ 是一个次数为 $1\bmod(q-1)$ 的生成元。自同态 $T(\pi z)$ 是 $T$ 的整级数，其线性项为 $\pi T$，带单位系数 $b_1$，位于 $T^q$ 处，其余次数为 $1\bmod(q-1)$。此外，


$$
qg(z)-g(\pi z)\in\pi\mathcal O[[T]],\qquad
 \exp\!\big(\zeta^{-(p+1)}g(\zeta z)-g(z)\big)\in\mathcal O[[T]]
 \quad(\zeta^{q-1}=1).
$$

这些输入涉及整模型以及该 theta 函数在其所选 2-挠点处的性质。源本对照表给出了这些陈述。

选取 $\varpi^{q-1}=-\pi/b_1$，并令 $Y(z)=T(\varpi z)/\varpi$。在自同态级数中，次数为 $1+j(q-1)$ 的项在重缩放后除以 $\pi\varpi$，含有因子 $\varpi^{j(q-1)}/\pi$。对 $j\ge2$ 它属于 $\pi\mathcal O$。于是


$$
\pi^{-1}Y(\pi z)=Y-Y^q+\pi E(Y),\qquad E\in z^2\mathcal O[[z]] .
$$

对 $n\ge2$，次数 $n$ 的系数由低次系数确定 $[z^n]Y$，办法是除以单位 $1-\pi^{n-1}$。归纳即证整性。约化该恒等式得 $Y-Y^q=z$，于是按次数递增迭代得 $Y\equiv\sum_{j\ge0}z^{q^j}\pmod{\pi}$。

令 $g^\flat$ 选出次数 $p+1\bmod(q-1)$ 的项，即 $g$ 的相应分量，并令 $s_0=\varpi^{p+1}/p$、$\Xi=-g^\flat(\varpi z)/s_0$。对 $\zeta^{q-1}=1$ 取平均，把 $\exp(g^\flat-g)^{q-1}$ 表示为上述各整指数之积。由于 $q-1$ 是单位且常数项为 1，逐次比较系数得 $\exp(g^\flat-g)\in\mathcal O[[T]]$。在 $z$ 中重缩放把 $T$ 换成 $\varpi Y$，故 $\theta(\varpi z)=W\exp(s_0\Xi)$，其中 $W$ 为整的。

把对数恒等式投影到次数 $i_0\bmod(q-1)$ 上。$\mathcal O[[T]]$ 中该项的投影为 $aT^{i_0}+T^{i_0+q-1}H(T)$，其中 $a,H$ 为整的。经缩放并除以 $-qs_0$ 后，$i_0$ 阶项乘以单位 $-\pi\varpi^{i_0}/(qs_0)$，尾项则多出因子 $\varpi^{q-1}$。于是对某个 $\lambda\in\mathcal O$，有


$$
(1-\pi^n/q)[z^n]\Xi-\lambda[z^n]Y^{i_0}\in\pi\mathcal O
 \quad(n\ge0).
$$

在 $i_0$ 以下指数为零。对 $n>2$ 有 $\pi^n/q\in\pi\mathcal O$。在 $p=d,n=2$ 处乘子为 $2$，因为 $\pi^2=-p$。从而 $\Xi$ 是整的，其留数在惰性情形为 $\lambda Y^{p+1}$，在分歧情形为 $\lambda(Y^2-z^2/2)$。这里 $p$ 为奇素数。在惰性情形，$Y^{p+1}$ 是 $\sum_{j\ {\rm even}}z^{p^j}$ 与 $\sum_{j\ {\rm odd}}z^{p^j}$ 之积，模 $\pi$。偶指标与奇指标之差为奇 $e$ 与较小指标 $j$。其单项式为 $(z^{p^e}z)^{p^j}$。在分歧情形，对 $Y^2$ 中的两个指标排序。非对角项的系数为 $2\lambda$，对角项的系数为 $\lambda$，但次数二处系数为 $\lambda/2$。这就给出所断言的指数 $I^\circ$，包括 $e=0$ 在 $p=d$ 处的情形。

为得到锐性，还需用到 $\lambda$ 在惰性情形是单位这一事实。下面是它的局部检验。在所选模型的规范下，令 $x=\wp(z+t)-\wp(t)=z^2+\cdots$，$p=2m_0+1$，$h_n=[z^{p-1}]x^n$。所选 Weierstrass 方程给出 $(x')^2=4x^3+a_1^2x^2+4x$ 与 $x''=6x^2+a_1^2x+2$。$z^{p-1}$ 在 $(x^n x')'$ 中的系数为 $p[z^p](x^n x')$。后一系数在乘以 $p$ 之前是整的，依据是次数 $<q$ 的整 CM 级数界。展开导数得


$$
(4n+6)h_{n+2}+(n+1)a_1^2h_{n+1}+(4n+2)h_n\equiv0
 \pmod{\mathfrak m_{\mathcal O}}.
$$

现在 $h_0=0$，$h_{m_0}=1$，且 $4n+6$ 对 $0\le n\le m_0-2$ 是单位。故 $h_1$ 是单位。恒等式 $g''=g''(0)+x$ 给出 $[z^{p+1}]\Xi=-h_1/(p+1)$，于是 $\lambda$ 的留数为单位。

对层次一的已移动数据，剩下的输入是所选嵌入下的有限分解 $z=\sum_j m_j(u_j^\dagger z)u_j$（在 $p$ 之上为整），以及 Taylor 级数分解为 $H\prod_j\theta(u_j^\dagger z)^{m_j}$ 这一事实。这里 $H$ 在这些形式上取值时为平移曲线参数中的整元素。源中的构造先把整真空展开为一个向量的有限多个 Heisenberg 平移。每个有理平移向量的分母与 $p$ 互素，并且可用该分母的任一倍数与框架分母作上述分解。取这有限多个分母之积即得一个公共分解。在其新向量中分母被除掉，其平方进入重数，从而保持分解恒等式。theta 展开以及每个平移因子的整商作为假设引入。

记 $L_j=u_j^\dagger z$。对系数取 Frobenius 得：$\overline{\tau(u)}^{p^e}\equiv\tau_e(u)\pmod\pi$，其中 $u$ 在 $p$ 之上为整。事实上，分圆生成元在共轭后按指数 $-p^e$ 变换。在二次生成元上，当 $e$ 为奇数时惰性 Frobenius 与共轭相互抵消，而分歧生成元约化为零。由于 $p$ 与分圆导子及 $2$ 都互素，该检验在局部可整地延拓。以 $a$ 为坐标指数，分解恒等式于是给出


$$
\sum_j m_j L_j^{p^e} L_j
 \equiv\sum_{\tau,a}z_{\tau a}^{p^e}z_{\tau_e a}
 =:\Gamma_e\pmod{\pi}.
$$

Frobenius 幂在 $\mathcal O/\pi$ 中是可加的。把曲线的指数按重数求和，模 $\pi$ 得到整组合 $\sum_{e,j}\lambda_{ej}\Gamma_e^{p^j}$。每个次数中只出现有限多项。乘以 $s_0$ 后指数的改变具有赋值至少 $v(s_0\pi)=1/(p-1)$ 的系数与零常数项。由阶乘公式，其指数函数是整的。把它与重缩放后的 $H$ 吸收入整因子。这就证明了第 9.5 节中的多变量正规形。任何进一步的整标量重缩放都以齐次幂改变每个系数。周期因子是 $p$-单位，因为 $p$ 不整除导子。


### A.2 带电填充的行列式代价

设 $N$ 为目标行数，$B$ 为高 $h<N$ 的列中的盒数。固定标记位与电荷 $w_{\tau h r}$，后者对输出行 $r$ 非负且为整数。对每个 $\tau$，令 $t_\tau$ 计未标记的高度为 1 的列，$c_\tau$ 计其余高度为 $2,\ldots,N-1$ 的列，$b_\tau$ 计它们的盒数。固定指数 $e\in I^\circ$，记 $Q=p^e$、$\tau'=\tau_e$，并令


$$
K_e(\tau)=\min(t_\tau/Q,t_{\tau'}+c_{\tau'})
     +c_\tau/Q+\min(b_\tau/Q,b_{\tau'}).
$$

我们在 $h$ 个给定方向上构造矩阵（位于 $(\tau,h)$ 处），使得配对 $\sum_a \beta_a^Q\beta'_a$ 被 $\pi$ 整除。称高度对 $(h,h')$ 为豁免的，当且仅当 $h=1$ 且或者 $\tau$ 被标记，或者同时 $h'=1$ 且 $\tau'$ 被标记。对每个豁免对与每个 $r$，假设为 $w_{\tau 1 r}>0$ 或 $w_{\tau' h'r}>0$。图中不出现的高度处的电荷可设为 1。

取幂侧的一个坐标条件代价为 $v(\pi)/Q$，因为它可以在 $Q$ 次根处对 $\pi$ 取模来施加。另一侧的坐标条件代价为 $v(\pi)$。在取幂侧与固定的第一个方向作配对，给出另一侧的一个普通线性条件。对可变的取幂侧与固定方向 $y'_0$，施加线性条件 $\sum_a\beta_a(y'_{0,a})^{1/Q}\equiv0\pmod{\pi^{1/Q}}$。所有根都可取在 $\mathcal O$ 中。取 $Q$ 次幂即得所需的模 $\pi$ 配对同余。

对 $h\ne1$，在取幂侧施加与另一侧第一个方向配对的配对条件。这覆盖 $h'=1$ 并贡献 $c_\tau/Q$。对 $h=1$，在以下两种做法中取较廉者：在每个未标记的源列施加单个坐标条件，以及在每个非豁免的伙伴列施加与第一个源方向的配对。这覆盖所有 $h=1$ 的所需配对，代价为第一个最小值。最后对 $h,h'\ne1$，在较廉一侧施加全部行坐标条件。这些条件对应第二个最小值。

即使某个位是其自身的伙伴，所有这些条件也都可以同时施加。每个条件都是变换矩阵的行系数相对于一个 *原始* 方向或固定坐标的线性条件。对单个形式，选出一行使其取值具有最小赋值，从其他行减去它的整倍数以消去它们的取值，再把选中的行乘以指定的模。所得行列式的代价至多为该模的赋值。零形式无需改动。对每个条件在当前各行上重复此过程。整组合保持此前的每个整除条件。在高度为 1 的一侧，新方向只是原方向的倍数，这验证了所施加的第一个方向配对。多线性性使每个变换行列式按相应高度的每一列计一次。限制到 $e\le\lfloor\log_p\max(B,1)\rfloor$，因为 $\Gamma_e$ 的阶至少为 $p^e+1$。我们已证明


$$
\sum_{\tau,h<N}\kappa(\tau,h)v(\det g_{\tau h})
 \le v(\pi)\sum_{e\ \mathrm{retained}}\sum_\tau K_e(\tau).
$$


引入变量 $s_{\tau h k r}$，其中 $k<h$，$r$ 为输出行。在正规形中代入 $z_{\tau r a}=\sum_{h,k}p^{w_{\tau h r}} \beta_{\tau h k a}s_{\tau h k r}$。每个相关耦合都被 $\pi$ 整除。对非豁免对，这由行同余与模 $\pi$ 的 Frobenius 可加性得到。对豁免对，电荷贡献一个因子 $p$。故 $F(\varpi z(s))$ 在次数 $B$ 以内是整的，依据是 $v(s_0\pi)=1/(p-1)$。$s$ 变量中列行列式之积定义了一个齐次微分算子 $Q_B(\partial)$，其次数为 $B$、系数为整数。在次数多重指标为 $\alpha$ 的单项式上，它在零点的取值用到 $\prod_i\alpha_i!$。变量至多 $fN^3$ 个，故勒让德公式给出


$$
v\big(Q_B(\partial)F(\varpi z(s))|_{s=0}\big)
 \ge \frac{B}{p-1}-fN^3(1+\log_p\max(B,1)).
$$

链式法则与 $h$ 个方向上的交错化给出因子 $\varpi^B$、每一列一个行列式，以及 $p^{w(i')}$，其中 $w(i')$ 是填充 $i'$ 上的电荷之和。除以这些因子后，原来的子式导数 $D_{i',y}F$ 于是满足


$$
v(D_{i',y}F)+w(i')\ge
 \gamma B-v(\pi)\sum_{e\ \mathrm{retained},\tau}K_e(\tau)
       -fN^3(1+\log_p\max(B,1)).
$$

每个代价都非负，故可在右端包含全部 $e\in I^\circ$。若 $B^\circ=\sum_\tau(t_\tau+b_\tau)$ 计未消去的盒数，则由几何级数得 $\gamma=v(\pi)\sum_{e\in I^\circ,e>0}p^{-e}$。逐项地，$u-\min(u,v)=(u-v)_+$ 给出精确恒等式


$$
\begin{align}
\gamma B-v(\pi)\sum_{e\in I^\circ,\tau}K_e(\tau)
 &=\gamma(B-B^\circ)-\mathbf1_{p=d}\tfrac12\sum_\tau K_0(\tau) \\ &\quad+v(\pi)\sum_{\substack{e\in I^\circ\\e>0}}\sum_\tau
 \left[(t_\tau/p^e-t_{\tau_e}-c_{\tau_e})_+
 +(b_\tau/p^e-b_{\tau_e})_+-c_\tau/p^e\right].
\end{align}
$$

单独的分歧项减法记录 $e=0$ 处的未取幂配对。这就是与素数和作比较时所用的带电子式界。

对 Schur 项，固定一个输出填充 $i'$，并令 $a_i$ 为该行各项的射流。在 $zy$ 上计算列子式之积，由标准双表基中的作用得 $D_{i',y}F=\sum_i a_i b_i(y)$。这里每个 $b_i$ 是基子式乘积乘以公共的行列式幂。标准基定理 [14] 给出这些多项式在剩余域上的无关性，而乘以公共的非零行列式多项式保持该无关性。若某个 $a_i\ne0$，则除以一个范数最大的系数并约化。所得多项式在无限剩余域上非零，故存在整的 $y$ 使 $|D_{i',y}F|=\max_i|a_i|$。这就对该行的每一项证明了同样的估计。全零情形是直接的。


### A.3 锐性界的见证

上一估计固定填充并对每个导数都成立。定理 C 的锐性步骤构造一个赋值有 *上* 界的系数。惰性计算使用曲线正规形在任何非单位重缩放之前的单位系数 $\lambda_{e0}$。其余输入涉及十二份最小赋值估计及其由整 theta 函数的实现。为明确起见，令 $\ell_\tau$ 介于权与权加 $x^{42}$ 之间，并令


$$
h=\lceil6b/k\rceil,\qquad B_\tau=\prod_{i=1}^h ((\ell_\tau-h)_++i),
 \quad S_p=\mathrm{localPrimeSumTotal}(p).
$$

对长度为 $M$ 的紧框架，若重数至少为 $6fb$ 且框架形式在给定素数处具有单位系数，则所需估计是存在和等于 $\ell$ 的十二个系数多重指标与十二个级数 $H\Theta$，使得它们的系数乘积具有赋值


$$
r_p\ \text{or less},\qquad
 r_p=S_p+2\sum_\tau v(B_\tau)-\sum_\tau v(\ell_\tau!).
$$

这里 $\Theta$ 是框架上的乘积，而 $H$ 属于由其平移曲线参数生成的环。


**为什么惰性耦合给出小赋值.** 设 $p>2$ 为惰性素数，并取选定的起点 $\tau\in\Phi_0$ 及奇指数 $e_\tau$。要求如下唯一性性质：对 $(\sigma,a)$，若 $\sigma\in\Phi_0$、$a$ 为奇数、$a\le e_\tau$ 且 $\sigma_a=\tau_{e_\tau}$，则这样的对只有 $(\tau,e_\tau)$。取该配对的 $j_\tau$ 份，令 $J_0=\sum j_\tau$，并记 $\nu',\nu''$ 为其取幂变量与未取幂变量的次数。于是 $|\nu''|=J_0$，$|\nu'|=\sum p^{e_\tau}j_\tau$。使用未修改的框架 theta 乘积的正规形 $F(z)=\Theta(\varpi z)=W\exp(s_0\Omega)$。这里 $W(0)=1$，$v(s_0)=1/(p-1)-1<0$。

存在六个整标量 $\delta_c$，满足 $\delta_0=1$ 与 $\sum\delta_c^2=0$。事实上，任何趋于 $-1$（在 $\mathbb Z_p$ 中）的正整数序列都可用四个整数的平方表示。$\mathbb Z_p^4$ 中的紧性给出在极限处表示 $-1$ 的四个平方。再补上 $1$ 与 $0$。我们使用如下 CM 乘积恒等式：在该平方和条件下，$\prod_c\theta(\delta_c z)$ 属于整曲线级数环。其常数项为 1。代入框架形式、按重数相乘并重缩放，可知 $U(z)=\prod_c F(\delta_c z)$ 具有整系数且常数项为 1。引入独立变量块 $z',z''$，并构造


$$
G=F(z'+z'')\prod_{c\ne0}F(\delta_c z').
$$

只有第一个因子依赖于 $z''$。对 $g_0G$ 关于端变量 $z''_{\tau_{e_\tau}}$ 求导时，若 $g_0$ 是整的，则把结果除以 $s_0G$。新的整因子在剩余域中化为 $g_0\,\partial_{\tau_{e_\tau}}\Omega(z'+z'')$：$g_0$ 的导数与 $W$ 的对数导数都带有正赋值的 $s_0^{-1}$。迭代 $J_0$ 次后再令 $z''=0$，得到 $s_0^{J_0}gU$，其中模极大理想 $g$ 是这些一阶导数按指定重数之积。

把 $\Phi_0$ 之外的变量置零。在剩余特征 $p$ 下，对 $\Gamma_a^{p^j}$ 求导会消去 $j>0$ 的项，而对 $\Gamma_a$ 的取幂侧求导在 $a$ 为奇数时给出零。由唯一性假设，端处的导数具有唯一的最低总次数单项式 $\lambda_{e_\tau,0}z_\tau^{p^{e_\tau}}$。由上述惰性计算，这些系数是单位。故 $z'^{\nu'}$ 在 $gU$ 中的系数是单位。限制到 $\Phi_0$ 所丢弃的项不可能对此多重指标有贡献。于是


$$
v\big([z'^{\nu'}z''^{\nu''}]G\big)
 =J_0 v(s_0)-v(\nu''!),\qquad
 v(\nu''!)=\sum_\tau v(\nu''_\tau!).
$$

逆转最初的 $\varpi$ 缩放会从赋值中减去 $\rho|\nu'+\nu''|$。这些代入都是整的，故由超度量不等式，原六份乘积有一个系数具有至多该值的赋值。特别地，赋值至多为 $-J_0$，因为 $|\nu'+\nu''|\ge(p+1)J_0$ 且 $\rho(p+1)=1/(p-1)$。它至多为 $\gamma|\nu'+\nu''|-J_0-v(\nu'!)-v(\nu''!)$，依据是 $v(\nu'!)\le |\nu'|/(p-1)$。对指定的次数向量 $\ell$，[十二份估计](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/Sharpness/Cases.lean#L672) 使用一个紧框架，其中一个成员在每个位处都有单位系数。在分裂素数处局部素数和为零。前六份可取在次数零处，而对其余六份的单位系数估计给出阶乘界。在非分裂素数 $p>k$ 处，配对映射是一个置换。证明使用指数一，并把每个源处的重数限制为以下两个量中的较小者：框架损失后其可用次数除以 $p$ 后向下取整，以及其配对点处的次数。[阶乘估计](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/Sharpness/Cases.lean#L346) 处理剩余项。

在非分裂素数 $p\le k$ 处，在每个合格位处使用一个近指数，并令 $\nu',\nu''$ 为起点与终点处的次数。其余六份提供 $\mu=\ell-\nu'-\nu''$。这三个向量带来的阶乘修正为


$$
\sum_\tau v_p\!\left(\frac{\ell_\tau!}{\nu'_\tau!\nu''_\tau!\mu_\tau!}\right)
 =\sum_\tau
 \frac{s_p(\nu'_\tau)+s_p(\nu''_\tau)+s_p(\mu_\tau)-s_p(\ell_\tau)}{p-1},
$$

其中 $s_p$ 是以 $p$ 为基的数字和。即使一个位出现在配对的两端，这也可由勒让德公式得到。[进位界](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/Sharpness/Cases.lean#L377) 与 [数值比较](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/Sharpness/Cases.lean#L403) 为这一损失以及剩余次数的代价付费。在分歧素数 $p=d$ 处，近对集合为空。此时前六份的次数为零。A.4–A.6 节在构造尺度上给出系数估计，依据它们所指明的局部曲线与周期规范化。


**从十二个系数到一个指示量.** 展开 $H$ 并取一个范数最大的项，可归结为这些参数中的单项式，其单项次数至多为 $|\ell|$，因为这些参数的常数项为零。在不相交的变量块中，乘积系数恰为所选系数之积。不等式 $3|\ell|\le6fb$ 保证每个局部因子 $y^a\theta^c=(y\theta^3)^a\theta^{c-3a}$ 的指数非负。这些单项式截面的实现给出一个阿代尔向量，其有限值是整的，且具有模 $(\pi_M)$ 的带号周期。

一次性固定十二维整真空的一个非零值 $c_0$。在该向量的有限傅里叶展开中，对 $(\pi_M)$ 的剩余类求和贡献因子 $M^{12f}$。把求值后的傅里叶恒等式乘以相应的真空值，得到范数至多为 1 的整系数，因为各特征的素进范数为 1。应用超度量不等式并取一个使值最大的类 $y_0$，得到真空缩放指示级数的一个系数，其赋值至多 $r_p+v(M^{12f}c_0)$。因此单个非零标量


$$
t=M^{12f}c_0\prod_\tau B_\tau^2
$$

在每个素数与每个同一化下均适用。把该系数乘以 $\prod_\tau\ell_\tau!/t$，赋值至多为 $S_p$。所选的多重指标与剩余类可以依赖于素数、同一化与模。对 $c_0$ 的共轭界连同 $B_\tau\le(2b+h)^h$ 给出


$$
\log|\sigma t|\le12f\log M+2fh\log(2b+h)
             +12\,\mathrm{constantBound}\,q_1^2\le fmb/k
$$

在源的容许界下。

以下各小节在定理 3.1 的尺度上构造框架与十二个系数。theta 实现与整傅里叶展开对于应用到阿代尔形式而言仍是必要的。仅正规形本身提供不了十二个系数选择中的任何一个。特别地，带电填充计数不能用来消解定理 C 的锐性假设。


### A.4 带单位行的整框架的构造


令 $Q=q_1$、$f=\varphi(Q)$、$\zeta=\zeta_Q$、$C(X)=\Phi_Q(X)$、$\Delta=C'(\zeta)$、$\beta=(1+\sqrt{-d})/2$。$E=K(\zeta)$ 的整数环是 $\mathcal O_K[\zeta]$，因为两个分圆导子 $d$ 与 $Q$ 互素（等价地，$K$ 与 $\mathbb Q(\zeta)$ 的判别式互素）。由幂基的导数公式，相对微分是 $(\Delta)$。对 $X^Q-1=C(X)D(X)$ 在 $\zeta$ 处求导即得 $\Delta\mid Q$。使用分式理想 $\mathfrak a$：其局部因子为 $\Delta^{-1}\mathcal O_{E,v}$（当 $v\mid\beta$ 时），别处为 $\mathcal O_{E,v}$。这用其有限规范化描述了真空的格。它在 $G=\mathrm{Gal}(E/K)$ 下稳定。这里 $G$ 中的嵌入延拓 $K$ 的选定嵌入。$Q$ 的每个素除子都整除 $\beta\bar\beta=(d+1)/4$：对奇素数这由 $d\equiv q_0/2-1\pmod{q_0}$ 得到，对 $2$ 则由 $8\mid d+1$ 得到。由于 $\beta+\bar\beta=1$，理想 $(\beta),(\bar\beta)$ 互素。特别地，$\mathfrak a\bar{\mathfrak a}$ 是逆微分。于是对 $v\in\mathfrak a$，数 $N_v=\sum_{\tau\in G}|\tau v|^2=\operatorname{Tr}_{E/K}(v\bar v)$ 在 $K$ 中是整的。它是实的，故为非负整数。


**第二个框架长度.** 称格向量的标号族 $v$ 为长度为 $H$ 的紧族，若 $\sum_i\sigma(v_i)\overline{\tau(v_i)}=H\delta_{\sigma\tau}$。由几何求和，$Q$ 个幂（取自 $\zeta$ 或 $\zeta^{-1}$）构成长度为 $Q$ 的紧族。对任意 $v\in\mathfrak a$，其标号族 $\zeta^j\omega(v)$（$0\le j<Q$，$\omega\in G$）是长度为 $QN_v$ 的紧族：对 $j$ 求和消去非对角元，对 $\omega$ 求和使每个对角元相等。

取 $u=\lceil\log_2 Q\rceil$，并如下定义 $b_i,e_i$：


$$
C(X)/(X-\zeta)=\sum_{i=0}^{f-1} b_i X^i,\qquad
 e_i=\bar\beta^u b_i/\Delta .
$$

这些 $b_i$ 是整的。在远离 $\beta$ 的位处，商 $\bar\beta^u/\Delta$ 是整的：由素因子分解 $Q\mid(\beta\bar\beta)^u$，又有 $\Delta\mid Q$，且 $\beta$ 是局部单位。在 $\beta$ 之上的位处，因子 $\Delta$ 清除分母。故所有 $e_i$ 都属于 $\mathfrak a$。拉格朗日插值对每个 $\sigma,\tau\in G$ 给出


$$
\sum_{i=0}^{f-1}\sigma(e_i)\,\overline{\tau(\zeta^{-i})}
   =\bar\beta^u\delta_{\sigma\tau}.
$$

事实上，这是多项式 $\sigma(C(X)/(X-\zeta))/\sigma(\Delta)$ 在 $X=\tau(\zeta)$ 处的取值乘以 $\bar\beta^u$。

从幂 $\zeta^{-j}$ 出发，并对每个 $i$ 取整个标号族 $\zeta^j\omega(e_i)$。对 $0\le i<f$，把标号对 $\zeta^{-i}, e_i$ 替换为它俩的和，所用的是 $j=0$、$\omega=1$ 的那一份 $e_i$。格拉姆矩阵的改变由插值恒等式中的两个交叉项组成。新框架的长度为


$$
H=Q\left(1+\sum_{i<f}N_{e_i}\right)+\beta^u+\bar\beta^u .
$$

模 $Q$ 的任一除子之上的任一素理想，$\beta,\bar\beta$ 中一个为零而另一个为 1，故在那里 $H\equiv1$。表达式 $H$ 是有理整数，其格拉姆矩阵非负。故 $H>0$ 且 $(H,Q)=1$。标号成员 $y_*=\zeta e_{f-1}=\zeta\bar\beta^u/\Delta$ 在该替换下保留。


**阿基米德大小与补齐指定长度.** 对固定的 $q_0,d$，$H$ 关于 $Q$ 仅为多项式增长。事实上 $Q=q_0 A$ 与 $q_0$ 有相同的素除子，从而 $C(X)=\Phi_{q_0}(X^A)$（比较本原根与次数）。其系数按 $q_0$ 有界，故在 $\zeta$ 的任一共轭处作综合除法得 $|\tau(b_i)|\ll_{q_0}Q$。求导给出 $|\tau(\Delta)|=A|\Phi_{q_0}'(\tau(\zeta)^A)|\gg_{q_0}A$。又有 $|\beta|^u\ll_d Q^{O_d(1)}$，这证明了断言。在构造尺度上，$Q$ 是 $x$ 的多项式，且 $\log b>x^\eta$。于是最终有 $H,Q,f\le b$。令 $R=\lceil6fb\rceil$。层次 $M\ge b^{20}$ 满足 $M-R(H+Q)\ge QH$（对大的 $x$）。选取 $j$ 使 $0\le j<Q$ 且 $jH\equiv M-R(H+Q)\pmod Q$。把 $M-R(H+Q)=jH+iQ$ 写开得 $i\ge0$。使用长度为 $H$ 的族，重数为 $j+R$，并使用长度为 $Q$ 的幂，重数为 $i+R$。该框架的长度恰为 $M$，每个重数至少为 $6fb$，且它同时包含 $1$ 与 $y_*$。


**单位行.** 令 $s_{\rm per}$ 表示框架形式 $L_y(z)=s_{\rm per}\sum_\tau\overline{\tau(y)}z_\tau$ 中的周期乘子。其局部规范化如下。对嵌入 $\phi_\tau(y)=\iota(\overline{\tau(y)})$ 及其位 $v_\tau$，有 $|\iota(s_{\rm per})|=|\phi_\tau(\Delta)|$（当 $v_\tau\mid\beta$ 时），否则 $|\iota(s_{\rm per})|=1$。周期乘子的这些有限绝对值是来自真空规范化的输入。所有 $v_\tau$ 都限制到 $K$ 上的同一个位。当它们远离 $\beta$ 时，取 $y=1$；否则 $\bar\beta$ 在那里是单位，故 $|\phi_\tau(y_*)|=|\phi_\tau(\Delta)|^{-1}$ 对每个 $\tau$ 成立。这就对每个有限素数与嵌入给出一个系数全为单位的行。格条件给出其余各行的整性。在惰性素数处，$p\nmid Q M$（层次素数分裂），故所有框架向量及其共轭在那里都是整的。由紧性，$\sum_i c_i\tau(v_i)L_{v_i}(z)=M s_{\rm per} z_\tau$；右端的标量是单位。这提供了大惰性情形所用的整分解。把框架除以 $\bar\pi_M$（其中 $\pi_M\bar\pi_M=M$）还给出规范化惰性耦合计算的恒等分解，且重缩放为单位。


### A.5 分歧素数处的 Taylor 见证


记 $p=d$、$v(p)=1$、$\mathcal O=\mathcal O_{\mathbb C_p}$、$\pi=\sqrt{-d}$、$\rho=\gamma=1/(2(p-1))$。我们使用如下局部曲线数据。平移坐标 $y(z)=z+O(z^2)$ 具有整的形式加法律，即 $y(z+w)\in\mathcal O[[y(z),y(w)]]$。存在元素 $T\in\mathcal O[[y]]$ 满足附录 A.1 的规范化自同态恒等式。最后，对 $\delta_i\in\mathbb Z_p$（满足 $\sum_i\delta_i^2=0$），我们使用 CM theta 恒等式 $\prod_i\theta(\delta_i z)\in\mathcal O[[y]]$，其中 $\theta(0)=1$。这些都是关于一条曲线及其规范化的陈述。我们在每个所需的多重次数处给出一个见证的推导。


**单变量中的导数.** 令 $m_n$ 为 $g^{(n)}(0)$ 当 $g$ 取遍 $\mathcal O[[y]]$ 时的最小赋值，其中 $v(0)=+\infty$。只有 $1,y,\ldots,y^n$ 对 $n$ 阶导数有贡献，故最小值在其中一个幂处取得，且因 $y^n=z^n+O(z^{n+1})$ 而是有限的。特别地 $m_0=0$。对 $g\in\mathcal O[[y]]$，加法律把 $g(z+w)$ 按整系数展开为乘积 $y(z)^i y(w)^j$。取阶为 $a,b$ 的混合导数得 $m_{a+b}\ge m_a+m_b$。令 $N=p^j$。由附录 A.1 的自同态递推，重缩放参数 $Y(z)=T(\varpi z)/\varpi$（$v(\varpi)=\rho$）满足 $Y\equiv\sum_{j\ge0} z^{p^j}\pmod{\pi}$。故 $v([z^N]T)=-(N-1)\rho$。勒让德公式给出 $v(N!)=(N-1)/(p-1)$，因而 $m_N\le (N-1)\gamma$。固定 $n>0$，写 $N=an+r$，其中 $0\le r<n$。超加性给出


$$
a m_n+\min_{0\le i<n}m_i\le (N-1)\gamma.
$$

令 $j$ 趋于无穷，得 $m_n\le n\gamma$ 对每个 $n$ 成立。该论证给出单项式 $g=y^i$（$i\le n$），它实现该界。


**恢复多重次数.** 令 $L_j(z)$ 为框架的局部线性形式，其中 $L_*(z)=\sum_\tau u_\tau z_\tau$ 是一个成员，满足 $v(u_\tau)=0$ 对所有 $\tau$ 成立。记 $\Theta=\prod_j\theta(L_j)^{c_j}$，并记 $\mathcal A$ 为整形式幂级数环在代入 $y(L_j)$ 下的像。如附录 A.3 那样选取六个 $p$ 进整数 $\delta_0=1,\ldots,\delta_5$，使 $\sum\delta_i^2=0$。则 $U(z)=\prod_{i=0}^5\Theta(\delta_i z)$ 属于 $\mathcal A$ 且常数项为 1。在生成元变量中取形式逆得 $U^{-1}\in\mathcal A$。对多重次数 $\ell$，令 $n=|\ell|$，并如上选取 $g$。$z^\ell$ 在 $g(L_*)$ 中的系数为


$$
g^{(n)}(0)\prod_\tau u_\tau^{\ell_\tau}/\prod_\tau\ell_\tau!.
$$

其赋值至多为 $\gamma n-\sum_\tau v(\ell_\tau!)$。令 $H_0=g(L_*)U^{-1}$，并取 $H_i=1$（$1\le i\le5$）。则 $\prod_i(H_i\Theta)(\delta_i z)=g(L_*(z))$。其所指的系数是 $\alpha_0+\cdots+\alpha_5=\ell$ 上的有限和。因子 $\delta_i^{|\alpha_i|}$ 若非零则赋值非负。因此六个未缩放级数的系数乘积中至少有一个的赋值至多为 $\gamma n-\sum_\tau v(\ell_\tau!)$。再取六份，它们的常数项各贡献 1。


**与分歧素数和的比较.** 固定允许对与定理 3.1 的尺度指数；以下所有估计对这些固定参数下的所有充分大整数 $x$ 成立。记 $w=a/x_1$、$h=\lceil 6b/k\rceil$、$B_\tau=\prod_{i=1}^h((\ell_\tau-h)_++i)$。$d\equiv q_0/2-1\pmod{q_0}$ 的平方模 $q_0$ 为 1，而 $1$ 与 $q_0/2-1$ 都不等于 $-1$ 模 $q_0$。故不存在 $e\ge1$ 使 $-p^e\equiv1\pmod{q_0}$。特别地，$\tau$ 与 $-p^e\tau$ 不能同时具有权 $b$，因为所有这样的位都位于 $-1$ 之上。对 $S_p$ 的公式恰好给出


$$
\gamma\sum_\tau\kappa_\tau-S_p
 =\tfrac12\sum_\tau\sum_{e\ge1}
       \min(\kappa_\tau p^{-e},\kappa_{-p^e\tau}).
$$

内和的每个被加项至多为 $w$，也至多为 $bp^{-e}$。令 $N=1+\lceil\log_p k\rceil$。把内和在 $N$ 处分成两段，即得界 $Nw+2b/(kp)$。尺度关系给出 $Nw=o(b/(kp))$，因为 $N k p x/x_1\to0$。又 $x^{42}=o(b/(kp))$，因为 $k=O(x^5)$，且 $\log b>x^\eta$（$\eta>0$ 固定）。故对 $\kappa_\tau\le\ell_\tau\le\kappa_\tau+x^{42}$ 有


$$
\gamma |\ell|-S_p\le f\left(\gamma x^{42}+Nw/2+b/(kp)\right)
 \le f\big\lfloor h/p\big\rfloor
 \le\sum_\tau v(B_\tau).
$$

事实上 $h/p\ge6b/(kp)\to\infty$，且每段 $h$ 个连续整数中至少含 $\lfloor h/p\rfloor$ 个 $p$ 的倍数。于是刚得到的十二个系数的赋值和至多为


$$
S_p+\sum_\tau v(B_\tau)-\sum_\tau v(\ell_\tau!).
$$

这就给出所需的分歧见证，且损失预算只用一份而非两份。所用假设是所陈述的局部 CM 恒等式，以及带单位行的框架的存在性。用整的阿代尔检验形式实现这些系数乘积则是另一步。


### A.6 分裂与惰性情形的 Taylor 见证


对这两种情形，令 $\pi=p$，并令 $q=p$（分裂素数）或 $q=p^2$（惰性素数）。取 $\rho=1/(q-1)$ 与 $\gamma=1/(p-1)-\rho$。使用与上面相同的单曲线恒等式，其中自同态恒等式的含义如下：$T\in\mathcal O[[y]]$，$T=z+O(z^2)$，且


$$
T(pz)=pT(z)+b_1T(z)^q+
           \sum_{i\ge2}b_iT(z)^{1+i(q-1)},\qquad
 b_i\in\mathcal O,\quad v(b_1)=0.
$$

对分裂的 $p$，这是高度为 1 的 CM 参数输入，在 $p=2$ 处也包括在内。未缩放的环 $\mathcal O[[y]]$ 由局部曲线坐标中的整级数组成；其元素按加性变量 $z$ 展开时不必具有整系数。


**每个剩余次数上的六份.** 选取 $\varpi^{q-1}=-p/b_1$。与附录 A.1 相同的系数归纳使 $Y=T(\varpi z)/\varpi$ 为整，并给出 $Y-Y^q\equiv z\pmod p$。事实上，除以 $p\varpi$ 后自同态的高次项获得因子 $\varpi^{i(q-1)}/p\in p\mathcal O$，而次数 $m>1$ 处的递推除以单位 $1-p^{m-1}$。约化得 $[z^{q^j}]Y\equiv1\pmod p$。在 $N=q^j$ 处，勒让德公式再次给出 $v(N!)=(N-1)/(p-1)$。与上面完全相同地推出，每个多重次数 $\nu$ 都有一个六份见证，其赋值至多为


$$
\gamma|\nu|-V(\nu),\qquad V(\nu)=\sum_\tau v(\nu_\tau!). \tag{A.1}
$$

这里用到整加法律、六-theta 乘积恒等式以及一个系数全为单位的形式。在分裂素数处 $\gamma=0$ 且 $S_p=0$。再取六个常数项即证明整个分裂情形。


**小惰性素数.** 假设 $p$ 惰性且 $p\le k$，并采用附录 A.3 惰性耦合计算中的整规范化框架与单位首项系数。在允许族中 $2$ 分裂，因为 $d\equiv7\pmod8$。此外 $p$ 与 $q_1$ 互素：$q_0$ 的奇素除子满足 $d\equiv-1$ 模每个这样的除子，故二次互反律对它们给出 $(p/d)=1$，而 $q_1$ 与 $q_0$ 有相同的素除子。在位群上令 $P(\tau)=-p\tau$。对奇 $e$，配对点是 $P^e(\tau)$。称 $(\tau,e)$ 为短对，若 $e$ 为正奇数、$2e<\ell_0$，且 $\tau$ 与 $P^e\tau$ 都属于 $\Phi_b$。不同的短对有不相交的端点，这里的端点可指任一端。一个起点处的两个不同指数会在 $\Phi_b$ 中给出被禁止的幂 $0,e,e'$ 处的三个成员。两个终止于同一点且 $e<e'$ 的对，从较长那个对的起点看，会在幂 $0,e'-e,e'$ 处给出三个。当指数相等时起点重合，因为 $P$ 是置换。若某个端点同时是起点，就会有幂 $0,e,e+e'$ 处的三个成员，且 $e+e'<\ell_0$。同样的论证排除环（取 $e'=e$）。稀疏性的每次使用都有效，因为 $P^i=(-1)^i p^i$，且符号可独立选取。

对每个起点取 $j_\tau=\lfloor\ell_\tau/p^e\rfloor$ 份其配对；别处令 $j_\tau=0$。令 $\nu'$ 记录每个起点处的 $p^ej_\tau$ 个次数，$\nu''$ 记录其端点处的 $j_\tau$。它们之和至多为 $\ell$：起点的界由取整得到，而 $j_\tau\le 2b/p\le b\le\ell_{P^e\tau}$。不相交性防止重复计费。惰性耦合计算的唯一性条件成立：若奇竞争指数 $a\le e$ 具有相同端点且从选定起点出发，它本身就会是一个短对。于是六份给出一个见证，其赋值至多为 $\gamma(|\nu'|+|\nu''|)-\sum j_\tau-V(\nu')-V(\nu'')$。对其余六份，在 $\mu=\ell-\nu'-\nu''$ 处使用 (A.1)。在不相交变量块中相乘会相加赋值。每个位处的阶乘修正至多为 $3(1+\log_2(2b))$：在多项式系数的勒让德数字和公式中，其三个正数字和项各自除以 $p-1$ 后至多为 $\ell_\tau\le2b$ 的位数。

为支付该修正，令 $w=a/x_1$、$n_0=\lceil\ell_0/2\rceil$。在惰性素数处 $\sum_{e\ge1,\ e\ {\rm odd}}p^{-e}=p/(p^2-1)=\gamma$，故


$$
\gamma\sum_\tau\kappa_\tau-S_p
 =\sum_\tau\sum_{e\ {\rm odd},\,e>0}
                 \min(\kappa_\tau p^{-e},\kappa_{P^e\tau}).
$$

对 $e<n_0$，给定位置处的所有项至多为 $w$，可能例外的是其唯一短对，其贡献至多为 $j_\tau+1$。剩余的几何尾项至多为 $2b p^{-n_0}\le2b/(kp)$。最后一个不等式用到 $\ell_0>27s$、$2^s=m^{22}\ge x^{11}$ 与 $k\le 4x^5$，故最终 $p^{n_0-1}\ge k$。每个位处减去 $j_\tau$ 后的总超出量（含阶乘修正）至多为


$$
\gamma x^{42}+3(1+\log_2(2b))+1+n_0 w+2b/(kp).
$$

前四项合起来是 $o(b/(kp))$，且对 $p\le k$ 一致：用到 $k^2=O(x^{10})$、$n_0=O(\log x)$，以及 $x_1$ 关于 $x^{\eta/6}$、$b$ 关于 $x^\eta$ 的指数增长。该显示式至多为 $\lfloor h/p\rfloor\le v(B_\tau)$（对一切充分大的 $x$）。这就对小的惰性素数一致地证明十二份界 $S_p+\sum v(B_\tau)-V(\ell)$。


**大惰性素数.** 现在 $p>k$。我们使用框架在该素数处的整分解：每个变量（至多差一个单位 $s$）都是整线性组合 $sz_\tau=\sum_i a_{\tau i}L_i(z)$。对规范化紧框架 $u_i$（具有整元素，且 $L_i=s u_i^\dagger z$），在所选嵌入中取 $a_{\tau i}=c_i u_{i,\tau}$ 即得。级数 $G_\tau=\sum_i a_{\tau i}y(L_i)$ 以 $sz_\tau$ 开头。于是 $(\prod_\tau G_\tau^{\mu_\tau})\Theta$ 具有系数 $s^{|\mu|}$，位于多重次数 $\mu$ 处。这以一份加五个常数项提供任何赋值零的剩余次数。

在每个位处使用指数一的耦合。耦合计算中的唯一性由 $P$ 的双射性得到。取


$$
i_\tau=\left\lfloor (\ell_\tau-h)_+/p\right\rfloor,\qquad
 j_\tau=\min(i_\tau,\ell_{P\tau}).
$$

由于 $\ell_\tau\le2b$ 且 $p>k$，有 $i_\tau\le h$。在位 $t$ 处用到的次数为 $p j_t+j_{P^{-1}t}\le(\ell_t-h)_++\min(h,\ell_t)=\ell_t$。附录 A.3 对前六份给出至多 $-\sum j_\tau$ 的赋值。上一段中的单位系数构造填补剩余部分。对 $r=(\ell_\tau-h)_+$ 有 $\ell_\tau!\mid r! B_\tau$，且 $v(r!)=i_\tau+v(i_\tau!)$。又有 $i_\tau!\mid h!\mid B_\tau$，后者由 $\binom{r+h}{h}$ 的整性得到。因此 $v(\ell_\tau!)-i_\tau\le 2v(B_\tau)$。由于最终 $h\ge x^{42}$，故 $r\le\kappa_\tau$，从而


$$
i_\tau-j_\tau\le(\kappa_\tau/p-\kappa_{P\tau})_+ .
$$

对这一最后的界求和，消耗至多 $e=1$ 时的 $S_p$ 份额。这就证明界 $S_p+2\sum v(B_\tau)-V(\ell)$ 对一切惰性的 $p>k$ 一致成立。


**局部推导的输入.** 综合起来，这些计算在定理 3.1 的尺度上给出每个素数的指定次数系数见证。单曲线的形式参数与 theta 整性恒等式必须在指定的规范化下成立，且所需的框架必须存在，具有整系数、单位行，并在惰性素数处具有整分解与规范化耦合计算。过渡到整截面以及四块检验形式配对仍需要它们的算术实现。


## B 有限特征矩中的因子 2

第 10.4 节中到好类型的投影使用未规范化的和 $\sum_{g\in G}|\psi_U^\natural(g)|^2\le2$。这个小常数在关于所选位点及其共轭之积的积分之后仍然保留。我们给出从框架核的估计到这一有限和的推导，并明确写出关于该核的假设。

设 $G_{\rm loc}$ 为半局部代数上的酉群，$K$ 为其整子群，$K_M$ 为其主同余子群，$\mu$ 为填充数据的 Haar 测度。特征 $\chi_M$ 在 $U K_M$ 之外以零延拓，其中 $U$ 是 $G_{\rm loc}$ 的整个 Bessel 幂幺子群。在 $K$ 上，支撑限制为 $(U\cap K)K_M$。它在右 $K_M$-陪集上为常值，模至多为 1，且在 $K_M$ 上等于 1。对紧开的中间群 $K_M\subset Z\subset K$，置


$$
a_Z(x)=\int_Z\chi_M(yxy^{-1})\,d\mu(y),\quad
 R_Z=\frac{\mu(Z)\mu(K_M)}{u_F^2},\quad h_F=\varrho+1,
$$

其中 $u_F>0$ 是填充的幂幺质量，$h_F$ 是其框架参数。由正规性，在 $K_M$ 上该积分等于 $\mu(Z)$。

下面是补集上所用的精确核估计。在尺度一的规范下，设 $P_Z(x)$ 为具有空头的零层框架相关的非负强函数，并设 $W_Z(x)$ 为其加权平方积。它们是填充的函数 `formMajorant` 与 `weightedSquareProduct`。以下四条几何输入指定 F5 的剩余部分。

- 配对核估计给出 $|a_Z(x)|^2\le u_F^2 P_Z(x)$。

- 在活跃点 $y$ 处与每个框架指标 $i$ 处，稳定积之集的体积至多为其中某个元素 $c$ 的模，而 $c$ 在半局部代数中为整且可逆。若每个这样的集合都含有逆为整的元素 $c$，则框架重构使 $(x-1)/M$ 成为整矩阵。这里比较采用的是尺度一规范，其中矩阵大小的每个界都表现为整性。

- 若 $x$ 处的每个活跃点都有某个指标，使其稳定积体积至多为 $e<1$，则该零层强函数满足 $P_Z(x)^2\le e^{2s_F}W_Z(x)$，其中 $s_F$ 是填充的体积指数。

- 对可测的 $0\le F\le P_Z$，若它在支撑该强函数的位置上满足 $F(x)^2\le e^{2s_F}W_Z(x)$，则二进分母壳层估计为


$$
\int F\,d\mu\le e^v R_Z\,2^{10^9h_F^4}
       \qquad(v+10^8h_F^4\le k,\;v\in\mathbb N).
$$

这里，壳层按各元素的分母理想之指数的以二为底对数的上取整，将 $(x-1)/M$ 各元素的分母理想分组。此断言中的秩 $k$ 是填充形状中的秩。


这些输入是对特定的大格及其规范化测度所必需的。下面的计算由它们导出补集上的积分，并说明用去了多少秩余量来吸收其损失。

设 $Q\ge2$，且每个在代数中可逆而逆非整的整元素 $c$ 的模至多为 $Q^{-1}$。这里总可以取 $Q=2$。事实上，乘以 $c$ 把整数环 $R$ 映到真有限指数理想 $cR$，而其模等于 $[R:cR]^{-1}$。若 $x\notin K_M$，且某个活跃点处的每个稳定积集之体积都大于 $Q^{-1}$，则第二条输入中的见证 $c$ 就全都具有整的逆。于是 $(x-1)/M$ 将是整的，而在幺模整模型中这使 $x$ 属于 $K_M$。因此第三条输入在补集上适用。置 $F=\mathbf1_{K_M^c}P_Z$，$B=10^9h_F^4$，$v=t+B$。在 $t+2B\le k$ 下，最后一条输入给出


$$
\int_{K_M^c}P_Z\,d\mu\le Q^{-t}(2/Q)^B R_Z\le Q^{-t}R_Z .
$$

利用补集上的第一条输入与 $K_M$ 上的精确被积函数，得到


$$
\int |a_Z(x)|^2\,d\mu(x)
 \le\mu(Z)^2\mu(K_M)+Q^{-t}R_Zu_F^2
 =\mu(Z)\mu(K_M)(\mu(Z)+Q^{-t}).
$$


取 $Z=K$、$Q=2$、$t=h_F$。填充秩条件为 $h_F+2\cdot10^9 h_F^4\le k$，而针对所选位点的局部体积估计为 $\mu(K)\ge2^{-h_F}$。因此括号内的量至多为 $2\mu(K)$。选取有限约化元素的提升 $s_g$。陪集 $s_gK_M$ 两两不交。在每一个陪集上，$a_K$ 为常值且等于 $\mu(K)\psi_U^\natural(g)$：共轭特征的积分就是有限商上的均匀共轭平均。每个陪集都有相同的正体积。对它们的积分求和并除以 $\mu(K)^2\mu(K_M)$，即证得 (10.11)。一次性使用整个乘积则给出单一的因子 2。


### B.1 从框架恢复位置的整性


我们证明附录 B 第二条输入中的稳定积断言与重构断言。论证在所选有限位点的整个乘积上进行。设 $A=\prod_v A_v$ 为这些局部域之积，$R=\prod_v\mathcal O_v$，并以 $\operatorname{vol}(R)=1$ 规范化加法测度。记 $L$ 为局部厄米特空间的坐标 $R$-格，$h$ 为其形式，对第二个变量线性。该形式在 $L$ 上是整的且幺模的。记 $E_i=\sum_{a<i} A e_a$ 为其迷向框架旗，其中 $0\le i\le\varrho$，并记 $Y_i=E_i^\perp/E_i$。Bessel 幂幺群 $U$ 保持该旗，将 $e_i$ 模 $E_i$ 固定，并在 $Y_{\varrho}$ 上作为恒等作用。它们就是定义的上单位三角矩阵的对角块。设 $K$ 为 $L$ 的稳定化子，$K_M$ 为其在 $L/ML$ 上的核。层次 $M$ 是整的，被对合固定，且在每个因子中非零。

对 $g,g'=gx$ 与 $w\in E_i^\perp$，称 $w'$ 为匹配提升，如果


$$
w'-w\in E_i,\qquad g^{-1}w\in L,\qquad
  g'^{-1}w'-g^{-1}w\in ML .
$$

令 $I_i$ 为值 $h(e_i,w)$ 的集合，其中 $w$ 取遍存在此类提升的向量。在活跃点处存在 $u,v\in U$，使得


$$
C=ug\in K,\qquad C'=vg'\in K,\qquad C^{-1}C'\in K_M .
 \tag{*}
$$

事实上，$y$ 处的有限 Bessel 向量的坐标为 $\chi_M(yc^{-1})$，由 $c\in Z/K_M$ 编号。$g,g'$ 处非零的内积给出一个坐标，其中两项均非零。其支撑为 $U K_M$，故可选择 $u,v$ 使得 $ugc^{-1},vg'c^{-1}\in K_M$；再利用 $c\in K$ 与正规性即可。


**命题 B.1.** 在每个活跃点处，$I_i=c_iR$，其中 $c_i\in R\cap A^\times$；其深度为 $[R:I_i]$。若每个 $I_i$ 的指数都为 1，则 $x\in K_M$。


**证明.** 考察对 $(w,w')$：若 $w\in E_i^\perp$ 且 $w'-w\in E_i$，则它们构成一个 $A$-子空间。将它与 $L\oplus L$ 在如下可逆线性映射下的原像相交：


$$
(w,w')\longmapsto (g^{-1}w,M^{-1}(g'^{-1}w'-g^{-1}w)).
$$

该交集是这个子空间中的满格：在每个 DVR 上，可将一组基清去分母，而有限自由模的子模是有限生成的。它在 $(w,w')\mapsto h(e_i,w)$ 下的像是每个因子中的满分式理想，因为 $(e_i^*,e_i^*)$ 的像为 1，其中 $e_i^*$ 为双曲对偶。于是对逐分量非零的生成元有 $I_i=c_iR$。置 $f=u^{-1}e_i$，$f'=v^{-1}e_i$。它们给出 $e_i$ 模 $E_i$ 的代表，且 $g^{-1}f=C^{-1}e_i$、$g'^{-1}f'=C'^{-1}e_i$ 都属于 $L$。对 $w\perp E_i$（满足 $g^{-1}w\in L$），有 $h(e_i,w)=h(g^{-1}f,g^{-1}w)\in R$。这给出 $I_i\subset R$。其倒数体积（按定义即深度）就是它的指数。

现设 $I_i=R$ 对所有 $i$ 成立。我们用关于 $i$ 的降序归纳法证明：每个 $w\in E_i^\perp$（满足 $g^{-1}w\in L$）都有匹配提升。对 $i=\varrho$，取 $w'=v^{-1}u w$。它的类与 $w$ 一致，这由其在 $Y_{\varrho}$ 上的作用得到。此外 $g'^{-1}w'=C'^{-1}C g^{-1}w$，它与 $g^{-1}w$ 同余（由 $(*)$）。

对归纳步，选取 $z\in E_i^\perp$ 及其匹配提升 $z'$，其中 $h(e_i,z)=1$。置 $\alpha=h(e_i,w)\in R$，$w_0=w-\alpha z$。则 $w_0\perp E_{i+1}$ 且 $g^{-1}w_0\in L$。由归纳假设，它有匹配提升 $w_0'$（模 $E_{i+1}$）。写 $w_0'-w_0=\mu e_i+t$，其中 $t\in E_i$。于是


$$
\mu=h(z',w_0')-h(z,w_0)\in MR.
$$

事实上 $z'-z\in E_i$，$w_0'\perp E_i$，且 $h(z,e_i)=1$。两个配对模 $M$ 同余，只需分别施加 $g'^{-1}$ 与 $g^{-1}$，因为两对向量都是整的且模 $ML$ 同余。现在 $w'=\alpha z'+w_0'-\mu f'$ 与 $w$ 模 $E_i$ 同类，而被减去的项模 $ML$ 为零（在施加 $g'^{-1}$ 之后）。这证明了归纳步。当 $i=0$ 时，$w$ 的唯一提升就是 $w$ 本身。取 $w$ 为 $g$ 的各列，得到 $(x^{-1}-1)L\subset ML$。取厄米特伴随并利用幺模性，同样得到 $(x-1)L\subset ML$。故 $x\in K_M$。∎


特别地，当 $x\notin K_M$ 时，每个活跃点都有某个 $i$ 使得 $\operatorname{vol}(I_i)\le 1/2$。更精确地说，体积为 $\prod_v q_v^{-v(c_{i,v})}$，其中 $q_v$ 是剩余基数，故此处可把 $1/2$ 换成 $(\min_v q_v)^{-1}$。这就对所陈述的有限幺模模型建立了第二条几何输入。把这一深度转化为体积节省的高次幂，仍需其余输入中的相关估计与积分估计。


**零层配对及其规范化.** 设 $\eta$ 为 $U$ 上的 Haar 测度，$u_F=\eta(U\cap K_M)$，$d\dot y$ 为 $U\backslash G_{\rm loc}$ 上的商测度，规范化为 $d\mu=d\eta\,d\dot y$。记 $V_c(y)=\chi_M(yc^{-1})$（$K_Mc\in K_M\backslash Z$），并记 $H_x(y)=\sum_c\overline{V_c(y)}V_c(yx)$。则


$$
a_Z(x)=u_F\int_{U\backslash G_{\rm loc}} H_x(y)\,d\dot y .
$$

事实上，若 $u y\in K_Mc$，则 $c$ 处的两个坐标具有公共相位 $\chi_M(u^{-1})$。将第一个共轭后，它们的乘积等于 $\chi_M((uy)x(uy)^{-1})$，这由右 $K_M$-不变性得到。对固定的 $y,c$，这样的 $u$ 之集为空，或是 $U\cap K_M$ 在 $U$ 中的一个右陪集。在后一情形其测度为 $u_F$，因为 $U$ 是幺模的。若该集为空，则 $V_c(y)=0$。按这些陪集将 $\{u:uy\in Z\}$ 分划，并应用商积分公式，即得该恒等式。所有坐标有界，且模 $U$ 具有紧支撑。在填充的框架积分坐标下，设 $d\theta_0$ 为首层测度，$d\theta_{>0}$ 为其余各层的测度，于是 $\dot y$ 由 $y'\sigma$ 表示，其测度为 $d\theta_{>0}(y')d\theta_0(\sigma)$（作用于 $U$-不变被积函数）。在零层处两个头重合，因此强函数的定义读作


$$
P_Z(x)=
 \left(\int\left|\int H_x(y'\sigma)\,d\theta_{>0}(y')\right|
                  \,d\theta_0(\sigma)\right)^2 .
$$

现在三角不等式给出 $|a_Z(x)|^2\le u_F^2 P_Z(x)$，即附录 B 的第一条输入；对这些规范化的层测度，其系数为 1。


**计数分母理想.** 记 $n=\varrho+1$，$H=2^j$ 为二进高度，$j\ge0$。矩阵 $D$ 在 $A$ 上的分母理想为 $J=\{c\in R:cD\text{ is integral}\}$。它由元素 $d\in R\cap A^\times$ 生成；在每个分量上它是一致化子的幂，指数为矩阵各元素极点阶与零中之最大者。取 $D=(x-1)/M$。每个 $x$ 都属于满足 $H\ge [R:J]$ 的最小二进高度所对应的壳层，而尺度 $\bar d d$ 使 $(\bar d d)D$ 为整。该尺度在对合下不变，其加法模为 $[R:J]^{-2}$，因为对合保持 $R$ 的测度，并把理想映为指数相同的理想。因此该区域至多付出代价 $2 H^2$（在规范 $2/|\bar d d|$ 下）。

对所选位点与所有充分大的截断，这样的理想至多有 $2H$ 个。事实上局部因子至多有 $4f$ 个，因为它们位于两个有理素数 $p_0,p_1$ 之上且 $[E:\mathbb Q]=2f$；任何所选子乘积都满足同样的界。每个 $q_v\ge b^{10}$。因此


$$
\sum_{0<[R:J]<\infty}[R:J]^{-1}
   =\prod_v(1-q_v^{-1})^{-1}
   \le \exp(8f b^{-10})\le 2.
$$

对数界用到 $-\log(1-s)\le2s$（$0\le s\le 1/2$）。最后一个不等式最终由 $f\le q_1\le x^{12}$ 与定理 3.1 的尺度得到。指数至多为 $H$ 的每个理想都至少贡献 $1/H$。这给出所需的覆盖计数，而且是以 $2H$ 代替 $2H^{9n}$。


**有限商只需要整群中的位置.** (10.11) 中的矩是 $K/K_M$ 上的和，故把外层积分限制到 $x\in K$。在这一区域，旗恢复的更强形式给出对 $J$ 求和所需的衰减。记 $J(x)=\{c\in R:c(x-1)/M\text{ is integral}\}$，$N(x)=[R:J(x)]$。每个所选位点在其层次素数上非分歧：两个层次素数都与导子 $q_1d$ 互素，该导子来自包含 $E$ 的分圆域。于是 $M=p_0p_1$ 在每个局部因子中的赋值为 1。由于 $x$ 是整的，局部分母理想或者是整个赋值环，或者是其极大理想。后一情形恰好发生在 $x$ 在该分量处的约化与单位元不同时。

按各因子在对合下的轨道分解 $R$。对每个轨道 $o$（它对 $N(x)$ 有贡献），记 $q_o$ 为其中任一成员的剩余基数。它与成员的选择无关。该轨道的贡献至多为 $q_o^2$（贡献对象为 $N(x)$）。在每个活跃对处，假设 $(*)$ 投影到每个轨道。定义 $I_i$ 的匹配条件在这些轨道上逐分量给出，故 $I_i$ 是相应理想 $I_{i,o}$ 的乘积。若 $x$ 模 $M$ 在轨道 $o$ 上与单位元不同，则在该处应用前一个命题，得到某个 $i$ 满足 $[R_o:I_{i,o}]\ge q_o$。在各贡献轨道上相乘得到


$$
\prod_{i<\varrho}[R:I_i]\ge\prod_{o\text{ contributing}}q_o
       \ge N(x)^{1/2}.
$$

于是，当 $\varrho>0$ 时，某个指数的深度至少为 $N(x)^{1/(2\varrho)}$。当 $\varrho=0$ 时，最高商处的归纳已蕴含：只要配对活跃，就有 $x\in K_M$。

为精确起见，我们把剩余的分析估计孤立到单个壳层上。对 $H=2^j$，设 $S_H$ 为上面引入的分母壳层。这里所用的规范化单框架界是：若 $F$ 非负、支撑在 $S_H$ 中，并在该处满足 $F^2\le t^2 W_Z$，则


$$
\int F\,d\mu\ \le\
    t\,R_Z\,2^{2\cdot10^6 n^3+1287n} H^{10^5 n^2}.
 \tag{**}
$$

只需对由 $P_Z$ 控制、且支撑在框架相关的位置上的函数施加这一陈述。这个不等式是一条解析输入。附录 B 的第三条几何输入同样如此：它给出加权逐点增益 $P_Z^2\le e^{2s_F} W_Z$，只要每个活跃框架的深度至少为 $e^{-1}$。下文不需要关于 $K$ 之外位置处深向量的任何估计。

取 $Z=K$ 与 $F=\mathbf 1_{K\cap S_H}P_K$（$H\ge2$）。在该壳层上 $N(x)\ge\sqrt H$：当 $H=2$ 时这由 $N(x)>1$ 的整性得到；当 $H\ge4$ 时这由 $N(x)>H/2$ 得到。前面的乘积估计允许取 $e=H^{-1/(4\varrho)}$。于是由 $(**)$（取 $t=e^{s_F}$）得到


$$
\int_{K\setminus K_M}P_K\,d\mu\le
 R_K\,2^{2\cdot10^6n^3+1287n}
    \sum_{j\ge1}2^{-j(s_F/(4\varrho)-10^5 n^2)} .
$$

该几何级数足以抵偿其前因子。事实上，若大格数据的块参数为 $m_0+1$，则起始坐标秩为 $k-2m_0-3$，去掉两个各为秩 $2m_0+4$ 的块，指数再减去 $3n+m_0+2$。于是 $s_F=k-7m_0-3n-13$，其中 $m_0<9n$。由于 $k\ge n+2\cdot10^9 n^4$，这给出 $s_F\ge10^9 n^4$。记 $A_0=s_F/(4\varrho)-10^5 n^2$。利用 $\varrho<n$ 得到 $A_0\ge 2\cdot10^6n^3+1288n+1$。该和至多为 $2^{1-A_0}$，故所显示的积分至多为 $2^{-n}R_K$。现在零层配对与 $K_M$ 上的精确值给出


$$
\int_K |a_K|^2\,d\mu\le
  \mu(K)\mu(K_M)\bigl(\mu(K)+2^{-n}\bigr).
$$

利用附录 B 中的规范化体积界 $\mu(K)\ge2^{-n}$，除以 $\mu(K)^2\mu(K_M)$ 即得 (10.11)。这就从加权逐点增益、单壳层积分界 $(**)$ 以及指定的测度规范化证明了有限商归约。其他用到整个局部群上积分的地方，需要它们自己在 $K$ 之外的估计。


## C 比较不同实形式上的好空间


设 $V_s,V_{s'}$ 是秩为 $r$ 的厄米特空间 $Y_0,W_j$ 中带有指定有限框架的两个。这些框架将它们的有理阿代尔点群及其主层次 $K$ 等同起来。它们有公共的加倍 Harish–Chandra 参数 $l$，而实符号差 $s,s'$ 可能不同。记 $M_s$ 为型为 $l$、层次为 $K$ 的形式空间，$e_0$ 为好投影算子，$M_s^g=e_0M_s$。这里所用的 Hecke 代数 $\mathcal H$ 由远离所选位点的球算子组成，它们同时作用在不同的空间上。对其元素，所期望的等式是


$$
\operatorname{tr}(T\mid M_s^g)=\operatorname{tr}(T\mid M_{s'}^g)
  \qquad(T\in\mathcal H). \tag{C.1}
$$

我们在下文指定的几何输入下导出它。扩散论证需要 $T=1$（在 $j=m$ 处）。链行列式还需要在每个 $j$ 处有公共的 Hecke 算子。


### C.1 由标号得到尖点分量

在所选分裂位点处，主层次是到有限群之积 $G_w=\mathrm{GL}_r(k_w)$ 上约化映射的核。好幂等元为 $e_0=\sum_c e_c$，其中 $c$ 遍历好元组，$e_c$ 是它们各自的特征幂等元之张量积。每个好元组都有一个本原的 $r$ 次标号，位于第一个层次素数之上的某个 $w$ 处。它在 $\mathbb F_{q^r}$（$q=|k_w|$）中的根生成 $\mathbb F_{q^r}^{\times}$。在与特征群的所选等同下，这给出一个阶为 $q^r-1$ 的特征。其 Frobenius 轨道长度为 $r$，因为 $0<q^h-1<q^r-1$，其中 $0<h<r$。于是该标号的不可约因子指标化 Green 尖点特征 $\chi$，它属于 $G_w$，对应于这个 $r$ 次轨道与单格分拆 [11]。

也可以从标号的多项式定义读出不变重数。在 Hall 代数中，令 $*$ 为抛物诱导，$\mathbf{u}$ 为常函数，$\mu$ 为其 $*$-逆，$\beta$ 为所选乘法特征在带重数的特征值上的和。对不可约标号，Green 函数（相差一个符号）是秩 $r$ 部分，取自 $C=(\beta\mu)*\mathbf{u}$，其中 $\beta\mu$ 为逐点乘积。由有限 Mackey 公式（按稳定子空间与第一个块的交以及它在商中的像对其进行分划），块平均 $\delta$ 与 $*$ 相容。由于 $\delta\mathbf{u}=\mathbf{u}\otimes\mathbf{u}$，有 $\delta\mu=\mu\otimes\mu$。该特征值和在块扩张上为常值，并等于其在各对角块上的和。因此


$$
\delta(\beta\mu)=(\beta\mu)\otimes\mu+\mu\otimes(\beta\mu),
 \qquad \delta C=C\otimes 1+1\otimes C,
$$

其中 $1$ 支撑在秩零处。取两个正秩的单位对角块，即得它们根上的平均为零。该特征的这个平均就是不变子空间的维数。

下面是迹比较所需的消失性。设 $N$ 为真坐标极大抛物子群的幂幺根，并设 $\pi$ 承载 $\chi$。由尖点性，平均算子 $|N|^{-1}\sum_{u\in N}\pi(u)$ 投影到 $\pi^N=0$。在左、右相乘并取迹，给出 $\sum_{u\in N}\chi(aub)=0$，对每个 $a,b\in G_w$ 成立。中心幂等元的系数为 $\chi(1)\overline{\chi(g)}/|G_w|$。它们在这些平移上的和同样为零。映射 $Z\mapsto 1+pZ(1-p)$（其中 $p$ 是到所选坐标子空间的投影）以常数的纤维大小覆盖 $N$，故对所有矩阵 $Z$ 求和得到同样的消失性。在 $e_c$ 中，其余有限因子在此求和过程中保持不变。

通过约化的一个截面提升该元组幂等元，并与 $\mathbf 1_K$ 卷积。在标准极大紧子群上，这个函数是 $e_c$ 的系数函数在约化处的取值：恰有该约化的所选提升有贡献。在紧子群之外它为零。右乘 $N$ 的局部整提升仍停留在同一个紧陪集中。于是，定义 $w$ 处尖点性的所有局部根和都为零。左乘以 $T$ 的群代数代表保持这些和。这就对 $T e_c$ 的有限检验函数证明了局部假设。


### C.2 用两个局部条件比较迹

为清楚起见，论证的几何分支对这些空间的核与 Haar 规范化使用以下输入。它们是当前重构的假设。

- 对任一符号差，在公共的紧开层次 $K'$ 处，$l$ 的核具有 $10r^5$ 阶的尖点衰减；对保层次的检验函数，收敛的预迹展开为 $\operatorname{vol}(K')\operatorname{tr}=\sum_R I_s(R)$。这里 $I_s(R)$ 是有理元素的特征多项式 $R\in E[X]$ 的贡献。这些展开对不可约的 $R$ 成为类轨道积分，并且在按一步对数范数增量加权后，循环三核积分仍绝对可积。

- 对互素的非常数局部因子，支撑在其乘积的特征多项式纤维上的共轭不变分布会消灭在分裂位点处根和为零的检验函数。这就是局部抛物下降步骤。

- 对在每个无限位处所有根都在单位圆上的不可约 $R$，每个椭圆类积分分解为一个有限因子与若干实轨道积分之积。在总符号积固定为 $1$ 的前提下改变附着于特征线的符号，给出保持有限因子的、相应框架类之间的双射。对紧环面上的正则 $z=(z_i)$，实核满足


$$
(-1)^{n_+n_-}\sum_{\sigma\in S_r} O_s(z\circ\sigma)
 =|S_{n_+}\times S_{n_-}|\,\overline{\chi_{l,\mathrm{cpt}}(z)}.
$$

这里 $n_+,n_-$ 计数两种符号，$O_s$ 使用 $l$ 的形式次数规范化的离散序列核，而右端使用该位点处紧形式上的最低 $K$-型。


第 C.5 节对刚构造的分裂检验函数证明 (ii)。其余假设涉及阿代尔商上所指的核，包括 (iii) 中的有限中心化子测度。

设该有限检验函数在 $w$ 处是尖点的，且其在某个辅助位点处的支撑由这样的整矩阵组成：零是约化特征多项式的单根。后一条件排除真幂 $R=Q^h$（$h>1$）：若首一 $Q$ 使 $Q^h$ 为整，则由整闭性其系数为整，而它的约化会给出重数被 $h$ 整除的零。支撑中每个剩余的可约 $R$ 都在 $E$ 上有两个互素的非常数因子，它们通过分划其准素因子得到。它们在完备化上仍互素。由 $I_s(R)$ 定义的检验函数上的泛函在变量替换下共轭不变，且支撑在该纤维上。故 (ii) 将其消灭。

对不可约的 $R$，若某个无限位点处有根 $z$（$|z|\ne1$），就取定之。在该处对角化有理代表元 $\gamma$，取其左特征行 $v$（对应 $z$），并置 $h(x)=\log\|vx\|$。则 $h(\gamma x)=h(x)+\ell$，其中 $\ell=\log|z|$。中心化子缩放该特征行，故 $h$ 的差在其作用下下降。记 $p$ 为无穷处的卷积幂等核。在 $p*p*p$ 的轨道积分的展开三重积分中，$h$ 从 $x$ 到 $\gamma x$ 的三次相继增量之和为 $\ell$。由循环旋转，它们的积分相等。利用 $p*p=p$ 合并前两个核，前两个增量之和的积分等于第一个增量单独的积分。因此第二个积分为零。假设 (i) 使这些积分合法，并表明在按类求和后 $\ell I_s(R)=0$。

在椭圆情形，对每个无限位点处根的各种排列求和 (iii)。对固定的符号差，给定类的特征线符号在每个位点出现 $|S_{n_+}\times S_{n_-}|$ 次。这些重数消去实轨道公式中的相同因子。该域有偶数 $f$ 个无限位点，故总符号 $(-1)^{fn_+n_-}$ 为 $1$。由同样理由，在所有位点处对符号差作任何重排，总符号积都为 $1$。与 (iii) 中全正符号差的情形匹配，只剩下一个公共的有限和 $C(R)$，并且


$$
I_s(R)=C(R)\prod_{v\mid\infty}\overline{\chi_{l_v,\mathrm{cpt}}(z_v)}
       =I_{s'}(R).
$$

对 $R$ 求和并消去公共的正体积，即证得两位点迹比较。

这里对数据的假设是定量的。该域包含 $\mu_{5040}$，因为在其分圆构造中 $5040\mid18480\cdot3\mid q_1$。塔指数为正，这给出 $f$ 的奇偶性。容许秩给出 $r\ge2$。在每个无限位点处，各 $l_i$ 两两不同，且同余于 $r-1\pmod2$。对符号相反的指标，两种符号差下都有 $|l_i-l_j|\ge2(500r^3+10r^5)$。这由容许行中的间隙得到：在 $Y_0$ 处使用初始网格间隙；在 $W_j$ 处，两组未加倍参数位于割 $-\mathrm{liftWeight}_j$ 的两侧，且每侧都有指定的半间隙。(i) 中所用的阶 $10r^5$ 至少为 $13r^3$。有限框架、主层次与参数在两种应用中相同。


### C.3 消去辅助局部条件

取定群代数代表 $a$，它表示 $T e_c$。选取分裂位点 $v$，使它远离 $w,\bar w$、层次的有限支撑，以及 $a$ 中出现的有限多个元素的所有非整分量。分裂位点有无限多个。在 $v$ 处把 $K$ 截断为稳定化子 $J$ 的原像，该稳定化子在 $\mathrm{GL}_r(\mathbb F_q)$ 中固定第一条坐标线。记 $E_0$ 为在整个局部紧子群上的平均，$A$ 为 $a$ 中远离 $v$ 的部分在这个更细层次上的作用。在 $E_0$ 的像上，$A$ 恰好就是 $a$ 原来的作用，因为被去掉的分量都是整的。令 $P,Q$ 表示 $\operatorname{diag}(\varpi,1,\ldots,1)$ 及其逆在层次 $J$ 处的未规范化双陪集算子。它们与 $A$ 交换，且 $Q=P^*$，因为互逆的双陪集具有相同的次数 $q^{r-1}$。

下面是局部计数。$P$ 的右陪集由线性型 $\xi$ 编号，其中 $\xi(e_1)=1$；$Q$ 的右陪集则由第一个坐标为 $1$ 的列编号。代表元分别是：把单位矩阵的第一行替换为 $\xi$ 所得矩阵的逆提升乘以对角矩阵；以及对角矩阵之逆乘以把单位矩阵的第一列替换为该列所得矩阵的提升。相乘时两个对角矩阵相消。对固定的 $\xi$，所得列 $z$ 恰好遍历满足 $\xi(z)=1$ 的列一次，因为行矩阵的第一行就是 $\xi$。对 $J$-不动向量 $u$ 所得的平移只依赖于 $z$ 所在的直线；记之为 $u_z$。当 $z=e_1$ 时计数为 $q^{r-1}$；当为 $e_1$ 的其他倍数时计数为零；当 $z$ 不在第一条线上时，由两个独立的仿射方程，计数为 $q^{r-2}$。由于 $\sum_{z\ne0}u_z=(q^r-1)E_0u$，我们得到


$$
PP^*u=q^{r-2}\{u+(q^r-1)E_0u\}. \tag{C.2}
$$

$P$ 的正幂支撑在约化为块形式 $\left(\begin{smallmatrix}0&*\\0&B\end{smallmatrix}\right)$（$B$ 可逆）的矩阵上。乘积与右乘 $J$ 都保持该形状，故零是单根。把位点 $v$ 从 $a$ 中去掉并在该处截断，保持了 $w$ 处的根和：在 $v$ 处局部地，$a$ 中所有平移都是整的；而在 $w$ 处，最后一个因子具有上面证明的消失性。等价地，被去掉的检验函数在截断前沿 $v$ 分量是常值的，而截断在该处加入独立的 $J$ 指示函数。左卷积对每个正幂都保持该消失性。因此两位点结果使两个细层次空间上的 $\operatorname{tr}(A^hP^j)$ 对一切 $h,j\ge1$ 相等。

为恢复 $\operatorname{tr}(AE_0)$，固定 $j$ 并分解为 $A$ 的广义特征空间。在 $\alpha$-空间上，$A^hP^j$ 的迹等于 $\alpha^h\operatorname{tr} P^j$，因为 $P$ 与幂零部分交换。对两种作用之非零特征值的并集，矩阵 $(\alpha^h)_{1\le h\le N}$ 由 Vandermonde 行列式可逆，其中 $N$ 是此类特征值的个数。于是 $P$ 的正幂和在每个非零 $\alpha$-空间上一致。式 (C.2) 使 $P$ 在该处可逆。由同样的 Vandermonde 论证，正幂和确定其非零特征值的带重数多重集。在这个空间 $B_\alpha$ 上，在 (C.2) 中取行列式得到


$$
|\det(P\mid B_\alpha)|^2
  =(q^{r-2})^{\dim B_\alpha}(q^r)^{\operatorname{rank}(E_0\mid B_\alpha)} .
$$

$P$ 与 $P^*$ 都保持 $B_\alpha$，故其限制仍具有所述的伴随。公共的维数与行列式确定了秩。对 $\alpha\operatorname{rank}(E_0\mid B_\alpha)$ 求和给出所需的旧层次迹；$\alpha=0$ 的贡献为零。这就消去了 $T e_c$ 的第二个位点假设。最后，$\operatorname{tr}(T\mid M_s^g)=\operatorname{tr}(Te_0\mid M_s)$，因为 $T$ 保持幂等元的像。对 $c$ 求和即得 (C.1)。


### C.4 比较的两种用途

取 $T=1$ 给出 $\dim M_s^g=\dim M_{s'}^g=d_T$，前提是其中一个空间为 $Y_0$。对 $T$ 的每个幂应用 (C.1) 并利用 Newton 恒等式，得到好空间上相等的特征多项式与相等的行列式。对单个 Hecke 特征，取两个主空间上联合本征特征的有限并。对每个其余特征，选取一个 Hecke 元素将它与所选特征分离，并用它在另一特征处的值重新缩放该差，使其取值为零与一。对两两交换的正规球算子使用同时特征空间分解，将各分离因子相乘即得投影到所选特征空间上的公共投影算子。其迹就是好重数。在刚才描述的应用中，只需要恒等比较与行列式比较。

对后者，还必须把两个空间上的算子与*单个* Hecke 元素的作用等同起来。固定 $j$ 与驯顺特征。在主形式上的 Rallis 算子的矩阵系数的收敛表达式中，每个陪集项都是一个公共标量（带剩余基数规范化的有限真空系数）乘以 $\langle z,\pi(\gamma)y\rangle$，其中 $\gamma$ 支撑在所选层次位点之外。设 $K^0$ 为层次外群中的标准紧子群。平均 $k\gamma$（$k\in K^0/(K^0\cap\gamma K^0\gamma^{-1})$）。紧开性给出陪集的有限商。这个规范化的球算子在两个空间上具有与 $\gamma$ 相同的矩阵系数：因为 $z$ 与 $y$ 在该处不动，而紧子群的作用是酉的。于是每一对项都落在 $\mathcal H$ 在两个自同态空间中的联合取值像里，并用矩阵系数坐标表示。该像是有限维空间中的复线性子空间，故为闭的。求和保持属于该像。乘在规范化级数上的公共剩余基数恢复两个 Rallis 算子。因此由 (C.1)，它们在好空间上的行列式一致。这一步用到具有指定规范化与收敛性的 Rallis 级数。把该算子与伴随乘提升联系起来的解析恒等式，是链论证中的一个独立假设。


### C.5 消去一个分裂的特征多项式纤维


这里给出 §C.2 中断言 (ii) 的一个局部证明。设 $F$ 为所选分裂位点处的局部域，$K=\mathrm{GL}_r(\mathcal O_F)$，并设 $R=R_1R_2$ 具有互素的首一因子，其次数 $a,b$ 为正，常数项非零。记 $G=\mathrm{GL}_r(F)$，$M=\mathrm{GL}_a(F)\times \mathrm{GL}_b(F)$，$U$ 为上块根，等同于 $a$ 乘 $b$ 矩阵的加法空间。设紧支局部常值检验函数 $f_0$ 满足


$$
\int_U f_0(k m u k^{-1})\,du=0\qquad (k\in K,\ m\in M).
$$

对膨胀的特征幂等元，这由 §C.1 中的根和推出。事实上，$mu\in K$ 迫使两个对角块都是整的且可逆，于是 $u\in U(\mathcal O_F)$。约化时每个剩余类都以相同的测度积分。若对任意的左右乘子有限根和都为零，则对检验函数的任意固定左右平移，同样的结论也成立：由 $G=K M U= M U K$，外面的因子归结为紧乘子，并在 $U$ 中对变量作仿射变换。


**引理 C.1.** $G$ 上支撑在 $R$ 的纤维上的每个共轭不变分布都消灭 $f_0$。


**证明.** 在这个闭纤维上，有序的互补子空间 $\ker R_1(g),\ker R_2(g)$ 的维数分别为 $a,b$。由 Bézout 恒等式，到它们上的投影算子是 $g$ 的固定多项式。于是到互补对的映射连续且等变；互补对的空间为 $G/M$。在坐标对之上，纤维是空间 $X$，由对角块 $(A,B)$ 连同其所示特征多项式构成。在闭纤维上取零的检验函数被该分布消灭，因为其紧开支撑与该纤维不相交。通过有限紧开覆盖，纤维上的检验函数可局部常值地延拓且保持紧支撑。于是，局部紧完全不连通空间的 Frobenius 下降适用于该纤维上的分布：$G$ 与 $M$ 都是幺模的。参见 Aizenbud、Gourevitch、Rallis 与 Schiffmann，*重数一定理*，定理 2.2 [15]。

具体地说，$X$ 上的下降分布作用在检验函数


$$
(A,B)\longmapsto \int_K\int_U
 f_0(k u\operatorname{diag}(A,B)u^{-1}k^{-1})\,du\,dk .
$$

这就是下降中的商积分：在 Iwasawa 坐标 $g=kum$ 下，将 Haar 测度分解为 $dk\,du\,dm$（相差一个固定的正标量），并吸收 $m$，这里用到该分布在 $X$ 上的不变性。所展示的积分在 $X$ 上具有紧支撑。事实上，紧支撑在经 $K$ 共轭后界住了对角块与非对角块；映射 $Z\mapsto ZB-AZ$ 的逆在该处一致有界。它的行列式至多相差一个符号等于非零常数 $\operatorname{Res}(R_1,R_2)$，这可通过在分裂域上分别将 $A,B$ 三角化看出。同样的界使该积分局部常值，并使得在积分号下检验该分布成为合理。

对固定的对角块，经 $u(Z)$ 共轭后的右上元素为 $ZB-AZ$。把变量从 $Z$ 换为 $A^{-1}(ZB-AZ)$，即把内层积分表示为假设中根积分的一个常数倍，故它为零。这一论证也覆盖非半单的对角块。∎


## D 有限位的联立特殊化与分母预算


第 11.2 节中的正则扭曲必须对从 $1$ 到 $m$ 的每个幂都成立，其中识别 $\iota$ 是给定的。我们证明该特殊化结果，其中根阶的界在辅助素数及其多项式被选定*之前*就已给定。我们还计算了显式晶体损失容许量对素数的求和。它到晶体类上的应用是一个单独的算术假设，将在下面说明。


### D.1 对所有多项式的一个公共点


固定一个素数 $\ell$。设 $v$ 为 $\overline{\mathbb Q}_\ell$ 上的通常加法赋值，满足 $v(\ell)=1$、$v(0)=+\infty$；记 $\mathcal O$ 为其赋值环。固定变量个数的界 $s_0$、正有理数 $u$、非负实数 $\beta$ 以及 $\epsilon>0$。存在一个整数 $h_0$ 使下述成立。设 $P_i$ 为 $\mathcal O$ 上任意的有限族多项式，含 $s\le s_0$ 个变量；并设 $x_i\in\mathcal O^s$ 满足


$$
v(x_{ij})\ge u,\qquad \sum_i v(P_i(x_i))\le\beta.
$$

存在 $\ell^{h_0}$ 次单位根 $\zeta_j$，它们对所有 $i$ 公共，使得 $v(\zeta_j-1)\le u$，并且


$$
v\bigl(P_i((\zeta_j-1)_j)\bigr)\le v(P_i(x_i))+\epsilon
 \quad\text{for every }i .
$$

对 $P_i$ 没有次数限制。

对非零的 $g=\sum a_k Y^k\in\mathcal O[Y]$，置 $v_w(g)=\min_k(v(a_k)+kw)$。当 $w\ge0$ 时，它在乘积上是加性的：在乘积中，把各因子中达到最小值的那些最小指标相加；在该指标处只有它们的乘积达到最小值。把 $g$ 在 $\overline{\mathbb Q}_\ell$ 上分解为线性因子，即得


$$
v_w(g)=v_0(g)+\sum_{v(\alpha)\ge0}\min(w,v(\alpha)),
$$

其中根按重数计。事实上，每个非整根都已给出贡献 $v(\alpha)$，这无论 $w=0$ 还是 $w\ge0$ 都成立。当 $v(y)=w$ 时，除满足 $v(\alpha)=w$ 的因子之外，所有因子都有 $v(y-\alpha)=\min(w,v(\alpha))$。

记 $\rho_h=1/\varphi(\ell^h)$，$h\ge1$。每个本原 $\ell^h$ 次单位根都满足 $v(\zeta-1)=\rho_h$：它的共轭有相同的赋值，而它们的乘积（至多差一个符号）为 $\Phi_{\ell^h}(1)=\ell$。固定 $0<\delta<1$、$B\ge0$。选取足够大的 $h_0$，使得


$$
B<\delta\sum_{h\in\mathcal H}\frac1{h+1},\qquad
 \mathcal H=\{1\le h\le h_0:\rho_h\le u\}.
$$

由调和级数的发散性，这是可能的。若 $v_u(g)\le B$，且 $R_h$ 是赋值为 $\rho_h$ 的根构成的重集，则由这些 $\rho_h$ 互不相同以及因子公式给出 $\sum_{h\in\mathcal H}|R_h|\rho_h\le v_u(g)$。因此有某个 $h$ 满足 $|R_h|\rho_h(h+1)\le\delta$。

对 $\alpha\in R_h$，把同样的因子公式应用于 $F(Y)=(Y+1+\alpha)^{\ell^h}-1$。它的根包含 $\zeta-1-\alpha$（对每个本原 $\ell^h$ 次单位根 $\zeta$）。$Y$ 的系数赋值为 $h$，因为 $1+\alpha$ 是单位。因此


$$
\sum_{\zeta\ \mathrm{primitive}}\min\{1,v(\zeta-1-\alpha)\}
 \le v_1(F)\le h+1.
$$

对 $1/\rho_h$ 个本原根取平均，得到一个 $\zeta$，使得对 $\alpha\in R_h$ 的求和至多为 $|R_h|\rho_h(h+1)\le\delta<1$。最后这个和中的每个截断赋值都等于未截断的赋值。回到 $g$ 的因子，得到


$$
v(g(\zeta-1))\le v_{\rho_h}(g)+\delta.
$$


取 $\delta=\min(1,\epsilon)/(s_0+2)$，并取 $B=\beta+1$ 用于选取 $h_0$。逐次移动一个坐标。对某个尚待移动的坐标，令 $g_i(Y)$ 表示把 $P_i$ 在其除该坐标外的当前坐标处取值所得的多项式。它在旧坐标处的赋值至少为 $u$。把一元情形的结果应用于 $g=\prod_i g_i$，其 $v_u$ 至多为各旧赋值之和。超出量 $v(g_i(\zeta-1))-v_{\rho_h}(g_i)$ 非负，且总和至多为 $\delta$。由于每个 $v_{\rho_h}(g_i)$ 至多为旧的取值，每一步中每个赋值及其总和至多增加 $\delta$。特别地，总和在所有步骤中都保持小于 $\beta+1$。至多 $s_0$ 步之后，每个取值的总增加量至多为 $\epsilon$。所选出的 $h_0$ 只依赖于事先给定的界。


**单一特征的幂.** 反之设 $v(P_i(x_i))\le\beta_i<\infty$，并固定 $m\ge1$。把前述论证应用于多项式


$$
P_{i,j}(Y)=P_i\bigl(((1+Y_a)^j-1)_a\bigr),\qquad 1\le j\le m .
$$

对每个原坐标 $x$，首一多项式 $(1+Y)^j-(1+x)$ 有 $j$ 个整根，其乘积为 $\pm x$。其中至少有一个的赋值 $\ge u/j\ge u/m$。用这个原像作为 $P_{i,j}$ 的起点，半径取 $u/m$，界取 $m\sum_i\beta_i$。同一组根现在对每个 $1\le j\le m$ 都满足


$$
v(\zeta_a-1)\le u/m,\qquad
 v\bigl(P_i((\zeta_a^j-1)_a)\bigr)\le v(P_i(x_i))+\epsilon .
$$

若 $u<1$，如此选出的 $\ell^h$ 阶根不可能具有整除 $j$ 的阶，因为否则 $v(\zeta_a-1)=1/\varphi(\ell^h)\ge1/j>u/m$。于是 $v(\zeta_a^j-1)=\ell^{v(j)}v(\zeta_a-1)\le j\,u/m\le u$，其中 $v(j)=v_\ell(j)$。这就对所要求的每一个幂给出非平凡惯性。


### D.2 特殊化之前所需的算术断言


塞尔默构造正是在这里进入。从一个 CM 域 $E$、有限集 $S_0$（包含 $\ell$ 上方的位）、惯性元 $g_0$（位于 $S_0$ 上方且远离 $\ell$），以及如第 11.2 节中的有限族塞尔默数据与 Stickelberger 系统出发。用 $\operatorname{length}(\mathcal O'/\ell)=1$ 来规范化模长，其中 $\mathcal O'$ 是系数离散赋值环。数据与系统的数值容许量记为 $\beta_i$。假设系数离散赋值环与一个挠层次 $M_0$ 已经选好，并满足：对每个塞尔默数据有 $M_0>\beta_i+1$，且剩余域大小超过 $2\operatorname{rank}(T_i) \operatorname{length}_{\rm unscaled}(\mathcal O'/\ell^{M_0})+1$。还需要下述多项式存在性陈述。存在 $s_0\ge1$，使得对每个有理数 $u>0$（满足 $s_0u<1$）以及所有充分大的 $N$，都存在

- 一个辅助集 $Q$，由至多 $s_0/2$ 个一次素数组成，使得 $Q,\bar Q,S_0$ 不相交，即 $Q\cup\bar Q$ 避开 $S_0$，且 $Q\cap\bar Q=\varnothing$；

- 特征 $\lambda_a$（定义在 $\operatorname{Gal}(\bar E/E)$ 上，取值于 $\mathbb Z/\ell^N$），由 $z\mapsto z/\bar z$ 从层次 $a$ 的温和特征诱导而来，在 $\ell$ 上方平凡，且在 $a$ 处的惯性上为满射；

- 整多项式 $P_i$ 以及在这些变量上的点 $x_i$，其坐标的赋值至少为 $u$，且 $v(P_i(x_i))\le\beta_i+s_0u$。


对满足 $\zeta_a^{\ell^N}=1$ 的根，置 $\psi=\prod_{a\in Q}\zeta_a^{\lambda_a}$。对每个系统，$P_i((\zeta_a-1)_a)$ 是它在 $\psi$ 处的扭曲群环取值。对每个数据，若该取值的赋值 $<\beta_i+1$，则该赋值界定了其经 $\psi$ 扭曲的可除系数塞尔默群的规范化长度。第 G.1、G.2 节对抽象的塞尔默数据与 Stickelberger 数据给出了多项式构造，并对局部条件、标量惯性与欧拉因子给出了精确的假设。应用到临界对时，需要这些假设对其实际的表示与取值成立。

为推出一般的扭曲断言，只需取 $0<\epsilon<1$，并在必要时减小事先指定的容差。取 $s_0u\le\epsilon/2$，再取 $h_0$，使其对应精度 $\epsilon/2$、幂 $1,\ldots,m$ 与界 $\beta_i+1$。直到此时才选取 $N\ge h_0$ 以及相应的 $Q$ 与多项式。每个在 $\psi^j$ 处的特殊化取值都有赋值 $\le\beta_i+\epsilon<\beta_i+1$。在 $a$ 处，除 $\lambda_a$ 外的所有特征都非分歧，而温和惯性的一个生成元的 $\lambda_a$-值与 $\ell$ 互素，故它在 $\psi^j$ 下的像具有 $\zeta_a^j$ 的阶。由反分圆性，共轭素数具有相同的阶。于是这些惯性值的赋值之和减一至多为 $2|Q|u\le\epsilon/2$。这就证明了所需的联立特殊化，其前提是多项式存在性陈述。对提升的应用还进一步需要所断言的伽罗瓦表示、局部条件，以及临界比与 Stickelberger 系统的等同。


### D.3 秩一线上的中心平均


固定一个秩一提升数据，并令 $\phi$ 为常值源形式的提升。置 $P=P_{\mathbb C\phi}$；$\phi=0$ 的情形是平凡的。检验形式条件说的是：一个形式在 $\ell$ 上方的每个位处都是整的，并且与位于规范化下降的核中的假提升正交。$\mathbb C\phi$ 上的清除算子作用于那些与位于 $(\mathbb C\phi)^\perp$ 中的假提升正交的形式。这些条件由一个类和相联系。

令 $s_c$ 取遍 $N_0$ 个选定层次类（在 $U(1)$ 上）的代表元，这些代表元在 $\ell$ 上方为整。为安排整性，如下所述把一个代表元写成 $a/\bar a$，并用 $E$ 中的弱逼近使 $a$ 在 $\ell$ 上方的所有位处成为单位，办法是乘以来自 $E^\times$ 的有理涡元。设 $T(z)$ 为目标上的中心平移乘以 $z$ 处的酉下降特征；$T(z)^*=T(z^{-1})$。对提升核 $K(g)$，中心作用为 $T(z^{-1})K(g)=K(gz)$。这里用到了 Weil 表示中的对角标量作用（关于该表示见 [16]）：它在定义块上的特征等于乘在平移上的那个因子的逆。我们在此使用指定的 Weil 模型及其标量作用。由于稳定化子平凡，$\phi=\sum_c K(s_c)$，且平移所有代表元会置换各等价类。于是 $T(z)\phi=\phi$，且对每个 $g$ 有 $\sum_c T(s_c^{-1})K(g)=\phi$。

记 $S=\sum_c T(s_c)$。若 $z\perp\phi$，则 $Sz$ 的下降为零：它在 $g$ 处的值为 $\langle K(g),Sz\rangle=\langle\phi,z\rangle=0$，其中采用规范化下降的通常核实现。中心平移与每个有限赫克算子以及剩余型幂等元都交换，因为二者都是平移之和。于是 $S$ 把固定位处 $(\mathbb C\phi)^\perp$ 中的假提升映入同一位处下降核中的假提升。若 $\Xi'$ 是检验形式，则 $S^*\Xi'$ 因此与前述假提升正交。它在 $\iota$ 处也是整的：代表元及其逆在 $\ell$ 上方为整，故标量平移保持局部 Weyl 格，而规范化特征在那里是 $\ell$-进单位（有限阶部分是一个单位根，代数权重因子是局部单位）。最后 $PS^*\Xi'=N_0P\Xi'$，因为 $S\phi=N_0\phi$。

设带指数 $\gamma$ 的秩一清除估计已经建立。它在该线上的算子是一个标量 $\mu$，满足 $|\iota\mu|\ge e^{-\gamma}$；其配对条款给出 $|\iota\langle \Xi,\mu P S^*\Xi'\rangle|\le1$，其中 $\Xi$ 是任意在 $\ell$ 上方所有位处为整的形式。由于 $\langle P\Xi,P\Xi'\rangle=\langle\Xi,P\Xi'\rangle$，


$$
|\iota\langle P\Xi,P\Xi'\rangle|
 \le e^\gamma\,|\iota N_0|^{-1}
 =\exp\bigl(\gamma+v_\ell(N_0)\log\ell\bigr).
$$

这里只出现一个清除标量。若分别应用两个投影，就会失去这个系数。


### D.4 对显式损失求和


记 $h=r^8$、$M=p_0p_1$，并令 $\Pi$ 为区间 $(b-30h^3,b+30h^3]$ 中正整数之积，其中 $b$ 等同于它的整数值。晶体缺陷的局部容许量为


$$
\lambda_\ell=4\cdot10^6 f(m/k)
     \left[bv_\ell(M)+v_\ell\bigl((2b)!\,\Pi^{h^3}\bigr)\right].
$$

对每个正整数 $A$ 与有限素数集 $F$，唯一分解给出 $\sum_{\ell\in F}v_\ell(A)\log\ell\le\log A$。该区间至多有 $60h^3$ 个成员。因此


$$
\begin{align}
\sum_{\ell\in F}\lambda_\ell\log\ell
 &\le 4\cdot10^6 f(m/k)
   \bigl[b\log M+2b\log(2b)+60h^6\log(b+30h^3)\bigr] \\ &\le 4\cdot10^6 e^{180} f(m/k)bL .
\end{align}
$$

事实上 $p_i\le b^{11}$、$r\le3x^5\le x^6$，且 $b\ge x^{10^{12}}$，故 $60h^6\le b$、$30h^3\le b$ 且 $\log(2b)\le2L$。方括号中的量已经至多为 $28bL$。这就计算了所提出的局部容许量之和。对主和项把晶体上闭链与这些容许量作比较，这一步进入逐生成元的同余估计。


**域大小与类数.** 初等的域大小界可直接由参数化得到。当塔指数为 $s\ge1$ 时，根阶为 $q_1=q_0\,3^{\lfloor\log_3s\rfloor+5}2^s$，其中 $2^s=m^{22}$、$s\le32\log x$、$m\le2\sqrt{x}$，且 $q_0,d\le\log x$。于是 $q_1\le 2^{36}x^{11}(\log x)^2\le x^{23/2}$；后一个不等式由 $\log x\ge100\log L$ 与 $\log L\ge64\cdot10^{12}$ 推出。域 $E=\mathbb Q(\sqrt{-d},\zeta_{q_1})$ 的次数为 $n_E=2f\le2q_1$，并嵌入到导子为 $C=q_1d\le x^{13}$ 的分圆域中。这里，二次域包含在第 $d$ 个分圆域中，这一点由二次高斯和（$d\equiv3\bmod4$）给出。分圆域的判别式公式给出根判别式至多为 $C$；相对判别式公式对子域 $E$ 给出同样的上界。

Minkowski 的理想类界给出：每个理想类中都含有一个范数为 $k_0\le B=2^{n_E}|\operatorname{disc}E|$ 的整理想。理想 $I$ 的范数为 $k_0$，它包含 $(k_0)$；理想 $I/(k_0)$（在 $\mathcal O_E/(k_0)$ 中）是主理想，因为该环是若干离散赋值环之商的乘积。于是 $I=(k_0,a)$，且至多有 $k_0^{n_E}$ 种可能的 $a\bmod k_0$。得到


$$
\log h_E\le(n_E+1)n_E\log(2C)\le x^{28}.
$$

设 $N_0$ 为 $E/E^+$ 的秩一酉群的选定层次类的个数。从 $E$ 的有限涡元到范数为 1 的有限涡元、由 $z\mapsto z/\bar z$ 给出的映射是满射。在局部，这就是 Hilbert 定理 90 [17]（在一个分裂处取 $(z,1)$）。在非分歧的非分裂位，可以通过乘以基域素元的幂使一个原像成为单位，从而得到有限涡元。对局部的二次断言，可以显式取原像 $1+y$（其中 $y\ne-1$ 的范数为 1），而对 $y=-1$ 取一个迹为零的非零元。$E^\times$ 的像是有理的，且一个同余于 $1$ 模 $M\mathcal O_E$ 的整单位涡元映入选定层次：它在每个选定位处约化为 $1$，而这些位位于 $p_0,p_1$ 上方。于是模 $M\mathcal O_E$ 的射线类群满射到所指出的酉类商上。其阶至多为 $h_E|(\mathcal O_E/M)^\times|\le h_E M^{n_E}$。特别地


$$
\log N_0\le x^{28}+22 n_E L\le x^{30}.
$$

最后，在选定的位处，定义 $G_0$ 的群是若干剩余域上 $\operatorname{GL}_{rt}$ 的乘积，其中 $t=5r$。在 $p_i$ 上方的所有选定位处，剩余次数之和至多为 $n_E$。对所有矩阵计数给出 $\log G_0\le (rt)^2 n_E\log M\le x^{32}$，因为 $rt\le45x^{10}$、$n_E\le2x^{23/2}$ 且 $L\le x^{1/100}$。这些估计也适用于带对数权重的、这三个整数的素数赋值的任意有限和。


**一个一致的上同调整数.** 一阶估计使用一个正整数 $O_*$，其规范化的素数赋值控制所有挠层次上（$0\le e<t$）的奇 Tate 扭曲类，这里的系数离散赋值环包含阶为 $\exp((\mathbb Z/C\mathbb Z)^\times)$ 的单位根；当 $e=0$ 时只涉及非分歧类。所需的界是 $O_*\le 2^{4(C+t+3)^{27}}h_E$；第 D.5 节对所指定的上闭链群给出一个经典推导。借助这个界可知 $\log O_*\le x^{2000}$，它由 $C\le x^{13}$、$t\le15x^5$ 以及前面的类数估计推出。分母误差的赋值恰为


$$
t v_\ell(O_*)+
 \{8ft+2+(4t+1)h^{22}+h\}v_\ell(G_0).
$$

由于 $h\le x^{48}$，花括号中的系数至多为 $x^{1100}$；因此这个误差与对数素数权重之和至多为 $x^{4000}$。扭曲误差 $u_\ell=(4f+3)r v_\ell(G_0)+2^{-\ell}$ 的加权和至多为 $x^{999}$，这由群阶估计与 $\sum_{n\ge1} n2^{-n}=2$ 推出。

把缺陷容许量 $(1+2t)u_\ell$、分母误差 $v_\ell(G_0)$ 与 $v_\ell(N_0)$ 相加，得到带对数权重的和至多为 $B_0=fxbL^3/(mk)$。事实上，缺陷项除以 $B_0$ 后至多为 $16\cdot10^6e^{180}/L^2\le 1/2$，这用到 $m^2\le4x$。其余各项之和至多为 $x^{4002}\le B_0/2$，因为 $1\le f$、$k\le r+1\le4x^5$、$m\le2\sqrt{x}$ 且 $b\ge x^{10^{12}}$。至此，在所述算术输入下，局部分母的数值估计得以完成。


### D.5 奇分圆上闭链的一个一致整数


记 $C=q_1d$、$Y=C+t+3$ 与 $G_F=\operatorname{Gal}(\overline{\mathbb Q}/F)$。设 $\chi_\ell$ 为分圆特征，$c$ 为一个固定的复共轭。对 $\mathbb Q_\ell$ 的有限扩张，其整数环记为 $\mathcal O$，置 $A_n=\mathcal O/\ell^n\mathcal O$。我们使用整赋值 $v_{\mathcal O}$，其中 $v_{\mathcal O}(\pi)=1$。模 $Z_e(E,n)$ 由 $A_n(-e)$ 的连续上闭链组成，这些上闭链在远离 $\ell$ 的惯性上为零。当 $e>0$ 时，它们满足 $z(cgc^{-1})=-z(g)$，并在 $\chi_\ell$ 的核上为零（就 $\ell$ 上方的每个分解群而言）。当 $e=0$ 时，它们在 $\ell$ 上方的惯性上也为零，且没有奇偶性要求。这些是在对上边缘取商之前的上闭链。我们在附录 D 中用小素数处的通常分圆类群与大素数处的精细 Coates–Sinnott 定理来建立这个一致的界。


**由伯努利多项式给出的一个公共整数.** 对 $1\le e<t$，记 $r=e+1$、$H=(\mathbb Z/C\mathbb Z)^\times$、$D_r=(r+2)!(r+1)$，并置


$$
b(a)=D_r C^r B_r(a/C),\qquad 0\le a<C.
$$

这里 $B_j(X)$ 是伯努利多项式，且 $B_1(0)=-1/2$。多项式 $P(X)=(r+2)!C^{r+1} B_{r+1}(X/C)$ 具有整系数。事实上，$(j+1)!B_j(0)$ 是整数，这可由在伯努利递推 $(j+1)B_j(0)=-\sum_{i<j}{j+1\choose i}B_i(0)$ 中对 $j\ge1$ 作归纳得到。又 $P'(a)=b(a)$ 且 $P(X+C)-P(X)=D_r C X^r$。裂项求和并利用模 $(Cm)^2$ 的整 Taylor 展开，对每个 $m\ge1$ 得到


$$
D_r\sum_{i=0}^{m-1}(a+iC)^r\equiv m b(a)\pmod{m^2}.
$$

对 $u\equiv1\bmod C$，若它与 $m$ 互素，则乘以 $u$ 会置换模 $Cm$ 的剩余类，并保持每个特征 $\psi$（模 $C$）。在这个置换下把 $ua$ 换成 $ua-Cm\lfloor ua/(Cm)\rfloor$，将 $r$ 次幂模 $(Cm)^2$ 展开，乘以 $D_r$ 并对每个剩余类使用上一个同余式，即得


$$
(u^r-1)\sum_{a\bmod C}\psi(a)b(a)
 \equiv D_r r C u^{r-1}
 \sum_{a=0}^{Cm-1}\Big\lfloor\frac{ua}{Cm}\Big\rfloor a^{r-1}\psi(a)
 \pmod m .
$$

这里除以 $m$ 是在特征值环中作模 $m^2$ 的同余之后进行的。

定义 $g(a)=2b(a)+(-1)^e{\bf1}_{a=1}+{\bf1}_{a=-1}$（$a\in H$），并使用最小非负代表元，令 $T=(g(v/w))_{w,v\in H}$。它在特征 $\psi$ 上的特征值为 $\lambda_\psi=2\sum_{a\in H}\psi(a)b(a)+(-1)^e+\psi(-1)$。恒等式 $\zeta(1-r,x)=-B_r(x)/r$ 把这个和表示成 $-D_r C r L(-e,\psi)$。该值恰好对 $\psi(-1)=(-1)^e$ 为零。事实上，对本原诱导特征的函数方程把另一奇偶性下的非零性归约到 $1+e>1$ 处的欧拉积，而 $-e$ 处的额外欧拉因子非零。于是 $\det T\ne0$。在特征向量的单位元分量处取值，伴随恒等式表明 $\lambda_\psi\mid\det T$ 在特征值环中成立，包括在整除 $|H|$ 的素数处。

置


$$
X_e=|\det T|\prod_{u\in\{C+1,\,2C+1\}}
              (u^e-1)(u^{e+1}-1).
$$

$u$ 的两种选择互素；因此对每个素数 $\ell$，总有一种与 $\ell$ 互素的选择，使得两个因子联合整除 $X_e$。若 $\psi(-1)=-(-1)^e$，选取 $v$ 使 $X_e=v\lambda_\psi$。对每个 $u\equiv1\bmod C$、每个 $m\ge1$（与 $u$ 互素），所得同余式为


$$
(u^{e+1}-1) X_e\equiv
 2w\sum_{a=0}^{Cm-1}\Big\lfloor\frac{ua}{Cm}\Big\rfloor a^e\psi(a)
 \pmod m,\qquad w=vD_r r C u^e .
$$

乘数 $w$ 与 $m$ 无关。

这里 $1\le X_e\le 2^{Y^6}$。事实上，$B_r$ 的傅里叶级数当 $r\ge2$ 时给出 $|B_r(x)|\le 2r!\zeta(r)/(2\pi)^r\le r!$ 在 $[0,1]$ 上成立。由于 $r+2\le Y$ 且 $C\le Y$，$T$ 的元素模至多为 $4Y^{3Y+1}$。Leibniz 公式把其行列式界定为 $Y^Y(4Y^{3Y+1})^Y$；四个额外因子至多贡献 $(2Y+1)^{4r}$。它们的乘积的二进制对数低于 $Y^6$，这里 $Y\ge 8$ 成立。


**由经典 Stickelberger 互反律给出的零化.** 对每个 $\psi:H\to\mathcal O^\times$，记 $\alpha=\chi_\ell^e\psi$，其中 $\psi$ 被膨胀到 $G_{\mathbb Q}$。令 $V_\psi$ 为 $G_{\mathbb Q}$ 上对 $\alpha^{-1}$ 的、取值于 $A_n$ 的连续上闭链，它们在 $c$ 处以及在 $G_{\mathbb Q(\mu_C)}$ 的如下元素处为零：这些元素位于远离 $\ell$ 的惯性中，或位于 $\ell$ 处具平凡分圆特征的分解群中。设 $\alpha(c)=-1$。我们断言 $2X_e^2 V_\psi=0$。可以取 $n\ge1$。置 $F=C\ell^n$、$K'=\mathbb Q(\mu_F)$，并选取 $u\in\{1+C,1+2C\}$，使其与 $\ell$ 互素。若 $z\in V_\psi$，则限制 $z|_{G_{K'}}$ 是同态：$\alpha$ 在 $G_{K'}$ 上模 $\ell^n$ 平凡。它在 $\ell$ 之外的惯性上为零。在 $\ell$ 上方的一个位处，取局部惯性中的 $\tau$，使 $\chi_\ell(\tau)=u$。这是可能的，因为局部的 $\ell$ 幂分圆扩张是全分歧的，其群为满的 $\mathbb Z_\ell^\times$。惯性固定与 $\ell$ 互素的单位根，且 $u\equiv1\bmod C$，故 $\psi(\tau)=1$。若 $h$ 属于 $G_{K'}$ 的局部分解子群，则换位子 $\tau h\tau^{-1}h^{-1}$ 的分圆特征为 1，且固定 $\mu_C$。由所述的局部条件，其 $z$-值为零；上闭链规则把该值计算为 $(u^{-e}-1)z(h)$（在 $A_n$ 中）。于是 $y=(u^e-1)z|_{G_{K'}}$ 通过普通类群 $\operatorname{Cl}(K')$ 经整体互反律分解。由于 $K'$ 是全虚的，不出现阿基米德模数。

置 $\theta_F=\sum_{b\in(\mathbb Z/F)^\times}(b/F)\sigma_b^{-1}$，其中 $0<b<F$，而 $\sigma_b$ 把单位根提升到 $b$ 次幂。经典 Stickelberger 定理用整群环元素零化 $\operatorname{Cl}(K')$：


$$
(u-\sigma_u)\theta_F=\sum_{b\in(\mathbb Z/F)^\times}
                 \lfloor ub/F\rfloor\,\sigma_b^{-1}
$$

（L. C. Washington，*Introduction to Cyclotomic Fields*，第 2 版，定理 6.10 [18]）。该扩张在 $\mathbb Q$ 上是交换的，且 $(u,F)=1$，这正是该定理所要求的。用 $\sigma_b^{-1}$ 的提升对 $G_{K'}$ 作共轭，会把 $y$ 下的值乘以 $b^e\psi(b)$（在 $A_n$ 中）；这就是上闭链恒等式以及共轭元素作用平凡这一事实。互反律对域自同构是等变的。于是 $U_n y=0$，其中 $U_n$ 表示 $\lfloor ub/F\rfloor b^e\psi(b)$ 在模 $F$ 的单位上之和。

记 $T_i$ 为模 $C\ell^i$ 处的完整取整和。被 $\ell$ 整除的项给出 $\ell^e\psi(\ell)T_{n-1}$；与 $C$ 不互素的项为零。于是 $U_n=T_n-\ell^e\psi(\ell)T_{n-1}$。把伯努利同余式应用于 $m=\ell^n$ 与 $\ell^{n-1}$，其中 $w$ 相同。由于 $e\ge1$，它给出


$$
2wU_n\equiv(1-\ell^e\psi(\ell))(u^{e+1}-1)X_e\pmod{\ell^n}.
$$

右边的第一个因子是单位。于是 $(u^{e+1}-1)X_e(u^e-1)z|_{G_{K'}}=0$。由于 $(u^{e+1}-1)(u^e-1)\mid X_e$，上闭链 $X_e^2 z$ 在 $G_{K'}$ 上为零。因此它下降为交换群 $\operatorname{Gal}(K'/\mathbb Q)$ 上的上闭链。比较它在 $gc$ 与 $cg$ 处的值，并利用 $z(c)=0$ 与 $\alpha(c)=-1$，得到 $2 X_e^2z=0$。


**整特征下降.** 设 $\mathcal O$ 包含阶为 $\exp H$ 的单位根。选取提升 $\sigma_a\in G_{\mathbb Q}$（$a\in H$），使 $\sigma_1=1$，并置 $\delta(g)=cgc^{-1}g^{-1}$。$\delta(g)$ 的所有共轭都属于 $G_{\mathbb Q(\mu_C)}\subset G_E$，且分圆特征平凡。对 $z\in Z_e(E,n)$，置


$$
z_\psi(g)=\sum_{a\in H}\alpha(\sigma_a)\,
       z(\sigma_a\delta(g)\sigma_a^{-1}).
$$

被加项不依赖于提升的选取：把 $\sigma_a$ 替换为 $h\sigma_a$（其中 $h\in G_{\mathbb Q(\mu_C)}$）会把 $z$-值乘以 $\chi_\ell(h)^{-e}$，而把其标量乘以 $\chi_\ell(h)^e$。这里用到对一个在系数模上作用平凡的元素作共轭时的上闭链恒等式。现在 $\delta(gg')=\delta(g)\,g\delta(g')g^{-1}$。右乘会置换提升的陪集，故 $z_\psi(gg')=z_\psi(g)+\alpha(g)^{-1}z_\psi(g')$。它在 $c$ 处为零。若 $g$ 属于 $G_{\mathbb Q(\mu_C)}$ 中某个指定局部集，则它经 $\sigma_a$ 与 $\sigma_a c$ 的两个共轭都落在 $G_E$ 的相应局部集中，故其余项的上闭链值为零。因此 $z_\psi\in V_\psi$。

对 $h\in G_E$，特征的正交性给出


$$
\sum_\psi z_\psi(h)=|H|z(\delta(h))
              =|H|\{z(chc^{-1})-z(h)\}=-2|H|z(h).
$$

若所有奇分量都为零，则左边在 $h\mapsto chc^{-1}$ 下不变，因为每个偶分量在 $c$ 处为零且满足 $\alpha(c)=1$。于是 $4|H|z=0$。把这一事实应用于 $2X_e^2 z$，特别证明 $B_e=16|H|X_e^2$ 零化 $Z_e(E,n)$（对所有 $\ell$ 成立，包括 $\ell=2$）。


**大素数处由整体对偶给出的长度界.** 固定 $\ell>Y^2$ 与 $e>0$，并置 $j=e+1$、$\varepsilon=(-1)^j$。先取 $\mathcal O=\mathbb Z_\ell$。令 $S_0$ 由 $\ell$-进位与阿基米德位组成，即 $E$ 的这两类位。记 $M_n=\mathbb Z/\ell^n(-e)$，并记其 Cartier 对偶为 $M_n^D=\mathbb Z/\ell^n(j)$。过渡到上同调给出一个单射


$$
Z_e(E,n)\lhook\joinrel\longrightarrow
 \ker\left[H^1(G_{E,S_0},M_n)\longrightarrow
           \bigoplus_{v\mid\ell}H^1(E_v,M_n)\right]^{c=\varepsilon}.
$$

事实上，上边缘在预复合 $g\mapsto cgc^{-1}$ 下不变，而我们的上闭链改变符号，且 $2$ 是可逆的。惯性条件给出到 $G_{E,S_0}$ 的下降，因为系数作用在远离 $\ell$ 处非分歧。$c$ 在上同调上的自然作用包含其在系数上的作用 $(-1)^e$，这就产生了所显示的奇偶性。在 $v\mid\ell$ 处，上闭链经局部消失条件通过 $\chi_\ell$ 的像分解。这个像是 $\mathbb Z_\ell^\times$，因为 $E_v$ 在 $\mathbb Q_\ell$ 上非分歧（$\ell>C$）。在这个交换群上，与一个元素 $b$ 交换（其中 $b^{-e}-1$ 是单位）就使每个上闭链成为上边缘：令 $z(bg)$ 与 $z(gb)$ 相等，得到 $(b^{-e}-1)z(g)=(\chi_\ell(g)^{-e}-1)z(b)$。这样的 $b$ 存在，因为 $0<e<\ell-1$。复位置贡献为零。

有限模的 Poitou–Tate 对偶把这个局部化核与 $H^2(G_{E,S_0},M_n^D)$ 中的局部化核完美配对；该配对尊重域自同构，故在对偶上也出现相同的符号。特别地


$$
\operatorname{length}_{\mathbb Z_\ell}Z_e(E,n)
 \le \operatorname{length}_{\mathbb Z_\ell}
       H^2(G_{E,S_0},\mathbb Z_\ell(j))^{c=\varepsilon}.
$$

这里整系数群满射到有限层次的 $H^2$：在此情形下有限模群的 $\ell$-上同调维数至多为二，且逆向系中的有限上同调群满足 Mittag–Leffler 条件。作用符号幂等元保持满射性。

设 $S$ 由 $\infty$ 与 $\mathbb Q$ 中整除 $C$ 的素数组成，并记 $U=\operatorname{Spec}\mathcal O_{E,S}[1/\ell]$。刚刚用到的整系数群单射到 $H^2_{\mathrm{\acute et}}(U,\mathbb Z_\ell(j))$。事实上，允许在 $S_0$ 处分歧的伽罗瓦上同调对这些系数计算了 $\operatorname{Spec}\mathcal O_E[1/\ell]$ 的上同调。由局部化序列与纯性，去掉位 $v\mid C$ 后左边各项为 $H^0(k_v,\mathbb Z_\ell(j-1))$。它们为零，因为 $|k_v|^{j-1}-1\ne0$。这些对有限模对偶与局部化的使用就是通常的 Poitou–Tate 定理以及算术曲线的局部化序列（见 J. S. Milne，*Arithmetic Duality Theorems*，第 2 版，第 I 与 II 部分 [19]）。

把 C. Greither 与 C. D. Popescu 的精细 Coates–Sinnott 定理（*An equivariant main conjecture in Iwasawa theory and applications*，J. Algebraic Geom.，定理 6.11 [20]）应用于 $E/\mathbb Q,S,\ell,j$。这是一个全实域 $\mathbb Q$ 上的交换 CM 扩张，$j\ge2$，$S$ 包含每个分歧素数，且 $\ell$ 为奇。所需的 $\mu$ 不变量由 Ferrero–Washington 定理 [21] 知为零，因为 $E(\mu_\ell)$ 在 $\mathbb Q$ 上是交换的。此外，由系数正合列，$H^1_{\mathrm{\acute et}}(U,\mathbb Z_\ell(j))$ 的 $\ell$-挠为零：已经 $H^0(E,\mathbb Z/\ell(j))=0$，因为 $0<j<\ell-1$，且局部惯性满射到 $(\mathbb Z/\ell)^\times$。因此该定理把 $\varepsilon$-部分的 $H^2$ 的零次 Fitting 理想等同于在该部分上由 $\Theta_{E/\mathbb Q,S}(1-j)$ 生成的理想。事实上，它关于该基域的符号幂等元为 $(1+(-1)^jc)/2$。

为了读出它的长度，把标量扩张到一个非分歧分裂域的整数 $\mathcal R$ 上，该分裂域是 $\operatorname{Gal}(E/\mathbb Q)$ 在 $\mathbb Q_\ell$ 上的分裂域。这样的域足够，因为群的阶整除 $\varphi(C)<\ell$。其群环是若干 $\mathcal R$ 的副本的乘积。基变换保持 Fitting 理想，且扩张后模的规范化长度等于它原来的 $\mathbb Z_\ell$-长度。在每个离散赋值环上，Fitting 生成元的赋值就是长度。于是所需的上界是 $L_S(-e,\psi^{-1})$ 的赋值在 $\operatorname{Gal}(E/\mathbb Q)$ 的符号为 $\varepsilon$ 的特征上的和。把它们膨胀到 $H$ 恰好给出 $L$ 函数，其模为 $C$，因为 $S$ 去掉了每个整除 $C$ 的素数。对相关的奇偶性，它们的值等于 $\lambda_{\psi^{-1}}$（$T$ 的特征值）除以 $-2D_r C r$（这是一个 $\ell$-进单位）。整数矩阵 $T$ 的所有其他特征值都是 $\ell$-整的。于是


$$
\operatorname{length}_{\mathbb Z_\ell}Z_e(E,n)
 \le v_\ell(\det T)\le v_\ell(X_e).
$$

对一般的 $\mathcal O$，上闭链方程以及局部与奇偶性条件在 $\mathbb Z_\ell$-基下逐坐标成立（取 $\mathcal O$ 的基）。因此 $Z_e(E,n;\mathcal O)$ 是 $Z_e(E,n;\mathbb Z_\ell)$ 的标量扩张，而长度界变为 $v_{\mathcal O}(X_e)$，对分歧系数环也如此。


**小素数处的长度.** 对 $\ell\le Y^2$，一个一致的检测集来自类域论。置 $M=C\ell^2$、$K=\mathbb Q(\mu_M)$、$d_K=[K:\mathbb Q]\le M$。最大指数 $\ell$ 的、$G_K$ 在 $\ell$ 之外非分歧的交换商具有至多如下的 $\mathbb F_\ell$-秩：


$$
\log_2 h_K+\sum_{v\mid\ell}([K_v:\mathbb Q_\ell]+1)
 \ \le\ \log_2 h_K+2M .
$$

事实上，整体互反律把对局部惯性像取商所得的商等同于理想类群的一个商，而局部互反律把局部单位满射到交换惯性上。它们的 pro-$\ell$ 因子具有 $\mathbb Z_\ell$-秩 $[K_v:\mathbb Q_\ell]$ 与循环挠，在 $\ell=2$ 时也如此。选取生成元的提升并为 $G_E/G_K$ 添加代表元，至多再添 $M$ 个点。对这样的 $z$（它被 $\ell$ 杀灭），限制到 $G_K$ 是同态，因为 $K$ 包含 $\mu_\ell$。于是在这些点上为零迫使 $z=0$。对一般的、在这些点为零的 $z$，对其指数作归纳：先对 $\ell z$ 用归纳假设，再处理指数 $\ell$ 的情形。这对分歧系数环也成立，因为 $\ell z=0$ 使扭曲在 $G_K$ 上的每个值处都平凡。

为完整起见，Minkowski 界与 $|\operatorname{disc}K|\le M^{d_K}$ 给出每个理想类中一个范数为 $j\le(2M)^{d_K}$ 的整代表元。范数为 $j$ 的每个理想包含 $j\mathcal O_K$，且由 $j$ 与另一个元素生成，因为对 $j\mathcal O_K$ 取商是若干主局部环的乘积。至多有 $j^{d_K}$ 种选择。由此 $\log_2 h_K\le d_K(d_K+1)\log_2(2M)$。由于 $M\le Y^5$，点的总数至多为 $Y^{20}$（使用 $\log_2(2M)\le M$，对 $M\ge2$ 与 $M\ge4$）。这里用到的类域论是涡元互反定理与 Hilbert 类域定理；见 J. S. Milne，*Class Field Theory*，第 V 与 VIII 章 [17]。

在小素数处，求值因此把 $Z_e(E,n)$ 嵌入到至多 $Y^{20}$ 个 $A_n[B_e]$ 的副本中。每个副本的长度至多为 $v_{\mathcal O}(B_e)$。在大素数处，前面更强的界 $v_{\mathcal O}(X_e)$ 至多为 $Y^{20}v_{\mathcal O}(B_e)$。对 $e=0$，类域论把 $Z_0(E,n)$ 等同于 $\operatorname{Hom}(\operatorname{Cl}(E),A_n)$；把类群分解为循环直和项，可把其长度界定为 $v_{\mathcal O}(h_E)$。因此


$$
O_*=h_E\left(\prod_{1\le e<t}16\varphi(C)X_e^2\right)^{Y^{20}}
 \quad\text{satisfies}\quad
 \operatorname{length}_{\mathcal O} Z_e(E,n)\le v_{\mathcal O}(O_*)
$$

对每个具有所述单位根的系数环以及每个挠层次都成立。由于每个因子至多为 $2^{4Y^6}$ 且至多有 $Y$ 个因子，故 $O_*\le h_E2^{4Y^{27}}$。除以 $v_{\mathcal O}(\ell)$ 即得分母估计中所用的规范化赋值约定。这个计算使该整数独立于 $\ell,\mathcal O,e,n$，并且只保留一次因子 $h_E$。


## E 算术比较的构造假设

在一个固定的容许数据处，定理 12.1 由 A、B 与 C 推出带号不等式。下面的加强在构造族上成立：当 $x$ 增大时，允许参数与尺度指数保持固定。


- **局部 Taylor 界** 第 A.4–A.6 节在分裂、惰性与分歧素数处构造框架与系数。局部的 CM 恒等式、周期规范化以及由整检验形式给出的实现分别进入。
- **扩散** 第 B.1 节给出紧位置框架界。第 F.1 节计算 F6 中的标量。第 F.2–F.8 节导出框架分离、加权配对计数、主特征公式以及把局部误差转移进两个矩。实际的填充仍需要单项重数、局部核界、轨道积分比较与相容测度。命题 12.3 给出另一种充分的精度。
- **内形式** 第 C.5 节证明在互素分解上的局部消失。整体预迹展开与 §C.2 中椭圆项的匹配仍是输入。
- **扭曲长度** 第 G.1–G.2 节为所指出的数据构造多项式。第 D.5 节处理公共的上同调整数。第 H.4 节对显式主线验证秩一塞尔默条件并计算其分裂真空因子。在 R 中仍需要附加上实际的表示、识别局部条件并证明一阶同余。
- **辅助形式** 第 H.2 节计算整配对修正。§H.3 中的分母计算需要所述的核与周期恒等式。辅助形式所需的张成与大小仍属于 Aux。


**构造尺度上的假设组.** 原始的登记表在 $\mathsf A_{\rm loc}$ 中有四组，在 F0–F7 中有八组，在 I、R、G、F、K、Aux 中有六组。对充分大截断处的构造，§F.2 从拟合模型与自由主层次导出 F4。这就留下十七个其他组需在选定的数据上验证。如下所述，这些组共享输入。有几个组含有大量已写出的推导。特别地，F7 中的有限特征识别现在是引理 F.3；其内形式比较与形式次数识别仍然需要。推论 12.2 中数据的联立选取适用于所有分支。


### 书面证明仍依赖构造估计之处


**短性与整性.** 阿基米德链需要规范化的真空与周期恒等式、它们的增长与展开界，以及整的分歧数据。在小非分裂素数处，附录 A 从所述的 CM 与真空恒等式导出一个整除性估计。标记位与层次素数还需要 $\mathsf A_{\rm loc}$ 中指定的转移、边与配对提升输入。这些输入既提供被 $c_B$ 去掉的增益，也提供该增益所成立的子模的余长。


**扩散.** 限制到分歧形式时用到在源处建立的至多 $f d_X/(N-1)$ 的损失。全源矩仍然需要拟合填充与贝塞尔块规范化、同链与异链配对估计以及附录 B 其余的原始框架估计，还需要开胞腔的 Siegel 与筛法估计。F6 中的近最优系数用于维数界。在构造尺度上，F4 中的盒、分离与轨道陈述由 §F.2 在拟合的自由层次模型中推出。到良好目标的转移用到 F7 中的次数匹配与引理 F.3 的有限特征公式，以及附录 C。


**行列式高度.** 正则扭曲用到 R 中的伽罗瓦、塞尔默与一阶同余陈述。附录 D 提供联立特殊化、容许量的显式素数和，以及在其所述算术输入下向检验形式的过渡。单提升算子的压缩仍然需要 G 中的规范化周期粘合与交换。$-A_0$ 项用到平坦值公式、尖锐见证的局部曲线假设及其在 F 中由检验形式的实现。K 提供解析范数公式与三角交换。Aux 提供规范化路径周期、其满射性，以及网格形式的分母与大小。这些是单提升高度、其穿过 $m$ 个提升的裂项以及以受控代价扩张给定族的输入。


**分支之间共享的三个依赖.** 短基论证在两个不同层次上使用。A 中的源构造与 Aux 中的网格有不同盒数，并需要各自的导子与范数估计。B 中在单位元处的内形式比较转移一个维数。在 C 中，行列式转移还需要赫克算子的迹。共同的几何假设以及行列式的额外步骤在附录 C 中。最后，A 中关于短形式射流的赋值的一个普遍下界，在 C 中并不给出任何达到小赋值的系数。附录 A 指出了额外的见证以及它所需的算术情形。

本论述余下的数学工作位于 (12.4) 的上游。定理 12.1 逐数据适用。关于狄利克雷零点的推论，推论 12.2 需要对每个固定的 $(q_0,d,\eta)$，在每个充分大的整数长度处，在一个构造出的数据上满足所列的输入。


## F 开胞腔矩的规范化


### F.1 开胞腔估计中的数值系数


我们按照 §10.5 的 Siegel 估计与筛法估计来计算标量比较。记 $F=E^+$，$f=[F:\mathbb Q]$，$u=\varrho$，$n=u+1$，$r=k+2u+1$，并记 $D_E=|\operatorname{disc}E|$。令 $m_j$ 为标准正定厄米特格 $\mathcal O_E^j$ 的亏格的质量，其中每个类以其酉自同构群阶的倒数加权。


**相继的质量.** 
二次扩张 $E/F$ 在每个有限位处非分歧。事实上，复共轭在 $\mathbb Q(\zeta_{q_1})$ 与 $\mathbb Q(\sqrt{-d})$ 上都非平凡地作用，且二者的导子互素。在任一有理素数处，两个域中至少有一个非分歧，而惯性群逐点固定该域。于是 $E/\mathbb Q$ 中的惯性子群与 $\operatorname{Gal}(E/F)$ 的交平凡。特别地 $a_0:=D_E^{1/(2f)}=|\operatorname{disc}F|^{1/f}$。令 $\chi$ 为 $E/F$ 的二次赫克特征。对 $j\ge1$ 有


$$
\frac{m_{j+1}}{m_j}
 =\left(a_0^{j+1/2}\frac{j!}{(2\pi)^{j+1}}\right)^f
   L_F(j+1,\chi^{j+1}).
$$


事实上，标准格在每个有限位处自对偶，从而在其中为极大整格。在非分裂的有限位处，扩张非分歧，且每个单位都是范数，包括标准形式的带号行列式。因此质量公式中的所有局部修正因子均为 1。W. T. Gan、J. P. Hanke 与 J.-K. Yu 的 *On an exact mass formula of Shimura*, Duke Math. J. **107** (2001), 103–133 [22] 中的命题 4.4、4.5 与 (4.2)–(4.3) 给出 $m_l=2^{1-fl}\prod_{h=1}^{l}|L_F(1-h,\chi^h)|$。取比值后只剩下 $2^{-f}|L_F(-j,\chi^{j+1})|$。完备化的 Hecke 函数方程 [23] 的有限导子等于 1，且在每个实位处 gamma 因子为 $\Gamma_{\mathbb R}(s+e)=\pi^{-(s+e)/2}\Gamma((s+e)/2)$，其中 $e\equiv j+1\pmod 2$，$e\in\{0,1\}$。由反射公式与倍元公式，$j+1$ 与 $-j$ 处绝对 gamma 因子的商为 $2j!/(2\pi)^{j+1}$。这证明了所断言的比值。

如拟合测度中那样取差积（different）的一个生成元 $\omega$，并在每个复位处令 $w_v=|\omega|_v$（每对共轭对应一个通常的模）。则 $\prod_v w_v=a_0^f$。在秩 $i+1$ 中赋予单位球面的质量为 $s_{i+1,v}=(2\pi)^{i+1}/(w_v^{i+1/2}i!)$。令 $P=N^{kf}\prod_{i=k}^{r-1}\prod_v s_{i+1,v}$。刚证明的质量比给出精确恒等式


$$
\frac{P m_r}{N^{kf}m_k}
   =\prod_{i=k}^{r-1} L_F(i+1,\chi^{i+1}).
$$


对实数 $s\ge3$，欧拉积给出 $ |\log L_F(s,\chi^l)|\le f\log\zeta(s)\le 2f\,2^{-s}$。最后一个不等式由将 $2^{-s}$ 之后的项用 $\int_2^\infty t^{-s}dt$ 控制得到。因此所示乘积的对数的绝对值至多为 $2f\,2^{-k}$。在构造的尺度下，最终有 $2f\,2^{-k}+2f/N\le \log(1+b^{-9})$：$f$ 是 $x$ 的多项式，$k\asymp x^5$，$\log b\le x^\eta+1$，且 $\log N\ge m\log b$，其中 $m\ge\sqrt{x}$。利用 $-\log(1-N^{-k})\le 2/N$，得到


$$
Pm_r\le (1+b^{-9})(N^k-1)^f m_k . \tag{F.1}
$$


**比较中的因子.** 
以下是对填充所要求的规范化。记 $h$ 为其层次类的个数，$e$ 为张量积贝塞尔坐标的个数，$H$ 为酉子群在秩 $k$ 部分上约化的阶，并令 $J=u(k+u)$。约化幂幺群的阶为 $U=M^{f(2J+u)}$，约化贝塞尔群的阶为 $HU$，且 $d_X=he$。层次类公式为 $h=H(N^k-1)^f m_k$。要从拟合层次得到它，注意在 $f$ 个分裂层次位中每个位处的行同余指数为 $N^k-1$，因为 $\mathrm{GL}_k(\mathbb F_N)$ 在非零行上传递地作用。其余的主层次经约化指数为 $H$。由轨道–稳定化子，质量乘以层次指数；在精细层次处稳定化子平凡。这里用到了所述的层次等同以及到相应约化群上的满射性。


记 $V=(2/a_0)^f$，$c_j=2\pi^j/(j-1)!$，$v_j=\prod_{l=1}^j c_l$，$c=c_k v_k/v_r$，并令 $\Theta=\pi^{(2u+1)k}v_k/v_r$。置


$$
g_v=Mw_v/(2\pi),\quad t_{vi}=g_v^{2(u-i)}/N,\quad
 \Lambda=\prod_{v,i} t_{vi}^{k+2(u-i)},\qquad 0\le i\le u.
$$


在填充的测度中，这些标量取值为


$$
\begin{aligned}
 C_{{\rm Pois},i}&= V/\prod_v t_{vi}^2,&
 R_{k-1}&=c^{f/2}e^{-1}\prod_{v,i}t_{vi}^{k-1+2(u-i)},\\
 c_S&=\left(\frac{\pi^k}{(k-1)!N^k}\right)^f D_E^{1/4}V^k,&
 C_{\rm S}&=(HU)Uh\,c_S,\\
 \nu&=U N^{-kf} V^{-J} D_E^{u/4}/\Lambda,&
 C_{\rm dec}&=\prod_v\Theta
  \left(\frac{g_v^{2u+1}}{MN}\right)^{k-n^7}.
\end{aligned}
$$


在此式中 $e^{-1}=1/e$ 表示坐标个数的倒数。令 $W=V^n(e/\Lambda)^2/c^f$。消去一个因子 $t_{vi}$ 给出 $\prod_i C_{{\rm Pois},i}=R_{k-1}^2 W$。秩 $k$ 球面与框架之间的关系为


$$
P c^f D_E^{u/2}=c_S N^{2kf}V^{n+2J}.
$$


事实上，$s_{i+1,v}=c_{i+1}2^i/w_v^{i+1/2}$。对 $i=k,\ldots,r-1$ 作乘积消去 $v_k/v_r$，其中 $\sum_{i=k}^{r-1}i=(2u+1)(k+u)$。代入 $\prod_v w_v=a_0^f$ 即证该关系。由此得到


$$
\frac{C_{\rm S}W}{\delta I_*\nu^2}
 = \frac{H P m_r}{h}\le 1+b^{-9},
$$


其中 $I_*=(he)^2/(\delta m_r)$，且该不等式即 (F.1)。特别地，主常数在所有框架尺度的消去下保持不变。

**加性筛法误差.** 
记 $s=\sqrt{a_0}$，$Q=Ms^2/(2\pi)$，并令 $X=Q^{2u+1}/(MN)$。除以 $I_0=HUhe$ 并代入上述常数，得到


$$
\frac{C_{\rm S}W C_{\rm dec}}{e I_0\nu^2}
 =\left[
  (2/s^2)^{n+2u^2}
  \frac{s^{1-2u}}{2 M^{u(2u+1)}} X^{-n^7}
 \right]^f .
$$


为验证起见，化简前的商为 $c_S V^{n+2J} N^{2kf} C_{\rm dec}/(U c^f D_E^{u/2})$。利用 $\Theta/c=\pi^{(2u+1)k}/c_k$ 与 $C_{\rm dec}=\Theta^f X^{f(k-n^7)}$，因子 $X^{fk}$ 消去剩余的阶乘以及涉及 $k$ 的幂次。这里 $Q\ge1$，因为每个拟合的 $g_v\ge1$；且 $X^{-1}\le MN\le b^{23+60n}$。由于 $s\ge1$，$u\ge1$，且 $n+2u^2+(23+60n)n^7\le n^9$ 对 $n\ge10^5$ 成立，该商至多为 $b^{n^9 f}$。于是尺度界 $e\le b^{2kf}$，$b^{11kf}I_0\le I_*$ 与 $512000n^9\le k$ 给出：对 $t=|T|\le f$，


$$
C_{\rm S}W b^{2403n^9 f} C_{\rm dec}
    \le b^{2404n^9 f+2kf-11kf}I_*\nu^2
    \le b^{-10-6kt}I_*\nu^2 .
$$


这些尺寸界是拟合估计的一部分。特别地，最后一个不等式用到 $2404n^9f+10\le 3kf$。

最后，最终有 $f\le b/1000$，故 $(1+b^{-10})^f\le\exp(b^{-9}/1000)\le 1+b^{-9}$。在除以 $R_{k-1}^2 b^{-6kt} I_*\nu^2$ 之后，§10.5 的两个块界现在至多给出


$$
(1+z^6)\{(1+z^9)^2(1+z^6)+z^{10}\}\le 1+z^4,
 \qquad z=b^{-1}\le10^{-3}.
$$


为看出最后一个不等式，令 $y=z^4/100$，将 $z^6,z^9,z^{10}$ 各自替换为 $y$，并使用 $(1+y)^4+y(1+y)\le1+17y$，其中 $0\le y\le1$。同样的比较对空固定集也成立。这由所示的填充规范化证明了标量估计。在 §F.6 的参数化之后，块和的 Siegel 估计、给出筛法界的有限位与阿基米德核估计，以及拟合测度与层次同上述所用者的等同，仍是该应用的假设。


**除去筛法中的公共项.** 
指数 $2403n^9f$ 出现在 $Z$ 的界中，其背后有一个单独的推导。令 $A$ 为可能出现的非零项的有限集，即在筛法所用的有限位之外为整单位的那些项。记 $A^i$ 为首部可能的前 $i$ 个项。令 $J_i(p,q)$ 为其层次 $i$ 的核，其中所有未写出的项补为 1，且所有项都取其规定的局部尺度。对局部乘积的项 $y$，令


$$
F_i(y)=\sum_{p,q\in A^i} J_{i+1}((p,y),(q,y)),\qquad
 D_{i+1}=\sum_{t\in A} F_i(t),\quad D_0=\Re J_0((),()) .
$$


公共项上的对角核是半正定的，故 $F_i$ 为实数且非负。假设局部积分恒等式 $\int F_i=\Re\sum_{p,q}J_i(p,q)$ 成立，并令 $w_i(p)\ge0$ 为权重。更确切地说，假定在给出泊松常数 $P_i=C_{{\rm Pois},i}$ 的测度中，下列估计成立：

- 单侧泊松求和适用于 $F_i$，其在配对和中的非零傅里叶系数绝对值之和至多为 $\epsilon(\sum_{p\in A^i}w_i(p))^2$。

- 对末项互不相同的首部 $p,q\in A^i$，$ |J_i(p,q)|\le\epsilon w_i(p)w_i(q)$。

- $(\sum_{p\in A^i}w_i(p))^2\le \Gamma\prod_{j<i}P_j$，其中 $0\le i<n$。

第一个估计把零频率用积分恒等式算出，从而将 $D_{i+1}$ 界为 $P_i(\Re\sum_{p,q}J_i(p,q)+\epsilon(\sum_p w_i(p))^2)$。在这个不受限的首部求和中，末项相等的部分贡献为 $D_i$；其余配对由第二个估计至多贡献 $\epsilon(\sum_p w_i(p))^2$。当 $i=0$ 时没有其余配对。故


$$
\frac{D_{i+1}}{\prod_{j\le i}P_j}
 \le \frac{D_i}{\prod_{j<i}P_j}+2\epsilon\Gamma .
$$


限制在允许的末项上的顶层求和由非负性满足 $Z\le D_n$。迭代给出 $Z\le(\prod_{j<n}P_j)(D_0+2n\epsilon\Gamma)$。这里所需的拟合核界为


$$
D_0\le \frac{(1+b^{-10})^f}{\delta}
           \frac{1+b^{-6}}{b^{6k|T|}},\qquad
 \epsilon=C_{\rm dec}\,b^{2002n^9f},\qquad
 \Gamma=b^{400n^9f}.
$$


由于 $2n\le b^{n^9 f}$，这些界证明了所述的筛法不等式。它们把层次零处的质量与衰减的两种不同用法分离开来。对不等的末项 $t,s$，有限频率为 $(t^{-1}-s^{-1})/M$；当 $1/M$ 在所选位处为整时，它是这些位之外的一个非零整元素。在这些频率处的逐点衰减界提供第 2 条。第 F.8 节证明权重的界，并在整个对偶格上对显式强函数求和。真正的核必须满足那里的局部支配、积分、支撑与正性假设。


### F.2 整坐标与有理框架的分离


令 $u=\varrho$，$n=u+1$，并把有序框架写成 $F=(e_0,\ldots,e_{u-1},z)$，其中 $f_u=z$。在有理坐标中，厄米特空间是 $u$ 个双曲平面与 $X_0\perp Ez$ 的正交和，其中 $X_0$ 的格拉姆矩阵为单位阵，且 $\langle z,z\rangle=-N$。$e_i$ 与其对偶 $e_i^*$ 配对。在复位 $v$ 处，令 $\Phi_v$ 为所选嵌入，并令 $s_{va}=g_v^{u-a}/\sqrt N$（$0\le a\le u$），其中 $1\le |g_v|\le b^{23}$ 为局部尺度。换到规范化的实位基后，在框架的行和列上，第 $i$ 行第 $j$ 列的矩阵元乘以 $s_{vj}/s_{vi}$。在 $X_0$ 上取尺度 1，在 $e_a^*$ 上取 $e_a$ 的逆尺度。规范化格拉姆算子 $J$ 交换每个双曲对，在 $X_0$ 上为恒等，并以 $-1$ 作用于 $z$。特别地 $\|J\|=1$。


**两族代数整数.** 
令 $B_c$ 为有限阿代尔类基。在标准格基中，把中间列 $x$（即 $X_0$ 的一列）替换为 $x/\bar\pi+z/N$，其中 $\pi\bar\pi=N$；然后以在 $X_0$ 上等距作用的类代表元移动该基。每个 $B_c$ 固定框架的各列，并保持沿 $e_i$ 的行不变。其整格拉姆矩阵 $J_{\rm lat}=B_c^*J_{\rm rat}B_c$ 与类无关：被改动的列的厄米特长度的平方为 $1/N-1/N=0$，配对为 $-1$，即与 $z$ 的配对。对每个有理项 $g$，若 $K=B_c^{-1}gB_{c'}$ 在有限位处为整，则两族


$$
Z_{ja}(g)=\langle f_j,g f_a\rangle,\qquad
 A_{ia}(g)=(g f_a)_{e_i}\quad(0\le i<u)
$$


都属于 $\mathcal O_E$。事实上 $Z_{ja}(g)$ 作为 $(f_j,f_a)$ 元出现在 $J_{\rm lat}K$ 中，而 $A_{ia}(g)$ 是 $K$ 的相应行与列。这些等式在整除 $N$ 的位处也成立。


**引理 F.1.** 
令 $\rho=b^{37n}R$，$R\ge1$。在规范化基中，令 $y_v$ 为满足 $\|y_v^{-1}f_j\|\le\rho$ 且贝塞尔长度至多 $b^{6n+2}R$ 的点。假设对如上所述的有理项 $g$（记 $g_v$ 为其规范化矩阵）有


$$
\delta_{va}:=\|y_v^{-1}(g_v-1)f_a\|<(N\rho)^{-1}
 \qquad\text{for all }v,a.
$$


则 $gF=F$。

**证明.** 
由所示的基变换，


$$
|\Phi_v(Z_{ja}(g)-Z_{ja}(1))|
 \le |s_{vj}s_{va}|^{-1}\,\|y_v^{-1}f_j\|\,\delta_{va}
 \le N\rho\,\delta_{va}.
$$


这是对规范化格拉姆算子应用柯西–施瓦茨不等式，其中用到该形式在 $y_v$ 下的不变性。若一个代数整数在每个所选嵌入下的模都严格小于 1，则由其绝对范数知它为零。因此每个配对都与其对恒等元的值一致。与 $e_i$ 及 $z$ 的配对给出应有的对偶坐标与 $z$ 坐标，即 $g f_a$ 的坐标。酉性给出与 $f_a$ 相同的长度。这些坐标固定之后，差不可能有 $X_0$ 分量：长度的剩余贡献是其在某个复嵌入下各绝对坐标的平方和。因此 $(g-1)f_a=\sum_{i<u}d_i e_i$，其中 $d_i=A_{ia}(g)-A_{ia}(1)\in\mathcal O_E$。

固定 $a$ 并对 $i$ 递降。在 $d_j=0$ 对 $j>i$ 成立之后，第 $i$ 行（任取贝塞尔幂幺元 $w$ 作用于 $(g_v-1)f_a$ 所得者）等于 $\Phi_v(d_i)s_{va}/s_{vi}$，这是各向同性旗上的单位三角性所致。贝塞尔子群分裂为一个幂幺群与一个紧的中间等距之积，后者在规范化欧氏度量下等距作用。于是定义长度的下确界允许取得幂幺元 $w$，使 $\|w y_v\|\le b^{6n+2}R$（长度中的加性项 1 吸收了对下确界的逼近）。由此得到


$$
|\Phi_v(d_i)|\le b^{23u}\|w y_v\|\delta_{va}
 \le b^{23u+6n+2}R\,\delta_{va}\le\rho\,\delta_{va}<1 .
$$


范数论证给出 $d_i=0$，归纳完成。∎


**支撑与轨道权重.** 
在有理框架坐标中取一个约化截断，其支撑为：格拉姆–施密特系数矩阵中对角线以上的元素（在阿基米德重标度之前）落在 $M\mathcal O_E$ 的一个上确界半径为 $b^{26}$ 的剩余代表区域中。在指标 $a<j$ 处，重标度把这些元素乘以模至多为 1 的 $s_{vj}/s_{va}$。$y_v^{-1}F$ 的相继正交残差的长度至多为贝塞尔长度：残差范数在旗上的单位三角作用下不变，且每个残差都被相应列经这种移动后的范数所控制。在规范化坐标中，$\|(wy_v)^{-1}\|=\|wy_v\|$，这是由 $J$-酉性得到的。于是每个框架向量的范数至多为 $n b^{26}\ell(y_v)\le b^{27}\ell(y_v)$。在 §10.5 的长度子水平集上，这至多为 $\rho$。对起始类相同的两个有贡献项 $p,q$，对 $p^{-1}q$ 在 $p^{-1}y$ 处应用引理 F.1。相对项在两个终止类基之间为整，因为原来的有限矩阵可逆且为整。因此不同的有理框架在嵌入上列范数的最大值中距离至少为 $(N\rho)^{-1}$。

若框架与约化都一致，则 $p^{-1}q$ 固定 $F$，且在移动后的基中具有平凡的有限约化。它对 $X^\perp/X$（其中 $X=\langle e_i\rangle$）的分量固定 $z$，从而在 $X_0$ 上等距作用。拟合层次在这个正定因子上限制为源层次：主同余元素在商上的中间分量属于这个层次。由此可知终止代表元定义同一个源双陪集。该层次处的自由性于是使有理正定分量成为恒等。因此相对项属于固定该框架的同余幂幺元。在纤维中固定一个项之后，取相对元素可知每个其他项都给出一个不同的这种幂幺元。对于在类幂幺群平移下之和为 1 的截断，非负性把该纤维的权重界为一。


**在所需尺度上构造截断.** 
现在我们为拟合模型的自由层次与类基构造刚才所用的约化截断。记 $\Gamma_c$ 为 $c$ 处主同余子群中的有理贝塞尔幂幺元，$\Gamma_c^0$ 为其中逐点固定框架者。我们计算 $\Gamma_c$ 在 $F$ 上的像。它由所有上单位三角的 $n$ 乘 $n$ 矩阵组成，这些矩阵对角线以上的元素属于 $M\mathcal O_E$。事实上，$(g-1)/M$ 在移动后的基中为整（$g\in\Gamma_c$）。在分裂层次素数处，只需对每一对中选定的成员施加同余：由酉性可恢复共轭成员上的逆伴随同余，因为格的格拉姆矩阵是幺模的。在其余每个位处 $M$ 是单位。因此上面算出的顶行坐标给出该上单位三角群中的包含。

为证满射性，固定 $i<j$ 与 $a\in\mathcal O_E$。存在类格上为整的有理线性泛函 $\lambda$，满足 $\lambda(f_l)=a\,\mathbf1_{l=j}$，且在 $X_0$ 外的其他标准基向量上为零。事实上 $aB_c^{-1}$ 的相应阿代尔行在这些位置具有规定的元素。格上的整性是关于其余有限阿代尔元素的开放条件，故加性强逼近在 $X_0$ 上提供有理元素。记 $\lambda=\langle v,\cdot\rangle$。类格自对偶（被改动的两列格拉姆块的判别式为 $-1$），故 $v$ 属于它。令 $x=e_i$，于是 $\langle x,v\rangle=0$。取 $\tau=-M\zeta_3\in\mathcal O_E$，则 $\tau+\bar\tau=M$。记 $v^\flat=\langle v,\cdot\rangle$，则映射


$$
g=1+M\bigl(xv^\flat-vx^\flat-\tau\langle v,v\rangle x x^\flat\bigr)
$$


保持该形式。展开 $g^*J_{\rm rat}g$ 时，平方项为 $M^2\langle v,v\rangle (x^\flat)^*x^\flat$，线性项与之相消。该公式为整，且在移动后的层次处与 1 同余。它固定 $e_l$（$l\le i$），只向后续各向同性框架向量添加 $e_i$ 的倍数，并在中间商上平凡作用；于是对偶旗上的伴随作用随之确定。因此它属于 $\Gamma_c$。在框架上其矩阵为 $1+aM E_{ij}$，因为 $x^\flat$ 在框架上为零。这些初等矩阵通过依次消去上对角线生成所指的群。其核为 $\Gamma_c^0$。

加性格 $M\mathcal O_E$ 在 $\mathbb C^f$ 中有一个上确界半径至多 $b^{26}$ 的 Borel 代表区域。对定理 3.1 中的域，由两个导子互素可知，$2f$ 个元素 $\zeta_{q_1}^a,\sqrt{-d}\,\zeta_{q_1}^a$（$0\le a<f$）构成代数整数的一个有理基。它们的 Minkowski 像是实基。在此基中取整坐标，对其 $M$ 倍生成的子格给出至多 $Mf(1+\sqrt d)/2$ 的覆盖半径。较大的格覆盖半径不会更大。由于 $M\le b^{22}$，$f\le q_1\le b$ 且 $d$ 固定，最终该断言成立。在上确界范数下选取最近的代表，并在有限多个极小代表中按字典序打破平局。由离散性与可数性，所得区域是 Borel 的。

令 $T(y)$ 为用格拉姆–施密特残差表示框架的上单位三角矩阵，再经对角尺度共轭还原。当 $y$ 被 $\gamma y$（$\gamma\in\Gamma_c$）替换时，该矩阵右乘 $\gamma$ 的逆框架矩阵。这是因为把较早的列加到某一列上保持其正交残差；对角共轭恢复原来的有理系数。按超对角线递增的次序，把 $T(y)$ 的元素约化到所选加性代表区域中。右乘 $1+M a E_{ij}$ 使元素 $(i,j)$ 改变 $Ma$，只影响该列中更远的超对角线。每个加性代表的存在性与唯一性现在恰好给出一个 $\Gamma_c^0$ 的陪集，它把 $y$ 映入该约化集。

最后，$\Gamma_c^0$ 在无穷远处是离散的。紧的阿基米德集只允许有限多个满足固定有限位格条件的有理矩阵，因为其元素的分母有界且共轭有界。其左平移自由作用存在 Borel 基本集：用可数多个开集覆盖所处李群，使每个开集与其不同平移不相交，并舍去被更早开集覆盖的轨道。把该基本集的示性函数与约化集的示性函数相乘。它在 $\Gamma_c$ 上的和恰为 1，因为约化选出了一个陪集，而第一个示性函数在该陪集中选出一个元素。对任何非负可测、其平移之和为 1 的 $\Gamma_c^0$ 截断，同样的结论成立。因此，无论最后一个选择如何，振幅中所用的类截断都具有支撑与权重性质。

因此在构造的尺度上，对拟合的自由层次、整类基、阿基米德尺度与上述约化截断定义，F4 随之成立。具有这些数据的实际填充的存在性 (F0) 及其与周期映射的等同 (F1) 是分别的要求。有限与阿基米德基的计算以及约化截断的构造分别对应[框架整性](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/Unfolding/Terms.lean#L618)、[框架分离](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/Unfolding/Packing.lean#L286)与[盒划分](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/Unfolding/ReducedPoints.lean#L637)。


### F.3 层次素数处的倒判别式求和


记 $h=\varrho+1$，$H_0=b^{h^3 f}$，$\tau=b^{kf/4}$。我们把 §10.5 中的一个格估计与近项能够落在某个格上的重数分离开来。令 $\Lambda$ 为秩 $k$ 的标准正定厄米特格（在 $\mathcal O_E$ 上）的亏格中的任一格。它在有限位处自对偶。对有理张成中的秩 $s$ 格 $A$，记 $A^\#$ 为其在此处的厄米特对偶，并记 $d(A)=[A^\#:A]^{1/2}$（此处 $A$ 为整格）。这些指标均以基数计。它是格拉姆行列式有限指数的正平方根，即配对计数所用的判别式约定。特别地，$d(B)=i\,d(A)$ 对 $B\subset A$ 成立，其中指数为 $i$。


**引理 F.2.** 
设 $s+j=k$。对层次素数处的每个行陪集 $y$，令 $t_y$ 为它在 $\Lambda$ 上模理想 $\mathfrak n$ 的整行，而该理想的范数为 $N^f$。假定这些 $t_y$ 互不相同。对每个 $y$ 取所有秩 $s$ 子格 $B\subset\Lambda$，满足 $t_y(B)=0$ 且 $d(B)\le H_0$。在填充的尺度下，它们的总权重满足


$$
\sum_y\sum_B d(B)^{-k}
 \le (N^f)^j H_0^{2\varrho+6}
 (200fk\delta_E)^{f(k+1)j}\,2^k .
$$


这里 $\delta_E$ 是根判别式，$(\varrho+1)2f\le2^{2\varrho}$ 是填充的域次数界。

**证明.** 
令 $V=EB$，$A=\Lambda\cap V$，$d=d(A)$，$i=[A:B]$。模 $\mathfrak n$ 湮灭 $B$ 的所有行的数目至多为 $i(N^f)^j$。事实上，在 $\mathfrak p^m\Vert\mathfrak n$ 处局部地，把饱和直和项 $A_{\mathfrak p}$ 的基扩充为环境基，并在其中把 $B_{\mathfrak p}$ 对角化，初等因子指数为 $a_1,\ldots,a_s$。对 $q=\operatorname{N}\mathfrak p$，有 $q^{mj+\sum_a\min(a_a,m)}$ 种行的选择。对所有素数相乘即得该断言，对移动基中的格亦然。这里实际行陪集对应的行，是 $y^{-1}$ 在幺模格坐标中被指定的那些行。同余的逆行使 $y^{-1}y'$ 落在行稳定化子中，并给出同一陪集。

令 $\mu=2\varrho+4$。由于 $di\le H_0$ 且 $i,d\ge1$，


$$
i(di)^{-k}\le H_0^{\mu+2} d^{-(k+1)} i^{-(s+\mu)}.
$$


对固定的 $V$，$i^{-(s+\mu)}$ 在其有限指数子格上的和至多为 $2^k$。在有限位处，秩 $s$ 的自由模中子格的级数为 $\prod_{a=0}^{s-1}(1-q^{a-z})^{-1}$：赋值环上的三角基在每个主元处给出一个对角指数，而在主元上方给出剩余类。$z=s+\mu$ 处的欧拉积被 $\zeta_E(\mu)^s$ 控制。事实上 $\zeta_E(\mu)\le\zeta(\mu)^{2f}$，且由积分比较有 $\log\zeta(\mu)\le 2^{-\mu}(1+2/(\mu-1))$。所示的域次数界使 $2f\log\zeta(\mu)<\log 2$。

为清楚起见，其余关于子空间的和满足


$$
\sum_{\operatorname{codim} V=j} d(\Lambda\cap V)^{-(k+1)}
 \le (200fk\delta_E)^{f(k+1)j}.
$$


$j=0$ 的情形由自对偶性得到。对 $j>0$ 令 $A'=\Lambda\cap V^\perp$。饱和性与自对偶性在基数上等同 $A^\#/A$ 与 $(A')^\#/A'$：配对的限制局部地把 $\Lambda$ 满射到 $A^\#$ 上，因为 $A$ 局部为直和项，而其核为 $A'$。因此两个商的基数都等于 $\Lambda/(A+A')$ 的基数。在把平方长度在 $f$ 个复位上求和的欧氏范数中，$A'$ 在其实张成中的余体积为 $(2^{-f}\sqrt{|D_E|})^j d(A)$。为看出这一规范化，取 $A'$ 的一个伪基。其复格拉姆矩阵在每个所选嵌入下的行列式以一次幂进入实余体积。系数理想以其绝对范数进入。通过在局部取厄米特配对的行列式可知，它们与格拉姆因子的乘积为 $[(A')^\#:A']^{1/2}$。其余因子是 $j$ 个 $\mathcal O_E$ 的副本的 Minkowski 余体积。

令 $m=2fj$，并令 $\lambda_a$ 为 $A'$ 的欧氏相继极小。Minkowski 第二定理（利用单位球内边长为 $2/\sqrt m$ 的立方体）给出 $\prod_{a=1}^m\lambda_a\le m^{m/2}\operatorname{covol}(A')$。可以选取 $E$-线性无关的向量 $X_1,\ldots,X_j$，使得 $\|X_{a+1}\|\le\lambda_{2fa+1}$（$0\le a<j$）：前面的 $E$-张成实维数为 $2fa$。因此


$$
(\prod_a \|X_a\|)^{2f}\le (8fj\delta_E)^{fj}d(A).
$$


所选元组由正交性确定 $V$。每个非零 $x\in\Lambda$ 满足 $\|x\|\ge1$，因为从其厄米特范数到 $E^+$ 的迹是正整数。于是这些点是 $1$-分离的。令 $D=2fk$，$p=2f(k+1)$。半径 $1/2$ 的不相交球给出 $\#\{0<\|x\|\le R\}\le(1+2R)^D$（$R\ge1$）。对 $pR^{-p-1}\,dR$ 积分把 $\sum_{x\ne0}\|x\|^{-p}$ 界为 $3^D p/(p-D)=3^D(k+1)\le5^p$（最后一个不等式由 $k+1\le(5/3)^{2k}$ 得到）。把所有元组上的乘积界求和，并利用 $j\le k$ 与 $8\cdot5^2=200$。这证明了子空间求和；再乘以前面的各个界，即得引理。∎

**类重数与配对重数.** 
对自由的源层次，各类具有相等的商测度。假设其行商的大小为 $Y\ge(N^k/b)^f$，且平移后的类格通过一个有理酉等距与 $\Lambda$ 中相应行模 $\mathfrak n$ 的核等同。在带概率测度的紧阿代尔商上对引理 F.2 的一致行界积分。右平移保持该测度，故除以 $Y$ 即得关于各类的平均。在拟合的尺度下


$$
b^f H_0^{2\varrho+6}2^k\le\tau,\qquad
 N^f(200fk\delta_E)^{f(k+1)}\le\tau .
$$


第一个比较用到 $k\le f$，$b\ge2$ 与 $2+h^3(2\varrho+6)\le k/4$。第二个用到 $N\le b^{60h}$，$(200fk\delta_E)^{1000}\le b$ 与 $60h+(k+1)/1000\le k/4$。因此 $d(B)^{-k}$ 在各类及其合格格上的和至多为 $\#\{c\}\tau^{j+1}/N^{kf}$。

最后，假定每个近对确定一个公共标签，以及一个秩 $(k-j)$、判别式至多 $H_0$、包含在两个项格中的公共格，且配对判别式等于该公共格的判别式。所需的单项估计是：在固定第一类、标签与这样的格时，可能的项至多有 $b^{2000h^6(j+1)f}$ 个，其中第二类计为项的一部分。因此一个纤维中有序对的数目至多为该界的平方。当 $j\le h^3$ 且 $k\ge512000 h^9$ 时，该平方至多为 $\tau$。对标签求和并乘以前面的类和，得到 $C_p\tau^{j+2}$，其中 $C_p=\#\{\text{labels}\}\#\{c\}/N^{kf}$。
在所指出的拟合数据与单项重数之下，这证明了 §10.5 中的倒判别式归约。对所有近对使用这一有界判别式计数，需要几何界 $d\le H_0$，此外还需要 $j\le h^3$；源码在[规范比较](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/RemainingTerms/Sum.lean#L90)中把它们一起导出。界定各个对权重的局部胞秩估计与规范估计是分别的输入。[行计数](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/RemainingTerms/LatticesOfCorank.lean#L373)、[子空间求和](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/RemainingTerms/SiegelLemma.lean#L630)与[配对估计](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/RemainingTerms/Count.lean#L187)给出了相同的规范化。


### F.4 层次投影子中的主 Hall 因子


令 $k=\mathbb F_q$。本小节中 $P$ 表示 $k$ 上首一不可约多项式，满足 $P(0)\ne0$，次数为 $d\ge1$。固定单射特征 $T:\overline{k}^{\times}\to\mathbb C^{\times}$，并取 $\alpha$ 为 $P$ 在 $k_d=\mathbb F_{q^d}$ 中的一个根。记 $T(\alpha)=\exp(2\pi i a/(q^d-1))$，并令 $\eta=T^a$。在 $k_d^\times$ 上结果只依赖于 $a\bmod (q^d-1)$。对应 $\alpha\mapsto\eta|_{k_d^\times}$ 是从一个循环群到其对偶的同构，并与 $q$ 幂映射交换。因此 $\eta|_{k_d^\times}$ 是正则的，即其 Frobenius 轨道大小为 $d$。

定义主因子的 Hall 公式如下。对 $g\in\operatorname{GL}_d(k)$，令 $V=k^d$ 为 $k[X]$-模，其中 $X$ 以 $g$ 作用。记 $\mu(0,W)$ 为其子模格的 Möbius 函数。若 $\beta_\eta(h)$ 按代数重数把 $\eta$ 在 $h$ 的特征值上求和，则


$$
\tau_P(g)=(-1)^d\sum_{W\subseteq V\,\text{a submodule}}
       \beta_\eta(g|_W)\mu(0,W).
$$


事实上，与常函数 1 作 Hall 积即在不变子空间上求和，而其 Hall 逆在一个模上的取值由定义递推给出 Möbius 函数。这些分别是投影子中所用的[特征值和与 Hall 积](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/LocalGL/Green/HallAlgebra.lean#L549)与[秩与符号约定](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/LocalGL/Green/TauFunctions.lean#L133)。

**引理 F.3.** 
函数 $\tau_P$（定义在 $\operatorname{GL}_d(k)$ 上）是附着于 $\eta|_{k_d^\times}$ 的轨道的尖点特征。其在恒等元处的值为 $\prod_{j=1}^{d-1}(q^j-1)$。


**证明.** 
只有半单的 $W$ 有贡献。事实上，对非半单模 $W$，其基座（所有单子模之和）非零且为真子模。对长度归纳可知每个真非半单子模上的值消失。其余真子模上 Möbius 值之和等于基座的整个子模格上的和，故为零。Möbius 递推给出 $\mu(0,W)=0$。

对特征多项式的每个不同的首一不可约因子 $H$，令 $s_H=\deg H$，$Q_H=q^{s_H}$，并令 $m_H$ 为 $k[X]/(H)$ 在 $V$ 的基座中的重数。每个非零半单子模由 $\mathbb F_{Q_H}^{m_H}$ 的子空间确定。记 $n_H$ 为其维数，$B_H=\sum_{H(z)=0}\eta(z)$（对互不相同的根求和）。则 $\beta_\eta(g|_W)=\sum_H n_H B_H$。对维数为 $n$、定义在 $\mathbb F_Q$ 上的向量空间，其 Möbius 值为 $(-1)^n Q^{\binom n2}$。这可由 Möbius 递推与有限 $q$-二项式恒等式


$$
\sum_{n=0}^{m}{m\brack n}_Q(-1)^n Q^{\binom n2}u^n
       =\prod_{j=0}^{m-1}(1-Q^j u),
$$


其中高斯系数计数 $n$ 维子空间得到。Möbius 值在格的乘积上相乘。由此可知，乘以 $(-1)^d$ 之前的无符号 Hall 和为


$$
\left.
 \left(\sum_H B_H u_H\frac{\partial}{\partial u_H}\right)
 \prod_H\prod_{j=0}^{m_H-1}(1-Q_H^j u_H)
 \right|_{u_H=1\ \mathrm{for\ all}\ H}.
$$


若有两个或更多不同的因子，则每一项都消失。若只有一个因子 $H$，则 $\tau_P(g)$ 的值为


$$
(-1)^{d-1}
       \left(\sum_{H(z)=0}\eta(z)\right)
              \prod_{j=1}^{m_H-1}(1-q^{s_H j}).
$$


此时 $s_H\mid d$，故求和中出现的根落在 $k_d$ 中。此外，在标量扩张后 $m_H=\dim_{k_d}\ker(g-z)$，这可在每个循环准素直和项上看出。这些在所有共轭类上的值与 Green 的尖点特征公式（对正则特征 $\eta|_{k_d^\times}$）一致，其形式由 D. Prasad 在 *The space of degenerate Whittaker models for general linear groups over a finite field*, Int. Math. Res. Not. (2000), no. 11, [定理 2，第 581–582 页](https://repository.ias.ac.in/36158/1/36158.pdf) [24] 中陈述。在 $g=1$ 处取 $H=X-1$，$m_H=d$，$B_H=1$。$(-1)^{d-1}$ 的两个因子相消。∎

对无平方因子的标签，拟合特征按定义就是这些主因子的 Hall 积，从而是它们的抛物诱导。不同的不可约多项式给出不同的尖点标签（其次数不同，或其 Frobenius 轨道不同）。于是 §10.4 的无平方因子标签论证与旗计数直接适用于带正号的拟合特征。这解决了 F7 中有限主特征的等同问题。F7 中内形式的比较与阿基米德形式度的匹配涉及不同的对象。


### F.5 良好投影子的可变误差界


令 $G=G_0\times G_1$ 为两个层次素数处的剩余群。把每个因子视为 $G$ 的子群。记 $X$ 为复希尔伯特空间，其正交基由拟合的类与贝塞尔坐标标定，$d_X=\dim X>0$；并记 $Y$ 为带 Petersson 度量的主层次目标空间。记 $C$ 为从源形式到这些坐标的同构。若 $J$ 为主层次，$\nu>0$ 为拟合幂幺余体积，$\Pi$ 为 Poincaré 映射，则固定单个算子


$$
P=(\operatorname{vol}(J)\nu)^{-1/2}\Pi C^{-1},\qquad
       q_g=P^*\rho(g)P ,
$$


其中 $\rho$ 是在 $Y$ 上的酉剩余群作用。两个矩不等式都使用这个 $P$。这里所需的展开把 $q_g$ 的每个块与其全振幅和除以 $\nu$ 后的共轭等同。在标量层面，这由未标度映射的、带因子 $\operatorname{vol}(J)$ 的拟合 Petersson 恒等式得到，因为内积使用缩放因子的两个副本。对实际拟合函数的周期到级数恒等式与 Petersson 恒等式是这一等同的假设。源码给出了[坐标映射与标度](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean#L153)与[展开块恒等式](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean#L168)。

令 $R\subseteq G$ 为约化贝塞尔子群，$r$ 为其在 $X$ 上的酉表示（在 $R$ 外延拓为零）。假设拟合等变性 $\rho(s)P=Pr(s)$ 对 $s\in R$ 成立。令 $E_g=q_g-r(g)$。则对 $s\in R$ 有 $E_{sg}=r(s)E_g$ 与 $E_{gs}=E_g r(s)$。定义非负误差


$$
h_R^2=\frac{1}{|R|d_X}\sum_{s\in R}\|E_s\|_{\mathrm{HS}}^2,\qquad
 h_i^2=\frac{1}{|R|d_X}\sum_{g\in R G_i}\|E_g\|_{\mathrm{HS}}^2
 \quad (i=0,1).
$$


对 $t\in G_i$，假设对角贝塞尔迹恒等式 $\operatorname{tr}r(t)=d_X\psi_i(t)$，其中 $\psi_i$ 是约化幂幺特征，在其支撑外延拓为零。记


$$
\overline\psi_i^{\,\mathrm{cl}}(t)
     = |G_i|^{-1}\sum_{v\in G_i}\psi_i(vtv^{-1}),\qquad
  K_i=\sum_{t\in G_i}|\overline\psi_i^{\,\mathrm{cl}}(t)|^2 .
$$


特征平均已规范化；定义 $K_i$ 的求和未规范化。$t$ 经 $G$ 共轭后得到相同的平均，因为另一因子与 $t$ 交换。因此全群界 (10.11) 蕴含 $K_i\le2$。

记 $e_i$ 为 $\mathbb C[G_i]$ 中的自伴良好中心幂等元，并记 $x_i=1-e_i=\sum_{t\in G_i}x_i(t)t$。令 $a_i=x_i(1)$，$Q=\rho(e_0)\rho(e_1)$。$e_0\otimes e_1$ 在 $(g_0,g_1)$ 处的系数是两个和之积，这两个和分别遍历在各自素数处含本原成员的允许标签元组。展开恰好对实际目标投影子中出现的良好标签族求和。这逐系数证明了两个投影子对同一标签幂等元相等。见[张量恒等式](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean#L197)。

**命题 F.4.** 
在以上恒等式与约定下，每个子空间 $Z\subseteq X$ 满足


$$
\|QP\operatorname{pr}_Z\|_{\mathrm{HS}}^2
 \ \ge\ \dim Z-d_X\left(h_R+
     \sum_{i=0}^1\bigl(h_i+\sqrt{a_i K_i}\bigr)\right).
$$


**证明.** 
对 $s\in R$，$E_s=(P^*P-1)r(s)$，故 $\|P^*P-1\|_{\mathrm{HS}}=h_R\sqrt{d_X}$。在希尔伯特–施密特内积中与 $\operatorname{pr}_Z$ 配对给出 $\|P\operatorname{pr}_Z\|_{\mathrm{HS}}^2\ge\dim Z-h_R d_X$。

固定 $i$ 并令 $x=x_i$。在 $\ell^2(G;\operatorname{End}(X))$ 上（使用计数测度与希尔伯特–施密特纤维），令 $(T_x F)(g)=\sum_{t\in G_i}x(t)F(gt)$。右平移是酉的并构成表示，故 $T_x$ 是正交投影。把它作用于 $F(g)=\mathbf1_{R G_i}(g)E_g$。对每个 $s\in R$，$(T_xF)(s)=r(s)\sum_t x(t)E_t$。于是


$$
|R|\Big\|\sum_t x(t)E_t\Big\|_{\mathrm{HS}}^2
     \le \|T_x F\|_2^2\le\|F\|_2^2=|R|d_Xh_i^2 .
$$


因此 $\sum_t x(t)E_t$ 的绝对迹至多为 $d_X h_i$。对贝塞尔部分，$x$ 的中心性允许把 $\psi_i$ 在共轭类上平均。$x^*x=x$ 的恒等系数给出 $\sum_t|x(t)|^2=a_i$。故


$$
\left|\sum_t x(t)\operatorname{tr}r(t)\right|
        \le d_X\sqrt{a_i K_i}.
$$


把两份贡献相加，即把 $\|\rho(x_i)P\|_{\mathrm{HS}}^2 =\operatorname{tr}(P^*\rho(x_i)P)$ 界为 $d_X(h_i+\sqrt{a_iK_i})$。由于两个投影交换，作为正算子有 $1-Q\le\rho(x_0)+\rho(x_1)$。把源限制到 $Z$ 只会减小被丢弃部分的希尔伯特–施密特范数平方。从第一个界中减去这两份损失即证该断言。∎

例如，算术界 $h_i\le b^{-6}$，$a_i\le b^{-8}/2$ 与 $K_i\le2$ 蕴含 (10.2)，因为 $h_R\le h_i$，且 $3b^{-6}+2b^{-4}\le5b^{-4}$ 对 $b\ge1$ 成立。在构造的尺度上，若关于 $h_i,a_i$ 的前述界成立，则只需 $K_i=O(b^{6-\delta})$（对某个固定的 $\delta>0$），且在固定参数处隐含常数一致。事实上总损失为 $O(b^{-6}+b^{-1-\delta/2})=o((32b x^{202})^{-1})$，因为 $\log x=o(\log b)$。这专门为投影不等式放宽了特征输入。完整的矩仍有其自身的假设。

作为比较，拟合部分的源码引用了[非贝塞尔平方和](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/Unfolding/Moments.lean#L446)、[对角迹](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/Unfolding/Moments.lean#L751)、[特征质量](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/Unfolding/Moments.lean#L991)与[坏幂等元质量](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean#L221)。它们给出 $QP$ 的[投影估计](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean#L257)。[完整估计](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean#L270)使用同一个 $q_g$，并按所选位重新标定乘积群——这是一个保持未规范化求和的双射。


### F.6 开胞腔块的有理参数化


在 Witt 基下把厄米特空间写成 $X\oplus H\oplus X^*$，其中 $X$ 具有有序基 $e_1,\ldots,e_u$，$X^*$ 具有其对偶的各向同性基，且 $H=X_0\perp Ez$，其中 $X_0$ 是标准正定的，$h(z,z)=-N$。约定 $h$ 关于第二个变量是线性的。令 $U$ 为 $X$ 中完整旗的稳定化子的幺幂根。对 $g$，记 $D_j$ 为 $j$ 阶前导子式，即 $(e_1,\ldots,e_u,z)$ 与其 $g$-像的配对矩阵的该阶子式，并令 $D_0=1$。


**有理标准形.** 若 $D_j\ne0$ 对 $1\le j\le u$ 成立，则存在唯一表达式 $g=v w_p\sigma v'^{-1}$，其中 $v,v'\in U(E)$、$p_i\in E^\times$，且 $\sigma$ 固定双曲对并按等距作用在 $H$ 上。这里 $w_p e_i=p_i e_i^*$，$w_p e_i^*=\bar p_i^{-1}e_i$，且 $w_p$ 在 $H$ 上是恒等。事实上，在第一个双曲对中令 $p=h(e_1,g e_1)$。各向同性列 $g e_1/p$ 在其正交分裂中具有形式 $e_1^*+y+c e_1$，其中 $c+\bar c=-h(y,y)$。存在幺幂等距 $v_1$，它固定 $e_1$、把 $e_1^*$ 送到该列，并把中间向量 $h_0$ 送到 $h_0-h(y,h_0)e_1$。于是 $(v_1 w_1(p))^{-1}g$ 固定 $e_1$。任何固定 $e_1$ 的等距都分解为其在 $e_1^\perp/E e_1$ 上诱导等距的延拓与一个同形幺幂元素之积：去掉诱导等距之后，$e_1^*$ 的像确定 $y,c$，而配对保持性确定其余各列。在商上迭代。左、右旗幺幂元素保持每个前导子式（它们用单位三角运算作用于前 $j$ 个框架向量，当最后一个向量是 $z$ 时亦然）。因此逐次的主元是 $p_i=D_i/D_{i-1}$，递归可运行到底。对唯一性，两个表达式具有相同的主元。中间等距也被确定：$X^\perp/X$ 上由类对 $a,g^{-1}a$ 构成的关系（其中 $a\in X^\perp\cap g X^\perp$）在两个幺幂元素下不变，而对 $w_p\sigma$ 它是 $\sigma|_H$ 的图像，第二个坐标作为输入。最后 $w_p\sigma$ 把 $U$ 共轭到相反的旗幺幂群；由相反次序的块三角性，二者交为平凡。这确定了两个幺幂元素。


**最后一项与各块.** 对 $t=h(z,\sigma z)$，记 $\sigma z=\omega-(t/N)z$，其中 $\omega\in X_0$。保持其长度给出


$$
t\bar t-N^2=N h(\omega,\omega).
$$


$w_p\sigma$ 的框架行列式与次末子式分别为 $t\prod p_i$ 与 $\prod p_i$。因此非零判别式条件迫使 $\omega\ne0$，且在每个阿基米德位处 $|t|_v^2>N^2$（通常的复绝对值）。它还给出 $t=D_{u+1}/D_u$。


对贡献的截断项，两个阿基米德自变量都具有至多 $b^{6n+2}$ 的 Bessel 长度，其中 $n=u+1$。用 §F.2 的类同余幺幂元素把它们各自独立地移到其约化盒中。现在每个框架列的范数至多为 $b^{37n}$。两个框架的配对（用其尺度换算回来）的模至多为 $Nb^{74n}\le b^{134n}$，因为 $N\le b^{60n}$；由类基计算，相应的有理配对是代数整数。它们的前导子式不受两个上单位三角框架运算影响。把 $j$×$j$ 行列式（对 $j\le n\le b$）展开，可把其在每个嵌入下的模平方界为 $n^{2n}b^{268n^2}\le b^{270n^2}$。只有有限多个代数整数满足此界。令 $A$ 等于该有限集的非零元之比组成的集合。则所有 $p_i$ 与 $t$ 都属于 $A$。对固定的类 $c,c'$、约化 $s$ 与链 $\Lambda$，由图像描述，每个贡献项都有相同的 $\sigma$。假定截断振幅绝对可和，则先对 $U(E)\times U(E)$ 求和、再对有限多个头 $p\in A^u$ 求和，恰好给出截断块：对每一项施加原来的类与约化限制。有理标准形证明该参数化的单射性，而绝对可和性为重新分组提供依据。跨块地，$(c,c',s,\sigma)$ 确定 $\Lambda$，从而确定该块。因此对这些块和求平方和不会带来重数。只需界住每个有限集合，然后取上确界。


对移动后框架中的整代表元，同样的消元在某个有限共轭稳定集之外可行，该集合包含主元的支撑、它们的逆、层次以及框架分母：每一步只除以它的主元或其共轭，并使用整厄米特配对。$X_0$ 上的类变换固定双曲对与 $z$，故消元后的中间因子是类平移后的中间等距。这解释了有限位和中楼层群因子的整性条件。绝对收敛与所得轨道积分的界是另行进入的。


上述有理消元与链等同对应于[有理消元](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L289)、[唯一性](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L374) 与[中间等距的图像](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/Unfolding/Link.lean#L309)。块的重编号出现在[对头求和](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/MainTerm/GlobalToLocal.lean#L383) 中。


### F.7 从开胞腔能量到完整矩


下面的转移使对主导开胞腔误差的依赖变得显式。它还给出一个充分的替代，用来替换 F6，同时保留原稿的其余误差。令 $P=(\operatorname{vol}(J)\nu)^{-1/2}P_{\mathrm{raw}}$，其中 $J$ 是主层次，$\nu$ 是幺幂余体积，坐标取在标准正交的拟合源坐标中。对酉剩余群作用 $\rho$，令


$$
\beta(s)=\|P^*\rho(s)P\|_{\mathrm{HS}}^2,\qquad
 I_*=d_X^2/(\deg_{\mathrm{Bess}}\,m_r).
$$

这里 $m_r$ 是定亏格质量。对这个 $P$，周期到级数的等同说明：其平移后的格拉姆块等于完整振幅和除以 $\nu$，相差复共轭的选定约定。特别地，下面所有和都针对这一个 $P$。对第一个层次素数上方一组选定位 $T$，以及在 $T$ 中每个位处的一个非零框架向量，令 $K_T$ 为它们的联立固定子，并令 $A_T=b^{-6k|T|}I_*$。记 $M_T=\sum_{s\in K_T}\beta(s)$。在对 $T$ 取极大时，向量的选择也包含在内。型的正性由下式得到


$$
\beta(s^{-1}t)=\langle \rho(s)PP^*\rho(s)^*,\rho(t)PP^*\rho(t)^*
                    \rangle_{\mathrm{HS}},
$$


其中用到迹的循环性。


保留原矩论证中用到的截断与不等链误差、恒等矩界、全固定子界与非开估计。更确切地说，在每个固定子处假定：全开质量的平方根至多为非零判别式链能量的平方根除以 $\nu$、再加上 $b^{-15}\sqrt{I_0}$，其中 $I_0=|R|d_X\le A_T$ 是恒等矩尺度。在全部位都被选中的固定子处，假定 $M_T\le A_T$。在 $b^{6k|T|}M_T$ 的一个仍有一位自由的极大点处，假定非开质量至多为 $b^{-4}M_T$。原稿用其有限域子式不等式证明非开估计，因为极大性使每个附加向量稳定化子的质量至多为 $b^{-6k}M_T$。其全位界用到单独的标量陪集与近对估计。假定在每个固定子处，开链能量被 $(1+\delta)\nu^2 A_T$ 界住，其中 $\delta\ge0$。则


$$
\sum_s\beta(s)\le
    \frac{(\sqrt{1+\delta}+b^{-15})^2}{1-b^{-4}} I_*.
$$


事实上，若极大固定子包含全部位，则与空固定子比较即直接证明该断言。否则，由平方根估计，开质量至多为 $(\sqrt{1+\delta}+b^{-15})^2 A_T$，而 $M_T$ 被它加上 $b^{-4}M_T$ 界住。除以 $1-b^{-4}$ 并与空固定子比较。


在构造的尺度下 $e=(32 b x^{202})^{-1}$ 满足 $b^{-4}=o(e)$，因为 $\log x=o(\log b)$。于是最终 $\delta\le e/2$ 就足够：从所显示的因子中减去 1 得到 $(\delta+2b^{-15}\sqrt{1+\delta}+b^{-30}+b^{-4})/ (1-b^{-4})$。特别地，只要刚指定的其他输入成立，任何一致的开链误差 $O(b^{-1-\epsilon})$（对任意固定 $\epsilon>0$）就足够。最后 $d_T\le |G|\deg_{\mathrm{Bess}} m_r$ 把它转化为命题 12.3 的两个规范化不等式中第二个。这把放宽的目标向上游传播一层，并在每个固定子处保留所需的 $b^{-6k|T|}$ 节省。它并不估计开能量或投影矩。


对钉住的源的更强系数，链条为[实际填充的容许性](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/Unfolding/FillingAdmissible.lean#L743)、[拟合格拉姆块](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean#L168)、[开链能量](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/MainTerm/EnergyEstimate.lean#L631)、[截断与交叉链误差](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/Unfolding/SquareExpansion.lean#L559)、[开质量](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/Unfolding/MomentBounds.lean#L264)、[极大固定子](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/Unfolding/MomentBounds.lean#L441)，以及[目标维数比较](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean#L288)。源对链能量得到 $1+b^{-4}$，对开质量得到 $1+4b^{-4}$，对全质量得到 $1+9b^{-4}$。投影估计的阈值仍必须单独在 $P$ 上验证。


**关于实际填充的未决估计.** 对同一固定子中如上所述的每个有限互异块族，记 $B_j$ 为其对头求和的截断双陪集振幅之和。此点处尚未解决的分析断言是


$$
\sum_j\|B_j\|^2
       \le (1+e/2)b^{-6k|T|} I_*\nu^2.
$$


其量词包含固定向量的每个允许选择。源的更强论证按 $t$ 分组；缩放后的阿基米德轨道向量的格拉姆矩阵与有限末项密度于是给出 $R_{k-1}^2\sum_j\|B_j\|^2$ 的界。下一个不等式界住对末项与头对求和的实部，其中该密度除以中间群的质量比。参见[阿基米德格拉姆等同](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/MainTerm/EnergyEstimate.lean#L422)、[固定尾 Siegel 估计](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/MainTerm/SiegelTopBound.lean#L846)、[中间群](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/MainTerm/FiniteSieveSystem.lean#L280)、[全局筛](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/MainTerm/GlobalSieve.lean#L1145) 与[固定固定子估计的拼装](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/MainTerm/EnergyEstimate.lean#L561)。原稿附录 F.1 在拟合测度与不等式为条件下计算数值比较。上面的有理标准形与误差转移提供两个中间论证；拟合轨道界与筛界的独立推导仍然需要。


### F.8 开胞腔筛法中的傅里叶和


### 开胞腔筛法中头的权重


记 $n=\varrho+1$、$f=[E:\mathbb Q]/2$，并令 $v$ 遍历 CM 域 $E$ 每对共轭嵌入中的一个，取通常的复模。令 $\Sigma$ 为用于积分的有限位集；它可能包含向量被固定的位之外的位。下文用到的来自填充的常数为


$$
b\ge1000,\quad n\ge 10^5,\quad a_0=|\operatorname{disc}E|^{1/(2f)}\le b,\qquad
 1\le g_v\le b^{23},\qquad 1\le N\le b^{60n}.
$$


令 $t_{va}=g_v^{2(\varrho-a)}/N$（其中 $0\le a\le\varrho$），并令 $P_a=(2/a_0)^f/\prod_v t_{va}^2$。条目表是一个有限集 $A\subset E^\times$，它在 $\Sigma$ 之外为整。对头 $p\in A^i$，令 $d_j=p_1\cdots p_j$ 及 $c_{vj}=\prod_{a=0}^{j-1}t_{va}$（对 $1\le j\le i$）。对元素 $d\ne0$（它在 $\Sigma$ 处为整），令 $I_\Sigma(d)=\prod_{w\in \Sigma} q_w^{v_w(d)}$，其中加法赋值由素元规范化。令 $R=b^{60n^2}$。权重 $w_i(p)$ 为零，除非所有 $d_j$ 在 $\Sigma$ 处为整且 $|c_{vj}v(d_j)|\le R$ 对每个 $v$ 成立。在其支撑上它等于


$$
\prod_{j=1}^i\left(I_\Sigma(d_j)^{1/2}\prod_v\max\{1,|c_{vj}v(d_j)|^{-1}\}\right)^{n^6}.
$$


**引理 F.5.** 对 $0\le i\le\varrho$ 与每个条目表，


$$
\left(\sum_{p\in A^i}w_i(p)\right)^2
 \le b^{400n^9f}\prod_{a<i}P_a .
$$


**证明.** 在支撑上，$d_j\in\mathcal O_E$，且 $c_{vj}^{-1}\le N^j\le R$，故 $|v(d_j)|\le R^2$。由于 $I_\Sigma(d_j)$ 整除 $|N_{E/\mathbb Q}d_j|$，幂 $n^6$ 之前的因子至多为


$$
\prod_v\max\{|v(d_j)|,c_{vj}^{-1}\}\le R^{2f}.
$$


于是每个权重至多为 $b^{120n^8fi}$。头由其部分乘积的逐次商恢复。Minkowski 嵌入中互异的整数其 sup 距离至少为 1，因为它们之差的范数是非零整数。对该范数取半径 $1/2$ 的互不相交开球，表明在 sup 度量下范数至多 $R^2$ 的整数个数至多为 $(1+2R^2)^{2f}$。于是


$$
\sum_p w_i(p)\le (1+2R^2)^{2fi} b^{120n^8fi}\le b^{130n^9f}.
$$


事实上 $1+2R^2\le b^{120n^2+1}$ 且 $2n(120n^2+1)\le10n^9$。又 $t_{va}\le b^{46\varrho}$ 给出 $\prod_{a<i}P_a\ge b^{-(1+92\varrho)if}\ge b^{-100n^2f}$。平方并利用 $260n^9+100n^2\le400n^9$ 即证明该断言。∎


这证明了 §F.1 上筛法对其指定权重与尺度的第 3 项。


### 对偶频率优函数的求和


对 $y\in E^\times$（在 $\Sigma$ 之外为整），把 $I_\Sigma(y)=\prod_{w\in \Sigma}q_w^{v_w(y)}$ 延拓为有理值，并令 $D(y)=N(\{a\in\mathcal O_E:ay\in\mathcal O_E\})$。则 $D(y)=\prod_{w\in \Sigma}q_w^{\max(0,-v_w(y))}$，且 $I_\Sigma(y)\le |N_{E/\mathbb Q}y|$。对 $d\ge0$ 令 $h_d(s)=s^d\min(1,s)^6$。


**引理 F.6.** 设 $c_v\in\mathbb C^\times$、$|c_v|^{-1}\le x_v\le B$、$B\ge1$。对每个有限集 $X$，其元素为非零的 $\Sigma$-整数，


$$
\sum_{y\in X}\frac{I_\Sigma(y)^{d/2}}{D(y)^3}
       \prod_v h_d(|c_vv(y)|^{-1})
 \ \le\ \prod_v x_v^d (bB^2)^{3f}.
$$


**证明.** 范数界消去因子 $|v(y)|^{-d}$。由于 $\min(1,|c_v v(y)|^{-1})\le B/\max(1,|v(y)|)$，只需对 $D(y)^{-3}\prod_v\max(1,|v(y)|)^{-6}$ 求和，并把结果界为 $b^{3f}$。固定分母理想 $\mathfrak d$（其范数为 $D$），并按 $2^{m_v}\le\max(1,|v(y)|)<2^{m_v+1}$、$m_v\ge0$ 分块。所有这些点都落在 $\mathfrak d^{-1}$ 中。把第 $v$ 个坐标除以 $L_v=2^{m_v+1}$。缩放后互异的点其 sup 距离至少为 $s=(D\prod_v L_v^2)^{-1/(2f)}$，因为 $\mathfrak d^{-1}$ 中非零差的范数至少为 $1/D$。以半径 $s/2$ 的互不相交球装入半径 $1+s/2$ 的 sup 球中，可把计数界为 $(1+2/s)^{2f}\le 3^{2f}D\prod_v L_v^2$。对二进方块求和至多花费 $(36\sum_{m\ge0}2^{-4m})^fD$，然后才计入因子 $D^{-3}$。最后，由欧拉积，$\sum_{\mathfrak d}N\mathfrak d^{-2}=\zeta_E(2)\le\zeta(2)^{2f}<4^f$。所得常数 $(36\cdot16/15\cdot4)^f$ 低于 $b^{3f}$。∎


对拟合的频率尺度，记 $d=k-n^7$，令 $\Theta$ 为附录 F.1 中的阿基米德体积因子，并假定 $|\lambda_v|^{-1}\le g_v/M$。在第 $a$ 步，令 $c_v=\lambda_v/t_{va}$、$x_v=g_v^{2\varrho+1}/(MN)$ 与 $B=b^{23(2\varrho+1)}$。则 $|c_v|^{-1}\le x_v\le B$。以 $C_{\rm dec}=\prod_v\Theta x_v^d$ 与 $(bB^2)^3\le b^{n^9}$，引理给出


$$
\sum_{y\in X}\!
 \left[\prod_v\Theta b^{2000n^9} h_d(|c_vv(y)|^{-1})\right]
 \frac{I_\Sigma(y)^{d/2}}{D(y)^3} b^{n^9 f}
 \le C_{\rm dec} b^{2002n^9 f}.
$$


由单调收敛，同一不等式对整个非零对偶集成立。这提供了逐点衰减优函数的全局求和，包括其数值指数。把它应用于实际的变换，仍需要阿基米德核与有限位核被此优函数界住，以及缩放后的泊松公式。它也界住了满足这些条件的单个非对角频率。


### 单侧泊松步骤


令 $X_\Sigma=\prod_{v\mid\infty}\mathbb C\times\prod_{w\in \Sigma}E_w$，其中每个复坐标取通常面积，有限 Haar 测度使 $\mathcal O_w$ 的体积为 1。令 $\iota_r(y)=((r_v v(y))_v,(y)_w)$，其中 $r_v>0$。置 $\mathcal O_{E,\Sigma}=\{y\in E:v_w(y)\ge0\ (w\notin \Sigma)\}$。固定微分的一个生成元 $\omega$，如拟合数据中那样。使用复特征 $z\mapsto\exp(z-\bar z)$，并在 $w\in \Sigma$ 处使用整体迹特征的有限分量，其无限分量为 $u\mapsto\exp(-2\pi i\operatorname{Tr}_{E_\infty/\mathbb R}u)$，在 $-x_w/\omega$ 处取值；符号的选择使得所得在 $X_\Sigma$ 上的对偶特征于下列频率处消灭 $\iota_r(\mathcal O_{E,\Sigma})$：


$$
\xi(y)=\big((2\pi i\,v(y)/(r_v v(\omega)))_v,(y)_w\big),\qquad y\in\mathcal O_{E,\Sigma}.
$$


这里该对偶特征的阿基米德因子是 $\exp(2\pi i\sum_v2\operatorname{Re}(v(y)z_v/(r_vv(\omega))))$。把关于该特征的积分记为 $\widehat F(\xi(y))$。


**引理 F.7.** 设 $F\ge0$ 在 $X_\Sigma$ 上可积，且在点 $\iota_r(t)$ 处下半连续，其中这些点属于有限集 $V\subset\mathcal O_{E,\Sigma}$。若 $\sum_{y\ne0}|\widehat F(\xi(y))|\le L$，其中 $y$ 遍历 $\mathcal O_{E,\Sigma}$，则


$$
\sum_{t\in V}F(\iota_r(t))
 \le \frac{(2/a_0)^f}{\prod_v r_v^2}
 \left(\int_{X_\Sigma}F+L\right).
$$


**证明.** 对角 $\Sigma$-整数在缩放前构成一个格。事实上，由分数理想的中国剩余定理，$\mathcal O_{E,\Sigma}$ 代表 $\prod_{w\in \Sigma} E_w/\mathcal O_w$ 中的每个陪集，而阿基米德坐标中的剩余格是 $\mathcal O_E$。于是缩放后其余体积为 $v_L=2^{-f}\sqrt{|\operatorname{disc}E|}\prod_vr_v^2$。所显示的特征给出它的完整对偶：在标准阿黛尔配对中，对角 $E$ 的零化子是 $E$。在 $\Sigma$ 之外的整分量上经平均后存活的特征，由 $y/\omega$ 指标化，其中 $y$ 在 $\Sigma$ 之外为整，因为 $\mathcal O_w$ 的迹对偶是逆微分。阿基米德伸缩把其频率除以 $r_v$。在按缩放格取的商上，用其非负平移把 $F$ 周期化。Tonelli 给出一个可积周期函数，当使用规范化商概率测度时其傅里叶系数为 $v_L^{-1}\widehat F(\xi(y))$（相差特征指标的反转）。绝对可和性给出连续傅里叶级数 $S$，它几乎处处等于该周期化，且 $S(0)\le v_L^{-1}(\int F+L)$。对每个 $\varepsilon>0$，在有限多个点处的下半连续性提供零的一个邻域，在其上 $\sum_{t\in V} F(x+\iota_r(t))\ge\sum_{t\in V} F(\iota_r(t))-\varepsilon$。这个有限和被该处的周期化界住。任意小的邻域都含与 $S$ 几乎处处相等的点；零处的连续性于是给出所述不等式。∎


取 $r_v=t_{va}$ 即得精确因子 $P_a$。前一频率估计的尺度参数是 $\lambda_v=2\pi i/v(\omega)$，其逆模在拟合规范化下等于 $g_v/M$。于是，由前一优函数乘以 $(\sum_p w_i(p))^2$ 得到的局部绝对傅里叶控制，对在抽样点处下半连续的可积非负密度蕴含筛法的第 1 项。


对应用而言，密度代表元必须在特定的格抽样处具有所述的下半连续性。仅 §F.2 中截断的可测性就允许在某抽样处改变一个值而不改变任何傅里叶系数。


### 一个复楼层处的振荡


在楼层基下，厄米特矩阵 $J$ 有一个标准正交直和项。在其中选取互不相交的坐标轴对 $B_1,B_2$，留下 $d$ 个标准正交轴 $I$ 用于傅里叶变换。其余轴（包括双曲轴）可以具有不定型。记 $m$ 为该图表中的总复坐标维数。对 $\mathbb C$ 使用通常的面积测度，并记 $\psi(z)=\exp(z-\bar z)$。下面的二次曲面测度使用水平坐标 $\operatorname{Im}\beta$，采用对正的两个坐标块有 $|z_1|^2+|z_2|^2=2\operatorname{Im}\beta$ 的约定，其余坐标的贡献从该水平量中减去。


**引理 F.8.** 设 $\mu$ 与 $\mu'$ 为这些坐标中厄米特形式的两个固定水平上的测度，它们分别通过在 $B_1$、$B_2$ 之外的坐标上积分 Lebesgue 测度、并在剩余坐标对中指定的球面上取水平测度得到。对 $R,R'>0$，记 $Q_R=\{y:\max_j|y_j|\le R\}$。对 $\xi\ne0$ 与 $h\in L^2(\mu)$（支撑在 $Q_R$ 中），有


$$
\int_{Q_{R'}}\!\left|\int \psi(\xi v^*Jy) h(y)\,d\mu(y)\right|^2\!d\mu'(v)
 \ \le\ C(R)C(R')\left(\frac{\pi^2}{|\xi|^2}\right)^d\!\int |h|^2\,d\mu.
$$


这里 $C(R)=4\pi^2 R^2(\pi R^2)^{m-d-2}$。


**证明.** 对平方半径 $s>0$（在 $\mathbb C^2$ 中），球体积为 $\pi^2s^2/2$。对水平变量 $s/2$ 求导给出纤维质量 $2\pi^2s$。把该球面上的均匀概率分布乘以这个质量赋给它，并把零半径与负半径的质量取为零。与半径 $R$ 的两坐标盒相交的球有 $s\le 2R^2$，故每个受限纤维的质量至多为 $4\pi^2R^2$，与所有外部坐标及水平无关。


在源图表中记 $y=(a,u,z)$，其中 $u=y_I$、$z=y_{B_1}$，而 $a$ 为其余坐标。记 $v=(a',u',z')$，其中 $u'=v_I$ 与 $z'=v_{B_2}$。由于 $I$ 与 $B_2$ 上的行与列同恒等矩阵的相应行与列一致，且两个已解块互不相交，相位分解为


$$
v^*Jy=(u')^*u+(z')^*a_{B_2}+L_{a'}(y).
$$


这里 $a_{B_2}$ 表示 $a$ 的相应坐标。固定 $a'$，把 $\psi(\xi L_{a'}(y))$ 吸收到 $h$ 中。先对 $z$ 按其纤维测度积分，得到 $H_{a'}(a,u)$。对 $z$ 用 Cauchy–Schwarz，把 $\int |H_{a'}|^2\,da\,du$ 界为 $4\pi^2R^2\int |h|^2d\mu$，且关于 $a'$ 一致。在 $u$ 上带相位 $\psi(\xi (u')^*u)$ 的变换，其平方 $L^2$ 范数乘子为 $(\pi^2/|\xi|^2)^d$。事实上其实频率映射是一个缩放正交映射，其绝对行列式为 $(|\xi|/\pi)^{2d}$（在 $2\pi$ 傅里叶约定下）。对 $a$ 用 Cauchy–Schwarz 花费 $(\pi R^2)^{m-d-2}$，并消去依赖于 $z'$ 的相位。所得对平方输出的界，在关于 $u'$ 积分之前，关于 $z'$ 一致。输出纤维与关于 $a'$ 的积分花费 $C(R')$ 中的两个因子。在 $u$ 上用 Plancherel 即给出该不等式。∎


对截断 Bessel 核的公共项傅里叶项，第 $j$ 层的相位是 $\psi(\xi\langle v,y\rangle)$，其中 $y=\sigma^{-1}f_j$ 是框架向量的轨道点。下一层上的部分相关下降为 $y$，只要它在 $f_j$ 的稳定化子下不变，而楼层商测度必须前推到刚才所用的二次曲面测度。在这些等同下，并对该基下的支撑取界 $R$，它可以取作引理中的 $h$。$v$ 的固定平移把 $h$ 乘以单位相位并保持该估计。于是算子范数中的因子 $|\xi|^{-d}$ 直接来自 $d$ 个自由复坐标，其中两个互不相交的坐标对用于处理两个二次曲面方程。为得到完整的拟合楼层估计，仍需要各位置处实际的支撑半径、其余相关范数的界，以及它们的积分壳估计。由不等末项产生的另一个局部相位还需要 Heisenberg 等变恒等式。


头权重、频率衰减和，以及公共项泊松步骤对应于[头权重界](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/MainTerm/GlobalSieve.lean#L1103)、[频率和](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/MainTerm/GlobalSieve.lean#L818) 与[缩放泊松不等式](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/MainTerm/GlobalSieve.lean#L416)。从局部 Plancherel 到完整相关界的过渡，参见[阿基米德楼层估计](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/Frames/RealBandLimits.lean#L648) 与[有限位密度估计](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/MainTerm/FiniteSieveSystem.lean#L116)。


## G 扭曲塞尔默群的多项式


### G.1 辅助素数、局部条件的变动与长度的多项式


设 $O$ 是 $\mathbb Q_\ell$ 的有限扩张的整数环，一致化子为 $\pi$，剩余域为 $k$。记 $v(\ell)=1$，并用 $\lambda_O$ 表示通常的合成长度。规范化长度为 $\lambda_O/v_\pi(\ell)$。我们首先说明如何通过一次下降为若干格选取辅助素数，然后构造控制有限层次长度的多项式。本小节中，有限层次模由满足指定线性关系的上闭链组成。在论证中途对上边缘取商会改变这些长度。


**引理 G.1（变动一个局部条件）.** 设 $C$ 在 $O$ 上具有有限长度，$A,B:C\to(O/\pi^h)^d$ 为线性映射。存在至多 $d$ 个元素构成之集，这些元素取自 $k$，使得对每个不在这些剩余类中的 $a\in O$，


$$
\lambda_O\ker(aA-B)\ \leq \lambda_O\{z\in\ker A:Bz\in A(C)\}.
$$


**证明.** 置 $C'=\sum_{u\in O}\ker(uA-B)$。在每个直和项上 $Bz=A(uz)$，故 $B(C')\subseteq A(C')$。设 $L$ 为 $A(C')$ 在 $O^d$ 中的原像。它自由，秩至多为 $d$。记 $p:L\twoheadrightarrow A(C')$ 为约化映射。由自由性，把 $p$ 提升为 $s:L\to C'$（沿 $A$ 提升），再把 $Bs$ 沿 $p$ 提升为自同态 $U$，它作用在 $L$ 上。于是 $(aA-B)s=p(a-U)$。在特征多项式于 $k$ 中的根之外（该特征多项式属于 $U\bmod\pi$），$a-U$ 可逆。因此 $(aA-B)(C')$ 包含 $A(C')$。从 $\lambda_O C'$ 中减去像的长度，即知 $C'$ 上核的长度不超过 $\lambda_O(C'\cap\ker A)$。$aA-B$ 的整个核都属于 $C'$，且 $B(C')\subseteq A(C)$。这就证明了断言。∎


固定一个挠层次 $\ell^M$，并置 $e=v_\pi(\ell^M)$。对秩为 $n_i$ 的有限族格，记 $Z_{i,h}(J)$ 为模 $\pi^h$ 的上闭链，它们在指定位点以及 $J\cup\bar J$ 之外非分歧，并满足原有的关系与下面的新条件。对每个 $w\in J$，固定驯惯性生成元 $\gamma_w$、一个 Frobenius 元 $\phi_w$ 以及斜率 $s_{i,w}\in O$。要求


$$
z(\gamma_w)=s_{i,w}z(\phi_w),\qquad
 z(\gamma_w^{-c})=s_{i,w}z(\phi_w^{-c}),\qquad
 g^{-c}=(cgc^{-1})^{-1}
$$

其中 $c$ 为选定的复共轭。取辅助素数及其共轭，使其位于旧分歧之外、彼此不同且与 $\ell$ 互素。在一个预期的新素数 $w$ 处，令 $C_{i,h}$ 允许在 $w,\bar w$ 处分歧，且不施加其中任何一个新关系。映射 $A,B$ 分别把上闭链求值于所指的惯性元与 Frobenius 元。这里 $d=2n_i$。

等式 $\ker A=Z_{i,h}(J)$ 在 $C_{i,h}$ 上直接成立。在两个新位点中的任一处，原来的格非分歧，故上闭链限制到惯性上成为同态。其像是 $\ell$-群。野惯性以及驯惯性中与 $\ell$ 互素的部分平凡地映射，而驯惯性的 $\ell$ 部分是投射循环（procyclic）的。因此，在所选生成元上取零就消除了所有新分歧。对单位 $a$，施加斜率 $a^{-1}$ 给出 $aA-B$ 的核。


**命题 G.2（联立下降）.** 设 $|k|>2n_i e+1$ 对每个 $i$ 成立。设在某个阶段，对于数据 $i$ 的一个允许的新素数与层次 $1\leq h\leq e$，有


$$
B(Z_{i,h}(J))\not\subseteq A(C_{i,h}).
$$

这里“允许”是指：辅助数据可延拓到该新素数，对 $i$ 取任意斜率，而对其他每个数据取零斜率。于是可以添加这个素数，并使 $D(J)=\sum_i\sum_{j=1}^e\lambda_O Z_{i,j}(J)$ 至少减少一。从斜率为零的单点集出发，这给出一个大小至多为 $1+\sum_{i,j}\lambda_O Z_{i,j}(\varnothing)$ 的集合，使得对每个允许的素数、指标与层次都有 $B(Z_{i,j}(J))\subseteq A(C_{i,j})$。


**证明.** 对选定的 $i$，取引理 G.1 在全部 $e$ 个层次上的例外集之并。至多有 $2n_i e$ 个剩余类被排除。选取一个非零的剩余类，并取单位提升 $a$。在每个层次上，新的长度至多为满足 $Bz\in A(C_{i,j})$ 的旧上闭链的长度。在所指层次上这是一个真子模，故其长度在该处下降。对其他指标取零斜率，这只不过去掉了新的分歧。所有长度都是有限的。例如，有限层次上的每个连续上闭链连同给定的剩余表示，给出到某个固定有限仿射群的同态，并在一个固定有限集（再并上该表示的分歧）之外非分歧。对有界次数、在固定集之外非分歧的数域，有限性定理给出有限多种可能（J. S. Milne，*代数数论*，定理 8.42 [25]）。每一步花费非负整数的一个单位。在初始素数处，零斜率恰好给出原来的上闭链。由此得到该界，且它与辅助特征的阶 $\ell^N$ 无关。∎


**对所有系数特殊化的单个矩阵.** 设 $G=G_E$。固定格 $O^n$（带有连续作用 $\rho$）、有限分歧集 $S$、关于上闭链取值且系数在 $O$ 中的线性齐次关系，以及局部常值特征 $h_j:G\to\mathbb Z/\ell^N$（$j\in J$）。把指数读作 $[0,\ell^N)$ 中的元素，置


$$
R_X(g)=\rho(g)\prod_{j\in J}(1+X_j)^{h_j(g)}.
$$

对整点 $x$（定义在任意有限系数扩张 $O'$ 上），令 $Z(x)$ 为 $(O'/\ell^M)^n$ 中满足 $z(gh)=z(g)+R_x(g)z(h)$、给定关系以及在 $S$ 之外的惯性上取零的局部常值解。该定义对任意 $x$ 都有意义。在 $x_j=\zeta_j-1$（$\zeta_j^{\ell^N}=1$）处，这些矩阵给出所需的扭曲作用。

存在一个列数有限的矩阵多项式 $A(X)$，使得在下面描述的坐标下 $Z(x)=\ker(A(x)\bmod\ell^M)$。为看出用一组列就足够，设 $G'$ 为 $\rho\bmod\ell^M$ 的核与所有 $h_j$ 的核之交。每个解限制到 $G'$ 上都是同态。设 $H$ 为所有连续同态 $G'\to\mathbb Z/\ell^M$ 的公共核，这些同态在 $S$ 上方各位点之外非分歧。由同样的有界次数有限性定理（在 $G'$ 的固定域上），这样的同态只有有限多个。把 $H$ 替换为它在 $G$ 中的正规核。每个这样的 $z$ 都在 $H$ 上取零：把其限制与取值于 $\mathbb Z/\ell^M$ 的加法特征复合，可以探测其指数整除 $\ell^M$ 的有限阿贝尔目标中的每个非零元素。$z(gh)$ 的方程于是表明 $z$ 分解为 $G/H$ 上的函数。使用 $n[G:H]$ 个未知量，每个陪集一个 $n$-向量。把这些未知量下的全部方程写成 $O[X_j:j\in J]$ 上的行，并在写下上闭链方程时保留所有原来的对 $g,h$。反之，该矩阵的任一解给出满足每个方程的局部常值函数。多项式环是诺特的，故全部行的一个有限子集生成行模，并在每个特殊化下即已足够。


**引理 G.3（在选定点处取等的多项式）.** 对有限系数扩张上的每个整点 $x_0$，存在多项式 $P\in O[X_j:j\in J]$，使得


$$
\frac{\lambda_{O'}Z(x)}{v_{\pi'}(\ell)}\leq v(P(x))
$$

在每个有限系数扩张 $O'$ 上成立（其一致化子为 $\pi'$），且在 $x_0$ 处取等号。


**证明.** 若 $A$ 有 $d$ 列，则添上 $d$ 行，即 $\ell^M I_d$ 的行。在每个特殊化处，其极大子式的最小赋值就是 $Z(x)$ 的规范化长度。事实上，把 $A(x)$ 在 $O'$ 上化为 Smith 标准形。把其初等因子的赋值（以一致化子为单位）记为 $t_j$，并对零位置取 $t_j=\infty$；则模 $\ell^M$ 的核具有长度 $\sum_{j=1}^d\min(t_j,v_{\pi'}(\ell^M))$。增广矩阵的行格是 $A(x)$ 的行格加上 $\ell^M O'^d$，故其指数具有完全相同的长度。其指数理想由极大子式生成。选取一个在 $x_0$ 处取到最小值的子式。它的赋值界住其他每一点处的最小值。除以 $v_{\pi'}(\ell)$ 即得断言。∎


对系数 $K'/O'$（$K'=\operatorname{Frac}(O')$），使用同样的上闭链与线性关系。该解模的 $\ell^M$-挠恰好是特征点处的有限层次模，其对应为 $u\bmod\ell^M\mapsto u/\ell^M\bmod O'$。若其规范化长度严格小于 $M$，则每个解都已被 $\ell^M$ 消灭。事实上，连续上闭链在离散目标中的像由紧性而有限，故每个解都是挠的。阶大于 $\pi'^{v_{\pi'}(\ell^M)}$ 的元素会生成一个循环子模，其仅 $\ell^M$-挠部分的规范化长度就已达到 $M$。因此，只要 $v(P(x))<M$，该多项式就界住可除系数长度。


**算术进入之处.** 下降证明了其终端包含关系，却没有由该包含关系导出不等式 $\lambda_O Z_{i,e}(J)\leq G_i+L_i$。这里 $G_i$ 是从挠格到其共轭 Tate 对偶的等变映射的长度的上确界，而 $L_i$ 是远离 $\ell$ 的局部超出长度之和。第 G.2 节利用整体对偶以及针对这些局部条件的互反律论证来证明该蕴含。这里还需要构造允许的素数特征，使其在彼此的 Frobenius 元处取所需的值。第 G.2 节构造这些素数，并在对底层塞尔默数据的所述假设下证明终端界。一旦找到一个小长度的点，引理 G.3 就提供该多项式。在未扭曲点处取等的多项式未必在该处很小。下一段计算说明如何由受约束的界产生一个小点。


**沿一条线释放局部条件.** 取如上所述的 $J$ 及其指定素数 $w_0$，写 $q=\ell^N$，并假定以下局部规范。每个 $w\in J$ 的范数为 $1\bmod q$。反分圆的 $h_j$ 取值为 $h_j(\gamma_w)=\delta_{jw}$ 与 $h_j(\phi_w)=\delta_{jw_0}$，其中 $w\ne w_0$（惯性的规定同样适用于 $w_0$）。旧的 $\rho$ 在新位点处非分歧。对 $w$ 处的每个非零斜率，$\rho(\phi_w)$ 与 $\rho(\phi_w^{-c})$ 模 $\ell^M$ 平凡地作用。固定一个秩为 $n$ 的数据，并设解除 $w_0$ 处的零斜率后，保留其余所有约束的规范化未扭曲长度至多为 $\beta$。这最后一次释放的代价至多为


$$
\sum_{g\in(\phi_{w_0},\phi_{w_0}^{-c})}v(\det(\rho(g)-1)),
$$

其中对所示的配对求和时两项都计入。事实上，未扭曲的驯顺关系给出 $(\rho(g)-1)z(\gamma)=0$ 模 $\ell^M$，其中 $N\geq M$；这是因为 Frobenius 把驯惯性提升到范数，而该范数为 $1\bmod\ell^M$。因此求值把按两个恢复的约束取的商嵌入两个核中。由 Smith 标准形，每个核的规范化长度至多为其行列式的赋值。若 Frobenius 矩阵模 $\ell^M$ 与指定的比较矩阵一致，则同样的核界用比较矩阵来给出。

对有理数 $0<u\leq1$ 且 $Nu\geq M$，取直线 $X_{w_0}=Y$ 与 $X_w=s_wY$（$w\ne w_0$）。在某个有限系数扩张中令 $v(y)=u$。对任意 $\alpha\equiv1\pmod y$，和 $\alpha^j$（$0\leq j<\ell^N$）的赋值至少为 $Nu$。事实上，把该和分解为 $N$ 个长度为 $\ell$ 的等比和。每个都同余于 $\ell$ 模 $y$，且 $v(\ell)=1\geq u$。由此，所有 $(1+X_w)^q$ 都特殊化为 $1\bmod\ell^M$。该点扭曲是一个模 $\ell^M$ 的表示。设 $z$ 为对应该表示且去掉所有辅助约束的解。对 $w\ne w_0$，使用对 $\phi,\gamma$（在 $w$ 处或其共轭逆处）。在仿射表示 $g\mapsto(t\mapsto R_x(g)t+z(g))$ 中，惯性像的指数整除 $q$：线性部分是标量 $\alpha\equiv1\pmod y$，而其 $q$ 次幂的平移为 $(1+\alpha+\cdots+\alpha^{q-1})z(g)=0$。因此它通过循环的驯顺 $\ell$-商分解。由于范数为 $1\bmod q$，Frobenius 与该惯性像交换；其逆亦然。比较平移得到


$$
((1+y)\rho(\phi)-1)z(\gamma)=s_w y z(\phi).
$$

关于斜率的假设给出 $s_w((1+y)\rho(\phi)-1)=s_w y I$ 模 $\ell^M$。于是偏差 $z(\gamma)-s_w z(\phi)$ 被 $(1+y)\rho(\phi)-1$ 消灭。对所有偏差求值，把按保留的约束取的商嵌入各自对应的核。并置


$$
H(Y)=\prod_{w\ne w_0}\,
       \prod_{g\in(\phi_w,\phi_w^{-c})}\det((1+Y)\rho(g)-1),
$$

则去掉这些约束的规范化代价至多为 $v(H(y))$。

对原点处保留的约束应用引理 G.3，并把它给出的多项式限制到这条直线上，得到 $F(Y)$，它满足 $v(F(0))\leq\beta$。对任意整多项式 $f=\sum a_jY^j$，定义 $v_u(f)=\min_j(v(a_j)+ju)$。有限多个非零多项式在同一个点处取到各自的 $v_u$，该点的赋值为 $u$：写 $y=t\xi$ 且 $v(t)=u$，把每个 $f(tX)$ 除以其最小赋值的系数，并选取 $\xi$ 的非零剩余类，使其位于所得各非零剩余多项式的根之外。一个有限非分歧扩张提供这样的剩余类。由于 $H$ 的首项系数为单位且次数为 $2n(|J|-1)$，在该点处


$$
v(F(y))+v(H(y))\leq\beta+2n(|J|-1)u .
$$

这界住了 $x=(y,(s_wy)_{w\ne w_0})$ 处解除约束后的规范化长度。现在对解除约束后的模在 $x$ 处应用引理 G.3，即得所需的多项式，其 $v(P(x))$ 被同一量界住，且所有坐标的赋值至少为 $u$。


**群环多项式.** 对整的 Stickelberger 元素 $\Theta_J=\sum_b c_b[b]$，置 $P_J(X)=\sum_b c_b\prod_j(1+X_j)^{h_j(b)}$，其中指数取非负代表。这里各特征下降到 $b$ 取值所在的射线类群。代入单位根恰好恢复特征求值。设单素数范数关系把该求值乘以 $(1-\alpha q_w^{-d})(1-\alpha^{-1}q_w^{-d})$，其中 $d$ 取遍一个固定的 $r$ 个指数之表，$q_w$ 是素范数，且 $\alpha=\vartheta(\phi_w)\psi(\phi_w)$，对应较低层次的一个特征。假定系数与 $\vartheta$ 都是整的，且 $\vartheta$ 取单位值。置 $\beta'=v(\boldsymbol{1}(\Theta_\varnothing))+ 2r v(\vartheta(g_0)-1)<\infty$，其中 $\vartheta(g_0)\ne1$。选取 $M'>\beta'+1$，并要求 $Nu\geq M'$ 与 $v(\vartheta(\phi_{w_0})-\vartheta(g_0))\geq M'$。在 $w_0$ 处与平凡特征处，欧拉因子模赋值 $M'$ 同余于 $1-\vartheta(g_0)^{\pm1}$，因为 $q_{w_0}\equiv1\pmod{\ell^N}$。若 $r>0$，这些差的赋值 $<M'$；若 $r=0$，则没有因子。因此，单变量求值 $F_0(Y)$（取自 $\Theta_{\{w_0\}}$，使用 $h_{w_0}$）满足 $v(F_0(0))\leq\beta'$。

置 $Z=1+Y$ 与 $D=r(|J|-1)$。在直线 $X_{w_0}=Y$ 上（其余 $X_w=0$），把 $P_J$ 记为 $P_*(Y)$。对每个 $Z$（其阶整除 $\ell^N$），逐次应用范数关系给出


$$
Z^D P_*(Y)= F_0(Y)
 \prod_{w\ne w_0}\prod_d
 (1-A_wq_w^{-d} Z)(Z-A_w^{-1}q_w^{-d}),
 \qquad A_w=\vartheta(\phi_w).
$$

事实上，在这些素数处 $h_{w_0}(\phi_w)=1$。由等式左端减去右端，得到被 $Z^{\ell^N}-1$ 整除的整多项式，这由首一除法与特征零中 $\ell^N$ 个互不相同的根得出。右端的乘积次数为 $2D$，首项系数为单位。在点 $v(y)=u$ 处（对该乘积与 $F_0$ 都通用），其值与 $F_0(y)$ 之积的赋值至多为 $\beta'+2Du$。当 $2Du<1$ 时，这严格小于 $M'$。另一方面，由上面的等比和估计，$v((1+y)^{\ell^N}-1)\geq Nu$。因此该同余给出 $v(P_*(y))\leq\beta'+2Du$，因为 $1+y$ 是单位。这就对每个系统在同一个辅助集上提供了所需的见证。

于是，在给定允许的素数数据与终端塞尔默长度估计时，一个常数 $s_0\geq2|J|\max(1,\max_i n_i,\max r)$ 控制变量个数以及所有见证的损失。当对每个 $N$ 都存在这样的素数数据时，命题 G.2 使这一选择关于 $N$ 一致。可以增大 $N$（在固定 $u$ 之后），以满足两个挠阈值。各别的见证可以不同。前一段论证中的公共单位根特殊化适用于如此得到的多项式。构造伽罗瓦表示，以及把实际的临界值比等同于满足所示范数关系的群环元素，仍然是彼此独立的算术任务。


### G.2 辅助素数终端集处的算术


我们给出 §G.1 中对满足下述假设的塞尔默数据所用的长度估计。记 $T=O^n$、$G=G_E$，其中 $E$ 是 CM 域；$S$ 是一个包含 $\ell$ 上方素数的有限集，在它之外 $\rho$ 非分歧。固定挠层次 $M$，并取 $N>M$。固定指定不良位处惯性中的一个公共元 $g_0$（该不良位远离 $\ell$），以及在该处施加所指定同余的一个公共开邻域。对每个 $v\mid\ell$，指定一个由局部整上闭链组成的有限自由格 $Z_v$，它包含上边缘。对挠上闭链施加在 $Z_v$ 上成立的取值之间的所有齐次线性关系。要求


$$
\sum_{v\mid\ell}\operatorname{rank} Z_v
 \leq (\#\{v\mid\ell\}+r_2(E))n .
$$

设 $\rho(G)$ 张成 $M_n(O)$（在 $O$ 上）。假设存在惯性中的 $\sigma$（位于 $S$ 中某个远离 $\ell$ 的素数处），使得 $\rho(\sigma)=\rho(\sigma^{-c})=\xi I$，且 $\xi^2-1$ 是单位。给整体上闭链添加规范化 $z(\sigma)=0$。对 $W=T/\pi^j$，令 $W^*=\operatorname{Hom}(W,\mu_{\ell^\infty})$ 为带反变作用的 Tate 对偶，并令 $W^{*c}$ 带有由 $g\mapsto g^c=cgc^{-1}$ 拉回的作用。在特征的加法记号下，$O$ 中的标量按预复合作用。定义 $G_T=\sup_j\lambda_O\operatorname{Hom}_G(W,W^{*c})$。对 $v\nmid\ell$，令 $b_v$ 为关于 $j$ 的上确界，即 $\lambda_O C_v(W)-\lambda_O W$ 的正部，其中 $C_v(W)$ 由所有连续整体上闭链限制到 $G_{E_v}$ 的像组成，这些上闭链取值于 $W$ 且分歧不受限制。置 $L_T=\sum_{v\in S,\ v\nmid\ell} b_v$。对所有非零标量理想取上确界给出同样的定义。该论证假定了这些项的有限性，正如在数据中那样。


**构造可允许素数.** 置 $q=\ell^N$。下面的构造也说明了第一个素数 $w_0$ 的选取。固定有限多个共轭稳定的位 $B$，它们包含 $\ell$ 上方的位，且新的特征要在这些位处局部平凡。设 $D$ 是一个与 $B$ 不相交的有限集，并设 $g$ 属于由 $D$ 处惯性生成的正规子群。对 $g$ 的任意开邻域，可以在一个事先指定的有限例外集之外选取一个一次素数 $w\ne\bar w$、该邻域中的一个 Frobenius 提升，以及一个反分圆特征 $h:G\to\mathbb Z/q$，它在 $B$ 处局部平凡、在 $w,\bar w$ 之外非分歧，并在 $w$ 处的惯性上为满射。其温和生成元可以选为像 $1$，而其 Frobenius 提升可以选为像 $0$。

事实上，把 $B$ 放大为有限集 $B'$，它与 $D$ 不相交且生成理想类群：选取与给定的排除集互素的代表元，并取其素因子。$E$ 的扩张，即添加 $\mu_q$ 与 $q$ 次根（取自有限生成 $B'$-单位群的生成元）所成的扩张，是有限伽罗瓦扩张且在 $D$ 处非分歧，因为这些生成元在那里是单位，且 $q$ 可逆。其伽罗瓦核包含 $g$。对它与指定该邻域的有限伽罗瓦商的合成应用切博塔廖夫定理 [25]：可以在该商中选取一个位于 $w$ 上方、具有指定 Frobenius 元的位。可能的素数集具有正的狄利克雷密度，因此包含一次素数，因为剩余次数更高的素数其范数倒数之和收敛。避开在 $\mathbb Q$ 上分歧的素数。一次非分歧素数不能被 $c$ 固定，因为它在 $E/E^+$ 中的分解群平凡。我们还排除 $B'$ 以及任何其他指定的有限集。$w$ 处的剩余域包含 $\mu_q$，且 $B'$-单位约化为 $q$ 次幂。因此，从其乘法群到 $\mathbb Z/q$ 的满射离散对数杀灭每个 $B'$-单位。在除 $B'$ 外处处为单位的有限涡元上，取 $w$ 处剩余的对数。这个映射下降为所有有限涡元类的特征：主涡元与该子群一起生成，且它们的交由主 $B'$-单位组成。其核是开的。与 $a\mapsto a/\bar a$ 预复合，并使用整体 Artin 互反律。所得特征具有所述的分歧，且在 $B$ 处的完整局部乘法群上平凡，因为 $B$ 是共轭稳定的且 $w,\bar w\notin B$。由于 $w\ne\bar w$，它在惯性上为满射。把所选的 Frobenius 提升乘以它的温和生成元的幂，使特征值为零。这保持它在指定有限商中的像，因为可以选取 $w$ 在那里非分歧。

从 $B=\{v\mid\ell\}$ 出发，并使用指定不良惯性中的 $g_0$（该惯性远离 $\ell$）。选取 $w_0$，使其 Frobenius 相对于 $g_0$ 足够接近，以致满足数据与 Stickelberger 系统上的所有有限多个同余。在选取 $w_0$ 时排除整个指定不良集下方的有理素数，并在以后的每次选取中排除 $w_0$ 下方的有理素数。在那里取所有斜率为零。对 $J$ 的扩张，置 $B=\{v\mid\ell\}\cup(J\setminus\{w_0\})\cup \overline{(J\setminus\{w_0\})}$。对被缩短的数据，令 $H$ 为由 $[g,\sigma]$ 与 $[g,\sigma^c]$（$g\in G$）生成的子群，其中 $[a,b]=aba^{-1}b^{-1}$。它是正规的，因为 $a[g,b]a^{-1}=[ag,b][a,b]^{-1}$，并且在 $c$ 下稳定。它在 $\rho$ 与每个交换特征下的像都平凡。对任意 $h\in H$，取目标 $g=\gamma_0 h$，其中 $\gamma_0$ 是 $w_0$ 处的温和生成元。该目标位于由 $w_0$ 处惯性以及 $\sigma,\sigma^c$ 对应的素数所生成的正规子群中，这些素数远离 $B$。在这个目标处，旧特征取值为 $1$（对 $h_{w_0}$）和 $0$（对其余的）。$g,g^c$ 都模 $\ell^M$ 且作用在 $\mu_q$ 上平凡。这些是开条件，因而可以加在新的 Frobenius 上。由 $B$ 处的局部平凡性，新特征在旧的较后素数处平凡，甚至在其 Frobenius 元上也是如此。我们可以使新素数及其共轭远离 $S_0$、所有旧素数以及 $w_0$ 下方的有理素数。这就对所选数据上的任意斜率扩张了 §G.1 的所有局部指定。特别地，可允许的 Frobenii 任意接近地逼近每个 $\gamma_0 h$（$h\in H$），这里的接近是在 $G$ 中。旧特征保持常数，而 $T/\ell^M$、其共轭与 $\mu_q$ 上的作用通过缩小邻域保持平凡。


**把塞尔默群与其对偶作比较.** 固定 $j\le e$。如下定义局部子群 $\mathcal L_v\subset H^1(E_v,W)$。在 $v\mid\ell$ 处使用满足 $Z_v$ 的关系的上闭链，再模去上边缘。在 $v\in S$（远离 $\ell$）处使用 $C_v(W)$ 的像。在较后的一个辅助素数及其共轭处，使用满足该约束的上闭链，再模去上边缘。在其他地方使用非分歧类，包括在 $w_0,\bar w_0$ 处。局部条件在取商之前包含上边缘：在较后的素数处惯性作用平凡，而非零斜率要求 $\rho(\phi)=1$ 在 $W$ 上成立。每个整体类都有唯一一个在 $\sigma$ 处为零的代表，因为 $\xi-1$ 可逆。因此规范化的约束上闭链恰好是 $H^1_{\mathcal L}(E,W)$。对局部 Tate 配对使用正交补 $\mathcal L_v^\perp$ 来定义其对偶 $Y=H^1_{\mathcal L^\perp}(E,W^*)$。有限模的 Greenberg--Wiles 公式（A. Smith，*Galois cohomology and the Greenberg--Wiles formula*，定理 1.8 [26]）给出


$$
\lambda_O Z_{i,j}(J)-\lambda_O Y
 = \sum_{v\text{ finite}}
       (\lambda_O\mathcal L_v-\lambda_O H^0(E_v,W))
       -r_2(E)\lambda_O W .
$$

这里 $H^0(E,W)$ 与 $H^0(E,W^*)$ 为零，因为 $\sigma$ 分别以 $\xi$ 与 $\xi^{-1}$ 作用，而分圆特征在 $\sigma$ 处平凡。把基数公式取以 $|k|$ 为底的对数即得这些长度。在非分歧位处局部差为零。在任意其他有限位处，若 $D_v$ 是指定的局部上闭链群，则由定义上边缘的正合列，该差等于 $\lambda_O D_v-\lambda_O W$。在受约束的位处，上闭链由其在惯性与 Frobenius 上的值决定，而前一个值由后一个值决定。故 $\lambda_O D_v\leq\lambda_O W$。在 $S$ 中远离 $\ell$ 的位处，超出部分的代价至多为 $b_v$。

对 $v\mid\ell$ 令 $r_v=\operatorname{rank} Z_v$。$Z_v$ 上所有标量坐标取值生成 $Z_v^\vee$ 的一个自由子模，其秩至多为 $r_v$。定义线性关系的每个局部解都给出从这个子模到 $O/\pi^j$ 的同态：把坐标取值送到解的相应坐标。按定义，取值之间的每个依赖都是一个关系。这个解上的映射是单射，故 $\lambda_O D_v\le jr_v$。所述秩和之界抵消了可能的阿基米德损失。得到


$$
\lambda_O Z_{i,j}(J)\leq\lambda_O Y+L_T .
$$

旧的不良位处 $C_v(W)$ 的选取是重要的：在那里使用所有局部上闭链会增大 $L_T$ 定义中的局部误差。


**控制终端集处的对偶.** 借助一个相容的本原根，把阶整除 $\ell^M$ 的单位根所成的底层常群与 $\mathbb Q/\mathbb Z$ 的相应子群等同；所有伽罗瓦作用保留其分圆因子。设 $z\in Z_{i,j}(J)$ 有某个在模 $\pi^j$ 下具有单位坐标的取值。在 $H$ 上，$z$ 与每个对偶上闭链 $y$ 都是同态。$z(H)$ 的张成是 $W$：它 $\rho(G)$-稳定，且 $z([g,\sigma])=(1-\xi)z(g)$，因为 $z(\sigma)=0$。一个具有单位坐标的向量在完整矩阵代数下生成 $W$。对 $z(H^c)$ 同样的张成断言成立。

对 $t\in O$ 定义双加性函数


$$
B_t(h,h')= y(h')(t z(h))-y(h^c)(t z(h'^c)),\qquad h,h'\in H .
$$

我们证明 $B_t(h,h)=0$。$y$ 在 $w_0$ 与 $\bar w_0$ 处惯性上的限制为零：那里非分歧条件的对偶是非分歧的，且惯性作用平凡。由零约束，对 $z$ 同样如此。因此它们在 $\gamma_0 h$ 与 $(\gamma_0h)^c$ 处的值与在 $h,h^c$ 处的值相同。按前述构造选取一个新的辅助素数，使 Frobenius $\phi$ 充分接近 $\gamma_0h$，以致 $y,z$ 及其共轭的这些值一致。它们是局部常值的。$\phi$ 与 $\phi^c$ 都作用在 $W,W^*$ 上平凡。终端包含产生一个上闭链 $z'$，允许在这个新对处分歧，且满足


$$
z'(\gamma)=z(\phi),\qquad z'(\gamma^{-c})=z(\phi^{-c})=-z(\phi^c).
$$

全局杯积 $tz'$ 与 $y$ 的局部不变量之和为零。在旧位处，这些类由构造是正交的；在远离新对与旧位处，二者都非分歧。在新对处，对偶类非分歧。对平凡作用，一个上闭链与一个非分歧对偶类的局部配对，是用后者在 Frobenius 上的值去配前者在规范化温和惯性上的值（至多差杯积次序带来的一个公共符号）。具体地，杯积后再取温和剩余，把到 $\operatorname{Hom}(I^{\rm tame},W)$ 的限制与 Frobenius 的非分歧值缩并；规范化把作用在素元的 $q$ 次根上（由所选本原 $q$ 次根给出）的温和生成元送到 $1$。对阶为 $m\mid\ell^M$ 的循环直和项，用相容根把它局部等同于 $\mu_m$。$a\in E_w^\times$ 的 Kummer 类在此规范化下的温和值为 $v_w(a)\bmod m$：单位元的 Kummer 扩张非分歧，因为 $m$ 与剩余特征互素。与非分歧特征配对，就是用该特征在 $a$ 的局部 Artin 符号上的值配对，从而只依赖 $v_w(a)$ 乘以 Frobenius。对循环直和项的加性给出关于 $W$ 的断言。在共轭位处，规范化生成元是逆共轭，因为 $c$ 反转单位根。把两个规范化生成元换成 $\gamma,\gamma^{-c}$，会把两个取值乘以同一个模 $\ell^M$ 的单位。于是该零化读作 $y(\phi)(t z(\phi))-y(\phi^c)(t z(\phi^c))=0$，如所断言。

极化给出 $B_t(h,h')+B_t(h',h)=0$。把其第一个变元用 $\sigma$ 共轭。两个变换法则是


$$
B_t(\sigma h\sigma^{-1},h')=B_{\xi t}(h,h'),\qquad
 B_t(h',\sigma h\sigma^{-1})=B_{\xi^{-1} t}(h',h).
$$

事实上，$\sigma$ 与 $\sigma^c$ 在 $W$ 上的标量作用相反，而对偶作用反转这些标量。在变元已共轭的极化恒等式中代入 $\xi t$，再减去原恒等式，得到 $B_{(\xi^2-1)t}(h,h')=0$。于是 $B_t=0$ 对所有的 $t$ 成立。

把 $z(h)\mapsto y(h^c)$ 唯一地延拓为 $O$-线性映射 $\eta_y:W\to W^{*c}$。为看出良定义性，取一个关系 $\sum_j a_j z(h_j)=0$。计算 $\sum_j a_j y(h_j^c)$ 在 $t z(h'^c)$ 上的值，对所有 $h',t$ 都得到零，这由 $B_{a_jt}(h_j,h')=0$ 给出。这些向量加性地张成 $W$，包括它们的所有标量倍数。把 $h$ 用 $g\in G$ 共轭，得到 $\eta_y(\rho(g)z(h))=g^c\cdot y(h^c)$，因为 $H$ 在两个模上的作用平凡。因此 $\eta_y$ 是等变的。上边缘在 $H$ 上为零，所以这是对偶类上的线性映射。若 $\eta_y=0$，则 $y$ 在 $H$ 上为零。把 $y(\sigma)=0$ 按其唯一上边缘规范化，因为 $\xi^{-1}-1$ 是单位。于是 $y([g,\sigma])=(1-\xi^{-1})y(g)$ 表明 $y=0$。因此，$\lambda_O Y\leq G_T$ 成立，只要这样的 $z$ 存在。

最后，令 $j$ 为层次 $e$ 处约束模的循环子模的最大指数（从而这些循环阶为 $\pi^j$）。若 $j=0$，该模为零。否则每个这样的上闭链的每个取值都在 $\pi^{e-j}W_e$ 中，其中 $W_e=T/\pi^e$。把 $T/\pi^j$ 与这个子模等同，办法是乘以 $\pi^{e-j}$。在这个等同下作除法，把顶层模嵌入 $Z_{i,j}(J)$：所有方程在 $O$ 上齐次，且所有惯性限制都保持。一个最大阶的上闭链在某处给出单位坐标。终端包含对每个层次都得到过。现在在 $j$ 处应用前述论证，即得对每个数据有 $\lambda_O Z_{i,e}(J)\leq G_T+L_T$。这就完成了对所指出塞尔默数据的终端估计。


**由表示数据得到的数值界.** 记 $f=r_2(E)$，并记 $G_0$ 为行列式数据中有限一般线性群之积的阶。设 $S$ 由 $\ell p_0p_1$ 上方的位点组成。对每个 $w\in S$（远离 $\ell$），假定存在惯性元 $u_w$ 使 $v(\det(\rho(u_w)-1))\le n v_\ell(G_0)$。剩余特征不同于 $\ell$ 时的局部欧拉示性数公式，连同 Tate 对偶 [19]，给出


$$
\lambda_O Z^1(E_w,W)-\lambda_O W=\lambda_O H^0(E_w,W^*).
$$

事实上 $\lambda H^1=\lambda H^0+\lambda H^2$ 且 $\lambda B^1=\lambda W-\lambda H^0$。对偶不变量群被 $\rho^*(u_w)-1$ 消灭。由于此处惯性固定 $\ell$ 的幂次单位根，由对偶与 Smith 标准形，其核的长度至多为 $v_\pi(\det(\rho(u_w)-1))$。这也界住了限制上闭链。这样的位点至多有 $4f$ 个。对 $g_0,g_0^{-c}$ 中的每个假定同样的行列式界，这为第一个素数多出两项。

对整体项，设存在 $g\in G$ 以单位标量 $\alpha$ 作用，而 $g^{-c}$ 以另一个单位标量 $\alpha'$ 作用。每个等变映射 $W\to W^{*c}$ 的取值都被 $\delta=\alpha-\chi_{\rm cyc}(g)\alpha'$ 消灭。它在固定的标准基向量处的值决定该映射，因为全矩阵代数由该作用张成。$\delta$-挠部分（属于 $W^*$）的长度至多为 $n v_\pi(\delta)$，故这也界住了此类映射空间的长度。特别地，若对某个 $h\in\{0,1\}$ 有 $\chi_{\rm cyc}(g)=p_h^n$ 且 $\alpha'=\chi_{\rm cyc}(g)^{t-1}\alpha$（$t\ge1$），则规范化整体项至多为 $n v_\ell(p_h^{nt}-1)$。当 $nt$ 至多为 $p_h$ 处一般线性块的维数时，整数 $p_h^{nt}-1$ 整除其阶：该阶含有因子 $p_h^{d nt}-1$，其中剩余次数 $d\ge1$。于是整体项、局部项与第一素数项的规范化之和至多为 $(4f+3)n v_\ell(G_0)$。该论证需要实际表示上的标量与惯性行列式信息；它并不由 Hecke 特征系统构造出附着的表示。

对临界比，取指定的驯顺生成元 $g_0$，它位于所选层次素数上方的 $w\nmid\ell$ 处。设其 Stickelberger 特征 $z=\vartheta(g_0)$ 满足 $z\ne1$ 与 $z^{q_w-1}=1$，且其欧拉指数表的大小至多为二。则在赋值环中 $(z-1)\mid(q_w-1)$：把 $0=1+z+\cdots+z^{q_w-2}$ 模 $z-1$ 约化即得该整除性。特别地 $\beta'-v(\boldsymbol{1}(\Theta_\varnothing)) \le4v_\ell(q_w-1)$。由于所选一般线性块位于大小为 $q_w$ 的域上，故 $q_w-1\mid G_0$。设论证中使用的每个特征 $\psi$ 处的插值恒等式为


$$
v(\psi(\Theta_J))=v(\boldsymbol{1}(\Theta_\varnothing))
                        +d\,v(\iota(R_\psi)),\qquad d\in\{1,2\},
$$

其中 $R_\psi$ 是去掉所述欧拉因子后的临界比。以联立特殊化误差 $2^{-\ell}$，这给出 $d\,v(\iota(R_\psi))\le4v_\ell(G_0)+2^{-\ell}$。赋值若为负，则已经满足所需的上界。对 $1\le n\le r$ 与 $f\ge1$，该估计与规范化塞尔默长度估计都给出公共容许量


$$
u_\ell=(4f+3)r v_\ell(G_0)+2^{-\ell}
$$

对所有所指的幂都如此。特别地，该比的逆范数至多为 $\ell^{u_\ell}$。插值恒等式以及所规定的惯性与标量性质，是本推导中与应用相关的输入。


## H 秩一特征与辅助路径


### H.1 主临界对的伽罗瓦线


设 $(\nu,z)$ 是 §11 中一个主对，源为 $U(1)$，目标为 $U(2z)$，$\nu$ 的权重为 $-c_v$；这里的 $v$ 是 $E$ 的复位置。常值源系统具有伽罗瓦特征 $1$、在每个选定处的惯性多项式 $X-1$，以及 Hodge--Tate 权重零。规范化之后所需的特征是不同的。我们显式描述它。使用把素元送到非分歧商中几何 Frobenius 的 Artin 映射，并计分圆特征 $\epsilon_\ell$ 的 Hodge--Tate 权重为 $-1$。

对全涡元 $x$，记 $|x|_{\mathbb A_E}$ 为规范化绝对值之积（在复位置处为模的平方）。置


$$
\Theta(x)=\nu(x/\bar x)^{-1}|x|_{\mathbb A_E}^{1-z}.
$$

它在 $E^\times$ 上平凡，这由乘积公式与 $\nu$ 的自守性给出。令 $\sigma$ 取遍嵌入 $E\hookrightarrow\mathbb C$，并在所选 CM 型上取 $s_\sigma=+1$，在其共轭上取 $-1$。无限分量为 $\prod_\sigma\sigma(x_\infty)^{a_\sigma}$，其中


$$
a_\sigma=1-z+s_\sigma c_v,\qquad v=\{\sigma,\bar\sigma\}.
$$

事实上，$\nu^{-1}$ 在 $x_v/\bar x_v$ 上的取值以 $c_v$ 为指数，而 $|x_v|_v^{1-z}$ 对两个指数各贡献 $1-z$。半秩位移为 $(1-(2z-1))/2=1-z$。

固定 $\iota:\overline{\mathbb Q}\hookrightarrow\overline{\mathbb Q}_\ell$，通过一个固定的阿基米德嵌入来等同 $\mathbb C$ 中的代数值。若 $x$ 是有限涡元，置


$$
t_\ell(x)=\iota(\Theta_f(x))
        \prod_{\sigma} (\iota\sigma)(x_{w(\iota\sigma)})^{a_\sigma},
$$

其中 $w(\iota\sigma)$ 是 $\ell$ 上方的位，由 $\iota\sigma$ 诱导，而后者在局部分量上的映射指其连续延拓。光滑的有限部分在一个固定的数域中取代数值。为看出这一点，取一个杀灭其单位特征的模数，选取射线类群的有限多个代表元，并把每个代表元取为其所在类的阶次幂。于是其有限特征值的某个幂等于一个域元素的若干共轭之积。这有限多个代数值，连同有限单位像与 $E$ 的正规闭包，已经足够。因此 $t_\ell$ 在 $\mathbb Q_\ell$ 的一个有限扩张中取值。它是连续的，而在对角元 $u\in E^\times$ 上两个因子相消，因为 $\Theta_f(u)=\prod_\sigma\sigma(u)^{-a_\sigma}$。整体类域论给出一个特征 $T_\ell:G_E\to\overline{\mathbb Q}_\ell^\times$，其拉回为 $t_\ell$。具体地，有限涡元类群对 $E^\times$ 的闭包的商是紧的（理想类群有限，且有限局部单位构成紧群）；在全虚域上它就是整体互反商。紧性使 $T_\ell$ 的赋值恒为零，故其整数系数环提供一个稳定的秩一格。

在 $w\nmid\ell$ 处，互反律下的局部特征是 $\iota\Theta_{f,w}$，包括其温和单位特征。在非分歧位处 $T_\ell(\operatorname{Frob}^{\rm geom}_w)=\iota\Theta_{f,w}(\varpi_w)$。在 $w\mid\ell$ 处，它到局部单位的限制是有限特征 $\iota\Theta_{f,w}$ 与 $\prod_{\sigma\mid w}(\iota\sigma)^{a_\sigma}$ 之积。在充分小的开子群上，有限因子平凡。秩一局部特征定理（Tate--Lubin--Tate）给出带标号的 Hodge--Tate 权重


$$
-a_\sigma=z-1-s_\sigma c_v .
$$

在几何互反律下，到单位上的拉回为恒等嵌入的特征就是在该嵌入处的 Lubin--Tate 特征；它在那里权重为 $-1$，在其他嵌入处为零。这确定了符号。局部特征是潜在晶体的，且当其有限因子非分歧时是晶体的。关于单位判据与带标号权重的一般参考文献是 B. Conrad，*Lifting global representations with local properties*，附录 B，特别是命题 B.4。此外


$$
T_\ell^c T_\ell=\epsilon_\ell^{2(1-z)}.
$$

事实上，复共轭反转 $\nu$-因子，而涡元范数的化身是 $\epsilon_\ell$，这可在非分歧几何 Frobenius 元素构成的稠密集上验证。有限阶扭曲 $\eta$（在 $U(1)$ 上）把 $T_\ell$ 乘以 $x\mapsto\eta(x/\bar x)^{-1}$ 的化身，故所有带标号权重不变。

因此，在构造提升形式的表示之前，这条线、其规范化及其局部不变量都已经可用。要在该表示中识别它，还需要非分歧 theta 提升的赫克公式，以及把表示附着到目标系统上。更确切地说，若在几乎所有的位处，几何 Frobenius 处的规范化目标迹等于扭曲线的迹加上 $\epsilon_\ell^{-i}$（$0\le i<2z-1$）之和，则由切博塔廖夫密度与连续性可把该等式延拓到 $G_E$。在特征零中迹的相等识别半单化。这个推导对成分之间的整扩张类没有任何推论，后者进入 R 中的同余估计。


### H.2 辅助路径端点处的规范化配对


我们给出关于对偶 Weyl 配对的两种断言，它们在 §11.5 中用于由周期配对还原整形式。这些断言涵盖整除钩数的素数。

在每个无限位处固定一个有限的有序列高集合 $0<s<n$；把行列式幂分开处理。在 $\mathbb Z$ 上取张量积 $T$（各因子为外幂 $\bigwedge^s\mathbb Z^n$），并令张量楔基为标准正交基。对方阵元组 $X$，记 $e(X)$ 为其张量，其中对应高度 $s$ 的列的那个因子是该位处前 $s$ 列的楔积。$e(X)$ 的坐标是旗子式的乘积。令 $P$ 为这些多项式的整张成，并赋予 $W=P^\vee$ 其在 $T$ 中的赋值实现。更具体地说，坐标映射 $T^\vee\twoheadrightarrow P$ 把线性泛函 $a$ 送到 $a(e(X))$。作为齐次多项式的子群，$P$ 是有限秩自由群。因此对偶包含 $W\hookrightarrow T$ 在 $\mathbb Z$ 上分裂。特别地 $W=T\cap W_{\mathbb Q}$。在 $\mathbb C$ 上，这些赋值张成 $W_{\mathbb C}$，因为一个在所有方阵上消失的多项式必为零。由稠密性，可逆矩阵即已足够。此处的 Weyl 度量正是张量度量的限制；它在实框架上的核为


$$
K(Y,X)=e(Y)^t e(X)=\prod_{\tau,s}\det((Y_\tau^t X_\tau)_{[1,s],[1,s]}),
$$


其中每个列对应一个因子。此恒等式由柯西--比内公式得到。

把每个高度 $s$ 替换为 $n-s$，得到 $T',W'$。在每个因子中应用带方向的互补楔映射，并重新排列张量因子。由此得到的张量基的带号置换保持其整格与度量。它把 $W_{\mathbb Q}$ 映到 $W'_{\mathbb Q}$ 上：对任一位处的可逆 $g$，将其前 $s$ 列楔在一起所得的像等于 $\det(g)$ 乘以后 $n-s$ 列的楔积，其中这些列取自 $g^{-t}$，至多相差固定的排序符号。这是 Jacobi 的互补子式恒等式：把一个基子式与其互补楔积相楔，并对所得的最高形式取值即可得到。把框架的列序反转，就使这些列成为新框架的前列。逆互补映射给出反向包含。饱和性现在给出整的等距同构 $J:W\to W'$。其符号由把最高单位框架送到规定的对置单位框架而固定。在每个有 $c$ 列的位置处，行列式乘子为 $\det(g)^c$；对偶最高权下两个行列式指数之和为 $-c$。因此行列式幂在该不变配对中相消。此构造逐位地适用于它们的张量积。

取互补形状的一个整多项式基 $p=(p_i)$ 与 $W'$ 的对偶基。令 $G$ 为该对偶基下的限制张量格拉姆矩阵。于是对互补形状有 $K(Y,X)=p(Y)^tG p(X)$。置


$$
H_{ij}=p_i(\partial)p_j(0),\qquad
 f(X)=K(I,X),\qquad h=f(\partial)f(0).
$$


则 $H$ 是对称整矩阵。我们断言 $HG=hI$。为看出这一点，给复多项式空间赋予 Fischer 厄米特形式，其中单项式 $X^\alpha$ 两两正交，平方范数为 $\alpha!=\prod_i\alpha_i!$。此形式在酉行替换下不变：乘以一个线性变量与其共轭微分算子互为伴随，而酉替换保持这些伴随关系以及 $1$ 的范数。因此 $P_{\mathbb C}$ 上以 $H$ 为矩阵的度量，与以 $G^{-1}$ 为矩阵的限制张量度量的对偶，都是不变的。框架张量的张成是不可约的：最高楔的张量具有各因子最高权之和，而该权空间是一维的。故完全可约性与最高权理论把生成最高张量置于单个不可约直和项中。其轨道张成框架张量。此论证也适用于各位上的乘积。Schur 引理给出 $H=cG^{-1}$。在单位框架 $v=p(I)$ 处，张量 $e(I)$ 的平方范数为 $v^tGv=1$。$f$ 的系数向量为 $Gv$，故


$$
h=(Gv)^t H(Gv)=c.
$$

特别地 $h$ 是正整数。对端点配对取 $A=GJ$。整矩阵 $C=J^{-1}H$ 满足 $CA=hI$。对 $v\in W_{\mathbb C}$，泛函 $u\mapsto u^tAv$ 等于与 $\overline{Jv}$（作为 $W'$ 的元素）的厄米特配对，后者的范数为 $\|v\|$。这证明了所给规范化下的逆映射与等距性。

对所得到的整数还有一个与维数无关的界。对互补形状中的 $D$ 个盒子，展开 $f$ 至多给出 $\prod_s s!\le D!$ 个带号单项式（按重数计），每个总次数为 $D$。每一对对其 Fischer 乘积至多贡献绝对值 $D!$。因此 $h\le(D!)^3$。当 $D\le br^4$、$r\le3x^5$ 且 $L=\log b\le x^{1/100}$ 时，这给出 $\log h\le3br^4\log(br^4)\le x^{22}b$，对充分大的 $x$ 成立。故任何满足 $\log N\le x^{99}b^2$ 的周期分母都满足 $hN\exp(x^{200}b^2)\le\exp(x^{201}b^2)$。


### H.3 一个清除最终路径的统一整数


下面的归约使扭曲中的一致性变得显式。令 $Q$ 为其辅助位之积，$q_Q$ 为这些位的绝对范数之积，$t$ 为生成网格模的一个有限 idele。在端点处记 $u=\overline{t\alpha}/(t\alpha)$，其中 $t$、$q_1\alpha$、$\alpha^{-1}$ 与 $q_Q M^b/t$ 都是整的有限 adele。这四个整性条件就是下文所用的关于网格模及其固定分数生成元的假设。取 $A_0=M^b q_1$，则


$$
q_QA_0u=(q_Q M^b/t)\,\overline{tq_1\alpha}\,\alpha^{-1}
 \quad\text{and}\quad q_Q A_0u^{-1}=\overline{q_QA_0u}.
$$


两个右端都是整的。因此在 $q_Q$ 之外，$A_0u$ 与 $A_0u^{-1}$ 在每个嵌入下都是整的。特别地，整行列式指数 $l$ 的任一符号至多付出公分母 $A_0^{m|l|}$ 的代价，这发生在块点 $\mathrm{diag}(g,u^m)$ 处。

为精确起见，其余局部输入如下。在平移后的 Weyl 格所给出的规范中，最后路径上的每个单边核把整向量映入整格的 $d_0^{-1}$ 倍，对每个 $q_Q$ 之外的素数都如此，其中


$$
d_0=(M^b)^{2f(2n_m)^2}(M^b d)^{br^4}.
$$


这里 $d$ 是原来的二次素数。假定中间分支矩阵为整，且以单维指数 $l_\tau$ 等变，满足 $|l_\tau|\le br^4+\lceil20b\rceil$；并假定规范化路径周期展开为这些分支配对的有限和，系数为代数整数。最后一个条件包含其类体积规范化。定义


$$
N_0=(M^bq_1)^{mf(br^4+\lceil20b\rceil)}d_0^{2m}.
$$

对整的初值，对每一半中 $m$ 条边作归纳可知，乘以 $d_0^m$ 后每个端点向量在其平移格中为整。平移后向量的中间配对为整，因为其矩阵为整。回到原框架只需付出 $u^m$ 的行列式特征；上述公式清除了它们的乘积。双线性给出因子 $d_0^{2m}$，而求和保持整性。于是这一个 $N_0$（与 $Q$ 无关）在 $q_Q$ 之外清除所有这样的周期。

在容许尺度下，$m\le2\sqrt{x}$，$n_m=k+m(5r+1)\le x^6$，$r\le3x^5$，$q_1,f\le x^{12}$，对固定参数最终有 $d\le\log x$，且 $\log M\le22L$，$L\le x^{1/100}$。代入后给出 $\log(M^bq_1),\log(M^bd)\le 24b x^{1/100}$，对充分大的 $x$ 成立。由此 $\log d_0\le x^{26}b^2$，且 $mf(br^4+\lceil20b\rceil)\log(M^bq_1)\le x^{35}b^2$，故 $\log N_0\le x^{36}b^2$。这满足 $x^{99}b^2$ 的预算。上面的规范化端点 Weyl 对偶在所指的 Weyl 模型中是无条件的。把分母公式应用于算术路径仍需要单边整估计、所述的分支变换与有限整展开。它还把到主形式满射的构造、转过弯处的周期恒等式以及阿基米德周期界留待确立。


**单个矩阵指示子的分母.** 
下面是 $d_0$ 背后的局部计算。固定素数 $p\nmid q_Q$，记 $N=M^b$，并令 $a,a'$ 为一条边两端的秩。置 $s=aa'$ 与 $\mathcal A=(\mathcal O_E/\mathfrak m)^s$，其中 $Nq_Q\in\mathfrak m$。在 $\mathfrak m$ 的各位处的 Schrödinger 实现中，把整真空取为整格的特征函数（带其选定的真空标量）。在整格上对一个剩余矩阵 $S$ 的投影有如下有限傅里叶展开


$$
{\bf1}_{x=S}=\frac1{|\mathcal A|}\sum_{\xi\in\widehat{\mathcal A}}\xi(-S)\xi(x).
$$


事实上，非平凡特征在对偶群上的和为零，而在 $x=S$ 处每一项都等于 1。阶 $|\mathcal A|$ 整除 $(Nq_Q)^{2fs}$，因为 $\mathcal O_E/(Nq_Q)$ 满射到 $\mathcal O_E/\mathfrak m$ 上且 $[E:\mathbb Q]=2f$。因此 $N^{2fs}/|\mathcal A|$ 是 $p$-整的，分子中的单位根亦然。

为清楚起见，解释此等式所需的局部模型如下。对标准真空使用自对偶的有限加性配对。在其分裂 Schrödinger 坐标中，剩余变量的一个特征在真空上以乘法作用，等价地在相反的各向同性方向上以一个 Heisenberg 算子作用。在取 $t$ 为 $\mathfrak m$ 的生成元的坐标中，其参数在共轭支撑上为 $\overline{t^{-1}z}$，其中 $z$ 是剩余向量的一个整提升，并在别处延拓为零。特征等同使用该模的本原加性特征；选取相反符号则把 $z$ 换成 $-z$。乘以 $N$ 使每个这样的参数在 $p$ 上方为整，因为 $Nq_Q/t$ 为整且 $q_Q$ 是 $p$-adic 单位。因此乘以 $N^{2fs}$ 后的边指示子是 $p$-整的整真空平移线性组合，平移层为 $N$。此计算在指示子中把真空标量计入一次；再插入一个副本会改变该规范化。

几何算术输入现在可以在各个真空平移上陈述。对任一这样的平移 $v$，记 $F_v$ 为其在基本 CM 周期尺度处的规范化 Taylor 级数，此时变量尚未乘以 $Nd$。要求


$$
\partial^\alpha[F_v(Nd\,Z)]_{Z=0}\in\mathcal O_p
 \qquad (|\alpha|=D')
$$


对出现的 Schur 元的所有次数 $D'$ 成立，其中 $\mathcal O_p$ 是所选嵌入处的赋值环。还要求在平移后的 Weyl 规范中具有协变性：在把源与目标变到 $p$ 上方的整框架后，它们在标准数据上的改变保持刚才描述的 $\mathcal O_p$-张成。只要两个酉群上的弱逼近、射流核的有理等变性，以及局部整元素对标准数据张成的保持都成立，通常的有理换框架就给出这一归约。这些是分别的局部模型输入。

在这些框架中，项 $P(\partial)F_v(cZ)|_{Z=0}$（$P$ 为次数 $D'$ 的整齐次 Schur 多项式）付出分母 $(Nd)^{D'}$ 的代价，只要 $c$ 是 $p$-整的。这可由乘以 $(Nd)^{D'}$、利用齐次性并把 $P$ 按导数中的整单项式展开得到。同样的断言对平移的整线性组合成立。由超度量不等式，整矩阵作用于向量所得输出的上确界范数被该向量的上确界范数控制。与傅里叶计算结合，这给出单边分母 $N^{2fs}(Nd)^{D'}$。由于 $s\le(2n_m)^2$ 且 $D'\le br^4$，它整除 $d_0$。该结果把所断言的单边界归约为真空平移的缩放 CM 导数及其局部协变性；仅凭初等傅里叶展开不能确立那些算术性质。


### H.4 主临界线的 Selmer 数据


固定主对 $(\nu,z)$（位于阶段 $1\leq j\leq m$），并令 $t_0=2z-1$。记 $p_0,p_1$ 为两个不同的层次素数，$f=[E:\mathbb Q]/2$。$\nu$ 在每个所选位处的驯特征，是规定剩余特征的 $j$ 次幂，该特征的阶为 $q_2=(q_0d)^{s+6}$。在每个 $p_h$ 上方的每一对共轭位中，有一个位被选中，且 $p_h\equiv 1\pmod {q_2^2}$。这些是该构造的层次条件与主对条件。特别地，$p_h$ 在 $E$ 中完全分裂，其导子整除 $q_1d\mid q_2$。把 $\ell$ 处的系数域扩大到包含特征值与所有带标号的嵌入。令 $\mathcal O$ 为其整数环，$\pi$ 为一个素元，$T$ 为 §H.1 的稳定线，其特征为 $\tau$。它在一对复嵌入处的权为 $z-1-c_v$ 与 $z-1+c_v$，且 $\tau^c\tau=\epsilon_\ell^{1-t_0}$。该线可能分歧的位只有 $\ell p_0p_1$ 上方的那些。


**$\ell$ 处的局部秩.** 
对 $v\mid\ell$，令 $Z_v$ 为连续的 $T$-值上闭链，其有理上同调类属于 Bloch--Kato 群 $H^1_f(E_v,V)$，$V=T[1/\ell]$。这通过在每一挠层施加在 $Z_v$ 上成立的那些齐次赋值关系，规定了 G.2 中的整条件。上边缘落在 $Z_v$ 中。该模在 $\mathcal O$ 上无挠且有限：上边缘是 $T$ 的一个像，且 $H^1(E_v,T)$ 由局部伽罗瓦上同调有限生成。紧分解群上的有理上闭链具有有界的像，故把 $Z_v$ 与系数域作张量可恢复所有具有有限类的有理上闭链。该特征是潜在晶体型的，从而是 de Rham 的。Bloch--Kato 维数公式（[*L-functions and Tamagawa numbers of motives*, 推论 3.8.4](https://virtualmath1.stanford.edu/ conrad/BSDseminar/refs/BKTamagawa.pdf) [27]）给出 $\dim H^1_f=\dim H^0+\dim(D_{\rm dR}/\mathrm{Fil}^0)$。加上上边缘维数 $1-\dim H^0$ 得到


$$
\operatorname{rank}_{\mathcal O} Z_v
  =1+\#\{\sigma\mid v : \operatorname{HT}_{\sigma}(V)<0\}.
$$


由于一对共轭处的两个权之和为 $2z-2\geq0$，至多一个为负。求和得到 G.2 中所需的界 $\#\{v\mid\ell\}+f$。

**一个惯性标量与旧的局部项.** 
记 $Q=q_2$。在所选的一个 $w\nmid\ell$ 处（位于 $p_h$ 上方），值 $\xi$（即 $\tau$ 在驯生成元上的取值）的阶为 $Q/\gcd(Q,j)$，这来自局部互反律下的秩一公式。生成元或特征取逆保持该阶。选取 $a\in\{2,5\}$，它与 $\ell$ 不同。由于 $a\mid q_0$，有 $a^s\mid Q$，且在构造尺度上 $a^s\ge 2^s=m^{22}>2m$。若 $\xi$ 的剩余阶整除 $2$，则 $Q\mid 2j\ell^b$ 对某个 $b$ 成立，这将蕴含 $a^s\mid 2j$。因此 $\xi^2-1$ 与 $\xi-1$ 是单位。$w$ 处的惯性有平凡分圆特征，故 $\tau(\sigma^{-c})=\tau(\sigma)=\xi$，其中 $\sigma$ 为所选生成元；这里 $\sigma^{-c}=(c\sigma c^{-1})^{-1}$。这也处理了共轭位。$p_0,p_1$ 中至少有一个不同于 $\ell$，故这样的 $\sigma$ 总存在。秩一时的矩阵代数条件成立，因为恒等元在像中。

对 $W=T/\pi^u T$，局部 Tate 对偶在任何这样的 $w$ 处没有不变量：惯性在其上以一个生成元为 $\xi^{-1}$ 的方式作用，且 $\xi-1$ 是单位。局部对偶性与 $w\nmid\ell$ 处的欧拉特征于是给出 $\operatorname{length} Z^1(E_w,W)=\operatorname{length}W$。因此 G.2 中限制后的旧局部上闭链具有零正超出。释放第一个辅助素数的两个行列式损失也会消失，只要它的 Frobenius 与逆共轭具有规定的剩余惯性值。这是 G.2 中一个开放的合同余条件。


**整体项.** 
$W$ 的共轭 Tate 对偶具有特征 $\epsilon_\ell(\tau^c)^{-1}=\tau\epsilon_\ell^{t_0}$。作为 $\mathcal O$-模，Tate 对偶在 $\mathcal O/\pi^u$ 上秩一自由：$\mathcal O$ 的迹对偶分式理想是主的。取 $p_h\ne\ell$。对 $p_h$ 上方某个一次位处的算术 Frobenius 提升，分圆值为 $p_h$；$T$ 在该处的分歧不影响所显示的特征商。因此从 $W$ 到其共轭 Tate 对偶的每个等变映射的像都被 $p_h^{t_0}-1$ 湮灭。它在一个基向量上的值确定该映射。关于 $u$ 一致地，等变映射空间的长度除以 $v_\pi(\ell)$ 至多为 $v_\ell(p_h^{t_0}-1)$。群阶预算涵盖这个整数：$t_0=2z-1\le 2r-1\le r t$（$t=5r$），而因子 $p_h^{t_0}-1$ 出现在所选 $\mathrm{GL}_{rt}(\mathbb F_{p_h})$ 的阶中。于是我们对具有所述局部条件的显式非扭曲线，验证了 G.2 中的秩、标量与长度假设。G.1 中的剩余域大小条件可通过在每个固定挠层处作非分歧系数扩张来满足（其分歧指数不变）。


**常数的提升上的分裂 Hecke 作用.** 
令 $N=2z$，并取一个分裂的 $w\nmid\ell$，它远离层次与驯扭曲 $\eta$ 的导子。记 $q=\#k_w$。使用带局部真空 $\mathbf1_{\mathcal O_w^{N\times1}}$ 的分裂 Schrödinger 模型。对分裂特征 $a$（秩为 $d$），其 Frobenius 因子为


$$
c_d(a)=q^{d/2}a(\varpi_w/\bar\varpi_w)\upsilon(\varpi_w)^{-d}
$$

其中 $\varpi_w$ 解释为局部素元 idele，$\upsilon$ 是酉分裂 Hecke 特征。记 $\alpha=c_1(a_W)$ 与 $\beta=c_N(a_V)$ 为该对在源与目标处的因子。源侧局部变量的共轭对应于伴随 Hecke 作用。

对未平均的双陪集和，在秩 $d$ 下用 $P_d(X)=\sum_i(-X)^i q^{\binom{i}{2}}T_i$ 规范化 Hecke 多项式。$T_i$ 中的陪集由 $i$-平面 $U\subset k_w^d$ 标定：可以取代表元 $\gamma_U$ 为整，其初等除子中 $\varpi_w$ 出现在 $i$ 个轴上、其余处为 $1$，且约化核为 $U$。对矩阵 $y$（宽度为 $d$），$y\gamma_U^{-1}$ 为整恰当 $y$ 为整且 $\bar y$ 湮灭 $U$。事实上，在适配的整基中，该逆把 $U$ 的坐标除以 $\varpi_w$。若 $y\gamma_U^{-1}$ 为整，则乘以 $\gamma_U$ 即得 $y$ 的整性。

因此在目标真空上，转置陪集给出乘子 $\alpha^i$ 乘以 $y\gamma_U^{-1}$ 的整性指示子，其中 $y$ 是局部列的转置。在对偶源真空上，逆陪集给出相同的表达式，其中 $y$ 为列且乘子为 $\beta^i$。这些就是分裂 Weil 变量替换公式：行列式的赋值为 $i$，其非分歧分裂特征值为素元值的 $i$ 次幂，而逆平方根 Jacobian 贡献 $q^{di/2}$，其中 $d$ 是对置空间的秩。于是对整的 $y$，设其剩余秩为 $a$、宽度为 $d$，所得的加权和（其中 $Z$ 计入特征与 Jacobian）为


$$
\sum_{i=0}^{d-a}{d-a\brack i}_q(-Z)^i q^{\binom{i}{2}}
 = (Z;q)_{d-a},\qquad (Z;q)_h=\prod_{i=0}^{h-1}(1-q^iZ).
$$


这里高斯二项式计数 $i$-平面（位于 $\ker\bar y$ 中）的个数；有限 $q$-二项式恒等式由展开乘积得到。对非整矩阵每一项都消失。列与其转置具有相同的秩 $a\in\{0,1\}$。因此


$$
(Z;q)_{N-a}=(Z;q)_{t_0}(q^{t_0}Z;q)_{1-a}.
$$

在目标处取 $Z=\alpha X$。那么源侧的多项式变元为 $q^{t_0}\alpha X/\beta$。

对整体过渡，假定 theta 核的所选截面在 $w$ 处具有此真空分量，且整体提升在其有限平移下等变地配对源形式与核。在通常的 theta 积分中，只要核与所选截面具有指定的变换律，由不变测度下的积分变量替换即可得到该等变性。它把一个目标 Hecke 和移到真空上，然后把伴随的源和移到源形式上。$U(1)$ 上的常源具有 Hecke 多项式 $1-X$，因为唯一的秩一素元平移固定它。因此其提升具有倒 Hecke 多项式


$$
(\alpha X;q)_{t_0}\bigl(1-q^{t_0}\alpha\beta^{-1}X\bigr).
$$


如手稿中特征提升的规范化那样，把整体提升乘以源层次指数保持此恒等式。要读出其特征值，需要提升非零。

在几何 Frobenius 处经目标规范化扭曲 $\alpha^{-1}$ 之后，负的一次项系数为 $q^{t_0}/\beta+\sum_{a=0}^{t_0-1}q^a$。为核对规范化，记 $u=\nu\eta$。在偶秩中，分裂约定为 $a_V=u\,\upsilon_{U(1)}^{z}$，其中 $\upsilon_{U(1)}(x/\bar x)=\upsilon(x)^2$。故 $\beta=q^{z}u(\varpi_w/\bar\varpi_w)$。因此第一项为 $q^{z-1}u(\varpi_w/\bar\varpi_w)^{-1}$，即 §H.1 中 $u(x/\bar x)^{-1}|x|^{1-z}$ 的素元值。其余各项是 $\epsilon_\ell^{-a}$ 在几何 Frobenius 上的值。若附着于目标的连续表示具有这些 Hecke 多项式，则在 $E$ 的密度一集合的一次非分歧素数上，这给出规范化迹


$$
\eta^{-1}_{\ell}\tau+\sum_{a=0}^{2z-2}\epsilon_\ell^{-a},
$$


其中 $\eta_\ell$ 是 $x\mapsto\eta(x/\bar x)$ 的化身。远离分歧的一次素数在 $E^+$ 上分裂；其余绝对剩余次数至少为二的素数具有收敛的倒范数和。Chebotarev [25] 与连续性把此迹等式延拓到 $G_E$，而特征零特征理论识别半单化。

该局部计算使用所示的分裂作用。要把它应用于手稿中的提升，必须把实际的非分歧截面与等变整体配对同这些规范化等同起来，并提供所附着的目标表示。整扩张类与逐个生成元的清除算子需要分别的一次同余。对更高秩的分支，还需要分歧标签的相容性以及主和项中某个格的完整整矩阵张成。


**源码对应.** 
在修订版 `72fead1` 处，可将这些计算与[主和项的 Selmer 数据](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Congruences/Selmer/MainSummands.lean#L294)、[分裂真空 Hecke 计算](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/Weil/Unramified/HeckeTransfer.lean#L413)、[常提升的特殊化](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/OneLift/HeckeValues/CharacterLiftNorm.lean#L215)以及[规范化 Frobenius 迹恒等式](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Congruences/GaloisRepresentations/RowsFromEigensystems.lean#L340)作比较。


## 来源与整理

Levent Alpöge 与 Claude 一起发展出原始论证 [2]。Luke Sernau、Anthropic 的同事以及 Claude 制作了本文所用的可读版本。该仓库把形式文本与随附文档的撰写归功于 Claude，把改写工作归功于 Anthropic 的合作者 [28]。Jimmie Adriazola 的早期手稿重建了最初的推导 [29]。Zhang、Slijepčević 与 Rubinstein 给出了进一步的叙述 [3,4,5]。

Kimi 协助了初步重建。OpenAI Codex 起草了解析部分的论述，并把它与所指出的源码声明作了比对。ChatGPT 起草、比对并修订了关于短形式、扩散与行列式下界的三个小节及其综合。短形式的论述还取自更早的一份工作稿。

算术部分的工作稿包含对局部框架、矩、上同调与周期论证的进一步 AI 辅助重建。§D.5 中的大素数界使用了精化的 Coates–Sinnott 定理 [20]；§F.1 使用了定酉质量公式（definite unitary mass formula）[22]。指向形式源码的超链接记录了构造的来源。本稿的算术断言仅限于从所述假设出发的推导。


[1] S. A. Stepanov. “On the number of points of a hyperelliptic curve over a finite prime field”. In: Mathematics of the USSR-Izvestiya 3(5) (1969), 1103–1114. DOI: 10.1070/IM1969v003n05ABEH000834.
[2] Levent Alpöge. [Untitled note on the Riemann hypothesis]. 2026. URL: <https://alpo.ge/remark.pdf>.
[3] Robin Zhang. A preliminary note on Alpöge's proposed proof of the generalized Riemann hypothesis. Hexagon 2611.00809, version 2. 2026. URL: <https://hexagonmath.org/2611.00809v2>.
[4] Siniša Slijepčević. Outline of Alpöge's proof of the generalised Riemann hypothesis. Hexagon 2611.00812, version 1. 2026. URL: <https://hexagonmath.org/2611.00812v1>.
[5] Michael Rubinstein. Alpöge/Claude proof of the Generalized Riemann Hypothesis. 2026. URL: <https://www.math.uwaterloo.ca/ mrubinst/alpoge_claude_grh/>.
[6] Hugh L. Montgomery, Robert C. Vaughan. Multiplicative Number Theory I. Classical Theory. Cambridge University Press, 2006. DOI: 10.1017/CBO9780511618314.
[7] David Vernon Widder. The Laplace Transform. Princeton Mathematical Series 6, Princeton University Press, 1941. URL: <https://press.princeton.edu/books/hardcover/9780691653693/laplace-transform>.
[8] F. A. Behrend. “On Sets of Integers Which Contain No Three Terms in Arithmetical Progression”. In: Proceedings of the National Academy of Sciences 32 (1946), 331–332. DOI: 10.1073/pnas.32.12.331.
[9] Russell Brown. Lecture notes: harmonic analysis. University of Kentucky, 2001. URL: <https://www.ms.uky.edu/ rbrown/courses/ma773/notes.pdf>.
[10] Wojciech Banaszczyk. “New bounds in some transference theorems in the geometry of numbers”. In: Mathematische Annalen 296 (1993), 625–635. DOI: 10.1007/BF01445125.
[11] J. A. Green. “The characters of the finite general linear groups”. In: Transactions of the American Mathematical Society 80 (1955), 402–447. DOI: 10.1090/S0002-9947-1955-0072878-2.
[12] William Fulton, Joe Harris. Representation Theory: A First Course. Graduate Texts in Mathematics 129, Springer, 1991. DOI: 10.1007/978-1-4612-0979-9.
[13] Wee Teck Gan, Yannan Qiu, Shuichiro Takeda. “The regularized Siegel–Weil formula (the second term identity) and the Rallis inner product formula”. In: Inventiones Mathematicae 198 (2014), 739–831. DOI: 10.1007/s00222-014-0509-0.
[14] Winfried Bruns, Udo Vetter. Determinantal Rings. Lecture Notes in Mathematics 1327, Springer, 1988. DOI: 10.1007/BFb0080378.
[15] Avraham Aizenbud, Dmitry Gourevitch, Stephen Rallis, Gérard Schiffmann. “Multiplicity one theorems”. In: Annals of Mathematics 172 (2010), 1407–1434. DOI: 10.4007/annals.2010.172.1407.
[16] André Weil. “Sur certains groupes d'opérateurs unitaires”. In: Acta Mathematica 111 (1964), 143–211. DOI: 10.1007/BF02391012.
[17] J. S. Milne. Class Field Theory. Course notes, version 4.03. 2020. URL: <https://jmilne.org/math/CourseNotes/CFT.pdf>.
[18] Lawrence C. Washington. Introduction to Cyclotomic Fields. 2 ed., Springer, 1997. DOI: 10.1007/978-1-4612-1934-7.
[19] J. S. Milne. Arithmetic Duality Theorems. 2 ed., BookSurge, 2006. URL: <https://www.jmilne.org/math/Books/ADTnot.pdf>.
[20] Cornelius Greither, Cristian D. Popescu. “An Equivariant Main Conjecture in Iwasawa theory and applications”. In: Journal of Algebraic Geometry 24 (2015), 629–692. DOI: 10.1090/jag/635. arXiv: 1103.3069.
[21] Bruce Ferrero, Lawrence C. Washington. “The Iwasawa invariant $\mu_p$ vanishes for abelian number fields”. In: Annals of Mathematics 109 (1979), 377–395. DOI: 10.2307/1971116.
[22] Wee Teck Gan, Jonathan P. Hanke, Jiu-Kang Yu. “On an exact mass formula of Shimura”. In: Duke Mathematical Journal 107 (2001), 103–133. DOI: 10.1215/S0012-7094-01-10716-3.
[23] J. T. Tate. “Fourier Analysis in Number Fields and Hecke's Zeta-Functions”. In: J. W. S. Cassels, A. Fröhlich (eds.), Algebraic Number Theory, 305–347 (1967). Thompson Book Company.
[24] Dipendra Prasad. “The space of degenerate Whittaker models for general linear groups over a finite field”. In: International Mathematics Research Notices(11) (2000), 579–595. DOI: 10.1155/S1073792800000313.
[25] J. S. Milne. Algebraic Number Theory. Course notes, version 3.08. 2020. URL: <https://www.jmilne.org/math/CourseNotes/ANT.pdf>.
[26] Alexander Smith. Galois cohomology and the Greenberg–Wiles formula: CRM minicourse. 2026. URL: <https://www.asmith-math.org/CRMnotes.pdf>.
[27] Spencer Bloch, Kazuya Kato. “$L$-Functions and Tamagawa Numbers of Motives”. In: The Grothendieck Festschrift, Volume I, 333–400 (1990). Birkhäuser. DOI: 10.1007/978-0-8176-4574-8_9.
[28] Luke Sernau, 等. The Generalized Riemann Hypothesis for Dirichlet $L$-functions, in Lean 4. Readable edition, revision 72fead1. 2026. URL: <https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207/grh>.
[29] Jimmie Adriazola. The Alpöge Proof of the Riemann Hypothesis. Earlier reconstruction, revision 9eefc08. 2026. URL: <https://github.com/jimjamzola/RH-Alpoge-Reconstruction/tree/9eefc08b0819728d4dd2ef0568b49a61251af111/manuscript>.
