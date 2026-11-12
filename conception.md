# Conception du système d’aide à la régie vidéo

Dossier de conception proposé pour le projet Processus Décisionnel Big Data. Les trois schémas sont réunis dans une [planche autonome](diagrammes/index.html).

## Contexte et objectif

Pendant un match, plusieurs caméras envoient leurs flux à la régie sur une liaison commune. Si la demande dépasse la capacité disponible, le régisseur doit savoir quelle caméra risque de geler et quels flux secondaires il peut alléger pour protéger l’image à l’antenne.

Le prototype simule le réseau et la lecture vidéo. Il produit une alerte par caméra et propose une action que le régisseur peut accepter dans le scénario. Le travail porte sur la télémétrie, le traitement et la décision. Les images, l’audio et les encodeurs physiques sont hors périmètre.

## Scénario de référence

Une caméra à l’antenne demande 4 Mbit/s et deux caméras secondaires demandent 2 Mbit/s chacune. La demande totale est de 8 Mbit/s. La liaison passe de 10 à 6,5 Mbit/s pendant 45 secondes. Si les deux flux secondaires passent à 1 Mbit/s, la demande descend à 6 Mbit/s. Ces valeurs définissent un premier scénario de simulation.

Le simulateur répartit la capacité entre les flux et met à jour, chaque seconde, leur tampon de réception en fonction du débit vidéo reçu et consommé. Une seconde pendant laquelle la lecture ne peut pas avancer compte comme une seconde de gel. La politique de partage de la liaison et le niveau initial des tampons doivent être documentés, car ils influencent le moment du gel.

![Séquence de la chute de débit et de la décision du régisseur](diagrammes/scenario-regie.svg)

Le régisseur voit les flux à risque, la caméra à l’antenne et le débit proposé pour les flux secondaires. Pour mesurer l’effet de sa décision, on rejoue la même perturbation réseau deux fois, avec les mêmes paramètres initiaux et la même graine de simulation. On compare les secondes de gel à l’antenne et la baisse de débit imposée aux caméras secondaires.

## Architecture Lambda

![Architecture Lambda et réconciliation dans Gold](diagrammes/architecture-lambda.svg)

Le chemin temps réel publie des alertes pendant le direct. Le batch recalcule les agrégats des directs terminés et prépare l’historique d’entraînement. Airflow pilote les traitements batch et le déploiement ou la supervision du traitement continu. Le flux fonctionne pendant la retransmission sans attendre le prochain lancement du batch.

Les deux chemins partagent les règles de typage, les fenêtres et les clés d’agrégation. Dans Gold, un agrégat par direct, flux et minute porte un statut provisoire ou consolidé. À la clôture, le batch réconcilie l’historique et l’archive des relevés reçus en direct, déduplique les mesures communes, puis remplace les résultats provisoires par clé. Une écriture tardive du flux ne doit pas écraser un résultat consolidé. Une relance batch doit republier les mêmes résultats sans créer de doublons.

## Données et qualité

![Relations entre les données du direct](diagrammes/modele-donnees.svg)

| Jeu de données | Grain et contenu |
|---|---|
| Bronze | Un enregistrement brut avec sa source, son horodatage d’ingestion et la charge d’origine. |
| Silver | Un relevé par direct, flux et seconde simulée. Débits demandé et reçu, capacité de liaison, pertes, tampon, état de lecture et statut à l’antenne. |
| Gold, variables et scores | Un instant de décision par direct et flux, toutes les cinq secondes. Variables calculées sur les relevés passés et probabilité de gel. Les scores gardent la version du modèle. |
| Gold, cube | Un bilan par direct, flux et minute. Nombre de gels, durée cumulée et profil vidéo. Spark SQL expose les agrégats et PostgreSQL les sert à Superset. |

Great Expectations vérifie le schéma, la présence des identifiants et des horodatages, les valeurs non négatives et un taux de perte compris entre 0 et 1. Les rejets restent traçables dans le lot de contrôle. Silver déduplique les relevés sur la clé métier et conserve le temps de mesure pour les fenêtres. La tolérance aux retards sera fixée après un premier essai avec des événements désordonnés.

## Modèle et évaluation

Une régression logistique Spark MLlib estime, à l’instant t, la probabilité qu’un flux connaisse un nouveau gel d’au moins une seconde dans l’intervalle allant de t exclu à t + 30 secondes inclus. Le modèle utilise des fenêtres de télémétrie se terminant à t, par exemple la variation du tampon, le débit reçu moyen et le taux de perte récent. Les relevés futurs servent à construire la cible pendant l’entraînement. Un exemple sans horizon complet est écarté. Les fenêtres contenant un changement de profil décidé après t sont écartées de cette évaluation, ou générées à partir d’un rejeu sans intervention.

On sépare les retransmissions entières entre entraînement, validation et test pour éviter qu’un même incident se retrouve dans deux jeux. On choisit le seuil d’alerte sur la validation. Sur le test, on compare le modèle à une alerte sur seuil de tampon en mesurant le rappel par incident, le nombre de fausses alertes par heure et le délai entre la première alerte et le début du gel. MLflow enregistre les paramètres, les métriques et la version du modèle.

## Volumétrie et faisabilité

| Scénario | Hypothèse | Relevés |
|---|---|---:|
| Démonstration | Un direct de deux minutes, trois flux, un relevé par seconde | 360 |
| Historique de la fiche | 100 directs de deux heures, dix flux par direct | 7 200 000 |
| Essai de charge proposé | 1 000 directs de deux heures, dix flux par direct | 72 000 000 |

Le volume provient de la télémétrie accumulée sur plusieurs retransmissions, avec des épisodes de congestion variés. On mesurera la taille des fichiers Parquet et le temps de calcul des mêmes fenêtres Spark avec un puis deux workers, à données et ressources totales comparables. Le test local montrera le coût du traitement et l’effet de la configuration sur une machine. Le scénario à 72 millions reste une cible d’essai à ajuster après mesure du disque et de la mémoire disponibles sous Docker Compose.

## Gouvernance et critères de recette

La télémétrie utilise des identifiants fictifs. Les accès à l’ingestion, aux traitements et aux tableaux de bord sont distincts. Les secrets restent hors du dépôt. Le catalogue PostgreSQL documente le propriétaire, le schéma, la source et la durée de conservation de chaque table. La durée des journaux et des données de démonstration reste à fixer.

La recette doit montrer le parcours d’un relevé jusqu’à Grafana, le passage d’un agrégat provisoire à un agrégat consolidé dans Superset et la comparaison des deux rejeux du même incident. Elle vérifie aussi le rejet d’un relevé invalide, l’absence de doublon après une relance et la publication des résultats de test dans MLflow.

La fiche présente trois noms et deux blocs de responsabilités. La répartition nominative des travaux et la validation du sujet par l’enseignante restent à confirmer. Le rapport final reprendra les schémas, les résultats mesurés et les limites observées.

