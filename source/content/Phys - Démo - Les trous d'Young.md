---
deck: math
---

#todo Schéma
![[Pasted image 20261209081328.png]]

Au point $M(x,y)$, on observe deux rayons incidents passant chacun par un trou.
On doit calculer
$$
\begin{align*}
\delta&=(SM)_{2}-(SM)_{1}&&\cr
&=\left[ (ST_{2})-(ST_{1}) \right] +\left[ (T_{2}M)-(T_{1}M) \right] &&\cr
&=(T_{2}M)-(T_{1}M)&&\cr
\end{align*}
$$
!!!!!!!!!!!!!!!!!!!!!! On ne peut pas appliquer Malus !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
Car les deux rayons ne sont pas parallèles, donc on ne peut pas.

On veut calculer ces longueurs, on applique le théorème de Pythagore.

On obtient donc
$$
\begin{cases}
T_{1}M^{2}  & =D^{2}+\left( x-\frac{a}{2} \right)^{2}+y^{2} \\
T_{2}M^{2} & =D^{2}+\left( x+\frac{a}{2} \right)^{2}+y^{2}
\end{cases}
$$

On suppose $D>>x,y,a$, c'est vrai car la zone d'interférence n'est pas si grande.

Ainsi, en faisant un DL
$$
\begin{align*}
\delta&=n\left( \sqrt{ D^{2}+\left( x+\frac{a}{2} \right)^{2}+y^{2} }-\sqrt{ D^{2}+\left( x-\frac{a}{2} \right)^{2}+y^{2} } \right)&&\cr
&=nD\left( \sqrt{ 1+ \frac{\left( x+\frac{a}{2} \right)^{2}+y^{2}}{D^{2}} } -\sqrt{ 1+ \frac{\left( x-\frac{a}{2} \right)^{2}+y^{2}}{D^{2}} }\right)&&\cr
&=nD\left[ \left( 1+\frac{1}{2}\left( \left( \frac{x+\frac{a}{2}}{D} \right)^{2}+\left( \frac{y}{D} \right)^{2} \right) \right)-\left( 1+\frac{1}{2}\left( \left( \frac{x-\frac{a}{2}}{D} \right)^{2}+\left( \frac{y}{D} \right)^{2} \right) \right) \right] &&\cr
&=\frac{nD}{2}\left( \left( \frac{x+\frac{a}{2}}{D} \right)^{2}-\left( \frac{x-\frac{a}{2}}{D} \right)^{2} \right)&&\cr
&=\frac{nD}{2}\left( x+\frac{a}{2}+x-\frac{a}{2} \right)\left( x+\frac{a}{2}-\left( x-\frac{a}{2} \right) \right)&&\cr
&=\frac{nD}{2}\cdot2x\cdot a&&\cr
&=n\frac{ax}{D}&&\cr
\end{align*}
$$
Vu que $\delta$ est indépendant de $y$, on obtient quelque chose d'invariant par $y$, donc des franges verticales.

**Calcul de l'intensité lumineuse**
On suppose que les deux rayons portent la même intensité lumineuse.

Donc a la formule de Fresnel, avec $n=1$ car on est dans l'air:
$$
\begin{align*}
I&=2I_{0}\left( 1+\cos\left( \frac{2\pi}{\lambda}\delta \right) \right)&&\cr
&=2I_{0}\left( 1+\cos\left( \frac{2\pi ax}{\lambda D} \right) \right)&&\cr
\end{align*}
$$
Et donc, au centre, on obtient une luminosité maximale.

On appelle interfrange la distance entre deux points d'interférence constructives successifs.
$$
\phantom{`}
i=x_{p+1}-x_{p}
\phantom{`}
$$
Or
$$
\phantom{`}
\cos\left( \frac{2\pi}{\lambda} \frac{ax_{n}}{D} \right)=1\iff x_{n}=n\frac{\lambda D}{a},\;n\in \mathbb{Z}
\phantom{`}
$$
Et, on obtient donc
$$
\phantom{`}
i=\frac{\lambda D}{a}.
\phantom{`}
$$
