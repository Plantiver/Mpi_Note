---
deck: math
---


On a plein de limite que l'on veut pouvoir inverser, et très souvent, on ne doit pas la découvrir pour l'inverser, on a juste besoin du bon théorème avec les bonnes hypothèses, je rassemble ici celle qui sont suffisantes dans chaque cas.

On ne travaillera en générale avec des limites dans $\mathbb{N}$, et donc de la convergence de fonction.

On notera $f: (x,t)\to f(x,t)$ ou $f_{n}(t)$ pour $x=n \in \mathbb{N}$.

# Limite et limite
### Th. double limite
<!-- basicblock-start oid="Obsnl59i3uWBEmCwmyqcE4d4" -->
Th. double limite::
$$
\begin{cases}
f_{n}(t)\underset{ t\to a }{ \to }l_{n}\in E \\
(f_{n}(t))\underset{ CVU }{ \to } l(t)
\end{cases}\;\implies\;\lim_{ n } l_{n}=\lim_{ t \to a }l(t). 
$$
<!-- basicblock-end -->

# Intégrale et limite
### Th. Intégrale/Limite convergence dominée
<!-- basicblock-start oid="ObsnyYz9yLQprE3ovX6SB3tW" -->
Th. convergence dominée::
- $\forall t\in J,\;f(x,t)\underset{ x\to a }{ \to }l(t)$
- $\forall x \in I,\;f(x,\cdot)\in \mathcal{C}^{0}_{m}(J)$
- $\forall (x,t)\in I\times J,\;|f(x,t)|\leq\varphi(t)\in \mathcal{L}^{1}(J)$
$$
l\in \mathcal{L}^{1}(J)\text{ et }\lim_{ x \to a } \int_{J}f(x,t)\mathrm{d}t=\int_{J}l(t)\mathrm{d}t.
$$
<!-- basicblock-end -->

### Intégrale/Limite sur un segment
<!-- basicblock-start oid="ObsXOuzUjZGcldRpclgjSgr2" -->
Th. interversion limite intégrale sur un segment::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}([a,b]) \\
(f_{n})\underset{ CVU }{ \to }f
\end{cases}\;\implies\;\lim_{ n } \int_{a}^{b}f_{n}=\int_{a}^{b}f.
$$
<!-- basicblock-end -->

# Intégrale et somme
Voir la jolie fiche

# Limite et somme





