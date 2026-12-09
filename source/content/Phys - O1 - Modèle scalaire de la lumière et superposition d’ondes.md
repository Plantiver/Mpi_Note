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

# II - Émetteurs de lumière et superposition d'ondes
## 1 - Les sources de lumières

On distingues deux types de sources:
- Les sources primaires: thermique (corps noir), spectrale, laser
- Les sources secondaires, qui ne font que réfléchir la lumière

<!-- basicblock-start oid="ObsnsXqhRBbbfrnuAT4qmHUb" -->
Def. types de sources primaires::
- Thermique (corps noir)
- Spectrale
- Laser
<!-- basicblock-end -->

$$
\Delta\lambda_{thermique}>\Delta\lambda_{spectral}>\Delta\lambda_{laser}.
$$


Joli schema sur la longueur des spectres sources d'émission.
On retient
<!-- basicblock-start oid="ObsTMJoGLszQOOgNC0TN2VrP" -->
Prop. ordre des largeurs de spectres des sources d'émissions::
$$
\phantom{`}
\Delta\lambda_{thermique}>\Delta\lambda_{spectral}>\Delta\lambda_{laser}.
\phantom{`}
$$
<!-- basicblock-end -->

On se placera dans un modèle théorique, dans lequel les sources sont parfaitement monochromatique.

### Modèle des trains d'ondes

La lumière possède des propriétés d'onde et de corpuscule.
On appelle photon ces particules.
<!-- basicblock-start oid="Obsoblk42cUZKdM2OxpTBMfQ" -->
Prop. photon::
- De masse nulle
- De célérité $c$
- D'énergie $h\nu$.
<!-- basicblock-end -->

Le processus d'émission des photons a une durée caractéristique
$$\phantom{`}
\tau \sim 10^{-6}-10^{-9}s.
\phantom{`}$$
C'est un phénomène quantique, à voir plus tard.

Chaque photon va être décrit par un train d'onde
$$\phantom{`}
s_{\text{train d'onde}}=a_{0}\cos(\omega t+\varphi_{0})
\phantom{`}$$
sur une durée $\tau$.
Par la mécanique quantique, $\varphi_{0}$ est totalement aléatoire.

Une onde lumineuse est composée de beaucoup de photons émis en permanence.

## 2 - Superposition d'ondes lumineuses

Prenons 2 ondes
$$
\begin{align*}
s_{1}(t)&a_{1}\cos(\omega_{1}t+\varphi_{1}(t))&&\cr
s_{2}(t)&a_{2}\cos(\omega_{2}t+\varphi_{2}(t)).&&\cr
\end{align*}
$$
Plaçons un point $M$, et observons ce qu'il reçoit.

$$
\begin{align*}
s_{1}(t,M)&=a_{1}\cos\left( \omega_{1}t+\varphi_{1}(t)-\frac{2\pi}{\lambda_{1}} (S_{1}M)\right)&&\cr
s_{2}(t,M)&=a_{2}\cos\left( \omega_{2}t+\varphi_{2}(t)-\frac{2\pi}{\lambda_{2}} (S_{2}M)\right)&&\cr
\end{align*}
$$

Au point $M$, on mesure l'intensité lumineuse
$$
\begin{align*}
I(M)&<s^{2}>&&\cr
&=<(s_{1}+s_{2})^{2}>&&\cr
&=<s_{1}^{2}>+<s_{2}^{2}>+2<s_{1}s_{2}>&&\cr
\end{align*}
$$
On obtient un terme d'interférences en plus.

**Rq:** En mécanique, on observe juste onde1+onde2, parce qu'on peut observer l'onde directement.

Étudions ce terme d'interférences
$$
\begin{align*}
<s_{1}s_{2}>&=<a_{1}a_{2}\cos\left( \omega_{1}t+\varphi_{1}(t)-\frac{2\pi}{\lambda_{1}} (S_{1}M)\right)\cos\left( \omega_{2}t+\varphi_{2}(t)-\frac{2\pi}{\lambda_{2}} (S_{2}M)\right)>&&\cr
&=\frac{a_{1}a_{2}}{2}\left[<\cos\left( (\omega_{1}+\omega_{2})t++\varphi_{1}(t)+\varphi_{2}(t)-2\pi\left( \frac{(S_{1}M)}{\lambda_{1}}+\frac{(S_{2}M)}{\lambda_{2}} \right) \right) >+<\cos\left( (\omega_{1}+\omega_{2})t++\varphi_{1}(t)+\varphi_{2}(t)-2\pi\left( \frac{(S_{1}M)}{\lambda_{1}}+\frac{(S_{2}M)}{\lambda_{2}} \right) \right) >\right]&&\cr
\end{align*}
$$
Le premier terme est nul car valeurs moyenne d'un cosinus.
Le deuxième est nul de même sauf si $\omega_{1}=\omega_{2}$ et $\varphi_{1}(t)=\varphi_{2}(t)$.
Dans ce cas, on obtient simplement
$$\phantom{`}
<s_{1}s_{2}>=\frac{1}{2}a_{1}a_{2}\cos\left( \frac{2\pi}{\lambda}\delta \right).
\phantom{`}$$
Mais les conditions sont particulièrement restrictives, pour obtenir $\varphi_{1}=\varphi_{2}$, on a besoin que les ondes soient issues de la même source.
Dans ce cas, on parle de rayons lumineux **Cohérents**.

Quand deux rayons sont non cohérent, on n'a pas d'interférence, et
$$\phantom{`}
I(M)=I_{1}(M)+I_{2}(M).
\phantom{`}$$

<!-- basicblock-start oid="ObsRRxZrS9yKUYpzK6LIP15N" -->
Th. termes d'interférence de deux rayons::
$$\phantom{`}
\frac{1}{2}a_{1}a_{2}\cos\left( \frac{2\pi}{\lambda}\delta \right).
\phantom{`}$$
<!-- basicblock-end -->

## 3 - Interférences à deux ondes

Soient 2 sources cohérentes.
- La phase aléatoire n'aura plus de conséquence, on la prends nulle.
- $\omega_{1}=\omega_{2}$ et $\lambda_{1}=\lambda_{2}$

On peut donc écrire directement
$$
\begin{align*}
s_{1}(t)&=a_{1}\cos\left( \omega t-\frac{2\pi}{\lambda}(S_{1}M) \right)&&\cr
s_{2}(t)&=a_{2}\cos\left( \omega t-\frac{2\pi}{\lambda}(S_{2}M) \right)&&\cr
\end{align*}
$$
Donc, en passant en complexe
$$
\begin{align*}
\underline{s_{1}}&=a_{1}e^{-j \frac{2\pi}\lambda(S_{1}M)}e^{j\omega t}&&\cr
\underline{s_{2}}&=a_{2}e^{-j \frac{2\pi}\lambda(S_{2}M)}e^{j\omega t}&&\cr
\end{align*}
$$
On a alors
$$
\begin{align*}
I(M)&=\frac{1}{2}\underline{s}\underline{s}^{\star}&&\cr
&=\frac{1}{2}\left[ \left( a_{1}e^{-j \frac{2\pi}\lambda(S_{1}M)}+a_{2}e^{-j \frac{2\pi}\lambda(S_{2}M)} \right)e^{j\omega t} \right]\cdot \left[ \left( a_{1}e^{j \frac{2\pi}\lambda(S_{1}M)}+a_{2}e^{j \frac{2\pi}\lambda(S_{2}M)} \right)e^{-j\omega t} \right]  &&\cr
&=\frac{1}{2}\left[ a_{1}^{2}+a_{2}^{2}+a_{1}a_{2}\left( e^{-j \frac{2\pi}{\lambda}((S_{1}M)-(S_{2}M))}+e^{-j \frac{2\pi}{\lambda}((S_{2}M)-(S_{1}M))} \right) \right] &&\cr
&=\frac{1}{2}\left[ a_{1}^{2}+a_{2}^{2}+a_{1}a_{2}\left( e^{-j \frac{2\pi}{\lambda}\delta}+e^{j \frac{2\pi}{\lambda}\delta} \right) \right] &&\cr
&=\frac{1}{2}\left[ a_{1}^{2}+a_{2}^{2}+2a_{1}a_{2}\cos\left( \frac{2\pi}{\lambda}\delta \right) \right] &&\cr
&=\underbrace{ \frac{1}{2}a_{1}^{2} }_{ I_{1} }+\underbrace{ \frac{1}{2}a_{2}^{2} }_{ I_{2} }+2\sqrt{ I_{1}I_{2} }\cos\left( \frac{2\pi}{\lambda}\delta \right).&&\cr
\end{align*}
$$
avec $\delta=(S_{2}M)-(S_{1}M)$, choisi positif pour simplifier les calculs (sans importance car dans un cosinus).

C'est
![[Phys - Formule#Formule de Fresnel]]

**Cas particulier:**
Si $a_{1}=a_{2}:=a_{0}$, on a
$$\phantom{`}
I=2I_{0}\left( 1+\cos\left( \frac{2\pi}{\lambda}\delta \right) \right).
\phantom{`}$$

**Interférence constructives:**
$\Delta\varphi=0$, donc $\delta=k\delta ,\;k\in \mathbb{Z}$.
Les signaux sont en phases, les ondes s'additionnent, on obtient
$$\phantom{`}
I=4I_{0}.
\phantom{`}$$
**Interférence destructive:**
$\Delta\varphi=\pi$, donc $\delta=\left( k+\frac{1}{2} \right)\lambda ,\;k\in \mathbb{Z}$.
Les signaux sont déphasés, les ondes se soustraient, on obtient
$$\phantom{`}
I=0.
\phantom{`}$$

On définit l'ordre d'interférence
<!-- basicblock-start oid="ObsCSFbHnY6AO90rl8tXz4Sn" -->
Def. ordre d'interférence::
$$\phantom{`}
p=\frac{\delta}{\lambda}.
\phantom{`}$$
<!-- basicblock-end -->

Ainsi que la fonction de contraste
<!-- basicblock-start oid="ObsTNpp5ZLD2AjhdSERQcyry" -->
Def. fonction de contraste::
$$\phantom{`}
C=\frac{I_{max}-I_{min}}{I_{max}+I_{min}}.
\phantom{`}$$
<!-- basicblock-end -->

Avec deux sources de puissances respectives $I_{1}$ et $I_{2}$
$$\phantom{`}
C=\frac{2\sqrt{ I_{1}I_{2} }}{I_{1}+I_{2}}
\phantom{`}$$

## 4 - Exemple du réseau de fentes rectilignes parallèles

> [!note]- Exemple - Réseau de fentes rectilignes parallèles
> ![[Phys - Exemple - Réseau de fentes rectilignes parallèles]]


