#### Q1. Relevez les notes de fiabilité (Reliability), de sécurité (Security) et de maintenabilité (Maintainability) de DevBoard, ainsi que le verdict du quality gate.

Sécurité : note C avec 6 problèmes ouverts\
Fiabilité : note A avec 0 problème, maintenabilité : note A avec 0 problème\
Verdict du quality gate est "Not computed"


#### Q2. Qu'a répondu docker compose exec api whoami ? Pourquoi est-il préférable que l'API ne tourne pas en root ?

 La commande a répondu node. Éviter root limite les dégâts en cas de piratage, un attaquant reste bloqué avec des droits limités.


#### Q3. Que se serait-il passé sans le docker compose down -v de l'étape 2 ? Pourquoi ?

L'ajout d'une tâche aurait échoué avec une erreur de permission car l'ancien volume appartenait encore à root.


#### Q4. Quelle était la taille de l'image de l'API avant et après ? Qu'est-ce qui explique la différence ?

Avant : 263 MB, après : 260 MB.\
L'image est plus légère car j'ai supprimé les outils devenus inutiles après l'installation


#### Q5. Comparez les deux résultats. Où se trouvent les failles éventuelles, et menacent-elles les utilisateurs de DevBoard ? Pourquoi cela change-t-il l'urgence de la correction ?

npm audit détecte 2 failles dans api/ et 6 dans front/,\
npm audit --omit=dev affiche 0 vulnérabilité dans les deux dossiers.\
Les failles se trouvent donc uniquement dans les dépendances de développement (devDependencies, comme les outils de test) et ne menacent pas les utilisateurs car elles ne sont pas embarquées dans l'application en production c'est pourquoi cela réduit l'urgence de la correction.

#### Q6. Quels tags portent vos deux images ? D'où vient chacun, et pourquoi le v du tag Git a-t-il disparu ?

Mes deux images portent les tags 1.0.0 et 1.0. Ils sont générés automatiquement par l'action docker/metadata-action.\
Le v a disparu car le format standard des versions sémantiques extrait uniquement les chiffres et retire le préfixe v


#### Q7. Pourquoi la publication sur GHCR n'a-t-elle demandé la création d'aucun secret ? Que se passerait-il si le job n'avait pas la permission packages: write ?

La publication n'a demandé aucun secret manuel parce que GitHub crée automatiquement un jeton temporaire secrets GITHUB_TOKEN à chaque exécution du workflow.\
Si le job n'avait pas la permission packages: write, ce jeton resterait en lecture seule et l'étape de publication échouerait.


#### Q8. Quelle version affiche /api/health ? Pourquoi, alors que vous n'avez passé aucune variable d'environnement au lancement ?

/api/health affiche la version 1.0.0. Elle s'affiche sans variable au lancement parce que le numéro 1.0.0 a été envoyé pendant la fabrication de l'image et gravé dedans grâce à l'instruction ENV APP_VERSION du Dockerfile.
 

#### Q9. Quels paquets vulnérables Trivy a-t-il trouvés, avec quelle gravité et quelle version corrigée ? Retrouvez-vous les paquets signalés par npm audit ? Qu'est-ce qui a été publié pour l'API ?

Trivy a trouvé 7 failles de gravité HIGH sur 3 paquets de production : body-parser (corrigé en 1.20.9 / 2.4.0), path-to-regexp (corrigé en 0.1.13) et qs (corrigé en 6.7.3 / 6.10.3).\
Je ne retrouve pas les paquets de npm audit (cross-spawn, minimatch) car ce sont des dépendances de développement exclues de l'image Docker. \
Comme le scan a bloqué le job (exit code 1), rien n'a été publié pour l'API sur GHCR.


#### Q10. Quelles sont les trois sources surveillées par ce fichier ? Pourquoi est-il utile de surveiller aussi les actions GitHub, alors qu'elles sont désignées par une empreinte fixe ?

Les trois sources surveillées par ce fichier sont:\ 
- les paquets npm (dans /api et /front)\
- les images Docker (dans /api et /front)\
- les GitHub Actions (à la racine /).\
Même si les GitHub Actions possèdent une empreinte fixe , il est utile de les surveiller car cette empreinte fige l'action dans le temps.\
Dependabot permet de la mettre à jour régulièrement pour corriger d'éventuelles failles de sécurité et éviter que les workflows ne deviennent obsolètes face aux évolutions de GitHub.


#### Q11. La branche test/scan-rouge contenait une version d'Express pleine de failles. Pourquoi Dependabot n'a-t-il émis aucune alerte ?

La branche test/scan-rouge a été supprimée avant même que Dependabot ne soit activé et configuré sur le dépôt. Il ne peut pas analyser un code qui n'existe plus au moment où il démarre. \
D'autant plus qu'il ne surveille que la branche main


#### Q12. Quel verdict SonarQube Cloud a-t-il rendu, et pour quelle condition ? Pourquoi ESLint n'a-t-il rien signalé ? La fusion était-elle bloquée ?

SonarQube Cloud a rendu un verdict négatif (Quality Gate failed) car la note de fiabilité du nouveau code (Reliability Rating) est descendue à C au lieu du A exigé à cause du if et du else qui renvoient exactement la même valeur.

ESLint n'a rien signalé car il vérifie uniquement la syntaxe et le formatage du code, pas sa logique.

La fusion se bloque uniquement si le contrôle SonarQube est configuré comme obligatoire dans les règles de protection de la branche main.
