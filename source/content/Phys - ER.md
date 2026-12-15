---
deck: phys
---

Partie 1 : Électrocinétique de base et Régimes transitoires (MP2I)


1. Définitions fondamentales

• Approximation des Régimes Quasi-Stationnaires (ARQS) : Approximation valable lorsque le temps de propagation du signal \(\tau_{\text{prop}} = \frac{L}{c}\) est très inférieur au temps caractéristique T d'évolution du signal (\(L \ll \lambda\)). L'intensité du courant est alors la même en tout point d'une branche à un instant donné.
• Convention récepteur / générateur :
	• Récepteur : La flèche de tension u et la flèche de courant i sont en sens opposés. Puissance reçue : \(\mathcal{P} = u \cdot i\).
	• Générateur : Les flèches de u et i sont dans le même sens. Puissance fournie : \(\mathcal{P} = u \cdot i\).
• Dipôle linéaire : Dipôle dont la relation caractéristique \(f(u, i, \frac{\mathrm{d}u}{\mathrm{d}t}, \frac{\mathrm{d}i}{\mathrm{d}t}, \dots) = 0\) est une équation différentielle linéaire à coefficients constants.
• Modèles de sources réelles :
	• Modèle de Thévenin : Source idéale de tension e(t) en série avec une résistance interne r.
	• Modèle de Norton : Source idéale de courant i₀(t) en parallèle avec une conductance interne \(g = \frac{1}{r}\) (avec e = r i₀).
• Régime transitoire vs Régime permanent : Le régime transitoire correspond à la phase d'évolution du circuit entre deux états d'équilibre (après fermeture/ouverture d'un interrupteur). Le régime permanent (ou établi) est l'état atteint lorsque t → +∞ (en continu, les grandeurs deviennent constantes).
• Grandeurs caractéristiques du 2e ordre :
	• Pulsation propre (ω₀) : Pulsation naturelle d'oscillation du système non amorti (en rad⋅s⁻¹).
	• Facteur de qualité (Q) ou coefficient d'amortissement (ζ) : Grandeur sans dimension mesurant la faiblesse de l'amortissement (\(Q = \frac{1}{2\zeta}\)).

2. Propriétés essentielles

• Continuité de l'énergie stockée :
	• La tension \(u_C(t)\) aux bornes d'un condensateur idéal est une fonction continue du temps (car l'énergie électrostatique \(\mathcal{E}_C = \frac{1}{2} C u_C^2\) ne peut pas subir de discontinuité à puissance finie).
	• L'intensité \(i_L(t)\) traversant une bobine idéale est une fonction continue du temps (car l'énergie magnétique \(\mathcal{E}_L = \frac{1}{2} L i_L^2\) est continue).
• Comportement en régime continu établi :
	• Un condensateur idéal se comporte comme un interrupteur ouvert (\(i_C = C\frac{\mathrm{d}u_C}{\mathrm{d}t} = 0\)).
	• Une bobine idéale se comporte comme un fil (court-circuit) (\(u_L = L\frac{\mathrm{d}i_L}{\mathrm{d}t} = 0\)).
• Les 3 régimes d'un système du 2e ordre (équation \(\frac{\mathrm{d}^2 x}{\mathrm{d}t^2} + \frac{\omega_0}{Q}\frac{\mathrm{d}x}{\mathrm{d}t} + \omega_0^2 x = \text{cste}\)) :
	• Régime apériodique (\(Q < \frac{1}{2}\)) : Deux racines réelles distinctes, retour sans oscillation (exponentielles décroissantes).
	• Régime critique (\(Q = \frac{1}{2}\)) : Une racine réelle double, retour à l'équilibre le plus rapide sans dépassement.
	• Régime pseudo-périodique (\(Q > \frac{1}{2}\)) : Deux racines complexes conjuguées, oscillations amorties de pseudo-pulsation \(\omega = \omega_0 \sqrt{1 - \frac{1}{4Q^2}}\).

3. Théorèmes et Lois du programme

• Lois de Kirchhoff (valables dans l'ARQS) :
	• Loi des nœuds : La somme algébrique des intensités des courants entrant dans un nœud est égale à la somme des intensités des courants en sortant : \(\sum \varepsilon_k i_k = 0\).
	• Loi des mailles : La somme algébrique des tensions le long d'une maille orientée est nulle : \(\sum \varepsilon_k u_k = 0\).
• Relations caractéristiques des dipôles linéaires idéaux (en convention récepteur) :
	• Résistance R : u = R i (Loi d'Ohm) ; puissance dissipée par effet Joule : \(\mathcal{P}_J = R i^2 = \frac{u^2}{R}\).
	• Condensateur C : \(i = C \frac{\mathrm{d}u}{\mathrm{d}t}\).
	• Bobine L : \(u = L \frac{\mathrm{d}i}{\mathrm{d}t}\).
• Association de dipôles :
	• Résistances / Bobines : En série \(R_{\text{eq}} = \sum R_k\) (idem \(L_{\text{eq}}\)) ; en parallèle \(\frac{1}{R_{\text{eq}}} = \sum \frac{1}{R_k}\) (idem \(L_{\text{eq}}\)).
	• Condensateurs : En parallèle \(C_{\text{eq}} = \sum C_k\) ; en série \(\frac{1}{C_{\text{eq}}} = \sum \frac{1}{C_k}\).
• Ponts diviseurs (à vide / courant nul dans la branche dérivée) :
	• Diviseur de tension : \(u_k = \frac{R_k}{\sum R_j} u_{\text{tot}}\).
	• Diviseur de courant (pour deux conductances G₁, G₂) : \(i_1 = \frac{G_1}{G_1 + G_2} i_{\text{tot}} = \frac{R_2}{R_1 + R_2} i_{\text{tot}}\).
• Théorème de superposition : Dans un circuit linéaire comportant plusieurs sources indépendantes, la réponse (tension ou courant) est la somme des réponses obtenues en allumant chaque source séparément (les autres étant éteintes : source de tension remplacée par un fil, source de courant par un interrupteur ouvert).
• Théorème de Millman : En un nœud N où arrivent n branches comportant chacune un générateur de tension \(E_{k}\) en série avec une résistance \(R_{k}\) (ou conductance \(G_k = 1/R_k\)), le potentiel en N vaut :
\(V_{N}=\frac{\sum _{k=1}^{n}G_{k}E_{k}}{\sum _{k=1}^{n}G_{k}}\)

4. Démonstrations exigibles aux concours

5. Équivalence Thévenin \(\leftrightarrow \) Norton : Montrer que u = e - r i et i = i₀ - g u décrivent le même dipôle actif linéaire avec \(g = \frac{1}{r}\) et e = r i₀.
6. Démonstration des ponts diviseurs et du théorème de Millman : Savoir les redémontrer en 3 lignes à partir des lois de Kirchhoff et de la loi d'Ohm.
7. Réponse d'un circuit RC (ou RL) à un échelon de tension E :
	• Établir l'équation différentielle \(\tau \frac{\mathrm{d}u_C}{\mathrm{d}t} + u_C = E\) (avec τ = RC ou \(\tau = \frac{L}{R}\)).
	• Résoudre en utilisant la continuité de \(u_{C}\) (ou \(i_{L}\)) à t = 0⁺.
	• Déterminer graphiquement τ (méthode de la tangente à l'origine ou règle des 63%).
8. Bilan énergétique de la charge d'un condensateur : Montrer que lors de la charge complète d'un condensateur C à travers une résistance R sous une tension constante E, le générateur fournit C E², le condensateur stocke \(\frac{1}{2} C E^2\) et la résistance dissipe exactement \(\frac{1}{2} C E^2\) par effet Joule (indépendamment de R).
9. Établissement et résolution de l'équation d'un circuit RLC série :
	• Établir \(\frac{\mathrm{d}^2 u_C}{\mathrm{d}t^2} + \frac{\omega_0}{Q}\frac{\mathrm{d}u_C}{\mathrm{d}t} + \omega_0^2 u_C = \omega_0^2 E\) avec \(\omega_0 = \frac{1}{\sqrt{LC}}\) et \(Q = \frac{1}{R}\sqrt{\frac{L}{C}}\) (pour un RLC parallèle : \(Q = R\sqrt{\frac{C}{L}}\)).
	• Déterminer les constantes d'intégration à l'aide des deux conditions initiales (\(u_C(0^+)\) et \(\frac{\mathrm{d}u_C}{\mathrm{d}t}(0^+) = \frac{i(0^+)}{C}\)).
	• Identifier le régime à partir de l'allure de la courbe et mesurer la pseudo-période T ≈ T₀ (si \(Q \gg 1\)) ou le décrément logarithmique \(\delta = \ln\left(\frac{u(t)}{u(t+T)}\right) = \frac{\pi}{\sqrt{Q^2 - 1/4}}\).

---

Partie 2 : Régime sinusoïdal forcé (RSF) et Filtrage linéaire (MP2I)


1. Définitions fondamentales

• Notation complexe d'un signal sinusoïdal : À tout signal réel \(s(t) = S_m \cos(\omega t + \varphi)\) (où \(S_{m}\) est l'amplitude, ω = 2π f la pulsation et φ la phase à l'origine), on associe la grandeur complexe \(\underline{s}(t) = \underline{S}_m e^{j\omega t}\) avec l'amplitude complexe \(\underline{S}_m = S_m e^{j\varphi}\) (telle que \(s(t) = \operatorname{Re}(\underline{s}(t))\)).
• Valeur efficace (\(S_{\text{eff}}\) ou S) : Moyenne quadratique d'un signal périodique s(t) de période T :
\(S_{\text{eff}}=\sqrt{\langle s^{2}(t)\rangle _{T}}=\sqrt{\frac{1}{T}\int _{0}^{T}s^{2}(t)\,\mathrm{d}t}\)
Pour un signal sinusoïdal pur : \(S_{\text{eff}} = \frac{S_m}{\sqrt{2}}\).
• Impédance complexe (\(\underline{Z}\)) et Admittance complexe (\(\underline{Y}\)) : En convention récepteur, pour un dipôle linéaire passif en RSF :
\(\underline{Z}=\frac{\underline{u}(t)}{\underline{i}(t)}=R+jX\quad \text{et}\quad \underline{Y}=\frac{1}{\underline{Z}}=G+jB\)
(R est la résistance, X la réactance, G la conductance, B la susceptance).
• Puissance active (\(\mathcal{P}\)) et facteur de puissance (\(\cos\varphi\)) : La puissance active est la valeur moyenne de la puissance instantanée : \(\mathcal{P} = \langle u(t)i(t) \rangle_T = U_{\text{eff}} I_{\text{eff}} \cos\varphi\), où \(\varphi = \varphi_u - \varphi_i = \arg(\underline{Z})\) est le déphasage de la tension par rapport au courant.
• Fonction de transfert (\(\underline{H}(j\omega)\)) : Rapport des amplitudes complexes de sortie et d'entrée d'un quadripôle linéaire en RSF (à vide) :
\(\underline{H}(j\omega )=\frac{\underline{s}_{m}}{\underline{e}_{m}}=G(\omega )e^{j\varphi (\omega )}\)
où \(G(\omega) = \vert{}\underline{H}(j\omega)\vert{}\) est le gain et \(\varphi(\omega) = \arg(\underline{H}(j\omega))\) est le déphasage.
• Gain en décibels (\(G_{\text{dB}}\)) : \(G_{\text{dB}}(\omega) = 20 \log_{10}\left(G(\omega)\right) = 20 \log_{10}\vert{}\underline{H}(j\omega)\vert{}\).
• Pulsation de coupure (\(\omega _{c}\)) et Bande passante à -3 dB :
	• La pulsation de coupure \(\omega _{c}\) est définie par \(G(\omega_c) = \frac{G_{\max}}{\sqrt{2}} \iff G_{\text{dB}}(\omega_c) = G_{\text{dB},\max} - 3\text{ dB}\).
	• La bande passante à -3 dB est l'intervalle des pulsations (ou fréquences) pour lesquelles \(G(\omega) \ge \frac{G_{\max}}{\sqrt{2}}\).

2. Propriétés essentielles

• Impédances des dipôles idéaux en RSF :
	• Résistance R : \(\underline{Z}_R = R\) (courant et tension en phase, φ = 0).
	• Bobine idéale L : \(\underline{Z}_L = jL\omega\) (tension en avance de \(\frac{\pi }{2}\) sur le courant).
	• Condensateur idéal C : \(\underline{Z}_C = \frac{1}{jC\omega} = -\frac{j}{C\omega}\) (tension en retard de \(\frac{\pi }{2}\) sur le courant).
• Comportement asymptotique (Basses et Hautes fréquences) :
	• En basse fréquence (ω → 0) : Le condensateur équivaut à un interrupteur ouvert (\(\vert{}\underline{Z}_C\vert{} \to \infty\)) ; la bobine équivaut à un fil (\(\vert{}\underline{Z}_L\vert{} \to 0\)).
	• En haute fréquence (ω → ∞) : Le condensateur équivaut à un fil (\(\vert{}\underline{Z}_C\vert{} \to 0\)) ; la bobine équivaut à un interrupteur ouvert (\(\vert{}\underline{Z}_L\vert{} \to \infty\)).
• Propriétés de la résonance (Circuit RLC série) :
	• Résonance en intensité (ou tension aux bornes de R) : A lieu exactement à \(\omega_0 = \frac{1}{\sqrt{LC}}\) pour tout Q. L'impédance est minimale et purement réelle (\(\underline{Z} = R\)), le courant est en phase avec la tension d'entrée. La bande passante vaut \(\Delta\omega = \frac{\omega_0}{Q}\).
	• Résonance en tension aux bornes de C : N'existe que si \(Q > \frac{1}{\sqrt{2}}\). La pulsation de résonance vaut \(\omega_r = \omega_0 \sqrt{1 - \frac{1}{2Q^2}} < \omega_0\).
• Propriétés du diagramme de Bode :
	• Représentation de \(G_{\text{dB}}\) et φ en fonction de \(\log_{10}(\omega)\) (échelle logarithmique en abscisse).
	• Une décade correspond à une multiplication de la pulsation par 10 (ω₂ = 10ω₁).
	• Un facteur \((j\omega/\omega_0)^n\) dans \(\underline{H}(j\omega)\) donne une pente asymptotique de +20n dB/décade et un déphasage asymptotique de \(n \frac{\pi}{2}\).
• Caractère intégrateur / dérivateur d'un filtre :
	• Intégrateur : Sur le domaine fréquentiel où \(\underline{H}(j\omega) \sim \frac{K}{j\omega}\) (pente de -20 dB/déc, \(\varphi = -\frac{\pi}{2}\)), on a \(s(t) \approx K \int e(t)\,\mathrm{d}t\).
	• Dérivateur : Sur le domaine fréquentiel où \(\underline{H}(j\omega) \sim K j\omega\) (pente de +20 dB/déc, \(\varphi = +\frac{\pi}{2}\)), on a \(s(t) \approx K \frac{\mathrm{d}e}{\mathrm{d}t}\).

3. Théorèmes et Lois du programme

• Lois de l'électrocinétique en notation complexe : Toutes les lois du continu (Kirchhoff, Ohm \(\underline{u} = \underline{Z}\underline{i}\), associations série/parallèle, ponts diviseurs, Millman, superposition, Thévenin/Norton) s'appliquent à l'identique en remplaçant R par \(\underline{Z}\) et G par \(\underline{Y}\).
• Décomposition en série de Fourier (admis, outil d'analyse) : Tout signal périodique e(t) de fréquence f peut s'écrire comme la somme d'une composante continue (valeur moyenne) et d'une infinité d'harmoniques sinusoïdales de fréquences multiples \(f_n = n f\) (\(n \in \mathbb{N}^*\)) :
\(e(t)=a_{0}+\sum _{n=1}^{+\infty }c_{n}\cos (n\omega t+\varphi _{n})\)
• Action d'un filtre linéaire sur un signal périodique : Par linéarité et superposition, si l'entrée est \(e(t) = a_0 + \sum c_n \cos(n\omega t + \varphi_n)\), la sortie en régime permanent est :
\(s(t)=\underline{H}(0)a_{0}+\sum _{n=1}^{+\infty }|{}\underline{H}(jn\omega )|{}c_{n}\cos \big(n\omega t+\varphi _{n}+\arg (\underline{H}(jn\omega ))\big)\)

4. Démonstrations exigibles aux concours

5. Puissance active en RSF : Démontrer par intégration sur une période que \(\langle u(t)i(t) \rangle_T = U_{\text{eff}} I_{\text{eff}} \cos\varphi = \frac{1}{2}\operatorname{Re}(\underline{U}_m \underline{I}_m^*)\).
6. Adaptation d'impédance (transfert maximal de puissance) : Montrer qu'un générateur de Thévenin \((\underline{E}, \underline{Z}_g = R_g + jX_g)\) délivre une puissance active maximale à une charge \(\underline{Z}_u = R_u + jX_u\) lorsque \(\underline{Z}_u = \underline{Z}_g^*\) (soit \(R_u = R_g\) et \(X_u = -X_g\)).
7. Étude complète des filtres passifs canoniques (écriture normalisée + tracé asymptotique de Bode) :
	• 1er ordre passe-bas : \(\underline{H}(j\omega) = \frac{H_0}{1 + j\frac{\omega}{\omega_c}}\) (ex. RC série sortie sur C).
	• 1er ordre passe-haut : \(\underline{H}(j\omega) = \frac{H_0 j\frac{\omega}{\omega_c}}{1 + j\frac{\omega}{\omega_c}}\) (ex. RC série sortie sur R).
	• 2e ordre passe-bas : \(\underline{H}(j\omega) = \frac{H_0}{1 - x^2 + j\frac{x}{Q}}\) avec \(x = \frac{\omega}{\omega_0}\) (ex. RLC série sortie sur C).
	• 2e ordre passe-bande : \(\underline{H}(j\omega) = \frac{H_0}{1 + jQ\left(x - \frac{1}{x}\right)}\) (ex. RLC série sortie sur R).
	• 2e ordre passe-haut : \(\underline{H}(j\omega) = \frac{-H_0 x^2}{1 - x^2 + j\frac{x}{Q}}\) (ex. RLC série sortie sur L).
8. Bande passante et acuité de la résonance (passe-bande du 2e ordre) : À partir de \(\vert{}\underline{H}(jx)\vert{} = \frac{H_0}{\sqrt{1 + Q^2(x - 1/x)^2}} = \frac{H_0}{\sqrt{2}}\), résoudre l'équation du second degré en x pour montrer que \(x_2 - x_1 = \frac{1}{Q}\), d'où la relation fondamentale :
\(Q=\frac{\omega _{0}}{\Delta \omega }\)
5. Impédance d'entrée / de sortie et mise en cascade de filtres : Savoir calculer l'impédance d'entrée \(\underline{Z}_{e}\) d'un quadripôle et montrer que la fonction de transfert globale de deux filtres en cascade vaut \(\underline{H}_{\text{tot}} = \underline{H}_1 \cdot \underline{H}_2\) uniquement si \(\vert{}\underline{Z}_{e,2}\vert{} \gg \vert{}\underline{Z}_{s,1}\vert{}\) (condition d'adaptation en tension / absence de couplage).

---

Partie 3 : Électronique de 2e année (MPI)


1. Définitions fondamentales

• Amplificateur Linéaire Intégré (ALI) idéal : Composant actif à deux entrées (\(e^{+}\) non-inverseuse et \(e^{-}\) inverseuse) et une sortie (\(s\)), modélisé comme idéal lorsque :
	• Ses résistances d'entrée sont infinies : \(i^+ = i^- = 0\).
	• Sa résistance de sortie est nulle (la tension de sortie \(s\) est imposée indépendamment du courant fourni).
	• Son gain différentiel statique \(\mu _{0}\) est infini (\(\mu_0 \to +\infty\)).
• Tension différentielle d'entrée (\(\varepsilon \)) : \(\varepsilon = V^+ - V^-\).
• Régime linéaire vs Régime saturé :
	• Régime linéaire : La tension de sortie est comprise strictement entre les tensions de saturation (\(\vert{}s\vert{} < V_{\text{sat}}\)). Pour un ALI idéal, cela impose \(\varepsilon = V^+ - V^- = 0\).
	• Régime saturé : La sortie atteint une butée (\(s = +V_{\text{sat}}\) si \(\varepsilon > 0\) ou \(s = -V_{\text{sat}}\) si \(\varepsilon < 0\)).
• Rétroaction (ou bouclage) : Action de ramener tout ou partie du signal de sortie vers l'une des entrées.
	• Rétroaction négative (contre-réaction) : Bouclage sur l'entrée inverseuse \(e^{-}\) (stabilise le système, permet le fonctionnement en régime linéaire).
	• Rétroaction positive : Bouclage sur l'entrée non-inverseuse \(e^{+}\) (déstabilise l'équilibre \(\varepsilon = 0\), conduit à la saturation ou aux oscillateurs).
• Oscillateur quasi-sinusoïdal : Système bouclé autonome (sans signal d'entrée externe) générant un signal périodique quasi-sinusoïdal à partir du bruit thermique ambiant.
• Échantillonnage et Quantifications (Numérisation) :
	• Échantillonnage : Prélèvement périodique des valeurs d'un signal continu \(s(t)\) aux instants \(t_n = n T_e\) (fréquence d'échantillonnage \(f_e = \frac{1}{T_e}\)).
	• Quantification : Approximation de chaque échantillon par une valeur discrète prise parmi \(2^{N}\) niveaux (pour un Convertisseur Analogique-Numérique CAN de \(N\) bits sur une pleine échelle \(\Delta U\)). Le pas de quantification (quantum) vaut \(q = \frac{\Delta U}{2^N}\).

2. Propriétés essentielles

• Limitations d'un ALI réel :
	• Saturation en tension : \(\vert{}s(t)\vert{} \le V_{\text{sat}}\) (souvent \(V_{\text{sat}} \approx 12\text{ à }15\text{ V}\)).
	• Saturation en vitesse de balayage (Slew Rate \(\sigma \)) : Limitation de la dérivée temporelle de la sortie : \(\left\vert{}\frac{\mathrm{d}s}{\mathrm{d}t}\right\vert{} \le \sigma\). Pour un signal sinusoïdal \(s(t) = S_m \cos(\omega t)\), il y a distorsion dès que \(S_m \omega > \sigma\).
	• Comportement passe-bas du 1er ordre : En régime linéaire, le gain différentiel dépend de la fréquence selon \(\underline{\mu}(j\omega) = \frac{\mu_0}{1 + j\frac{\omega}{\omega_c}}\), avec un produit gain-bande passante constant : \(\mu_0 \omega_c = \text{cste}\).
• Stabilité d'un montage à ALI : L'existence d'une rétroaction sur l'entrée \(e^{-}\) est une condition nécessaire (mais pas toujours suffisante en haute fréquence) pour espérer un fonctionnement stable en régime linéaire. En l'absence de rétroaction négative (boucle ouverte ou rétroaction uniquement sur \(e^{+}\)), le régime linéaire est instable et l'ALI bascule en saturation.
• Repliement de spectre (Aliasing) : Si la fréquence d'échantillonnage \(f_{e}\) est trop faible devant les composantes spectrales du signal, les motifs du spectre échantillonné se chevauchent : les hautes fréquences se replient dans la bande basse et créent de fausses basses fréquences indiscernables du vrai signal.

3. Théorèmes et Lois du programme

• Condition de Barkhausen (Oscillateurs quasi-sinusoïdaux) : Pour un système bouclé constitué d'une chaîne directe de gain \(\underline{A}(j\omega)\) et d'une chaîne de retour de gain \(\underline{B}(j\omega)\), le démarrage et l'entretien d'oscillations sinusoïdales à la pulsation \(\omega _{0}\) nécessitent que le gain de boucle vérifie :
\(\underline{A}(j\omega _{0})\underline{B}(j\omega _{0})=1\iff \begin{cases}|{}\underline{A}(j\omega _{0})\underline{B}(j\omega _{0})|{}=1&\text{(condition\ d}^{\prime }\text{amplitude)}\\ \arg \big(\underline{A}(j\omega _{0})\underline{B}(j\omega _{0})\big)=0\mathinner{\;\left(\mod \,2\pi \right)}&\text{(condition\ de\ phase)}\end{cases}\)
(En pratique, on choisit un gain légèrement supérieur à 1 au démarrage pour amplifier le bruit, et la non-linéarité de saturation de l'ALI limite l'amplitude).
• Critère de Nyquist-Shannon : Pour pouvoir reconstruire sans perte d'information un signal analogique de spectre borné de fréquence maximale \(f_{\max }\), la fréquence d'échantillonnage \(f_{e}\) doit vérifier :
\(f_{e}>2f_{\max }\)
(Pour garantir ce critère avant numérisation, on place toujours un filtre passe-bas anti-repliement de fréquence de coupure \(f_c \le \frac{f_e}{2}\) avant le CAN).

4. Démonstrations exigibles aux concours

5. Étude des montages linéaires fondamentaux à ALI idéal (en posant \(i^+ = i^- = 0\) et \(V^+ = V^-\), puis en appliquant Millman ou les ponts diviseurs) :
	• Suiveur : \(s = e\) (impédance d'entrée infinie, impédance de sortie nulle \(\implies \) adaptateur d'impédance parfait).
	• Amplificateur non-inverseur : \(s = \left(1 + \frac{R_2}{R_1}\right)e\).
	• Amplificateur inverseur : \(s = -\frac{R_2}{R_1}e\) (attention : son impédance d'entrée vaut \(R_{1}\), elle n'est pas infinie !).
	• Intégrateur / Dérivateur : En remplaçant une résistance par un condensateur (ex. \(\underline{H}(j\omega) = -\frac{1}{jRC\omega}\) pour l'intégrateur inverseur ; savoir expliquer pourquoi on ajoute une résistance en parallèle du condensateur pour éviter la dérive due aux courants de polarisation).
6. Effet de la bande passante finie de l'ALI réel : Prendre un montage amplificateur non-inverseur avec un ALI réel de fonction de transfert \(\underline{\mu}(j\omega) = \frac{\mu_0}{1 + j\omega/\omega_c}\), établir la fonction de transfert en boucle fermée \(\underline{H}(j\omega)\) et montrer que le produit Gain statique \(\times \) Bande passante est conservé (\(G_0 \omega'_c \approx \mu_0 \omega_c\)).
7. Comparateur à hystérésis (Trigger de Schmitt) :
	• Montage à rétroaction positive sur \(e^{+}\).
	• Calculer les deux tensions de basculement \(V_{\text{basc}}^{+}\) et \(V_{\text{basc}}^{-}\) en résolvant l'équation seuil \(\varepsilon = V^+ - V^- = 0\) pour \(s = +V_{\text{sat}}\) et \(s = -V_{\text{sat}}\).
	• Tracer le cycle d'hystérésis \(s(e)\).
8. Étude complète de l'oscillateur à pont de Wien :
	• Associer un filtre passe-bande de Wien (association série \(RC\) et parallèle \(RC\)) à un amplificateur non-inverseur de gain \(K = 1 + \frac{R_2}{R_1}\).
	• Établir l'équation différentielle du 2e ordre vérifiée par la sortie \(s(t)\) : \(\frac{\mathrm{d}^2 s}{\mathrm{d}t^2} + \frac{3 - K}{RC}\frac{\mathrm{d}s}{\mathrm{d}t} + \frac{1}{(RC)^2}s = 0\).
	• En déduire la condition de démarrage des oscillations (\(K > 3 \iff R_2 > 2R_1\)) et la fréquence d'oscillation \(f_0 = \frac{1}{2\pi RC}\).
9. Filtrage numérique (lien avec l'informatique en MPI) :
	• Discretiser une équation différentielle du 1er ordre \(\tau \frac{\mathrm{d}s}{\mathrm{d}t} + s = e\) par la méthode d'Euler explicite (\(\frac{\mathrm{d}s}{\mathrm{d}t}(n T_e) \approx \frac{s_{n+1} - s_n}{T_e}\)) ou implicite pour établir l'équation de récurrence linéaire liant \(s_{n}\) et \(e_{n}\) (filtre récursif RII).

---

1. Définitions et notions complémentaires

• Caractéristiques d'un signal périodique (MP2I) :
	• Valeur moyenne : \(\langle s(t) \rangle_T = \frac{1}{T}\int_0^T s(t)\,\mathrm{d}t\) (composante continue a₀ de la série de Fourier).
	• Composante alternative : \(s_{\text{alt}}(t) = s(t) - \langle s(t) \rangle_T\).
	• Spectre d'un signal : Représentation des amplitudes \(c_{n}\) (et parfois des phases \(\varphi _{n}\)) en fonction de la fréquence \(f_n = n f\).
• Modulation et Démodulation d'amplitude (MPI — classique des sujets et TP) :
	• Signal modulant s(t) : Signal basse fréquence (BF) contenant l'information à transmettre (ex. voix, musique).
	• Porteuse p(t) : Signal sinusoïdal haute fréquence (HF) \(p(t) = P_m \cos(\omega_p t)\) avec \(f_p \gg f_{\text{signal}}\).
	• Taux de modulation (m) : Pour un signal modulé \(u(t) = A\big(1 + m \cos(\omega_s t)\big)\cos(\omega_p t)\), \(m \in [0, 1]\) mesure la profondeur de modulation. Si m > 1, il y a surmodulation (l'enveloppe est déformée, la détection d'enveloppe échoue).
• Gabarit d'un filtre (MPI) : Spécification graphique imposant les zones autorisées et interdites pour le gain \(G_{\text{dB}}(\omega)\) (bande passante avec ondulation maximale tolérée, bande atténuée avec atténuation minimale exigée, zone de transition).

2. Propriétés et Composants non-linéaires (souvent en document ou TP)

• La diode idéale (sans seuil) :
	• Passante (i > 0) : Équivalente à un fil (u = 0).
	• Bloquée (u < 0) : Équivalente à un interrupteur ouvert (i = 0).
(Avec seuil \(V_s \approx 0{,}6\text{ V}\), elle devient passante dès que \(u \ge V_s\)).
• Le multiplieur analogique (AD633 en TP) : Composant délivrant une tension de sortie proportionnelle au produit de deux tensions d'entrée : s(t) = k ⋅ e₁(t) e₂(t) (avec typiquement k = 0,1 V⁻¹). Utilisé pour la modulation d'amplitude et la détection synchrone.
• Bruit de quantification (CAN) : L'erreur maximale de quantification commise lors de la numérisation vaut \(\pm \frac{q}{2}\) (ou q selon le mode d'arrondi/troncature), avec \(q = \frac{\Delta U}{2^N}\).
• Impédances de l'oscilloscope et du GBF (Capable expérimental exigible) :
	• Un GBF réel possède une résistance interne de sortie \(r_g = 50\,\Omega\).
	• Une voie d'oscilloscope possède une impédance d'entrée élevée (\(R_{\text{osc}} = 1\,\text{M}\Omega\) en parallèle avec une capacité parasite \(C_{\text{osc}} \approx 15\text{ à }30\text{ pF}\), non négligeable en haute fréquence !).
	• Problème de masse commune : Les bornes noires (masses) d'un GBF et des voies d'un oscilloscope sont toutes reliées à la terre. Brancher deux masses en deux points différents d'un circuit court-circuite la portion de circuit située entre ces deux points.

3. Théorèmes et Relations complémentaires

• Relation de Parseval (Énergie / Puissance d'un signal périodique) : Le carré de la valeur efficace totale d'un signal périodique est égal à la somme des carrés de sa valeur moyenne et des valeurs efficaces de toutes ses harmoniques :
\(S_{\text{eff}}^{2}=a_{0}^{2}+\sum _{n=1}^{+\infty }S_{n,\text{eff}}^{2}=a_{0}^{2}+\sum _{n=1}^{+\infty }\frac{c_{n}^{2}}{2}\)
• Spectre d'un signal modulé en amplitude (avec porteuse) :
\(u(t)=A\big(1+m\cos (\omega _{s}t)\big)\cos (\omega _{p}t)=A\cos (\omega _{p}t)+\frac{mA}{2}\cos \big((\omega _{p}-\omega _{s})t\big)+\frac{mA}{2}\cos \big((\omega _{p}+\omega _{s})t\big)\)
Le spectre est composé de 3 raies : la porteuse à \(f_{p}\) et deux raies latérales à \(f_p - f_s\) et \(f_p + f_s\) (largeur spectrale totale : \(2f_{s}\)).

4. Démonstrations et Savoir-faire qui tombent régulièrement

5. Détection d'enveloppe (Démodulation AM par diode + RC parallèle) :
	• Savoir expliquer le fonctionnement alterné (charge rapide de C quand la diode est passante, décharge lente dans R quand la diode est bloquée).
	• Établir la double condition sur la constante de temps τ = RC pour une bonne démodulation :
\(T_{p}\ll \tau \ll T_{s}\quad \left(\text{soit\ }f_{s}\ll \frac{1}{2\pi RC}\ll f_{p}\right)\)
(Trop faible : ondulation résiduelle à la fréquence de la porteuse ; trop grande : décrochage de l'enveloppe lorsque le signal modulant décroît).
2. Détection synchrone (Démodulation par multiplieur + filtre passe-bas) :
	• Multiplier le signal modulé u(t) par un signal local synchronisé avec la porteuse \(p_{\text{loc}}(t) = P_0 \cos(\omega_p t)\), développer par linéarisation trigonométrique (\(\cos a \cos b = \frac{1}{2}[\cos(a-b)+\cos(a+b)]\)) et montrer qu'un filtre passe-bas élimine les composantes à \(2f_{p}\) pour restituer le signal BF s(t) (y compris en cas de surmodulation m > 1 !).
3. Oscillateur à relaxation (Multivibrateur astable à ALI) :
	• Très classique à l'oral ! Associer un comparateur à hystérésis non-inverseur (rétroaction sur e⁺) et un circuit RC (rétroaction sur e⁻).
	• Établir l'expression de la période des oscillations carrées \(T = 2 RC \ln\left(1 + \frac{2R_1}{R_2}\right)\) en résolvant la charge/décharge exponentielle du condensateur entre les deux seuils de basculement \(\pm V_{\text{basc}}\).
4. Filtrage numérique — Filtre à Réponse Impulsionnelle Finie (RIF / moyenne glissante) :
	• En plus du filtre récursif (RII) issu de la discrétisation d'une équation différentielle, savoir analyser un filtre non-récursif simple du type \(s_n = \frac{1}{2}(e_n + e_{n-1})\) : calculer sa fonction de transfert discrète en posant \(e_n = \underline{E}_m e^{jn\omega T_e}\) et montrer que son gain s'annule pour \(f = \frac{f_e}{2}\) (comportement passe-bas).
5. Méthode de Lissajous à l'oscilloscope (Mode XY) :
	• Savoir déterminer le déphasage Δφ entre deux signaux sinusoïdaux de même fréquence en visualisant l'ellipse en mode XY : \(\vert{}\sin(\Delta\varphi)\vert{} = \frac{y_0}{Y_m} = \frac{x_0}{X_m}\) (où y₀ est l'ordonnée à l'origine et \(Y_{m}\) l'amplitude maximale).

