# week10

## 16.3-1

证明: (i) 在极坐标 $\left(r,\theta\right)$ 表示下, $\Delta{}u=\frac{\partial^{2}u}{\partial{}r^{2}}+\frac1r\frac{\partial{}u}{\partial{}r}+\frac{1}{r^{2}}\frac{\partial^{2}u}{\partial\theta^{2}}$; (ii) 直接利用**定义 16.1.1 (调和函数)** 和 (i) 中的等式验证**命题 16.1.6 (均值性质)**.

## 16.3-2

令 $u=\frac{1}{2\pi}\log\left|z\right|$, $z\in{}A\left(0;0;1\right):=\left\{0<\left|z\right|<1\right\}$. 证明: (i) $u$ 是圆环 $A\left(0;0;1\right)$ 上的调和函数; (ii) 不存在 $A\left(0;0;1\right)$ 上的全纯函数 $f$ 使得 $\operatorname{Re}f=u$; (iii) 令 $f$ 是开圆盘 $\mathbb{D}$ 上具有紧支撑的光滑 (实) 函数, 则 $\int_{\mathbb{D}}u\left(z\right)\Delta{}f\left(z\right)\,dx\,dy=f\left(0\right)$.

## 16.3-7

令 $\mathbb{H}:=\left\{\operatorname{Im}z>0\right\}$, 在 $\partial\mathbb{H}$ 上给定一个连续函数 $f$ 且 $\lim_{z\to\infty,z\in\partial\mathbb{H}}f\left(z\right)$ 存在且有限. 试求 $\mathbb{H}$ 上的 Dirichlet 问题的解 $u$ 使得 $u|_{\partial\mathbb{H}}=f$.

## 16.3-8

令 $u$ 是区域 $D\subset\mathbb{C}$ 上的调和函数. 证明: $\forall\left(x_{0},y_{0}\right)\in{}D$, 都存在 $\left(x_{0},y_{0}\right)$ 的一个邻域 $B_{0}\subset{}D$ 使得 $u$ 在 $B_{0}$ 上可以表示成 Taylor 级数的形式, 即 $u\left(x,y\right)=\sum_{n\in\mathbb{N}}\sum_{m+k=n}\frac{1}{m!k!}\partial_{x}^{m}\partial_{y}^{k}u\left(x_{0},y_{0}\right)\left(x-x_{0}\right)^{m}\left(y-y_{0}\right)^{k}$, $\forall\left(x,y\right)\in{}B_{0}$.

## 16.3-10

(i) 验证 $u\left(x+iy\right)=\frac{1}{\pi}\arctan\frac{y}{x}$ 是上半平面 $\mathbb{H}:=\left\{\left(x,y\right):y>0\right\}$ 上的调和函数且可以连续延拓到除原点外的实轴上, 在正实轴上恒等于 $0$, 在负实轴上恒等于 $1$; (ii) 考虑 Möbius 变换 $\phi\left(z\right):\mathbb{H}\to\mathbb{D}$, $z\mapsto\frac{i-z}{i+z}$, 验证 $\widetilde{u}:=u\circ\phi^{-1}$ 是 $\mathbb{D}$ 上的调和函数而且可连续延拓到除 $\pm1$ 外的边界 $\partial\mathbb{D}$ 上, 在半圆弧 $\left\{e^{i\theta}:0<\theta<\pi\right\}$ 上等于 $0$, 在半圆弧 $\left\{e^{i\theta}:-\pi<\theta<0\right\}$ 上等于 $1$; (iii) 验证 $\widetilde{u}$ 是它的限定在边界上的函数的 Poisson 积分; (iv) 验证对于任意 $a\in\left(0,1\right)$, 都存在序列 $z_{n}\in\mathbb{D}$, $z_{n}\to1$ (或 $-1$) 使得 $\widetilde{u}\left(z_{n}\right)\to{}a$.

## 17.4-1

证明: 级数 $1+\sum_{n=1}^{+\infty}\left(iz\right)^{n}$ 与级数 $\frac{1}{1-z}+\sum_{n=1}^{+\infty}\frac{\left(1-i\right)^{n}\left(-z\right)^{n}}{\left(1-z\right)^{1+n}}$ 互为直接全纯延拓.

## 17.4-3

令 $\gamma:\left[0,1\right]\to\mathbb{C}$ 为道路, 若典范元 $\left(f_{0},U_{0}\right)$ 沿道路 $\gamma$ 全纯延拓成典范元 $\left(f_{1},U_{1}\right)$, 证明: 典范元 $\left(\partial_{z}f_{0},U_{0}\right)$ 也可以沿 $\gamma$ 延拓成典范元 $\left(\partial_{z}f_{1},U_{1}\right)$.

## 17.4-4

令 $\gamma:\left[0,1\right]\to\mathbb{C}$ 是闭道路, $\gamma\left(0\right)=\gamma\left(1\right)=a$, $F_{k}:=\left(f_{k},U_{k}\right)$, $k=0,1$, 都是以 $a$ 为圆心的典范元且 $F_{1}$ 可以由 $F_{0}$ 沿 $\gamma$ 全纯延拓得到. 假设存在一个开集 $\Omega$ 上的全纯函数 $g$ 满足 $f_{0}\left(z\right)=g\left(z\right)$, $\forall{}z\in{}U_{0}\cap\Omega$ 且 $\gamma\subset\Omega$. 如果 $\forall{}z\in{}U_{0}\cap{}U_{1}$, 都有等式 $f_{1}\left(z\right)=\partial_{z}f_{0}\left(z\right)$, 试给出 $f_{0}$ 的所有可能形式.

## 17.4-5

令 $U_{0}=B\left(1,1\right):=\left\{\left|z-1\right|<1\right\}$, $f_{0}$ 为对数函数 $\operatorname{Log}z$ 在 $U_{0}$ 上的一个全纯分支. 对任意 $n\in\mathbb{Z}\setminus\left\{0\right\}$, 令 $\gamma_{n}\left(t\right)=e^{2\pi{}int}$, $t\in\left[0,1\right]$. 给出元 $\left(f_{0},U_{0}\right)$ 沿道路 $\gamma_{n}$ 的延拓族 $\left(f_{t},U_{t}\right)$, 并说明 $f_{1}=f_{0}+2n\pi{}i$.

## 17.4-8

令级数 $\sum_{n=0}^{+\infty}c_{n}z^{n}$ 的收敛半径为 $R=1$, $c_{n}\ge0$, $n=1,2,\cdots$, 而 $f\left(z\right)$ 是它的和函数. 证明: (i) $\alpha_{k}=\frac{f^{\left(k\right)}\left(\frac12\right)}{k!}\ge0$ ($k=0,1,2,\cdots$); (ii) 令 $\beta_{k}=\frac{f^{\left(k\right)}\left(\frac{e^{i\theta}}{2}\right)}{k!}$, 则有 $\left|\beta_{k}\right|\le\alpha_{k}$; (iii) $z=1$ 是和函数 $f$ 的一个奇点.
