---
deck: phys
---
# Énoncé
Soit deux sources cohérentes, on souhaite exprimer simplement le terme d'interférence.
# Idée
On calcule, c'est à peu près tout.
# Démo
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
&= \frac{1}{2}a_{1}^{2}+\frac{1}{2}a_{2}^{2} +2\sqrt{ I_{1}I_{2} }\cos\left( \frac{2\pi}{\lambda}\delta \right)&&\cr
&=I_{1}+I_{2}+2\sqrt{ I_{1}I_{2} }\cos\left( \frac{2\pi}{\lambda}\delta \right).&&\cr
\end{align*}
$$
avec $\delta=(S_{2}M)-(S_{1}M)$, que l'on choisira souvent positif pour simplifier les calculs (sans importance car dans un cosinus).
# Conséquence
C'est la formule de Fresnel.
