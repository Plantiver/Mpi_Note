---
deck: phys
---
# Énoncé
Calculer le différence de marche et le rayon des anneaux.
# Idée
Connaitre le schéma, et refaire les calculs.
# Démo
![[Pasted image 20261218104245.png]]
[Source Image.](https://mchampion.fr/cours/O3%20-%20Michelson.pdf)
Immédiatement, par le théorème de Malus
$$
\begin{align*}
\delta&=(HS_{0}')&&\cr
&=2e\cos i.&&\cr
\end{align*}
$$
Il est important de retenir que la distance $S_{0}S_{0}'=2e$.

On cherche maintenant $R$.
On est dans les conditions de Gauss donc
$$
\phantom{`}
\begin{cases}
\sin i & =i \\
\cos i & =1-\frac{i^{2}}{2}
\end{cases}
\phantom{`}
$$
Donc
$$
\phantom{`}
i=\frac{R}{f'}.
\phantom{`}
$$
D'où
$$
\phantom{`}
\delta=2e\left( 1-\frac{1}{2}\left( \frac{R}{f'} \right)^{2} \right).
\phantom{`}
$$
Pour $i=0$, on notera et introduira
$$
\phantom{`}
\delta_{0}=2e=k_{0}\lambda
\phantom{`}
$$
avec $k_{0}\in \mathbb{R}$ l'ordre d'interférence en au centre.
De même, en $M$, avec $k$ l'ordre d'interférence
$$
\phantom{`}
\delta=k\lambda
\phantom{`}
$$
Pour une frange brillante, $k\in \mathbb{Z}$:
$$
\begin{align*}
k\lambda&=k_{0}\lambda-e\left( \frac{R}{f'} \right)^{2}&&\cr
e\left( \frac{R}{f'} \right)^{2}&=(k_{0}-k)\lambda.&&\cr
\end{align*}
$$
Pour simplifier, on prendra $k_{0}$ entier, on notera alors $p=k_{0}-k$, le numéro de l'anneau que l'on observe.
Ainsi,
$$
\phantom{`}
\boxed{R_{p}=f'\sqrt{ \frac{p\lambda}{e} }}
\phantom{`}
$$
# Conséquence

