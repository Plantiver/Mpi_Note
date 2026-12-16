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
$$
\phantom{`}
I=I_{1}+I_{2}
\phantom{`}
$$
En prenant la même intensité $I_{0}$ pour les deux
$$
\begin{align*}
I&=2I_{0}\left[ 2+\cos\left( \frac{2\pi}{\lambda_{1}}\delta \right)+\cos\left( \frac{2\pi}{\lambda_{2}}\delta \right) \right] &&\cr
&=4I_{0}\left[ 1+\cos\left( \frac{2\pi\delta}{2}\left( \frac{1}{l_{1}}+\frac{1}{l_{2}} \right) \right)+\cos\left( \frac{2\pi\delta}{2}\left( \frac{1}{l_{1}}-\frac{1}{l_{2}} \right) \right) \right] &&\cr
\end{align*}
$$
On pose $\lambda_{1}=\lambda_{m}+\Delta \lambda ,\;\lambda_{2}=\lambda_{m}-\Delta\lambda$, et on suppose $\Delta\lambda<<\lambda_{m}$
Donc
$$
\phantom{`}
\begin{cases}
\frac{1}{\lambda_{1}}+\frac{1}{\lambda_{2}}\simeq \frac{2}{\lambda_{m}} \\
\frac{1}{\lambda_{1}}-\frac{1}{\lambda_{2}}\simeq \frac{2\Delta\lambda}{\lambda_{1}\lambda_{2}}
\end{cases}
\phantom{`}
$$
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
$$
\phantom{`}
C(\delta)=\frac{I_{max,loc}-I_{min,loc}}{I_{max,loc}+I_{min,loc}}.
\phantom{`}
$$
Localement, l'intensité varie dans l'enveloppe:
$$
\phantom{`}
I_{\pm}=4I_{0}\left( 1\pm \cos\left( \frac{2\pi\Delta\lambda}{\lambda_{m}^{2}}\delta \right) \right)
\phantom{`}
$$
On a alors
$$
\begin{align*}
C(\delta)&=\cos\left( 2\pi \frac{\Delta\lambda}{\lambda_{m}}\delta \right)&&\cr
I(\delta)&=4I_{0}\left( 1+C(\delta)\cos\left( \frac{2\pi}{\lambda_{m}}\delta \right) \right)&&\cr
\end{align*}
$$
Le contraste s'annule quand on ne voit plus d'interférences, on parle de brouillage des franges.

**Raie spectrale élargie:**
Spontanément, les sources spectrales sont toujours de spectre élargie.
Cela provient de plusieurs effets: Dopler, Heisenberg.
En particulier
$$
\phantom{`}
\mathcal{E}=h\nu.
\phantom{`}
$$

On admet que l'élargissement spectral provient de l'inégalité d'Heisenberg (cf [[Phys - MQ1 - Approche ondulatoire de la mécanique quantique]])
$$
\phantom{`}
\Delta \mathcal{E}\Delta t=h.
\phantom{`}
$$
avec $\Delta t\simeq \tau$ la durée de vie du photon.

Mais donc, chaque sous partie du spectre est incohérente avec les autres sous-parties.
Une petite partie $\mathrm{d}\nu$ du spectre va créer une figure d'interférence
$$
\phantom{`}
\mathrm{d}L=A\left( 1+\cos\left( \frac{2\pi}{\lambda}\delta \right) \right)\mathrm{d}\nu.
\phantom{`}
$$
Deux $\mathrm{d}\nu$ différent sont incohérent, donc on ajoute simplement les contributions
$$
\phantom{`}
I=\int A\left( 1+\cos\left( \frac{2\pi}{\lambda}\delta \right) \right)\phi(\nu)\mathrm{d}\nu
\phantom{`}
$$
avec $\phi(\nu)$ l'amplitude du spectre en $\nu$.

Cette intégrale se calcule rarement, en générale on le fait numériquement au cas par cas.
On observe (cf fig 9, poly)

Donc, si $\delta$ est trop grand, il n'y a pas d'interférence, on parle de brouillage temporel.

On constate numériquement que le brouillage apparaît pour
$$
\phantom{`}
\delta_{c}=\frac{c}{\Delta \nu}.
\phantom{`}
$$
Cette limite est la longueur de cohérence
<!-- basicblock-start oid="Obs73ohZY7j9afbbdTzTshq8" -->
Def. longueur de cohérence du spectre::
$$
\phantom{`}
l_{c}\simeq \frac{c}{\Delta \nu}=c\tau.
\phantom{`}
$$
<!-- basicblock-end -->

Critère qualitatif
Joli schéma
Si les fréquence $\nu_{m}$ et $\nu_{m}+\frac{\Delta \nu}{2}$ sont en opposition de phase, on aura brouillage (admis).


$l_{c}$, c'est la longueur du photon.
Joli schéma
Pour avoir interférence, il faut que chaque photon interfère avec lui-même. Si $\delta>l_{c}$, ce ne sont pas les mêmes photons au point $M$, alors il y a brouillage.

Quelques ordres de grandeurs

|                                                    | $\nu$  | $l_{c}$ |
| -------------------------------------------------- | ------ | ------- |
| Raie rouge d'hydrogène                             | 70GHz  | 4mm     |
| Laser He-Ne multimode                              | 1.5GHz | 20cm    |
| Laser He-Ne monomode stabilisé sur une raide de I2 | 10kHz  | 30km    |
| Lumière blanche                                    |        | 1µm     |

cf image du poly
pour $\delta>\delta_{c}$, on observe du **blanc d'ordre supérieur**, car si l'on regarde son spectre, il est cannelé: certaines longueurs d'ondes sont absentes car sont en interférences destructives.

## 2 - La source de lumière spatialement étendue: cohérence spatiale
Prenons une source étendu
Joli schema

Chaque point de la source émet des photons différents !
Donc les rayons issus de 2 points différents sont incohérent.
Prenons une source de type porte.
$$
\phantom{`}
\mathrm{d}I=A\left( 1+\cos\left( \frac{2\pi}{\lambda}\delta_{x} \right) \right)\mathrm{d}X.
\phantom{`}
$$
avec
$$
\phantom{`}
\delta_{x}=\frac{ax}{D}+\delta_{\text{avant}}
\phantom{`}
$$
Par symétrie de la figure, on a
$$
\phantom{`}
\delta_{\text{avant}}=\frac{aX}{l}
\phantom{`}
$$
Et donc
$$
\begin{align*}
I&=\int_{b}^{b} A\left( 1+\cos\left( \frac{2\pi}{\lambda}\left( \frac{ax}{D}+\frac{aX}{l} \right) \right) \right)\mathrm{d}X&&\cr
&=Ab+A\left[ \frac{\lambda l}{2\pi a}\sin\left( \frac{2\pi}{\lambda}\left( \frac{ax}{D}+\frac{aX}{l} \right) \right) \right]_{-\frac{b}{2}}^{b/2}&&\cr
&=Ab+\frac{A\lambda l}{\pi a}\sin\left( \frac{\pi ab}{\lambda l} \right)\cos\left( \frac{2\pi ax}{\lambda D} \right)&&\cr
&=\underbrace{ I_{0} }_{ Ab }\left[ 1+\frac{\lambda l}{\pi ab}\sin\left( \frac{\pi ab}{\lambda l} \right)\cos\left( \frac{2\pi ax}{\lambda D} \right) \right] &&\cr
&=I_{0}\left[ 1+\underbrace{ C }_{ \mathrm{sinc}\left( \frac{\pi ab}{\lambda l} \right) }\cos\left( \frac{2\pi ax}{\lambda D} \right) \right] &&\cr
\end{align*}
$$
avec $C$ le contraste.

Si $C$ est petit, on ne voit pas bien la différence entre les maximums et les minimums, il y a brouillage complet dans la figure d'interférence.

Le première interférence intervient pour
$$
\phantom{`}
ab=\lambda l
\phantom{`}
$$
**Critère qualitatif:**
...


Si $C<0$, la luminosité est bien + faible et le contraste est inversé.
