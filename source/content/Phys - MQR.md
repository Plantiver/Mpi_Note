---
deck: phys
---

1. Définitions et grandeurs fondamentales


Mécanique quantique (MP2I + MPI)

• Dualité onde-corpuscule (MP2I) :
	• Photon : Quantum d'énergie électromagnétique de masse nulle, d'énergie \(E = h\nu = \hbar\omega\) et de quantité de mouvement \(\vec{p} = \hbar\vec{k}\) (avec \(p = \frac{h}{\lambda}\)).
	• Relation de de Broglie : À toute particule matérielle de quantité de mouvement p, on associe une longueur d'onde \(\lambda = \frac{h}{p}\) (soit \(\lambda = \frac{h}{mv}\) en régime non relativiste).
• Fonction d'onde ψ(x,t) (MP2I + MPI) :
	• Grandeur complexe décrivant l'état quantique d'une particule dans l'espace.
	• Densité de probabilité de présence : \(\rho(x,t) = \vert\psi(x,t)\vert^2\) (la probabilité de trouver la particule dans \([x, x+\mathrm{d}x]\) à l'instant t est \(\mathrm{d}P = \vert\psi(x,t)\vert^2 \mathrm{d}x\)).
	• Condition de normalisation : \(\int_{-\infty}^{+\infty} \vert\psi(x,t)\vert^2 \,\mathrm{d}x = 1\).
• États stationnaires et Quantification (MP2I + MPI) :
	• État stationnaire : État d'énergie E bien définie, dont la fonction d'onde s'écrit à variables séparées : \(\psi(x,t) = \varphi(x) e^{-i\frac{E}{\hbar}t}\). La densité de probabilité de présence \(\vert\psi(x,t)\vert^2 = \vert\varphi(x)\vert^2\) est indépendante du temps.
	• État lié : État d'énergie E < V(±∞) dans lequel la particule est confinée dans une région finie de l'espace (\(\lim_{\vert x\vert \to \infty} \varphi(x) = 0\)) ; son énergie est quantifiée (spectre discret).
	• État de diffusion : État d'énergie E > V(+∞) ou V(-∞) ; le spectre d'énergie est continu.
	• Dégénérescence : Un niveau d'énergie \(E_{n}\) est dégénéré d'ordre \(g_{n}\) s'il existe \(g_{n}\) états stationnaires linéairement indépendants ayant cette même énergie.
• Courant de probabilité j(x,t) (MPI) :
	• Densité de flux de probabilité associée à ψ(x,t) (en s⁻¹ à 1D) :
\(j(x,t)=\frac{\hbar }{2im}\left(\psi ^{*}\frac{\partial \psi }{\partial x}-\psi \frac{\partial \psi ^{*}}{\partial x}\right)=\frac{\hbar }{m}\>\mathrm{Im}\>\left(\psi ^{*}\frac{\partial \psi }{\partial x}\right)\)
• Coefficients de réflexion et de transmission (MPI) :
	• Pour une onde incidente rencontrant une marche ou une barrière de potentiel : \(R = \frac{\vert j_{\text{réfl}}\vert}{\vert j_{\text{inc}}\vert}\) et \(T = \frac{\vert j_{\text{trans}}\vert}{\vert j_{\text{inc}}\vert}\).

Physique statistique (MPI)

• Micro-état et Macro-état :
	• Micro-état : Configuration microscopique complète du système (positions et impulsions de toutes les particules, ou ensemble des nombres quantiques individuels).
	• Macro-état : État défini par quelques grandeurs macroscopiques (E, V, N, T, P). Un même macro-état est réalisé par un très grand nombre Ω de micro-états accessibles.
• Système isolé (ensemble microcanonique) : Système d'énergie E fixée (à δ E près), de volume V et de nombre de particules N fixés.
• Système en contact avec un thermostat (ensemble canonique) : Système de volume V et de nombre de particules N fixés, pouvant échanger de l'énergie avec un thermostat à la température T.
• Fonction de partition canonique (Z) : Somme sur tous les micro-états i d'énergie \(E_{i}\) (ou somme sur les niveaux d'énergie \(E_{n}\) de dégénérescence \(g_{n}\)) :
\(Z=\sum _{i}e^{-\beta E_{i}}=\sum _{n}g_{n}e^{-\beta E_{n}}\quad \text{avec\ }\beta =\frac{1}{k_{B}T}\)
• Énergie moyenne (\(\langle E \rangle\)) : \(\langle E \rangle = \sum_{i} P_i E_i = -\frac{\partial \ln Z}{\partial \beta} = k_B T^2 \frac{\partial \ln Z}{\partial T}\).

2. Propriétés essentielles


Mécanique quantique

• Inégalité de Heisenberg spatiale (MP2I) : Pour un paquet d'ondes d'extension spatiale Δ x et d'extension en impulsion \(\Delta p_x\), on a \(\Delta x \cdot \Delta p_x \gtrsim \hbar\) (empêche la localisation simultanée exacte en position et en vitesse).
• Conditions de raccordement de φ(x) (MPI) :
	• φ(x) est toujours continue partout.
	• Si le potentiel V(x) présente un saut fini, \(\frac{\mathrm{d}\varphi }{\mathrm{d}x}\) est également continue.
	• Si le potentiel présente une paroi infinie (V → +∞), φ(x) = 0 sur la paroi et \(\frac{\mathrm{d}\varphi }{\mathrm{d}x}\) est discontinue.
• Propriétés du courant de probabilité (MPI) :
	• Pour une onde plane \(\varphi(x) = A e^{ikx}\) : \(j = \frac{\hbar k}{m}\vert A\vert^2 = v \vert A\vert^2\).
	• Pour un état lié stationnaire (φ(x) réelle) : j = 0.
	• Conservation de la probabilité : R + T = 1.
• Effet tunnel (MPI) : Franchissement par une particule d'énergie E d'une barrière de potentiel de hauteur V₀ > E et de largeur L (impossible en mécanique classique). Dans la barrière, la fonction d'onde est évanescente (décroissance exponentielle en \(e^{-\kappa x}\) avec \(\kappa = \frac{\sqrt{2m(V_0 - E)}}{\hbar}\)).

Physique statistique

• Postulat fondamental (équiprobabilité microcanonique) : Pour un système isolé à l'équilibre thermodynamique, tous les micro-états accessibles (compatibles avec les contraintes macroscopiques E, V, N) ont la même probabilité d'être réalisés : \(P_i = \frac{1}{\Omega}\).
• Factorisation de la fonction de partition :
	• Pour N sous-systèmes discernables et indépendants : \(Z = \prod_{k=1}^N z_k\) (soit \(Z = z^N\) s'ils sont identiques, d'où \(\langle E \rangle = N \langle \varepsilon \rangle\)).
	• Pour N particules indiscernables et indépendantes (dans la limite classique diluée, gaz parfait) : \(Z = \frac{z^N}{N!}\).
• Limites haute et basse température :
	• Basse température (\(k_B T \ll \Delta E\)) : Le système se fige dans son état fondamental E₀ (gel des degrés de liberté, capacité thermique \(C_V \to 0\)).
	• Haute température (\(k_B T \gg \Delta E\)) : Tous les niveaux accessibles sont peuplés de manière quasi uniforme ; on retrouve les résultats classiques (équipartition de l'énergie).

3. Théorèmes et Lois du programme

• Équation de Schrödinger à 1D (MPI) :
	• Dépendante du temps : \(i\hbar \frac{\partial \psi(x,t)}{\partial t} = -\frac{\hbar^2}{2m}\frac{\partial^2 \psi(x,t)}{\partial x^2} + V(x)\psi(x,t)\).
	• Indépendante du temps (états stationnaires) : \(-\frac{\hbar^2}{2m}\frac{\mathrm{d}^2 \varphi(x)}{\mathrm{d}x^2} + V(x)\varphi(x) = E\varphi(x)\).
• Équation locale de conservation de la probabilité (MPI) :
\(\frac{\partial |\psi (x,t)|^{2}}{\partial t}+\frac{\partial j(x,t)}{\partial x}=0\)
(En régime stationnaire : \(\frac{\mathrm{d}j}{\mathrm{d}x} = 0 \implies j(x) = \text{cste}\)).
• Entropie statistique — Formule de Boltzmann (MPI) : Pour un système isolé admettant Ω micro-états accessibles :
\(S=k_{B}\ln \Omega \)
• Facteur de Boltzmann (distribution canonique — MPI) : Pour un système en équilibre avec un thermostat à la température T, la probabilité d'occuper un micro-état i d'énergie \(E_{i}\) est :
\(P_{i}=\frac{e^{-\beta E_{i}}}{Z}=\frac{e^{-E_{i}/(k_{B}T)}}{Z}\)
(Et la probabilité d'avoir l'énergie \(E_{n}\) dégénérée \(g_{n}\) fois est \(P(E_n) = \frac{g_n e^{-\beta E_n}}{Z}\)).
• Théorème d'équipartition de l'énergie (admis — MPI) : Dans le cadre de la physique statistique classique, chaque degré de liberté quadratique (en position ou en impulsion) présent dans l'énergie microscopique du système contribue pour \(\frac{1}{2} k_B T\) à son énergie moyenne à l'équilibre thermodynamique.

4. Démonstrations et classiques qui tombent régulièrement aux concours


Mécanique quantique

• Puits de potentiel infini 1D de largeur L (MP2I + MPI — incontournable) :
	• Résolution de l'équation de Schrödinger stationnaire sur \([0,L]\) avec φ(0) = φ(L) = 0.
	• Quantification du vecteur d'onde \(k_n = \frac{n\pi}{L}\) (\(n \in \mathbb{N}^*\)) et de l'énergie \(E_n = \frac{n^2 h^2}{8 m L^2} = \frac{n^2 \pi^2 \hbar^2}{2 m L^2}\).
	• Normalisation de la fonction d'onde : \(\varphi_n(x) = \sqrt{\frac{2}{L}}\sin\left(\frac{n\pi x}{L}\right)\) et calcul de probabilités de présence.
• Puits de potentiel fini symétrique 1D (MPI) :
	• Recherche des états liés (-V₀ < E < 0), séparation en solutions paires et impaires, continuité de φ et φ' en x = ± L/2, résolution graphique de l'équation transcendante donnant le nombre fini d'états liés (existence d'au moins un état lié pair quelle que soit la profondeur).
• Marche de potentiel 1D (MPI) :
	• Calcul de R et T pour E > V₀ : \(R = \left(\frac{k_1 - k_2}{k_1 + k_2}\right)^2\) et \(T = \frac{4 k_1 k_2}{(k_1 + k_2)^2}\) (vérification de R + T = 1).
	• Cas E < V₀ : onde évanescente dans la région x > 0, profondeur de pénétration \(\delta = \frac{1}{\kappa} = \frac{\hbar}{\sqrt{2m(V_0 - E)}}\), réflexion totale (R = 1, T = 0).
• Barrière de potentiel rectangulaire et Effet tunnel (MPI — très fréquent) :
	• Écriture des ondes dans les 3 zones, raccordements, et expression approchée de la transmission dans la limite d'une barrière épaisse (\(\kappa L \gg 1\)) :
\(T\approx \frac{16E(V_{0}-E)}{V_{0}^{2}}e^{-2\kappa L}\)
	• Applications classiques : microscope à effet tunnel (STM), radioactivité α, fusion thermonucléaire.
• Démonstration de l'équation de conservation de la probabilité : À partir de l'équation de Schrödinger et de sa conjuguée.
• Superposition de deux états stationnaires (battements quantiques) : Pour \(\psi(x,t) = c_1 \varphi_1(x)e^{-iE_1 t/\hbar} + c_2 \varphi_2(x)e^{-iE_2 t/\hbar}\), montrer que \(\vert\psi(x,t)\vert^2\) oscille à la pulsation de Bohr \(\omega_{21} = \frac{E_2 - E_1}{\hbar}\).

Physique statistique

• Démonstration de \(\langle E \rangle = -\frac{\partial \ln Z}{\partial \beta}\) et de la capacité thermique \(C_V = \frac{\partial \langle E \rangle}{\partial T}\) : À partir de \(P_i = \frac{e^{-\beta E_i}}{Z}\).
• Système à deux niveaux d'énergie (0 et ε — modèle du paramagnétisme de spin 1/2) :
	• Calcul de \(z = 1 + e^{-\beta\varepsilon}\), populations P₀ et P₁, énergie moyenne \(\langle E \rangle = \frac{N\varepsilon}{1 + e^{\beta\varepsilon}}\), capacité thermique \(C_V(T)\) (pic de Schottky), aimantation \(M = N\mu_B \tanh\left(\frac{\mu_B B}{k_B T}\right)\) et loi de Curie à haute température (\(\chi \propto \frac{1}{T}\)).
• Oscillateur harmonique quantique 1D (\(E_n = (n + \frac{1}{2})\hbar\omega_0\)) :
	• Calcul de \(z = \frac{e^{-\beta\hbar\omega_0/2}}{1 - e^{-\beta\hbar\omega_0}}\) (série géométrique), énergie moyenne \(\langle E \rangle = \frac{\hbar\omega_0}{2} + \frac{\hbar\omega_0}{e^{\beta\hbar\omega_0} - 1}\), capacité thermique \(C_V(T)\) (modèle d'Einstein des solides cristallins : \(C_V \to 3Nk_B = 3nR\) à haute température — loi de Dulong et Petit — et \(C_V \to 0\) exponentiellement à basse température).
• Distribution des vitesses de Maxwell-Boltzmann (gaz parfait classique) :
	• Probabilité qu'une molécule ait une vitesse entre v et \(v+\mathrm{d}v\) : \(\mathrm{d}P(v) = 4\pi \left(\frac{m}{2\pi k_B T}\right)^{3/2} v^2 \exp\left(-\frac{mv^2}{2k_B T}\right)\mathrm{d}v\), vitesse la plus probable \(v_p = \sqrt{\frac{2k_B T}{m}}\), vitesse moyenne \(\langle v \rangle = \sqrt{\frac{8k_B T}{\pi m}}\), vitesse quadratique \(v^* = \sqrt{\frac{3k_B T}{m}}\).
• Atmosphère isotherme par le facteur de Boltzmann : Retrouver \(n^*(z) = n_0^* \exp\left(-\frac{mgz}{k_B T}\right)\) à partir de l'énergie potentielle \(E_p(z) = mgz\).

---

1. Définitions et grandeurs complémentaires

• Spectroscopie atomique et moléculaire (MP2I + MPI) :
	• Émission spontanée, émission stimulée, absorption : Transitions radiatives entre deux niveaux d'énergie E₁ < E₂ accompagnées de l'émission ou de l'absorption d'un photon de fréquence \(\nu = \frac{E_2 - E_1}{h}\) (relation de Bohr).
	• Inversion de population : Situation hors équilibre thermodynamique où le niveau excité E₂ est plus peuplé que le niveau fondamental E₁ (N₂ > N₁), condition nécessaire à l'amplification lumineuse (principe du laser).
• Physique statistique — Thermodynamique statistique (MPI) :
	• Entropie statistique dans l'ensemble canonique (formule de Gibbs-Shannon) : \(S = -k_B \sum_i P_i \ln P_i\).
	• Énergie libre (F) : \(F = \langle E \rangle - TS = -k_B T \ln Z\) (permet de retrouver l'entropie \(S = -\left(\frac{\partial F}{\partial T}\right)_V\) et la pression \(P = -\left(\frac{\partial F}{\partial V}\right)_T\)).
	• Température statistique microcanonique : \(\frac{1}{T} = \left(\frac{\partial S}{\partial E}\right)_{V,N} = k_B \left(\frac{\partial \ln \Omega}{\partial E}\right)_{V,N}\).

2. Propriétés et Théorèmes complémentaires

• Effet photoélectrique (MP2I — grand classique de cours et d'oral) :
	• Existence d'une fréquence seuil \(\nu_s = \frac{W_s}{h}\) (où \(W_{s}\) est le travail d'extraction du métal) en deçà de laquelle aucun électron n'est arraché, quelle que soit la puissance lumineuse.
	• Énergie cinétique maximale des photoélectrons émis : \(E_{c,\max} = h\nu - W_s\).
• Inégalité de Heisenberg temps-énergie (MP2I) :
	• \(\Delta E \cdot \Delta t \gtrsim \hbar\) (relie la durée de vie finie τ d'un état excité à la largeur naturelle \(\Delta E \sim \frac{\hbar}{\tau}\) de la raie spectrale émise).
• Limites du théorème d'équipartition de l'énergie (MPI) :
	• Échec du théorème classique à basse température (gel des degrés de liberté de rotation puis de vibration du gaz parfait diatomique expliquant l'évolution de \(C_{V,m}(T)\) de \(\frac{3}{2}R \to \frac{5}{2}R \to \frac{7}{2}R\), et chute de \(C_V(T)\) des solides vers 0).
• Fluctuations relatives d'énergie dans l'ensemble canonique (MPI) :
	• Variance de l'énergie : \(\sigma_E^2 = \langle E^2 \rangle - \langle E \rangle^2 = k_B T^2 C_V\).
	• À la limite thermodynamique (N → +∞, avec \(\langle E \rangle \propto N\) et \(C_V \propto N\)), les fluctuations relatives tendent vers zéro en \(\frac{\sigma_E}{\langle E \rangle} \propto \frac{1}{\sqrt{N}} \to 0\) (équivalence des ensembles microcanonique et canonique).

3. Démonstrations et classiques qui tombent régulièrement aux concours

• Démonstration du facteur de Boltzmann \(P_i = \frac{e^{-\beta E_i}}{Z}\) à partir du postulat microcanonique (MPI — question de cours classique) :
	• Considérer l'ensemble isolé \(\{ \text{Système } \mathcal{S} + \text{Thermostat } \mathcal{T} \}\) d'énergie totale \(E_{\text{tot}} = E_i + E_{\mathcal{T}}\), écrire \(P_i \propto \Omega_{\mathcal{T}}(E_{\text{tot}} - E_i) = \exp\left(\frac{S_{\mathcal{T}}(E_{\text{tot}} - E_i)}{k_B}\right)\), et effectuer un développement limité à l'ordre 1 de \(S_{\mathcal{T}}\) en utilisant \(E_i \ll E_{\text{tot}}\) et \(\frac{\partial S_{\mathcal{T}}}{\partial E_{\mathcal{T}}} = \frac{1}{T}\).
• Démonstration des fluctuations d'énergie \(\sigma_E^2 = k_B T^2 C_V\) (MPI) :
	• Dériver deux fois \(\ln Z\) par rapport à β : \(\frac{\partial^2 \ln Z}{\partial \beta^2} = \langle E^2 \rangle - \langle E \rangle^2 = -\frac{\partial \langle E \rangle}{\partial \beta} = k_B T^2 \frac{\partial \langle E \rangle}{\partial T}\).
• Retrouver l'équation d'état et l'énergie interne du gaz parfait monoatomique via la fonction de partition canonique (MPI) :
	• Calculer \(z_{\text{trans}} = \iiint \frac{\mathrm{d}^3 r \, \mathrm{d}^3 p}{h^3} e^{-\beta \frac{p^2}{2m}} = \frac{V}{\lambda_{\text{th}}^3}\) (avec la longueur d'onde thermique de de Broglie \(\lambda_{\text{th}} = \frac{h}{\sqrt{2\pi m k_B T}}\)), en déduire \(Z = \frac{z_{\text{trans}}^N}{N!}\), puis \(\langle E \rangle = \frac{3}{2} N k_B T\) et \(P = -\left(\frac{\partial F}{\partial V}\right)_T = \frac{N k_B T}{V}\).
• Étude du puits infini 2D / 3D (boîte quantique — MPI) :
	• Séparation des variables \(\varphi(x,y,z) = \varphi_x(x)\varphi_y(y)\varphi_z(z)\), quantification \(E_{n_x, n_y, n_z} = \frac{h^2}{8m}\left(\frac{n_x^2}{L_x^2} + \frac{n_y^2}{L_y^2} + \frac{n_z^2}{L_z^2}\right)\), et notion de dégénérescence lorsque \(L_x = L_y = L_z\) (ex. \(E_{2,1,1} = E_{1,2,1} = E_{1,1,2}\), dégénérescence d'ordre 3).
• Molécule d'ammoniac NH₃ / Puits double symétrique (MPI — classique des sujets d'écrit) :
	• Modélisation de l'inversion de la molécule par effet tunnel à travers une barrière centrale, levée de dégénérescence entre l'état symétrique E₊ et antisymétrique E₋ (Δ E = E₋ - E₊ = hν ≈ 24 GHz, principe du maser).


