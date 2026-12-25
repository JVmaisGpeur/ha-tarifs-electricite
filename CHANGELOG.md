# Journal des modifications

## 1.4.2

### Nettoyage
- **Suppression d'un contrat** : son journal enregistré (couleurs Tempo, jours spéciaux, grilles) est effacé avec ses entités. Une mise à jour ou un redémarrage garde tout.

### Corrections
- La carte est rechargée par le navigateur à chaque nouvelle version ; l'appareil affiche la bonne version de l'intégration (il restait sur 1.3.0). Aucun changement de calcul ni d'interface.

## 1.4.1

### Carte
- Boutons « i » : une seule bulle ouverte à la fois ; un second appui ou un appui ailleurs dans la carte la ferme ; chaque bouton a un libellé lu par les lecteurs d'écran. Aucun changement de calcul ni d'interface.

## 1.4.0

### Interface
Ajout compatible : la **version d'interface reste 1**.
- Le service `previsions` gagne, pour les offres Tempo seulement, le champ `couleurs_tempo` : les couleurs des 15 prochains jours, `[{date, couleur, confirmee}]`. `confirmee: false` signale une couleur **probable** (prévision), qui peut encore changer. Elle ne donne jamais de prix aux segments : un jour non annoncé garde `prix: null` et `couleur: null`.

### Corrections
- Suivi : le triphasé et les dépassements tolérés sont facultatifs ; un réglage enregistré avant ces champs s'ouvre sans erreur.

### Sans changement pour les installations existantes
Rien à refaire : seuls les pilotes qui lisent `couleurs_tempo` (par exemple pour garder de l'énergie avant un jour rouge probable) en profitent.

## 1.3.0

### Interface
Ajouts compatibles : la **version d'interface reste 1**.
- Nouveaux capteurs `meilleure_offre` (texte) et `economie_possible` (EUR/an), seulement avec des offres à comparer ; `puissance_conseillee` (kVA), seulement avec un capteur de puissance au compteur.
- Nouveau service `comparer_offres` (réponse uniquement) : ce que chaque offre saisie aurait coûté sur une période (au plus 366 jours).

### Nouveautés
- **Offres à comparer** : sur la page de l'intégration, « Ajouter une offre à comparer ». Mêmes écrans et modèles que le contrat, puis l'abonnement mensuel de chaque puissance (3 à 36 kVA). Ce sont des sous-entrées du contrat : aucune entité de prix, aucun effet sur `prix_actuel` ni `previsions`.
- **Comparaison sur 12 mois réels** : consommation heure par heure du compteur du suivi, aux prix de chaque offre, abonnement compris ; écart avec le contrat actuel ; Tempo aux couleurs réelles (sinon couleur probable, « estimé ») ; prix dynamique aux moyennes horaires enregistrées (sinon « données insuffisantes ») ; moins de 12 mois de données : « extrapolé ». Recalcul chaque nuit et à chaque modification.
- **Puissance conseillée** : Configurer → Suivi, « Puissance au compteur » (un capteur, ou trois en triphasé), raccordement, « Dépassements tolérés » (10 h/an par défaut). Heures de dépassement de chaque puissance, plus forte pointe, puissance « possible avec un écrêtage ou un délestage ».
- **Carte** : onglet « Comparer » (tableau des offres de la moins chère à la plus chère, contrat actuel en surbrillance, économie possible, bloc Puissance), avec un bouton « i » sur chaque partie.

### Prérequis
- Home Assistant 2025.3 ou plus récent (sous-entrées de configuration).

### Sans changement pour les installations existantes
Sans offre à comparer ni capteur de puissance : aucune entité nouvelle, rien ne change.
## 1.2.0

### Interface
Ajouts compatibles : la **version d'interface reste 1**.
- Nouveau capteur `prix_revente` (EUR/kWh) : le prix de revente du surplus de la grille en vigueur. Il n'existe que si une grille au moins a un prix de revente ; `unknown` si la grille en vigueur n'en a pas.
- Nouveau service `prix_passes` (réponse uniquement) : les prix d'une période passée, heure par heure (au plus 366 jours), tels que le contrat les définit aujourd'hui, avec `prix_revente`, `periode`, `couleur` et `jour_special` ; `derniere_modification` dit quand les grilles ont changé et depuis quelle date d'effet.
- Le capteur `prix_actuel` gagne l'attribut `prix_revente` (les attributs ne font pas partie du contrat).

### Nouveautés
- **Prix de revente du surplus** : champ facultatif à la création du contrat, et **Configurer → Revente du surplus** ensuite (grille en cours et grilles à venir ; les grilles passées gardent le leur). Une nouvelle grille reprend le prix de revente de la précédente. Utilisable par le tableau Énergie pour le retour au réseau.
- **Carte** : ligne « Revente du surplus » sous la grille, et un bouton « i » sur chaque section (prix, prochaines heures, jours spéciaux, Tempo, consommation, grille, revente, historique) qui explique ce qu'elle montre, en français et en anglais. Une explication ouverte le reste aux mises à jour.

### Ménage
- Les fichiers `__pycache__` ne sont plus suivis par git ; ajout d'un `.gitignore`. Aucun effet sur les installations.

### Sans changement pour les installations existantes
Mêmes entités, mêmes `entity_id`, configuration reprise telle quelle. Le capteur `prix_revente` n'apparaît qu'une fois un prix de revente saisi.

## 1.1.0

### Interface
Première version documentée du contrat d'interface pour les autres intégrations (**version d'interface 1**, voir README).
- Nouveau capteur `puissance_souscrite` (kVA, `unknown` si non renseignée).
- Nouveau capteur `offre` (enum : `base`, `hphc`, `tempo`, `dynamique` ; attributs `fournisseur`, `nom_offre`).
- Service `previsions` : la réponse gagne `version_interface`, `type_offre` et `puissance_kva` ; chaque segment gagne `heures_creuses` et `jour_special_confirme`.
- **Changement de comportement** – service `previsions` : `periode` est désormais en minuscules dans les segments (`hp`, `hc`… au lieu de `HP`, `HC`…), comme l'état du capteur `periode`. Une automatisation qui appelait déjà le service et testait `HP`/`HC` doit passer en minuscules. Accepté en 1.1.0 car cette forme n'était pas documentée en 1.0.0.
- Le mot « offre » : l'état du capteur `offre` est le type d'offre (= `type_offre` du service) ; le champ `offre` du service est le nom commercial (= attribut `nom_offre` du capteur).
- Prix inconnu explicite : `prix: null` et `couleur: null` tant qu'une couleur Tempo ou un prix dynamique n'est pas publié.

### Nouveautés
- **Français et anglais** : écrans de configuration, entités, service et carte suivent la langue de Home Assistant (anglais par défaut pour les autres langues). Les `entity_id` et les valeurs techniques ne changent pas. README en anglais : `README.en.md`.
- Puissance souscrite modifiable seule : **Configurer → Puissance souscrite** (grille en cours et grilles à venir).
- Période nommée : case « compte comme heures creuses » (cochée par défaut), prise en compte par `heures_creuses`.

### Sans changement pour les installations existantes
Mêmes entités, mêmes `entity_id`, même carte, configuration reprise telle quelle. Les deux nouveaux capteurs apparaissent après la mise à jour.

## 1.0.0 – Première version publique

### Contrat
- Tous fournisseurs : fournisseur et offre en saisie libre, abonnement et puissance.
- Modèles d'offres qui pré-remplissent la structure : EDF (Tempo, Zen Week-End, Zen Week-End Heures Creuses, Zen Week-End Plus, Zen Flex), Enercoop Flexibilité Nuit & Week-end, TotalEnergies (Charge'Heures, Heures Eco+), Octopus Go, OHM Énergie (Week-End, Modulo, Beaux Jours), Sobry, Frank Énergie.
- Base, heures pleines / creuses (plusieurs plages), heures super creuses, période nommée (ex. heures solaires), prix week-end, jours de semaine au tarif week-end, jours fériés calculés (Alsace-Moselle en option), saisons hiver / été.
- Jours spéciaux (Sobriété, Jour Éclair, Jour Sérénité…) : d'un appui sur la carte ou suivis depuis une autre entité, avec heure de début de journée.
- Tempo : couleurs du jour, du lendemain et prévisions sur 15 jours, sans compte RTE.
- Prix dynamique lu sur une autre entité (€/MWh et c€/kWh convertis), majoration facultative.
- Évolutions tarifaires datées : nouveaux prix saisis à l'avance, bascule automatique à minuit, historique des grilles avec variations en %.

### Suivi de consommation
- Coût du jour, de la semaine, du mois et de l'année (abonnement compris, au prorata), d'après les statistiques du compteur.
- Coût annuel estimé avec indice de fiabilité.
- Paiement par mensualités : mensualité conseillée, écart avec celle du fournisseur, solde depuis la dernière régularisation.
- Paiement à la consommation réelle (tous les 1, 2, 3, 6 ou 12 mois) : facture en cours, montant estimé et date de la prochaine facture.
- Sauts aberrants du compteur détectés et corrigés.

### Entités, service et carte
- Prix actuel, période, prochain changement, prochain prix, heures creuses, prix bas, jour spécial, coûts, factures.
- Service `tarifs_electricite.previsions` : tranches de prix à venir et créneau le moins cher pour une durée donnée.
- Carte Lovelace incluse, installée automatiquement, avec éditeur visuel ; sections masquées par défaut.
