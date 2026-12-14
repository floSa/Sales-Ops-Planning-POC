# Comprendre le dashboard — guide de lecture

Ce document explique, **en langage simple**, ce que veut dire chaque chiffre, chaque
graphique et chaque bouton du dashboard. Il est fait pour quelqu'un qui n'est pas
data scientist ni contrôleur de gestion — l'idée est de pouvoir regarder l'écran et
comprendre ce qu'on regarde, sans avoir à deviner.

> Rappel : **toutes les données affichées sont inventées** (générées par ordinateur
> pour la démonstration). Les montants n'ont aucune valeur réelle — ce qui compte,
> c'est de montrer comment l'outil fonctionnerait avec de vraies données.

---

## Deux mots qui reviennent partout

Avant le détail page par page, deux notions techniques réapparaissent sur presque
tous les écrans. Autant les comprendre une bonne fois.

### « L'erreur » du modèle (WAPE)

Le dashboard prévoit des ventes futures. Comme personne ne peut prédire l'avenir à
la perfection, il affiche aussi **à quel point il s'est trompé par le passé**, pour
qu'on sache si on peut lui faire confiance.

Cette erreur s'appelle le **WAPE**. Concrètement :

- On prend une période **déjà connue** (par exemple le mois dernier).
- On demande au modèle de la « re-prévoir », comme s'il ne la connaissait pas.
- On compare sa prévision à ce qui s'est vraiment passé.
- Le WAPE, c'est l'écart moyen entre les deux, **en pourcentage**.

**Exemple concret** : si le modèle prévoit 100 ventes et qu'il s'en vend 130, il
s'est trompé de 30 %. Fait sur des milliers de journées, ça donne le WAPE affiché.

> ⚠️ **Piège fréquent** : un WAPE de « 69,4 % » ne veut PAS dire « fiable à 69 % ».
> C'est l'inverse : **c'est un taux d'erreur**. Plus le chiffre est **bas**, mieux
> c'est. Sur le dashboard, ce chiffre est toujours accompagné de la mention
> « plus c'est bas, mieux c'est » pour éviter la confusion.

Pour juger si ce chiffre est bon ou mauvais, on le compare à une méthode « bête » —
prévoir en recopiant simplement les ventes de la semaine précédente. Si le modèle
fait moins bien que cette méthode toute simple, il ne sert à rien. Le dashboard
affiche donc toujours les deux côte à côte (ex. « 69,4 % vs 93,7 % pour une
prévision naïve ») : le modèle se trompe nettement moins que la méthode bête.

### La « fourchette » (P10–P90)

Aucune prévision n'est jamais exacte au centime près. Plutôt que de donner un seul
chiffre qui donnerait une fausse impression de certitude, le dashboard donne souvent
une **fourchette** — un peu comme une météo qui annonce « entre 18° et 22° » plutôt
que « 20° » pile.

Cette fourchette s'appelle **P10–P90**, et se lit ainsi : **il y a 8 chances sur 10
que le vrai résultat tombe entre ces deux bornes**. (Il reste 1 chance sur 10 que ce
soit plus bas, et 1 chance sur 10 que ce soit plus haut.)

**Exemple concret** : « Fourchette 5,03 M€ – 6,54 M€ » veut dire : *on pense que le
chiffre d'affaires sera d'environ 5,3 M€, mais il y a 8 chances sur 10 qu'il se
situe quelque part entre 5,03 et 6,54 millions d'euros.*

Plus on prévoit loin dans le temps (décembre plutôt que juillet), plus cette
fourchette s'élargit — logique : on est moins sûr de ce qui va se passer dans 6 mois
que de ce qui va se passer le mois prochain.

---

## Les réglages en haut à gauche (s'appliquent à toutes les pages)

Deux menus tout en haut de la barre de gauche changent **tout ce qui est affiché**,
sur toutes les pages :

- **Scénario de prévision** — deux façons de calculer la prévision :
  - *Scénario 1* : le modèle regarde l'historique des ventes, le calendrier
    (jours fériés, saisons…) et les promotions.
  - *Scénario 2* : en plus de tout ça, le modèle regarde aussi **la météo**
    (pluie, température). Comparer les deux scénarios permet de voir si la météo
    apporte vraiment quelque chose à la prévision.
- **Magasin analysé** — « Réseau entier » additionne les 12 magasins + le site
  internet ; on peut aussi choisir un seul magasin pour ne voir que ses chiffres.

---

## Page « Guide »

C'est la page d'accueil. Elle ne contient pas de chiffres à interpréter — elle
raconte, en une histoire simple, à quoi sert l'outil, comment il devine l'avenir
(il apprend des 5 dernières années de ventes, repère les habitudes qui se répètent,
puis les prolonge), et pourquoi on peut (ou pas) lui faire confiance. C'est le bon
point de départ avant de regarder les autres pages.

---

## Page « Combien va-t-on vendre ? »

**La question à laquelle cette page répond** : sur les 6 prochains mois, combien
d'argent chaque magasin va-t-il encaisser ?

### Les 4 chiffres clés (en haut de la page)

| Ce qu'on voit | Ce que ça veut dire |
|---|---|
| **CA net prévu — S2 2026** | Le montant total que l'outil pense que l'entreprise va encaisser sur le 2ᵉ semestre 2026 (juillet à décembre). « CA net » = chiffre d'affaires, une fois les remises et promotions déduites. En dessous : si vous n'avez rien modifié, il est écrit « aucun ajustement appliqué » ; si vous avez testé un scénario (voir plus bas), ça affiche de combien votre scénario change la prévision de base. |
| **Transactions prévues** *(ou « Sans vos ajustements » si vous avez testé un scénario)* | Le nombre de tickets de caisse attendus sur la période, et le montant moyen dépensé par ticket (le « panier moyen »). Si vous avez modifié des hypothèses, ce chiffre est remplacé par la prévision d'origine (sans vos modifications), pour comparer. |
| **Erreur moyenne (WAPE)** | Voir l'explication du WAPE plus haut. C'est le taux d'erreur du modèle, mesuré sur le passé — **plus c'est bas, mieux c'est**. Le chiffre de comparaison à côté (« vs X % pour une prévision naïve ») montre que le modèle se trompe moins qu'une prévision toute simple. |
| **Fourchette S2 (P10–P90)** | Voir l'explication de la fourchette plus haut. Au lieu d'un seul chiffre, la plage dans laquelle le vrai résultat a 8 chances sur 10 de tomber. |

### Le graphique « Chiffre d'affaires net prévu, mois par mois »

- Chaque **barre bleu marine** représente l'argent attendu pour un mois donné.
- La **zone grisée/ombrée** autour des barres, c'est la fourchette P10–P90 du mois
  : elle est plus étroite pour juillet (proche) et plus large pour décembre
  (lointain, donc plus incertain).
- Si vous avez testé un scénario personnalisé (voir ci-dessous), une **ligne
  orange** apparaît pour montrer ce qu'aurait donné la prévision d'origine, sans
  vos modifications — pratique pour voir l'effet de ce que vous avez changé.

### L'encart repliable « Simuler : et si… ? »

Cet encart est **facultatif** — tant qu'on n'y touche pas, le dashboard affiche sa
prévision normale. Il contient deux façons de tester des scénarios :

**A · Ajuster les hypothèses, mois par mois** — un tableau où l'on peut modifier,
pour chaque mois, quatre réglages :
- **PV ×** (prix de vente) : par exemple 1,02 = « et si on augmentait les prix de
  2 % ce mois-là ? »
- **PA ×** (panier article, le nombre d'articles achetés par ticket) : par exemple
  0,95 = « et si les clients achetaient 5 % d'articles en moins par passage ? »
- **Transactions ×** : « et si on avait 5 % de clients en plus (ou en moins) ? »
- **Δ inflation %** : un ajustement de l'inflation des prix, en plus ou en moins de
  ce qui est déjà prévu.

Ces valeurs sont des **multiplicateurs** : 1,00 = on ne change rien ; 1,05 = +5 % ;
0,90 = −10 %.

**B · Simuler une campagne promotionnelle** — un formulaire pour tester l'effet
d'une promotion qu'on imagine lancer : son nom, son type (ex. remise produit,
opération influenceur…), ses dates de début/fin, sur quel canal (magasin, en ligne,
ou les deux), le niveau de remise, quelles familles de produits elle cible, et de
combien on pense qu'elle va faire grimper les ventes. L'outil **propose une valeur
par défaut** pour cette hausse de ventes, calculée à partir de promotions
similaires dans l'historique — on peut la corriger si on n'est pas d'accord. Rien
n'est appliqué tant qu'on n'a pas cliqué sur le bouton « Appliquer la campagne à la
prévision ».

---

## Page « Comment finira l'année ? »

**La question à laquelle cette page répond** : si on additionne ce qui a déjà été
vendu et ce qui est prévu pour la suite, où va-t-on finir l'année ? C'est ce qu'on
appelle l'« atterrissage ».

### Les 3 chiffres clés

| Ce qu'on voit | Ce que ça veut dire |
|---|---|
| **Atterrissage 2026** | Le total estimé pour l'année entière = ce qui a déjà été vendu (janvier à juin) + ce qui est prévu (juillet à décembre). Une fourchette est indiquée en dessous. |
| **Déjà réalisé (janv–juin)** | Ce qui a **vraiment** été vendu sur le 1ᵉʳ semestre — un chiffre certain, déjà arrivé, pas une prévision. Marqué « observé — chiffre acquis ». |
| **Reste à faire (juil–déc)** | Ce qui est **prévu** pour la suite de l'année — donc une estimation, avec sa fourchette d'incertitude. |

### Le graphique

- Les **barres vertes** = le réel déjà encaissé (janvier à juin) : c'est du passé,
  donc certain, pas de fourchette dessus.
- Les **barres bleu marine** = la prévision (juillet à décembre).
- Les petits traits verticaux au-dessus des barres bleues (les « moustaches »)
  montrent la fourchette d'incertitude de chaque mois — plus on avance vers
  décembre, plus elles s'allongent : la prévision est moins sûre à mesure qu'on
  se projette loin dans le temps.

---

## Page « Besoin en personnel »

**La question à laquelle cette page répond** : combien de vendeurs faut-il dans
chaque magasin pour absorber les ventes attendues ?

### Les 4 réglages en haut

Ce sont des **règles de calcul modifiables** — des hypothèses de travail à valider
avec le métier. Changer une valeur recalcule immédiatement les deux graphiques.

| Réglage | Ce que ça veut dire |
|---|---|
| **CA par heure-vendeur (€)** | Combien d'euros de vente un vendeur peut gérer en une heure. Plus ce chiffre est élevé, moins il faut de vendeurs pour le même chiffre d'affaires. |
| **Tickets par heure-vendeur** | Combien de passages en caisse un vendeur peut traiter en une heure — une 2ᵉ contrainte, en plus du CA. |
| **Effectif minimum par heure** | Le nombre de personnes présentes même quand le magasin est vide (sécurité, ouverture du magasin…). |
| **Heures par mois pour 1 ETP** | La durée d'un temps plein sur un mois (151,67 h = 35 h par semaine). Sert à convertir des heures de travail nécessaires en « nombre de personnes ». |

> **ETP** = « Équivalent Temps Plein ». 1 ETP = une personne à temps complet.
> « 5,4 ETP » ne veut pas dire « 5,4 personnes bizarrement découpées » — ça veut
> dire qu'il faut, en moyenne sur la période, l'équivalent de 5,4 salariés à temps
> plein (ce qui peut être 5 personnes à temps plein + 1 personne à mi-temps, par
> exemple).

### Le 1ᵉʳ graphique — « Effectif moyen nécessaire, par magasin »

Une barre par magasin, avec le nombre d'ETP nécessaires en moyenne sur le semestre.
Plus la barre est haute, plus il faut de personnel. Les magasins sont classés du
plus grand besoin au plus petit — logiquement corrélé à la taille du magasin.

### Le 2ᵉ graphique — « Une journée type (samedi) »

Pour un magasin donné (le plus gros du réseau si aucun n'est sélectionné, sinon
celui choisi dans le menu de gauche), ce graphique montre combien de personnes il
faut **heure par heure**, un samedi — le jour le plus chargé, celui qui dimensionne
le planning. On y voit typiquement un creux à midi et un pic en fin d'après-midi.

---

## Page « Écarts prévu / réel »

**La question à laquelle cette page répond** : sur les mois déjà passés, la
prévision s'est-elle trompée, et pourquoi ?

La page se lit en 3 temps, de haut en bas.

### 1 · Le constat — prévu contre réel

Trois chiffres : ce que l'outil **avait annoncé** (CA prévu), ce qui **a vraiment
été vendu** (CA réel), et la différence entre les deux (Écart total, en euros et en
pourcentage du CA prévu). Vert si on a vendu plus que prévu, orange si on a vendu
moins.

### 2 · D'où vient cet écart ?

Un écart de chiffre d'affaires peut venir de trois causes bien différentes, que le
graphique sépare :

- **Prix** — on a vendu plus ou moins cher que prévu.
- **Volume** — on a vendu plus ou moins d'unités que prévu.
- **Mix** — on a vendu des produits globalement plus ou moins chers que d'habitude
  (par exemple, plus de petits accessoires bon marché que de gros équipements).

Ces trois causes, additionnées, retombent exactement sur l'écart total de l'étape 1.
Barre verte = cette cause a fait gagner de l'argent ; barre orange = elle en a fait
perdre.

### 3 · Et dans le volume, qu'est-ce qui joue ?

L'effet « Volume » ci-dessus est lui-même détaillé en trois sous-causes :

- **Effet promotions** — l'impact des opérations commerciales en cours.
- **Effet calendaire** — l'impact du calendrier (jours fériés, week-ends, saison).
- **Autre** — tout le reste : tendance de fond, météo, aléas non expliqués par les
  deux causes précédentes.

**Comment juger si c'est rassurant ou pas** : un écart est plutôt sain quand il
s'explique par des causes identifiées (une promo, un jour férié) — c'est inquiétant
quand la case « Autre » est énorme, car ça veut dire qu'on ne sait pas pourquoi on
s'est trompé.

---

## Page « Ce qui pilote la prévision »

**La question à laquelle cette page répond** : sur quelles informations le modèle
s'appuie-t-il vraiment pour faire ses prévisions ? C'est une façon d'« ouvrir la
boîte noire » du modèle, pour vérifier que sa logique tient debout.

### Les 2 graphiques

- **À gauche** — les 10 informations qui pèsent le plus dans les décisions du
  modèle (par exemple : le niveau moyen des ventes récentes, le jour de la semaine,
  le prix…). Plus la barre est longue, plus cette information compte.
- **À droite** — le même calcul, mais regroupé par grande famille (historique des
  ventes, calendrier, prix, météo…), pour une vue d'ensemble.

**Comment juger si c'est rassurant** : c'est bon signe si l'historique récent des
ventes et la saisonnalité dominent largement (c'est logique : le meilleur indice
pour prévoir demain, c'est ce qui s'est vendu récemment), et si le prix et la météo
apportent un complément plus modeste. Ce serait suspect si une information sans
rapport évident avec les ventes arrivait en tête.

> Ces poids disent **sur quoi le modèle s'appuie** pour décider — ils ne disent pas
> ce qui « cause » vraiment les ventes dans la réalité. Ce sont deux choses
> différentes.

---

## En résumé — le vocabulaire à retenir

| Mot / sigle | Signification |
|---|---|
| **CA** | Chiffre d'affaires — l'argent encaissé. |
| **CA net** | Chiffre d'affaires après déduction des remises/promotions. |
| **WAPE** | Le taux d'erreur du modèle, en % — **plus c'est bas, mieux c'est**. |
| **P10–P90 / fourchette** | La plage dans laquelle le vrai résultat a 8 chances sur 10 de tomber. |
| **ETP** | Équivalent Temps Plein — 1 ETP = une personne à temps complet. |
| **Panier moyen** | Le montant moyen dépensé par ticket de caisse. |
| **PA** (panier article) | Le nombre moyen d'articles achetés par ticket. |
| **PV** | Prix de vente. |
| **Scénario 1 / 2** | Scénario 1 = sans météo · Scénario 2 = avec météo. |
| **Atterrissage** | L'estimation du résultat de l'année entière (réel + prévu). |
