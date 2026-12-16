---
deck: math
---

<!-- basicblock-start oid="ObsD1Bwb9ePo7QXKxbancJfx" -->
Def. base orthonormale directe::
$$
\phantom{`}
\mathcal{M}_{\mathscr{C} }(\mathscr{B})=1.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="Obsp1IqHWv0TJLsbO9PthOyU" -->
Def. adjoint d'un endomorphisme::
$$
\phantom{`}
\forall(x,y)\in E^{2},\;<u(x):y> =<x:u^{\star}(y)>.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="Obs46493Dxv9vCimv5rmXzWc" -->
Prop. adjoint d'un endomorphisme::
- $(u\to u^{\star})$ est une symétrie
- $(u\circ v)^{\star}=v^{\star}\circ u^{\star}$
- $\cdot ^{\star}\circ\cdot ^{-1}=\cdot ^{-1}\circ\cdot ^{\star}$.
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsNS638wtnEbUpw65VksZfS" -->
Th. stabilité par l'adjoint::
$$
\phantom{`}
u(F)\subset F\implies u^{\star}(F^{\bot})\subset F^{\bot}.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObspTUEFOeoWGR7hDoz7FE7M" -->
Def. matrice orthogonale::
- $MM^{T}=I_{n}$
- $(C_{i})$ est une BON.
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsXOjzhEcn9bFzlSd60Mzty" -->
Prop. matrices orthonormales::
- $M\in \mathcal{GL}_{n}(\mathbb{R})$
- $M^{-1}=M^{T}$
- $M^{-1}\in \mathcal{O}_{n}(\mathbb{R})$
- $\det M=\pm1$
- $\forall X,\;\|MX\|=\|X\|$
- $\left| [M]_{i,j} \right|\leq 1$
- $\mathrm{Sp}M\subset \mathrm{Set}( -1;1 )$.
<!-- basicblock-end -->

<!-- basicblock-start oid="Obs7TBaLWlUwTz2IsX4nTiaq" -->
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

<!-- basicblock-start oid="ObsqpDxhZP0o7B0cgeffntlP" -->
Def. caractérisation des isométries::
- $\forall x \in E,\;\|u(x)\|=\|x\|$
- $\forall (x,y)\in E^{2},\;<u(x):u(y)> =<x:y>$
- $(e_{i})$ BON $\implies (u(e_{i}))$ BON
- $\mathcal{M}_{\mathscr{Bon} }(u)\in \mathcal{O}_{n}(\mathbb{R})$
- $u^{\star}=u^{-1}$.
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsLPiEB0q0ClQoNMqYwxo98" -->
Prop. isométrie::
- $u\in \mathcal{GL}(E)$
- $u^{-1}\in \mathcal{O}(E)$
- $\det u=\pm1$
- $\mathrm{Sp}u\subset \mathrm{Set}( -1;1 )$.
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsOXDXgpZKBlSuzyJ2bunwE" -->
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

<!-- basicblock-start oid="ObsWPGBYI3jOhaxXGLFkcNe8" -->
Th. matrice orthogonale d'ordre 2::
- $M=R_{\theta}=\begin{pmatrix}\cos\theta & -\sin\theta \\  \sin\theta & \cos\theta\end{pmatrix}$ si $\det M=1$
- $M=\begin{pmatrix}\cos\theta & \sin\theta \\  \sin\theta & -\cos\theta\end{pmatrix}$ si $\det M=-1$.
<!-- basicblock-end -->

<!-- basicblock-start oid="Obs6bCC8NRCaRefqrvUxlPSH" -->
Th. réduction des isométries::
$$
\phantom{`}
\mathcal{M}_{\mathscr{Bon} }(u)=\begin{pmatrix}
I_{p} \\
 & -I_{q} \\
 &  & R_{\theta_{1} } \\
 &  &  & \ddots \\
 &  &  &  & R_{\theta_{r} }
\end{pmatrix},\;p+q+2r=n.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsVR8lHM2xGKFI8R4lDgBkf" -->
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

<!-- basicblock-start oid="ObskG2W21MPHt8Kbe1zSEMa1" -->
Def. endomorphisme autoadjoint::
$$
\phantom{`}
u=u^{\star}.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsNYlFaPhjN4YMx4eatWHNP" -->
Th. polynôme caractéristique d'un endomorphisme autoadjoint::
$$
\phantom{`}
\chi_{u}=\prod(X-\lambda_{i})^{m_{i} }.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsrHMUmNqJkBTEQlUQ3FBWT" -->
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

<!-- basicblock-start oid="ObscLwTKxhE30Im1YTaybb9f" -->
Th. décomposition spectrale dans une base propre::
$$
\phantom{`}
x=\sum_{i=1}^{n} x_{i}e_{i}\implies u(x)=\sum_{i=1}^{n} \lambda_{i}x_{i}e_{i}.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsxRoPl24SvVif4sdDFGZK1" -->
Th. caractérisation des projecteurs orthogonaux::
$$
\phantom{`}
E_{1}(p)\bot E_{0}(p)\iff p^{\star}=p.
\phantom{`}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="Obs6Nv46wVEMmem4zhUKVyjj" -->
Def. autoadjoint positif::
- $\mathrm{Sp}u\in \mathbb{R}_{+}$
- $\forall x \in E,\;<x:u(x)>\geq0$.
<!-- basicblock-end -->

<!-- basicblock-start oid="Obs6ApzkuCYH8wNimZMDrBtF" -->
Def. autoadjoint défini positif::
- $\mathrm{Sp}u\in \mathbb{R}_{+}^{\star}$
- $\forall x \in E,\;<x:u(x)>>0$.
<!-- basicblock-end -->








