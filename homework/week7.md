# week7

## 11.3-1

令 $\gamma$ 是单位圆盘 $\mathbb{D}:=\left\{\left|z\right|<1\right\}$ 上的光滑道路. 定义 $\gamma$ 的双曲弧长为 $L_{h}\left(\gamma\right)=\int_{\gamma}\frac{1}{1-\left|z\right|^{2}}\left|dz\right|$. 令 $f:\mathbb{D}\to\mathbb{D}$ 是全纯函数, 证明: (i) $L_{h}\left(f\left(\gamma\right)\right)\le{}L_{h}\left(\gamma\right)$; (ii) $L_{h}\left(f\left(\gamma\right)\right)=L_{h}\left(\gamma\right)$ 当且仅当 $f\in\operatorname{auto}\left(\mathbb{D}\right)$.

## 11.3-2

假设区域 $G\subset\mathbb{C}\setminus\left\{0\right\}$ 上任意没有零点的全纯函数 $f$ 都存在 $G$ 上的全纯函数 $g$ 使得 $e^{g\left(z\right)}=f\left(z\right)$, $\forall{}z\in{}G$. 证明: $G$ 是单连通的.

## 11.3-9

令 $\Omega\subset\mathbb{C}$ 是区域, $H\left(\Omega\right)$ 是 $\Omega$ 到开单位圆盘 $\mathbb{D}:=\left\{\left|z\right|<1\right\}$ 上的所有全纯函数组成的集合, 取定 $z_{0}\in\Omega$, 对于任意 $f\in{}H\left(\Omega\right)$, 令 $g_{f}\left(z\right)=\frac{f\left(z\right)-f\left(z_{0}\right)}{1-\overline{f\left(z_{0}\right)}f\left(z\right)}$. 证明:

(i) $g_{f}'\left(z_{0}\right)=f'\left(z_{0}\right)\left(1-\left|f\left(z_{0}\right)\right|^{2}\right)^{-1}$;

(ii) $\sup\left\{\left|f'\left(z_{0}\right)\right|:f\in{}H\left(\Omega\right),f\left(z_{0}\right)=0\right\}=\sup\left\{\left|f'\left(z_{0}\right)\right|:f\in{}H\left(\Omega\right)\right\}$;

(iii) 若 $h\in{}H\left(\Omega\right)$ 满足 $h'\left(z_{0}\right)=\sup\left\{\left|f'\left(z_{0}\right)\right|:f\in{}H\left(\Omega\right)\right\}$, 则 $h\left(z_{0}\right)=0$;

(iv) $\sup\left\{\operatorname{Re}f'\left(0\right):f\in{}H\left(\mathbb{D}\right)\right\}=\sup\left\{\left|f'\left(0\right)\right|:f\in{}H\left(\mathbb{D}\right)\right\}=1$;

(v) $h\in{}H\left(\mathbb{D}\right)$ 满足 $\operatorname{Re}h'\left(0\right)=1$ 当且仅当 $h\left(z\right)=z$.

## 11.3-11

令 $U\subset\mathbb{C}$ 是连通开集, $U\ne\mathbb{C}$, 且 $U$ 上的任意全纯函数都有原函数. 证明: $U$ 与开单位圆盘共形等价.

## 11.3-14

令 $D\subset\mathbb{C}$ 是单连通区域且 $\mathbb{C}\setminus{}D\ne\emptyset$. 证明:

(i) 对于每一点 $a\in{}D$ 都存在唯一的 $\rho>0$ 使得区域 $D$ 与开圆盘 $\mathbb{D}_{\rho}:=\left\{\left|z\right|<\rho\right\}$ 之间存在唯一的共形等价映射 $f:D\to\mathbb{D}_{\rho}$ 满足 $f\left(a\right)=0$, $f'\left(a\right)=1$; 称 $\rho$ 为 $D$ 相对于 $a$ 点的映射半径, 记作 $\rho\left(D,a\right)$;

(ii) 若 $D'\subset{}D$ 也是单连通区域, 则 $\rho\left(D',a\right)\le\rho\left(D,a\right)$, $\forall{}a\in{}D'$; 若存在 $b\in{}D'$ 使得等号成立, 则 $D'=D$;

(iii) 若 $g:D\to\mathbb{C}$ 是单叶全纯函数, 则 $\rho\left(g\left(D\right),g\left(a\right)\right)=\left|g'\left(a\right)\right|\rho\left(D,a\right)$, $\forall{}a\in{}D$.

## 11.3-19

设 $D\subset\mathbb{C}$ 是以 Jordan 闭曲线为边界的单连通区域. 若 $f$ 和 $g$ 都是 $D$ 上的全纯函数而且满足: (i) $f$ 和 $g$ 均可连续延拓到边界 $\partial{}D$; (ii) $f$ 和 $g$ 均是 $D$ 到某一区域的共形等价映射; (iii) 存在三个不同的点 $z_{1},z_{2},z_{3}\in\partial{}D$ 使得 $f\left(z_{j}\right)=g\left(z_{j}\right)$, $j=1,2,3$. 证明: $f$ 和 $g$ 在 $D$ 上恒等并举例说明上述条件 (iii) 中的三个点不能减少成两个点.

## 12.3-1

寻找将区域 $\left\{0<\operatorname{Im}z<\pi\right\}\setminus\left\{x+\frac{\pi}{2}i:x\le0\right\}$ 映成开单位圆盘的共形等价映射.

## 12.3-2

寻找共形等价映射将圆周 $\left\{\left|z\right|=1\right\}$ 和圆周 $\left\{\left|z-1\right|=\frac{5}{2}\right\}$ 所围成的区域映成标准圆环 (即内外边界为同心圆).

## 12.3-3

寻找将区域 $\left\{\operatorname{Re}z>0\right\}\setminus\left\{\left|z-0.5\right|\le1\right\}$ 映成开单位圆盘的共形等价映射.
