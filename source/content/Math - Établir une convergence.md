---
deck: math
---

Une petite fiche méthode pour établir les convergences, en particulier les non-usuelles, de suites et de série.

# Notion de Convergence
## Convergence simple
### Convergence simple pour une suite
<!-- basicblock-start oid="ObsdNZyJB8O8lijFV2l3w4cX" -->
Def. convergence simple::
$$
\forall t\in \mathcal{D}_{com},\;(f_{n}(t))\underset{n}{\to}\varphi(t).
$$
<!-- basicblock-end -->
### Convergence simple pour une série
<!-- basicblock-start oid="ObsbtocaSsCNokCuBtgkFtvb" -->
Def. CVS d'une série de fonction::
$$
\forall t\in D,\;\sum f_{n}(t)<+\infty.
$$
<!-- basicblock-end -->
## Convergence uniforme
### Convergence uniforme pour une suite
<!-- basicblock-start oid="Obsq04QSr9tVqGEj1z7GgOsl" -->
Def. convergence uniforme::
$$
\mathrm{sup}_{D}\|f-f_{n}\|\underset{n}{\to}0.
$$
<!-- basicblock-end -->
### Convergence uniforme pour une série
<!-- basicblock-start oid="ObsVXh0uwQm9EX15Js9OcBDB" -->
Def. CVU d'une série de fonction::
$$
\left( \sum_{k=0}^{n} f_{k} \right)\underset{ CVU }{ \to }S.
$$
<!-- basicblock-end -->
## Convergence normale
### Convergence normale pour une série
<!-- basicblock-start oid="ObsxGZkZuTxC37bzNaxlfliW" -->
Def. CVN d'une série de fonction::
$$
\sum \underset{ t\in D }{ \mathrm{sup} }\|f_{n}(t)\|\text{ CV}.
$$
<!-- basicblock-end -->
## Convergence dominée
### Convergence dominée pour une suite
<!-- basicblock-start oid="Obsn137wzWFEd1F708zluVGa" -->
Def. CVD d'une suite de fonction::
- $f_{n}\underset{ \underset{ D }{ CVS } }{ \to }f$
- $(t\to\sup_{n\in \mathbb{N}}\left| f_{n}(t) \right|)\in \mathcal{L}^{1}(D)$.
<!-- basicblock-end -->
### Convergence dominée pour une série
<!-- basicblock-start oid="ObsRtI885A9VVzjqs73fTlSz" -->
Def. CVD pour une série de fonction::
- $\sum f_{n}\underset{ \underset{ D }{ CVS } }{ \to }S$
- $\left( t\to\sup_{n\in \mathbb{N}}\left| \sum_{k=0}^{n}f_{n}(t) \right| \right)\in \mathcal{L}^{1}(D)$.
<!-- basicblock-end -->
