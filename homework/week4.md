# week4

## 7.4-1

(i) 令 $P(z)=z^{n}+a_{n-1}z^{n-1}+\cdots+a_{0}$ 是首 $1$ 的多项式. 证明: $\max_{\lvert{}z\rvert=1}\lvert{}P(z)\rvert\ge1$. (ii) 是否存在多项式 $P(z)=\sum_{j=1}^{n}a_{j}z^{j}$ 使得 $\max_{\lvert{}z\rvert=1}\lvert{}P(z)-\frac{1}{z^{2}}\rvert<1$?

## 7.4-3

计算积分: (i) $\int_{\lvert{}z\rvert=1}(z+\frac{1}{z})^{2n}\frac{1}{z}\,dz$ ($n\in\mathbb{N}$); (ii) $\int_{\lvert{}z\rvert=r}\frac{1}{(z-a)(z-b)}\,dz$, $\lvert{}a\rvert<{}r<\lvert{}b\rvert$.

## 7.4-5

试构造函数 $e^{\frac{1}{z}}$ 沿道路 $\gamma(t):=e^{4\pi{}it}$, $t\in[0,1]$, 的原函数并用它计算积分 $\int_{\gamma}e^{\frac{1}{z}}\,dz$.

## 7.4-9

假设区域 $D\subset\mathbb{C}\setminus\{0\}$ 上有函数 $f(z)=\frac{1}{z}$ 的原函数 $F(z)$. 证明: 存在 $c\in\mathbb{C}$ 使得 $F(z)+c\in\operatorname{Ln}z$, $\forall{}z\in{}D$.

## 8.4-2

设 $f$ 为单连通区域 $D$ 上的全纯函数而且不取零值. 证明:

(i) 存在 $D$ 上的全纯函数 $g$ 使得 $e^{g(z)}=f(z)$, $\forall{}z\in{}D$;

(ii) 对任意的正整数 $q\ge1$, 都存在 $D$ 上的全纯函数 $g_{q}$ 使得 $(g_{q}(z))^{q}=f(z)$, $\forall{}z\in{}D$.

## 8.4-4

令 $f$ 是区域 $\mathbb{C}$ 上 $\mathbb{R}$-可微的函数, 且对于任意圆周 $\gamma$, 都有 $\int_{\gamma}f(z)\,dz=0$. 证明: $f$ 是 $\mathbb{C}$ 上的全纯函数.

## 8.4-6

已知 $\int_{0}^{\infty}e^{-x^{2}}\,dx=\frac{\sqrt{\pi}}{2}$. 计算 (菲涅尔积分)

(i) $\int_{0}^{+\infty}\cos(x^{2})\,dx$; (ii) $\int_{0}^{+\infty}\sin(x^{2})\,dx$; (iii) $\int_{0}^{+\infty}e^{-x^{2}}\cos(2bx)\,dx$, $b>0$.

## 8.4-8

令 $D\subset\mathbb{C}$ 是分段光滑 Jordan 闭曲线的外区域, $f$ 为 $D$ 上的全纯函数, 而且 $\lim_{z\to\infty}f(z)=A\in\mathbb{C}$. 证明: $\forall{}z\in{}D$, $f(z)=-\frac{1}{2\pi{}i}\int_{\partial{}D}\frac{f(\zeta)}{\zeta-z}\,d\zeta+A$, 其中 $\partial{}D$ 为逆时针定向.

## 8.4-10

(Taylor 展开与积分余项) 令 $D\subset\mathbb{C}$ 是区域而 $f$ 为 $D$ 上的全纯函数. 证明: 对于任意 $z_{0},z_{1}\in{}D$ 和 $D$ 上连接 $z_{0}$ 和 $z_{1}$ 的光滑道路 $\gamma$ (即 $\gamma(0)=z_{0}$ 和 $\gamma(1)=z_{1}$), 都有

$$
f(z_{1})=f(z_{0})+\sum_{k=1}^{n}\frac{f^{(k)}(z_{0})}{k!}(z_{1}-z_{0})^{k}+\frac{1}{n!}\int_{\gamma}(z_{1}-\zeta)^{n}f^{(n+1)}(\zeta)\,d\zeta,\quad\forall{}n\in\mathbb{N}.
$$
