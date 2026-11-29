# week8

> **定理 8.3.1 (Cauchy 积分公式)**
> 
> 若 $f$ 在含 Jordan 闭曲线 $\gamma$ 及其内区域的区域上全纯, $z$ 在 $\gamma$ 的内区域, 则 $f\left(z\right)=\frac{1}{2\pi{}i}\oint_{\gamma}\frac{f\left(\zeta\right)}{\zeta-z}\,d\zeta$.

> **定理 10.1.1 (最大模原理)**
> 
> 若区域 $D$ 上的全纯函数 $f$ 的模 $\left|f\right|$ 在 $z_{0}\in{}D$ 处有局部极大值, 则 $f$ 在 $D$ 上为常值.

> **定义 13.1.3 (Laurent 级数)**
> 
> $f$ 在圆环 $A\left(a;r;R\right)$ 上的 Laurent 级数为 $\sum_{n=-\infty}^{+\infty}c_{n}\left(z-a\right)^{n}$, 其中正则部 $\sum_{n\ge0}c_{n}\left(z-a\right)^{n}$, 主部 $\sum_{n<0}c_{n}\left(z-a\right)^{n}$.

> **定义 13.2.2 (孤立奇点分类)**
> 
> $a$ 是 $f$ 的可去奇点若主部系数全为 $0$; 是 $m$-阶极点若 $c_{-m}\ne0$ 且 $n<-m$ 时 $c_{n}=0$; 是本性奇点若主部有无穷多项.

> **定理 13.2.4 (Riemann 可去奇点定理)**
> 
> $a$ 是 $f$ 的可去奇点当且仅当 $f$ 在 $a$ 的去心邻域上有界.

> **定理 13.2.5**
> 
> $a$ 是 $f$ 的可去奇点当且仅当 $\lim_{z\to{}a}f\left(z\right)$ 存在且有限.

> **定义 14.1.1 (留数)**
> 
> $f$ 在孤立奇点 $a$ 的留数 $\operatorname{Res}_{a}f$ 等于其 Laurent 展开中 $\frac{1}{z-a}$ 项的系数 $c_{-1}$.

> **定理 14.1.3 (留数定理)**
> 
> 若 $f$ 在区域 $D$ 上除有限个孤立奇点外全纯, $\gamma$ 是 $D$ 内的 Jordan 闭曲线且这些奇点都在 $\gamma$ 内, 则 $\int_{\gamma}f\,dz=2\pi{}i\sum\operatorname{Res}f$.

> **定义 14.1.4 (无穷远处的留数)**
> 
> 取充分大的 $R$, $f$ 在圆环 $A\left(0;R;\infty\right)$ 上的 Laurent 级数为 $f\left(z\right)=\sum_{n=-\infty}^{+\infty}c_{n}z^{n}$, 则 $f$ 在 $\infty$ 处的留数为 $\operatorname{Res}_{\infty}f=-c_{-1}$, 也即 $\operatorname{Res}_{\infty}f=-\operatorname{Res}_{0}\left(\frac{1}{z^{2}}f\left(\frac{1}{z}\right)\right)$.

## 12.3-4

寻找区域 $\left\{z\in\mathbb{C}:\operatorname{Re}z>0\;\text{且}\;\arg{}z\in\left(0,1\right)\right\}$ 与单位圆盘之间的共形等价映射.

### 解答 12.3-4

因 $0<1<\frac{\pi}{2}$, 条件 $\arg{}z\in\left(0,1\right)$ 已保证 $\operatorname{Re}z=\rho\cos\arg{}z>0$, 故该区域即角域

$$
D=\left\{z=\rho{}e^{i\theta}:\rho>0,0<\theta<1\right\}.
$$

幂函数 $z\mapsto{}z^{\pi}$ (取全纯分支) 把角域 $\left\{0<\arg{}z<1\right\}$ 映成角域 $\left\{0<\arg{}u<\pi\right\}$, 即上半平面 $\left\{\operatorname{Im}u>0\right\}$.

Möbius 变换 $u\mapsto\frac{u-i}{u+i}$ 把上半平面映成开单位圆盘. 故所求映射为

$$
F\left(z\right)=\frac{z^{\pi}-i}{z^{\pi}+i},
$$

它把区域 $D$ 共形地映成开单位圆盘.

$\blacksquare$

## 13.4-8

令 $D\subset\mathbb{C}$ 是由 Jordan 闭曲线 $\gamma_{1}$ 和 $\gamma_{2}$ 围成的区域, 其中 $\gamma_{1}$ 包含于 $\gamma_{2}$ 的内区域, $f$ 是闭区域 $\overline{D}$ 上的全纯函数. 证明:

$$
f\left(z\right)=f_{1}\left(z\right)+f_{2}\left(z\right),\quad\forall{}z\in{}D,
$$

其中 $f_{1}$ 在 $\gamma_{1}$ 的外区域上全纯而 $f_{2}$ 在 $\gamma_{2}$ 的内区域上全纯.

### 解答 13.4-8

对 $z\in{}D$ (位于 $\gamma_{1}$ 与 $\gamma_{2}$ 之间), 由**定理 8.3.1 (Cauchy 积分公式)** 对环形区域 ($\gamma_{1},\gamma_{2}$ 均取逆时针):

$$
f\left(z\right)=\frac{1}{2\pi{}i}\int_{\gamma_{2}}\frac{f\left(\zeta\right)}{\zeta-z}\,d\zeta-\frac{1}{2\pi{}i}\int_{\gamma_{1}}\frac{f\left(\zeta\right)}{\zeta-z}\,d\zeta.
$$

定义

$$
f_{2}\left(z\right):=\frac{1}{2\pi{}i}\int_{\gamma_{2}}\frac{f\left(\zeta\right)}{\zeta-z}\,d\zeta,\quad
f_{1}\left(z\right):=-\frac{1}{2\pi{}i}\int_{\gamma_{1}}\frac{f\left(\zeta\right)}{\zeta-z}\,d\zeta.
$$

对 $\gamma_{2}$ 的内区域中的点 $z$, 被积函数 $\frac{f\left(\zeta\right)}{\zeta-z}$ 关于 $z$ 在 $\gamma_{2}$ 内全纯 (参数积分), 故 $f_{2}$ 在 $\gamma_{2}$ 的内区域上全纯; 同理 $f_{1}$ 在 $\gamma_{1}$ 的外区域上全纯. 而 $z\in{}D$ 既在 $\gamma_{2}$ 的内区域又在 $\gamma_{1}$ 的外区域, 故 $f\left(z\right)=f_{1}\left(z\right)+f_{2}\left(z\right)$, $\forall{}z\in{}D$.

$\blacksquare$

## 13.4-18

令 $f$ 是区域 $D$ 上的全纯函数, $\gamma$ 是 $D$ 上的 Jordan 闭曲线且 $\gamma$ 的内区域全都包含在 $D$ 中. 证明: 对于 $\gamma$ 内区域中的任意一点 $z$, 都存在 $\gamma$ 上的一点 $w$ 使得

$$
\left|\frac{f\left(z\right)-f\left(w\right)}{z-w}\right|\ge\left|f'\left(z\right)\right|.
$$

### 解答 13.4-18

记 $G$ 为 $\gamma$ 的内区域, 固定 $z\in{}G$. 定义

$$
g\left(w\right)=\frac{f\left(w\right)-f\left(z\right)}{w-z},\quad{}w\in{}G\setminus\left\{z\right\}.
$$

因 $f$ 在 $G$ 上全纯, $z$ 是 $g$ 的可去奇点, 且 $g\left(z\right)=f'\left(z\right)$; 故 $g$ 在 $\overline{G}$ 上全纯 (连续延拓到 $\partial{}G=\gamma$).

由**定理 10.1.1 (最大模原理)**, $\left|g\right|$ 在紧闭区域 $\overline{G}$ 上的最大值在边界 $\gamma$ 上取到, 特别地

$$
\left|g\left(z\right)\right|=\left|f'\left(z\right)\right|\le\max_{w\in\gamma}\left|g\left(w\right)\right|=\max_{w\in\gamma}\left|\frac{f\left(w\right)-f\left(z\right)}{w-z}\right|.
$$

因此存在 $w\in\gamma$ 使得

$$
\left|\frac{f\left(w\right)-f\left(z\right)}{w-z}\right|\ge\left|f'\left(z\right)\right|,
$$

即 $\left|\frac{f\left(z\right)-f\left(w\right)}{z-w}\right|\ge\left|f'\left(z\right)\right|$.

$\blacksquare$

## 13.4-1

令 $f$ 是区域 $\mathbb{C}\setminus\left\{0\right\}$ 上的全纯函数而且 $\left|f\left(z\right)\right|\le\frac{\left|z\right|+1}{\left|z\right|}$, $\forall{}z\in\mathbb{C}\setminus\left\{0\right\}$. 证明: $f$ 是常值函数.

### 解答 13.4-1

由 $\left|f\left(z\right)\right|\le1+\frac{1}{\left|z\right|}$, 当 $z\to0$ 时 $\left|zf\left(z\right)\right|\le\left|z\right|+1\to1$, 故 $zf\left(z\right)$ 在 $0$ 的去心邻域有界. 由**定理 13.2.4 (Riemann 可去奇点定理)**, $0$ 是 $zf\left(z\right)$ 的可去奇点, 从而 $f$ 在 $0$ 处至多有一阶极点; 又 $\left|f\left(z\right)\right|\le1+\frac{1}{\left|z\right|}$ 在 $0$ 附近给出 $\left|f\left(z\right)\right|\le\frac{C}{\left|z\right|}$, 结合 $0$ 是 $f$ 的孤立奇点, $f$ 在 $0$ 处为可去奇点, 延拓为整函数.

于是 $f$ 是整函数且 $\left|f\left(z\right)\right|\le1+\frac{1}{\left|z\right|}\le2$ ($\left|z\right|\ge1$), 即 $f$ 有界. 由 Liouville 定理, $f$ 是常值函数.

$\blacksquare$

## 13.4-2

寻找下述函数的有限孤立奇点并判断它们的类型: (i) $\frac{1-\cos{}z}{\sin^{2}z}$; (ii) $e^{\cot\frac{\pi}{z}}$; (iii) $\frac{z+1}{\sin^{2}\left(\pi{}z\right)}$; (iv) $\frac{z}{1-\cos{}z}$.

### 解答 13.4-2

(i) $\sin{}z$ 的零点为 $z=k\pi$ ($k\in\mathbb{Z}$). 在 $z=2m\pi$ 处 $1-\cos{}z$ 与 $\sin^{2}z$ 都是二阶零点, 比值有限, 故为可去奇点 (值 $\lim=\frac12$); 在 $z=\left(2m+1\right)\pi$ 处 $1-\cos{}z\ne0$ 而 $\sin^{2}z$ 有二阶零点, 故为二阶极点. 即 $z=2m\pi$ 可去, $z=\left(2m+1\right)\pi$ 为二阶极点.

(ii) $\cot\frac{\pi}{z}$ 的极点为 $\frac{\pi}{z}=k\pi$, 即 $z=\frac{1}{k}$, $k\in\mathbb{Z}\setminus\left\{0\right\}$. 在 $z=\frac1k$ 处 $\cot\frac{\pi}{z}$ 有一阶极点, 故 $e^{\cot\frac{\pi}{z}}$ 在该点有本性奇点 (型如 $e^{1/\left(z-a\right)}$). $z=0$ 是这些奇点的聚点而非孤立奇点. 故有限孤立奇点为 $z=\frac1k$ ($k\ne0$), 均为本性奇点.

(iii) $\sin^{2}\left(\pi{}z\right)$ 在 $z=n$ ($n\in\mathbb{Z}$) 处有二阶零点. 当 $n\ne-1$ 时 $z+1\ne0$, 故 $z=n$ 为二阶极点; 当 $n=-1$ 时 $z+1$ 有一阶零点, 与二阶零点相抵, $z=-1$ 为一阶极点.

(iv) $1-\cos{}z$ 的零点为 $z=2m\pi$ (二阶). $z=0$ 处分子 $z$ 有一阶零点, 故 $z=0$ 为一阶极点; 当 $m\ne0$ 时 $z=2m\pi\ne0$, 分子非零, 故为二阶极点.

$\blacksquare$

## 13.4-3

令 $f$ 是 $\mathbb{C}\setminus\left\{0\right\}$ 上的全纯函数, 请问下述不等式是否可能成立: $\left|f\left(z\right)\right|>e^{\frac{1}{\left|z\right|}}$, $\forall{}z\in\mathbb{C}\setminus\left\{0\right\}$? 请说明你的理由.

### 解答 13.4-3

不可能. 若 $\left|f\left(z\right)\right|>e^{1/\left|z\right|}$ 于一切 $z\ne0$, 则 $z\to0$ 时 $\left|f\left(z\right)\right|\to+\infty$, 故 $0$ 是 $f$ 的极点, 设其为 $m$-阶极点. 由**定义 13.2.2 (孤立奇点分类)**, 在 $0$ 附近 $\left|f\left(z\right)\right|\sim\frac{C}{\left|z\right|^{m}}$. 但 $e^{1/\left|z\right|}$ 的增长速度快于任何幂 $\frac{1}{\left|z\right|^{m}}$ (因 $\frac{e^{1/\left|z\right|}}{1/\left|z\right|^{m}}\to+\infty$), 故对充分小的 $\left|z\right|$ 有 $\left|f\left(z\right)\right|\le\frac{2C}{\left|z\right|^{m}}<{}e^{1/\left|z\right|}$, 矛盾于 $\left|f\left(z\right)\right|>e^{1/\left|z\right|}$. 故不等式不可能成立.

$\blacksquare$

## 13.4-4

说明下述函数在 $\infty$ 处是否有孤立奇点并判断它的类型: (i) $e^{\sin\frac{1}{z}}$; (ii) $\frac{1}{1+z^{6}}$; (iii) $z^{7}$; (iv) $\frac{\cos{}z}{1+z^{2}}$.

### 解答 13.4-4

(i) $z\to\infty$ 时 $\frac1z\to0$, $\sin\frac1z\to0$, $e^{\sin\frac1z}\to1$. 故由**定理 13.2.5**, $\infty$ 是 $e^{\sin\frac1z}$ 的可去奇点 (极限存在有限).

(ii) $\frac{1}{1+z^{6}}$: $z\to\infty$ 时 $\to0$. 令 $w=\frac1z$, $\frac{1}{1+z^{6}}=\frac{w^{6}}{w^{6}+1}$ 在 $w=0$ 处有六阶零点, 故 $\infty$ 是 $\frac{1}{1+z^{6}}$ 的可去奇点 (值为 $0$, 六阶零点).

(iii) $z^{7}$: $z\to\infty$ 时 $z^{7}\to\infty$, Laurent 主部为 $z^{7}$, 故由**定义 13.2.2 (孤立奇点分类)**, $\infty$ 是 $z^{7}$ 的七阶极点.

(iv) $\frac{\cos{}z}{1+z^{2}}$: $z\to\infty$ 时 $\cos{}z$ 振荡不收敛, $\frac{1}{1+z^{2}}\to0$, 故 $\lim_{z\to\infty}\frac{\cos{}z}{1+z^{2}}$ 不存在且无有限/无穷极限, $\infty$ 是本性奇点.

$\blacksquare$

## 13.4-10

令 $\Omega=G\setminus\left\{a,b\right\}$, 其中 $G$ 是有界单连通区域, $a,b\in{}G$ 且 $a\ne{}b$. 请问 $\Omega$ 到自身的全纯自同胚有多少?

### 解答 13.4-10

设 $\varphi\in\operatorname{Aut}\left(\Omega\right)$. 因 $G$ 有界, $\varphi$ 在 $\Omega$ 上有界, 由**定理 13.2.4 (Riemann 可去奇点定理)**, $\varphi$ 在 $a,b$ 处均为可去奇点, 延拓为 $G$ 上的全纯函数. 又 $\varphi$ 是 $\Omega$ 到自身的双全纯映射, 延拓后 $\varphi$ 把 $G$ 映到 $G$ 且把点集 $\left\{a,b\right\}$ 映到自身, 故 $\varphi\in\operatorname{Aut}\left(G\right)$ 且 $\varphi\left(\left\{a,b\right\}\right)=\left\{a,b\right\}$.

$G$ 有界单连通且非 $\mathbb{C}$, 由 Riemann 映射定理 $G\cong\mathbb{D}$, 故 $\operatorname{Aut}\left(G\right)\cong\operatorname{Aut}\left(\mathbb{D}\right)$. 设 $p,q$ 为 $a,b$ 在 $\mathbb{D}$ 下的像. $\operatorname{Aut}\left(\mathbb{D}\right)$ 中把 $\left\{p,q\right\}$ 映到自身的元素只可能: 逐点固定 $p,q$, 或交换 $p,q$. 固定两个不同内点的 $\operatorname{Aut}\left(\mathbb{D}\right)$ 自同构只有恒等; 而交换 $p,q$ 的对合 (把 $p\mapsto{}q$, $q\mapsto{}p$) 恰存在一个. 故 $\Omega$ 到自身的全纯自同胚恰好有 $2$ 个.

$\blacksquare$

## 13.4-12

令 $a\in\mathbb{C}$ 是函数 $f$ 的本性奇点. 证明: $\lim_{\varepsilon\to0}\varepsilon^{n}\max\left\{\left|f\left(z\right)\right|:\,\left|z-a\right|=\varepsilon\right\}=+\infty$, $\forall{}n\in\mathbb{N}$.

### 解答 13.4-12

记 $M\left(\varepsilon\right):=\max_{\left|z-a\right|=\varepsilon}\left|f\left(z\right)\right|$. 反设存在 $n\in\mathbb{N}$ 使得 $\varepsilon^{n}M\left(\varepsilon\right)$ 有上界, 即存在 $C>0$ 使 $\varepsilon^{n}M\left(\varepsilon\right)\le{}C$, 则

$$
\left|f\left(z\right)\right|\le\frac{C}{\left|z-a\right|^{n}},\quad0<\left|z-a\right|\;\text{充分小}.
$$

于是 $\left(z-a\right)^{n}f\left(z\right)$ 在 $a$ 的去心邻域有界, 由**定理 13.2.4 (Riemann 可去奇点定理)**, $0$ 是 $\left(z-a\right)^{n}f$ 的可去奇点, 故 $f$ 在 $a$ 处至多是 $n$-阶极点. 但 $a$ 是 $f$ 的本性奇点, 矛盾. 故对每个 $n\in\mathbb{N}$, $\varepsilon^{n}M\left(\varepsilon\right)$ 无上界, 结合 $\varepsilon^{n}M\left(\varepsilon\right)$ 随 $\varepsilon$ 的单调行为, $\lim_{\varepsilon\to0}\varepsilon^{n}M\left(\varepsilon\right)=+\infty$.

$\blacksquare$

## 13.4-17

称集合 $\mathcal{E}\subset\mathbb{C}$ 是 Hausdorff 长度零的, 如果对任意 $\varepsilon>0$ 都存在它的由可数多个开圆盘组成的开覆盖, 且这些圆盘半径之和不超过 $\varepsilon$. 令 $G\subset\mathbb{C}$ 是区域, $\mathcal{E}\subset{}G$ 是 Hausdorff 长度零的紧子集, $f$ 是开集 $G\setminus\mathcal{E}$ 上的全纯函数. 假设存在 $M>0$ 使得 $\left|f\left(z\right)\right|\le{}M$, $\forall{}z\in{}G\setminus\mathcal{E}$. 证明: 存在 $G$ 上的全纯函数 $g$ 使得 $g\left(z\right)=f\left(z\right)$, $\forall{}z\in{}G\setminus\mathcal{E}$.

### 解答 13.4-17

Hausdorff 长度零的紧集 $\mathcal{E}$ 有二维 Lebesgue 测度为零. 任取 $z_{0}\in\mathcal{E}$, 取 $r>0$ 使 $\overline{B\left(z_{0},r\right)}\subset{}G$. 因 $\mathcal{E}$ 面积为零, 可取圆周 $\left|w-z_{0}\right|=r$ 与 $\mathcal{E}$ 不相交 (否则用半径总长可任意小的开圆盘覆盖 $\mathcal{E}$, 面积亦任意小). 对 $z\in{}B\left(z_{0},r\right)\setminus\mathcal{E}$, 由**定理 8.3.1 (Cauchy 积分公式)**

$$
f\left(z\right)=\frac{1}{2\pi{}i}\oint_{\left|w-z_{0}\right|=r}\frac{f\left(w\right)}{w-z}\,dw.
$$

右端对每个 $z\in{}B\left(z_{0},r\right)$ 定义了一个全纯函数 (被积函数 $w\mapsto\frac{f\left(w\right)}{w-z}$ 在圆周上连续, $\left|f\right|\le{}M$), 记为 $g_{0}$. 当 $z\in{}B\left(z_{0},r\right)\setminus\mathcal{E}$ 时 $g_{0}\left(z\right)=f\left(z\right)$, 故 $g_{0}$ 是 $f$ 在 $z_{0}$ 邻域的解析延拓, 特别 $f$ 在 $z_{0}$ 处可去.

对每个 $z_{0}\in\mathcal{E}$ 如此延拓, 与 $G\setminus\mathcal{E}$ 上原有的 $f$ 一起, 由解析延拓的唯一性拼成 $G$ 上的全纯函数 $g$, 且 $g=f$ 于 $G\setminus\mathcal{E}$.

$\blacksquare$
