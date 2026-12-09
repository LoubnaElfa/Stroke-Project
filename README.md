# Stroke-Project
Analyse statistique exploratoire et comparaison de modèles d'apprentissage automatique appliquées à la classification du statut d'accident vasculaire cérébral (AVC), sous R.
# Classification du statut AVC en contexte de fort déséquilibre de classes

**RAPPORT PROJET MASTER UE: HAH812E9**


## SYNTHÈSE

### Résumé

Contexte. La rareté relative des cas positifs constitue un défi central dans l’évaluation de classificateurs binaires : un modèle peut afficher une exactitude élevée sans reconnaître la classe d’intérêt. Ce travail étudie le statut d’accident vasculaire cérébral (AVC) dans une base de 5 110 observations comportant 249 cas positifs (4,87 %).

Méthodes. L’analyse comprend une caractérisation des distributions, des tests d’association corrigés pour comparaisons multiples et une analyse en composantes principales (ACP). Quatre familles de classificateurs (CART, KNN, forêt aléatoire et SVM linéaire) sont comparées à une référence constante. Le protocole repose sur un découpage stratifié 80/20, une validation croisée en cinq plis, un prétraitement ajusté dans chaque pli et une comparaison entre apprentissage naturel et sous-échantillonnage de la classe majoritaire. Les hyperparamètres sont sélectionnés selon la précision moyenne (AP). Un seuil alternatif est déterminé sur les prédictions hors pli.

Résultats. L’âge présente la plus forte association univariée (corrélation bisériale de rang : 0,669). Les deux premiers axes de l’ACP restituent 28,44 % de l’inertie. Sur le test (n = 1 021 ; 49 AVC), la référence atteint 95,20 % d’exactitude mais une sensibilité nulle. Le SVM sous-échantillonné obtient la meilleure AP moyenne en validation croisée (0,203 ± 0,033) ; son AP test est de 0,203 et son AUC ROC de 0,862. Au seuil hors pli, il détecte 41 des 49 AVC, avec 242 faux positifs (sensibilité 83,7 %, précision 14,5 %). La forêt naturelle au seuil hors pli détecte 43 cas sur 49 ; le SVM naturel présente la meilleure AP test observée (0,243), sans que ce constat justifie une sélection a posteriori.

Conclusion. Les résultats montrent l’intérêt de distinguer classement, décision et exactitude globale. Le rééquilibrage n’améliore pas uniformément la précision moyenne ; l’ajustement des seuils constitue une alternative pertinente. L’origine non documentée des observations, l’absence de temporalité, la rareté des cas positifs et l’absence de validation externe limitent la portée des conclusions.

**Mots-clés : AVC ; apprentissage supervisé ; classification déséquilibrée ; validation croisée ; précision-rappel ; ACP ; seuil de décision.**

## REPÈRES DE LECTURE

### Sommaire

*La colonne « Page » renvoie à la pagination du PDF.*

| Partie | Contenu | Page |
| --- | --- | --- |
| 1 | Introduction, objectifs et hypothèses | 4 |
| 2 | Données et qualité | 5–6 |
| 3 | Analyse descriptive et associations | 7–12 |
| 4 | Analyse multivariée exploratoire | 13–15 |
| 5 | Protocole de modélisation | 16–17 |
| 6 | Résultats prédictifs internes | 18–25 |
| 7 | Interprétabilité | 26–27 |
| 8 | Discussion, limites et perspectives | 28–29 |
| 9 | Conclusion et reproductibilité | 30 |
|  | Références bibliographiques | 31 |
| A | Tableaux complémentaires | 32–33 |

#### Principales abréviations

| Sigle | Signification |
| --- | --- |
| AVC | Accident vasculaire cérébral |
| IMC | Indice de masse corporelle (kg/m²) |
| ACP | Analyse en composantes principales |
| CART | Arbre de classification et de régression |
| KNN | k plus proches voisins |
| RF | Forêt aléatoire (Random Forest) |
| SVM | Machine à vecteurs de support |
| AP | Average precision (précision moyenne) |
| AUC ROC | Aire sous la courbe ROC |
| OOF | Out-of-fold : prédiction hors pli |
| BA | Exactitude équilibrée |
| IC | Intervalle de confiance |

Les nombres décimaux sont présentés avec une virgule. Les résultats sont arrondis uniquement à l’affichage ; tous les calculs reposent sur les exports numériques.

## 1 / INTRODUCTION

### Problématique scientifique

La classification de données de santé constitue un domaine où l’évaluation d’un modèle dépend autant de la distribution de la variable cible que de ses propriétés algorithmiques. Lorsque la classe d’intérêt est rare, l’exactitude globale accorde mécaniquement davantage de poids aux observations négatives. Une stratégie constante peut alors présenter un score apparemment satisfaisant malgré une incapacité totale à identifier les événements positifs. Les courbes précision-rappel rendent ce phénomène plus visible que les seules courbes ROC [1].

L’objet du travail est la classification d’un statut AVC enregistré dans un fichier de données comprenant des caractéristiques démographiques, socio-professionnelles et médicales. La temporalité de mesure des variables, la date de survenue éventuelle d’un AVC et le suivi ne sont pas documentés. En conséquence, il s’agit d’une étude de classification interne, non d’une étude pronostique à horizon temporel défini.

#### Question de recherche

**Dans quelle mesure la gestion du déséquilibre et le choix du seuil modifient-ils les performances de classification du statut AVC, à information disponible et partition d’évaluation identiques ?**

#### Objectifs spécifiques

- Décrire les caractéristiques des observations et quantifier les données manquantes.
- Explorer les associations brutes entre caractéristiques et statut AVC, puis examiner les structures multivariées.
- Comparer les modèles à un classificateur de référence par des mesures adaptées à la rareté de la classe positive.
- Évaluer séparément l’effet du sous-échantillonnage et celui d’un seuil déterminé hors pli ; examiner la stabilité et les faux positifs.
- Discuter les limites, la reproductibilité et les conditions nécessaires à une validation clinique ultérieure.

#### Hypothèses de travail

H1 : l’exactitude seule est insuffisante. H2 : un rééquilibrage ou un seuil adapté augmente la sensibilité, avec un coût potentiel en spécificité. H3 : certains prédicteurs, notamment l’âge, présentent une information discriminante, mais les associations brutes ne démontrent ni causalité ni utilité clinique indépendante.

## 2 / DONNÉES

### Population analytique et variables

Le fichier CSV étudié est celui fourni dans le projet via Google Drive. Il comporte 5 110 lignes et 12 colonnes : un identifiant, dix prédicteurs et une cible binaire. Les observations sont traitées comme unités d’analyse, sans supposer un plan d’échantillonnage représentatif. Le recrutement, les critères d’inclusion, le lieu, la période, le protocole de collecte, la licence et les modalités d’établissement du statut AVC ne sont pas documentés dans les éléments transmis.

*Tableau 1 — Dictionnaire des variables.*

| Variable | Type | Définition opérationnelle |
| --- | --- | --- |
| id | Identifiant | Identifiant technique exclu de la modélisation |
| stroke | Binaire | 1 = statut AVC ; 0 = absence enregistrée |
| age | Quantitative | Âge en années, valeurs fractionnaires incluses |
| avg_glucose_level | Quantitative | Niveau glycémique moyen ; unité non documentée |
| bmi | Quantitative | Indice de masse corporelle |
| hypertension | Binaire | Indicateur d’hypertension (0/1) |
| heart_disease | Binaire | Indicateur de pathologie cardiaque (0/1) |
| gender | Nominale | Female / Male / Other |
| ever_married | Binaire nominale | A déjà été marié(e) : Yes / No |
| work_type | Nominale | Enfant, secteur public, privé, indépendant, jamais travaillé |
| Residence_type | Nominale | Rural / Urban |
| smoking_status | Nominale | Ancien, jamais, actuel, non renseigné |

L’indicateur de mariage ne renseigne pas nécessairement la situation conjugale actuelle. La catégorie « Other » est conservée conformément à la codification observée. La base contient aussi les populations pédiatriques ; il n’est donc pas approprié d’interpréter l’IMC avec des seuils adultes universels.

#### Intégrité de la base

Les chaînes « N/A », « Unknown » et les champs vides sont traités comme valeurs manquantes lors de l’import. La cible et les autres variables, à l’exception de l’IMC et du statut tabagique, sont complètes. La documentation de provenance doit être complétée avant diffusion à une revue.

### Déséquilibre et données manquantes

![Figure 1 — Distribution du statut AVC.](figures/01_cible.png)

*Figure 1 — Distribution du statut AVC.*

La classe négative rassemble 4 861 observations (95,13 %) contre 249 positives (4,87 %), soit 19,5 observations négatives par positive. Une prédiction systématiquement négative atteint donc 95,13 % d’exactitude sur la base entière.

![Figure 2 — Proportion de données manquantes.](figures/02_manquants.png)

*Figure 2 — Proportion de données manquantes.*

Les seules variables incomplètes sont le tabagisme (1 544 ; 30,22 %) et l’IMC (201 ; 3,93 %). Il existe 1 745 cellules manquantes, et non nécessairement autant d’individus. L’information tabagique manquante est conservée comme catégorie explicite.

Le taux d’IMC manquant est de 16,06 % chez les AVC contre 3,31 % chez les non-AVC ; le tabagisme manquant représente respectivement 18,88 % et 30,80 %. Ces écarts motivent une analyse de sensibilité, sans permettre de déterminer le mécanisme de non-réponse.

## 3 / EXPLORATION

### Distributions quantitatives

![Figure 3 — Histogrammes de l’âge, de la glycémie moyenne et de l’IMC.](figures/04_histogrammes.png)

*Figure 3 — Histogrammes de l’âge, de la glycémie moyenne et de l’IMC.*

La distribution de l’âge couvre la petite enfance jusqu’à 82 ans et présente plusieurs zones de concentration, sans forme gaussienne évidente. La glycémie est asymétrique à droite, avec une concentration principale autour de 80–100 et une seconde concentration vers 200–230. L’IMC se concentre autour de 25–35, avec une longue queue supérieure.

*Tableau 2 — Statistiques descriptives sur valeurs observées.*

| Variable | n | Moy. | É.T. | Méd. | Q1–Q3 | Min–max |
| --- | --- | --- | --- | --- | --- | --- |
| Âge | 5110 | 43,23 | 22,61 | 45,00 | 25,00–61,00 | 0,08–82,00 |
| Glycémie | 5110 | 106,15 | 45,28 | 91,89 | 77,25–114,09 | 55,12–271,74 |
| IMC | 4909 | 28,89 | 7,85 | 28,10 | 23,50–33,10 | 10,30–97,60 |

Les moyennes de glycémie et d’IMC sont supérieures aux médianes, ce qui concorde avec leurs queues droites. Les statistiques de position robustes (médiane et intervalle interquartile) complètent moyenne et écart-type. Les amplitudes sont rapportées dans les unités du fichier.

### Dispersion et valeurs atypiques

![Figure 4 — Boîtes à moustaches des variables quantitatives.](figures/05_boxplots.png)

*Figure 4 — Boîtes à moustaches des variables quantitatives.*

L’âge ne présente aucune observation atypique selon la règle de Tukey appliquée globalement. La glycémie présente 627 valeurs atypiques (12,27 %), presque exclusivement élevées ; l’IMC en présente 110 (2,24 %). Ces observations ne sont pas automatiquement des erreurs : une vérification de leur cohérence et de leur mesure est nécessaire.

#### Règle de repérage

IQR = Q3 − Q1. Les observations situées en dessous de Q1 − 1,5 × IQR ou au-dessus de Q3 + 1,5 × IQR sont qualifiées d’atypiques au sens descriptif.

La valeur maximale d’IMC (97,6) et les fortes valeurs de glycémie justifient un examen de la qualité des mesures. Aucune exclusion arbitraire n’est réalisée : tronquer les extrêmes pourrait supprimer un signal pertinent. Des variantes robustes du prétraitement seront à explorer.

### Structure des variables qualitatives

![Figure 5 — Distributions marginales des sept variables qualitatives.](figures/03_distributions_qualitatives.png)

*Figure 5 — Distributions marginales des sept variables qualitatives.*

Les modalités majoritaires sont Female (58,59 %), antécédent de mariage (65,62 %) et secteur privé (57,24 %). Les résidences rurale et urbaine sont presque équilibrées (49,20 % et 50,80 %). L’hypertension concerne 9,75 % des observations et la pathologie cardiaque 5,40 %. Sur le total, 37,03 % déclarent ne jamais avoir fumé ; 30,22 % sont non renseignés, 17,32 % anciens fumeurs et 15,44 % fumeurs actuels.

La catégorie « Other » (n = 1) et la modalité « Never_worked » (n = 22) sont très rares. Leur absence éventuelle dans un pli doit être gérée lors de l’encodage ; leurs taux observés ne permettent pas de tirer de conclusion démographique.

Les proportions de tabagisme parmi les 3 566 réponses renseignées diffèrent : 53,06 % n’ont jamais fumé, 24,82 % sont anciens fumeurs et 22,13 % fument. Elles ne doivent pas être confondues avec les proportions sur les 5 110 observations.

### Composition des classes et proportion d’AVC

![Figure 6 — Composition conditionnelle des classes.](figures/06_qualitatives_par_classe.png)

*Figure 6 — Composition conditionnelle des classes.*

Le groupe AVC contient une proportion plus élevée de personnes ayant déjà été mariées (88,35 % contre 64,45 %), d’hypertendus (26,51 % contre 8,89 %) et de personnes avec pathologie cardiaque (18,88 % contre 4,71 %). Les indépendants et anciens fumeurs sont également davantage représentés dans le groupe AVC. Le genre et le lieu de résidence présentent des différences plus faibles.

![Figure 7 — Proportion observée d’AVC dans chaque modalité.](figures/07_avc_par_modalite.png)

*Figure 7 — Proportion observée d’AVC dans chaque modalité.*

L’AVC est enregistré chez 17,03 % des personnes avec pathologie cardiaque contre 4,18 % sans, et 13,25 % avec hypertension contre 3,97 % sans. La proportion est de 7,91 % chez les anciens fumeurs, 5,32 % chez les fumeurs actuels, 4,76 % chez les jamais-fumeurs et 3,04 % chez les non renseignés.

La proportion d’AVC est de 6,56 % avec antécédent de mariage contre 1,65 % sans ; elle est de 7,94 % chez les indépendants, 5,09 % dans le privé, 5,02 % dans le public et 0,29 % chez les enfants. Les écarts pour le genre (5,11 % hommes ; 4,71 % femmes) et la résidence (5,20 % urbaine ; 4,53 % rurale) sont modestes. Les taux nuls pour les modalités rares ne prouvent pas une absence de risque. Les deux figures diffèrent par leur dénominateur : modalité parmi une classe, ou AVC parmi une modalité.

### Distributions conditionnelles quantitatives

![Figure 8 — Boîtes à moustaches selon le statut AVC.](figures/08_boxplots_conditionnels.png)

*Figure 8 — Boîtes à moustaches selon le statut AVC.*

La médiane d’âge passe de 43 à 71 ans. La glycémie présente une dispersion interquartile plus importante chez les AVC (79,79–196,71 contre 77,12–112,83). L’IMC médian est légèrement supérieur chez les AVC (29,7 contre 28,0), mais les deux distributions se recouvrent fortement.

![Figure 9 — Densités conditionnelles et médianes.](figures/09_violons_conditionnels.png)

*Figure 9 — Densités conditionnelles et médianes.*

Les violons précisent la structure des groupes : la densité d’âge des AVC est concentrée aux âges élevés ; la glycémie semble présenter deux concentrations, notamment chez les AVC. L’IMC montre une séparation beaucoup moins nette. Les largeurs décrivent des densités estimées, non les effectifs relatifs (249 contre 4 861).

Le faible effectif des cas et l’IMC manquant plus fréquent parmi eux invitent à interpréter ces différences comme des contrastes descriptifs sur données disponibles.

### Tests d’association et tailles d’effet

Les variables qualitatives sont analysées par test du χ² de Pearson (sans correction de continuité), ou par test exact de Fisher simulé (10 000 réplications) lorsque les effectifs attendus sont insuffisants. Les variables quantitatives sont comparées par Mann–Whitney sur données observées, sans hypothèse de normalité. Le seuil de 5 % est appliqué aux p-valeurs ajustées par Benjamini–Hochberg (BH) sur les dix comparaisons [2].

*Tableau 3 — Associations bivariées et tailles d’effet.*

| Variable | Test | Effet (V / rᵦ) | p ajustée BH |
| --- | --- | --- | --- |
| Genre | Fisher simulé | 0,010 | 0,573 |
| Mariage | Khi-deux | 0,108 | 2,40e-14 |
| Travail | Fisher simulé | 0,098 | 1,28e-04 |
| Résidence | Khi-deux | 0,015 | 0,299 |
| Tabagisme | Khi-deux | 0,076 | 3,48e-06 |
| Hypertension | Khi-deux | 0,128 | 2,02e-19 |
| Pathologie cardiaque | Khi-deux | 0,135 | 2,60e-21 |
| Âge | Mann-Whitney | 0,669 | ≈ 0\* |
| Glycémie | Mann-Whitney | 0,221 | 7,28e-09 |
| IMC | Mann-Whitney | 0,159 | 1,28e-04 |

\* Valeur retournée numériquement égale à zéro, et non une probabilité mathématique nulle. V : V de Cramér ; rᵦ : corrélation bisériale de rang.

V = √[χ² / (n × min(r − 1, c − 1))] ; rᵦ = 2U / (n₁n₀) − 1, avec le groupe AVC en premier. V mesure l’intensité d’une association nominale, sans direction ; rᵦ positif traduit une tendance à des rangs plus élevés chez les AVC.

Huit variables sur dix présentent une association après correction. L’âge se distingue par un effet de 0,669, suivi, parmi les variables quantitatives, de la glycémie (0,221) et de l’IMC (0,159). Les effets nominaux sont plus modestes (V ≤ 0,135). Le genre et la résidence ne franchissent pas le seuil retenu. Cela ne démontre ni absence d’effet dans la population, ni indépendance conditionnelle. Les différences de mariage, d’activité et de tabagisme peuvent notamment refléter des distributions d’âge différentes.

## 4 / ACP

### Décomposition de l’inertie

L’ACP [3,4] est appliquée à 23 colonnes numériques après codage disjonctif complet des catégories, imputation de l’IMC par sa moyenne globale pour cette analyse descriptive seulement, et représentation du tabagisme inconnu comme modalité. L’identifiant et le statut AVC sont exclus des variables actives. Les colonnes sont centrées-réduites ; les axes sont les vecteurs propres de la matrice de corrélation.

Pour une matrice standardisée Z, R = ZᵀZ/n ; Rvⱼ = λⱼvⱼ. Les coordonnées factorielles sont Zvⱼ et l’inertie expliquée par l’axe j est λⱼ / Σλₖ. L’objectif est exploratoire et ne consiste pas à optimiser une séparation de classes.

![Figure 10 — Éboulis des cinq premières valeurs propres.](figures/10_eboulis_acp.png)

*Figure 10 — Éboulis des cinq premières valeurs propres.*

Le premier axe restitue 18,41 % de l’inertie et le deuxième 10,03 %, soit 28,44 % cumulés. Les axes 3 à 5 apportent respectivement 8,74 %, 8,08 % et 7,62 %. Les cinq axes totalisent 52,89 % ; une projection en deux dimensions ne résume donc qu’une partie de la structure.

*Tableau 4 — Inertie restituée par les cinq premiers axes.*

| Axe | Valeur propre | Inertie (%) | Cumul (%) |
| --- | --- | --- | --- |
| 1 | 4,235 | 18,41 | 18,41 |
| 2 | 2,306 | 10,03 | 28,44 |
| 3 | 2,011 | 8,74 | 37,19 |
| 4 | 1,858 | 8,08 | 45,27 |
| 5 | 1,753 | 7,62 | 52,89 |

### Interprétation des axes factoriels

![Figure 11 — Cercle des corrélations — plan 1–2.](figures/11_cercle_correlations.png)

*Figure 11 — Cercle des corrélations — plan 1–2.*

L’axe 1 oppose un profil d’âge élevé associé à un antécédent de mariage, à des profils d’enfants, sans mariage et au tabagisme non renseigné. Les contributions de l’âge (16,65 %), des deux indicatrices de mariage (15,78 % chacune) et de la modalité enfant (13,78 %) structurent cet axe. L’axe 2 est notamment porté par les modalités Female et Male (21,28 % chacune) et les deux indicatrices de pathologie cardiaque (15,95 % chacune).

Le carré du cosinus cumulé sur le plan est d’environ 0,707 pour l’âge, 0,681 pour chacune des modalités maritales et 0,653 pour les enfants ; la résidence est très mal représentée sur ce plan, mais structure essentiellement le troisième axe. Les vecteurs proches de l’origine ne sont donc pas nécessairement sans information.

Les indicatrices complémentaires ont mécaniquement des orientations opposées. Leur présence simultanée et le centrage-réduction des modalités rares modifient la pondération implicite des variables. Une analyse factorielle de données mixtes (AFDM) constituerait une comparaison pertinente.

### Projection des observations

![Figure 12 — Premier plan factoriel et ellipses par classe.](figures/12_projection_acp.png)

*Figure 12 — Premier plan factoriel et ellipses par classe.*

Les observations AVC se situent globalement davantage du côté positif du premier axe, en cohérence avec la différence d’âge. Toutefois, les nuages se recouvrent largement : aucune frontière nette ne distingue visuellement les deux classes. Les ellipses normales à 95 % sont des résumés descriptifs de dispersion, et non des frontières de décision ni des intervalles de confiance sur les performances.

#### Portée de l’analyse

Le statut AVC est utilisé uniquement pour colorer les observations après construction des axes. La répartition visuelle n’est donc pas une mesure de performance prédictive. Les composantes de cette ACP ne sont pas utilisées dans les modèles supervisés et ne remplacent pas la validation. L’analyse descriptive repose sur l’ensemble de la base, ce qui signifie néanmoins que la partition test n’a pas constitué une cohorte prospectivement aveugle au niveau exploratoire.

## 5 / MÉTHODES

### Plan d’évaluation et prétraitement

Le protocole corrigé remplace les essais préliminaires (partition 99/1, identifiant conservé ou normalisation séparée du test, voire inclusion accidentelle de la cible dans KNN). Ces essais ne sont pas retenus comme résultats de référence. Une partition stratifiée 80/20 est constituée avec caret ; les cinq plis de validation sont communs aux modèles.

*Tableau 5 — Effectifs des partitions.*

| Partition | Non-AVC | AVC | Total | % AVC |
| --- | --- | --- | --- | --- |
| Apprentissage | 3 889 | 200 | 4 089 | 4,89 |
| Test | 972 | 49 | 1 021 | 4,80 |
| Total | 4 861 | 249 | 5 110 | 4,87 |

#### Pipeline sans fuite par prétraitement

- Séparer la cible et supprimer id. Ajuster l’imputation par moyenne des variables continues sur l’apprentissage du pli seulement (en pratique, IMC). Conserver le tabagisme manquant comme modalité « Non renseigné ».
- Encoder les catégories non numériques par indicatrices, en conservant les binaires cliniques sous forme 0/1 ; apprendre les niveaux sur l’apprentissage et retirer les colonnes constantes. Les modalités inédites sont codées à zéro dans leur bloc.
- Pour KNN et SVM, centrer-réduire seulement âge, glycémie et IMC à l’aide des paramètres d’apprentissage : z = (x − μtrain) / σtrain. Les variables binaires ne sont pas standardisées. Les arbres utilisent les colonnes non standardisées.
- Comparer deux stratégies : apprentissage naturel (4 089 observations à l’ajustement final) et sous-échantillonnage aléatoire de la classe majoritaire (200 non-AVC + 200 AVC à l’ajustement final). Ne modifier ni les plis de validation ni le test.
- Sélectionner les hyperparamètres sur l’AP moyenne des cinq plis. Déterminer le seuil OOF sur les prédictions hors pli de l’apprentissage, puis réentraîner et évaluer sur la partition test réservée.

Le sous-échantillonnage réduit fortement les données négatives disponibles et change les proportions de classes vues à l’entraînement. Les scores obtenus ne sont pas nécessairement des probabilités calibrées pour la distribution naturelle.

### Modèles et critères d’évaluation

*Tableau 6 — Familles et hyperparamètres.*

| Modèle | Principe et score de la classe AVC | Grille |
| --- | --- | --- |
| Dummy | Score constant : fréquence positive dans l’apprentissage | Aucune |
| KNN [5] | Vote des k voisins en distance euclidienne ; fraction des votes AVC | k : 5, 11, 21 |
| SVM [6] | Séparateur linéaire à marge souple ; estimation probabiliste e1071 | C : 0,01 ; 0,1 ; 1 |
| CART [7] | Partition récursive ; probabilité estimée dans la feuille | cp : 0,001 ; 0,01 ; 0,03 |
| RF [8] | 500 arbres, agrégation des votes ; mtry variables candidates par nœud | mtry : 2, 4, 8 |

KNN : s(x) = (1/k) Σᵢ∈Nₖ(x) 1(yᵢ = 1), sous réserve de la gestion des ex æquo par le logiciel. SVM : minimisation de ½‖w‖² + CΣξᵢ, avec contraintes de marge. CART pénalise la complexité des partitions ; RF agrège les votes de 500 arbres. Chaque famille est évaluée pour les deux stratégies, sauf Dummy : 25 configurations, soit 125 évaluations de plis.

#### Mesures

VP, VN, FP, FN désignent respectivement vrais positifs, vrais négatifs, faux positifs et faux négatifs. Pour un score s, la règle de décision est AVC si s ≥ t.

| Indicateur | Définition |
| --- | --- |
| Exactitude | (VP + VN) / (VP + VN + FP + FN) |
| Sensibilité (rappel) | VP / (VP + FN) |
| Spécificité | VN / (VN + FP) |
| Précision (VPP) | VP / (VP + FP) ; indéfinie sans positif prédit |
| F1 | 2VP / (2VP + FP + FN) |
| BA | (Sensibilité + spécificité) / 2 |
| AP | Σⱼ (Rⱼ − Rⱼ₋₁) Pⱼ, scores ex æquo groupés |
| AUC ROC | P(s₊ &gt; s₋) + ½ P(s₊ = s₋) |

Le seuil fixe vaut 0,5. Le seuil OOF maximise la BA sur les prédictions hors pli regroupées de l’apprentissage ; en cas d’égalité, le seuil le plus proche de 0,5 puis le plus élevé est retenu. AP est une intégration par paliers, distincte de l’aire trapézoïdale sous la courbe PR. Les IC exacts de Clopper–Pearson quantifient l’incertitude binomiale sur sensibilité et spécificité.

## 6 / RÉSULTATS

### Sélection par validation croisée

![Figure 13 — AP moyenne et écart-type sur cinq plis.](figures/13_validation_croisee.png)

*Figure 13 — AP moyenne et écart-type sur cinq plis.*

Les performances varient selon le modèle, le paramètre et la stratégie. Un cp plus élevé rend CART naturel presque constant (AP ≈ 0,049). KNN gagne en AP lorsque k augmente ; RF naturel est meilleur à mtry = 2 ; le SVM sous-échantillonné affiche des AP voisines de 0,20 quel que soit C. Les barres sont les écarts-types descriptifs des plis, non des IC.

*Tableau 7 — Configurations retenues selon l’AP de validation.*

| Modèle | Stratégie | Param. | AP moy. ± É.T. | AUC moy. | Seuil OOF |
| --- | --- | --- | --- | --- | --- |
| CART | Nat. | 0,001 | 0,144 ± 0,039 | 0,754 | 0,0227 |
| CART | Sous-échant. | 0,001 | 0,137 ± 0,017 | 0,792 | 0,3636 |
| Dummy | Nat. | — | 0,049 ± 0,000 | 0,500 | 0,5000 |
| KNN | Nat. | 21 | 0,122 ± 0,007 | 0,727 | 0,0909 |
| KNN | Sous-échant. | 21 | 0,152 ± 0,009 | 0,804 | 0,5238 |
| RF | Nat. | 2 | 0,187 ± 0,049 | 0,773 | 0,0080 |
| RF | Sous-échant. | 8 | 0,170 ± 0,028 | 0,814 | 0,5640 |
| SVM | Nat. | 1 | 0,167 ± 0,077 | 0,766 | 0,0466 |
| SVM | Sous-échant. | 0,1 | 0,203 ± 0,033 | 0,832 | 0,5177 |

La meilleure AP moyenne parmi toutes les configurations est celle du SVM sous-échantillonné (C = 0,1 ; 0,203 ± 0,033). Ce classement est retenu avant l’évaluation test. La dispersion entre plis et la sélection sur les mêmes plis limitent les comparaisons inférentielles.

### Seuil fixe : le paradoxe de l’exactitude

![Figure 14 — Matrices de confusion au seuil fixe de 0,5.](figures/14_confusions_Fixe.png)

*Figure 14 — Matrices de confusion au seuil fixe de 0,5.*

Chaque matrice affiche les effectifs et pourcentages conditionnels à la classe réelle. Les classificateurs naturels Dummy, KNN, RF et SVM prédisent uniquement « Non » : aucun des 49 AVC n’est détecté. CART naturel identifie 4 AVC et produit 16 faux positifs. Le sous-échantillonnage améliore fortement la détection : RF retrouve 45 AVC, KNN 44, SVM 41 et CART 38, mais avec 253 à 329 faux positifs.

*Tableau 8 — Résultats test au seuil fixe.*

| Modèle | Stratégie | VP | FP | FN | VN | Exact. % | Rappel % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CART | Nat. | 4 | 16 | 45 | 956 | 94,0 | 8,2 |
| CART | Sous-échant. | 38 | 273 | 11 | 699 | 72,2 | 77,6 |
| Dummy | Nat. | 0 | 0 | 49 | 972 | 95,2 | 0,0 |
| KNN | Nat. | 0 | 0 | 49 | 972 | 95,2 | 0,0 |
| KNN | Sous-échant. | 44 | 329 | 5 | 643 | 67,3 | 89,8 |
| RF | Nat. | 0 | 0 | 49 | 972 | 95,2 | 0,0 |
| RF | Sous-échant. | 45 | 278 | 4 | 694 | 72,4 | 91,8 |
| SVM | Nat. | 0 | 0 | 49 | 972 | 95,2 | 0,0 |
| SVM | Sous-échant. | 41 | 253 | 8 | 719 | 74,4 | 83,7 |

La référence obtient 972 / 1 021 = 95,20 % d’exactitude avec une BA de 50 %. L’exactitude seule aurait conduit à privilégier des modèles ne reconnaissant aucun événement positif.

### Comparaison des métriques au seuil fixe

![Figure 15 — Exactitude, BA, F1, précision, rappel et spécificité.](figures/15_comparaison_metriques.png)

*Figure 15 — Exactitude, BA, F1, précision, rappel et spécificité.*

Les modèles naturels ont une exactitude proche de 95 %, une spécificité presque parfaite, mais un rappel nul ou très faible. À l’inverse, les modèles sous-échantillonnés présentent une exactitude moindre, mais une BA de 74,7 à 81,6 %. La meilleure BA observée au seuil fixe est celle de RF sous-échantillonné (81,62 %). Sa sensibilité atteint 91,84 %, sa spécificité 71,40 % et sa précision 13,93 %.

La précision est indéfinie quand aucune observation n’est prédite positive ; elle reste donc NA plutôt que d’être arbitrairement remplacée par zéro. F1 vaut néanmoins zéro lorsque les VP sont nuls et que les FN sont positifs. La baisse d’exactitude après rééquilibrage est la conséquence du nombre accru de faux positifs, et non nécessairement d’une détérioration du classement.

#### Lecture opérationnelle

Une précision d’environ 14 % signifie qu’environ sept prédictions positives sur 50 correspondent à un AVC réel dans cette partition ; les autres seraient des alertes erronées. Cette proportion dépend de la distribution de la cible et du seuil.

### Seuil ajusté sur les prédictions hors pli

![Figure 16 — Matrices de confusion au seuil OOF.](figures/14_confusions_OOF.png)

*Figure 16 — Matrices de confusion au seuil OOF.*

Sans rééquilibrage, le seuil issu de l’apprentissage permet à CART de détecter 42 AVC, RF 43, SVM 38 et KNN 33. Pour les modèles sous-échantillonnés, KNN retrouve 44 cas et RF 40, contre 45 au seuil fixe. Le nombre de faux positifs reste élevé, compris entre 189 et 329 selon les huit configurations.

*Tableau 9 — Effectifs test et BA au seuil OOF.*

| Modèle | Stratégie | Seuil | VP | FP | FN | VN | BA % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CART | Nat. | 0,0227 | 42 | 263 | 7 | 709 | 79,3 |
| CART | Sous-échant. | 0,3636 | 41 | 281 | 8 | 691 | 77,4 |
| KNN | Nat. | 0,0909 | 33 | 224 | 16 | 748 | 72,2 |
| KNN | Sous-échant. | 0,5238 | 44 | 329 | 5 | 643 | 78,0 |
| RF | Nat. | 0,0080 | 43 | 259 | 6 | 713 | 80,6 |
| RF | Sous-échant. | 0,5640 | 40 | 234 | 9 | 738 | 78,8 |
| SVM | Nat. | 0,0466 | 38 | 189 | 11 | 783 | 79,1 |
| SVM | Sous-échant. | 0,5177 | 41 | 242 | 8 | 730 | 79,4 |

Le SVM sous-échantillonné, retenu par AP de validation, détecte 41 AVC et en manque 8 ; il produit 242 faux positifs, soit 283 prédictions positives. La précision est donc 41 / 283 = 14,49 %. Ces résultats ne justifient pas un seuil clinique.

### Effet du seuil de décision

![Figure 17 — Comparaison des règles fixe et OOF.](figures/16_comparaison_seuils.png)

*Figure 17 — Comparaison des règles fixe et OOF.*

L’ajustement de seuil augmente nettement le rappel et la BA des modèles naturels. RF naturel passe de 0 à 87,76 % de rappel ; SVM naturel, de 0 à 77,55 %. Le meilleur F1 test observé au seuil OOF est celui du SVM naturel (0,275). Pour les modèles sous-échantillonnés, les effets sont plus modestes et non uniformes : RF gagne en précision mais perd en rappel.

Le seuil OOF ne modifie pas les scores individuels ni les mesures de classement (AUC et AP). Il change les erreurs de décision. En particulier, SVM naturel au seuil 0,0466 produit 38 VP et 189 FP ; RF naturel au seuil 0,008 produit 43 VP et 259 FP. Il faut distinguer ces compromis de la comparaison des algorithmes eux-mêmes.

La BA donne le même poids au rappel et à la spécificité, ce qui constitue un choix expérimental, pas une fonction de coût clinique. D’autres objectifs (sensibilité minimale, valeur prédictive positive minimale, bénéfice net) doivent être prédéfinis avant une validation future.

### Capacité de discrimination : courbes ROC

![Figure 18 — Courbes ROC sur la partition test.](figures/17_ROC.png)

*Figure 18 — Courbes ROC sur la partition test.*

Toutes les familles apprises présentent une capacité de classement supérieure à celle de la référence constante (AUC = 0,5). Le SVM sous-échantillonné présente l’AUC observée la plus élevée (0,862), devant SVM naturel (0,852) et RF sous-échantillonné (0,851). Les AUC augmentent dans les quatre familles après sous-échantillonnage sur cette partition particulière.

*Tableau 10 — Discrimination indépendante du seuil.*

| Modèle | AUC nat. | AUC sous-échant. | AP nat. | AP sous-échant. |
| --- | --- | --- | --- | --- |
| Dummy | 0,500 | — | 0,048 | — |
| CART | 0,825 | 0,839 | 0,174 | 0,163 |
| KNN | 0,786 | 0,832 | 0,136 | 0,150 |
| RF | 0,841 | 0,851 | 0,213 | 0,195 |
| SVM | 0,852 | 0,862 | 0,243 | 0,203 |

Une AUC de 0,862 signifie une probabilité de classement correct de 86,2 % pour une paire positive/négative tirée selon le test, ex æquo comptant pour moitié. Elle n’implique ni 86,2 % de détection ni une précision de 86,2 %.

### Capacité de discrimination : précision-rappel

![Figure 19 — Courbes précision-rappel sur la partition test.](figures/18_PR.png)

*Figure 19 — Courbes précision-rappel sur la partition test.*

La ligne de référence correspond à 49 / 1 021 = 4,80 % de positifs. Toutes les familles apprises obtiennent une AP au-dessus de ce niveau. Le SVM naturel (0,243) et RF naturel (0,213) présentent les AP test observées les plus élevées ; le SVM sous-échantillonné atteint 0,203. Les fortes précisions à très faible rappel s’appuient sur peu de cas et sont instables.

L’AP de SVM sous-échantillonné représente 4,23 fois la référence (0,203 / 0,048) et celle de SVM naturel 5,07 fois. Ces gains de classement ne doivent pas être assimilés à des gains de valeur prédictive à seuil fixe.

Le sous-échantillonnage améliore l’AUC ROC des quatre familles mais n’améliore l’AP que pour KNN (0,136 → 0,150). Il réduit l’AP test de CART, RF et SVM. Les deux critères ne mesurent donc pas la même propriété ; l’AUC ROC peut progresser alors que la concentration des vrais positifs dans les scores élevés se dégrade.

La meilleure AP test du SVM naturel est un constat descriptif a posteriori. Le modèle sélectionné selon l’AP moyenne de validation reste le SVM sous-échantillonné. Une nouvelle validation serait indispensable pour confirmer un changement de stratégie.

### Incertitude et comparaison des compromis

*Tableau 11 — Comparaison détaillée au seuil OOF.*

| Modèle | Stratégie | Rappel % [IC 95 %] | Spéc. % | Préc. % | F1 | BA % |
| --- | --- | --- | --- | --- | --- | --- |
| CART | Nat. | 85,7 [72,8–94,1] | 72,9 | 13,8 | 0,237 | 79,3 |
| CART | Sous-échant. | 83,7 [70,3–92,7] | 71,1 | 12,7 | 0,221 | 77,4 |
| KNN | Nat. | 67,3 [52,5–80,1] | 77,0 | 12,8 | 0,216 | 72,2 |
| KNN | Sous-échant. | 89,8 [77,8–96,6] | 66,2 | 11,8 | 0,209 | 78,0 |
| RF | Nat. | 87,8 [75,2–95,4] | 73,4 | 14,2 | 0,245 | 80,6 |
| RF | Sous-échant. | 81,6 [68,0–91,2] | 75,9 | 14,6 | 0,248 | 78,8 |
| SVM | Nat. | 77,6 [63,4–88,2] | 80,6 | 16,7 | 0,275 | 79,1 |
| SVM | Sous-échant. | 83,7 [70,3–92,7] | 75,1 | 14,5 | 0,247 | 79,4 |

Les intervalles de confiance sont des IC binomiaux exacts à 95 %. Ils sont larges : 83,7 % [70,3–92,7] pour le rappel du SVM sous-échantillonné, et 87,8 % [75,2–95,4] pour celui de RF naturel. Au seuil fixe, RF sous-échantillonné atteint 91,8 % [80,4–97,7]. Un seul cas représente environ 2,04 points de rappel sur le test. Les IC ne tiennent pas compte de la variabilité de la sélection, de l’apprentissage ou du choix de partition.

#### Trois lectures complémentaires

*Tableau 12 — La hiérarchie dépend du critère.*

| Critère | Résultat observé | Interprétation |
| --- | --- | --- |
| AP de validation | SVM sous-échant. : 0,203 | Critère de choix préspécifié |
| BA test, seuil fixe | RF sous-échant. : 0,816 | Meilleur compromis de BA observé à 0,5 |
| AP test | SVM naturel : 0,243 | Meilleure valeur observée, non sélection a posteriori |

Les prédictions concernent les mêmes individus : une comparaison inférentielle devrait tenir compte de cette dépendance, par exemple via un bootstrap apparié des différences de métriques. Aucune supériorité statistique n’est établie ici.

## 7 / INTERPRÉTABILITÉ

### Forêt aléatoire : apprentissage naturel

![Figure 20 — Importance par permutation — RF naturel.](figures/23_importance_RF_Naturel.png)

*Figure 20 — Importance par permutation — RF naturel.*

L’âge possède l’importance la plus élevée (diminution moyenne d’exactitude ≈ 0,00326). Les indicatrices maritales, l’IMC et l’hypertension suivent, avec des importances nettement plus faibles. La glycémie affiche une importance légèrement négative dans cette configuration. Une importance négative signifie que la permutation a, en moyenne, amélioré l’exactitude OOB dans cet ajustement ; ce n’est ni un effet protecteur ni une conclusion d’absence d’information.

L’importance est calculée via la diminution d’exactitude après permutation des variables dans les observations hors sac (OOB), sans normalisation par l’erreur-type. La forêt d’interprétation est réentraînée avec sa configuration retenue et importance = TRUE. Elle décrit ce modèle ajusté et non la causalité.

Dans la distribution naturelle, l’exactitude OOB est dominée par les non-AVC. Les diminutions sont donc faibles malgré un classement supérieur au hasard ; une importance basée sur une mesure sensible à la classe rare serait intéressante à comparer.

### Forêt aléatoire : sous-échantillonnage

![Figure 21 — Importance par permutation — RF sous-échantillonné.](figures/23_importance_RF_Sous-echantillonnage.png)

*Figure 21 — Importance par permutation — RF sous-échantillonné.*

L’âge reste prédominant (≈ 0,12940), devant l’IMC (0,02120), la glycémie (0,01204), l’activité indépendante (0,00818) et les indicatrices maritales. L’hypertension suit (0,00676). La concordance de la première place de l’âge, malgré deux schémas différents, renforce le constat descriptif de son rôle dans le classement.

Les tailles des importances ne peuvent pas être comparées directement entre les deux figures : les distributions d’apprentissage, la taille d’échantillon et mtry diffèrent (2 contre 8). Les indicatrices redondantes peuvent se partager l’information et les permutations indépendantes créer des combinaisons peu plausibles. Une importance groupée par variable originale serait préférable pour quantifier les contributions relatives.

Les importances n’identifient ni le sens d’un effet ni une relation causale. Elles ne fournissent pas, à elles seules, une explication individuelle fiable.

## 8 / DISCUSSION

### Discussion des résultats

#### Le déséquilibre comme problème méthodologique

Le résultat le plus robuste du projet réside dans l’écart entre l’exactitude globale et la capacité effective à reconnaître les cas AVC. Dans le test, les modèles naturels KNN, RF et SVM produisent la même classification que Dummy au seuil 0,5, bien que leurs AUC ROC et AP soient supérieures. Les scores sont donc informatifs sans produire, au seuil conventionnel, une décision positive. Le choix du seuil apparaît aussi déterminant que le choix du modèle, ce qui rejoint les recommandations de lecture des métriques en présence de classes rares [1].

#### Rééquilibrage ou ajustement du seuil ?

Le sous-échantillonnage change la distribution de l’apprentissage et réduit le nombre d’observations de 4 089 à 400. Il améliore le rappel au seuil 0,5 dans toutes les familles. En revanche, la comparaison indépendante du seuil révèle un résultat plus nuancé : l’AP diminue pour trois familles sur quatre. Les résultats montrent que l’ajustement du seuil sur des scores naturels peut préserver l’ensemble de l’information négative et produire un compromis comparable, voire meilleur sur certaines métriques observées. Ce résultat n’est pas une preuve de généralisation à d’autres données.

#### Convergence entre exploration et modèles

L’âge constitue le signal descriptif le plus net : contraste de médianes de 28 ans, effet de rang de 0,669, contribution élevée à l’ACP et première importance RF dans les deux stratégies. La glycémie et l’IMC distinguent plus modestement les groupes. Les associations nominales avec l’hypertension et les pathologies cardiaques sont plus visibles que celles avec le genre ou la résidence. Toutefois, la coexistence de variables liées à l’âge (mariage, emploi, comorbidités) rend nécessaire une modélisation ajustée pour étudier leurs associations indépendantes.

#### Implications pour l’évaluation

La sensibilité élevée au seuil OOF du SVM sélectionné s’obtient au prix de 242 faux positifs pour 41 cas détectés. Ce compromis peut être discuté méthodologiquement, sans présumer de son acceptabilité médicale. Il faudrait déterminer les conséquences des erreurs, la calibration des scores et le bénéfice net dans un véritable contexte d’utilisation. La transparence du protocole et la prudence d’interprétation rejoignent les principes TRIPOD+AI [9].

### Limites et perspectives de recherche

*Tableau 13 — Limites et prolongements.*

| Limite | Conséquence | Perspective |
| --- | --- | --- |
| Provenance et temporalité inconnues | Biais de sélection, causalité inverse, horizon non défini | Documenter cohortes, dates, critères et licence ; définir le moment de prédiction. |
| 49 positifs en test | Estimations sensibles à quelques observations | Validation externe ; bootstrap apparié et IC des écarts d’AP/AUC. |
| IMC et tabagisme incomplets | Imputation simple potentiellement biaisée | Analyse de sensibilité : médiane, imputation multiple dans les plis, indicateur d’absence. |
| Sous-échantillonnage 1:1 | Perte d’information majoritaire, changement des probabilités a priori | Comparer plusieurs ratios, pondération de classes et autres méthodes en validation interne. |
| Scores non calibrés | Incertitude sur leur interprétation probabiliste | Courbes de calibration, Brier, pente/intercept, recalibration sur données distinctes [10]. |
| ACP sur indicatrices | Pondération des catégories et redondance | Comparer une AFDM, ou ACP limitée aux variables quantitatives. |
| Diversité des modèles limitée | Absence de référence paramétrique interprétable | Ajouter régression logistique pénalisée, splines pour âge et glycémie. |
| Évaluation interne seulement | Transportabilité non établie | Validation temporelle et géographique ; performances par sous-groupes. |

Le protocole ne constitue pas une validation clinique, ne mesure pas de risque futur et ne démontre pas d’utilité décisionnelle. Aucun modèle ne doit être appliqué en pratique à partir de ces résultats seuls. Le statut et le moment des mesures doivent être vérifiés avant tout développement pronostique.

Une démarche structurée consisterait à définir un estimand clinique, contrôler les biais de collecte, comparer les modèles avec validation croisée imbriquée et planifier une validation externe avant d’évaluer la calibration et l’utilité.

## 9 / CONCLUSION

### Conclusion et reproductibilité

Cette étude met en évidence les insuffisances d’une évaluation fondée sur l’exactitude globale lorsque la classe d’intérêt représente moins de 5 % des observations. Elle montre également que les modèles peuvent discriminer les classes sans détecter les positifs à un seuil arbitraire. Le SVM sous-échantillonné, sélectionné sur la validation croisée, obtient une AUC de 0,862 et une AP de 0,203 sur le test. Au seuil OOF, sa sensibilité est de 83,7 % pour une précision de 14,5 %. Le rééquilibrage ne garantit pas une amélioration de l’AP et la modification du seuil mérite d’être étudiée indépendamment.

La convergence des analyses descriptives, factorielles et de permutation autour de l’âge constitue un résultat interprétable, mais non causal. Le principal apport est méthodologique : comparer des procédures reproductibles, rendre explicite le coût des faux positifs et éviter une lecture trompeuse de l’exactitude. Une validation externe et une meilleure documentation clinique sont des prérequis majeurs.

#### Reproductibilité

*Tableau 14 — Traçabilité issue des fichiers du projet.*

| Élément | Information |
| --- | --- |
| Environnement exporté | R 4.6.2 (2026-10-29), Ubuntu 24.04.5 LTS, x86_64 |
| Graines principales | 123 (partition), 124 (plis) ; graines déterministes pour entraînements et sous-échantillonnage |
| Empreinte MD5 du CSV | 3f25a4c2f2963d969e1a156c08968577 |
| Bibliothèques | caret 7.1-0 ; rpart 4.1.27 ; randomForest 4.7-1.2 ; e1071 1.7-17 ; class 7.3-24 ; FactoMineR 2.18 ; factoextra 2.2.0 ; ggplot2 4.0.4 |
| Exports | Tableaux CSV, figures PNG/PDF, sessionInfo.txt et notebook R transmis. |

Les valeurs rapportées proviennent des exports R transmis ; elles n’ont pas été obtenues par un réentraînement indépendant pour le présent document. Le notebook, le fichier source et les sorties doivent être conservés pour une réplication complète. La provenance et les autorisations relatives au jeu de données restent à établir.

## BIBLIOGRAPHIE

### Références scientifiques

[1] Saito T, Rehmsmeier M. The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets. PLoS ONE. 2015;10(3):e0118432. <https://doi.org/10.1371/journal.pone.0118432>

[2] Benjamini Y, Hochberg Y. Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing. Journal of the Royal Statistical Society: Series B. 1995;57(1):289–300. <https://doi.org/10.1111/j.2517-6161.1995.tb02031.x>

[3] Jolliffe IT, Cadima J. Principal component analysis: a review and recent developments. Philosophical Transactions of the Royal Society A. 2016;374:20150202. <https://doi.org/10.1098/rsta.2015.0202>

[4] Lê S, Josse J, Husson F. FactoMineR: An R Package for Multivariate Analysis. Journal of Statistical Software. 2008;25(1):1–18. <https://doi.org/10.18637/jss.v025.i01>

[5] Cover TM, Hart PE. Nearest neighbor pattern classification. IEEE Transactions on Information Theory. 1967;13(1):21–27. <https://doi.org/10.1109/TIT.1967.1053964>

[6] Cortes C, Vapnik V. Support-vector networks. Machine Learning. 1995;20:273–297. <https://doi.org/10.1007/BF00994018>

[7] Breiman L, Friedman JH, Olshen RA, Stone CJ. Classification and Regression Trees. Wadsworth; 1984.

[8] Breiman L. Random Forests. Machine Learning. 2001;45:5–32. <https://doi.org/10.1023/A:1010933404324>

[9] Collins GS, Moons KGM, Dhiman P, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ. 2024;385:e078378. <https://doi.org/10.1136/bmj-2023-078378>

[10] Van Calster B, McLernon DJ, van Smeden M, Wynants L, Steyerberg EW. Calibration: the Achilles heel of predictive analytics. BMC Medicine. 2019;17:230. <https://doi.org/10.1186/s12916-019-1466-7>

#### Sources des résultats

Fichier CSV fourni dans le cadre du projet ; notebook R AVC_Projet_Scientifique_R.ipynb ; exports d’analyse et de modélisation numérotés 01 à 23 ; sessionInfo.txt et reproductibilite.csv. Aucune origine clinique non attestée n’a été attribuée au fichier.

## ANNEXE A

### Effectifs des modalités qualitatives

*Tableau A1 — Dénominateurs et effectifs des variables qualitatives.*

| Variable | Modalité | Total | AVC | % du total | % AVC dans modalité |
| --- | --- | --- | --- | --- | --- |
| Genre | Femmes | 2994 | 141 | 58,59 | 4,71 |
| Genre | Hommes | 2115 | 108 | 41,39 | 5,11 |
| Genre | Autre | 1 | 0 | 0,02 | 0,00 |
| Mariage | Non | 1757 | 29 | 34,38 | 1,65 |
| Mariage | Oui | 3353 | 220 | 65,62 | 6,56 |
| Travail | Enfants | 687 | 2 | 13,44 | 0,29 |
| Travail | Public | 657 | 33 | 12,86 | 5,02 |
| Travail | Jamais travaillé | 22 | 0 | 0,43 | 0,00 |
| Travail | Privé | 2925 | 149 | 57,24 | 5,09 |
| Travail | Indépendant | 819 | 65 | 16,03 | 7,94 |
| Résidence | Rurale | 2514 | 114 | 49,20 | 4,53 |
| Résidence | Urbaine | 2596 | 135 | 50,80 | 5,20 |
| Tabagisme | Ancien fumeur | 885 | 70 | 17,32 | 7,91 |
| Tabagisme | Jamais fumé | 1892 | 90 | 37,03 | 4,76 |
| Tabagisme | Non renseigné | 1544 | 47 | 30,22 | 3,04 |
| Tabagisme | Fumeur actuel | 789 | 42 | 15,44 | 5,32 |
| Hypertension | Non | 4612 | 183 | 90,25 | 3,97 |
| Hypertension | Oui | 498 | 66 | 9,75 | 13,25 |
| Pathologie cardiaque | Non | 4834 | 202 | 94,60 | 4,18 |
| Pathologie cardiaque | Oui | 276 | 47 | 5,40 | 17,03 |

La dernière colonne correspond à la proportion d’AVC au sein de chaque modalité et non à la contribution de cette modalité à l’ensemble des AVC. Les proportions marginales utilisent les 5 110 observations, y compris les réponses de tabagisme non renseignées.

### Statistiques et métriques complémentaires

*Tableau A2 — Statistiques quantitatives par statut AVC.*

| Variable | Statut | n | Moy. ± É.T. | Médiane [Q1–Q3] |
| --- | --- | --- | --- | --- |
| Âge | Non | 4861 | 41,97 ± 22,29 | 43,00 [24,00–59,00] |
| Glycémie | Non | 4861 | 104,80 ± 43,85 | 91,47 [77,12–112,83] |
| IMC | Non | 4700 | 28,82 ± 7,91 | 28,00 [23,40–33,10] |
| Âge | AVC | 249 | 67,73 ± 12,73 | 71,00 [59,00–78,00] |
| Glycémie | AVC | 249 | 132,54 ± 61,92 | 105,22 [79,79–196,71] |
| IMC | AVC | 209 | 30,47 ± 6,33 | 29,70 [26,40–33,70] |

*Tableau A3 — Métriques supplémentaires au seuil fixe.*

| Modèle | Stratégie | Préc. % | Spéc. % | F1 | BA % | MCC |
| --- | --- | --- | --- | --- | --- | --- |
| CART | Nat. | 20,0 | 98,4 | 0,116 | 53,3 | 0,101 |
| CART | Sous-échant. | 12,2 | 71,9 | 0,211 | 74,7 | 0,230 |
| Dummy | Nat. | — | 100,0 | 0,000 | 50,0 | — |
| KNN | Nat. | — | 100,0 | 0,000 | 50,0 | — |
| KNN | Sous-échant. | 11,8 | 66,2 | 0,209 | 78,0 | 0,248 |
| RF | Nat. | — | 100,0 | 0,000 | 50,0 | — |
| RF | Sous-échant. | 13,9 | 71,4 | 0,242 | 81,6 | 0,291 |
| SVM | Nat. | — | 100,0 | 0,000 | 50,0 | — |
| SVM | Sous-échant. | 13,9 | 74,0 | 0,239 | 78,8 | 0,272 |

Le coefficient de corrélation de Matthews (MCC) est calculé par (VP × VN − FP × FN) / √[(VP + FP)(VP + FN)(VN + FP)(VN + FN)]. Il est indéfini lorsque le dénominateur est nul ; les cellules correspondantes sont signalées par « — ».

Sources : fichiers 06_contingences_par_modalite.csv, 08_statistiques_conditionnelles.csv et 17_performances_test.csv.

---

## Exécuter le projet (complément GitHub)

Le [notebook R pour Google Colab](analyse_avc_colab.ipynb) et le [script R](analyse_avc.R) permettent de reproduire la démarche avec une copie autorisée du fichier CSV original, nommé `healthcare-dataset-stroke-data.csv`. Le jeu de données et les scores individuels ne sont pas redistribués dans ce dépôt. Les versions de R et des bibliothèques et l’empreinte du fichier sont documentées dans [sessionInfo.txt](resultats/sessionInfo.txt) et [reproductibilite.csv](resultats/reproductibilite.csv).
