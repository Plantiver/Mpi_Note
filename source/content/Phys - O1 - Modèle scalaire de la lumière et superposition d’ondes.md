---
deck: phys
---
# I - Propagation dans l'approximation de l'optique géométrique
## 1 - Rappels
- Rayonnement électromagnétique
Spectre:
https://fr.wikipedia.org/wiki/Spectre_%C3%A9lectromagn%C3%A9tique

On travaille dans le spectre du visible, ou proche.

Rappels
$$
c=\lambda f
$$
Avec nos conditions de travaille, $f$ est très grand.

<!-- basicblock-start oid="Obs0PwRTyZ7PtTJLBkdEXYiX" -->
Def. indice optique d'un milieu::
$$
n_{m}=\frac{c}{c_{m}}.
$$
<!-- basicblock-end -->
Ainsi, dans le vide, $n=1$, sinon $n>1$.

Ordre de grandeur

| Milieu | n       |
| ------ | ------- |
| Air    | 1       |
| Eau    | 1.3     |
| Verre  | 1.5-1.8 |

Conséquence sur les longueurs d'ondes:
Quelque soit le milieu, $f$ ne varie, c'est donc la longueur d'onde change.
C'est la fréquence qui impose la couleur.
$$
\lambda_{m}=\frac{\lambda_{vide}}{n}.
$$

## 2 - La vibration lumineuse

La lumière est une onde électromagnétique, c'est à dire un champs $(\overrightarrow{E},\overrightarrow{B})$ qui se propage.
L'énergie est portée par le vecteur de Poynting (cf [[Phys - EM5 - Le champ électromagnétique]])
$$
\overrightarrow{\Pi}=\frac{\overrightarrow{E}\wedge \overrightarrow{B}}{\mu_{0}}
$$
Il se met sous la forme
$$
<\overrightarrow{\prod}>=K\cdot <s(t,x)^{2}>\cdot \overrightarrow{u}.
$$
On définit l'éclairement (ou intensité lumineuse) $I$ comme la puissance surfacique portée par le champ électromagnétique (en $W\cdot m^{-2}$).

Cet éclairement est proportionnel à $E^{2}(t,x)$.
On peut négliger les aspects vectoriels de la lumière dans le cadre du modèle scalaire, dans lequel $E(t,x)\propto s(t,M)=a(M)\cos(\omega t+\varphi(M))$, la vibration lumineuse.

<!-- basicblock-start oid="Obs7EOvS9dcC3N9zcDWIvt9Y" -->
Def. vibration lumineuse::
$$
s(t,M)=a(M)\cos(\omega t+\varphi(M)).
$$
<!-- basicblock-end -->
avec
- $a(M)$ l'amplitude au point $M$
- $\omega$ la pulsation du champ
- $\varphi(M)$ la phase en $M$.

On note souvent, en complexe
$$
\begin{align*}
\underline{s}(t,M)&=a(M)e^{i(\omega t+\varphi(M))}&&\cr
&=\underline{a}(M)e^{i\omega t}.&&\cr
\end{align*}
$$
Rq:
$s$ n'a pas toujours la même dimension, ce sera $K$ qui l'imposera.

## 3 - Le chemin optique

Soit un chemin $\gamma$ avec $S$ la source et $M$ quelconque.
Que vaut $\varphi(M)$ ?
On note $\varphi(S)$ la phase à l'origine au point source (supposée connue).
Alors, la phase en $M$ correspond à celle au point $S$
... #todo 
$\varphi(M)=\varphi(S)-\omega \tau$

On définit le chemin optique
<!-- basicblock-start oid="ObsQoEXiv88YAq3GN6BUTxpQ" -->
Def. chemin optique::
$$
(SM)=\int_{\gamma}n\mathrm{d}l.
$$
<!-- basicblock-end -->

Alors
$$
\omega \tau=\frac{2\pi}{\lambda}(SM).
$$

Dans un milieu homogène, $n$ est constant, donc
$$
\omega \tau=\frac{2\pi}{\lambda}nSM.
$$
<!-- basicblock-start oid="ObsQOgw37ikPGhcc4rP7YeHi" -->
Prop. différence de phase entre deux points::
$$
\varphi(M)=\varphi(S)-\frac{2\pi}{\lambda}(SM).
$$
<!-- basicblock-end -->

$(SM)$ est la distance parcourue par la lumière dans le vide pendant le temps de propagation.

###### Onde sphérique ou plane
plaçons nous dans un milieu homogène
En sphérique, et en planaire, calculs de la puissance...

<!-- basicblock-start oid="ObsuZcMdimOOvPOktgzJut4p" -->
Prop. vibration lumineuse en sphérique::
$$
s=\frac{K}{r}\cos\left( \omega t+\varphi(S)-\frac{2\pi}{\lambda}(SM) \right).
$$
<!-- basicblock-end -->

<!-- basicblock-start oid="Obssph2n89A6e3rrV6qv5gj2" -->
Prop. vibration lumineuse d'une onde plane::
$$
s=a_{0}\cos\left( \omega t+\varphi(S)-\frac{2\pi}{\lambda}(SM) \right).
$$
<!-- basicblock-end -->

Rq importante:
On prendra toujours $\varphi(S)=0$, car on peut décider du début de l'expérience, ça simplifie les calculs.

##### Les surfaces d'ondes

Une surface d'ondes est une surface tel que tout point aient le même chemin optique.
#todo Def.
On parle de surface équiphase.

Pour une onde sphérique, les surfaces sont les sphères.
Pour une onde planes, se sont les plans.

Une source placée au point focale objet d'une lentille, on transforme une onde sphérique en onde plane, dans les conditions de Gauss.
On peut faire la même chose dans l'autre sens.
##### Les conditions de Gauss
- Angles faible
- Rayon proche de l'axe optique.

## 4 - Le théorème de Malus

Rappels sur l'optique géométrique:
<!-- basicblock-start oid="Obsox9MMiEkHRtUTK8K2cgOB" -->
Def. modèle de l'optique géométrique::
- En milieu homogène, les rayons se propagent en lignes droites
- Les rayons sont indépendants
- Principe du retour inverse.
<!-- basicblock-end -->

Des trois, la seule qui est fausse est la deuxième.

<!-- basicblock-start oid="Obsirw2TqSJOH3ZzLD4z1niA" -->
Def. principe du retour inverse::
- Si on inverse source et point d'observation, la lumière suit le même trajet.
<!-- basicblock-end -->

Donc $(SM)=(MS)$.

![[Phys - Formule#Théorème de Malus]]

Application aux lentilles minimal:
#todo 

En faisant tendre l'égalité $(SM)=C$ vers $S'$, on obtient
- Quelques soit le rayon, $(SS')=C$.

Rq
L'image géométrique se forment au centre des surfaces d'ondes.
C'est vrai parce que les lentilles ont une épaisseur.

## 5 - Les récepteurs de lumière et l'intensité lumineuse

Temps de réponse
- de l’œil $\sim 50ms$
- meilleur caméra $\sim 10^{6}image\cdot s^{-1}$
Aujourd'hui, il est impossible de distinguer les fréquences optiques, on observe uniquement une moyenne temporelle.

Donc
<!-- basicblock-start oid="ObsPpntTJvTv87sqkzq4XoLp" -->
Def. intensité lumineuse::
$$
I(M)=K<s^{2}(M,T)>
$$
<!-- basicblock-end -->

Donc, avec notre définition
$$
<s^{2}>=\frac{1}{2}a(M)^{2}
$$
On peut aussi retenir
$$
<s^{2}> =\frac{1}{2}\underline{s}\underline{s}^{\star}.
$$



