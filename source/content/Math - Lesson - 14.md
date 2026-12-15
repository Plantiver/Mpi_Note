---
deck: math
---

<!-- basicblock-start -->
Def. base orthonormale directe::
$$
\phantom{`}
\mathcal{M}_{\mathscr{C}}(\mathscr{B})=1.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start -->
Def. adjoint d'un endomorphisme::
$$
\phantom{`}
\forall(x,y)\in E^{2},\;<u(x):y> =<x:u^{\star}(y)>.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start -->
Prop. adjoint d'un endomorphisme::
- $(u\to u^{\star})$ est une symétrie
- $(u\circ v)^{\star}=v^{\star}\circ u^{\star}$
- $\cdot ^{\star}\circ\cdot ^{-1}=\cdot ^{-1}\circ\cdot ^{\star}$.
<!-- basicblock-end -->

<!-- basicblock-start -->
Th. stabilité par l'adjoint::
$$
\phantom{`}
u(F)\subset F\implies u^{\star}(F^{\bot})\subset F^{\bot}.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start -->
Def. matrice orthogonale::
- $MM^{T}=I_{n}$
- $(C_{i})$ est une BON.
<!-- basicblock-end -->

<!-- basicblock-start -->
Prop. matrices orthonormales::
- $M\in \mathcal{GL}_{n}(\mathbb{R})$
- $M^{-1}=M^{T}$
- $M^{-1}\in \mathcal{O}_{n}(\mathbb{R})$
- $\det M=\pm1$
- $\forall X,\;\|MX\|=\|X\|$
- $\left| [M]_{i,j} \right|\leq 1$
- $\mathrm{Sp}M\subset \mathrm{Set}( -1;1 )$.
<!-- basicblock-end -->

<!-- basicblock-start -->
Def. matrice spéciale orthogonale::
$$
\phantom{`}
\begin{cases}
M\in \mathcal{O}_{n}(\mathbb{R}) \\
\det M=1.
\end{cases}
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start -->
Def. caractérisation des isométries::
- $\forall x \in E,\;\|u(x)\|=\|x\|$
- $\forall (x,y)\in E^{2},\;<u(x):u(y)> =<x:y>$
- $(e_{i})$ BON $\implies (u(e_{i}))$ BON
- $\mathcal{M}_{\mathscr{Bon}}(u)\in \mathcal{O}_{n}(\mathbb{R})$
- $u^{\star}=u^{-1}$.
<!-- basicblock-end -->

<!-- basicblock-start -->
Prop. isométrie::
- $u\in \mathcal{GL}(E)$
- $u^{-1}\in \mathcal{O}(E)$
- $\det u=\pm1$
- $\mathrm{Sp}u\subset \mathrm{Set}( -1;1 )$.
<!-- basicblock-end -->

<!-- basicblock-start -->
Th. groupe (spéciale) orthogonale et des isométrie::
$$
\phantom{`}
\begin{cases}
(\mathcal{SO}_{n}(\mathbb{R}),\times) & < & (\mathcal{O}_{n}(\mathbb{R}),\times) & < & (\mathcal{GL}_{n}(\mathbb{R}),\times) \\
(\mathcal{SO}(E),\times) & < & (\mathcal{O}(E),\times) & < & (\mathcal{GL}(E),\times)
\end{cases}
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start -->
Th. matrice orthogonale d'ordre 2::
- $M=R_{\theta}=\begin{pmatrix}\cos\theta & -\sin\theta \\  \sin\theta & \cos\theta\end{pmatrix}$ si $\det M=1$
- $M=\begin{pmatrix}\cos\theta & \sin\theta \\  \sin\theta & -\cos\theta\end{pmatrix}$ si $\det M=-1$.
<!-- basicblock-end -->

<!-- basicblock-start -->
Th. réduction des isométries::
$$
\phantom{`}
\mathcal{M}_{\mathscr{Bon}}(u)=\begin{pmatrix}
I_{p} \\
 & -I_{q} \\
 &  & R_{\theta_{1}} \\
 &  &  & \ddots \\
 &  &  &  & R_{\theta_{r}}
\end{pmatrix},\;p+q+2r=n.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start -->
Th. rotation en dimension 3::
$$
\phantom{`}
M\sim_{\bot} \begin{pmatrix}
1 & 0 & 0 \\
0 & \cos\theta & -\sin\theta \\
0 & \sin\theta & \cos\theta
\end{pmatrix}
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start -->
Def. endomorphisme autoadjoint::
$$
\phantom{`}
u=u^{\star}.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start -->
Th. polynôme caractéristique d'un endomorphisme autoadjoint::
$$
\phantom{`}
\chi_{u}=\prod(X-\lambda_{i})^{m_{i}}.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start -->
Th. spectrale endomorphisme::
$$
\phantom{`}
u\text{ autoadjoint}\iff E=\overset{ \bot }{ \bigoplus }E_{\mu}(u)\iff \exists \mathscr{B}\begin{cases}
BON \\
\text{de vecteur propre de }u
\end{cases}
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start -->
Th. décomposition spectrale dans une base propre::
$$
\phantom{`}
x=\sum_{i=1}^{n} x_{i}e_{i}\implies u(x)=\sum_{i=1}^{n} \lambda_{i}x_{i}e_{i}.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start -->
Th. caractérisation des projecteurs orthogonaux::
$$
\phantom{`}
E_{1}(p)\bot E_{0}(p)\iff p^{\star}=p.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start -->
Def. autoadjoint positif::
- $\mathrm{Sp}u\in \mathbb{R}_{+}$
- $\forall x \in E,\;<x:u(x)>\geq0$.
<!-- basicblock-end -->

<!-- basicblock-start -->
Def. autoadjoint défini positif::
- $\mathrm{Sp}u\in \mathbb{R}_{+}^{\star}$
- $\forall x \in E,\;<x:u(x)>>0$.
<!-- basicblock-end -->








