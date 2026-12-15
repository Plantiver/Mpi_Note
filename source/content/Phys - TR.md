---
deck: phys
---

1. Définitions et grandeurs fondamentales

• Système et état thermodynamique (MP2I) :
	• Système fermé (pas d'échange de matière), ouvert (échange de matière et d'énergie), isolé (aucun échange).
	• Variables d'état : extensives (proportionnelles à la quantité de matière : V, m, n, U, H, S) vs intensives (indépendantes de la taille du système : P, T, ρ).
	• Équilibre thermodynamique : homogénéité des grandeurs intensives (P, T uniformes et constantes) et absence de flux macroscopiques.
• Transformations (MP2I) :
	• Quasi-statique (suite d'états d'équilibre), réversible (quasi-statique et sans phénomènes dissipatifs : frottements, gradients finis de T ou P), isotherme (T = cste), monotherme (\(T_{\text{ext}} = \text{cste}\)), isobare (P = cste), monobare (\(P_{\text{ext}} = \text{cste}\)), isochore (V = cste), adiabatique (Q = 0), isentropique (Δ S = 0).
• Fonctions d'état et Capacités thermiques (MP2I) :
	• Énergie interne U, Enthalpie H = U + PV, Entropie S.
	• Capacité thermique à volume constant \(C_V = \left(\frac{\partial U}{\partial T}\right)_V\) et à pression constante \(C_P = \left(\frac{\partial H}{\partial T}\right)_P\) (grandeurs massiques \(c_v, c_p\) ou molaires \(C_{v,m}, C_{p,m}\)).
	• Coefficient adiabatique \(\gamma = \frac{C_P}{C_V}\).
• Transitions de phase (MP2I) :
	• Corps pur diphasé : titre massique en vapeur \(x_v = \frac{m_v}{m_{\text{tot}}}\) (et \(x_\ell = 1 - x_v\)).
	• Enthalpie (et entropie) massique de changement d'état à la température T : \(\Delta_{\text{vap}} h(T) = h_v(T) - h_\ell(T) = L_{\text{vap}}(T) > 0\), et \(\Delta_{\text{vap}} s(T) = \frac{\Delta_{\text{vap}} h(T)}{T}\).
	• Point triple (coexistence solide-liquide-gaz) et point critique (fin de la courbe de vaporisation, au-delà : fluide supercritique).
• Machines thermiques (MP2I + MPI) :
	• Cycle ditherme (échange avec deux sources idéales de températures \(T_{C}\) et \(T_{F}\) avec \(T_C > T_F\)).
	• Moteur (W < 0, \(Q_C > 0\), \(Q_F < 0\)), récepteur frigorifique (W > 0, \(Q_F > 0\), \(Q_C < 0\)), pompe à chaleur (W > 0, \(Q_C < 0\), \(Q_F > 0\)).
	• Rendement d'un moteur : \(\eta = \frac{\text{énergie utile}}{\text{énergie coûteuse}} = \frac{-W}{Q_C}\).
	• Efficacité (COP) : \(e_{\text{frigo}} = \frac{Q_F}{W}\) et \(e_{\text{PAC}} = \frac{-Q_C}{W}\).
• Transferts thermiques (MPI) :
	• Trois modes : conduction (diffusion thermique sans mouvement macroscopique de matière), convection (transport par mouvement d'un fluide), rayonnement (ondes électromagnétiques, loi de Stefan-Boltzmann \(\Phi_{\text{ray}} = \sigma S T^4\)).
	• Vecteur densité de courant thermique \(\vec{j}_{\text{th}}\) (en W⋅m⁻²) et flux thermique \(\Phi = \iint_{\Sigma} \vec{j}_{\text{th}} \cdot \mathrm{d}\vec{S} = \frac{\delta Q}{\mathrm{d}t}\) (en W).
	• Conductivité thermique λ (en W⋅m⁻¹⋅K⁻¹), diffusivité thermique \(D_{\text{th}} = \frac{\lambda}{\rho c}\) (en m²⋅s⁻¹), résistance thermique \(R_{\text{th}} = \frac{T_1 - T_2}{\Phi}\) (en K⋅W⁻¹).

2. Propriétés essentielles

• Modèle du Gaz Parfait (GP) :
	• Équation d'état : \(PV = nRT = N k_B T\) (ou \(P = \rho \frac{R}{M} T\)).
	• 1re loi de Joule : U ne dépend que de T (\(\mathrm{d}U = C_V \mathrm{d}T\)).
	• 2e loi de Joule : H ne dépend que de T (\(\mathrm{d}H = C_P \mathrm{d}T\)).
	• GP monoatomique (GPM) : \(U = \frac{3}{2}nRT\), \(C_{V,m} = \frac{3}{2}R\), \(C_{P,m} = \frac{5}{2}R\), \(\gamma = \frac{5}{3}\).
	• GP diatomique (GPD, à température ambiante) : \(U = \frac{5}{2}nRT\), \(C_{V,m} = \frac{5}{2}R\), \(C_{P,m} = \frac{7}{2}R\), \(\gamma = \frac{7}{5} = 1{,}4\).
• Modèle de la Phase Condensée Indilatable et Incompressible (PCII) :
	• \(V = \text{cste} \implies \delta W = -P_{\text{ext}}\mathrm{d}V = 0\).
	• \(C_P = C_V = C\), et \(\mathrm{d}U \approx \mathrm{d}H = C\mathrm{d}T = mc\mathrm{d}T\), \(\mathrm{d}S = C\frac{\mathrm{d}T}{T}\).
• Théorème des moments (règle du levier sur le diagramme de Clapeyron (P,v)) :
	• Pour un corps pur diphasé de volume massique v, \(v = (1 - x_v)v_\ell + x_v v_v \implies x_v = \frac{v - v_\ell}{v_v - v_\ell}\) (idem pour u, h, s).
• Régime stationnaire en transfert thermique (MPI) :
	• En l'absence de terme source interne (\(\mathcal{P}_{\text{vol}} = 0\)) et en régime permanent (\(\frac{\partial T}{\partial t} = 0\)), le flux thermique Φ est conservatif le long d'un tube de courant.
	• Association de résistances thermiques : \(R_{\text{th,eq}} = \sum R_{\text{th},k}\) en série ; \(\frac{1}{R_{\text{th,eq}}} = \sum \frac{1}{R_{\text{th},k}}\) en parallèle.

3. Théorèmes et Lois du programme

• Travail des forces de pression : \(\delta W_P = -P_{\text{ext}}\mathrm{d}V\) (soit \(\delta W_P = -P\mathrm{d}V\) si transformation mécaniquement réversible).
• Premier principe de la thermodynamique (système fermé) :
	• \(\Delta E_{\text{tot}} = \Delta U + \Delta E_c + \Delta E_p = W + Q\) (en forme différentielle : \(\mathrm{d}U + \mathrm{d}E_c + \mathrm{d}E_p = \delta W + \delta Q\)).
	• Pour une transformation monobare sans autre travail que les forces de pression et sans variation d'énergie mécanique : \(\Delta H = Q_P\).
• Deuxième principe de la thermodynamique (système fermé) :
	• \(\Delta S = S_{\text{éch}} + S_{\text{créée}}\) avec \(S_{\text{éch}} = \int \frac{\delta Q}{T_{\text{frontière}}}\) (soit \(\frac{Q}{T_{0}}\) avec un thermostat à T₀) et \(S_{\text{créée}} \ge 0\) (\(= 0 \iff\) réversible).
• Identités thermodynamiques (valables pour toute transformation infinitésimale d'un système homogène à composition fixe) :
	• \(\mathrm{d}U = T\mathrm{d}S - P\mathrm{d}V\)
	• \(\mathrm{d}H = T\mathrm{d}S + V\mathrm{d}P\)
• Relation de Mayer (pour un GP) : \(C_P - C_V = nR\) (d'où \(C_V = \frac{nR}{\gamma - 1}\) et \(C_P = \frac{\gamma nR}{\gamma - 1}\)).
• Lois de Laplace (GP à γ constant, transformation adiabatique et réversible) :
	• \(P V^\gamma = \text{cste}\), \(\quad T V^{\gamma - 1} = \text{cste}\), \(\quad T^\gamma P^{1 - \gamma} = \text{cste}\).
• Inégalité de Clausius et Théorème de Carnot (cycle ditherme) :
	• Inégalité de Clausius : \(\frac{Q_C}{T_C} + \frac{Q_F}{T_F} \le 0\) (= 0 pour un cycle réversible de Carnot).
	• Rendement maximal d'un moteur ditherme : \(\eta \le \eta_{\text{Carnot}} = 1 - \frac{T_F}{T_C}\).
	• Efficacités maximales : \(e_{\text{frigo}} \le \frac{T_F}{T_C - T_F}\) et \(e_{\text{PAC}} \le \frac{T_C}{T_C - T_F}\).
• Premier principe industriel (système ouvert en régime stationnaire — MPI) :
	• Pour un fluide de débit massique \(D_{m}\) traversant une machine entre l'entrée e et la sortie s :
\(D_{m}\left(\Delta h+\Delta e_{c}+\Delta e_{p}\right)=\mathcal{P}_{u}+\mathcal{P}_{\text{th}}\)
(où \(\Delta h = h_s - h_e\), \(\mathcal{P}_{u}\) est la puissance utile reçue par le fluide sur les parties mobiles, et \(\mathcal{P}_{\text{th}}\) la puissance thermique reçue).
• Loi de Fourier (conduction — MPI) : \(\vec{j}_{\text{th}} = -\lambda \vec{\nabla} T\).
• Loi de Newton (convection — MPI) : \(\Phi_{\text{conv}} = h S (T_{\text{paroi}} - T_{\text{fluide}})\) (où h est le coefficient de transfert conducto-convectif, en W⋅m⁻²⋅K⁻¹), donnant \(R_{\text{th,conv}} = \frac{1}{hS}\).
• Équation de la chaleur (1D et 3D — MPI) :
	• \(\rho c \frac{\partial T}{\partial t} = \lambda \Delta T + \mathcal{P}_{\text{vol}}\) (soit \(\frac{\partial T}{\partial t} = D_{\text{th}} \frac{\partial^2 T}{\partial x^2}\) à 1D sans terme source).

4. Démonstrations et classiques qui tombent régulièrement aux concours

• Thermodynamique des systèmes fermés (MP2I) :
	• Démonstration des lois de Laplace à partir du 1er principe, de \(\mathrm{d}U = C_V \mathrm{d}T\) et de PV = nRT.
	• Variation d'entropie d'un GP entre (P₁,V₁,T₁) et (P₂,V₂,T₂) via les identités thermodynamiques (\(\Delta S = C_V \ln\frac{T_2}{T_1} + nR\ln\frac{V_2}{V_1} = C_P \ln\frac{T_2}{T_1} - nR\ln\frac{P_2}{P_1}\)).
	• Détente de Joule-Gay-Lussac (dans le vide, isolée : \(W=0, Q=0 \implies \Delta U = 0 \implies T = \text{cste}\) pour un GP, calcul de \(S_{\text{créée}} = nR\ln\frac{V_2}{V_1} > 0\)).
	• Calorimétrie : température d'équilibre de deux corps mis en contact (avec ou sans fusion de glace) et calcul de \(S_{\text{créée}}\).
	• Étude complète des cycles moteurs et récepteurs classiques : Carnot, Beau de Rochas (Otto), Diesel, Joule-Brayton, Rankine / Hirn (diagramme (T,s) et (P,h) avec vapeur saturante pour les machines frigorifiques et centrales thermiques).
• Écoulements et systèmes ouverts (MPI) :
	• Démonstration du premier principe industriel par bilan sur un système fermé fictif entre t et \(t + \mathrm{d}t\).
	• Détente de Joule-Thomson (laminage à travers une paroi poreuse ou vanne : \(\mathcal{P}_u = 0, \mathcal{P}_{\text{th}} = 0, \Delta e_c \approx 0, \Delta e_p \approx 0 \implies \Delta h = 0\), détente isenthalpique).
	• Tuyère (accélération d'un gaz : \(\frac{v_s^2 - v_e^2}{2} = h_e - h_s = c_p(T_e - T_s)\)).
• Transferts thermiques (MPI — très fréquent) :
	• Démonstration de l'équation de la chaleur 1D par bilan enthalpique sur une tranche \([x, x+\mathrm{d}x]\) pendant \(\mathrm{d}t\).
	• Calcul de la résistance thermique d'un mur plan (\(R_{\text{th}} = \frac{e}{\lambda S}\)), d'un cylindre creux (\(R_{\text{th}} = \frac{\ln(R_2/R_1)}{2\pi\lambda L}\)) et d'une sphère creuse (\(R_{\text{th}} = \frac{1}{4\pi\lambda}\left(\frac{1}{R_1} - \frac{1}{R_2}\right)\)).
	• Ailette de refroidissement (bilan thermique en régime stationnaire avec pertes convectives latérales \(\implies \) équation \(\frac{\mathrm{d}^2\theta}{\mathrm{d}x^2} - \frac{h p}{\lambda S}\theta = 0\), profil exponentiel ou en \(\cosh \), flux évacué).
	• Approximation des régimes quasi-stationnaires en thermique (ex. refroidissement d'un corps homogène dans un fluide à T₀ : loi de Newton \(mc\frac{\mathrm{d}T}{\mathrm{d}t} = -hS(T - T_0)\), constante de temps \(\tau = \frac{mc}{hS}\), valide si nombre de Biot \(\text{Bi} = \frac{hL}{\lambda} \ll 1\)).
	• Analyse dimensionnelle sur l'équation de la diffusion thermique : temps caractéristique de diffusion \(\tau_{\text{diff}} \sim \frac{L^2}{D_{\text{th}}}\) (diffusion sur une distance \(L \propto \sqrt{D_{\text{th}} t}\)).

---

En croisant le programme officiel (MP2I/MPI) avec les classiques des concours (CCINP, Mines-Ponts, Centrale), il ne reste que quelques compléments précis à ajouter pour que la thermodynamique soit 100 % verrouillée :

1. Définitions et grandeurs complémentaires

• Modèle microscopique du gaz parfait monoatomique (MP2I) :
	• Vitesse quadratique moyenne : \(v^* = \sqrt{\langle v^2 \rangle} = \sqrt{\frac{3k_B T}{m}} = \sqrt{\frac{3RT}{M}}\).
	• Pression cinétique : \(P = \frac{1}{3} n^* m {v^*}^2\) (où \(n^* = \frac{N}{V}\) est la densité particulaire).
	• Énergie interne d'un GPM : \(U = N \left(\frac{1}{2} m {v^*}^2\right) = \frac{3}{2} N k_B T = \frac{3}{2} n R T\).
• Diagrammes thermodynamiques classiques (MP2I + MPI) :
	• Diagramme de Clapeyron \((P, v)\) : l'aire d'un cycle décrit dans le sens horaire donne le travail reçu \(W < 0\) (cycle moteur).
	• Diagramme entropique \((T, s)\) : l'aire sous une courbe réversible donne le transfert thermique \(Q = \int T\mathrm{d}s\) ; l'aire d'un cycle décrit dans le sens horaire donne \(Q_{\text{cycle}} = -W > 0\).
	• Diagramme des frigoristes \((P, h)\) (ou \(\ln P, h\)) : courbes isothermes, isentropiques et isotitres sous la courbe de saturation.
• Rayonnement thermique (MPI) :
	• Corps noir : absorbe tout rayonnement incident ; émittance totale \(\mathcal{M}^\circ = \sigma T^4\) (loi de Stefan-Boltzmann, \(\sigma \approx 5{,}67 \times 10^{-8}\text{ W}\cdot\text{m}^{-2}\cdot\text{K}^{-4}\)).
	• Loi du déplacement de Wien : \(\lambda_{\max} T = \text{cste} \approx 2{,}898 \times 10^{-3}\text{ m}\cdot\text{K}\).
	• Bilan radiatif d'un corps gris (d'émissivité \(\varepsilon \) et d'absorptivité \(\alpha = \varepsilon\)) dans une enceinte à \(T_{0}\) : \(\Phi_{\text{ray,reçu}} = \varepsilon \sigma S (T_0^4 - T^4)\).

2. Propriétés et Théorèmes complémentaires

• Second principe industriel (système ouvert en régime stationnaire — MPI) :
	• Pour un fluide de débit massique \(D_{m}\) :
\(D_{m}(s_{s}-s_{e})=\sum _{i}\frac{\mathcal{P}_{\text{th},i}}{T_{i}}+\.{S}_{\text{créée}}\quad \text{avec\ }\.{S}_{\text{créée}}\ge 0\)
(Pour une machine adiabatique réversible — turbine ou compresseur idéal — \(\mathcal{P}_{\text{th}} = 0\) et \(\dot{S}_{\text{créée}} = 0 \implies s_s = s_e\), transformation isentropique).
• Équation de diffusion avec terme source / pertes (MPI) :
	• Invariance de l'équation de la chaleur par renversement du temps (\(t \to -t\)) : non (\(\frac{\partial T}{\partial t}\) change de signe, pas \(\frac{\partial ^{2}T}{\partial x^{2}}\)), ce qui traduit le caractère irréversible de la diffusion thermique (création d'entropie \(\sigma_s = \lambda \frac{(\vec{\nabla} T)^2}{T^2} \ge 0\)).
• Formule de Clapeyron (hors programme exigible par cœur mais classique en document / démonstration guidée) :
	• \(\Delta_{\text{vap}} h(T) = T (v_v - v_\ell) \frac{\mathrm{d}P_{\text{sat}}}{\mathrm{d}T}\).

3. Démonstrations et classiques qui tombent régulièrement aux concours

• Démonstration microscopique de la pression cinétique (MP2I) :
	• Calcul de la force exercée par les chocs élastiques de \(N\) molécules sur une paroi plane pendant \(\mathrm{d}t\) (isotropie : \(\langle v_x^2 \rangle = \frac{1}{3} \langle v^2 \rangle\)) \(\implies P = \frac{1}{3} n^* m {v^*}^2\).
• Statique des fluides dans le champ de pesanteur (MP2I — rattaché à la thermo en 1re année !) :
	• Équation fondamentale de la statique des fluides : \(\vec{\nabla} P = \rho \vec{g}\) (soit \(\frac{\mathrm{d}P}{\mathrm{d}z} = -\rho g\) pour \(\vec{g} = -g\vec{u}_z\)).
	• Fluide incompressible homogène : \(P(z) + \rho g z = \text{cste}\).
	• Atmosphère isotherme (modèle du GP à \(T_{0}\)) : \(P(z) = P_0 \exp\left(-\frac{z}{H}\right)\) avec la hauteur d'échelle \(H = \frac{RT_0}{Mg} \approx 8{,}5\text{ km}\).
	• Poussée d'Archimède : \(\vec{\Pi}_A = -\rho_{\text{fluide}} V_{\text{immergé}} \vec{g}\) (appliquée au centre de poussée).
• Bilan radiatif terrestre / Effet de serre simplifié (MPI — très fréquent) :
	• Calcul de la température d'équilibre radiative de la Terre sans atmosphère (\(T_{\text{eff}} \approx 255\text{ K}\)) par égalité entre puissance solaire absorbée \(\pi R_T^2 (1 - A) \mathcal{P}_{\text{sol}}\) et puissance rayonnée \(4\pi R_T^2 \sigma T^4\), puis ajout d'une couche atmosphérique absorbante dans l'infrarouge.
• Ondes thermiques / Diffusion en régime sinusoïdal forcé (MPI — classique des écrits) :
	• Pénétration d'une oscillation de température de pulsation \(\omega \) dans un mur semi-infini (\(T(0,t) = T_0 + \Delta T \cos(\omega t)\)) : recherche d'une solution en \(\underline{T}(x,t) = T_0 + \Delta T e^{-x/\delta} e^{j(\omega t - x/\delta)}\) avec l'épaisseur de peau thermique \(\delta = \sqrt{\frac{2 D_{\text{th}}}{\omega}}\) (atténuation exponentielle et déphasage proportionnel à la profondeur).
(Note : La thermodynamique des systèmes ouverts en régime non stationnaire, l'enthalpie libre \(G\) et les potentiels chimiques \(\mu \) — hors partie physique statistique — sont hors programme en MPI, contrairement aux PC).
On passe à l'Électromagnétisme ou à la Mécanique quantique & Physique statistique ?

