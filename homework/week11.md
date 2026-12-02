# week11

## 18.4-1

证明: 任意矩形到另一个矩形的共形等价映射, 如果它将一个矩形的所有顶点映成另外一个矩形的顶点, 那么它是线性的.

## 18.4-5

若 $f$ 为整函数, $f(\bb{R})\subset\bb{R}$ 且 $f(i\bb{R})\subset{}i\bb{R}$, 证明: $f(-z)=-f(z)$, $\forall{}z\in\bb{C}$.

## 18.4-7

令 $f(z)$ 为圆环 $A(0;1;2):=\{1<\lv{}z\rv<2\}$ 上的全纯函数, $\gamma$ 是圆周 $\lv{}z\rv=2$ 上的一段圆弧, $f(z)$ 在 $A(0;1;2)\cup\gamma$ 上连续, 且 $f$ 在 $\gamma$ 上恒取零值. 证明: $f(z)\equiv0$.

## 19.3-1

令 $\cal{E}_{0}(z)=1-z$, $\cal{E}_{k}(z)=(1-z)e^{z+\fr{z^{2}}{2}+\cd+\fr{z^{k}}{k}}$, $k\ge1$. 证明: 存在常数 $c,c',c''>0$ 使得 (i) 若 $\lv{}z\rv\le\fr12$, 则 $\lv1-\cal{E}_{k}(z)\rv\le{}c\lv{}z\rv^{k+1}$, $k\ge0$; (ii) 若 $\lv{}z\rv\le\fr12$, 则 $\lv\cal{E}_{k}\rv\ge{}e^{-c'\lv{}z\rv^{k+1}}$, $k\ge0$; (iii) 若 $\lv{}z\rv\ge\fr12$, 则 $\lv\cal{E}_{k}\rv\ge\lv1-z\rv{}e^{-c'\lv{}z\rv^{k}}$, $k\ge0$.

## 19.3-2

对于任意使得 $\lim_{n\to\infty}a_{n}=\infty$ 的非零序列 $\{a_{n}\}\subset\bb{C}$, 令 $f(z)$ 等于无穷乘积 $\prod_{n=1}^{+\infty}\cal{E}_{n}(\fr{z}{a_{n}})$, 其中 $\cal{E}_{n}$ 如解答 19.3-1. 证明: $f$ 是一个整函数, 它的零点有且只有 $a_{n}$, $n\in\bb{N}$, 而且它在 $a_{n}$ 处零点的阶数等于序列中 $a_{n}$ 出现的次数.

## 19.3-3

证明: 任意整函数 $f$ 都可分解成无穷乘积的形式 $f(z)=z^{m}e^{g(z)}\prod_{n=1}^{+\infty}\cal{E}_{n}(\fr{z}{a_{n}})$, 其中 $\cal{E}_{n}$ 如解答 19.3-1, $m$ 为 $f$ 在 $z=0$ 处零点的阶数, $g$ 为某整函数, $a_{n}$ 是 $f$ 的零点.

## 19.3-8

令 $F(z)=\fr{1}{\Gamma(1-z)}\fr{d}{dz}\log\fr{\Gamma(\fr{1-z}{2})}{\Gamma(1-\fr{z}{2})}$, 其中 $\log$ 是对数函数的主值分支. 证明: (i) $F(1)=1$; (ii) $F(z+1)=zF(z)+\fr{1}{\Gamma(1-z)}$; (iii) $F(n)=(n-1)!$, $\forall{}n\in\bb{N}\setminus\{0\}$; (iv) $F$ 是整函数.

## 19.3-10

证明: $e^{\int_{0}^{1}\log(\Gamma(z+t))dt}=\sqrt{2\pi}(\fr{z}{e})^{z}$, $\forall{}z\in\bb{C}\setminus\left(-\infty,0\right]$.

## 19.3-11

证明: (i) $\Gamma(z)\Gamma(z+\fr1m)\cd\Gamma(z+\fr{m-1}{m})=(2\pi)^{\fr{m-1}{2}}m^{\fr12-mz}\Gamma(mz)$, $\forall{}m\in\bb{N}\setminus\{0\}$; (ii) $\lim_{m\to\infty}((2\pi)^{\fr{m-1}{2}}m^{\fr12-mz}\Gamma(mz))^{\fr1m}=\sqrt{2\pi}(\fr{z}{e})^{z}$, 其中幂函数取主值分支.

## 20.3-2

令序列 $a_{n}\in\bb{C}$, $n\in\bb{N}$, 满足估计 $\lv{}a_{n}\rv\le{}Cn^{k}$, 证明: 级数 $\sum_{n=1}^{+\infty}a_{n}n^{-z}$ 在半平面 $\{\op{Re}z>k+1\}$ 上是全纯的.
