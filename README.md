# 🛒 Boutique TVA

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Conteneur-2496ED?logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?logo=jenkins&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-D%C3%A9p%C3%B4t-181717?logo=github&logoColor=white)
![Docker Hub](https://img.shields.io/badge/Docker%20Hub-ckabanga%2Fboutique--tva-2496ED?logo=docker&logoColor=white)

Calculateur de prix pour une petite boutique en ligne : prix TTC, remises et totaux.
Projet final CI/CD avec Jenkins et Docker (Horizon School of Digital Technologies).

## 🎯 Scénario

Une petite boutique en ligne calcule les prix TTC, les remises et les totaux de ses clients.
Une erreur de calcul fait perdre de l'argent ou fausse les factures.
Chaque changement doit donc être testé automatiquement,
puis ne passer en production qu'après approbation.

---

## 👥 1. Équipe et suivi par semaine

| Personne | Compte GitHub | Rôle |
|---|---|---|
| Claude Kabanga | [claudekabanga-prog](https://github.com/claudekabanga-prog) | Application, tests, Docker, pipeline CD (semaine 4) |
| Rihem | [rihemmajdoub-creator](https://github.com/rihemmajdoub-creator) | Pipeline CI (semaine 3) |

**Où en sommes-nous : semaine 3 (pipeline CI).**

### 📊 Tableau de bord des semaines

### ⏳ Semaine 1 : idée et application (Responsable : Claude)

- [x] Application Java : calculs TTC, remise, total
- [x] Serveur HTTP avec `/health` qui répond `OK`
- [x] Dépôt GitHub public, commits à mon nom
- [x] README avec le scénario
- [x] Première pull request fusionnée
- [x] Binôme ajouté en collaboratrice : Rihem (`rihemmajdoub-creator`)
- [ ] Idée et scénario validés par l'enseignant

### ✅ Semaine 2 : tests et image (Responsable : Claude)

- [x] 7 tests unitaires qui passent (`PrixTest`)
- [x] 5 tests HTTP qui passent (`ServerTest`)
- [x] `docker build` et `docker run` à la main

### ⏳ Semaine 3 : pipeline CI, fonctionnalités 1 à 8 (Responsable : Rihem)

- [ ] Jenkinsfile dans Git, job « Pipeline script from SCM »
- [ ] Build
- [ ] Tests en parallèle (unitaires et HTTP)
- [ ] Rapports JUnit
- [ ] Paramètres `DEPLOY_ENV` et un second paramètre
- [ ] Artefacts avec fingerprint
- [ ] Image Docker `1.0.N`, seulement si le build est vert
- [ ] Push sur Docker Hub

### ⏳ Semaine 4 : livraison continue, fonctionnalités 9 à 12 (Responsable : Claude)

- [ ] Staging sur le port 8081 avec smoke test
- [ ] Production sur le port 8082 après approbation
- [ ] E-mail de succès et d'échec (Mailpit)
- [ ] `cleanWs()` en fin de run
- [ ] Bonus : scan Trivy, rollback, HEALTHCHECK, pollSCM, timeouts
- [ ] Rapport `report.pdf`, captures d'écran, démo de 5 minutes

---

## ⚙️ 2. Architecture technique

- **Langage** : Java 21, sans framework.
- **Serveur** : serveur HTTP intégré (`com.sun.net.httpserver`). La classe principale est `PrixServer`.
- **Tests** : tests Java écrits pour le projet, avec rapports JUnit XML dans `build/test-results/`.
- **Conteneur** : image Docker basée sur `eclipse-temurin:21-jre`.
- **CI/CD** : Jenkins (Pipeline script from SCM), registre Docker Hub, e-mails via Mailpit.
- **Versions** : les images sont taguées `1.0.N` (N = numéro de build), jamais `latest`.

### Schéma du pipeline

```mermaid
flowchart LR
    A[Push GitHub] --> B[Build]
    B --> C[Tests unitaires]
    B --> D[Tests HTTP]
    C --> E[Package jar]
    D --> E
    E --> F[Image Docker 1.0.N]
    F --> G[Push Docker Hub]
    G --> H[Staging 8081 + smoke test]
    H --> I{Approbation}
    I -->|oui| J[Production 8082]
```

Le `Jenkinsfile` à la racine est lu depuis Git. À chaque fin de run, un e-mail est envoyé,
puis l'espace de travail est nettoyé.

---

## 📁 3. Structure du projet

```
boutique-tva/
├── src/
│   ├── Prix.java          # Logique de calcul : TTC, remise, total
│   └── PrixServer.java    # Serveur HTTP et classe principale
├── test/
│   ├── PrixTest.java      # 7 tests unitaires
│   └── ServerTest.java    # 5 tests HTTP (port 18090)
├── Dockerfile             # Image de l'application
├── Jenkinsfile            # Pipeline CI/CD
├── .gitignore             # Exclut le dossier build/
└── README.md              # Ce document
```

---

## ✨ 4. Fonctionnalités et adresses

- **Prix TTC** à partir d'un prix HT et d'un taux.
- **Remise** en pourcentage, refusée au-dessus de 100 %.
- **Total** d'une commande (prix x quantité).
- **Contrôle d'état** avec `/health`.
- Valeurs négatives refusées : réponse `400`.

| Adresse | Réponse | Exemple |
|---|---|---|
| `/` | Version de l'application | `Boutique TVA 1.0.1 is running` |
| `/health` | État du service | `OK` |
| `/ttc/{ht}/{taux}` | Prix TTC | `/ttc/100/18` renvoie `118.00` |
| `/remise/{prix}/{pourcent}` | Prix après remise | `/remise/200/10` renvoie `180.00` |
| `/total/{prix}/{quantite}` | Total de la commande | `/total/25/4` renvoie `100.00` |

Valeur invalide : `400`. Adresse inconnue : `404`.

---

## 🚀 5. Installation et démarrage local

Prérequis : JDK 21.

```
javac -d build/classes src/*.java test/*.java
java -cp build/classes PrixServer 8090
```

Puis ouvrir http://localhost:8090/health

### Tests

```
java -cp build/classes PrixTest
java -cp build/classes ServerTest
```

### Docker

Image publique : [ckabanga/boutique-tva](https://hub.docker.com/r/ckabanga/boutique-tva)

```
docker run -d -p 8081:8080 -e APP_VERSION=1.0.1 ckabanga/boutique-tva:1.0.1
```

### Environnements

| Environnement | Port |
|---|---|
| Staging | 8081 |
| Production | 8082 |

---

## 📚 6. Sources

Code, tests, Dockerfile et Jenkinsfile écrits pour ce projet.
Aucun code externe réutilisé.
