
# Mécanique
### Exo 8
1. 
Avec la deuxième loi de newton, on a:
$$
\begin{cases}
-mr\dot{\theta}^{2}&=-T+mg\cos\theta  \\
mr \ddot{\theta}&=-mg \sin\theta
\end{cases}
$$
Donc:
$$
T=mg\cos\theta+mr\dot{\theta}^{2}
$$
2. 
En choisissant $\mathcal{E}_{m}=0$, et de placer $z=0$ en $t=0$:
$$
\begin{align*}
\mathcal{E}_{m}&=\mathcal{E}_{c}+\mathcal{E}_{p}&&\cr
&=\frac{1}{2}mv^{2}-mgr\cos\theta &&\cr
&=\frac{1}{2}mr^{2}\dot{\theta}^{2}-mgr\cos\theta &&\cr
0&=mr\left( \frac{1}{2}r\dot{\theta}^{2} -g\cos\theta\right)&&\cr
r\dot{\theta}^{2}&=2g\cos\theta&&\cr
\end{align*}
$$
Et donc, en remplaçant:
$$
T=3mg\cos\theta=T'.
$$
3. 
Ainsi, on a:
$$
\begin{cases}
M \ddot{x}=R_{t}+\sin\theta T' \\
M\ddot{y}=R_{n}-mg-\cos\theta T'
\end{cases}
$$
Supposons le support statique, alors $\ddot{x}=\ddot{y}=0$ et donc:
$$
\begin{cases}
R_{t}&=-\sin\theta T' \\
R_{n}&=mg+\cos\theta T'
\end{cases}
$$
D'après la loi de coulomb,
$$
\begin{align*}
R_{t}&\leq R_{n}&&\cr
0&\leq mg+(\cos\theta +\sin\theta)T'&&\cr
0&\leq1+3\cos\theta(\sin\theta+\cos\theta)&&\cr
0&\leq&&\cr
\end{align*}
$$

---
### Exo 11
1)
En coordonnée polaire:
On a $\overrightarrow{OM}=\begin{pmatrix}ut \\  0 \\  0\end{pmatrix}$
Donc
$$
\overrightarrow{v}=u\overrightarrow{e_{r}}+ut\omega \overrightarrow{e_{\theta}}
$$
Et
$$
\overrightarrow{a}=2u\omega \overrightarrow{e_{\theta}}-ut\omega^{2}\overrightarrow{e_{r}}
$$
2)
On se place dans le référentiel de la roue. On a alors:
$$
\begin{align*}
\overrightarrow{v}&=\overrightarrow{v_{r}}+\overrightarrow{v_{e}}&&\cr
&=u\overrightarrow{e_{r}}+\overrightarrow{\Omega}\wedge \overrightarrow{OM}&&\cr
&=u\overrightarrow{e_{r}}+\omega ut\overrightarrow{e_{\theta}}&&\cr
\end{align*}
$$
et
$$
\begin{align*}
\overrightarrow{a}&=\overrightarrow{a_{r}}+\overrightarrow{a_{e}}+\overrightarrow{a_{c}}&&\cr
&=\overrightarrow{0}+(-\omega^{2}ut\overrightarrow{e_{r}})+2\overrightarrow{\Omega}\wedge \overrightarrow{v_{r}}&&\cr
&=-\omega^{2}ut\overrightarrow{e_{r}}+2u\omega \overrightarrow{e_{\theta}}&&\cr
\end{align*}
$$

---
### Exo 12

---
### Exo 13
1. 
L'avion doit aller vers le bas, pour avoir une accélération d'entrainement qui compensent le poids.
2. 
(a) la rotation du référentielle de la roue crée une force d'inertie d'entrainement
(b)

---
### Exo 14

---
### Exo 15
1. 
On $\|\overrightarrow{P}\|=mg$. Et donc
$$
m=\frac{100N}{g}\simeq10kg.
$$
2. 
On mesure $13N$ de force d'inertie d'entrainement. Or 
$$
\overrightarrow{F_{ie}}=-m\overrightarrow{a_{e}}
$$
On considère l'ascenseur immobile avant la première accélération, il aura ensuite une vitesse constante qu'on souhaite calculer.
L'accélération étant constante, la vitesse sera juste $v=t_{a}a_{e}$, avec $t_{a}$ le que dure l'accélération.
On a alors la distance parcoure $d=t_{a}t_{d}a_{e}$ avec $t_{d}$ le temps de déplacement.
A.N.
- $t_{a}=2s$
- $t_{d}=6s$
- $a_{e}=$

---
### 16
1. 
Je me place dans le référentiel tournant autour de l'axe $O_{x}$.
FDP:
- Poids
- Réaction normale
- Réaction tangentielle (nulle par hypotèse)
- Force d'inertie
- Force de Coriolis (nulle par static)

On a donc
$$
\begin{align*}
\overrightarrow{0}&=m\overrightarrow{g}+N\overrightarrow{u_{\theta}}-\omega^{2}\overrightarrow{HM_{0}}&&\cr
\begin{cases}
0 \\
0
\end{cases}&=\begin{cases}
mg+N\sin\alpha \\
-\omega^{2}\bar{HM_{0}}-N\cos\alpha
\end{cases}&&\cr
\bar{HM_{0}}&=\frac{mg\cot\alpha}{\omega^{2}}&&\cr
\end{align*}
$$
Et donc
$$
M_{0}=\frac{mg\cos\alpha}{\Omega^{2}}.
$$
2. 
De même, avec la force d'inertie de Coriolis $\overrightarrow{F_{ic}}=2\overrightarrow{\Omega}\wedge \overrightarrow{v}$.
Avec $\overrightarrow{\Omega}=\omega \overrightarrow{u_{y}}$, on obtient
$$
\overrightarrow{F_{ic}}=2\omega \sin\alpha \dot{x}.
$$
Or
$$
\bar{HM}=\frac{x}{\sin\alpha}
$$

---
# Thermodynamique
### 5
1. 
$R_{th}=\frac{L}{\lambda S}$, et $\varphi=\frac{\Delta T}{R_{\text{th}}}$.
2. 
De même...

---
### 6
1. 
...
2. 
Par un pont diviseur

### 16
1. 
Bonne question
2. 
De même que [[Phys - Exemple - Objet dans un four]].

### 17

# Optique

### 18 - Principe du moindre temps
1)
On retrouve la 3eme loi de Snell-Descartes.
2)
Alors là???

