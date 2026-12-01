# week6

## 10.4-2

令 $f$ 和 $g$ 都是区域 $D\subset\mathbb{C}$ 上的全纯函数. 假设存在一点 $z_{0}\in{}D$ 和它的 $r$-邻域 $B\left(z_{0},r\right)\subset{}D$, $r>0$, 使得 $\left|f\left(z_{0}\right)\right|+\left|g\left(z_{0}\right)\right|\ge\left|f\left(z\right)\right|+\left|g\left(z\right)\right|$, $\forall{}z\in{}B\left(z_{0},r\right)$. 证明: $f$ 和 $g$ 均在 $D$ 上为常值.

## 10.4-4

令 $f$ 为有界区域 $D\subset\mathbb{C}$ 上的全纯函数且 $f$ 在闭区域 $\overline{D}$ 上是连续的. 若 $\left|f\left(z\right)\right|=\alpha$, $\forall{}z\in\partial{}D$. 证明: 要么 $f$ 为常值的要么它在 $D$ 内有零点.

## 10.4-6

(Hadamard 三圆定理) 令 $0<{}r<{}R$, $f$ 是在闭圆环 $\left\{z\in\mathbb{C}:r\le\left|z\right|\le{}R\right\}$ 上的全纯函数. 令 $M\left(\rho\right)=\sup_{\theta\in\left[0,2\pi\right]}\left|f\left(\rho{}e^{i\theta}\right)\right|$, $\forall\rho\in\left[r,R\right]$. 证明: 对于任意 $s\in\left[0,1\right]$, 都有 $M\left(r^{s}R^{1-s}\right)\le{}M\left(r\right)^{s}M\left(R\right)^{1-s}$.

## 10.4-8

令 $f$ 是 $\mathbb{D}=\left\{\left|z\right|<1\right\}$ 上的全纯函数, $z_{1},\cdots,z_{k}\in\mathbb{D}$ 是 $f$ 在 $\mathbb{D}$ 内的所有零点 (计算重数). 证明: $\left|f\left(0\right)\right|\le\sup_{\left|z\right|<1}\left|f\left(z\right)\right|\prod_{j=1}^{k}\left|z_{j}\right|$.

## 11.3-3

令 $f$ 是单连通区域 $D\subset\mathbb{C}$ 到开单位圆盘 $\mathbb{D}:=\left\{\left|z\right|<1\right\}$ 的共形等价映射. 证明: 若 $D\ni{}z_{n}\to{}z\in\partial{}D$, 则 $\left|f\left(z_{n}\right)\right|\to1$.

## 11.3-4

令 $\left\{g_{n}\right\}$ 是区域 $D\subset\mathbb{C}$ 上的全纯函数序列, 且 $g_{n}\left(D\right)\subset{}D$. 若 $g_{n}$ 在 $D$ 上内紧一致收敛到 $g$. 证明: $g\left(D\right)\subset{}D$ 或者 $g\equiv{}z_{0}\in\partial{}D$.

## 11.3-5

(Vitali-Porter 定理) 令 $\left\{f_{n}\right\}$ 是区域 $D\subset\mathbb{C}$ 上的全纯函数序列且在 $D$ 上的任意紧子集上都是一致有界的. 给定序列 $z_{m}\in{}D$ 且 $z_{m}\to{}z_{\infty}\in{}D$. 假设 $\lim_{n\to\infty}f_{n}\left(z_{m}\right)=w_{m}$, $\forall{}m\in\mathbb{N}$. 证明: 存在 $D$ 上的全纯函数 $f$ 使得 $f_{n}$ 在 $D$ 上内紧一致收敛到 $f$.

## 11.3-6

令 $D\subset\mathbb{C}$ 是区域, $f$ 是 $D$ 上的全纯函数且 $f:D\to{}f\left(D\right)$ 是共形映射. 证明: 区域 $f\left(D\right)$ 的面积等于 $\iint_{D}\left|f'\left(z\right)\right|^{2}\,dx\,dy$.

## 11.3-15

令 $\left\{f_{n}\right\}$ 是开集 $\Omega\subset\mathbb{C}$ 上的一列全纯函数. 假设存在正实数序列 $c_{n}>0$ 使得 $\sum_{n=1}^{+\infty}c_{n}<+\infty$ 而且 $\left|f_{n}\left(z\right)-1\right|\le{}c_{n}$, $\forall{}z\in\Omega$. 证明:

(i) 无穷乘积 $\prod_{n=1}^{+\infty}f_{n}\left(z\right)$ 在 $\Omega$ 上一致收敛到一个 $\Omega$ 上的全纯函数 $f$;

(ii) 若所有的 $f_{n}\left(z\right)$ 都不在 $\Omega$ 上取零值, 则 $\frac{f'\left(z\right)}{f\left(z\right)}=\sum_{n=1}^{+\infty}\frac{f_{n}'\left(z\right)}{f_{n}\left(z\right)}$.
