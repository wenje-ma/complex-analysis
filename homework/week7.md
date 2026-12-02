# week7

## 11.3-1

令 $\gamma$ 是单位圆盘 $\mathbb{D}:=\{\lvert{}z\rvert<1\}$ 上的光滑道路. 定义 $\gamma$ 的双曲弧长为 $L_{h}(\gamma)=\int_{\gamma}\frac{1}{1-\lvert{}z\rvert^{2}}\lvert{}dz\rvert$. 令 $f:\mathbb{D}\to\mathbb{D}$ 是全纯函数, 证明: (i) $L_{h}(f(\gamma))\le{}L_{h}(\gamma)$; (ii) $L_{h}(f(\gamma))=L_{h}(\gamma)$ 当且仅当 $f\in\operatorname{auto}(\mathbb{D})$.

## 11.3-2

假设区域 $G\subset\mathbb{C}\setminus\{0\}$ 上任意没有零点的全纯函数 $f$ 都存在 $G$ 上的全纯函数 $g$ 使得 $e^{g(z)}=f(z)$, $\forall{}z\in{}G$. 证明: $G$ 是单连通的.

## 11.3-9

令 $\Omega\subset\mathbb{C}$ 是区域, $H(\Omega)$ 是 $\Omega$ 到开单位圆盘 $\mathbb{D}:=\{\lvert{}z\rvert<1\}$ 上的所有全纯函数组成的集合, 取定 $z_{0}\in\Omega$, 对于任意 $f\in{}H(\Omega)$, 令 $g_{f}(z)=\frac{f(z)-f(z_{0})}{1-\overline{f(z_{0})}f(z)}$. 证明:

(i) $g_{f}'(z_{0})=f'(z_{0})(1-\lvert{}f(z_{0})\rvert^{2})^{-1}$;

(ii) $\sup\{\lvert{}f'(z_{0})\rvert:f\in{}H(\Omega),f(z_{0})=0\}=\sup\{\lvert{}f'(z_{0})\rvert:f\in{}H(\Omega)\}$;

(iii) 若 $h\in{}H(\Omega)$ 满足 $h'(z_{0})=\sup\{\lvert{}f'(z_{0})\rvert:f\in{}H(\Omega)\}$, 则 $h(z_{0})=0$;

(iv) $\sup\{\operatorname{Re}f'(0):f\in{}H(\mathbb{D})\}=\sup\{\lvert{}f'(0)\rvert:f\in{}H(\mathbb{D})\}=1$;

(v) $h\in{}H(\mathbb{D})$ 满足 $\operatorname{Re}h'(0)=1$ 当且仅当 $h(z)=z$.

## 11.3-11

令 $U\subset\mathbb{C}$ 是连通开集, $U\ne\mathbb{C}$, 且 $U$ 上的任意全纯函数都有原函数. 证明: $U$ 与开单位圆盘共形等价.

## 11.3-14

令 $D\subset\mathbb{C}$ 是单连通区域且 $\mathbb{C}\setminus{}D\ne\emptyset$. 证明:

(i) 对于每一点 $a\in{}D$ 都存在唯一的 $\rho>0$ 使得区域 $D$ 与开圆盘 $\mathbb{D}_{\rho}:=\{\lvert{}z\rvert<\rho\}$ 之间存在唯一的共形等价映射 $f:D\to\mathbb{D}_{\rho}$ 满足 $f(a)=0$, $f'(a)=1$; 称 $\rho$ 为 $D$ 相对于 $a$ 点的映射半径, 记作 $\rho(D,a)$;

(ii) 若 $D'\subset{}D$ 也是单连通区域, 则 $\rho(D',a)\le\rho(D,a)$, $\forall{}a\in{}D'$; 若存在 $b\in{}D'$ 使得等号成立, 则 $D'=D$;

(iii) 若 $g:D\to\mathbb{C}$ 是单叶全纯函数, 则 $\rho(g(D),g(a))=\lvert{}g'(a)\rvert\rho(D,a)$, $\forall{}a\in{}D$.

## 11.3-19

设 $D\subset\mathbb{C}$ 是以 Jordan 闭曲线为边界的单连通区域. 若 $f$ 和 $g$ 都是 $D$ 上的全纯函数而且满足: (i) $f$ 和 $g$ 均可连续延拓到边界 $\partial{}D$; (ii) $f$ 和 $g$ 均是 $D$ 到某一区域的共形等价映射; (iii) 存在三个不同的点 $z_{1},z_{2},z_{3}\in\partial{}D$ 使得 $f(z_{j})=g(z_{j})$, $j=1,2,3$. 证明: $f$ 和 $g$ 在 $D$ 上恒等并举例说明上述条件 (iii) 中的三个点不能减少成两个点.

## 12.3-1

寻找将区域 $\{0<\operatorname{Im}z<\pi\}\setminus\{x+\frac{\pi}{2}i:x\le0\}$ 映成开单位圆盘的共形等价映射.

## 12.3-2

寻找共形等价映射将圆周 $\{\lvert{}z\rvert=1\}$ 和圆周 $\{\lvert{}z-1\rvert=\frac{5}{2}\}$ 所围成的区域映成标准圆环 (即内外边界为同心圆).

## 12.3-3

寻找将区域 $\{\operatorname{Re}z>0\}\setminus\{\lvert{}z-0.5\rvert\le1\}$ 映成开单位圆盘的共形等价映射.
