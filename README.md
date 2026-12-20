# TP 32 — Pipeline CI/CD Jenkins, SonarQube Cloud et Docker Compose

Ce dépôt regroupe quatre microservices Spring Boot et leur déploiement : `car`, `client`, `gateway` et `server_eureka`. Le pipeline Jenkins compile les services, analyse le code sur SonarQube Cloud, puis construit et démarre les conteneurs Docker Compose.

## Architecture

```text
GitHub (main) → Jenkins → Maven (4 services) → SonarQube Cloud → Docker Compose
```

| Dossier | Rôle |
|---|---|
| `car/` | Service voiture |
| `client/` | Service client |
| `gateway/` | Passerelle |
| `server_eureka/` | Serveur Eureka |
| `deploy/` | Configuration Docker Compose |
| `Jenkinsfile` | Pipeline CI/CD Jenkins versionné |

## Prérequis

- JDK 17 et Maven configurés dans Jenkins
- Jenkins avec les plugins Pipeline, Git et SonarQube Scanner
- Docker Desktop démarré et accessible au compte qui exécute le service Jenkins
- Projet SonarQube Cloud importé depuis ce dépôt
- Ngrok pour recevoir les webhooks GitHub depuis l’extérieur du réseau local

## Configuration Jenkins

### Outils Maven

Dans **Administrer Jenkins → Tools**, configurez Maven avec le nom `maven`, utilisé par le Jenkinsfile.

### SonarQube Cloud

1. Créez un token d’analyse dans SonarQube Cloud. Ne le mettez jamais dans Git ni dans le Jenkinsfile.
2. Dans **Administrer Jenkins → Identifiants → System → Identifiants globaux**, ajoutez-le en **Secret text** avec l’ID `sonarcloud-token`.
3. Dans **Administrer Jenkins → System → SonarQube servers**, activez **Environment variables**, puis ajoutez le serveur `SonarCloud` avec l’URL `https://sonarcloud.io` et le credential `sonarcloud-token`.
4. Vérifiez dans le Jenkinsfile les valeurs `SONAR_ORGANIZATION` et `SONAR_PROJECT_KEY`. Elles doivent correspondre aux clés affichées par votre projet SonarCloud.

### Job Pipeline

Créez un job de type **Pipeline** qui cible :

- Dépôt : `https://github.com/LayhiRayan/jenkins.git`
- Branche : `main`
- Script Path : `Jenkinsfile`

Le webhook se configure dans **GitHub → Settings → Webhooks** avec l’URL `https://VOTRE-URL-NGROK/github-webhook/`, le type `application/json` et l’événement **Just the push event**. Cochez aussi **GitHub hook trigger for GITScm polling** dans le job Jenkins.

## Compilation, analyse et déploiement

Le Jenkinsfile exécute les compilations Maven des quatre services, lance l’analyse du module `car` vers le projet SonarCloud, puis exécute `docker compose up -d --build` depuis `deploy/`.

Le fichier `deploy/docker-compose.yml` publie MySQL sur le port hôte `3307` (`3307:3306`). phpMyAdmin communique avec MySQL sur le port Docker interne `3306`.

Les variables nécessaires à la base de données doivent être fournies à Jenkins ou au déploiement. Gardez les mots de passe hors du dépôt et du README.

## Lancement local

Depuis la racine du dépôt, avec Docker Desktop lancé :

```powershell
cd deploy
docker compose up -d --build
docker compose ps
```

Pour arrêter les services :

```powershell
docker compose down
```

## Vérification du pipeline

Dans Jenkins, lancez **Lancer un build** puis ouvrez **Console Output**. Vérifiez les compilations Maven, la mention `ANALYSIS SUCCESSFUL` de SonarCloud et l’état des conteneurs. Le tableau de bord SonarCloud du projet est accessible à l’adresse :

[SonarCloud — LayhiRayan_jenkins](https://sonarcloud.io/dashboard?id=LayhiRayan_jenkins)

## Captures d’écran

### 1. Détails de l’exécution Jenkins

![Capture du TP 32 — 1](https://github.com/user-attachments/assets/389071fa-aac6-4e70-aac2-7bc6866a9627)

### 2. Pipeline Jenkins réussi

![Stages Jenkins du TP 32](https://github.com/user-attachments/assets/2b0c8694-a48a-4884-9018-6c5f0f21d76e)

### 3. Tableau de bord SonarCloud

![Projet car dans SonarCloud](https://github.com/user-attachments/assets/73cf430f-695d-4adf-bbad-0961d4ab6724)

