---
deck: phys
---

1. Définitions et grandeurs fondamentales

• Sources du champ électromagnétique (MP2I + MPI) :
	• Densités de charge : linéique λ (\(\mathrm{C\cdot m}^{\mathrm{-1}}\)), surfacique σ (\(\mathrm{C\cdot m}^{\mathrm{-2}}\)), volumique ρ(M,t) (\(\mathrm{C\cdot m}^{\mathrm{-3}}\)).
	• Vecteur densité volumique de courant \(\vec{j}(M,t) = \sum_i n_i^* q_i \vec{v}_i\) (\(\mathrm{A\cdot m}^{\mathrm{-2}}\)), intensité à travers une surface orientée S : \(I = \iint_S \vec{j}\cdot\mathrm{d}\vec{S}\) ; courants surfacique \(\vec{j}_{s}\) (\(\mathrm{A\cdot m}^{\mathrm{-1}}\)) et filiforme \(I\mathrm{d}\vec{\ell}\).
	• Conductivité électrique \(\sigma _{c}\) (\(\mathrm{S\cdot m}^{\mathrm{-1}}\)), résistance d'un conducteur cylindrique \(R = \frac{\ell}{\sigma_c S}\).
• Champs, Potentiels et Dipôles (MP2I + MPI) :
	• Champ électrique \(\vec{E}(M,t)\) (\(\mathrm{V\cdot m}^{\mathrm{-1}}\)), potentiel scalaire V(M,t) (\(\mathrm{V}\)), énergie potentielle électrostatique \(E_p = qV\).
	• Champ magnétique \(\vec{B}(M,t)\) (\(\mathrm{T}\)), potentiel vecteur \(\vec{A}(M,t)\) (\(\mathrm{T\cdot m}\)).
	• Dipôle électrostatique : moment dipolaire \(\vec{p} = q\vec{NP}\) (\(\mathrm{C\cdot m}\)), polarisabilité α (\(\vec{p}_{\text{ind}} = \alpha \varepsilon_0 \vec{E}\)).
	• Dipôle magnétique : moment magnétique d'une boucle plane \(\vec{m} = I \vec{S}\) (\(\mathrm{A\cdot m}^{\mathrm{2}}\)).
	• Capacité d'un condensateur \(C = \frac{Q}{U}\) (\(\mathrm{F}\)) ; inductance propre L (\(\Phi_p = L I\), en \(\mathrm{H}\)) et mutuelle M (\(\Phi_{1\to 2} = M I_1\)).
• Énergie et Rayonnement électromagnétique (MPI) :
	• Densité volumique d'énergie électromagnétique : \(u_{\text{em}} = u_e + u_m = \frac{1}{2}\varepsilon_0 E^2 + \frac{B^2}{2\mu_0}\) (\(\mathrm{J\cdot m}^{\mathrm{-3}}\)).
	• Vecteur de Poynting : \(\vec{\Pi} = \frac{\vec{E} \wedge \vec{B}}{\mu_0}\) (\(\mathrm{W\cdot m}^{\mathrm{-2}}\)), puissance rayonnée à travers une surface S : \(\mathcal{P}_{\text{ray}} = \iint_S \vec{\Pi}\cdot\mathrm{d}\vec{S}\).
• Ondes électromagnétiques (MPI) :
	• Onde plane progressive harmonique (OPPH) : \(\underline{\vec{E}}(M,t) = \underline{\vec{E}}_0 e^{i(\omega t - \vec{k}\cdot\vec{r})}\) (ou \(e^{j(\omega t-\vec{k}\cdot \vec{r})}\)).
	• Polarisation d'une OPPH : rectiligne, circulaire (droite ou gauche), elliptique.
	• Indice complexe d'un milieu linéaire isotrope \(\underline{n}(\omega) = n' - i n''\), vitesse de phase \(v_\varphi = \frac{\omega}{k}\), vitesse de groupe \(v_g = \frac{\mathrm{d}\omega}{\mathrm{d}k}\), relation de dispersion k(ω).
	• Effet de peau : épaisseur de peau \(\delta = \sqrt{\frac{2}{\mu_0 \sigma_c \omega}}\) dans un conducteur ohmique.

2. Propriétés essentielles

• Symétries et Invariances (Principe de Curie — MP2I) :
	• Électrostatique (\(\vec{E}\) est un vecteur polaire) : si Π est un plan de symétrie (resp. d'antisymétrie) de la distribution de charges, \(\vec{E}(M) \in \Pi\) (resp. \(\vec{E}(M) \perp \Pi\)) pour tout M ∈ Π.
	• Magnétostatique (\(\vec{B}\) est un pseudovecteur / vecteur axial) : si Π est un plan de symétrie (resp. d'antisymétrie) de la distribution de courants, \(\vec{B}(M) \perp \Pi\) (resp. \(\vec{B}(M) \in \Pi\)) pour tout M ∈ Π.
	• Invariances : si la distribution est invariante par translation suivant z (resp. rotation autour de z), les composantes de \(\vec{E}\) et \(\vec{B}\) en coordonnées adaptées ne dépendent pas de z (resp. θ).
• Propriétés topographiques (MP2I) :
	• \(\vec{E}\) est orthogonal aux surfaces équipotentielles et orienté vers les potentiels décroissants ; les lignes de champ de \(\vec{E}\) divergent des charges positives et convergent vers les charges négatives (jamais fermées en électrostatique).
	• \(\vec{B}\) est à flux conservatif (\(\operatorname{div}\vec{B} = 0\)) : ses lignes de champ sont toujours fermées (ou viennent de l'infini) et s'enroulent autour des courants selon la règle de la main droite.
• Relations de passage à travers une surface chargée / parcourue par un courant (MPI) :
	• Composante tangentielle de \(\vec{E}\) continue (\(\vec{E}_2 - \vec{E}_1 = \frac{\sigma}{\varepsilon_0}\vec{n}_{1\to 2}\)).
	• Composante normale de \(\vec{B}\) continue (\(\vec{B}_2 - \vec{B}_1 = \mu_0 \vec{j}_s \wedge \vec{n}_{1\to 2}\)).
	• À la surface d'un conducteur parfait (\(\sigma_c \to \infty\)) : \(\vec{E}_{\text{int}} = \vec{0}\) et \(\vec{B}_{\text{int}} = \vec{0}\) (en régime variable), d'où \(\vec{E}_{\text{ext}} = \frac{\sigma}{\varepsilon_0}\vec{n}\) et \(\vec{B}_{\text{ext}} = \mu_0 \vec{j}_s \wedge \vec{n}\).
• Structure d'une OPPH dans le vide (MPI) :
	• Onde transversale (\(\vec{k}\cdot\vec{E} = 0\) et \(\vec{k}\cdot\vec{B} = 0\)), trièdre \((\vec{k}, \vec{E}, \vec{B})\) direct, relation de structure \(\vec{B} = \frac{\vec{k} \wedge \vec{E}}{\omega} = \frac{\vec{u} \wedge \vec{E}}{c}\) (soit \(B = \frac{E}{c}\)), équipartition de l'énergie (\(u_e = u_m = \frac{1}{2}\varepsilon_0 E^2\)), vecteur de Poynting moyen \(\langle\vec{\Pi}\rangle = \frac{E_0^2}{2\mu_0 c}\vec{u} = c\langle u_{\text{em}}\rangle\vec{u}\).

3. Théorèmes et Lois du programme

• Force de Lorentz et actions magnétiques (MP2I + MPI) :
	• Force de Lorentz : \(\vec{F} = q(\vec{E} + \vec{v}\wedge\vec{B})\) (seul \(\vec{E}\) travaille : \(\mathcal{P} = q\vec{E}\cdot\vec{v}\)).
	• Force de Laplace : \(\mathrm{d}\vec{F}_L = I\mathrm{d}\vec{\ell} \wedge \vec{B}\) (ou densité volumique \(\vec{f}_L = \vec{j} \wedge \vec{B}\)).
	• Actions sur un dipôle dans un champ extérieur :
		• Électrostatique : \(\vec{F} = (\vec{p}\cdot\vec{\nabla})\vec{E}\), \(\vec{\Gamma} = \vec{p}\wedge\vec{E}\), \(E_p = -\vec{p}\cdot\vec{E}\).
		• Magnétostatique : \(\vec{F} = \vec{\nabla}(\vec{m}\cdot\vec{B})\), \(\vec{\Gamma} = \vec{m}\wedge\vec{B}\), \(E_p = -\vec{m}\cdot\vec{B}\).
• Loi de Coulomb et Loi de Biot et Savart (MP2I — admis) :
	• Coulomb : \(\vec{E}(M) = \frac{1}{4\pi\varepsilon_0}\iiint \frac{\rho(P)\vec{PM}}{PM^3}\mathrm{d}\tau_P\).
	• Biot et Savart : \(\vec{B}(M) = \frac{\mu_0}{4\pi}\int_{\mathcal{C}} \frac{I\mathrm{d}\vec{\ell}_P \wedge \vec{PM}}{PM^3}\).
• Théorème de Gauss et Théorème d'Ampère (MP2I + MPI) :
	• Gauss (électrostatique et général) : \(\oiint_{\Sigma} \vec{E}\cdot\mathrm{d}\vec{S} = \frac{Q_{\text{int}}}{\varepsilon_0}\).
	• Ampère (magnétostatique uniquement) : \(\oint_{\mathcal{C}} \vec{B}\cdot\mathrm{d}\vec{\ell} = \mu_0 I_{\text{enlacé}}\).
• Loi d'Ohm locale (MPI) : \(\vec{j} = \sigma_c \vec{E}\) (valable dans un conducteur ohmique immobile tant que \(\omega \ll \tau_{\text{collision}}^{-1}\)).
• Équation locale de conservation de la charge (MPI) : \(\operatorname{div}\vec{j} + \frac{\partial\rho}{\partial t} = 0\) (en régime stationnaire : \(\operatorname{div}\vec{j} = 0\)).
• Équations de Maxwell dans le vide (MPI — avec ε₀μ₀ c² = 1) :
	1. Maxwell-Gauss : \(\operatorname{div}\vec{E} = \frac{\rho}{\varepsilon_0}\)
	2. Maxwell-flux : \(\operatorname{div}\vec{B} = 0\)
	3. Maxwell-Faraday : \(\vec{\operatorname{rot}}\vec{E} = -\frac{\partial\vec{B}}{\partial t}\)
	4. Maxwell-Ampère : \(\vec{\operatorname{rot}}\vec{B} = \mu_0\left(\vec{j} + \varepsilon_0\frac{\partial\vec{E}}{\partial t}\right)\) (où \(\vec{j}_D = \varepsilon_0\frac{\partial\vec{E}}{\partial t}\) est le courant de déplacement).
• Relations champs-potentiels en régime variable (MPI) :
	• \(\vec{B} = \vec{\operatorname{rot}}\vec{A}\) et \(\vec{E} = -\vec{\nabla}V - \frac{\partial\vec{A}}{\partial t}\) (invariance de jauge ; jauge de Lorentz : \(\operatorname{div}\vec{A} + \frac{1}{c^2}\frac{\partial V}{\partial t} = 0\)).
• Lois de l'induction électromagnétique (MP2I + MPI) :
	• Loi de Faraday : \(e = -\frac{\mathrm{d}\Phi}{\mathrm{d}t}\) avec \(\Phi = \iint_S \vec{B}\cdot\mathrm{d}\vec{S}\) (orientation par la règle du tire-bouchon / main droite).
	• Loi de modération de Lenz : Le phénomène d'induction s'oppose par ses effets aux causes qui lui ont donné naissance.
• Équation de d'Alembert dans le vide (MPI) : \(\Delta\vec{E} - \frac{1}{c^2}\frac{\partial^2\vec{E}}{\partial t^2} = \vec{0}\) (et idem pour \(\vec{B}\)).
• Théorème de Poynting (MPI) : \(\frac{\partial u_{\text{em}}}{\partial t} + \operatorname{div}\vec{\Pi} = -\vec{j}\cdot\vec{E}\) (bilan local d'énergie électromagnétique).

4. Démonstrations et classiques qui tombent régulièrement aux concours

• Calculs de champs par Gauss et Ampère (MP2I + MPI — incontournable) :
	• Électrostatique : sphère uniformément chargée en volume/surface, cylindre infini chargé, plan infini chargé (\(E = \frac{\sigma}{2\varepsilon_0}\)), condensateur plan (\(E = \frac{\sigma}{\varepsilon_0}\), capacité \(C = \frac{\varepsilon_0 S}{e}\), énergie \(E_e = \frac{1}{2}CU^2\)), modèle de l'atome (noyau ponctuel + nuage électronique sphérique).
	• Magnétostatique : fil rectiligne infini (\(B = \frac{\mu_0 I}{2\pi r}\)), solénoïde infini (B = μ₀ n I à l'intérieur, nul à l'extérieur, inductance \(L = \mu_0 n^2 S \ell\)), câble coaxial, nappe plane de courant (\(\vec{B} = \pm\frac{\mu_0 j_s}{2}\vec{u}_y\)).
	• Dipôle électrostatique : potentiel \(V(r,\theta) = \frac{p\cos\theta}{4\pi\varepsilon_0 r^2}\) et champ \(\vec{E}(r,\theta) = \frac{p}{4\pi\varepsilon_0 r^3}(2\cos\theta\,\vec{u}_r + \sin\theta\,\vec{u}_\theta)\) en zone dipolaire (\(r \gg a\)).
• Induction électromagnétique (MP2I — très fréquent) :
	• Rail de Laplace (tige mobile sur deux rails dans \(\vec{B}\) uniforme) : couplage électromécanique (équation électrique \(e - Ri = L\frac{\mathrm{d}i}{\mathrm{d}t}\) avec \(e = -B\ell v\) + équation mécanique \(m\frac{\mathrm{d}v}{\mathrm{d}t} = I\ell B\)), bilan de puissance montrant que la puissance de Laplace \(\mathcal{P}_L = -e i\) convertit intégralement l'énergie mécanique en énergie électrique (freinage par induction / moteur linéaire).
	• Spire mobile ou fixe dans \(\vec{B}(t)\) : freinage par courants de Foucault, spire en rotation dans un champ magnétique uniforme (alternateur), couplage de deux bobines par mutuelle inductance M (transformateur idéal : \(\frac{u_2}{u_1} = -\frac{N_2}{N_1} = -\frac{i_1}{i_2}\)).
• Équations de Maxwell et Ondes dans le vide (MPI) :
	• Passage des équations de Maxwell locales aux formes intégrales (Gauss, Ampère-Maxwell, Faraday) via les théorèmes de Green-Ostrogradski et de Stokes.
	• Démonstration de l'équation de d'Alembert dans le vide et de la structure d'une OPPH.
	• Démonstration du théorème de Poynting à partir de Maxwell-Faraday, Maxwell-Ampère et de l'identité \(\operatorname{div}(\vec{E}\wedge\vec{B}) = \vec{B}\cdot\vec{\operatorname{rot}}\vec{E} - \vec{E}\cdot\vec{\operatorname{rot}}\vec{B}\).
	• Réflexion d'une OPPH en incidence normale sur un miroir conducteur parfait (z=0) : établissement de l'onde stationnaire (\(\vec{E}(z,t) = 2E_0 \sin(kz)\sin(\omega t)\vec{u}_x\) et \(\vec{B}(z,t) = \frac{2E_0}{c}\cos(kz)\cos(\omega t)\vec{u}_y\)), courants surfaciques induits \(\vec{j}_{s}\) et pression de radiation \(P_{\text{rad}} = \frac{\varepsilon_0 E_0^2}{2} = \frac{2\langle\Pi_{\text{inc}}\rangle}{c}\).
• Propagation dans les milieux dispersifs et conducteurs (MPI — classique des écrits) :
	• Modèle de Drude d'un conducteur ohmique : équation du mouvement \(m\frac{\mathrm{d}\vec{v}}{\mathrm{d}t} = -e\vec{E} - \frac{m}{\tau}\vec{v} \implies \underline{\sigma}(\omega) = \frac{\sigma_0}{1 + j\omega\tau}\) (avec \(\sigma_0 = \frac{n^* e^2 \tau}{m}\)).
	• Effet de peau dans un bon conducteur (\(\omega\tau \ll 1\) et \(\sigma_0 \gg \varepsilon_0 \omega\)) : négliger le courant de déplacement devant \(\vec{j}\), établir l'équation de diffusion magnétique \(\Delta\vec{B} = \mu_0\sigma_0\frac{\partial\vec{B}}{\partial t}\), relation de dispersion \(\underline{k}^2 = -j\mu_0\sigma_0\omega\), décroissance en \(e^{-z/\delta }\) avec \(\delta = \sqrt{\frac{2}{\mu_0\sigma_0\omega}}\).
	• Plasma dilué (ionosphère, modèle sans collisions τ → ∞) : conductivité imaginaire pure \(\underline{\sigma}(\omega) = \frac{n^* e^2}{j m \omega}\), établissement de la relation de dispersion de Klein-Gordon :
\(\omega ^{2}=\omega _{p}^{2}+c^{2}k^{2}\quad \text{avec\ }\omega _{p}=\sqrt{\frac{n^{*}e^{2}}{m\varepsilon _{0}}}\)
	• Analyse des deux régimes : ondes évanescentes pour \(\omega < \omega_p\) (k imaginaire pur, réflexion totale sur l'ionosphère) vs ondes propagatives dispersives pour \(\omega > \omega_p\) (\(v_\varphi = \frac{c}{\sqrt{1 - \omega_p^2/\omega^2}} > c\), \(v_g = c\sqrt{1 - \omega_p^2/\omega^2} < c\), relation \(v_\varphi v_g = c^2\)).
	• Guide d'ondes métallique à plans parallèles : propagation d'un mode transverse électrique (TE), fréquence de coupure \(\omega_c = \frac{n\pi c}{a}\), relation de dispersion \(\omega^2 = \omega_c^2 + c^2 k_z^2\) et vitesse de groupe \(v_g < c\).

---

1. Définitions et grandeurs manquantes

• Polarisation d'une OPPH (MPI — explicitement au programme en électromagnétisme, contrairement à l'optique) :
	• Polarisation rectiligne : \(\vec{E}(z,t) = E_0 \cos(\omega t - kz)\vec{u}_x\) (ou composantes \(E_x, E_y\) en phase ou en opposition de phase).
	• Polarisation circulaire (droite ou gauche) : composantes orthogonales de même amplitude et en quadrature de phase (\(\Delta\varphi = \pm \frac{\pi}{2}\)), ex. \(\vec{E}(z,t) = E_0\big(\cos(\omega t - kz)\vec{u}_x \pm \sin(\omega t - kz)\vec{u}_y\big)\).
	• Polarisation elliptique : cas général (\(\Delta\varphi\) quelconque ou amplitudes différentes), l'extrémité de \(\vec{E}\) décrit une ellipse dans le plan d'onde.
	• Lumière / Onde naturelle (non polarisée) : superposition incohérente de trains d'ondes dont la direction de polarisation varie aléatoirement au cours du temps (vitesse de variation \(\sim 10^{-8}\text{ s}\)).
• Moments magnétiques atomiques et milieux aimantés (MP2I) :
	• Moment magnétique orbital d'un électron en mouvement circulaire : \(\vec{m} = \frac{q}{2m_e}\vec{L}_O\) (rapport gyromagnétique \(\gamma = -\frac{e}{2m_e}\)), magnéton de Bohr \(\mu_B = \frac{e\hbar}{2m_e}\).
	• Moment magnétique de spin (intrinsèque, d'origine quantique).
	• Types de magnétisme : diamagnétisme (aimantation induite opposée au champ), paramagnétisme (alignement partiel des moments permanents avec le champ, loi de Curie), ferromagnétisme (aimantation spontanée par domaines de Weiss, cycle d'hystérésis, température de Curie \(T_{C}\)).
• ARQS magnétique (MPI) :
	• Régime lentement variable où l'on néglige le courant de déplacement \(\varepsilon_0 \frac{\partial\vec{E}}{\partial t}\) devant \(\vec{j}\) dans l'équation de Maxwell-Ampère (\(\vec{\operatorname{rot}}\vec{B} \approx \mu_0\vec{j}\)), tout en conservant le terme d'induction \(-\frac{\partial \vec{B}}{\partial t}\) dans Maxwell-Faraday.

2. Propriétés et Théorèmes manquants

• Invariance de la force de Lorentz et changement de référentiel galiléen (MPI — limite non relativiste \(v \ll c\)) :
	• La force électromagnétique \(\vec{F} = q(\vec{E} + \vec{v}\wedge\vec{B})\) est indépendante du référentiel galiléen.
	• Relations de passage des champs entre \(\mathcal{R}\) et \(\mathcal{R}^{\prime }\) en translation à la vitesse \(\vec{v}_{e}\) (\(v_e \ll c\)) :
\(\vec{E}^{\prime }=\vec{E}+\vec{v}_{e}\land \vec{B}\quad \text{et}\quad \vec{B}^{\prime }=\vec{B}\)
(Permet d'expliquer le champ électromoteur de Lorentz \(\vec{E}_m = \vec{v}\wedge\vec{B}\) lors du déplacement d'un circuit dans un champ magnétique stationnaire).
• Flux coupé et formulation générale de l'induction (MP2I + MPI) :
	• Distinction entre induction de Neumann (circuit fixe dans un champ \(\vec{B}(t)\) variable : \(\vec{E}_{\text{ind}} = -\frac{\partial\vec{A}}{\partial t}\)) et induction de Lorentz (circuit mobile/déformable dans un champ \(\vec{B}\) stationnaire : \(\vec{E}_m = \vec{v}\wedge\vec{B}\)). Dans les deux cas, la loi de Faraday \(e = -\frac{\mathrm{d}\Phi}{\mathrm{d}t}\) s'applique.
• Conductivité de Hall et Effet Hall (MP2I + MPI — grand classique) :
	• Apparition d'un champ électrique transverse \(\vec{E}_{H}\) (et d'une tension de Hall \(U_{H}\)) dans un ruban conducteur ou semi-conducteur parcouru par un courant \(I\) et plongé dans un champ magnétique \(\vec{B}\) perpendiculaire.
• Énergie magnétique stockée par un système de circuits (MP2I + MPI) :
	• Pour une bobine seule : \(E_m = \frac{1}{2} L I^2\).
	• Pour deux circuits couplés par mutuelle inductance \(M\) : \(E_m = \frac{1}{2} L_1 I_1^2 + \frac{1}{2} L_2 I_2^2 + M I_1 I_2\) (avec \(\vert M\vert \le \sqrt{L_1 L_2}\)).

3. Démonstrations et classiques complémentaires

• Démonstration de l'effet Hall (MP2I + MPI) :
	• À l'état stationnaire, équilibre entre force électrique transverse et force magnétique sur les porteurs de charge : \(q(\vec{E}_H + \vec{v}\wedge\vec{B}) = \vec{0} \implies E_H = v B\).
	• En introduisant \(I = j S = n^* q v (e \cdot \ell)\), établir la tension de Hall \(U_H = \frac{I B}{n^* q e}\) (où \(e\) est l'épaisseur du ruban dans la direction de \(\vec{B}\)), permettant de déterminer le signe et la densité \(n^{*}\) des porteurs de charge, ou de mesurer \(B\) (teslamètre à sonde de Hall).
• Calcul de champ sur l'axe d'une spire circulaire par Biot et Savart (MP2I) :
	• Établir \(B(z) = \frac{\mu_0 I}{2 R}\sin^3\alpha = \frac{\mu_0 I R^2}{2(R^2 + z^2)^{3/2}}\), puis retrouver à grande distance (\(z \gg R\)) le champ dipolaire magnétique sur l'axe : \(\vec{B}(z) \approx \frac{\mu_0 \vec{m}}{2\pi z^3}\) (avec \(m = I \pi R^2\)).
• Champ magnétique d'un dipôle magnétique en tout point (MP2I + MPI — par analogie électrostatique) :
	• En zone dipolaire (\(r \gg R\)) : \(\vec{B}(r,\theta) = \frac{\mu_0 m}{4\pi r^3}(2\cos\theta\,\vec{u}_r + \sin\theta\,\vec{u}_\theta)\) (application directe au champ magnétique terrestre).
• Inductance d'un câble coaxial et énergie magnétique (MP2I + MPI) :
	• Calculer \(\vec{B}(r)\) entre les deux conducteurs de rayons \(R_{1}\) et \(R_{2}\) par le théorème d'Ampère, puis l'inductance linéique \(\Lambda = \frac{L}{\ell} = \frac{\mu_0}{2\pi}\ln\left(\frac{R_2}{R_1}\right)\) (soit par le flux \(\Phi = L I\), soit par intégration de la densité d'énergie magnétique \(E_m = \iiint \frac{B^2}{2\mu_0}\mathrm{d}\tau = \frac{1}{2}L I^2\)).
• Relaxation des charges dans un conducteur ohmique (MPI — question de cours classique) :
	• Combiner Maxwell-Gauss (\(\operatorname{div}\vec{E} = \frac{\rho}{\varepsilon_0}\)), loi d'Ohm (\(\vec{j} = \sigma_c \vec{E}\)) et conservation de la charge (\(\operatorname{div}\vec{j} + \frac{\partial\rho}{\partial t} = 0\)) pour obtenir \(\frac{\partial\rho}{\partial t} + \frac{\sigma_c}{\varepsilon_0}\rho = 0\), d'où la décroissance exponentielle \(\rho(M,t) = \rho(M,0)e^{-t/\tau_d}\) avec \(\tau_d = \frac{\varepsilon_0}{\sigma_c} \approx 10^{-19}\text{ s}\) dans un métal (expliquant pourquoi \(\rho = 0\) en volume dans un conducteur en régime stationnaire ou dans l'ARQS).
• Paquet d'ondes et vitesse de groupe (MPI) :
	• Superposition de deux ondes de pulsations et vecteurs d'onde voisins \((\omega \pm \Delta\omega, k \pm \Delta k)\) : faire apparaître le produit d'une onde porteuse se propageant à la vitesse de phase \(v_\varphi = \frac{\omega}{k}\) et d'une enveloppe se propageant à la vitesse de groupe \(v_g = \frac{\mathrm{d}\omega}{\mathrm{d}k}\) (vitesse de propagation de l'énergie et de l'information).

