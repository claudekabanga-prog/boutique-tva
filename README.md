# Boutique TVA

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-conteneur-2496ED?logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?logo=jenkins&logoColor=white)
[![GitHub](https://img.shields.io/badge/GitHub-d%C3%A9p%C3%B4t-181717?logo=github&logoColor=white)](https://github.com/claudekabanga-prog/boutique-tva)
[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-ckabanga%2Fboutique--tva-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/ckabanga/boutique-tva)

Calculateur de prix pour une petite boutique en ligne : prix TTC, remises et totaux.

Projet final CI/CD avec Jenkins et Docker (Horizon School of Digital Technologies).

## 1. Scénario

Une petite boutique en ligne calcule les prix TTC, les remises et les totaux de ses clients.
Une erreur de calcul fait perdre de l'argent ou fausse les factures.
Chaque changement doit donc être testé automatiquement, puis ne passer en production qu'après approbation.

## 2. Pipeline

Le `Jenkinsfile` à la racine est lu depuis Git (*Pipeline script from SCM*).

```mermaid
flowchart TD
    A["Code sur GitHub"] --> B["Build"]
    B --> C["Tests unitaires"]
    B --> D["Tests HTTP"]
    C --> E{"Tests réussis ?"}
    D --> E
    E -->|non| X["Build instable : rien n'est déployé"]
    E -->|oui| F["Artefacts"]
    F --> G["Image Docker 1.0.N"]
    G --> H["Push Docker Hub"]
    H --> I["Staging 8081 + smoke test"]
    I --> J{"Approbation"}
    J -->|Deployer| K["Production 8082 + smoke test"]
```

| Paramètre | Valeurs | Rôle |
|---|---|---|
| `DEPLOY_ENV` | `staging`, `production`, `none` | Jusqu'où déployer |
| `PUSH_IMAGE` | coché par défaut | Pousser l'image sur Docker Hub |

À la fin de chaque build : e-mail de notification (Mailpit) et nettoyage de l'espace de travail (`cleanWs()`).

## 3. Adresses de l'application

| Adresse | Réponse | Exemple |
|---|---|---|
| `/` | Version de l'application | `Boutique TVA 1.0.7 is running` |
| `/health` | État du service | `OK` |
| `/ttc/{ht}/{taux}` | Prix TTC | `/ttc/100/18` renvoie `118.00` |
| `/remise/{prix}/{pourcent}` | Prix après remise | `/remise/200/10` renvoie `180.00` |
| `/total/{prix}/{quantite}` | Total de la commande | `/total/25/4` renvoie `100.00` |

Valeur invalide : `400`. Adresse inconnue : `404`.

## 4. Lancer et tester

Prérequis : JDK 21.

```bash
javac -d build/classes src/*.java test/*.java
java -cp build/classes PrixTest
java -cp build/classes ServerTest
java -cp build/classes PrixServer 8090
```

- `PrixTest` : 7 tests unitaires (logique de calcul)
- `ServerTest` : 5 tests HTTP (serveur sur le port 18090)

Une fois le serveur lancé : <http://localhost:8090/health>

## 5. Docker et environnements

Image publique : [`ckabanga/boutique-tva`](https://hub.docker.com/r/ckabanga/boutique-tva)

```bash
docker run -d -p 8083:8080 ckabanga/boutique-tva:1.0.7
```

Les images sont taguées `1.0.N` (N = numéro de build Jenkins), jamais `latest`.

| Environnement | Port | Conteneur |
|---|---|---|
| Staging | 8081 | `boutique-staging` |
| Production | 8082 | `boutique-prod` |

## 6. BONUS

| Bonus | Problème résolu |
|---|---|
| `HEALTHCHECK` dans le Dockerfile | Un conteneur démarré mais qui ne répond plus est signalé `unhealthy` |
| Timeouts (60 min au total, 30 min pour l'approbation) | Un build bloqué ou oublié n'attend pas indéfiniment |
| `retry(3)` sur le push Docker Hub | Une coupure réseau passagère ne fait pas échouer le build |
| Gestion `unstable` | Un test en échec donne un build jaune, et rien n'est construit ni déployé |
| Archivage des rapports de tests avec fingerprint | Les résultats d'un build réussi restent consultables et traçables |

## 7. Structure du projet

```
boutique-tva/
├── src/
│   ├── Prix.java          logique de calcul
│   └── PrixServer.java    serveur HTTP (classe principale)
├── test/
│   ├── PrixTest.java      tests unitaires
│   └── ServerTest.java    tests HTTP
├── screenshots/           captures du pipeline
├── Dockerfile             image de l'application
├── Jenkinsfile            pipeline CI/CD
└── README.md              ce document
```

Captures d'écran : [dossier screenshots](screenshots/)

## 8. Équipe et avancement

| Personne | Compte GitHub | Semaines |
|---|---|---|
| Claude Kabanga | `claudekabanga-prog` | 1, 2 et 4 |
| Rihem | `rihemmajdoub-creator` | 3 |

### Semaine 1 : idée et application (Claude)

- [x] Application Java : calculs TTC, remise, total
- [x] Serveur HTTP avec `/health` qui répond `OK`
- [x] Dépôt GitHub public et README avec le scénario
- [x] Binôme ajouté en collaboratrice
- [x] Idée et scénario validés par l'enseignant

### Semaine 2 : tests et image (Claude)

- [x] 7 tests unitaires et 5 tests HTTP
- [x] `docker build` et `docker run` à la main

### Semaine 3 : pipeline CI, fonctionnalités 1 à 8 (Rihem)

- [x] Jenkinsfile dans Git
- [x] Build et tests en parallèle
- [x] Rapports JUnit
- [x] Paramètres `DEPLOY_ENV` et `PUSH_IMAGE`
- [x] Artefacts avec fingerprint
- [x] Image Docker `1.0.N` et push sur Docker Hub

### Semaine 4 : livraison continue, fonctionnalités 9 à 12 (Claude)

- [x] Staging sur le port 8081 avec smoke test
- [x] Production sur le port 8082 après approbation
- [x] E-mails de notification (Mailpit)
- [x] `cleanWs()` en fin de build

## 9. Sources

Code, tests, Dockerfile et Jenkinsfile écrits pour ce projet.
Aucun code externe réutilisé.
