# Projet DevOps — API de gestion de tâches

![CI/CD](https://github.com/souhi-sudo/devops-projet/actions/workflows/ci-cd.yml/badge.svg)

**Réalisé par : Souhila BOUAZIZ**  
**Formation : Mastère 2 Systèmes, Réseaux, Cloud et Sécurité — HITEMA**  
**Projet réalisé individuellement**

## 1. Présentation du projet

Ce projet consiste à mettre en place un pipeline CI/CD complet pour une API de gestion de tâches développée avec Node.js et Express.

L'objectif est d'automatiser les vérifications du code, les tests, les déploiements en staging et en production, la création des releases ainsi que la restauration d'une version stable en cas d'incident.

## 2. Technologies utilisées

- Git et GitHub : gestion du code source et des versions.
- GitHub Actions : automatisation du pipeline CI/CD.
- GitHub Codespaces : environnement de travail et de déploiement.
- Runner self-hosted : exécution des déploiements.
- Node.js 22 et 24 : environnement d'exécution.
- Express : framework de développement de l'API.
- ESLint : vérification de la qualité du code.
- Node Test Runner : tests automatisés et couverture du code.
- Dependabot : mises à jour automatiques des dépendances.

## 3. Démarrage de l'application

Prérequis : Node.js 22 ou supérieur et npm.

```bash
npm ci
npm run lint
npm test
npm run test:coverage
npm start
```

L'application est accessible localement sur :

http://localhost:3000

## 4. Architecture du pipeline CI/CD

Le pipeline est défini dans le fichier :

`.github/workflows/ci-cd.yml`

Il se déclenche automatiquement lors :

- De l'ouverture ou de la mise à jour d'une pull request vers main.
- D'un push sur main, notamment après la fusion d'une pull request.

### Schéma du pipeline

```mermaid
flowchart TD
    A[Pull Request] --> B[CI Node.js 22 et 24]
    B --> C[Approbation et fusion]
    C --> D[Branche main]
    D --> E[CI Node.js 22 et 24]
    E --> F[Creation de l artefact]
    F --> G[Deploiement staging]
    G --> H[Test de fumee fonctionnel]
    H --> I[Approbation manuelle]
    I --> J[Deploiement production]
    J --> K[Test de fumee production]
    K --> L[Creation automatique de la release]
```

### Job 1 — Intégration continue (CI)

Exécuté sur un runner GitHub ubuntu-latest.

- Récupération du code source.
- Installation de Node.js avec une matrice de versions 22 et 24.
- Installation des dépendances avec npm ci.
- Vérification du code avec ESLint.
- Exécution des tests automatisés.
- Vérification du seuil minimal de couverture de 80 %.
- Création de l'archive app.zip avec Node.js 24.
- Publication de l'artefact de déploiement.

### Job 2 — Déploiement en staging

Exécuté sur le runner self-hosted après la réussite de la CI sur main.

- Téléchargement de l'artefact.
- Arrêt de l'ancienne instance.
- Installation de la nouvelle version.
- Démarrage de l'application sur le port 3001.
- Vérification de la disponibilité de l'API.
- Vérification du commit déployé.
- Création et lecture d'une tâche lors du test de fumée fonctionnel.

### Job 3 — Déploiement en production

Le déploiement en production nécessite :

- La réussite de la CI.
- La réussite du déploiement en staging.
- La réussite du test de fumée fonctionnel.
- Une approbation manuelle du déploiement.

L'application est ensuite déployée sur le port 3002.

Un test de fumée vérifie la disponibilité de l'API et la version réellement déployée.

### Job 4 — Création automatique des releases

Après chaque déploiement réussi en production :

- Création d'un tag au format v1.0.X.
- Association du tag au commit déployé.
- Génération automatique des notes de release.
- Publication de la release GitHub.
- Prévention des doublons en cas de relance du pipeline.

## 5. Environnements de déploiement

| Environnement | Port | Déploiement |
| --- | --- | --- |
| Local | 3000 | Manuel |
| Staging | 3001 | Automatique après réussite de la CI sur main |
| Production | 3002 | Après validation du staging et approbation manuelle |

Répertoires de déploiement :

- Staging : `/tmp/devops-projet/staging`
- Production : `/tmp/devops-projet/production`

Les environnements de staging et de production sont hébergés dans GitHub Codespaces à l'aide d'un runner self-hosted.

## 6. Protection de la branche main

La branche main est protégée par des règles GitHub.

- Les modifications passent par des pull requests.
- Une approbation est obligatoire avant la fusion.
- Les contrôles CI avec Node.js 22 et 24 doivent réussir.
- Une pull request dont les contrôles échouent ne peut pas être fusionnée dans le cadre du processus normal.
- Le déploiement en production nécessite une approbation manuelle.

Chaque mission et chaque livraison est suivie à travers des issues, des branches dédiées et des pull requests.

## 7. Routes de l'API

| Méthode et route | Description | Codes HTTP |
| --- | --- | --- |
| GET / | Message et version déployée | 200 |
| GET /health | État de l'application | 200 |
| GET /tasks | Liste des tâches | 200 |
| GET /tasks?done=true | Liste des tâches terminées | 200 |
| GET /tasks?done=false | Liste des tâches restantes | 200 |
| POST /tasks | Création d'une tâche | 201, 400 |
| GET /tasks/:id | Consultation d'une tâche | 200, 404 |
| PATCH /tasks/:id | Modification de l'état d'une tâche | 200, 400, 404 |
| DELETE /tasks/:id | Suppression d'une tâche | 204, 404 |
| GET /stats | Statistiques des tâches | 200 |

Les priorités disponibles sont :

- basse
- normale (valeur par défaut)
- haute

Les tâches sont stockées en mémoire et sont réinitialisées à chaque redémarrage de l'application.

La version affichée par GET / correspond à la variable d'environnement APP_VERSION.

## 8. Livraisons fonctionnelles

| Livraison | Description |
| --- | --- |
| L1 | Filtrage des tâches terminées ou restantes |
| L2 | Ajout de la route GET /stats |
| L3 | Ajout des priorités des tâches |
| L4 | Mise en cache des statistiques ayant provoqué un incident |
| L5 | Ajout d'un test automatisé de non-régression |

La modification introduite par L4 a été annulée afin de rétablir le fonctionnement correct des statistiques.

## 9. Gestion des incidents et rollback

Un incident a été volontairement introduit lors de la livraison L4.

### Incident constaté

La mise en cache des statistiques empêchait leur actualisation après la création d'une nouvelle tâche.

La route GET /stats retournait des valeurs obsolètes malgré la réussite du pipeline CI/CD.

### Restauration de la production

Un workflow dédié a été créé dans :

`.github/workflows/rollback.yml`

Procédure de rollback :

1. Accéder à GitHub Actions.
2. Sélectionner le workflow Rollback production.
3. Cliquer sur Run workflow.
4. Sélectionner la branche main.
5. Renseigner le tag de la dernière release stable.
6. Lancer le workflow.
7. Approuver le déploiement en production.
8. Vérifier la version déployée et le fonctionnement de l'API.

Le workflow récupère le code de la release sélectionnée, construit un artefact et redéploie cette version sur le port 3002.

### Résultats du rollback

- Workflow de rollback exécuté avec succès en 49 secondes.
- Restauration du commit stable 3aa817c.
- Vérification de la version déployée.
- Création d'une tâche après restauration.
- Actualisation correcte des statistiques.

### Correction définitive

Un git revert de la livraison L4 a permis de supprimer le code défectueux de la branche main.

La livraison L5 ajoute un test de non-régression vérifiant que le total des tâches augmente après chaque création.

Le test a été exécuté avec et sans le code défectueux afin de démontrer son efficacité.

L'incident a été documenté dans l'issue GitHub #32.

## 10. Tests et qualité du code

Les vérifications réalisées après L5 donnent les résultats suivants :

| Indicateur | Résultat |
| --- | --- |
| Tests automatisés | 18 |
| Tests réussis | 18 |
| Tests échoués | 0 |
| Couverture minimale exigée | 80 % |
| Couverture des lignes | 100 % |
| Couverture des branches | 100 % |
| Couverture des fonctions | 100 % |
| ESLint | Succès |

Le test de non-régression échoue lorsque le code défectueux de L4 est réintroduit et réussit lorsque celui-ci est retiré.

## 11. Maintenance automatique

Dependabot est configuré dans :

`.github/dependabot.yml`

Il permet de surveiller les dépendances npm et les versions des GitHub Actions.

Les propositions de mises à jour sont créées sous forme de pull requests et soumises aux contrôles CI avant leur fusion.

## 12. Exemples de vérification en production

Les commandes suivantes sont à exécuter dans le terminal du Codespace.

### Vérifier la disponibilité

```bash
curl -s localhost:3002/health
```

### Vérifier la version déployée

```bash
curl -s localhost:3002/
```

### Créer une tâche

```bash
curl -s -X POST localhost:3002/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title":"Préparer la démonstration","priority":"haute"}'
```

### Consulter les tâches

```bash
curl -s localhost:3002/tasks
```

### Filtrer les tâches restantes

```bash
curl -s "localhost:3002/tasks?done=false"
```

### Consulter les statistiques

```bash
curl -s localhost:3002/stats
```

## 13. Conclusion

Ce projet a permis de mettre en pratique les principes DevOps à travers un pipeline CI/CD complet, intégrant les tests automatisés, la protection du code source, les déploiements contrôlés, la gestion des versions et la restauration de la production en cas d'incident.

L'incident introduit par L4 a également démontré l'importance des tests fonctionnels, du rollback, de la traçabilité des versions et des tests de non-régression.

## Auteur

Souhila BOUAZIZ — HITEMA  
Mastère 2 Systèmes, Réseaux, Cloud et Sécurité