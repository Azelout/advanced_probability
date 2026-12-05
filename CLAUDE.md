# Fiches de révision : <NOM DU COURS> (<NIVEAU>, <SEMESTRE>, <ENSEIGNANT>)

Projet de fiches de révision en LaTeX, **en français**, construites à partir des documents du cours.
Quand le terme du cours est en anglais, on l'indique entre parenthèses à la première occurrence
(« espérance conditionnelle (*conditional expectation*) »).

## Arborescence

```
lectures/        # slides et polys du cours (sources, lecture seule)
exercices/       # énoncés des TD en PDF (sources, lecture seule)
fiches/
  preambule.tex  # préambule commun à toutes les fiches
  README.md      # index des fiches, conventions, points signalés
  cours/         # Cn_<theme>.tex : une fiche par chapitre du cours
  td/            # TDn_<theme>.tex : une fiche de rappels par TD
  corriges/      # TDn_corrige.tex : corrigé rédigé de chaque TD
```

Ne jamais modifier `lectures/` ni `exercices/`. Les PDF compilés sont versionnés à côté des `.tex`.

## Règles générales

- **Fidélité aux sources.** Tout énoncé vient des slides ou des polys. On cite la source en tête de fiche
  (« Sources : slides, ch. 7 (Déf. 50–52) ; poly X (Prop. 2.1–2.7) »).
- **Hors cours.** Tout résultat standard absent des documents du cours est signalé : environnement `horscours`,
  ou mention « hors cours » / « standard » dans le texte. Ne jamais faire passer un résultat extérieur pour du cours.
- **Sources douteuses.** Si une slide ou un énoncé paraît faux ou incohérent : on le reproduit ou on choisit une
  lecture raisonnable, on l'explique dans un encadré `alerte` (« Attention à l'énoncé ») ou une courte « Remarque sur
  l'énoncé », on laisse un commentaire `% À VÉRIFIER : <raison>` dans le source, et on l'ajoute à la section
  « Points signalés dans les sources » du README. Vérifier sur le PDF avant d'affirmer qu'il y a une erreur.
- **Numérotation.** Un seul compteur par fiche, préfixé par l'identifiant de la fiche : « C6.5 » = énoncé n°5 de la
  fiche C6. Les fiches de TD et les corrigés renvoient aux fiches de cours par ces numéros (« par le théorème de
  Lévy (C4.5) »). Vérifier chaque renvoi dans le PDF compilé : un renvoi faux est pire que pas de renvoi.

## Préambule (`fiches/preambule.tex`)

Repartir du préambule du projet Advanced Probabilities (`~/School/advanced_proba/fiches/preambule.tex`) et adapter :
l'en-tête de `\fiche` (nom du cours, enseignant) et le bloc « Notations du cours » (macros propres à la matière).

Chaque fiche commence par :

```latex
\documentclass[11pt,a4paper]{article}
\input{../preambule.tex}
\begin{document}
\fiche{C5}{Titre français}{Titre anglais du cours}
```

Environnements disponibles (tous sur le même compteur) : `definition`, `theoreme`, `proposition`, `lemme`,
`corollaire`, `exemple`, `remarque`, `horscours` ; `idee` (idée de preuve, petit texte) ; encadrés `piege`
(« Pièges classiques »), `liens` (« Liens entre notions »), `methode`, `alerte` (« Attention à l'énoncé ») ;
pour les TD : `exo[titre]` et les amorces `\outils`, `\meth`, `\indic`, `\rep`.

Utiliser les macros de notation du préambule plutôt que de réécrire `\mathbb{E}` etc. Ajouter une macro au
préambule si elle sert dans plusieurs fiches, en local sinon.

## Fiches de cours (`cours/Cn_*.tex`)

- Une fiche par chapitre (découper un gros chapitre si besoin, en le disant dans le README).
- Ligne de sources en italique, puis sections `\section*{1. ...}` suivant l'ordre du cours.
- Définitions et théorèmes **avec toutes leurs hypothèses**, énoncés de façon autonome. Une `idee` de preuve courte
  quand elle aide à retenir ou sert en exercice.
- `remarque` pour les compléments du cours ; `horscours` pour les résultats extérieurs utiles.
- En fin de fiche : encadré `piege` (erreurs fréquentes, hypothèses oubliées) et encadré `liens` (liens avec les
  autres chapitres, par numéro de fiche).
- Dense mais lisible : listes, formules en display pour les résultats importants, pas de longs paragraphes.

## Fiches de TD (`td/TDn_*.tex`)

À lire **avant** de chercher le TD : ce sont des rappels, **pas un corrigé**.

- En tête : « À lire avant de chercher le TD. Renvois : « C6.9 » = fiche C6, énoncé n°9. Fiches associées : … ».
- Un `exo[titre]` par exercice de l'énoncé, même numérotation, contenant :
  - `\outils` : les résultats du cours utilisés, avec leurs numéros ;
  - `\meth` : la méthode ou l'astuce, sans dérouler la solution ;
  - `\indic` : si besoin, un coup de pouce sur le point bloquant ;
  - `\rep` : **seulement pour les calculs**, le résultat final (valeur ou formule) pour s'autocorriger.
    Pas de `\rep` pour les questions « montrer que ».
- En fin de fiche : tableau « Synthèse : type de question → méthode » (`tabularx`, `booktabs`).

## Corrigés (`corriges/TDn_corrige.tex`)

À lire **après** avoir cherché. Rédigés comme une **copie de concours de classe préparatoire**.

Macros locales en tête de fichier :

```latex
\newtcolorbox{resultat}{enhanced,breakable,sharp corners,boxrule=0.5pt,colback=white,colframe=black,left=4pt,right=4pt,top=2pt,bottom=2pt}
\newcommand{\question}[2]{\par\medskip\noindent\textbf{\ifx\relax#1\relax Question.\else Question~#1.\fi}~\textit{#2}\par\smallskip}
```

Fond :
- Même numérotation que l'énoncé ; rappeler brièvement la question avec `\question{n}{...}`.
- Chaque réponse est une démonstration en phrases complètes : annoncer (« Montrons que… »), poser les notations,
  **vérifier les hypothèses avant chaque théorème**, citer le théorème par son nom et son numéro de fiche,
  préciser le sens des égalités et des limites (p.s., dans $L^p$, en loi…), conclure par une phrase, puis encadrer
  le résultat dans `resultat`.
- Structurer les raisonnements longs : cas, récurrence (initialisation / hérédité / conclusion) en `\emph{...}`.
- Pas de variantes de solution, pas de vérifications numériques, pas de méta-commentaires.

Forme (aération) :
- **Une transformation par ligne** dans les calculs (`align*`), avec la justification à droite
  (`&&\text{(linéarité)}`) quand elle n'est pas évidente.
- Texte enchaîné par des connecteurs logiques (or, donc, d'où, ainsi, par conséquent, mais…).
- Paragraphes courts ; aucune formule importante noyée dans une phrase, la mettre en display.

## Workflow

1. Lire les sources concernées (slides, polys, énoncé PDF) **avant** d'écrire. Pour un TD, identifier les chapitres
   utilisés et lire les fiches de cours correspondantes pour avoir les bons numéros.
2. Rédiger la fiche.
3. Compiler et corriger toutes les erreurs ; regarder aussi les `Overfull \hbox` notables et les renvois `??`.
4. Pour un corrigé ou une `\rep` : refaire chaque calcul indépendamment (à la main, ou avec un script Python/SymPy
   dans un répertoire temporaire, jamais dans le dépôt). Pour les corrigés, faire relire le fond par un agent
   indépendant qui refait les calculs sans voir les miens, et signaler dans le README ce qui a été relu.
5. Mettre à jour `fiches/README.md` : tableau des fiches (fichier, contenu, source), tableau des corrigés (pages,
   points d'énoncé signalés), section « Points signalés dans les sources », ordre de révision conseillé.

## Compilation

```sh
cd fiches/cours    && latexmk -pdf *.tex
cd ../td           && latexmk -pdf *.tex
cd ../corriges     && latexmk -pdf *.tex
latexmk -c         # nettoie les auxiliaires, garde les PDF
```

Ne pas committer les fichiers auxiliaires (`.aux`, `.log`, `.fls`, `.fdb_latexmk`, `.out`, `.synctex.gz`).
