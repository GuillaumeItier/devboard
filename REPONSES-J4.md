#### Q1. Que contient la configuration générée dans le conteneur, aux lignes listen et proxy_pass ? Pourquoi $proxy_host n'a-t-il pas été remplacé ?

Les lignes contiennent listen 80; et proxy_pass http://api:3000;./
La variable $proxy_host n'a pas été remplacée car elle n'est définie ni dans le Dockerfile, ni dans docker-compose./
Le script de démarrage n'a donc pas reçu l'ordre de la modifier et la laisse intacte pour Nginx.

#### Q2. À quoi servent les valeurs par défaut ajoutées dans le Dockerfile ? Que se passerait-il sans elles dans le job e2e de la CI ?

Les valeurs par défaut servent à faire fonctionner le site tout seul quand on ne lui donne aucune consigne comme en local./ Sans elles, lors des tests automatiques, Nginx se retrouverait avec des trous vides à la place du port et de l'adresse, et il planterait au démarrage./
Ce qui ferai passer les tests au rouge et bloquerais la CI.

#### Q3. Pourquoi faire tourner le runner avec un utilisateur dédié ? Pourquoi cette précaution ne suffit-elle pas, si cet utilisateur appartient au groupe docker ?

 On utilise un utilisateur dédié par sécurité, pour limiter ses droits et éviter qu'il ne puisse modifier tout le système ou lire les fichiers en cas de piratage d'un workflow./
Cependant, comme il fait partie du groupe docker, cette précaution ne suffit pas car contrôler Docker revient presque à avoir les droits administrateur et un code malveillant pourrait lancer un conteneur qui accède à tous les fichiers du serveur.

#### Q4. Votre VM n'est pas joignable depuis Internet, et vous n'avez ouvert aucun port. Comment le runner reçoit-il quand même les jobs à exécuter ?
C'est le runner installé sur la VM qui appelle GitHub régulièrement. Comme c'est la VM qui initie la connexion vers internet et non l'inverse, il n'y a pas besoin d'ouvrir de port entrant sur la VM.


#### Q5. Quelle version affiche le pied de page du staging ? À quel commit correspond-elle (git log --oneline -1 sur main) ?

Le pied de page affiche la version : API version sha-f38a360 qui correspond au dernier commit de fusion .

#### Q6. Après la seconde fusion, les tâches créées avant sont-elles toujours là ? Pourquoi ?

Oui elles sont toujours la parce que elles sont stocké dans un volume persistant sur la machine virtuelle

#### Q7. Pourquoi le job de staging vérifie-t-il la version avec curl, alors que docker compose up --wait a déjà réussi ?

Parce que docker compose up --wait vérifie seulement que les conteneurs sont démarrés, mais pas qu'il s'agit bien de la dernière version. / 
Le test avec curl permet de vérifier que le site est accessible depuis l'extérieur via Nginx pour moi avec le port 8080 et qu'il renvoie bien l'empreinte "sha" du nouveau commit qui vient d'être déployé.


#### Q8. Pourquoi crée-t-on les services avec le tag main, et non avec 1.0.0 ?

Parce que Render pointe toujours vers la même adresse d'image et ne sait pas changer de numéro de version tout seul./
Avec le tag "main" qui est mis à jour automatiquement, il récupère toujours la dernière version sans qu'on ait besoin de modifier les réglages sur Render.

#### Q9. Pourquoi faut-il PORT = 10000 sur les deux services ? Comment le front tient-il compte de cette valeur ?

Render exige par défaut que ses services web utilisent le port 10000. Le front en tient compte grâce au fichier nginx.conf.template .Au démarrage, Nginx remplace automatiquement ${PORT} par 10000 dans sa configuration (listen 10000;).

#### Q10. Les tâches que vous aviez créées en production avant la v1.1.0 sont-elles toujours là ? Pourquoi ? Que faudrait-il à une vraie application pour garder ses données ?

Non elles ont disparu. Contrairement au staging, aucun volume persistant n'est attaché au service sur l'offre gratuite de Render et à chaque redéploiement, l'ancien conteneur est détruit avec ses données et remplacé par un conteneur vierge./
Pour garder ses données, une vraie application doit utiliser un disque persistant ou une base de données externe.


#### Q11. Combien de temps a duré le retour arrière, comparé à la publication de la v1.2.0 ? Pourquoi cette différence ? Pourquoi publier 1.2.1 plutôt que de republier une 1.2.0 corrigée ?

Le déploiement en lui-même met 29 secondes dans les deux cas, mais le retour arrière est plus rapide au total parce que l'étape de création des images est sautée l'image 1.1.0 existe déjà sur GHCR, il n'y a rien à recompiler.
On publie ensuite une 1.2.1 au lieu d'écraser la 1.2.0 parce qu'une version déjà publiée ne doit jamais être modifiée, elle est immuable.


#### Q12. Selon vous, un retour arrière vers la version 1.0.0 fonctionnerait-il ? Justifiez à partir de ce que vous avez modifié en partie 1.

Non revenir sur la version 1.0.0 ne marcherait pas sur Render. Dans la partie 1, on a modifié le front pour qu'il écoute sur la variable ${PORT}. Comme l'image 1.0.0 a été faite avant, son Nginx écoute seulement sur le port 80 et Render n'arriverait pas à la joindre.