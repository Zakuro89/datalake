Notre projet Datalake sert à implémenter un pipeline de données en utilisant la bibliothèque pySpark. Un environnement virtuel a été mis en place afin d'éviter d'installer les dépendances nécessaires au global sur la machine.

## Le répertoire est organisé ainsi:

- Un dossier ".venv/" contenant l'environnement de travail (isolement + reproductible)
- Un dossier "config/" qui centralise les paramètres de spark et les variables d'environnement.
- Un dossier "Data/" qui contiendra les dossiers "raw" (données brutes), stagging (données en transit pour le nettoyage), curated (données propres prêtes à être visualisées et analysées).
- Un dossier "notebooks/" dans lequel seront rangé les fichiers ipynb exécutables.
- Un dossier "src" contenant le dichier spark_session avec de la logique métier (importée dans les ipynb)

## Ce qui devrait théoriquement se passer lorsque l'on fait de l'exploitation de data:

-Extraction de la donnée
-Import de la donnée
-Analyse de la donnée : statistiques, pré visualisations
-Nettoyage (suppression des NA, valeurs incohérentes, doublons, etc)

Les données "migrent" au fur et à mesure de raw a stagging pour finir dans curated, leur état final. La qualité de ces données suit la règle des 7V: volume, vitesse, variété, véracité, valeur, visualisation, variabilité.

A partir de cette étape, ces données peuvent être visualisées (powerBI par exemple) afin de tenir un tableau de bord, pour une visualisation rapide, claire et complète de la donnée (cohérence des couleurs sur les graphiques/cartes, importance de l'information, utilité, etc...)

Cela permet de tenir une bonne conduite de projet. Le pipeline complet permet d'automatiser le processus afin que des données sources brutes fournissent des informations claires et propres.

## Les limites du projet:

Le projet ne fonctionne pas.En effet, la génération par IA de ce projet pose plusieurs problèmes (variables systèmes, chemins d'accès, compatibilité OS). Les fichiers à lire n'existent pas (client?) et un problème de JAVA malgré 6 heures de tentatives fait qu'il est impossible d'exécuter le code. Google Collab n'est pas davantage efficace, puisque si les problèmes JAVA n'existent pas, les autres demeurent.

### La théorie de la "pratique" - par chatGPT

## 📘 Data Lake Notebooks Overview

Ce dépôt contient deux notebooks PySpark qui explorent et transforment les données selon l’architecture **Medallion (Bronze → Silver → Gold)**.

---

### 1️⃣ Notebook : Exploration des Données (`Exploration.ipynb`)

**Objectif** : découvrir et analyser les données brutes présentes dans le Data Lake.

**Étapes principales** :

1. **Création de la session Spark**

   - Initialisation d’une session Spark configurée pour le projet
   - Niveau de log réglé sur `WARN`

2. **Exploration des sources**

   - Lecture des fichiers :
     - Clients (`clients.csv`)
     - Produits (`produits.csv`)
     - Commandes (`commandes.json`)
   - Transformation JSON : extraction des commandes imbriquées avec `explode`

3. **Statistiques descriptives**

   - `describe()` sur les produits
   - Comptage et visualisation des distributions par catégorie, ville ou statut

4. **Qualité des données**

   - Vérification des valeurs nulles par colonne
   - Comptage des doublons pour chaque table (`clients`, `produits`, `commandes`)

5. **Fermeture de la session Spark**
   - Libération propre des ressources

**Résultat attendu** :

- Aperçu et statistiques de toutes les tables brutes
- Identification des données manquantes ou dupliquées

---

### 2️⃣ Notebook : Pipeline Bronze → Silver → Gold (`Pipeline.ipynb`)

**Objectif** : mettre en place le pipeline **Medallion** pour transformer les données brutes en datasets prêts pour l’analyse business.

**Étapes principales** :

#### 🥉 Étape 1 : Ingestion vers Bronze

- Chargement des fichiers source (CSV et JSON) tels quels
- Ajout de métadonnées :
  - `_source_file`, `_ingestion_timestamp`, `_source_type`
- Écriture des tables brutes en **Parquet** dans la couche Bronze

#### 🥈 Étape 2 : Transformation Bronze → Silver

- Nettoyage et standardisation :
  - Noms/prénoms en majuscules, emails en minuscules
  - Suppression des doublons
  - Correction des valeurs négatives (prix, stock, montant total)
- Ajout de la colonne `_silver_timestamp`
- Écriture des tables transformées dans la couche Silver

#### 🥇 Étape 3 : Agrégation Silver → Gold

- Création de tables agrégées pour l’analyse :
  - **Ventes par client** : nombre de commandes, total achats, panier moyen, première/dernière commande
  - **KPIs mensuels** : chiffre d’affaires, panier moyen, nombre de commandes, articles vendus
- Ajout de la colonne `_gold_timestamp`
- Écriture des tables agrégées dans la couche Gold

#### 🔚 Fermeture de la session Spark

- Session arrêtée proprement à la fin du pipeline

**Résultat attendu** :

- **Bronze** : données brutes avec métadonnées
- **Silver** : données nettoyées et standardisées
- **Gold** : données agrégées pour l’analyse
