---
deck: math
---



Th. de Dini
Th. d'Abel


On a plein de limite que l'on veut pouvoir inverser, et très souvent, on ne doit pas la découvrir pour l'inverser, on a juste besoin du bon théorème avec les bonnes hypothèses, je rassemble ici celle qui sont suffisantes dans chaque cas.

On ne travaillera en générale avec des limites dans $\mathbb{N}$, et donc de la convergence de fonction, mais les théorèmes peuvent être généralisés à des limites dans $\mathbb{R}$, en montrant les hypothèses sur un voisinage.

On notera $f: (x,t)\to f(x,t)$ ou $f_{n}(t)$ pour $x=n \in \mathbb{N}$.

|                | Limite           | Série                                         | Intégrale | Continuité |
| -------------- | ---------------- | --------------------------------------------- | --------- | ---------- |
| **Limite**     | CVU              |                                               |           |            |
| **Série**      | CVU              | Fubini                                        |           |            |
| **Intégrale**  | CVU segment, CVD | Fubini, CVU segment, CVD (voir carte mentale) | X         |            |
| **Continuité** | CVU              | CVU                                           | CVD       | X          |

# Limite/Limite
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
# Limite/Série
### Th. double limite série
<!-- basicblock-start oid="Obs6CXbKHE6nIV1nWOXk8cHX" -->
Th. double limite pour les séries::
$$
\begin{cases}
f_{n}(t)\underset{ t\to a }{ \to }l_{n}\in E \\
\left( \sum f_{n} \right)\underset{ CVU }{ \to } S(t)
\end{cases}\;\implies\;\begin{cases}
\sum l_{n}\text{ CV}\\
\lim_{ t \to a }\sum l(t)=\sum l_{n}
\end{cases}
$$
<!-- basicblock-end -->
# Limite/Intégrale
### Th. convergence dominée
<!-- basicblock-start oid="ObsnyYz9yLQprE3ovX6SB3tW" -->
Th. CVD::
- $\forall t\in J,\;f(x,t)\underset{ x\to a }{ \to }l(t)$
- $\forall x \in I,\;f(x,\cdot)\in \mathcal{C}^{0}_{m}(J)$
- $\forall (x,t)\in I\times J,\;|f(x,t)|\leq\varphi(t)\in \mathcal{L}^{1}(J)$
$$
l\in \mathcal{L}^{1}(J)\text{ et }\lim_{ x \to a } \int_{J}f(x,t)\mathrm{d}t=\int_{J}l(t)\mathrm{d}t.
$$
<!-- basicblock-end -->
### Th. convergence dominée discret
<!-- basicblock-start oid="Obs8ljm9V8lx9421H4Y9cJTS" -->
Th. CVD discret::
- $\forall t\in J,\;f_{n}(t)\underset{ n }{ \to }l(t)\in \mathcal{C}^{0}_{(m)}(J)$
- $\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}_{m}(J)$
- $\forall n\in \mathbb{N},\;\forall t\in J,\;|f_{n}(t)|\leq\varphi(t)\in \mathcal{L}^{1}(J)$
$$
l\in \mathcal{L}^{1}(J)\text{ et }\lim_{ n \to +\infty } \int_{J}f_{n}(t)\mathrm{d}t=\int_{J}l(t)\mathrm{d}t.
$$
<!-- basicblock-end -->
### Th. interversion limite/intégrale sur un segment
<!-- basicblock-start oid="ObsXOuzUjZGcldRpclgjSgr2" -->
Th. interversion limite intégrale sur un segment::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}([a,b]) \\
(f_{n})\underset{ CVU }{ \to }f
\end{cases}\;\implies\;\lim_{ n } \int_{a}^{b}f_{n}=\int_{a}^{b}f.
$$
<!-- basicblock-end -->
# Limite/Continuité
### Th. continuité par CVU
<!-- basicblock-start oid="Obs5YpqOoM9uVANHlkHXEcTD" -->
Th. continuité par CVU::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}(D) \\
(f_{n})\underset{ CVU }{ \to }f
\end{cases}\;\implies\;f\in \mathcal{C}^{0}(D).
$$
<!-- basicblock-end -->
### Th. classe de régularité par CVU
<!-- basicblock-start oid="Obs1ExX396q6mCSVNL4ojms0" -->
Th. classe de régularité par CVU::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{p}(D) \\
\forall k\in[0;p-1],\;(f_{n}^{(k)})\text{ CVS} \\
(f_{n}^{(p)})\underset{ CVU }{ \to }g
\end{cases}\;\implies\;\begin{cases}
(f_{n})\to f\in \mathcal{C}^{p}(D) \\
f^{(p)}=g
\end{cases}
$$
<!-- basicblock-end -->
# Série/Série
### Th. Fubini positif pour interversion série/série
<!-- basicblock-start oid="ObsCPB8osxC5I1BAbAezfwcD" -->
Th. de Fubini positif pour interversion série/série::
$$
\phantom{`}a_{n,m}\geq0\;\implies\;\sum_{n}\sum_{m}a_{n,m}=\sum_{m}\sum_{n}a_{n,m}\in \bar{\mathbb{R} }_{+}.\phantom{`}
$$
<!-- basicblock-end -->
### Th. Fubini module pour interversion série/série
<!-- basicblock-start oid="ObsCPB8osxC5I1BAbAezfwcD" -->
Th. de Fubini module pour interversion série/série::
$$
\phantom{`}\begin{cases}
p_{n}=\sum_{m}|a_{n,m}|<+\infty \\
\sum_{n}p_{n}<+\infty
\end{cases}\;\implies\;\sum_{n}\sum_{m}a_{n,m}=\sum_{m}\sum_{n}a_{n,m}.\phantom{`}
$$
<!-- basicblock-end -->
# Série/Intégrale
### Th. Fubini positif pour interversion série/intégrale
<!-- basicblock-start oid="ObsbSxsZ8b75To1qEES7GtOn" -->
Th. de Fubini positif pour interversion série/intégrale::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}_{(m)}(J) \\
\sum f_{n}\underset{ CVS }{ \to }S\in \mathcal{C}^{0}_{(m)}(J) \\
\forall n\in \mathbb{N},\;f_{n}\geq 0
\end{cases}\;\implies\;\begin{cases}
S\in \mathcal{L}^{1}(J) \\
\int_{J}S =\sum \int_{J}f_{n}\in {\bar{\mathbb{R} }_{+} }
\end{cases}
$$
<!-- basicblock-end -->
### Th. Fubini module pour interversion série/intégrale
<!-- basicblock-start oid="ObsbSxsZ8b75To1qEES7GtOn" -->
Th. de Fubini module pour interversion série/intégrale::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}_{(m)}(J) \\
\sum f_{n}\underset{ CVS }{ \to }S\in \mathcal{C}^{0}_{(m)}(J) \\
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{L}^{1}(J) \\
\sum \int_{J}|f_{n}|<+\infty
\end{cases}\;\implies\;\begin{cases}
S\in \mathcal{L}^{1}(J) \\
\int_{J}S =\sum \int_{J}f_{n}
\end{cases}
$$
<!-- basicblock-end -->
### Th. interversion série/intégrale sur un segment
<!-- basicblock-start oid="ObsdhugagLYIkmfPnfdeIdR2" -->
Th. interversion série intégrale sur un segment::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}([a,b]) \\
\left( \sum f_{n} \right)\underset{ \underset{ [a;b] }{ CVU } }{ \to }S
\end{cases}\;\implies\;\sum\int_{a}^{b}f_{n}=\int_{a}^{b}S.
$$
<!-- basicblock-end -->
### Th. convergence dominée pour les séries
<!-- basicblock-start oid="Obs9EnR1p5A8s5PHXbUqH2th" -->
Th. CVD pour les séries::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}_{(m)}(J) \\
\sum f_{n}\underset{ CVS }{ \to }S\in \mathcal{C}^{0}_{(m)}(J) \\
\exists\varphi \in \mathcal{L}^{1}(J),\;\forall (n,t)\in \mathbb{N}\times J,\;|\sum_{k=0}^{n}f_{n}(t)|\leq\varphi(t)
\end{cases}\;\implies\;\begin{cases}
S\in \mathcal{L}^{1}(J) \\
\int_{J}S =\sum \int_{J}f_{n}
\end{cases}
$$
<!-- basicblock-end -->
# Série/Continuité
### Th. continuité pour les séries par CVU
<!-- basicblock-start oid="ObsVTdjeohFxy7QEcyeW4fPr" -->
Th. continuité par CVU pour les séries::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{0}(D) \\
\left( \sum f_{n} \right)\underset{ CVU }{ \to }S
\end{cases}\;\implies\;S\in \mathcal{C}^{0}(D).
$$
<!-- basicblock-end -->
### Th. classes de régularité pour les séries par CVU
<!-- basicblock-start oid="ObstFhdGI7RBivEa0eg8aDDJ" -->
Th. CVU des classes de régularité pour les séries::
$$
\begin{cases}
\forall n\in \mathbb{N},\;f_{n}\in \mathcal{C}^{p}(D) \\
\forall k\in[0;p-1],\;\left( \sum f_{n}^{(k)} \right)\text{ CVS} \\
\left( \sum f_{n}^{(p)} \right)\underset{ CVU }{ \to }\tilde{S}
\end{cases}\;\implies\;\begin{cases}
\left( \sum f_{n} \right)\to S\in \mathcal{C}^{p}(D) \\
S^{(p)}=\tilde{S}
\end{cases}
$$
<!-- basicblock-end -->
# Intégrale/Intégrale
### Th. Fubini positif pour interversion intégrale/intégrale
### Th. Fubini module pour interversion intégrale/intégrale
# Intégrale/Continuité
### Th. continuité pour les intégrales par CVD
<!-- basicblock-start oid="ObsOJjqEPV2fv5f1qlleR0p8" -->
Th. continuité sous l'intégrale::
- $\forall t\in J,\;f(\cdot,t)\in \mathcal{C}^{0}(I)$
- $\forall x \in I,\;f(x,\cdot)\in \mathcal{C^{0}_{m} }(J)$
- $\forall(x,t)\in I\times J,\;|f(x,t)|\leq\varphi(t)\in \mathcal{L}^{1}(J)$
$$
g:\begin{cases}
I&\to \mathbb{K} \\
x&\to \int_{J}f(x,t)\mathrm{d}t
\end{cases}\in \mathcal{C}^{0}(I)
$$
<!-- basicblock-end -->
### Th. classe de régularité pour les intégrales par CVD
<!-- basicblock-start oid="ObslPvOFF2qjzph23G9YrIXs" -->
Th. Leibniz intégrale fort::
- $\forall t\in J,\;f(\cdot,t)\in \mathcal{C}^{n}(I)$
- $\forall k\in[0,n],\;\forall x \in I,\;\frac{ \partial ^{k} f }{ \partial x^{k} }(x,\cdot)\in \mathcal{L}^{1}(J)$
- $\forall(x,t)\in I\times J,\;|\frac{ \partial ^{n} f }{ \partial x^{n} }(x,t)|\leq\varphi(t)\in \mathcal{L}^{1}(J)$
$$
\phantom{`}g:\begin{cases}
I&\to \mathbb{K} \\
x&\to \int_{J}f(x,t)dt
\end{cases}\in \mathcal{C}^{1}(I)\text{ et }\forall k\in[0,n],\;g^{(k)}(x)=\int_{J}\frac{ \partial ^{k} f }{ \partial x^{k} } (x,t)\mathrm{d}t\phantom{`}
$$
<!-- basicblock-end -->
