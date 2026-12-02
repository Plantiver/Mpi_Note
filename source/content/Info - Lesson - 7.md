---
deck: info
---
# Déduction naturelle

<!-- basicblock-start oid="ObsGYiBKF4lCfd7ncBVwI4Ye" -->
Def. langage du premier ordre::
- $L=(V,C,F,R)$:
- $V$ est l'ensemble des symboles de variables
- $C$ est l'ensemble des symboles de constantes
- $F$ est l'ensemble des fonctions
- $R$ est l'ensemble des relations.
<!-- basicblock-end -->

<!-- basicblock-start oid="Obs5if1UXy4QjeIJfJ6Flg0e" -->
Def. termes::
- $\mathcal{T}$ définit inductivement par
- $x \in V$
- $c\in C$
- $(t_{i})\in \mathcal{T}^{n},\;f((t_{i}))\in \mathcal{T}$.
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsFPnUo3WFP9LAtzQfRLlSR" -->
Def. terme clos::
- Un terme qui ne contient pas de variables.
<!-- basicblock-end -->

<!-- basicblock-start oid="ObszkcQdQyTASEhQzfNp7y5K" -->
Def. formule atomique::
$$
\mathcal{Atom}=\mathrm{Set}( r((t_{i})),\;r\in R,\;(t_{i})\in \mathcal{T}^{n} ).
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsWPwWWNSI5pPf6WV8w51Eo" -->
Def. formule::
- $\mathscr{F}$ est défini inductivement par
- $\varphi \in \mathcal{Atom}\;\implies\;\varphi \in \mathscr{F}$
- $\varphi \in \mathscr{F}\;\implies\;\neg\varphi \in \mathscr{F}$
- $(\varphi_{1},\varphi_{2})\in \mathscr{F}^{2}\;\implies\;\begin{cases}\varphi_{1}\wedge\varphi_{2}\in \mathscr{F} \\  \varphi_{1}\vee\varphi_{2}\in \mathscr{F} \\  \varphi_{1}\to \varphi_{2}\in \mathscr{F}\end{cases}$
- $\varphi \in \mathscr{F},\;x \in V\;\implies\;\begin{cases}\forall x.\varphi \in \mathscr{F} \\  \exists x.\varphi \in \mathscr{F}\end{cases}$.
<!-- basicblock-end -->


Def. occurrence libre::
- #todo once I'll understand it a bit better

<!-- basicblock-start oid="ObsVAxlQORyPgxeu1uTuQ7G5" -->
Def. variable libre d'une formule::
$$
\exists x_{i}\in \mathcal{Occ}(x,\varphi),\;x_{i}\in \mathcal{L}(\varphi).
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsYj9c2cyUjvSAHaoOaf4Rs" -->
Def. substitution dans une formule::
$$
\sigma:V\dashrightarrow  T.
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsM1p1QM0NUBZYCdS5vRp5u" -->
Def. séquent::
$$
\Gamma \vdash\varphi ,\;\begin{cases}
\Gamma \in \mathscr{F}^{n} \\
\varphi \in \mathscr{F}
\end{cases}
$$
<!-- basicblock-end -->

Never Gonna Give You Up

#todo 