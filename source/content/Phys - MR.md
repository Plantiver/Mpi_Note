---
deck: phys
---

1. Définitions et grandeurs fondamentales

• Cinématique (MP2I) :
	• Vecteur position \(\vec{r} = \vec{OM}\), vitesse \(\vec{v} = \frac{\mathrm{d}\vec{r}}{\mathrm{d}t}\big\vert{}_{\mathcal{R}}\), accélération \(\vec{a} = \frac{\mathrm{d}\vec{v}}{\mathrm{d}t}\big\vert{}_{\mathcal{R}}\).
	• Repères usuels : cartésien \((x,y,z)\), cylindrique \((r,\theta,z)\) (polaire si \(z=0\)), sphérique \((r,\theta,\varphi)\), base de Frenet \((\vec{T},\vec{N})\) pour une trajectoire plane (\(\vec{a} = \frac{\mathrm{d}v}{\mathrm{d}t}\vec{T} + \frac{v^2}{R_c}\vec{N}\)).
• Dynamique du point (MP2I) :
	• Référentiel galiléen, quantité de mouvement \(\vec{p} = m\vec{v}\), centre d'inertie \(G\) d'un système.
	• Forces usuelles : poids \(\vec{P} = m\vec{g}\), réaction d'un support (\(\vec{R} = \vec{R}_N + \vec{R}_T\)), tension d'un fil/ressort (\(\vec{T} = -k(\ell - \ell_0)\vec{u}\)), frottements fluides (\(-\alpha\vec{v}\) ou \(-\beta v\vec{v}\)), poussée d'Archimède, gravitation (\(\vec{F} = -\frac{G m_1 m_2}{r^2}\vec{u}_r\)), force de Lorentz (\(\vec{F} = q(\vec{E} + \vec{v}\wedge\vec{B})\)).
• Énergétique (MP2I) :
	• Puissance d'une force \(\mathcal{P} = \vec{F}\cdot\vec{v}\), travail élémentaire \(\delta W = \vec{F}\cdot\mathrm{d}\vec{r}\), énergie cinétique \(E_c = \frac{1}{2}mv^2\).
	• Force conservative (\(\delta W = -\mathrm{d}E_p \iff \vec{F} = -\vec{\nabla} E_p\)), énergie potentielle \(E_{p}\) (pesanteur \(mgz\), élastique \(\frac{1}{2}k(\ell-\ell_0)^2\), gravitationnelle \(-\frac{Gm_{1}m_{2}}{r}\), électrostatique \(qV\)), énergie mécanique \(E_m = E_c + E_p\).
• Moment cinétique et Solide en rotation (MP2I) :
	• Moment cinétique en \(O\) : \(\vec{L}_O = \vec{OM} \wedge m\vec{v}\) ; moment d'une force en \(O\) : \(\vec{\mathcal{M}}_O(\vec{F}) = \vec{OM} \wedge \vec{F}\).
	• Moment cinétique et moment d'une force par rapport à un axe orienté \(\Delta(O,\vec{u}_\Delta)\) : \(L_\Delta = \vec{L}_O \cdot \vec{u}_\Delta\) et \(\mathcal{M}_\Delta(\vec{F}) = \vec{\mathcal{M}}_O(\vec{F}) \cdot \vec{u}_\Delta\).
	• Solide indéformable en rotation autour d'un axe fixe \(\Delta \) : moment d'inertie \(J_\Delta = \sum m_i r_i^2 = \iiint r^2 \mathrm{d}m\), relation \(L_\Delta = J_\Delta \omega\), énergie cinétique \(E_c = \frac{1}{2}J_\Delta \omega^2\).
• Forces centrales (MP2I) :
	• Force centrale : \(\vec{F} = F(r)\vec{u}_r\) (toujours dirigée vers ou depuis un centre fixe \(O\)).
	• Constante des aires \(C = r^2\dot{\theta}\), énergie potentielle effective \(E_{p,\text{eff}}(r) = E_p(r) + \frac{m C^2}{2r^2}\).
• Changements de référentiels (MPI) :
	• Référentiel d'entraînement \(\mathcal{R}^{\prime }\) en translation (rectiligne ou circulaire) ou en rotation uniforme autour d'un axe fixe (\(\vec{\Omega} = \omega \vec{u}_z\)) par rapport à un référentiel galiléen \(\mathcal{R}\).
	• Vitesse d'entraînement \(\vec{v}_e(M)\), accélération d'entraînement \(\vec{a}_e(M)\), accélération de Coriolis \(\vec{a}_c(M) = 2\vec{\Omega}\wedge\vec{v}_{\mathcal{R}'}(M)\).
	• Forces d'inertie : d'entraînement \(\vec{f}_{ie} = -m\vec{a}_e(M)\) et de Coriolis \(\vec{f}_{ic} = -m\vec{a}_c(M) = -2m\vec{\Omega}\wedge\vec{v}_{\mathcal{R}'}(M)\).

2. Propriétés essentielles

• Lois de Coulomb du frottement solide :
	• Absence de glissement (\(v_g = 0\)) : \(\Vert{}\vec{R}_T\Vert{} \le f_s \Vert{}\vec{R}_N\Vert{}\).
	• Glissement (\(v_g \ne 0\)) : \(\vec{R}_{T}\) est colinéaire et de sens opposé à la vitesse de glissement \(\vec{v}_{g}\), et \(\Vert{}\vec{R}_T\Vert{} = f_d \Vert{}\vec{R}_N\Vert{}\) (souvent \(f_s = f_d = f\)).
• Équilibre et stabilité à 1 degré de liberté (\(x\)) :
	• Position d'équilibre \(x_{\text{eq}}\) : \(\frac{\mathrm{d}E_p}{\mathrm{d}x}(x_{\text{eq}}) = 0\).
	• Stabilité : \(\frac{\mathrm{d}^2 E_p}{\mathrm{d}x^2}(x_{\text{eq}}) > 0\) (minimum local d'\(E_{p}\) ; instable si \(<0\)).
	• Petites oscillations autour d'un équilibre stable : pulsation propre \(\omega_0 = \sqrt{\frac{1}{m}\frac{\mathrm{d}^2 E_p}{\mathrm{d}x^2}(x_{\text{eq}})}\).
• Mouvement à force centrale conservatrice :
	• Le moment cinétique \(\vec{L}_{O}\) est conservé \(\implies \) le mouvement est plan (dans le plan orthogonal à \(\vec{L}_{O}\)) et vérifie la loi des aires (\(r^2\dot{\theta} = C = \text{cste}\)).
	• États liés (\(E_m < 0\), trajectoire elliptique ou circulaire) vs états de diffusion (\(E_m \ge 0\), trajectoire parabolique ou hyperbolique).
• Propriétés de la force de Coriolis :
	• Ne travaille jamais (\(\mathcal{P}(\vec{f}_{ic}) = \vec{f}_{ic} \cdot \vec{v}_{\mathcal{R}'} = 0\)), donc ne modifie pas l'énergie cinétique dans \(\mathcal{R}^{\prime }\).
	• Nulle pour un point immobile dans \(\mathcal{R}^{\prime }\) ou se déplaçant parallèlement à \(\vec{\Omega }\).

3. Théorèmes et Lois du programme

• Lois de Newton (en référentiel galiléen) :
	• 1re loi (Principe d'inertie) : Tout corps isolé ou pseudo-isolé est au repos ou en mouvement rectiligne uniforme.
	• 2e loi (PFD) : \(\frac{\mathrm{d}\vec{p}}{\mathrm{d}t} = \sum \vec{F}_{\text{ext}}\) (soit \(m\vec{a} = \sum \vec{F}_{\text{ext}}\) à masse constante).
	• 3e loi (Actions réciproques) : \(\vec{F}_{A \to B} = -\vec{F}_{B \to A}\).
• Théorèmes énergétiques :
	• Théorème de l'énergie cinétique (TEC) : \(\frac{\mathrm{d}E_c}{\mathrm{d}t} = \sum \mathcal{P}(\vec{F}_{\text{ext}}) + \sum \mathcal{P}(\vec{F}_{\text{int}})\) (et \(\Delta E_c = \sum W(\vec{F})\)).
	• Théorème de l'énergie mécanique (TEM) : \(\frac{\mathrm{d}E_m}{\mathrm{d}t} = \sum \mathcal{P}(\vec{F}_{\text{nc}})\) (conservation de \(E_{m}\) en l'absence de forces non conservatives qui travaillent).
• Théorème du moment cinétique (TMC) :
	• En un point fixe \(O\) d'un référentiel galiléen : \(\frac{\mathrm{d}\vec{L}_O}{\mathrm{d}t} = \sum \vec{\mathcal{M}}_O(\vec{F}_{\text{ext}})\).
	• Par rapport à un axe fixe \(\Delta \) : \(J_\Delta \frac{\mathrm{d}\omega}{\mathrm{d}t} = \sum \mathcal{M}_\Delta(\vec{F}_{\text{ext}})\).
• Lois de Kepler (champ newtonien attractif \(\vec{F} = -\frac{K}{r^2}\vec{u}_r\)) :
	1. Loi des orbites : Les trajectoires liées sont des ellipses dont le centre attracteur occupe l'un des foyers.
	2. Loi des aires : Le rayon vecteur balaie des aires égales en des temps égaux (\(\frac{\mathrm{d}\mathcal{A}}{\mathrm{d}t} = \frac{C}{2} = \text{cste}\)).
	3. Loi des périodes : \(\frac{T^2}{a^3} = \frac{4\pi^2}{G M}\) (où \(a\) est le demi-grand axe).
• Lois de composition des mouvements et PFD en référentiel non galiléen :
	• Composition des vitesses : \(\vec{v}_{\mathcal{R}}(M) = \vec{v}_{\mathcal{R}'}(M) + \vec{v}_e(M)\) avec \(\vec{v}_e(M) = \vec{v}_{\mathcal{R}}(O') + \vec{\Omega}_{\mathcal{R}'/\mathcal{R}} \wedge \vec{O'M}\).
	• Composition des accélérations : \(\vec{a}_{\mathcal{R}}(M) = \vec{a}_{\mathcal{R}'}(M) + \vec{a}_e(M) + \vec{a}_c(M)\) avec \(\vec{a}_e(M) = \vec{a}_{\mathcal{R}}(O') + \frac{\mathrm{d}\vec{\Omega}}{\mathrm{d}t}\wedge\vec{O'M} + \vec{\Omega}\wedge(\vec{\Omega}\wedge\vec{O'M})\).
	• PFD dans \(\mathcal{R}^{\prime }\) non galiléen : \(m\vec{a}_{\mathcal{R}'}(M) = \sum \vec{F}_{\text{ext}} + \vec{f}_{ie} + \vec{f}_{ic}\).

4. Démonstrations et classiques qui tombent régulièrement aux concours

• Cinématique et dynamique (MP2I) :
	• Démonstration des expressions de \(\vec{v}\) et \(\vec{a}\) en coordonnées cylindriques/polaires.
	• Mouvement d'une particule chargée dans \(\vec{E}\) uniforme (parabole) et dans \(\vec{B}\) uniforme (mouvement circulaire uniforme à la pulsation cyclotron \(\omega_c = \frac{\vert{}q\vert{}B}{m}\), ou hélicoïdal).
	• Pendule simple (équation exacte \(\ddot{\theta} + \frac{g}{\ell}\sin\theta = 0\), approximation des petits angles, conservation de \(E_{m}\), tension du fil et condition de décollage/tour complet).
	• Rupture d'équilibre et glissement d'un point sur un plan incliné ou une sphère (détermination de l'angle de décrochage via PFD + TEC).
• Forces centrales et mécanique céleste (MP2I) :
	• Démonstration de la conservation de \(\vec{L}_{O}\), de la planéité de la trajectoire et de la loi des aires.
	• Établissement de l'énergie potentielle effective \(E_{p,\text{eff}}(r)\) et analyse graphique de la nature des trajectoires selon \(E_{m}\).
	• Orbite circulaire : vitesse \(v = \sqrt{\frac{GM}{r}}\), énergie mécanique \(E_m = -\frac{GMm}{2r} = -E_c = \frac{1}{2}E_p\), 3e loi de Kepler.
	• Vitesse de libération \(v_{\text{lib}} = \sqrt{\frac{2GM}{R_T}}\), orbite géostationnaire, transfert d'orbite de Hohmann.
• Solide en rotation (MP2I) :
	• Pendule pesant composé : équation du mouvement via TMC sur \(\Delta \), période des petites oscillations \(T_0 = 2\pi\sqrt{\frac{J_\Delta}{mgd}}\).
	• Cylindre/sphère roulant sans glisser sur un plan incliné (condition de roulement sans glissement \(v_G = R\omega\), calcul de l'accélération et de la condition de non-glissement via \(f_{s}\)).
• Référentiels non galiléens (MPI — très fréquent) :
	• Expression de \(\vec{f}_{ie}\) dans un référentiel en rotation uniforme : force centrifuge \(\vec{f}_{ie} = m\omega^2 \vec{HM}\) (où \(H\) est le projeté orthogonal de \(M\) sur l'axe de rotation), dérivant de l'énergie potentielle centrifuge \(E_{p,\text{ie}} = -\frac{1}{2}m\omega^2 HM^2\).
	• Champ de pesanteur terrestre \(\vec{g} = \vec{g}_0 - \vec{a}_e\) (déviation vers le sud du fil à plomb, variation de \(g\) avec la latitude).
	• Déviation vers l'est lors de la chute libre (résolution perturbative à l'ordre 1 en \(\Omega \) de l'équation avec Coriolis).
	• Pendule de Foucault (mise en équation dans le plan horizontal local et précession du plan d'oscillation à la vitesse \(-\Omega\sin\lambda\)).
	• Condition de caractère galiléen approché du référentiel géocentrique (pour les satellites terrestres) et terrestre (pour les expériences courtes à l'échelle humaine).

---

1. Définitions et grandeurs manquantes

• Système déformable / Masse variable (MP2I) :
	• Système fermé vs système ouvert (flux de matière).
	• Équation de Tsiolkovski / Bilan de quantité de mouvement sur un intervalle \(\mathrm{d}t\) (fusée, jet d'eau, chaîne qui tombe).
• Solide en rotation (MP2I) :
	• Liaison pivot idéale (sans frottement : \(\mathcal{M}_\Delta(\vec{R}_{\text{pivot}}) = 0\)).
	• Couple moteur / couple de freinage.
	• Moments d'inertie classiques à connaître ou savoir recalculer : tige homogène par rapport à son centre (\(\frac{1}{12}m\ell^2\)) ou son extrémité (\(\frac{1}{3}m\ell^2\)), cerceau (mR²), disque/cylindre plein (\(\frac{1}{2}mR^2\)), boule pleine (\(\frac{2}{5}mR^2\)).
• Portrait de phase (MP2I) :
	• Représentation de la trajectoire d'un système conservatif à 1 degré de liberté dans le plan \((x, \dot{x})\).
	• Point fixe (centre pour un équilibre stable, point col / selle pour un équilibre instable), trajectoire fermée (mouvement périodique), séparatrice (frontière entre oscillations et révolutions).

2. Propriétés et Théorèmes manquants

• Théorème de Koenig (admis / outil de calcul) :
	• L'énergie cinétique d'un système est la somme de l'énergie cinétique de son centre d'inertie G affecté de la masse totale M et de son énergie cinétique dans le référentiel barycentrique \(\mathcal{R}^{*}\) : \(E_c = \frac{1}{2}M v_G^2 + E_c^*\).
• Théorème d'Huygens (transport des moments d'inertie) :
	• \(J_\Delta = J_{\Delta_G} + m d^2\) (où \(\Delta _{G}\) est parallèle à Δ passant par G et d la distance entre les deux axes).
• Théorème du centre d'inertie (PFD pour un système quelconque) :
	• \(M \vec{a}_G = \sum \vec{F}_{\text{ext}}\) (les forces intérieures s'annulent deux à deux par la 3e loi de Newton).
• Problème à deux corps (MP2I) :
	• Réduction au mouvement d'une particule fictive de masse réduite \(\mu = \frac{m_1 m_2}{m_1 + m_2}\) soumise à \(\vec{F}_{1\rightarrow 2}\) dans le référentiel barycentrique \(\mathcal{R}^{*}\).
• Théorèmes énergétiques en référentiel non galiléen (MPI) :
	• TEC dans \(\mathcal{R}^{\prime }\) : \(\frac{\mathrm{d}E_{c,\mathcal{R}'}}{\mathrm{d}t} = \sum \mathcal{P}_{\mathcal{R}'}(\vec{F}_{\text{ext}}) + \mathcal{P}_{\mathcal{R}'}(\vec{f}_{ie})\) (la force de Coriolis ne travaille pas).
	• TEM dans \(\mathcal{R}^{\prime }\) en rotation uniforme autour d'un axe fixe : \(\frac{\mathrm{d}E_{m,\mathcal{R}'}}{\mathrm{d}t} = \sum \mathcal{P}_{\mathcal{R}'}(\vec{F}_{\text{nc}})\) avec \(E_{m,\mathcal{R}'} = E_{c,\mathcal{R}'} + E_p + E_{p,\text{ie}}\) (où \(E_{p,\text{ie}} = -\frac{1}{2}m\omega^2 HM^2\)).

3. Démonstrations et classiques complémentaires

• Bilan de quantité de mouvement sur un système ouvert (MP2I) :
	• Appliquer \(\mathrm{d}\vec{P} = \vec{P}(t+\mathrm{d}t) - \vec{P}(t) = \sum \vec{F}_{\text{ext}}\,\mathrm{d}t\) sur un système fermé fictif contenant le système + la masse éjectée/absorbée \(\mathrm{d}m\) pendant \(\mathrm{d}t\) (ex. équation de la fusée \(m\frac{\mathrm{d}v}{\mathrm{d}t} = -u_e\frac{\mathrm{d}m}{\mathrm{d}t} + F_{\text{ext}}\)).
• Chocs élastiques et inélastiques à 1D (MP2I) :
	• Conservation de la quantité de mouvement totale \(\vec{p}_1 + \vec{p}_2 = \vec{p}'_1 + \vec{p}'_2\) et conservation de \(E_{c}\) (si élastique) ; perte maximale d'énergie cinétique lors d'un choc mou (inélastique parfait).
• Démonstration du caractère galiléen approché (MPI) :
	• Comparaison de l'accélération d'entraînement \(\vec{a}_{e}\) de la Terre autour du Soleil (\(a_e \approx 6 \times 10^{-3}\text{ m}\cdot\text{s}^{-2} \ll g\)) pour le référentiel géocentrique, et de l'accélération centrifuge/Coriolis due à la rotation propre de la Terre (\(a_e \le R_T\Omega^2 \approx 3{,}4 \times 10^{-2}\text{ m}\cdot\text{s}^{-2} \ll g\)) pour le référentiel terrestre.
• Anneau coulissant sans frottement sur un cerceau en rotation uniforme (MPI — grand classique d'oral) :
	• Mise en équation via le PFD projeté ou l'énergie potentielle effective \(E_{p,\text{eff}}(\theta) = -mgR\cos\theta - \frac{1}{2}m\omega^2 R^2\sin^2\theta\), recherche des positions d'équilibre et discussion de leur stabilité selon ω (bifurcation fourche pour \(\omega_c = \sqrt{g/R}\)).

