---
deck: phys
---
#todo Finish this

#todo Joli schema

En pratique, pour avoir des rayons incidents parallèles, on place notre source dans le foyer objet d'une lentille convergente.
À chaque trou, on observe un phénomène de diffraction.

On sélectionne certains rayons en mettant une lentille convergente derrière le réseau, et on regarde en un point $M$ donné.
Joli schema

Prenons deux rayons passant par des trous successifs ($T_{n}$ et $T_{n+1}$).
Joli Schema
On note $i$ l'angle incident, et $\theta$ l'angle sortant.
Alors
$$
\begin{align*}
\delta&=(SM)_{n+1}-(SM)_{n}&&\cr
&=\left[(ST_{n+1})-(ST_{n})\right]+\left[ (T_{n+1}M)-(T_{n}M) \right] &&\cr
\end{align*}
$$
Chaque terme seul est incalculable car l'on ne sait pas ce qui se passe en détail entre $S$ et $M$.

Posons $H$, le projeté orthogonal de $T_{n}$ sur le rayon $n+1$.
Comme ces deux rayons sont parallèles, $T_{n}H$ est orthogonal aux deux rayons.
C'est un front d'onde.
Par le théorème de Malus
$$
\phantom{`}
(SH)=(ST_{n})
\phantom{`}
$$
Ainsi
$$
\phantom{`}
(ST_{n+1})-(ST_{n})=(HT_{n+1})=na\sin i.
\phantom{`}
$$
De l'autre coté, il y a diffraction, donc on ne peut pas appliquer Malus directement.
Mais, supposons qu'une source soit présente en $M$.
Par principe de retour inverse
$$
\begin{align*}
(T_{n+1}M)&=(MT_{n+1})&&\cr
(T_{n}M)&=(MT_{n}).&&\cr
\end{align*}
$$
Posons $K$ le projeté orthogonal de $T_{n+1}$ sur le rayon $n$.
Par les mêmes calculs que précédemment
$$
\phantom{`}
(T_{n+1}M)-(T_{n}M)=-na\sin\theta.
\phantom{`}
$$
On trouve donc
$$
\phantom{`}
\delta=na(\sin i-\sin\theta).
\phantom{`}
$$
Dans l'air, $n=1$, la condition d'interférence constructive devient
$$
\phantom{`}
k\lambda=a(\sin i-\sin\theta),\;k\in \mathbb{Z}.
\phantom{`}
$$
