---
deck: math
---

<!-- basicblock-start oid="ObsdNZyJB8O8lijFV2l3w4cX" -->
Def. convergence simple::
$$
\forall t\in \mathcal{D}_{com},\;(f_{n}(t))\underset{n}{\to}\varphi(t).
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="Obsq04QSr9tVqGEj1z7GgOsl" -->
Def. convergence uniforme::
$$
\mathrm{sup}_{D}\|f-f_{n}\|\underset{n}{\to}0.
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="Obsr4PiqFBgpiRZ2slxsR1oO" -->
Prop. CS de CVS::
$$
\text{CVU}\;\implies\;\text{CVS}.
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsUc7gnOsdoTCjy5YFmzHmq" -->
Prop. caractérisation epsilonesque de la convergence uniforme::
$$
\forall\varepsilon>0,\;\exists n_{0}\in \mathbb{N},\;\forall n>n_{0},\;\forall t\in D,\;\|f(t)-f_{n}(t)\|\leq \varepsilon.
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="Obsnl59i3uWBEmCwmyqcE4d4" -->
Th. double limite::
$$
\begin{cases}
f_{n}(t)\underset{ t\to a }{ \to }l_{n}\in E \\
(f_{n}(t))\underset{ CVU }{ \to } l(t)
\end{cases}\;\implies\;\lim_{ n } l_{n}=\lim_{ t \to a }l(t). 
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="Obs5YpqOoM9uVANHlkHXEcTD" -->
Th. continuité par CVU::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}(D) \\
(f_{n})\underset{ CVU }{ \to }f
\end{cases}\;\implies\;f\in \mathcal{C}^{0}(D).
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsS0ZfOIpLlXuYDtjm7ZhpV" -->
Th. intégration de CVU::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}(D) \\
(f_{n})\underset{ CVU }{ \to }f
\end{cases}\;\implies\;F_{n}\underset{ CVU }{ \to }F.
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsXOuzUjZGcldRpclgjSgr2" -->
Th. interversion limite intégrale::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}([a,b]) \\
(f_{n})\underset{ CVU }{ \to }f
\end{cases}\;\implies\;\lim_{ n } \int_{a}^{b}f_{n}=\int_{a}^{b}f.
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="Obs1ExX396q6mCSVNL4ojms0" -->
Th. CVU des classes de régularité::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{p}(D) \\
\forall k\in[0;p-1],\;(f_{n}^{(k)})\text{ CVS} \\
(f_{n}^{(p)})\underset{ CVU }{ \to }g
\end{cases}\;\implies\;\begin{cases}
(f_{n})\to f\in \mathcal{C}^{p}(D) \\
f^{(p)}=g
\end{cases}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsbtocaSsCNokCuBtgkFtvb" -->
Def. CVS d'une série de fonction::
$$
\forall t\in D,\;\sum f_{n}(t)<+\infty.
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsVXh0uwQm9EX15Js9OcBDB" -->
Def. CVU d'une série de fonction::
$$
\left( \sum_{k=0}^{n} f_{k} \right)\underset{ CVU }{ \to }S.
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsxGZkZuTxC37bzNaxlfliW" -->
Def. CVN d'une série de fonction::
$$
\sum \underset{ t\in D }{ \mathrm{sup} }\|f_{n}(t)\|\text{ CV}.
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsSMKrZ9zShaS5iO4s1US6p" -->
Th. interconnection des CV::
$$
\begin{array}{ccc}
& & \boxed{\sum f_{n} \text{ CVU}} \\
 & \nearrow & & \searrow \\
\boxed{\sum f_{n}\text{ CVN}} &  & &  & \boxed{\sum f_{n}\text{ CV}} \\
 & \searrow &  & \nearrow \\
 &  & \boxed{\sum f_{n}\text{ CVA}}
\end{array}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="Obs6CXbKHE6nIV1nWOXk8cHX" -->
Th. double limite pour les séries::
$$
\begin{cases}
f_{n}(t)\underset{ t\to a }{ \to }l_{n}\in E \\
\left( \sum f_{n} \right)\underset{ CVU }{ \to } S(t)
\end{cases}\;\implies\;\begin{cases}
\sum l_{n}\text{ CV}\\
\lim_{ t \to a }\sum l(t)=\sum l_{n}
\end{cases}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsVTdjeohFxy7QEcyeW4fPr" -->
Th. continuité par CVU pour les séries::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}(D) \\
\left( \sum f_{n} \right)\underset{ CVU }{ \to }S
\end{cases}\;\implies\;S\in \mathcal{C}^{0}(D).
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObstFhdGI7RBivEa0eg8aDDJ" -->
Th. CVU des classes de régularité pour les séries::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{p}(D) \\
\forall k\in[0;p-1],\;\left( \sum f_{n}^{(k)} \right)\text{ CVS} \\
\left( \sum f_{n}^{(p)} \right)\underset{ CVU }{ \to }\tilde{S}
\end{cases}\;\implies\;\begin{cases}
\left( \sum f_{n} \right)\to S\in \mathcal{C}^{p}(D) \\
S^{(p)}=\tilde{S}
\end{cases}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsdhugagLYIkmfPnfdeIdR2" -->
Th. interversion série intégrale::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}([a,b]) \\
\left( \sum f_{n} \right)\underset{ CVU }{ \to }S
\end{cases}\;\implies\;\sum\int_{a}^{b}f_{n}=\int_{a}^{b}S.
$$
<!-- basicblock-end -->

| Suite                  | Série |
| ---------------------- | ----- |
| Th. double limite      | Same  |
| Continuité             | Same  |
| Classe de régularité   | Same  |
| Interversion intégrale | Same  |

<!-- basicblock-start oid="ObsbSxsZ8b75To1qEES7GtOn" -->
Th. intégration terme à terme::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}_{(m)}(J) \\
\sum f_{n}\underset{ CVS }{ \to }S\in \mathcal{C}^{0}_{(m)}(J) \\
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{L}^{1}(J) \\
\sum \int_{J}|f_{n}|<+\infty
\end{cases}\;\implies\;\begin{cases}
S\in \mathcal{L}^{1}(J) \\
\int_{J}S =\sum \int_{J}f_{n}
\end{cases}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="Obs9EnR1p5A8s5PHXbUqH2th" -->
Th. intégration terme à terme par CVD::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}_{(m)}(J) \\
\sum f_{n}\underset{ CVS }{ \to }S\in \mathcal{C}^{0}_{(m)}(J) \\
\exists\varphi \in \mathcal{L}^{1}(J),\;\forall (n,t)\in \mathbb{N}\times J,\;|\sum_{k=0}^{n}f_{n}(t)|\leq\varphi(t)
\end{cases}\;\implies\;\begin{cases}
S\in \mathcal{L}^{1}(J) \\
\int_{J}S =\sum \int_{J}f_{n}
\end{cases}
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="ObsrA7mlzNKjgGSzR3DrqLA2" -->
Th. approximation uniforme de fonction::
- Par des fonctions en escalier si elle est $\mathcal{C}^{0}_{(m)}$
- Par des polynômes si elle est $\mathcal{C}^{0}$.
<!-- basicblock-end -->
