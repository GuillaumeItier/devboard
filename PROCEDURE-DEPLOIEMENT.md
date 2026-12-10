# Procédure de déploiement - DevBoard

## 1. Objet et périmètre
* **Application :** DevBoard (application de gestion de tâches).
* **Composants :**
  * **Front (`devboard-front`) :** interface Vue 3 servie par Nginx.
  * **API (`devboard-api`) :** serveur Node.js.
* **Auteur :** Guillaume Itier  
* **Date :** 10/12/2026

## 2. Environnements
* **Staging (test) :** tourne sur la VM Debian avec Docker Compose (`http://localhost:8080`). Il se met à jour automatiquement à chaque fusion sur `main` (version `sha-...`). Les tâches sont conservées grâce au volume Docker.
* **Production :** tourne sur Render (`https://devboard-front-1st0.onrender.com/`). Il se met à jour lorsqu'on publie un tag de version (`vX.Y.Z`) et qu'on approuve le déploiement.
* **Différence connue :** sur l'offre gratuite de Render, le disque n'est pas persistant (les tâches créées disparaissent à chaque redéploiement) et le site se met en veille après 15 minutes d'inactivité (il faut attendre environ 1 minute au premier chargement).

## 3. Prérequis
* Avoir les droits d'accès au dépôt GitHub `GuillaumeItier/devboard` et être configuré comme *Required reviewer* sur l'environnement `production`.
* La VM Debian doit être allumée et le runner GitHub doit être en ligne (statut `Idle`).
* Les deux images Docker (`devboard-api` et `devboard-front`) doivent être en visibilité `Public` dans GitHub Packages.
* **Secrets et variables dans GitHub** (*Settings -> Environments -> production*) :
  * `RENDER_DEPLOY_HOOK_API` (secret) : URL secrète pour déclencher le déploiement de l'API sur Render.
  * `RENDER_DEPLOY_HOOK_FRONT` (secret) : URL secrète pour déclencher le déploiement du front sur Render.
  * `PROD_URL` (variable) : URL publique du front en production (sans `/` à la fin).

## 4. Procédure standard

### Déployer en staging
1. Créer une branche, faire les modifications et ouvrir une pull request vers `main`.
2. Attendre que les tests soient verts et fusionner la pull request.
3. GitHub Actions construit la nouvelle image et met à jour la VM Debian automatiquement.

### Déployer en production (exemple avec la version `1.3.0`)
1. Se placer sur `main` et récupérer les dernières modifications :
   ```bash
   git switch main
   git pull
   ```
2. Créer et pousser le tag de version :
   ```bash
   git tag -a v1.3.0 -m "Version 1.3.0"
   git push origin v1.3.0
   ```
3. Sur GitHub, ouvrir l'onglet **Actions**, cliquer sur le workflow **Livraison** en cours.
4. Cliquer sur **Review deployments**, cocher **production**, puis valider avec **Approve and deploy**.

## 5. Vérifications
Après chaque déploiement, vérifier les points suivants :
1. Ouvrir `https://devboard-front-1st0.onrender.com/api/health` : la page doit afficher `"status":"ok"` et la bonne version (`sha-...` ou `1.3.0`).
2. Ouvrir la page d'accueil et vérifier que le numéro de version en pied de page correspond.
3. Tester rapidement l'application : ajouter une tâche, la cocher, recharger la page, puis la supprimer.

## 6. Retour arrière (Rollback)

### En production (exemple : revenir de `1.3.0` à `1.2.1`)
1. Aller sur GitHub dans **Actions -> Livraison**.
2. Cliquer sur **Run workflow**, saisir `1.2.1` et lancer.
3. Cliquer sur **Review deployments**, cocher **production** et approuver.
4. Render redéploie l'image `1.2.1` déjà existante sur GHCR en une trentaine de secondes.

### En staging
1. Créer une nouvelle branche et annuler le commit défectueux avec `git revert <id_du_commit>`.
2. Pousser la branche, ouvrir une pull request et fusionner sur `main` pour redéployer la version corrigée.

### Limites du retour arrière
* Il n'est pas possible de revenir sur la version `1.0.0` en production, car son serveur Nginx écoute sur le port `80` au lieu du port `10000` attendu par Render.
* Le retour arrière restaure uniquement le code de l'application, pas les données si le format de stockage a été modifié entre deux versions.

## 7. En cas d'incident
* **Échec des tests ou du pipeline (CI / Livraison) :** GitHub -> onglet **Actions** -> ouvrir le workflow en rouge (CI pour les tests/lint/Cypress, ou Livraison pour le build/scan Trivy/déploiement) et lire l'étape en erreur.
* **Logs de production :** tableau de bord **Render** -> sélectionner `devboard-api` ou `devboard-front` -> onglet **Logs**.
* **Logs de staging :** se connecter en SSH sur la VM Debian et lancer `docker compose -f docker-compose.staging.yml logs`.
* **Personne à prévenir :** Guillaume Itier
