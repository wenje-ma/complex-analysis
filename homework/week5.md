# week5

## 9.4-2

令 $f$ 是单位圆盘 $\mathbb{D}:=\left\{z\in\mathbb{C}:\left|z\right|<1\right\}$ 上的全纯函数而且 $\left|f'\left(z\right)\right|\le\frac{1}{1-\left|z\right|}$, $\forall{}z\in\mathbb{D}$. 证明: 函数 $f$ 在 $z=0$ 处的 Taylor 级数的系数 $c_{n}$ 都满足 $\left|c_{n}\right|<{}e$, $\forall{}n\in\mathbb{N}\setminus\left\{0\right\}$.

## 9.4-4

令 $D$ 为包含原点的区域, $f\left(x\right):=\begin{cases}e^{-1/x^{2}},&x\ne0\\0,&x=0\end{cases}$. 请问是否存在 $D$ 上的全纯函数使得它限定在实轴上与函数 $f$ 相等?

## 9.4-6

令 $f,g$ 是 $\mathbb{D}:=\left\{z\in\mathbb{C}:\left|z\right|<1\right\}$ 上的全纯函数且不取零值. 证明: 若 $\frac{f'\left(x_{n}\right)}{f\left(x_{n}\right)}=\frac{g'\left(x_{n}\right)}{g\left(x_{n}\right)}$, 其中 $x_{n}=\frac{1}{n}$, $n=2,3,\cdots$, 则 $f=cg$, $c\in\mathbb{C}$.

## 9.4-8

(Borel-Carathéodory 不等式) 令 $f$ 是闭圆盘 $\left\{z\in\mathbb{C}:\left|z\right|\le{}R\right\}$ 上的全纯函数, $\sum_{k=0}^{\infty}a_{k}z^{k}$ 为 $f$ 在 $0$ 处的 Taylor 级数. 证明:

$$
\left|a_{k}\right|R^{k}\le4\max_{0\le\theta\le2\pi}\operatorname{Re}f\left(Re^{i\theta}\right)+4\left|f\left(0\right)\right|,\quad\forall{}k\in\mathbb{N}.
$$

## 9.4-10

(l'Hôpital 法则) 令 $D\subset\mathbb{C}$ 是开集, $f,g$ 为 $D$ 上的全纯函数, $a\in{}D$ 为它们的共同孤立零点. 证明:

(i) 若 $f$ 和 $g$ 均在 $a$ 处有 $m$-阶零点, 则 $\lim_{z\to{}a}\frac{f\left(z\right)}{g\left(z\right)}=\lim_{z\to{}a}\frac{f^{\left(m\right)}\left(z\right)}{g^{\left(m\right)}\left(z\right)}$;

(ii) $\lim_{z\to{}a}\frac{f\left(z\right)}{g\left(z\right)}=\lim_{z\to{}a}\frac{f'\left(z\right)}{g'\left(z\right)}$ (包括极限为 $\infty$ 的情况).

## 9.4-13

令 $f$ 是区域 $D\subset\mathbb{C}$ 上的全纯函数. 假设对任意 $z\in{}D$ 都存在 $m,n\in\mathbb{N}\setminus\left\{0\right\}$ 使得 $\left(f\left(z\right)\right)^{m}=\left(f\left(z\right)\right)^{n}$. 证明: $f$ 在 $D$ 上是常值的.

## 9.4-15

是否存在 $\mathbb{C}$ 上的全纯函数 $f\left(z\right)$ 满足 $\left|f\left(z\right)\right|>\left|z\right|$, $\forall{}z\in\mathbb{C}$?

## 9.4-17

令 $f:\mathbb{C}\to\mathbb{D}=\left\{\left|z\right|<1\right\}$ 是 $\mathbb{C}$ 上的全纯函数且 $f\left(2\right)=\frac{2+i}{8}$, 求 $f\left(10\right)$ 的值.

## 9.4-18

令 $f$ 是 $\mathbb{C}$ 上的全纯函数, 且存在 $a_{1},a_{2}\in\mathbb{C}$, $\operatorname{Im}\frac{a_{1}}{a_{2}}\ne0$, 使得 $f\left(z+a_{1}\right)=f\left(z\right)=f\left(z+a_{2}\right)$, $\forall{}z\in\mathbb{C}$. 证明: $f$ 是常值函数.
