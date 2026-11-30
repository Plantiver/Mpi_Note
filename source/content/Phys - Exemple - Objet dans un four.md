#todo do the thing

On prend un corps à l'équilibre thermodynamique locale $T$ dans un four de température $T_{e}$.
Le four et l'objet sont considérés comme des corps noirs.
Donc
$$
\begin{align*}
\varphi_{r}&=\varphi_{e}-\varphi_{i}&&\cr
&=\sigma T^{4}-\sigma T_{e}^{4}&&\cr
\end{align*}
$$
Pendant la phase de thermalisation qui est très lente, $T$ change au cours du temps, mais le corps est à l'équilibre à chaque instant.

Si $T=T_{e}+\delta T$ avec $\delta T<<T_{e}$ (toujours vrai en Kelvin).

On fait un DL
$$
T^{4}\simeq T_{e}^{4}\left( 1+4 \frac{\delta T}{T_{e}} \right).
$$

Ainsi
$$
\begin{align*}
\varphi_{r}&=\sigma T_{e}^{4}\left( 1+4 \frac{\delta T}{T_{e}}-1 \right)&&\cr
&=\sigma T_{e}^{3}\cdot \delta T.&&\cr
\end{align*}
$$

On retrouve une loi du type "conducto-convectif" avec $h=4\sigma T_{e}^{3}$.
Ce sera très souvent négligeable devant les flux conducto-convectif réel...
