---
deck: phys
---

# I - Les trous d'Young
## 1 - Présentation

Il s'agit d'un dispositif à deux trous de rayon $r$.
Par diffraction, on observe un cone d'angle de demi-ouverture $\sin\theta \sim \frac{\lambda}{2r}$

On observe un champ d'interférence dans le recouvrement.
C'est un dispositif interférentiel à division du front d'onde.
On extrait des rayons différents d'un même faisceau lumineux.

On observe des interférences de partout dans le champs d'interférence, on dit qu'elle sont délocalisées.

**Rq:**
On a les trous d'Young, et les fentes d'Young.
Pour les fentes, on observe une invariance par translation verticale, alors que pour les trous, on observe une diffraction circulaire.

## 2 - Expression de l'intensité lumineuse

> [!note]- Les trous d'Young
> ![[Phys - Démo - Les trous d'Young]]

## 3 - Le montage de Fraunhoffer

> [!note]- Le montage de Fraunhoffer
> ![[Phys - Démo - Le montage de Faunhoffer]]

# II - Du dispositif modèle au dispositif réel
## 1 - La source de lumière spectralement étendue: la cohérence temporelle
**Doublet Monochromatique:**
Prenons deux sources au même endroit de longueurs d'ondes $\lambda_{1}$ et $\lambda_{2}$.
Les rayons sont donc incohérent donc
$$\phantom{`}
I=I_{1}+I_{2}
\phantom{`}$$
En prenant la même intensité $I_{0}$ pour les deux
$$
\begin{align*}
I&=2I_{0}\left[ 2+\cos\left( \frac{2\pi}{\lambda_{1}}\delta \right)+\cos\left( \frac{2\pi}{\lambda_{2}}\delta \right) \right] &&\cr
&=4I_{0}\left[ 1+\cos\left( \frac{2\pi\delta}{2}\left( \frac{1}{l_{1}}+\frac{1}{l_{2}} \right) \right)+\cos\left( \frac{2\pi\delta}{2}\left( \frac{1}{l_{1}}-\frac{1}{l_{2}} \right) \right) \right] &&\cr
\end{align*}
$$
On pose $\lambda_{1}=\lambda_{m}+\Delta \lambda ,\;\lambda_{2}=\lambda_{m}-\Delta\lambda$, et on suppose $\Delta\lambda<<\lambda_{m}$
Donc
$$\phantom{`}
\begin{cases}
\frac{1}{\lambda_{1}}+\frac{1}{\lambda_{2}}\simeq \frac{2}{\lambda_{m}} \\
\frac{1}{\lambda_{1}}-\frac{1}{\lambda_{2}}\simeq \frac{2\Delta\lambda}{\lambda_{1}\lambda_{2}}
\end{cases}
\phantom{`}$$
Et donc
$$
\begin{align*}
I&=4I_{0}\left[ 1+\cos\left( 2\pi  \frac{\Delta\lambda}{\lambda_{m}^{2}} \right)\cos\left( \frac{2\pi}{\lambda_{m}}\delta \right) \right] .&&\cr
\end{align*}
$$
On a $\frac{\lambda_{m}^{2}}{\Delta\lambda}>>\lambda_{m}$
donc $\cos\left( 2\pi  \frac{\Delta\lambda}{\lambda_{m}^{2}}\delta \right)$ varie très lentement par rapport à $\cos\left( \frac{2\pi}{\lambda_{m}}\delta \right)$.
La fonction "lente" est l'enveloppe de l'autre.

On observe des "battements" liées au fait que les deux $\lambda$ n'oscillent pas à la même vitesse.

Pleins de trucs, il faut que je note...

On définit le contraste local comme, autour d'un point
$$\phantom{`}
C(\delta)=\frac{I_{max,loc}-I_{min,loc}}{I_{max,loc}+I_{min,loc}}.
\phantom{`}$$
Localement, l'intensité varie dans l'enveloppe:
$$\phantom{`}
I_{\pm}=4I_{0}
\phantom{`}\left( 1\pm \cos\left( \frac{2\pi\Delta\lambda}{\lambda_{m}^{2}}\delta \right) \right)$$
On a alors
$$
\begin{align*}
C(\delta)&=\cos\left( 2\pi \frac{\Delta\lambda}{\lambda_{m}}\delta \right)&&\cr
I(\delta)&=4I_{0}\left( 1+C(\delta)\cos\left( \frac{2\pi}{\lambda_{m}}\delta \right) \right)&&\cr
\end{align*}
$$
Le contraste s'annule quand on ne voit plus d'interférences, on parle de brouillage des franges.

$$\phantom{`}
\iff
\phantom{`}$$
