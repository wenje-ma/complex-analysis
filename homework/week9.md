# week9

## 14.3-1

计算下述积分: (i) $\int_{\partial{}B\left(0,4\right)}\frac{z^{2}+1}{z^{3}+2z^{2}-3z}\,dz$; (ii) $\int_{\partial{}B\left(0,\pi\right)}z^{2}\sin\frac{1}{z}\,dz$; (iv) $\int_{0}^{2\pi}\frac{1}{4\sin^{2}x+1}\,dx$.

## 14.3-2

令 $\gamma\subset\mathbb{C}$ 是一条 Jordan 闭曲线, $f$ 是 $\mathbb{C}\setminus\left\{a_{1},\ldots,a_{n}\right\}$ 上的全纯函数, 其中 $a_{1},\ldots,a_{n}$ 为 $\gamma$ 内区域的内点. 证明: $\frac{1}{2\pi{}i}\int_{\gamma}f\left(z\right)\,dz=\operatorname{Res}_{0}\left(\frac{1}{z^{2}}f\left(\frac{1}{z}\right)\right)$.

## 14.3-3

证明: $\int_{\partial{}B\left(0,1\right)}e^{z+\frac{1}{z}}\,dz=2\pi{}i\sum_{n=0}^{+\infty}\frac{1}{n!\left(n+1\right)!}$.

## 14.3-6

计算积分 $\int_{0}^{+\infty}\frac{x^{1/n}}{x^{2}+a^{2}}\,dx$, 其中 $2\le{}n\in\mathbb{N}$, $a>0$.

## 14.3-7

计算积分 $\int_{0}^{+\infty}\frac{1}{\sqrt{x}\left(1+x\right)}\,dx$.

## 14.3-11

令 $f$ 是 $\mathbb{C}$ 上的全纯函数, $R>0$, $a,b\in\mathbb{C}$ 且 $\left|a\right|,\left|b\right|<{}R$. (i) 计算积分 $\int_{\gamma}\frac{f\left(z\right)}{\left(z-a\right)\left(z-b\right)}\,dz$, 其中 $\gamma\left(t\right)=Re^{it}$, $t\in\left[0,2\pi\right]$; (ii) 利用 (i) 中的积分证明 Liouville 定理: $\mathbb{C}$ 上的有界全纯函数都是常值的.

## 14.3-16

令 $\beta=\sqrt\pi\,e^{i\frac{\pi}{4}}$ (即 $\beta^{2}=i\pi$), 考虑函数 $f\left(z\right)=\frac{e^{-z^{2}}}{1+e^{-2\beta{}z}}$. (i) 验证 $f$ 只在点集 $\mathcal{Z}:=\left\{z_{n}=\left(n+\frac12\right)\beta,n\in\mathbb{Z}\right\}$ 处有奇点, 且都为简单极点; (ii) 验证 $f\left(z\right)-f\left(z+\beta\right)=e^{-z^{2}}$, $\forall{}z\in\mathbb{C}\setminus\mathcal{Z}$; (iii) 对于 $R>0$ 充分大, 考虑以 $-R,R,R+\beta,-R+\beta$ 为顶点的平行四边形 $\Omega$, 验证 $\int_{-\infty}^{+\infty}e^{-x^{2}}dx=2\pi{}i\operatorname{Res}_{z_{0}}f$, 其中 $z_{0}$ 如 (i); (iv) 利用上述结论, 验证 $\int_{-\infty}^{+\infty}e^{-\frac{x^{2}}{2}}dx=\sqrt{2\pi}$.

## 15.4-5

证明: $\frac{1}{\sin^{2}z}=\sum_{n=-\infty}^{+\infty}\frac{1}{\left(z-n\pi\right)^{2}}$.

## 15.4-8

令 $P$ 和 $Q$ 为多项式且 $\deg{}Q\ge\deg{}P+2$, $g=\frac{P}{Q}$ 和 $f\left(z\right)=g\left(z\right)\cot\pi{}z$. 令 $Z\left(Q\right)$ 为 $Q$ 的零点所组成的集合. (i) 证明: 存在 $M>0$ 和 $R>0$ 使得 $\left|g\left(z\right)\right|\le\frac{M}{\left|z\right|^{2}}$, $\forall{}z\notin\left\{\left|z\right|\le{}R\right\}$; (ii) 令 $N\in\mathbb{N}$ 且 $N>R$, 取四条边分别落在直线 $\operatorname{Re}z=\pm\left(N+\frac12\right)$ 和 $\operatorname{Im}z=\pm{}N$ 上的长方形 $C_{N}$, 证明: $\lim_{N\to\infty}\int_{C_{N}}f\left(z\right)\,dz=0$; (iii) 证明: 任意 $n\in\mathbb{Z}\setminus{}Z\left(Q\right)$, $\operatorname{Res}_{z=n}f=\frac{g\left(n\right)}{\pi}$; (iv) 证明: $\sum_{n=-\infty}^{+\infty}\operatorname{Res}_{z=n}f=-\sum_{a\in{}Z\left(Q\right)\setminus\mathbb{Z}}\operatorname{Res}_{z=a}f$; (v) 取 $g\left(z\right)=\frac{1}{z^{2}+c^{2}}$, $c>0$, 计算 $\sum_{n=1}^{+\infty}\frac{1}{n^{2}+c^{2}}$.

## 15.4-13

假设区域 $D\subset\mathbb{C}$ 的边界为分段光滑的 Jordan 闭道路 $\Gamma$, $g$ 为 $\overline{D}=D\cup\Gamma$ 上的全纯函数, $f$ 是 $D$ 上的亚纯函数且在 $D$ 上只有有限多的零点和极点. 证明: $\frac{1}{2\pi{}i}\int_{\Gamma}g\left(z\right)\frac{f'\left(z\right)}{f\left(z\right)}\,dz=\sum_{j=1}^{n}r_{j}g\left(a_{j}\right)-\sum_{k=1}^{m}s_{k}g\left(p_{k}\right)$, 其中 $a_{j}$ 是 $f$ 的 $r_{j}$ 阶零点, $j=1,\ldots,n$, $p_{k}$ 是 $f$ 的 $s_{k}$ 阶极点, $k=1,\ldots,n$.
