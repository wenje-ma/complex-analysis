# week11

## 18.4-1

证明: 任意矩形到另一个矩形的共形等价映射, 如果它将一个矩形的所有顶点映成另外一个矩形的顶点, 那么它是线性的.

## 18.4-5

若 $f$ 为整函数, $f\left(\mathbb{R}\right)\subset\mathbb{R}$ 且 $f\left(i\mathbb{R}\right)\subset{}i\mathbb{R}$, 证明: $f\left(-z\right)=-f\left(z\right)$, $\forall{}z\in\mathbb{C}$.

## 18.4-7

令 $f\left(z\right)$ 为圆环 $A\left(0;1;2\right):=\left\{1<\left|z\right|<2\right\}$ 上的全纯函数, $\gamma$ 是圆周 $\left|z\right|=2$ 上的一段圆弧, $f\left(z\right)$ 在 $A\left(0;1;2\right)\cup\gamma$ 上连续, 且 $f$ 在 $\gamma$ 上恒取零值. 证明: $f\left(z\right)\equiv0$.

## 19.3-1

令 $\mathcal{E}_{0}\left(z\right)=1-z$, $\mathcal{E}_{k}\left(z\right)=\left(1-z\right)e^{z+\frac{z^{2}}{2}+\cdots+\frac{z^{k}}{k}}$, $k\ge1$. 证明: 存在常数 $c,c',c''>0$ 使得 (i) 若 $\left|z\right|\le\frac12$, 则 $\left|1-\mathcal{E}_{k}\left(z\right)\right|\le{}c\left|z\right|^{k+1}$, $k\ge0$; (ii) 若 $\left|z\right|\le\frac12$, 则 $\left|\mathcal{E}_{k}\right|\ge{}e^{-c'\left|z\right|^{k+1}}$, $k\ge0$; (iii) 若 $\left|z\right|\ge\frac12$, 则 $\left|\mathcal{E}_{k}\right|\ge\left|1-z\right|e^{-c'\left|z\right|^{k}}$, $k\ge0$.

## 19.3-2

对于任意使得 $\lim_{n\to\infty}a_{n}=\infty$ 的非零序列 $\left\{a_{n}\right\}\subset\mathbb{C}$, 令 $f\left(z\right)$ 等于无穷乘积 $\prod_{n=1}^{+\infty}\mathcal{E}_{n}\left(\frac{z}{a_{n}}\right)$, 其中 $\mathcal{E}_{n}$ 如解答 19.3-1. 证明: $f$ 是一个整函数, 它的零点有且只有 $a_{n}$, $n\in\mathbb{N}$, 而且它在 $a_{n}$ 处零点的阶数等于序列中 $a_{n}$ 出现的次数.

## 19.3-3

证明: 任意整函数 $f$ 都可分解成无穷乘积的形式 $f\left(z\right)=z^{m}e^{g\left(z\right)}\prod_{n=1}^{+\infty}\mathcal{E}_{n}\left(\frac{z}{a_{n}}\right)$, 其中 $\mathcal{E}_{n}$ 如解答 19.3-1, $m$ 为 $f$ 在 $z=0$ 处零点的阶数, $g$ 为某整函数, $a_{n}$ 是 $f$ 的零点.

## 19.3-8

令 $F\left(z\right)=\frac{1}{\Gamma\left(1-z\right)}\frac{d}{dz}\log\frac{\Gamma\left(\frac{1-z}{2}\right)}{\Gamma\left(1-\frac{z}{2}\right)}$, 其中 $\log$ 是对数函数的主值分支. 证明: (i) $F\left(1\right)=1$; (ii) $F\left(z+1\right)=zF\left(z\right)+\frac{1}{\Gamma\left(1-z\right)}$; (iii) $F\left(n\right)=\left(n-1\right)!$, $\forall{}n\in\mathbb{N}\setminus\left\{0\right\}$; (iv) $F$ 是整函数.

## 19.3-10

证明: $e^{\int_{0}^{1}\log\left(\Gamma\left(z+t\right)\right)dt}=\sqrt{2\pi}\left(\frac{z}{e}\right)^{z}$, $\forall{}z\in\mathbb{C}\setminus\left(-\infty,0\right]$.

## 19.3-11

证明: (i) $\Gamma\left(z\right)\Gamma\left(z+\frac1m\right)\cdots\Gamma\left(z+\frac{m-1}{m}\right)=\left(2\pi\right)^{\frac{m-1}{2}}m^{\frac12-mz}\Gamma\left(mz\right)$, $\forall{}m\in\mathbb{N}\setminus\left\{0\right\}$; (ii) $\lim_{m\to\infty}\left(\left(2\pi\right)^{\frac{m-1}{2}}m^{\frac12-mz}\Gamma\left(mz\right)\right)^{\frac1m}=\sqrt{2\pi}\left(\frac{z}{e}\right)^{z}$, 其中幂函数取主值分支.

## 20.3-2

令序列 $a_{n}\in\mathbb{C}$, $n\in\mathbb{N}$, 满足估计 $\left|a_{n}\right|\le{}Cn^{k}$, 证明: 级数 $\sum_{n=1}^{+\infty}a_{n}n^{-z}$ 在半平面 $\left\{\operatorname{Re}z>k+1\right\}$ 上是全纯的.
