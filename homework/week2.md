# week2

## 3.4-1

令 $f$ 是复变函数且在 $z_{0}\in\bb{C}$ 处是 $\bb{R}$-可微的. 证明: 当 $z\to{}z_{0}$ 时, 点集

$$
\{\fr{f(z)-f(z_{0})}{z-z_{0}}\}
$$

的极限点的集合组成了以 $\fr{\pa{}f}{\pa{}z}(z_{0})$ 为圆心, 半径为 $\lv\fr{\pa{}f}{\pa\bar{z}}(z_{0})\rv$ 的圆.

## 3.4-3

函数 $f$ 在 $z_{0}\in\bb{C}$ 处是 $\bb{C}$-可微的且 $f'(z_{0})\ne0$. 假设 $f$ 在以 $z_{0}$ 为圆心, $r>0$ 为半径的圆盘 $B(z_{0},r)$ 上有定义, $l$ 为通过 $f(z_{0})$ 点的任意一条直线. 证明: $B(z_{0},r)$ 的像 $f(B(z_{0},r))$ 不可能全部落在 $l$ 的某一侧上.

## 3.4-5

考虑函数 $f=u+iv$. 证明: 在极坐标 $(r,\phi)$ 表示下, Cauchy-Riemann 方程的形式为

$$
\fr{\pa{}u}{\pa{}r}=\fr{1}{r}\fr{\pa{}v}{\pa\phi},\quad
\fr{\pa{}v}{\pa{}r}=-\fr{1}{r}\fr{\pa{}u}{\pa\phi};
$$

而且若 $f$ 在 $z_{0}=r_{0}e^{i\phi_{0}}\ne0$ 处可导, 则

$$
f'(z_{0})=e^{-i\phi_{0}}(\fr{\pa{}u}{\pa{}r}(r_{0},\phi_{0})+i\fr{\pa{}v}{\pa{}r}(r_{0},\phi_{0})).
$$

## 3.4-7

令 $a,b,c\in\bb{C}$ 和函数 $f:\bb{C}\to\bb{C}$ 为 $f(z)=az^{2}+b\lv{}z\rv^{2}+c\bar{z}^{2}$. 证明: $f$ 在 $z\in\bb{C}$ 处可导当且仅当 $bz+2c\bar{z}=0$.

## 3.4-9

寻找 $\bb{C}$ 上全纯且 $\op{Re}f(z)=e^{x}(x\cos{}y-y\sin{}y)$, $z=x+iy$ 的函数.

## 4.5-1

证明: 任意一个 Möbius 变换 $\lambda$ 在扩充复平面上至少有一个不动点, 即至少存在一个 $z_{0}\in\hat{\bb{C}}$ 使得 $\lambda(z_{0})=z_{0}$; 若它有三个不动点, 那么它只能是恒同映射.

## 4.5-3

描述半平面 $\{z\in\bb{C}:\op{Re}z<1\}$ 在下述 Möbius 变换下的像:

(i) $z\mapsto(1+i)z+1$; (ii) $z\mapsto\fr{z}{z-2}$; (iii) $z\mapsto\fr{4z}{z+1}$.

## 4.5-5

令函数 $f:\bb{C}\to\bb{C}$ 定义为 $f(z)=z^{2}-2z+2$.

(i) 找出所有 $w\in\bb{C}$ 使得 $f'(w)=0$;

(ii) 证明函数 $f$ 在 (i) 中的 $w$ 点的任意邻域上都不可能是单叶的;

(iii) 证明函数 $f$ 在 (i) 中的 $w$ 点处不可能具有保角性.

## 4.5-14

考虑 Möbius 变换 $w(z)=\fr{az+b}{cz+d}$ 和矩阵 $M=\begin{bmatrix}a&b\\c&d\end{bmatrix}$. 证明: 向量 $\binom{z_{1}}{z_{2}}\in\bb{C}^{2}$ 是 $M$ 的特征向量当且仅当 $\zeta=\fr{z_{1}}{z_{2}}$ 是 $w$ 的不动点, 其中若 $z_{2}=0$, 则 $\zeta=\infty$.
