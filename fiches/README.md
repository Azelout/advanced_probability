# Fiches de révision : Advanced Probabilities (M1, S1, V. M. Lambert)

Fiches en LaTeX, en français. Le terme anglais du cours est indiqué entre parenthèses quand il diffère.

- `preambule.tex` : préambule commun (environnements `definition`, `theoreme`, `proposition`, `lemme`,
  `remarque`, `horscours`, encadrés `piege`, `liens`, `methode`, `alerte`).
- `cours/` : 9 fiches de cours, une par chapitre des slides (vecteurs gaussiens et espérance conditionnelle à part).
- `td/` : 6 fiches de rappels, une par TD, à lire **avant** de chercher les exercices.
- `methodes/` : fiches méthode transversales (« comment traiter tel type de question »), nommées `Mn` d'après le chapitre
  de cours associé (M8 ↔ C8).

## Compilation

```sh
cd fiches/cours && latexmk -pdf *.tex
cd ../td        && latexmk -pdf *.tex
latexmk -c      # nettoie les fichiers auxiliaires (garde les PDF)
```

## Conventions

- **Numérotation** : un seul compteur par fiche, préfixé par la fiche. « C6.5 » désigne l'énoncé n°5 de la
  fiche C6 (ici, la proposition qui liste les propriétés de l'espérance conditionnelle). Les fiches de TD renvoient
  aux fiches de cours par ces numéros.
- **Hors cours** : tout résultat standard absent des documents du cours est signalé « Hors cours » ou « standard ».
- **% À VÉRIFIER** : commentaire LaTeX laissé dans le source là où le cours ou l'énoncé paraît incohérent
  (détail dans les encadrés « Attention à l'énoncé »).
- **Fiches de TD** : outils du cours, méthode et indication, sans corrigé rédigé. La « Réponse » est donnée seulement
  pour les calculs (valeur numérique ou formule finale), pour vous permettre de vérifier votre résultat.

## Liste des fiches

| Fiche | Fichier | Contenu | Source |
|---|---|---|---|
| C1 | `cours/C1_espaces_probabilises.tex` | Tribus, tribu engendrée, filtration, v.a., probabilité, probabilité conditionnelle, Bayes | slides ch. 1–3 |
| C2 | `cours/C2_mesure_integration.tex` | Lebesgue, comptage, négligeables, densités, transfert, lois usuelles | slides ch. 4 |
| C3 | `cours/C3_independance.tex` | Indépendance (événements, tribus, v.a.), Borel–Cantelli, mesure produit, densités | slides ch. 5 |
| C4 | `cours/C4_convergences.tex` | Fonction caractéristique, convergence en loi, Lévy, LGN, TCL, modes de convergence (hors cours) | slides ch. 6 (début) |
| C5 | `cours/C5_vecteurs_gaussiens.tex` | Gaussienne réelle, vecteurs gaussiens, 𝒩_d(m, K), indépendance ⇔ covariance nulle | slides ch. 6 + poly |
| C6 | `cours/C6_esperance_conditionnelle.tex` | 𝔼[X \| 𝒢] : définition, propriétés, partition, densités, cas gaussien | slides ch. 7 + 2 polys |
| C7 | `cours/C7_changement_de_loi.tex` | Absolue continuité, Radon–Nikodym, formule de Bayes conditionnelle | slides ch. 8 |
| C8 | `cours/C8_martingales_temps_arret.tex` | Processus, martingales, Doob, temps d'arrêt, théorème d'arrêt | slides ch. 9 |
| C9 | `cours/C9_processus_de_poisson.tex` | Processus ponctuel, comptage, Poisson, inter-arrivées exponentielles | slides ch. 10 + poly |
| TD1 | `td/TD1_tribus_probabilites.tex` | Tribus, compatibilité de probabilités, Bayes | C1 |
| TD2 | `td/TD2_mesure_transfert.tex` | Transfert, Poisson → exponentielle, log-normale | C2, C9, C5 |
| TD3 | `td/TD3_independance_convergence_gaussiens.tex` | Borel–Cantelli, convergences, TCL, vecteurs gaussiens, Black–Scholes | C3, C4, C5 |
| TD4 | `td/TD4_esperance_conditionnelle.tex` | Lois conditionnelles, max/min, régression gaussienne | C6, C3, C5 |
| TD5 | `td/TD5_martingales_poisson.tex` | Temps d'arrêt, martingales, Poisson, paradoxe de l'autobus | C8, C6, C9 |
| TD6 | `td/TD6_arret_optionnel.tex` | Martingales exponentielles, théorème d'arrêt, ruine | C8 |

## Fiches méthode

| Fiche | Fichier | Contenu | Source |
|---|---|---|---|
| M8 | `methodes/M8_martingales.tex` | Méthodes martingales : vérifier une martingale (modèle de rédaction), catalogue des martingales types, sub/supermartingales (drift, Jensen), stopping times, optional stopping (τ borné, schéma en 4 étapes pour τ non borné), τ < ∞ p.s., modèles à loi conditionnelle (urne de Pólya, Wright–Fisher), résultats sur la random walk (sortie, durée, ruine, transformée de Laplace), temps d'attente d'un mot (singe, casino de joueurs), convergence et loi de la limite (Beta de Pólya, fixation), inégalités de Doob ; synthèse type de question → méthode | slides ch. 9, C8, C6, TD5, TD6 ; `lectures/Martingale1–3` |
| M9 | `methodes/M9_poisson_process.tex` | Méthodes Poisson process : trois réflexes (traduire en N, increments disjoints, relancer le processus), toolkit et formulaire ; 11 méthodes numérotées M9.1–M9.11 (dictionary T ↔ N, waiting times, plusieurs instants, memoryless / strong Markov property, compensated Poisson process, densité des arrival times, conditionnement par {N_t = n} et order statistics, somme et conditionnement de Poisson indépendantes, mixed Poisson, théorèmes limites, bus paradox) ; synthèse type de question → méthode | slides ch. 10, poly (Déf. 33, Thm 34–39), C9, TD2 ex. 2, TD3 ex. 4–5, TD4 ex. 1–3, TD5 ex. 8–11 |

Fiche rédigée en français avec les **termes mathématiques anglais** (martingale, stopping time, optional stopping,
predictable…), le terme français étant donné à la première occurrence. Les formules de random walk (probabilités de
sortie, durées moyennes symétrique et biaisée, transformées de Laplace) ont été vérifiées numériquement par résolution
exacte des équations de récurrence.

M9 suit la même convention. Chaque méthode donne : quand l'utiliser, la recette, un exemple court et les exercices de TD où
elle sert. Les résultats absents du cours sont signalés « hors cours » ou « standard » : loi binomiale de N_s sachant N_t,
covariance, martingales (N_t − λt)² − λt et exponentielle, order statistics, superposition, intégrale Gamma. Les formules et
exemples nouveaux (CDF d'Erlang et sa dérivée, P(N_1 = 1, N_3 = 4) = 4e⁻³/3, loi conditionnelle binomiale, E(T_1 | N_t = n) = t/(n+1),
limite de la characteristic function de (X_λ − λ)/√λ, mélange Poisson–exponentielle) ont été vérifiés avec SymPy. Les autres
résultats sont repris des corrigés relus.

```sh
cd fiches/methodes && latexmk -pdf *.tex && latexmk -c
```

## Fiches de lois

`lois/` : deux formulaires au format paysage, une loi par page, avec sommaire cliquable et barre de navigation en bas
de chaque page. Chaque page donne la carte d'identité de la loi (support, masse ou densité, f.d.r., espérance, variance,
moments, transformées), les graphes pour trois jeux de paramètres, les propriétés, les pièges
et l'endroit où la loi intervient dans le cours et les TD (renvois numérotés). Une pastille indique le statut de la loi :
au programme (slides), hors cours mais vue en TD, ou hors cours.

| Fiche | Fichier | Lois |
|---|---|---|
| LD | `lois/LD_lois_discretes.tex` | uniforme, Bernoulli, binomiale, hypergéométrique, géométrique, Pascal, Poisson, multinomiale |
| LC | `lois/LC_lois_continues.tex` | uniforme, exponentielle, Gamma, normale, vecteur gaussien, log-normale, khi-deux, Student, Fisher, Bêta, Cauchy, Laplace, Weibull, Pareto |

Les courbes sont tracées à partir de tables calculées par scipy (`lois/data/`). Les formules (moments, quantiles)
ont été vérifiées numériquement contre scipy.

```sh
cd fiches/lois && uv run gen_data.py   # régénère data/*.dat (seulement si on change les paramètres des graphes)
latexmk -pdf LD_lois_discretes.tex LC_lois_continues.tex && latexmk -c
```

## Corrigés

`corriges/` : corrigé complet de chaque TD, rédigé comme une copie de concours de classe préparatoire, à lire **après**
avoir cherché l'exercice avec la fiche de rappels. Même numérotation que l'énoncé. Chaque réponse est une démonstration en
phrases complètes : on annonce ce que l'on montre, on vérifie les hypothèses avant chaque théorème (cité par son nom et
son numéro, « par le théorème de Lévy (C4.5) »), on précise le sens des égalités et convergences (p.s., L^p, en loi), on conclut,
puis on encadre le résultat. Les calculs sont écrits une étape par ligne, et les étapes du raisonnement sont reliées
par des connecteurs (or, donc, d'où…). Les outils absents du cours sont signalés « hors cours » ; les énoncés douteux font l'objet
d'une courte « Remarque sur l'énoncé » et d'un `% À VÉRIFIER` dans le source.
Le fond de chaque corrigé a été relu par un relecteur indépendant, qui a refait les calculs ; la réécriture en style copie
qui a suivi n'a pas été relue à nouveau (les résultats encadrés ont été comparés à la version relue).

| Corrigé | Pages | Points d'énoncé signalés |
|---|---|---|
| `corriges/TD1_corrige.tex` | 6 | ex. 1.3 : sens de 𝒯₁ × 𝒯₂ (pavés) ; ex. 4 : « baisse » = complémentaire de « hausse » |
| `corriges/TD2_corrige.tex` | 7 | ex. 2 : processus de Poisson supposé ; application : conditionnement par {τ > 10} |
| `corriges/TD3_corrige.tex` | 16 | ex. 10 : « erf » = f.d.r. de 𝒩(0,1) ; facteur K manquant en IV.2 (et dans les paramètres de V.2) |
| `corriges/TD4_corrige.tex` | 11 | aucun ; ex. 3 : sens donné à « sachant {Y = y} » |
| `corriges/TD5_corrige.tex` | 14 | ex. 3C : « {τ = i} indépendant de 𝓕ᵢ » rend τ déterministe ; preuve donnée pour tout τ borné |
| `corriges/TD6_corrige.tex` | 11 | ex. 1 : indépendance des Zᵢ supposée ; ex. 2 : martingale seulement si p = ½, et P(X_T = 150) = 2/3 ≠ p (cas p ≠ ½ traité) |
| `corriges/LAST_CMo_ADVP26_corrige.tex` | 8 | Last CMO 2026 (énoncé `exercices/last_cmo_advp26/`), termes mathématiques en anglais. Ex. 3.2 : 𝓕ₙ = σ(X₁,…,Xₙ) faux pour n ≥ 2 (inclusion stricte, contre-exemple) ; ex. 4.2 : hypothèse XY ∈ L¹ ajoutée. Comparé à la correction officielle (`corriges/last_cmo/Exercises-CMO-2311.pdf`) : mêmes résultats aux ex. 1 et 2 ; ses parties « ex. 3 » et « ex. 4 » corrigent d'autres exercices |

```sh
cd fiches/corriges && latexmk -pdf *.tex && latexmk -c
```

## Ordre de révision conseillé

1. **C1 → TD1** : le vocabulaire de base.
2. **C2 → TD2** : intégrer et calculer des lois (le transfert sert partout ensuite).
3. **C3** : indépendance, prérequis de tout le reste.
4. **C4 → C5 → TD3** : convergences puis vecteurs gaussiens (le TD3 mélange les trois fiches C3–C5).
5. **C6 → TD4** : espérance conditionnelle, chapitre central de l'examen.
6. **C7** : court, mais réutilise C6 (formule de Bayes conditionnelle).
7. **C8 → C9 → TD5 → TD6** : martingales et temps d'arrêt, puis Poisson ; TD5 couvre les deux, TD6 approfondit l'arrêt.
   Relire ensuite **M8** (fiche méthode martingales), puis refaire TD5 ex. 2–8 et TD6 avec sa synthèse.
   Pour Poisson : **M9** (fiche méthode Poisson process), puis refaire TD2 ex. 2, TD4 ex. 1–3 et TD5 ex. 8–11.

Avant l'examen : relire tous les encadrés **« Pièges classiques »** et les tableaux **« type de question → méthode »**
à la fin de chaque fiche de TD.

## Points signalés dans les sources

- C2 : les slides écrivent ln(S_T/s₀) ∼ 𝒩(r, σ²T) dans l'exemple du call. Reproduit tel quel ; en Black–Scholes
  usuel, la moyenne serait (r − σ²/2)T.
- C8 : le théorème du temps d'entrée est énoncé dans les slides sans hypothèse ; en temps continu, il en faut
  (cas « processus continu, fermé » traité au TD5).
- C6 : la propriété « 𝔼(X 𝔼(Y|𝒢)) = 𝔼(XY) » est énoncée dans le cours sous la seule hypothèse 𝔼|X 𝔼(Y|𝒢)| < ∞,
  ce qui ne suffit pas à garantir que 𝔼(XY) existe. La fiche suppose 𝔼|XY| < ∞.
- TD3, ex. 10 : l'énoncé définit « erf » comme la fonction de répartition de 𝒩(0, 1) (notation non standard).
  Le facteur K manque en IV.2 (vérifié sur le PDF), et aussi dans la liste de paramètres de V.2.
- TD5, ex. 3 : « {τ = i} indépendant de 𝓕ᵢ » combiné à « τ temps d'arrêt » force τ déterministe ;
  la fiche propose deux lectures non dégénérées.
- TD6, ex. 1 : l'indépendance des Z_i n'est pas écrite dans l'énoncé.
- Notes manuscrites (`lectures/Martingale3_1.pdf`, ex. 1) : elles écrivent 1 ≤ B_n ≤ n+1, alors que B_0 = 0 ; la bonne borne
  est 0 ≤ B_n ≤ n (signalé dans M8).
- Notes Pólya (`lectures/Martingale2.pdf`, §5) : la formule des moments factoriels est fausse avec la factorielle montante
  définie au §2 ; elle est juste avec des factorielles décroissantes pour K_n et n (vérifié numériquement, signalé dans M8).
- Last CMO 2026, ex. 3.2 : l'énoncé demande de montrer 𝓕ₙ = σ(X₁, …, Xₙ) pour la filtration naturelle de Mₙ = X₁⋯Xₙ.
  C'est vrai pour n = 1 et faux pour n ≥ 2, même à un négligeable près : {X₁ = 0, X₂ = 0} ∉ 𝓕ₙ, car une fois Mₖ = 0 les Xⱼ suivants
  ne se lisent plus. Seule l'inclusion 𝓕ₙ ⊂ σ(X₁, …, Xₙ) est vraie ; elle suffit pour les questions 4 et 6.
- Last CMO 2026, ex. 4.2 : même hypothèse insuffisante que dans C6 (𝔼|X 𝔼(Y|𝒢)| < ∞ seulement) ; le corrigé ajoute XY ∈ L¹
  et donne un contre-exemple.
- Correction officielle du Last CMO 2026 (`corriges/last_cmo/Exercises-CMO-2311.pdf`) : la partie « Exercise 3 » corrige un
  autre exercice (somme aléatoire S, processus de Poisson, martingale Nₙ − λn), et la partie « Exercise 4 » démontre la tower
  property au lieu de 𝔼(XY | 𝒢) = X 𝔼(Y | 𝒢). Ex. 2 : la ligne « Assume that P(X ≥ 0) = 1 » est incompatible avec un vecteur centré
  non nul ; elle ne sert pas et a été ignorée. Ex. 1 et 2 : mêmes résultats que le corrigé du dépôt.
- TD6, ex. 2 : l'énoncé affirme P(X_T = 150) = p. C'est faux en général : (X_n) n'est une martingale que si p = 1/2,
  et alors P(X_T = 150) = 2/3.
