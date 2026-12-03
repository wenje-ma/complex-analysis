# week11

## 18.4-1

证明: 任意矩形到另一个矩形的共形等价映射, 如果它将一个矩形的所有顶点映成另外一个矩形的顶点, 那么它是线性的.

## 18.4-5

若 $f$ 为整函数, $f(\mathbb{R})\subset\mathbb{R}$ 且 $f(i\mathbb{R})\subset{}i\mathbb{R}$, 证明: $f(-z)=-f(z)$, $\forall{}z\in\mathbb{C}$.

## 18.4-7

令 $f(z)$ 为圆环 $A(0;1;2):=\{1<\lvert{}z\rvert<2\}$ 上的全纯函数, $\gamma$ 是圆周 $\lvert{}z\rvert=2$ 上的一段圆弧, $f(z)$ 在 $A(0;1;2)\cup\gamma$ 上连续, 且 $f$ 在 $\gamma$ 上恒取零值. 证明: $f(z)\equiv0$.

## 19.3-1

令 $\mathcal{E}_{0}(z)=1-z$, $\mathcal{E}_{k}(z)=(1-z)e^{z+\frac{z^{2}}{2}+\cdots+\frac{z^{k}}{k}}$, $k\ge1$. 证明: 存在常数 $c,c',c''>0$ 使得 (i) 若 $\lvert{}z\rvert\le\frac12$, 则 $\lvert1-\mathcal{E}_{k}(z)\rvert\le{}c\lvert{}z\rvert^{k+1}$, $k\ge0$; (ii) 若 $\lvert{}z\rvert\le\frac12$, 则 $\lvert\mathcal{E}_{k}\rvert\ge{}e^{-c'\lvert{}z\rvert^{k+1}}$, $k\ge0$; (iii) 若 $\lvert{}z\rvert\ge\frac12$, 则 $\lvert\mathcal{E}_{k}\rvert\ge\lvert1-z\rvert{}e^{-c'\lvert{}z\rvert^{k}}$, $k\ge0$.

## 19.3-2

对于任意使得 $\lim_{n\to\infty}a_{n}=\infty$ 的非零序列 $\{a_{n}\}\subset\mathbb{C}$, 令 $f(z)$ 等于无穷乘积 $\prod_{n=1}^{+\infty}\mathcal{E}_{n}(\frac{z}{a_{n}})$, 其中 $\mathcal{E}_{n}$ 如解答 19.3-1. 证明: $f$ 是一个整函数, 它的零点有且只有 $a_{n}$, $n\in\mathbb{N}$, 而且它在 $a_{n}$ 处零点的阶数等于序列中 $a_{n}$ 出现的次数.

## 19.3-3

证明: 任意整函数 $f$ 都可分解成无穷乘积的形式 $f(z)=z^{m}e^{g(z)}\prod_{n=1}^{+\infty}\mathcal{E}_{n}(\frac{z}{a_{n}})$, 其中 $\mathcal{E}_{n}$ 如解答 19.3-1, $m$ 为 $f$ 在 $z=0$ 处零点的阶数, $g$ 为某整函数, $a_{n}$ 是 $f$ 的零点.

## 19.3-8

令 $F(z)=\frac{1}{\Gamma(1-z)}\frac{d}{dz}\log\frac{\Gamma(\frac{1-z}{2})}{\Gamma(1-\frac{z}{2})}$, 其中 $\log$ 是对数函数的主值分支. 证明: (i) $F(1)=1$; (ii) $F(z+1)=zF(z)+\frac{1}{\Gamma(1-z)}$; (iii) $F(n)=(n-1)!$, $\forall{}n\in\mathbb{N}\setminus\{0\}$; (iv) $F$ 是整函数.

## 19.3-10

证明: $e^{\int_{0}^{1}\log(\Gamma(z+t))dt}=\sqrt{2\pi}(\frac{z}{e})^{z}$, $\forall{}z\in\mathbb{C}\setminus\left(-\infty,0\right]$.

## 19.3-11

证明: (i) $\Gamma(z)\Gamma(z+\frac1m)\cdots\Gamma(z+\frac{m-1}{m})=(2\pi)^{\frac{m-1}{2}}m^{\frac12-mz}\Gamma(mz)$, $\forall{}m\in\mathbb{N}\setminus\{0\}$; (ii) $\lim_{m\to\infty}((2\pi)^{\frac{m-1}{2}}m^{\frac12-mz}\Gamma(mz))^{\frac1m}=\sqrt{2\pi}(\frac{z}{e})^{z}$, 其中幂函数取主值分支.

## 20.3-2

令序列 $a_{n}\in\mathbb{C}$, $n\in\mathbb{N}$, 满足估计 $\lvert{}a_{n}\rvert\le{}Cn^{k}$, 证明: 级数 $\sum_{n=1}^{+\infty}a_{n}n^{-z}$ 在半平面 $\{\operatorname{Re}z>k+1\}$ 上是全纯的.
