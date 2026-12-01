# week2

## 3.4-1

令 $f$ 是复变函数且在 $z_{0}\in\mathbb{C}$ 处是 $\mathbb{R}$-可微的. 证明: 当 $z\to{}z_{0}$ 时, 点集

$$
\left\{\frac{f\left(z\right)-f\left(z_{0}\right)}{z-z_{0}}\right\}
$$

的极限点的集合组成了以 $\frac{\partial{}f}{\partial{}z}\left(z_{0}\right)$ 为圆心, 半径为 $\left|\frac{\partial{}f}{\partial\overline{z}}\left(z_{0}\right)\right|$ 的圆.

## 3.4-3

函数 $f$ 在 $z_{0}\in\mathbb{C}$ 处是 $\mathbb{C}$-可微的且 $f'\left(z_{0}\right)\ne0$. 假设 $f$ 在以 $z_{0}$ 为圆心, $r>0$ 为半径的圆盘 $B\left(z_{0},r\right)$ 上有定义, $l$ 为通过 $f\left(z_{0}\right)$ 点的任意一条直线. 证明: $B\left(z_{0},r\right)$ 的像 $f\left(B\left(z_{0},r\right)\right)$ 不可能全部落在 $l$ 的某一侧上.

## 3.4-5

考虑函数 $f=u+iv$. 证明: 在极坐标 $\left(r,\phi\right)$ 表示下, Cauchy-Riemann 方程的形式为

$$
\frac{\partial{}u}{\partial{}r}=\frac{1}{r}\frac{\partial{}v}{\partial\phi},\quad
\frac{\partial{}v}{\partial{}r}=-\frac{1}{r}\frac{\partial{}u}{\partial\phi};
$$

而且若 $f$ 在 $z_{0}=r_{0}e^{i\phi_{0}}\ne0$ 处可导, 则

$$
f'\left(z_{0}\right)=e^{-i\phi_{0}}\left(\frac{\partial{}u}{\partial{}r}\left(r_{0},\phi_{0}\right)+i\frac{\partial{}v}{\partial{}r}\left(r_{0},\phi_{0}\right)\right).
$$

## 3.4-7

令 $a,b,c\in\mathbb{C}$ 和函数 $f:\mathbb{C}\to\mathbb{C}$ 为 $f\left(z\right)=az^{2}+b\left|z\right|^{2}+c\overline{z}^{2}$. 证明: $f$ 在 $z\in\mathbb{C}$ 处可导当且仅当 $bz+2c\overline{z}=0$.

## 3.4-9

寻找 $\mathbb{C}$ 上全纯且 $\operatorname{Re}f\left(z\right)=e^{x}\left(x\cos{}y-y\sin{}y\right)$, $z=x+iy$ 的函数.

## 4.5-1

证明: 任意一个 Möbius 变换 $\lambda$ 在扩充复平面上至少有一个不动点, 即至少存在一个 $z_{0}\in\widehat{\mathbb{C}}$ 使得 $\lambda\left(z_{0}\right)=z_{0}$; 若它有三个不动点, 那么它只能是恒同映射.

## 4.5-3

描述半平面 $\left\{z\in\mathbb{C}:\operatorname{Re}z<1\right\}$ 在下述 Möbius 变换下的像:

(i) $z\mapsto\left(1+i\right)z+1$; (ii) $z\mapsto\frac{z}{z-2}$; (iii) $z\mapsto\frac{4z}{z+1}$.

## 4.5-5

令函数 $f:\mathbb{C}\to\mathbb{C}$ 定义为 $f\left(z\right)=z^{2}-2z+2$.

(i) 找出所有 $w\in\mathbb{C}$ 使得 $f'\left(w\right)=0$;

(ii) 证明函数 $f$ 在 (i) 中的 $w$ 点的任意邻域上都不可能是单叶的;

(iii) 证明函数 $f$ 在 (i) 中的 $w$ 点处不可能具有保角性.

## 4.5-14

考虑 Möbius 变换 $w\left(z\right)=\frac{az+b}{cz+d}$ 和矩阵 $M=\begin{bmatrix}a&b\\c&d\end{bmatrix}$. 证明: 向量 $\binom{z_{1}}{z_{2}}\in\mathbb{C}^{2}$ 是 $M$ 的特征向量当且仅当 $\zeta=\frac{z_{1}}{z_{2}}$ 是 $w$ 的不动点, 其中若 $z_{2}=0$, 则 $\zeta=\infty$.
