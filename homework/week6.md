# week6

## 10.4-2

令 $f$ 和 $g$ 都是区域 $D\subset\mathbb{C}$ 上的全纯函数. 假设存在一点 $z_{0}\in{}D$ 和它的 $r$-邻域 $B(z_{0},r)\subset{}D$, $r>0$, 使得 $\lvert{}f(z_{0})\rvert+\lvert{}g(z_{0})\rvert\ge\lvert{}f(z)\rvert+\lvert{}g(z)\rvert$, $\forall{}z\in{}B(z_{0},r)$. 证明: $f$ 和 $g$ 均在 $D$ 上为常值.

## 10.4-4

令 $f$ 为有界区域 $D\subset\mathbb{C}$ 上的全纯函数且 $f$ 在闭区域 $\overline{D}$ 上是连续的. 若 $\lvert{}f(z)\rvert=\alpha$, $\forall{}z\in\partial{}D$. 证明: 要么 $f$ 为常值的要么它在 $D$ 内有零点.

## 10.4-6

(Hadamard 三圆定理) 令 $0<{}r<{}R$, $f$ 是在闭圆环 $\{z\in\mathbb{C}:r\le\lvert{}z\rvert\le{}R\}$ 上的全纯函数. 令 $M(\rho)=\sup_{\theta\in[0,2\pi]}\lvert{}f(\rho{}e^{i\theta})\rvert$, $\forall\rho\in[r,R]$. 证明: 对于任意 $s\in[0,1]$, 都有 $M(r^{s}R^{1-s})\le{}M(r)^{s}M(R)^{1-s}$.

## 10.4-8

令 $f$ 是 $\mathbb{D}=\{\lvert{}z\rvert<1\}$ 上的全纯函数, $z_{1},\cdots,z_{k}\in\mathbb{D}$ 是 $f$ 在 $\mathbb{D}$ 内的所有零点 (计算重数). 证明: $\lvert{}f(0)\rvert\le\sup_{\lvert{}z\rvert<1}\lvert{}f(z)\rvert\prod_{j=1}^{k}\lvert{}z_{j}\rvert$.

## 11.3-3

令 $f$ 是单连通区域 $D\subset\mathbb{C}$ 到开单位圆盘 $\mathbb{D}:=\{\lvert{}z\rvert<1\}$ 的共形等价映射. 证明: 若 $D\ni{}z_{n}\to{}z\in\partial{}D$, 则 $\lvert{}f(z_{n})\rvert\to1$.

## 11.3-4

令 $\{g_{n}\}$ 是区域 $D\subset\mathbb{C}$ 上的全纯函数序列, 且 $g_{n}(D)\subset{}D$. 若 $g_{n}$ 在 $D$ 上内紧一致收敛到 $g$. 证明: $g(D)\subset{}D$ 或者 $g\equiv{}z_{0}\in\partial{}D$.

## 11.3-5

(Vitali-Porter 定理) 令 $\{f_{n}\}$ 是区域 $D\subset\mathbb{C}$ 上的全纯函数序列且在 $D$ 上的任意紧子集上都是一致有界的. 给定序列 $z_{m}\in{}D$ 且 $z_{m}\to{}z_{\infty}\in{}D$. 假设 $\lim_{n\to\infty}f_{n}(z_{m})=w_{m}$, $\forall{}m\in\mathbb{N}$. 证明: 存在 $D$ 上的全纯函数 $f$ 使得 $f_{n}$ 在 $D$ 上内紧一致收敛到 $f$.

## 11.3-6

令 $D\subset\mathbb{C}$ 是区域, $f$ 是 $D$ 上的全纯函数且 $f:D\to{}f(D)$ 是共形映射. 证明: 区域 $f(D)$ 的面积等于 $\iint_{D}\lvert{}f'(z)\rvert^{2}\,dx\,dy$.

## 11.3-15

令 $\{f_{n}\}$ 是开集 $\Omega\subset\mathbb{C}$ 上的一列全纯函数. 假设存在正实数序列 $c_{n}>0$ 使得 $\sum_{n=1}^{+\infty}c_{n}<+\infty$ 而且 $\lvert{}f_{n}(z)-1\rvert\le{}c_{n}$, $\forall{}z\in\Omega$. 证明:

(i) 无穷乘积 $\prod_{n=1}^{+\infty}f_{n}(z)$ 在 $\Omega$ 上一致收敛到一个 $\Omega$ 上的全纯函数 $f$;

(ii) 若所有的 $f_{n}(z)$ 都不在 $\Omega$ 上取零值, 则 $\frac{f'(z)}{f(z)}=\sum_{n=1}^{+\infty}\frac{f_{n}'(z)}{f_{n}(z)}$.
