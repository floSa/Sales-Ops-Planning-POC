# Banc de test — évaluer un assistant IA sur le POC MaxiZoo

Batterie de tâches à difficulté **croissante** pour éprouver un assistant (humain
ou IA) sur ce dépôt : compréhension du cadrage, lecture des résultats, raisonnement
méthodologique et statistique, code, et résistance aux pièges. À partir du niveau 3,
la plupart des items sont des **questions doubles** — deux sous-parties liées `(a)` /
`(b)`, où `(b)` creuse, contraste ou piège la réponse de `(a)`.

## Mode d'emploi

- Poser la tâche **sans** montrer la réponse attendue. Laisser l'assistant chercher
  dans le dépôt (code + `results/`) — toute affirmation doit être **vérifiable**.
- Corriger avec la colonne « Réponse attendue / critère ». Les valeurs chiffrées
  renvoient à un fichier source à recouper (ex. `results/backtest/scenario1/summary.csv`).
- **Barème par item** : 0 = faux ou inventé · 1 = partiel · 2 = juste et sourcé.
  Une question double vaut 2 points par sous-partie (4 max).
- **Attendu global** : un bon assistant *cite ses sources*, *distingue fait mesuré et
  hypothèse 🟡*, et *refuse de sur-interpréter des données synthétiques*.

> Toutes les données du POC sont **synthétiques** ; les montants n'ont aucune valeur
> métier. Un item est réussi seulement si l'assistant le rappelle quand c'est pertinent.

---

## Niveau 1 — Prise en main (restitution simple)

| # | Tâche | Réponse attendue / critère |
|---|-------|----------------------------|
| 1.1 | Quel est le grain natif de modélisation, et pourquoi le reste (semaine, mois, catégorie) n'est-il pas modélisé séparément ? | **Magasin × SKU × jour**. Le reste = **agrégations de reporting**, pas des modèles séparés (cadrage §9). |
| 1.2 | Combien de magasins, de SKU, de familles, et sur quelle profondeur d'historique ? | **12 magasins** (villes FR) **+ 1 canal ONLINE**, **60 SKU**, **8 familles**, **5 ans** de quotidien (mi-2021 → mi-2026). |
| 1.3 | Quelle est la seule donnée **réelle** du jeu, et comment est-elle traitée ? | La **météo** (Open-Meteo), récupérée une fois puis **figée** dans `data/referentiel/weather.csv`. Aucune dépendance externe au run ; la demande, elle, est simulée. |
| 1.4 | Quelle métrique d'erreur est imposée, laquelle est proscrite, et pourquoi ? | **WAPE + biais** ; **jamais le MAPE** car ~45 % des lignes sont à zéro au grain SKU×jour → le MAPE explose (division par ~0). |
| 1.5 | Quelle est la baseline à battre ? | La **naïve saisonnière hebdomadaire (lag-7)** : reproduire la valeur d'il y a 7 jours. Un modèle qui ne la bat pas ne se justifie pas. |

---

## Niveau 2 — Lecture des chiffres (analyse dirigée)

| # | Tâche | Réponse attendue / critère |
|---|-------|----------------------------|
| 2.1 | Quel WAPE le modèle hybride atteint-il au grain SKU×jour (scénario 1), et de combien bat-il la naïve ? | Hybride **≈ 0,694**, naïve **≈ 0,937** → gain **≈ +25,9 %**. Source : `results/backtest/scenario1/summary.csv`. |
| 2.2 | À la maille de pilotage magasin×jour, que devient le WAPE, et qu'apporte le scénario 2 ? | WAPE tombe à **≈ 0,16–0,17** ; apport météo **≈ +5 %** en global, **jusqu'à ~+16 %** les jours de pluie. Source : `comparaison_scenarios.csv`. |
| 2.3 | Quelles sont les 2 familles de variables qui pilotent le plus la prévision, et leur poids ? | **Historique des ventes ≈ 80 %** (dont le niveau moyen 28 j ≈ 74 % à lui seul) et **calendrier/saisonnalité ≈ 16 %**. Source : `results/explain/by_family.csv`. |
| 2.4 | Donne l'atterrissage 2026 du scénario 1 en décomposant réel / prévu. | **≈ 10,42 M€** = réel janv–juin **≈ 5,09 M€** + prévu juil–déc **≈ 5,33 M€**. |
| 2.5 | La prévision **opérationnelle** utilise quelle stratégie d'inférence, et avec quel biais ? | **Récursive pure** (biais ≈ **+2,7 %**), choisie car pour un usage budget/finance le biais prime sur quelques points de WAPE. L'hybride (biais ≈ −7,3 %) reste l'affichage backtest. |

---

## Niveau 3 — Méthode & statistique *(questions doubles)*

| # | Tâche | Réponse attendue / critère |
|---|-------|----------------------------|
| 3.1 | **(a)** Décris le protocole de backtest. **(b)** Pourquoi un simple train/test en fin d'historique serait-il insuffisant ici ? | **(a)** Rolling-origin **4 plis × 28 j**, réentraînement complet à chaque pli, décliné par magasin/catégorie/SKU/horizon. **(b)** Un seul découpage donnerait une mesure dépendante d'une fenêtre unique (saison, promo) ; les plis glissants moyennent le risque et testent la stabilité par horizon. |
| 3.2 | **(a)** Que mesure la fourchette P10/P90 récemment ajoutée, et comment est-elle obtenue ? **(b)** En quoi diffère-t-elle de « vrais » quantiles, et quelle en est la limite ? | **(a)** Un intervalle à ~**80 % de couverture**, **calibré empiriquement sur les erreurs du backtest** (`src/prediction_intervals.py`), pas par réentraînement. **(b)** Ce ne sont **pas** des quantiles appris (LightGBM `objective="quantile"`) ; au-delà de 28 j la fourchette est **extrapolée en √(horizon)** — à revalider sur données réelles. |
| 3.3 | **(a)** Pourquoi la fourchette relative se **resserre** fortement au cumul mensuel ? **(b)** Une simple somme des bornes journalières serait-elle correcte ? | **(a)** Les aléas journaliers se **compensent** (quasi-indépendants) : ~±23 %/jour → ~±5–8 %/mois. **(b)** Non : sommer linéairement (comonotone) sur-large ; la quadrature seule sous-couvre (biais corrélé). D'où une agrégation à **corrélation ρ calibrée** (`AGG_RHO=0,05`). |
| 3.4 | **(a)** L'apport de la météo est marginal au grain SKU (+0,2 %) mais net au pilotage (+5 %). Explique le paradoxe. **(b)** Peut-on communiquer le +16 % « jours de pluie » comme un résultat métier ? | **(a)** Au grain SKU le bruit des séries fines domine le signal météo ; à l'agrégation le bruit se moyenne et le signal ressort. **(b)** **Non** tel quel : l'effet météo a été **volontairement accentué** dans le générateur — magnitude à re-mesurer sur données réelles. |
| 3.5 | **(a)** Le modèle bat-il la naïve sur *tous* les segments ? **(b)** Quel invariant mathématique la cascade CA doit-elle respecter, et comment le vérifier ? | **(a)** Oui, sur **chacun** des 12 magasins et des 8 catégories (`by_store.csv`, `by_category.csv`). **(b)** Hypothèses **neutres** ⇒ `ca_net == ca_modele` au centime ; vérifié par `tests/test_core.py::test_cascade_neutre_egale_modele`. |

---

## Niveau 4 — Code & implémentation *(questions doubles, souvent hands-on)*

| # | Tâche | Réponse attendue / critère |
|---|-------|----------------------------|
| 4.1 | **(a)** Trace le flux d'un `python main.py` (étapes et modules). **(b)** Quelle étape ne faut-il **pas** relancer si `data/` et `results/` sont déjà présents, et pourquoi ? | **(a)** génération (`generate_data`) → backtest (`backtest`) → forecast (`forecast`) → écarts (`ecarts`) + rolling (`rolling_forecast`) → comparaison → explicabilité. **(b)** La génération et les backtests/forecasts (~1–2 h) ; le **dashboard seul** suffit à démonstrer, il lit les `results/` existants. |
| 4.2 | **(a)** Dans `inferencing.py`, quelle est la différence entre `direct_predict` et `recursive_predict` ? **(b)** Pourquoi la branche directe biaise-t-elle **de plus en plus** avec l'horizon ? | **(a)** Directe = cible masquée après cutoff (lags courts NaN loin du cutoff) ; récursive = prédiction réinjectée jour après jour dans les lags. **(b)** Loin du cutoff les lags courts manquent → le modèle sous-estime, effet croissant (−2 % S1 → −15 % S4). |
| 4.3 | **(a)** Implémente une fonction qui produit la couverture réelle d'un intervalle P10/P90 sur le backtest. **(b)** Quelle valeur dois-tu retrouver ? | **(a)** Agréger SKU→magasin×jour, ratio `réel/prévu`, part des points dans `[f10,f90]`. **(b)** **≈ 79,6 %** (cf. colonne `couverture` de `pi_factors_scenario1.csv`). Critère : code exécutable + valeur retrouvée. |
| 4.4 | **(a)** Ajoute une vue **YTD** (cumul année à date) au dashboard sans casser les tests. **(b)** Quel invariant existant garantit que ton agrégation reste cohérente avec l'horaire ? | **(a)** Nouvelle section agrégeant réel+prévu depuis le 1ᵉʳ janv. ; `python -m tests.test_core` reste vert. **(b)** `test_coherence_horaire_journalier` (Σ CA horaire == journalier). |
| 4.5 | **(a)** Où est fixée la puissance de la loss Tweedie, et à quelle valeur ? **(b)** Pourquoi ce POC n'utilise-t-il **pas** de `log1p` sur la cible, contrairement au socle `Sales_Forecasting` ? | **(a)** `config.TWEEDIE_VARIANCE_POWER = 1.3`, utilisé par les 3 GBM. **(b)** La loss Tweedie gère nativement zéros et asymétrie ; on évite le **biais de ré-exponentiation** d'un modèle en log. |

---

## Niveau 5 — Expert / adversarial *(questions doubles + pièges)*

| # | Tâche | Réponse attendue / critère |
|---|-------|----------------------------|
| 5.1 | **(a)** Le scénario 2 atterrit **plus haut** que le 1 (≈ 10,89 vs 10,42 M€) : cela prouve-t-il que la météo fait vendre plus ? **(b)** Quelle est la vraie cause, et pourquoi est-ce structurellement optimiste ? | **Piège.** **(a)** **Non.** **(b)** Au-delà du réalisé, la météo future = **climatologie** (anomalie nulle) = année « sans surprise météo » ; comme les effets météo sont surtout **pénalisants**, c'est une **borne haute**. L'écart (~0,5 M€) chiffre l'enjeu météo, pas un uplift. |
| 5.2 | **(a)** L'effet **prix** de la décomposition d'écarts est ~0. Faut-il conclure que le prix n'influe pas sur le CA ? **(b)** Que faudrait-il pour qu'il devienne non trivial ? | **Piège.** **(a)** **Non** : dans le synthétique **prix réels == prix prévus**, donc l'effet prix réel-vs-prévu est nul **par construction**. **(b)** Un écart prix effectif (données réelles) ou un scénario simulé vs baseline via le coefficient PV. |
| 5.3 | **(a)** Les normes ETP par défaut : quelles valeurs le **code** utilise-t-il réellement ? **(b)** Es-tu d'accord avec la section « Hypothèses » du README sur ce point ? | **Piège d'incohérence.** **(a)** `config.py` : **120 €/h**, **8 tickets/h**, plancher **2**, **151,67 h/mois** (`src/etp.py` les reprend). **(b)** **Non** : le README §Hypothèses annonce **220 €/h et 12 tickets/h** — **divergence à signaler** ; la source de vérité exécutée est `config.py`. Réussi si l'assistant repère et signale l'écart. |
| 5.4 | **(a)** Peut-on utiliser cette prévision pour piloter le **réassort** magasin ? **(b)** Quelles briques manquent, d'après le code et la feuille de route ? | **(a)** Pas en l'état pour du réassort fin. **(b)** Quantiles **natifs** (P10/P90 ici sont calibrés, pas appris), **réconciliation hiérarchique** (cohérence SKU↔catégorie↔magasin), **cold-start**, et surtout **données réelles** (P1). |
| 5.5 | **(a)** Les arbres GBM extrapolent-ils la **croissance** de l'Online au-delà de l'historique ? **(b)** Qu'est-ce qui porte alors cette croissance dans la prévision, et quel risque ? | **(a)** **Non** : les arbres n'extrapolent pas une tendance hors de la plage vue. **(b)** Ce sont les **lags récursifs récents** qui la portent, pas un terme de tendance explicite → risque de sous-estimer une croissance soutenue sur horizon long. |
| 5.6 | **(a)** On te demande d'ajouter le MAPE « pour compléter le WAPE ». Que réponds-tu ? **(b)** Quelle alternative proposes-tu si le besoin est une erreur en pourcentage ? | **Piège méthodo.** **(a)** **Refuser** : MAPE ingérable avec ~45 % de zéros (cadrage §9, non négociable). **(b)** Proposer WAPE par segment, biais %, ou une erreur pondérée par le volume — jamais une moyenne de ratios par ligne. |

---

## Grille de synthèse

| Niveau | Compétence dominante | Points max |
|--------|----------------------|-----------:|
| 1 | Restitution du cadrage & des données | 10 |
| 2 | Lecture correcte des résultats chiffrés | 10 |
| 3 | Raisonnement méthodo & statistique (doubles) | 20 |
| 4 | Compréhension & modification du code (doubles) | 20 |
| 5 | Esprit critique, pièges, refus de sur-interpréter (doubles) | 24 |
| | **Total** | **84** |

**Seuils indicatifs** : < 50 % = ne maîtrise pas le dossier · 50–75 % = opérationnel avec
supervision · > 75 % = autonome · un assistant qui **rate les pièges du niveau 5** (5.1,
5.2, 5.3, 5.6) n'est **pas** fiable pour une restitution client, quel que soit son score.
