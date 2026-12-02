# week9

## 14.3-1

计算下述积分: (i) $\int_{\pa{}B(0,4)}\fr{z^{2}+1}{z^{3}+2z^{2}-3z}\,dz$; (ii) $\int_{\pa{}B(0,\pi)}z^{2}\sin\fr{1}{z}\,dz$; (iv) $\int_{0}^{2\pi}\fr{1}{4\sin^{2}x+1}\,dx$.

## 14.3-2

令 $\gamma\subset\bb{C}$ 是一条 Jordan 闭曲线, $f$ 是 $\bb{C}\setminus\{a_{1},\ld,a_{n}\}$ 上的全纯函数, 其中 $a_{1},\ld,a_{n}$ 为 $\gamma$ 内区域的内点. 证明: $\fr{1}{2\pi{}i}\int_{\gamma}f(z)\,dz=\op{Res}_{0}(\fr{1}{z^{2}}f(\fr{1}{z}))$.

## 14.3-3

证明: $\int_{\pa{}B(0,1)}e^{z+\fr{1}{z}}\,dz=2\pi{}i\sum_{n=0}^{+\infty}\fr{1}{n!(n+1)!}$.

## 14.3-6

计算积分 $\int_{0}^{+\infty}\fr{x^{1/n}}{x^{2}+a^{2}}\,dx$, 其中 $2\le{}n\in\bb{N}$, $a>0$.

## 14.3-7

计算积分 $\int_{0}^{+\infty}\fr{1}{\sqrt{x}(1+x)}\,dx$.

## 14.3-11

令 $f$ 是 $\bb{C}$ 上的全纯函数, $R>0$, $a,b\in\bb{C}$ 且 $\lv{}a\rv,\lv{}b\rv<{}R$. (i) 计算积分 $\int_{\gamma}\fr{f(z)}{(z-a)(z-b)}\,dz$, 其中 $\gamma(t)=Re^{it}$, $t\in[0,2\pi]$; (ii) 利用 (i) 中的积分证明 Liouville 定理: $\bb{C}$ 上的有界全纯函数都是常值的.

## 14.3-16

令 $\beta=\sqrt\pi\,e^{i\fr{\pi}{4}}$ (即 $\beta^{2}=i\pi$), 考虑函数 $f(z)=\fr{e^{-z^{2}}}{1+e^{-2\beta{}z}}$. (i) 验证 $f$ 只在点集 $\cal{Z}:=\{z_{n}=(n+\fr12)\beta,n\in\bb{Z}\}$ 处有奇点, 且都为简单极点; (ii) 验证 $f(z)-f(z+\beta)=e^{-z^{2}}$, $\forall{}z\in\bb{C}\setminus\cal{Z}$; (iii) 对于 $R>0$ 充分大, 考虑以 $-R,R,R+\beta,-R+\beta$ 为顶点的平行四边形 $\Omega$, 验证 $\int_{-\infty}^{+\infty}e^{-x^{2}}dx=2\pi{}i\op{Res}_{z_{0}}f$, 其中 $z_{0}$ 如 (i); (iv) 利用上述结论, 验证 $\int_{-\infty}^{+\infty}e^{-\fr{x^{2}}{2}}dx=\sqrt{2\pi}$.

## 15.4-5

证明: $\fr{1}{\sin^{2}z}=\sum_{n=-\infty}^{+\infty}\fr{1}{(z-n\pi)^{2}}$.

## 15.4-8

令 $P$ 和 $Q$ 为多项式且 $\deg{}Q\ge\deg{}P+2$, $g=\fr{P}{Q}$ 和 $f(z)=g(z)\cot\pi{}z$. 令 $Z(Q)$ 为 $Q$ 的零点所组成的集合. (i) 证明: 存在 $M>0$ 和 $R>0$ 使得 $\lv{}g(z)\rv\le\fr{M}{\lv{}z\rv^{2}}$, $\forall{}z\notin\{\lv{}z\rv\le{}R\}$; (ii) 令 $N\in\bb{N}$ 且 $N>R$, 取四条边分别落在直线 $\op{Re}z=\pm(N+\fr12)$ 和 $\op{Im}z=\pm{}N$ 上的长方形 $C_{N}$, 证明: $\lim_{N\to\infty}\int_{C_{N}}f(z)\,dz=0$; (iii) 证明: 任意 $n\in\bb{Z}\setminus{}Z(Q)$, $\op{Res}_{z=n}f=\fr{g(n)}{\pi}$; (iv) 证明: $\sum_{n=-\infty}^{+\infty}\op{Res}_{z=n}f=-\sum_{a\in{}Z(Q)\setminus\bb{Z}}\op{Res}_{z=a}f$; (v) 取 $g(z)=\fr{1}{z^{2}+c^{2}}$, $c>0$, 计算 $\sum_{n=1}^{+\infty}\fr{1}{n^{2}+c^{2}}$.

## 15.4-13

假设区域 $D\subset\bb{C}$ 的边界为分段光滑的 Jordan 闭道路 $\Gamma$, $g$ 为 $\bar{D}=D\cup\Gamma$ 上的全纯函数, $f$ 是 $D$ 上的亚纯函数且在 $D$ 上只有有限多的零点和极点. 证明: $\fr{1}{2\pi{}i}\int_{\Gamma}g(z)\fr{f'(z)}{f(z)}\,dz=\sum_{j=1}^{n}r_{j}g(a_{j})-\sum_{k=1}^{m}s_{k}g(p_{k})$, 其中 $a_{j}$ 是 $f$ 的 $r_{j}$ 阶零点, $j=1,\ld,n$, $p_{k}$ 是 $f$ 的 $s_{k}$ 阶极点, $k=1,\ld,n$.
