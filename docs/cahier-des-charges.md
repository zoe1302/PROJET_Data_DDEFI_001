# Cahier des charges : recharge décarbonée d'une flotte de bus électriques

Six lignes, écrites au jalon 1, modifiées par pull request à chaque fois que le projet change d'avis.
L'historique de ce fichier raconte comment le cadrage a évolué.

**La persona** : nous sommes un cabinet de conseil en data (fictif), mandaté par la direction de l'énergie d'un réseau de bus urbain qui exploite 50 bus électriques.

**La question en une phrase** : chaque soir à 18h, quelles 6 heures de la nuit (entre 20h et 6h) le responsable énergie doit-il réserver à la recharge de la flotte pour minimiser les émissions de CO2, sans laisser de bus non chargé au départ ?

| Ligne | Réponse |
|---|---|
| **La décision servie** | Le responsable énergie choisit chaque soir à 18h les 6 créneaux d'une heure, parmi les 10 de la fenêtre 20h-6h, pendant lesquels le dépôt recharge les 50 bus (environ 15 MWh par nuit, 5,5 GWh par an). Contrainte dure : tous les bus chargés à 6h. Prix d'une erreur : sous-estimer le besoin de charge bloque des bus au dépôt le matin (rupture d'exploitation) ; mal prédire les heures creuses carbone génère un surcoût d'émissions évitable, sans impact financier direct identifié à ce stade. |
| **La cible** | `taux_co2` : intensité carbone de la production électrique française (gCO2eq/kWh) à chaque heure de la nuit suivante, publiée par RTE. Une valeur mesurée et datée, connue après coup, prédite la veille à 18h. Ne capture ni les émissions marginales, ni l'effet des exports sur le mix européen. |
| **La métrique** | Pour le responsable énergie : la part du gain maximal capturée, (CO2 recharge fixe − CO2 modèle) / (CO2 recharge fixe − CO2 oracle), traduite en tonnes de CO2 évitées par an (+ éventuellement un coût en euros pour compléter). Pour l'ingénieur : MAE et RMSE en gCO2eq/kWh. Seuil d'utilité : battre la recharge fixe de 0h à 6h et la persistance (demain = aujourd'hui à la même heure). |
| **Les données** | éCO2mix, RTE, Licence Ouverte Etalab 2.0, au pas quart d'heure, 2019-2025 (environ 60 000 heures). Consommation réalisée et prévue J-1, production par filière, échanges, intensité carbone. L'historique n'existe qu'en version consolidée et définitive (le temps réel est remplacé après un mois) : on entraîne dessus, et l'écart avec le temps réel réellement disponible à 18h est une limite documentée. Manques : valeurs manquantes ponctuelles, doublons et trous aux changements d'heure, à traiter au nettoyage. Carte des fuites : la production réalisée et l'intensité de la nuit à prédire sont connues après la décision, elles sont strictement exclues des variables d'entrée. |
| **Les garde-fous** | Seules les informations disponibles à 18h la veille : valeurs observées jusqu'à 18h, prévisions de consommation J-1, calendrier. Coupe temporelle, jeu de test lu une seule fois. 2022 (moitié du parc nucléaire à l'arrêt) exclue de l'entraînement, gardée comme test de dérive. Aucune donnée personnelle. AI Act : outil de planification, pas composant de sécurité du réseau, donc a priori pas « à haut risque ». Le choix des créneaux reste validé par le responsable énergie. |
| **Les livrables** | Ce dépôt : `make reproduce` et `make compare`, tests, CI, `metrics.json`, `compare.json`, `DECISIONS.md`, fiche de modèle, fiche de données, plan de surveillance, mémo client, interface. Modèles : naïfs (recharge fixe, persistance), OLS au jalon 2, LightGBM pour la finale. |

## Ce que le projet ne fait pas

- Il ne décide pas de la quantité d'énergie à recharger, seulement des heures de recharge.
- Il ne remplace pas le responsable énergie : il propose un planning, le responsable le valide ou le modifie.
- Il ne mesure pas l'impact marginal réel de la recharge : il s'appuie sur l'intensité moyenne publiée par RTE.
- Il ne s'applique pas tel quel à un autre pays : le mix français (nucléaire, peu de fossile) est très spécifique.
- Il ne gère pas d'ordonnancement par borne ni de plafond de puissance au dépôt : on suppose que les 50 bus disposent chacun d'un point de charge individuel et peuvent être rechargés simultanément (2,5 MW au total, soit 50 kW par bus).

## Les questions posées au commanditaire (réponses supposées, à confirmer)

1. Combien d'heures de charge faut-il par nuit ? Réponse retenue : 6 heures pour 50 bus d'environ 300 kWh (`config.yaml`).
2. Quelle est la fenêtre de disponibilité des bus au dépôt ? Réponse retenue : de 20h à 6h.
3. Le coût de l'électricité compte-t-il aussi, ou seulement le CO2 ? Pas encore répondu : conditionne une éventuelle métrique secondaire en euros.

## Qui nous sommes vraiment

- **Zoé Marciau** : J'ai effectué lors de ma césure deux stages dans le domaine de l'énergie (audit de performance énergétique et modélisation de micro climat urbain). Je vais réaliser mon TFE en conseil en systèmes d'informations et projets DATA chez Oresys. J'ai choisi cette l'option DDeFI dans cette optique et car je me suis rendu compte que la DATA était la clé de voute de nombreux projets dans des domaines variés. Ce sujet mêle DATA, énergie et un enjeu climatique qui me tient beaucoup à coeur et que je souhaites intégrer à mon parcours professionnel.
- **Amandine Queffelean** : Après avoir découvert la gestion de projet chez SUEZ Consulting puis l'audit financier chez KPMG lors de ma césure, je souhaite maintenant me tourner vers le conseil en transformation, où je débuterai chez Deloitte en TFE. C'est dans cette optique que j'ai choisi l'option DDEFI et la filière ADAD, afin de maîtriser les outils quantitatifs qui permettent d'éclairer concrètement les décisions d'entreprise. Ce sujet sur la recharge décarbonée s'inscrit directement dans cette démarche en reliant data, enjeux énergétiques et contraintes réelles d'exploitation.
- **Jade Legay** : J'ai passé un an en alternance chez PHOCEA DC, un opérateur de data centers. J'y ai appris que l'énergie, c'est d'abord une question de timing.  J'ai choisi la spécialité Données et aide à la décision parce que ce qui m'intéresse, c'est le moment où la donnée devient une décision concrète, quand il faut trouver le bon compromis entre coût, performance et impact environnemental. Je cherche aujourd'hui un stage de fin d'études en data ou gestion de projet. Ce sujet réunit la data, l'énergie et un enjeu climatique qui me tient à cœur. C'est aussi une vraie occasion de montrer à un recruteur ce que je sais faire, sur un cas concret de bout en bout : analyser des données, modéliser un problème d'optimisation sous contraintes et transformer le résultat en recommandation claire pour un décideur.…
- **Zoltan Nicot-Senneville** : J'ai réalisé un stage de recherche dans le photovoltaïque à Singapour. J'ai par la suite choisis de continuer ma carière dans la transition écologique. J'ai donc réalisé lors de ma césure un stage dans la rénovation energétique des copropriétées à Paris dans la startup Dorêka afin de réaliser les simulations finacières des travaux. Voulant travailler en tant que chef de projet dans le déploiement d'énergies renouvelables ainsi que dans l'exploitation des centrales photovoltaïques j'ai choisis de me spécialiser en DDEFI afin de completer mon socle technique de gnénie élec et de pouvoir être un chef de projet polyvalent. La question de la recharge rapide et de son déploiement sur le territoire des véhicule électrique est au coeur de la transition énergétique.

Rôles : Données Zoé Marciau, Modèle Amandine Queffelean, Revue Jade Legay, Métier et restitution Zoltan NICOT-SENNEVILLE.
