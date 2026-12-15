---
deck: phys
---

1. Définitions et grandeurs fondamentales

• Structure de la matière et Atomistique (MP2I) :
	• Atome (Z protons, N neutrons, A = Z + N nucléons), isotope, masse molaire M, constante d'Avogadro \(\mathcal{N}_{A}\).
	• Nombres quantiques d'une orbitale atomique (OA) : principal n ≥ 1, azimutal \(0 \le \ell \le n-1\) (s, p, d, f), magnétique \(-\ell \le m_\ell \le \ell\), nombre quantique de spin \(m_s = \pm \frac{1}{2}\).
	• Électrons de cœur vs électrons de valence ; rayon atomique, énergie d'ionisation, électronégativité (échelle de Pauling).
	• Liaison covalente (simple, double, triple), doublet liant / non liant, lacune électronique, charge formelle, mésomérie.
	• Moments dipolaires : moment dipolaire permanent \(\vec{p} = q \vec{NP}\) (en Debye D), molécule polaire vs apolaire, solvant polaire / protique / aprotique.
• Cinétique chimique macroscopique (MP2I) :
	• Avancement ξ (en mol), avancement volumique \(x = \frac{\xi}{V}\) (en mol⋅L⁻¹), taux de conversion \(\alpha = \frac{n_0 - n}{n_0}\).
	• Vitesse de réaction \(v = \frac{1}{V}\frac{\mathrm{d}\xi}{\mathrm{d}t} = \frac{1}{\nu_i}\frac{\mathrm{d}[A_i]}{\mathrm{d}t}\) (en réacteur isochore).
	• Ordre partiel \(p_{i}\), ordre global \(p = \sum p_i\), constante de vitesse k(T), temps de demi-réaction \(t_{1/2}\) (durée au bout de laquelle \(\xi(t_{1/2}) = \frac{\xi_{\max}}{2}\)).
• Thermodynamique chimique (MP2I + MPI) :
	• Activité chimique \(a_{i}\) : gaz parfait \(a_i = \frac{P_i}{P^\circ}\) (P° = 1 bar), soluté dilué \(a_i = \frac{c_i}{c^\circ}\) (c° = 1 mol⋅L⁻¹), solvant ou phase condensée pure \(a_i = 1\).
	• Quotient réactionnel \(Q_r = \prod_i a_i^{\nu_i}\) et constante d'équilibre K°(T).
	• Grandeurs standard de réaction : enthalpie \(\Delta_r H^\circ(T)\), entropie \(\Delta_r S^\circ(T)\), enthalpie libre \(\Delta_r G^\circ(T) = \Delta_r H^\circ(T) - T\Delta_r S^\circ(T)\).
	• Potentiel chimique \(\mu_i = \mu_i^\circ(T) + RT \ln a_i\) ; enthalpie libre de réaction \(\Delta_r G = \sum_i \nu_i \mu_i = \Delta_r G^\circ(T) + RT \ln Q_r\).
• Solutions aqueuses (MP2I) :
	• Acide-Base : couple AH/A⁻, constante d'acidité \(K_{a}\), \(\mathrm{p}K_a = -\log_{10} K_a\), produit ionique de l'eau \(K_e = [\text{H}_3\text{O}^+][\text{HO}^-] = 10^{-14}\) à 25°C, \(\mathrm{pH} = -\log_{10}[\text{H}_3\text{O}^+]\), solution tampon.
	• Précipitation : produit de solubilité \(K_{s}\), \(\mathrm{p}K_s = -\log_{10} K_s\), solubilité s (en mol⋅L⁻¹).
	• Complexation : complexe \([ML_n]\), constante de formation globale \(\beta _{n}\), constantes successives \(K_{f,i}\), constante de dissociation \(K_d = \frac{1}{\beta_n}\).
	• Oxydoréduction : couple Ox/Réd, nombre d'oxydation (n.o.), potentiel standard d'électrode E° (référence Électrode Standard à Hydrogène ESH : E°(H⁺/H₂) = 0 V), capacité d'une pile \(Q = n_{e^-} \mathcal{F}\) (en C ou A⋅h, avec \(\mathcal{F} \approx 96\,500\text{ C}\cdot\text{mol}^{-1}\)).
• Électrochimie cinétique et thermodynamique (MPI) :
	• Polarisation (ou surtension) d'une électrode : \(\eta = E - E_{\text{th}}\) (anode \(\eta_a > 0\), cathode \(\eta_c < 0\)).
	• Courbes intensité-potentiel I = f(E) (ou densité de courant j = f(E)) : vague d'oxydation (I > 0), vague de réduction (I < 0), palier de diffusion (\(I_{\lim }\)), mur du solvant (oxydation et réduction de H₂O).
	• Potentiel mixte \(E_{\text{mixte}}\) et courant de corrosion \(I_{\text{corr}}\). [1] (https://fr.scribd.com/document/813177158/Programme-de-Chimie-MPSI-et-MP)

2. Propriétés essentielles

• Règles de remplissage électronique et géométrie (MP2I) :
	• Principe d'exclusion de Pauli, règle de Klechkowski (ordre croissant de \(n + \ell\)), règle de Hund (spin maximal dans une sous-couche dégénérée).
	• Classification périodique : blocs s, p, d, f ; familles (alcalins, alcalino-terreux, halogènes, gaz nobles) ; évolution périodique du rayon atomique et de l'électronégativité.
	• Méthode VSEPR (Gillespie) : géométrie \(\text{AX}_n\text{E}_m\) (linéaire, trigonale plane, tétraédrique, pyramidale à base trigonale, coudée, bipyramide trigonale, octaédrique).
• Cinétique chimique (MP2I) :
	• Ordre 0 : \([A](t) = [A]_0 - kt\), \(t_{1/2} = \frac{[A]_0}{2k}\).
	• Ordre 1 : \([A](t) = [A]_0 e^{-kt}\), \(t_{1/2} = \frac{\ln 2}{k}\) (indépendant de \([A]_0\)).
	• Ordre 2 (un seul réactif) : \(\frac{1}{[A](t)} - \frac{1}{[A]_0} = kt\), \(t_{1/2} = \frac{1}{k[A]_0}\).
	• Dégénérescence de l'ordre : introduire un réactif B en large excès (\([B]_0 \gg [A]_0 \implies [B](t) \approx [B]_0\)) pour ramener la loi de vitesse \(v = k[A]^\alpha[B]^\beta\) à un ordre apparent α (\(k_{\text{app}} = k[B]_0^\beta\)).
• Thermodynamique chimique (MP2I + MPI) :
	• Approximation d'Ellingham : \(\Delta _{r}H^{\circ }\) et \(\Delta _{r}S^{\circ }\) sont supposés indépendants de T sur un domaine sans changement d'état.
	• Critère d'évolution spontanée à T et P constants : \(\Delta_r G \cdot \mathrm{d}\xi \le 0\) (si \(\Delta_r G < 0\), évolution dans le sens direct ; si \(\Delta_r G > 0\), dans le sens indirect ; si \(\Delta_r G = 0\), équilibre chimique \(Q_{r,\text{éq}} = K^\circ(T)\)).
• Électrochimie (MPI) :
	• Système rapide : les courbes anodique et cathodique coupent l'axe I = 0 exactement en \(E_{\text{th}}\) (surtension quasi nulle).
	• Système lent : il faut appliquer une surtension seuil (\(\eta_a > 0\) ou \(\eta_c < 0\)) pour observer un courant notable.
	• Protection contre la corrosion : revêtement, anode sacrificielle (protection cathodique par métal plus réducteur, ex. Zn ou Mg sur acier), passivation (formation d'une couche d'oxyde protectrice, ex. Al₂O₃, Cr₂O₃). [1] (https://fr.scribd.com/document/813177158/Programme-de-Chimie-MPSI-et-MP)

3. Théorèmes et Lois du programme

• Loi d'Arrhenius (Cinétique — MP2I) :
\(k(T)=A\exp \left(-\frac{E_{a}}{RT}\right)\)
(où \(E_a > 0\) est l'énergie d'activation et A le facteur pré-exponentiel).
• Loi de Hess (Thermochimie — MP2I + MPI) :
\(\Delta _{r}H^{\circ }(T)=\sum _{i}\nu _{i}\Delta _{f}H_{i}^{\circ }(T)\quad \text{et}\quad \Delta _{r}G^{\circ }(T)=\sum _{i}\nu _{i}\Delta _{f}G_{i}^{\circ }(T)\)
(avec \(\Delta_f H^\circ = 0\) et \(\Delta_f G^\circ = 0\) pour un corps simple dans son état standard de référence).
• Relations de Kirchhoff (MPI) :
\(\frac{\mathrm{d}\Delta _{r}H^{\circ }}{\mathrm{d}T}=\Delta _{r}C_{P}^{\circ }=\sum _{i}\nu _{i}C_{P,m,i}^{\circ }\quad \text{et}\quad \frac{\mathrm{d}\Delta _{r}S^{\circ }}{\mathrm{d}T}=\frac{\Delta _{r}C_{P}^{\circ }}{T}\)
• Loi d'action des masses (Guldberg et Waage — MP2I + MPI) :
À l'équilibre thermodynamique : \(Q_{r,\text{éq}} = K^\circ(T) = \exp\left(-\frac{\Delta_r G^\circ(T)}{RT}\right)\).
• Relation de Van't Hoff (MPI) :
\(\frac{\mathrm{d}\ln K^{\circ }(T)}{\mathrm{d}T}=\frac{\Delta _{r}H^{\circ }(T)}{RT^{2}}\)
• Lois de déplacement d'équilibre — Principe de Le Chatelier (MPI) :
	• Influence de T (à P fixé) : une élévation de température déplace l'équilibre dans le sens endothermique (\(\Delta_r H^\circ > 0\)).
	• Influence de P (à T fixé) : une augmentation de pression déplace l'équilibre dans le sens de diminution de la quantité de matière gazeuse (\(\Delta\nu_{\text{gaz}} < 0\)).
• Formule de Nernst (MP2I + MPI) :
Pour un couple αOx + n e⁻ = βRéd :
\(E=E^{\circ }(\text{Ox}/\text{Réd})+\frac{RT}{n\mathcal{F}}\ln \left(\frac{a_{\text{Ox}}^{\alpha }}{a_{\text{Réd}}^{\beta }}\right)\approx E^{\circ }+\frac{0,06}{n}\log _{10}\left(\frac{a_{\text{Ox}}^{\alpha }}{a_{\text{Réd}}^{\beta }}\right)\text{ à }25^{\circ }\text{C}\)
• Relation enthalpie libre de réaction / f.é.m. d'une pile (MPI) :
\(\Delta _{r}G=-n\mathcal{F}e\quad \text{et}\quad \Delta _{r}G^{\circ }=-n\mathcal{F}E_{\text{pile}}^{\circ }=-RT\ln K^{\circ }\)
(avec e = E₊ - E₋ la force électromotrice de la pile).
• Loi de Beer-Lambert (dosages spectrophotométriques — MP2I) :
\(A(\lambda )=\varepsilon (\lambda )\ell c\)
• Loi de Kohlrausch (dosages conductimétriques — MP2I) :
\(\sigma =\sum _{i}\lambda _{i}[X_{i}]\)

4. Démonstrations et classiques qui tombent régulièrement aux concours

• Cinétique chimique (MP2I) :
	• Établissement des lois cinétiques intégrées d'ordres 0, 1 et 2 et des expressions de \(t_{1/2}\).
	• Détermination expérimentale d'un ordre et de k : méthode intégrale (régression linéaire), méthode différentielle (vitesses initiales), méthode des temps de demi-réaction.
• Solutions aqueuses et Titrages (MP2I) :
	• Méthode de la Réaction Prépondérante (MRP) : bilan des espèces, classement sur une échelle de \(\mathrm{p}K_a\) / \(\mathrm{p}K_d\) / E°, calcul de l'état d'équilibre, vérification des approximations (espèces minoritaires < 10%).
	• Diagrammes de prédominance (\(\mathrm{pH}\), \(\mathrm{p}L\), E-\(\mathrm{pH}\)) et diagrammes d'existence (précipitation, détermination du \(\mathrm{pH}\) de début de précipitation).
	• Diagrammes potentiel-pH (E-\(\mathrm{pH}\) de Pourbaix) : lecture des domaines (immunité, corrosion, passivation), établissement des équations des droites frontières (pente \(-0{,}06\frac{p}{n}\text{ V/u.pH}\) pour une frontière redox avec échange de p H⁺ et n e⁻, droite verticale pour une frontière acide-base/précipitation), superposer le diagramme de l'eau (\(E_1 = 1{,}23 - 0{,}06\,\mathrm{pH}\) et \(E_2 = -0{,}06\,\mathrm{pH}\)) pour prévoir la stabilité des espèces.
	• Exploitation d'un titrage \(\mathrm{pH}\)-métrique (relation d'Henderson-Hasselbalch \(\mathrm{pH} = \mathrm{p}K_a + \log_{10}\frac{[\text{A}^-]}{[\text{AH}]}\), lecture du \(\mathrm{p}K_a\) à la demi-équivalence), conductimétrique (rupture de pente à l'équivalence par bilan ionique) ou potentiométrique. [1] (https://fr.scribd.com/document/813177158/Programme-de-Chimie-MPSI-et-MP)
• Thermodynamique chimique (MP2I + MPI) :
	• Calcul d'une température de flamme (transformation adiabatique isobare : Δ H = 0, cycle de Hess avec changement de température et éventuellement changement d'état).
	• Démonstration de la relation de Van't Hoff à partir de \(\Delta_r G^\circ = -RT\ln K^\circ\) et de la relation de Gibbs-Helmholtz \(\frac{\mathrm{d}(\Delta_r G^\circ/T)}{\mathrm{d}T} = -\frac{\Delta_r H^\circ}{T^2}\).
	• Étude de la variance et rupture d'équilibre (disparition d'un solide ou d'une phase condensée pure lors d'une réaction hétérogène, ex. décomposition du carbonate de calcium \(\text{CaCO}_{3(s)} = \text{CaO}_{(s)} + \text{CO}_{2(g)}\)).
	• Optimisation d'un procédé industriel (synthèse de l'ammoniac N₂ + 3H₂ = 2NH₃, synthèse du SO₃ par procédé de contact) : discuter l'influence de T, P, de l'ajout d'un inerte à T,V constants vs T,P constants, et du compromis thermodynamique/cinétique.
• Électrochimie (MPI — très fréquent à l'écrit et à l'oral) :
	• Démonstration de \(\Delta_r G = -n\mathcal{F}e\) et calcul d'une constante d'équilibre redox \(K^\circ = 10^{\frac{n\Delta E^\circ}{0{,}06}}\) à 25°C (à partir de l'égalité des potentiels de Nernst à l'équilibre E₁ = E₂).
	• Fonctionnement d'une pile vs d'un électrolyseur : repérage de l'anode (oxydation) et de la cathode (réduction), polarité (anode = - en pile, + en électrolyseur), tension minimale d'électrolyse \(U_{\min} = (E_{\text{th},a} - E_{\text{th},c}) + \eta_a + \vert\eta_c\vert + rI\).
	• Lecture graphique sur courbes intensité-potentiel I = f(E) : détermination du potentiel mixte et du courant de corrosion d'un métal en milieu acide désaéré ou aéré (méthode d'égalité des courants anodique et cathodique en valeur absolue \(\vert I_a(E_{\text{mixte}})\vert = \vert I_c(E_{\text{mixte}})\vert = I_{\text{corr}}\)). [1] (https://fr.scribd.com/document/813177158/Programme-de-Chimie-MPSI-et-MP)

---

1. Définitions et grandeurs manquantes

• Cristallographie — Solides cristallins (MP2I — incontournable) :
	• Cristal parfait, maille élémentaire (paramètre de maille \(a\), multiplicité ou nombre de motifs par maille \(Z\)).
	• Coordinence (nombre de plus proches voisins d'un atome/ion) et compacité \(C = \frac{V_{\text{atomes dans la maille}}}{V_{\text{maille}}}\).
	• Masse volumique \(\rho = \frac{Z M}{\mathcal{N}_A a^3}\) (pour une maille cubique).
	• Sites interstitiels : sites octaédriques [O] (au centre de la maille et aux milieux des 12 arêtes dans un CFC, soit 4 sites [O] par maille) et sites tétraédriques [T] (aux centres des 8 petits cubes d'arête \(a/2\) dans un CFC, soit 8 sites [T] par maille).
• Variance d'un système en équilibre (MP2I + MPI) :
	• Nombre de paramètres intensifs indépendants nécessaires pour définir complètement l'état d'équilibre du système : \(v = (N - r - k) + 2 - \varphi\) (règle des phases de Gibbs, avec \(N\) constituants, \(r\) réactions indépendantes, \(k\) relations supplémentaires imposées, \(\varphi \) phases).
• Cinétique homogène — Mécanismes réactionnels (MP2I) :
	• Acte élémentaire, molécularité (unimoléculaire, bimoléculaire).
	• Intermédiaire réactionnel (espèce formée puis consommée, absente du bilan), catalyseur (consommé puis régénéré, abaisse l'énergie d'activation \(E_{a}\) sans modifier \(\Delta _{r}G^{\circ }\) ni \(K^{\circ }\)).
	• Approximation des États Quasi-Stationnaires (AEQS) : pour un intermédiaire réactionnel très réactif \(I\), \(\frac{\mathrm{d}[I]}{\mathrm{d}t} \approx 0\).
	• Étape cinétiquement déterminante (ECD) : étape la plus lente imposant sa vitesse à l'ensemble du mécanisme.

2. Propriétés et Modèles cristallins manquants

• Les grands types de solides (MP2I) :
	• Cristaux métalliques : maille cubique centrée (CC) (\(Z = 2\), coordinence 8, condition de tangence \(a\sqrt{3} = 4R\), \(C = \frac{\pi\sqrt{3}}{8} \approx 0{,}68\)) et cubique à faces centrées (CFC) (\(Z = 4\), coordinence 12, condition de tangence \(a\sqrt{2} = 4R\), \(C = \frac{\pi\sqrt{2}}{6} \approx 0{,}74\), empilement compact \(ABCABC\)).
	• Cristaux ioniques : modèle des sphères dures chargées ; structures types CsCl (\(Z = 1\), coordinence 8/8, \(a\sqrt{3} = 2(R_+ + R_-)\)) et NaCl (\(Z = 4\), coordinence 6/6, réseau CFC d'anions \(\text{Cl}^{-}\) dont tous les sites [O] sont occupés par \(\text{Na}^{+}\), \(a = 2(R_+ + R_-)\)).
	• Cristaux covalents (ex. diamant, graphite) et cristaux moléculaires (liaisons de Van der Waals et liaisons hydrogène, ex. glace).
• Interactions intermoléculaires (MP2I) :
	• Interactions de Van der Waals (Keesom : dipôle permanent / dipôle permanent ; Debye : dipôle permanent / dipôle induit ; London : dipôle instantané / dipôle induit, croît avec la polarisabilité) et liaison hydrogène (entre un atome H lié à F, O ou N et un doublet non liant de F, O ou N).

3. Démonstrations et classiques complémentaires

• Calculs cristallographiques complets (MP2I) :
	• Démontrer la multiplicité \(Z\), la condition de tangence \(a = f(R)\) et la compacité \(C\) des réseaux CC et CFC.
	• Condition géométrique d'insertion d'un cation de rayon \(R_{+}\) dans un site [O] (\(R_+ / R_- \ge \sqrt{2} - 1 \approx 0{,}414\)) ou un site [T] (\(R_+ / R_- \ge \sqrt{\frac{3}{2}} - 1 \approx 0{,}225\)) d'un réseau CFC d'anions de rayon \(R_{-}\).
• Établissement d'une loi de vitesse par l'AEQS (MP2I) :
	• Savoir appliquer l'AEQS à un mécanisme réactionnel donné (ex. décomposition de \(\text{N}_2\text{O}_5\) ou mécanisme de Michaelis-Menten / catalyse) pour exprimer la vitesse globale \(v\) en fonction des concentrations des réactifs et vérifier l'accord avec un ordre expérimental.
• Énergie de liaison et cycle de Hess (MP2I) :
	• Calculer une enthalpie standard de réaction \(\Delta _{r}H^{\circ }\) à partir des enthalpies standard de dissociation de liaison \(\Delta_{\text{diss}} H^\circ(A-B)\) (et enthalpies de changement d'état, ex. sublimation du carbone \(\Delta_{\text{sub}} H^\circ(\text{C}_{(s)})\)).
• Accumulateurs et Piles à combustible (MPI — classique des écrits) :
	• Étude thermodynamique et cinétique de l'accumulateur au plomb, de la pile à combustible \(\text{H}_2/\text{O}_2\) ou des batteries lithium-ion (écriture des demi-équations en charge et en décharge, calcul de la f.é.m. à vide \(E^{\circ }\), capacité massique en \(\text{A}\cdot\text{h}\cdot\text{kg}^{-1}\)).
