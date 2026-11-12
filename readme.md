# BigData Decisionnel

Le projet consiste à construire **une plateforme décisionnelle Big Data de bout en bout** autour d’un problème métier choisi par votre trinôme. La démonstration doit montrer comment des données historiques et des événements en temps réel deviennent des indicateurs métier et alimentent un modèle prédictif. J’ai comparé les deux versions du cahier des charges. Elles contiennent les mêmes exigences. :codex-file-citation{path="C:/Users/zkira/Desktop/5IIR/Lundi Matin bigdata/Projet BigData/cdc projet Processus Decisionnel BigData (1).docx" purpose="source"} :codex-file-citation{path="C:/Users/zkira/Desktop/5IIR/Lundi Matin bigdata/Projet BigData/cdc projet Processus Decisionnel BigData (1).docx.txt" purpose="source"}

## Ce que la plateforme doit démontrer

- **Ingestion et qualité.** Intégrer au moins une source en flux ou en CDC avec Kafka Connect, Debezium ou NiFi. Conserver les données brutes en **Bronze**, les contrôler avec Great Expectations à l’entrée de **Silver**, puis publier en **Gold** les agrégats, indicateurs et variables pour le ML. Le lakehouse repose sur Delta Lake ou Iceberg.
- **Analyse et prédiction.** Exposer un cube analytique avec Spark SQL ou un équivalent. Construire des variables métier, puis entraîner et évaluer au moins un modèle Spark MLlib.
- **Orchestration et restitution.** Orchestrer la chaîne dans un DAG Airflow, suivre les expériences avec MLflow, présenter les indicateurs dans Superset ou un équivalent et assurer le monitoring temps réel dans Grafana.
- **Gouvernance.** Mettre en place un catalogue de métadonnées, des mesures de sécurité et les dispositions RGPD adaptées aux données utilisées.

Le choix d’architecture change ce qu’il faut prouver. En **Lambda**, la démo doit montrer les chemins batch et temps réel et leur réconciliation dans Gold. En **Kappa**, elle doit montrer le rejeu des événements Kafka après un changement de logique. Le cahier demande aussi une dimension batch pour valider le sujet. Si le trinôme envisage Kappa, il faudra confirmer si le rejeu de l’historique répond à cette exigence.

### Validation du sujet et livrables

Avant le développement, le trinôme soumet une **fiche d’une page** avec le problème métier, les sources et leur volumétrie, le choix d’architecture justifié, la question analytique ou prédictive, les indicateurs, les mesures RGPD, la stack envisagée et la répartition des rôles. Le sujet doit se distinguer de ceux des autres groupes et rester faisable en local avec Docker Compose, avec des données réelles ou réalistes d’un volume qui justifie le traitement distribué.

Les trois rôles couvrent **ingestion, lakehouse et qualité**, **analytics et ML**, puis **orchestration, visualisation et gouvernance**. Les livrables finaux sont le dépôt Git avec README, Docker Compose et données ou générateur, le rapport technique de **15 à 20 pages** avec schéma d’architecture, le support de **10 à 15 diapositives**, la démo en direct et la fiche de contribution individuelle.

## Organisation du projet

Le [dossier de conception](conception.md) décrit les chemins batch et temps réel. La [planche des schémas](diagrammes/index.html) s’ouvre dans un navigateur.

| Dossier | Contenu prévu |
|---|---|
| `src/simulation/` | Génération de l’historique Parquet et de la télémétrie en direct |
| `src/ingestion/` | Ingestion des fichiers et configuration Debezium/Kafka |
| `src/lakehouse/` et `src/quality/` | Traitements Spark des couches Bronze, Silver et Gold, et contrôles Great Expectations |
| `src/analytics/` et `src/ml/` | Cube Spark SQL, variables, entraînement et évaluation du modèle |
| `airflow/dags/` et `infra/` | Orchestration et configuration des services Docker Compose |
| `dashboards/` et `governance/` | Tableaux Grafana et Superset, catalogue et règles d’accès |
| `data/` et `tests/` | Données locales générées et futurs tests de la chaîne |
