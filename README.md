# NosCités — Architecture MongoDB : Haute Disponibilité & Sharding par Zones

Ce dépôt contient l'infrastructure MongoDB conçue pour le cas métier **NosCités**, répondant aux exigences de haute disponibilité applicative, de scalabilité horizontale et de confinement territorial strict des données (Paris et Lyon).

---

## 1. Topologie de l'Architecture

### Environnement Haute Disponibilité (`rs0`)
- **Noeud 1 (Primary)** : `localhost:27018` — Écritures et réplication continue
- **Noeud 2 (Secondary)** : `localhost:27019` — Réplication asynchrone de l'oplog
- **Noeud 3 (Arbiter)** : `localhost:27020` — Quorum et arbitrage d'élection (aucun stockage de données métier)
- **Mécanisme validé** : Basculement automatique (*failover*) défensif vers le port `27019` lors de l'arrêt forcé du primaire, avec réintégration transparente sans perte de données.

### Environnement Shardé Multi-Zones (`cluster`)
- **Config Database (`csrs`)** : `localhost:27021` (Replica Set stockant métadonnées et routage de chunks)
- **Shard Paris (`rs_paris`)** : `localhost:27022` — Taggé `ZONE_PARIS`
- **Shard Lyon (`rs_lyon`)** : `localhost:27023` — Taggé `ZONE_LYON`
- **Routeur Stateless (`mongos`)** : `localhost:27024` — Point d'accès unique transparent
- **Clé de Sharding Composite** : `{ city: 1, _id: 1 }` (orientation géographique stricte par `city` et cardinalité granulaire par `_id`)

> **Note d'architecture (Banc de démonstration local)** :
> Sur une machine unique, `csrs`, `rs_paris` et `rs_lyon` sont instanciés sous forme de Replica Sets mono-noeuds afin d'optimiser l'empreinte mémoire tout en validant rigoureusement les protocoles de sharding par zone. La haute disponibilité multi-noeuds avec quorum et élection automatique est démontrée séparément sur `rs0`.

---

## 2. Structure du Dépôt

```text
noscites-mongodb-sharding-ha/
├── scripts/
│   ├── 01_start_rs0.ps1                 # Lancement direct des 3 mongod rs0
│   ├── 02_init_rs0.js                   # Initialisation du quorum rs0
│   ├── 03_test_failover.ps1             # Simulation automatisée et défensive du failover
│   ├── 04_start_sharding_cluster.ps1    # Orchestration avec readiness polling (csrs -> shards -> mongos)
│   ├── 05_setup_zones.js                # Configuration du sharding et des tags de zone
│   ├── 06_import_listings.bat           # Ingestion batch unifiée avec vidage ciblé (sans destruction des zones)
│   └── 07_verify_distribution.js        # Audit strict d'étanchéité physique et volumétrique
├── data/
│   └── listings_all.csv                 # Dataset unifié (105 858 lignes, ignoré par Git)
├── fusion_villes.py                     # Pipeline Python de fusion défensive des CSV sources
├── analyse_stats.py                     # Statistiques descriptives Polars sur le cluster (port 27024)
├── requirements.txt                     # Dépendances Python verrouillées
├── .gitignore
└── README.md
```

---

## 3. Prérequis et Préparation des Données

- **Système d'exploitation** : Windows 10/11 avec PowerShell 5.1+
- **SGBD** : MongoDB Server 7.x ou 8.x (`mongod`, `mongos`, `mongosh`, `mongoimport`)
- **Python** : Python 3.10+

### Installation de l'environnement Python

```powershell
pip install -r requirements.txt
```

### Jeux de données sources (Annonces géolocalisées Paris & Lyon)

Les exports bruts volumineux (référentiels publics *Inside Airbnb* pour Paris et Lyon) sont exclus du versionnement Git via `.gitignore`. Placez les deux fichiers sources dans le répertoire local `data/` avant l'unification :
- `data/listings_Paris.csv` (`95 885` annonces)
- `data/listings_Lyon.csv` (`9 973` annonces)

Le script `python fusion_villes.py` contrôle les schémas, injecte la clé territoriale `city` et génère automatiquement `data/listings_all.csv` (`105 858` lignes), consommé ensuite par `06_import_listings.bat`.

---

## 4. Procédure d'Exécution Pas-à-Pas

### A. Validation de la Haute Disponibilité (`rs0`)

#### 1. Démarrer les 3 démons `mongod`
```powershell
.\scripts\01_start_rs0.ps1
```

#### 2. Initialiser le Replica Set
```powershell
mongosh "mongodb://localhost:27018" --file .\scripts\02_init_rs0.js
```

#### 3. Contrôler le quorum initial
```powershell
mongosh "mongodb://localhost:27018" --eval "rs.status().members.map(m => ({ host: m.name, state: m.stateStr }))"
```

#### 4. Lancer le test de failover automatisé (arrêt 27018 -> élection 27019)
```powershell
.\scripts\03_test_failover.ps1
```

#### 5. Arrêter les processus `rs0`
```powershell
Get-CimInstance Win32_Process -Filter "Name = 'mongod.exe' OR Name = 'mongos.exe'" | Where-Object { $_.CommandLine -like "*C:\data\*" } | ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }
```

---

### B. Déploiement du Cluster Shardé, Ingestion & Traitements

#### 1. Démarrer et initialiser le cluster dans l'ordre strict
```powershell
.\scripts\04_start_sharding_cluster.ps1
```

#### 2. Configurer le sharding et les plages de zones sur `mongos`
```powershell
mongosh "mongodb://localhost:27024" --file .\scripts\05_setup_zones.js
```

#### 3. Préparer les données et lancer l'ingestion batch
```powershell
python fusion_villes.py
.\scripts\06_import_listings.bat
```

#### 4. Exécuter l'audit de distribution et d'étanchéité géographique
```powershell
mongosh "mongodb://localhost:27024" --file .\scripts\07_verify_distribution.js
```

#### 5. Exécuter l'analyse statistique Polars sur `mongos` (port 27024)
```powershell
python analyse_stats.py
```

---

## 5. Preuves d'Audit : Étanchéité Territoriale

Sortie de l'audit `07_verify_distribution.js` sur `mongos:27024` :

```text
=======================================================
          AUDIT DE DISTRIBUTION DES SHARDS
=======================================================
[OK] Collection shardée détectée : clé = {"city":1,"_id":1}

--- SHARD : rs_paris ---
  Documents : 95 885
  Taille    : 327.44 Mo

--- SHARD : rs_lyon ---
  Documents : 9 973
  Taille    : 33.24 Mo

=======================================================
          RÉPARTITION MÉTIER GLOBALE PAR VILLE
=======================================================
[
  { _id: 'Paris', total: 95885 },
  { _id: 'Lyon',  total: 9973  }
]

=======================================================
       VÉRIFICATION PHYSIQUE DE L'ISOLATION PAR SHARD
=======================================================
[OK] Étanchéité physique validée : rs_paris (95885 documents Paris) | rs_lyon (9973 documents Lyon).
[OK] Validation de l'isolation géographique et de l'intégrité volumétrique terminée avec succès.
```

---

## 6. Arrêt et Nettoyage des Processus Locaux

```powershell
Get-CimInstance Win32_Process -Filter "Name = 'mongod.exe' OR Name = 'mongos.exe'" | Where-Object { $_.CommandLine -like "*C:\data\sharding*" } | ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }
```
