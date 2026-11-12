# Fiche de proposition pour le projet Processus Décisionnel Big Data
Zakaria Elmazghi Lina Moulki Aymen Kafif
## Garder un direct vidéo à l’antenne quand le débit chute 

### Problème métier

Pendant un match, trois caméras partagent la même connexion vers la régie. Quand le débit baisse, le régisseur doit décider quel flux alléger pour éviter un gel de l’image à l’antenne. Le tableau de bord signalera les caméras à risque et proposera de réduire d’abord le débit des flux secondaires.

### Sources de données

Un simulateur produira un relevé par seconde et par flux. Il fera varier la capacité de la liaison et l’état des tampons de réception pour reproduire des baisses de débit, des pertes de paquets et des gels. Nous chargerons l’historique depuis des fichiers Parquet. En direct, le simulateur alimentera PostgreSQL et Debezium, via Kafka Connect, transmettra les insertions à Kafka. La cible de 100 directs de deux heures à 10 flux représente 7,2 millions de relevés. Le volume pourra augmenter pour comparer les calculs de fenêtres par flux sur un et deux workers Spark. La démo Docker Compose utilisera trois caméras simulées.

### Architecture Lambda

Le batch Spark recalculera les directs terminés et préparera l’historique d’entraînement. Spark Structured Streaming alimentera les alertes pendant la diffusion. Dans Delta Lake, Bronze gardera les relevés bruts avec leur source et leur heure d’ingestion. Great Expectations vérifiera les données à l’entrée de Silver, où elles seront typées et dédupliquées. Gold réunira les variables du modèle et les agrégats métier. À la clôture d’un direct, le batch remplacera ses agrégats provisoires selon les mêmes clés et règles de calcul que le flux. Un DAG Airflow coordonnera les traitements et MLflow suivra les entraînements.

### Prédiction et indicateurs

Toutes les cinq secondes, une régression logistique Spark MLlib estimera si un flux risque de geler au moins une seconde dans les 30 prochaines secondes. Le modèle utilisera des fenêtres récentes de tampon, de débit et de pertes. Sur des directs réservés au test, nous comparerons le rappel, les fausses alertes et le délai d’anticipation à ceux d’une alerte sur seuil de tampon. Le cube Spark SQL alimentera Superset via PostgreSQL pour comparer le nombre et la durée des gels par direct et par profil vidéo. Grafana suivra le débit et les alertes. En démo, nous rejouerons la même chute avec et sans réduction des flux secondaires et comparerons les secondes de gel à l’antenne.

### Gouvernance et rôles

La télémétrie simulée utilisera des identifiants fictifs et ne contiendra ni vidéo, ni audio, ni donnée personnelle. Nous limiterons les accès par rôle, garderons les secrets hors du dépôt et fixerons une durée de conservation des journaux. Un catalogue PostgreSQL documentera les sources, les transformations et les responsables des tables.

- Membre 1. Ingestion, lakehouse, qualité, orchestration Airflow et catalogue.
- Membre 2. Cube SQL, modèle ML et suivi MLflow, Superset et Grafana.
