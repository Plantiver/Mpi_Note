---
deck: phys
---
# Énoncé
Prenons une source lumineuse spatialement étendue, d'intensité uniforme, se diffractant à travers un dispositif de fentes d'Young, et observé sur un écran plus loin
![[Pasted image 20261216120138.png]]
[Image source.](https://mchampion.fr/cours/O2%20-%20Trous%20d%27Young.pdf)
On souhaite déterminer l'intensité lumineuse reçue en un point, et en dégager un critère de brouillage.
# Idée
#todo finish this
# Démo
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



# Conséquence
