# week5

## 9.4-2

令 $f$ 是单位圆盘 $\mathbb{D}:=\{z\in\mathbb{C}:\lvert{}z\rvert<1\}$ 上的全纯函数而且 $\lvert{}f'(z)\rvert\le\frac{1}{1-\lvert{}z\rvert}$, $\forall{}z\in\mathbb{D}$. 证明: 函数 $f$ 在 $z=0$ 处的 Taylor 级数的系数 $c_{n}$ 都满足 $\lvert{}c_{n}\rvert<{}e$, $\forall{}n\in\mathbb{N}\setminus\{0\}$.

## 9.4-4

令 $D$ 为包含原点的区域, $f(x):=\begin{cases}e^{-1/x^{2}},&x\ne0\\0,&x=0\end{cases}$. 请问是否存在 $D$ 上的全纯函数使得它限定在实轴上与函数 $f$ 相等?

## 9.4-6

令 $f,g$ 是 $\mathbb{D}:=\{z\in\mathbb{C}:\lvert{}z\rvert<1\}$ 上的全纯函数且不取零值. 证明: 若 $\frac{f'(x_{n})}{f(x_{n})}=\frac{g'(x_{n})}{g(x_{n})}$, 其中 $x_{n}=\frac{1}{n}$, $n=2,3,\cdots$, 则 $f=cg$, $c\in\mathbb{C}$.

## 9.4-8

(Borel-Carathéodory 不等式) 令 $f$ 是闭圆盘 $\{z\in\mathbb{C}:\lvert{}z\rvert\le{}R\}$ 上的全纯函数, $\sum_{k=0}^{\infty}a_{k}z^{k}$ 为 $f$ 在 $0$ 处的 Taylor 级数. 证明:

$$
\lvert{}a_{k}\rvert{}R^{k}\le4\max_{0\le\theta\le2\pi}\operatorname{Re}f(Re^{i\theta})+4\lvert{}f(0)\rvert,\quad\forall{}k\in\mathbb{N}.
$$

## 9.4-10

(l'Hôpital 法则) 令 $D\subset\mathbb{C}$ 是开集, $f,g$ 为 $D$ 上的全纯函数, $a\in{}D$ 为它们的共同孤立零点. 证明:

(i) 若 $f$ 和 $g$ 均在 $a$ 处有 $m$-阶零点, 则 $\lim_{z\to{}a}\frac{f(z)}{g(z)}=\lim_{z\to{}a}\frac{f^{(m)}(z)}{g^{(m)}(z)}$;

(ii) $\lim_{z\to{}a}\frac{f(z)}{g(z)}=\lim_{z\to{}a}\frac{f'(z)}{g'(z)}$ (包括极限为 $\infty$ 的情况).

## 9.4-13

令 $f$ 是区域 $D\subset\mathbb{C}$ 上的全纯函数. 假设对任意 $z\in{}D$ 都存在 $m,n\in\mathbb{N}\setminus\{0\}$ 使得 $(f(z))^{m}=(f(z))^{n}$. 证明: $f$ 在 $D$ 上是常值的.

## 9.4-15

是否存在 $\mathbb{C}$ 上的全纯函数 $f(z)$ 满足 $\lvert{}f(z)\rvert>\lvert{}z\rvert$, $\forall{}z\in\mathbb{C}$?

## 9.4-17

令 $f:\mathbb{C}\to\mathbb{D}=\{\lvert{}z\rvert<1\}$ 是 $\mathbb{C}$ 上的全纯函数且 $f(2)=\frac{2+i}{8}$, 求 $f(10)$ 的值.

## 9.4-18

令 $f$ 是 $\mathbb{C}$ 上的全纯函数, 且存在 $a_{1},a_{2}\in\mathbb{C}$, $\operatorname{Im}\frac{a_{1}}{a_{2}}\ne0$, 使得 $f(z+a_{1})=f(z)=f(z+a_{2})$, $\forall{}z\in\mathbb{C}$. 证明: $f$ 是常值函数.
