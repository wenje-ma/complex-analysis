# week7

## 11.3-1

令 $\gamma$ 是单位圆盘 $\bb{D}:=\{\lv{}z\rv<1\}$ 上的光滑道路. 定义 $\gamma$ 的双曲弧长为 $L_{h}(\gamma)=\int_{\gamma}\fr{1}{1-\lv{}z\rv^{2}}\lv{}dz\rv$. 令 $f:\bb{D}\to\bb{D}$ 是全纯函数, 证明: (i) $L_{h}(f(\gamma))\le{}L_{h}(\gamma)$; (ii) $L_{h}(f(\gamma))=L_{h}(\gamma)$ 当且仅当 $f\in\op{auto}(\bb{D})$.

## 11.3-2

假设区域 $G\subset\bb{C}\setminus\{0\}$ 上任意没有零点的全纯函数 $f$ 都存在 $G$ 上的全纯函数 $g$ 使得 $e^{g(z)}=f(z)$, $\forall{}z\in{}G$. 证明: $G$ 是单连通的.

## 11.3-9

令 $\Omega\subset\bb{C}$ 是区域, $H(\Omega)$ 是 $\Omega$ 到开单位圆盘 $\bb{D}:=\{\lv{}z\rv<1\}$ 上的所有全纯函数组成的集合, 取定 $z_{0}\in\Omega$, 对于任意 $f\in{}H(\Omega)$, 令 $g_{f}(z)=\fr{f(z)-f(z_{0})}{1-\bar{f(z_{0})}f(z)}$. 证明:

(i) $g_{f}'(z_{0})=f'(z_{0})(1-\lv{}f(z_{0})\rv^{2})^{-1}$;

(ii) $\sup\{\lv{}f'(z_{0})\rv:f\in{}H(\Omega),f(z_{0})=0\}=\sup\{\lv{}f'(z_{0})\rv:f\in{}H(\Omega)\}$;

(iii) 若 $h\in{}H(\Omega)$ 满足 $h'(z_{0})=\sup\{\lv{}f'(z_{0})\rv:f\in{}H(\Omega)\}$, 则 $h(z_{0})=0$;

(iv) $\sup\{\op{Re}f'(0):f\in{}H(\bb{D})\}=\sup\{\lv{}f'(0)\rv:f\in{}H(\bb{D})\}=1$;

(v) $h\in{}H(\bb{D})$ 满足 $\op{Re}h'(0)=1$ 当且仅当 $h(z)=z$.

## 11.3-11

令 $U\subset\bb{C}$ 是连通开集, $U\ne\bb{C}$, 且 $U$ 上的任意全纯函数都有原函数. 证明: $U$ 与开单位圆盘共形等价.

## 11.3-14

令 $D\subset\bb{C}$ 是单连通区域且 $\bb{C}\setminus{}D\ne\emptyset$. 证明:

(i) 对于每一点 $a\in{}D$ 都存在唯一的 $\rho>0$ 使得区域 $D$ 与开圆盘 $\bb{D}_{\rho}:=\{\lv{}z\rv<\rho\}$ 之间存在唯一的共形等价映射 $f:D\to\bb{D}_{\rho}$ 满足 $f(a)=0$, $f'(a)=1$; 称 $\rho$ 为 $D$ 相对于 $a$ 点的映射半径, 记作 $\rho(D,a)$;

(ii) 若 $D'\subset{}D$ 也是单连通区域, 则 $\rho(D',a)\le\rho(D,a)$, $\forall{}a\in{}D'$; 若存在 $b\in{}D'$ 使得等号成立, 则 $D'=D$;

(iii) 若 $g:D\to\bb{C}$ 是单叶全纯函数, 则 $\rho(g(D),g(a))=\lv{}g'(a)\rv\rho(D,a)$, $\forall{}a\in{}D$.

## 11.3-19

设 $D\subset\bb{C}$ 是以 Jordan 闭曲线为边界的单连通区域. 若 $f$ 和 $g$ 都是 $D$ 上的全纯函数而且满足: (i) $f$ 和 $g$ 均可连续延拓到边界 $\pa{}D$; (ii) $f$ 和 $g$ 均是 $D$ 到某一区域的共形等价映射; (iii) 存在三个不同的点 $z_{1},z_{2},z_{3}\in\pa{}D$ 使得 $f(z_{j})=g(z_{j})$, $j=1,2,3$. 证明: $f$ 和 $g$ 在 $D$ 上恒等并举例说明上述条件 (iii) 中的三个点不能减少成两个点.

## 12.3-1

寻找将区域 $\{0<\op{Im}z<\pi\}\setminus\{x+\fr{\pi}{2}i:x\le0\}$ 映成开单位圆盘的共形等价映射.

## 12.3-2

寻找共形等价映射将圆周 $\{\lv{}z\rv=1\}$ 和圆周 $\{\lv{}z-1\rv=\fr{5}{2}\}$ 所围成的区域映成标准圆环 (即内外边界为同心圆).

## 12.3-3

寻找将区域 $\{\op{Re}z>0\}\setminus\{\lv{}z-0.5\rv\le1\}$ 映成开单位圆盘的共形等价映射.
