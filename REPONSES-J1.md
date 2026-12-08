#### Q1. Quels sont les trois dossiers ou fichiers principaux du projet, et le rôle de chacun ?

. Le dossier api/ : C'est la partie back-end de l'application. Il reçoit les requêtes du front-end pour récupérer, modifier et sauvegarder les données dans un fichier JSON, tout en intégrant des tests pour vérifier son bon fonctionnement.

. Le dossier front/ : Il sert à générer l'interface visuelle de l'application avec son design et sa logique, ainsi que les tests de vérification (unitaires et E2E) et la configuration serveur Nginx.

. Le fichier docker-compose.yml : Il permet de lancer et d'orchestrer l'ensemble de l'application en faisant communiquer les différents services (back-end, front-end et le volume de stockage des données).


#### Q2. Lisez front/nginx.conf. Quand le navigateur demande /api/tasks, à qui nginx transmet-il la requête ? Et pour / ?

d'après le fichier  nginx.conf , pour /api/tasks, Nginx transmet la requete au conteneur du service api sur le port 3000 soit le serveur back end.
Et pour / , Nginx traite lui meme la demande car il renvoie vers index.html qui se situe dans son conteneur .


#### Q3. Que signifie l'état healthy affiché pour le service api ? Quelle ligne de docker-compose.yml le produit ?

L'état healthy signifie que docker a effectué des tests et que le service api est démarré et répond correctement.
la ligne qui le produit est : 

test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/api/health"]


#### Q4. Pourquoi le service front attend-il que l'API soit healthy avant de démarrer ?

Le service front attend que l'API soit prête (healthy) pour être certain de pouvoir communiquer avec le back-end dès l'ouverture du site. Ça évite que l'utilisateur tombe sur des erreurs ou des pages vides s'il clique sur une fonctionnalité alors que le serveur n'a pas encore fini de démarrer.

#### Q5. Les tâches survivent à docker compose down mais pas à docker compose down -v. Pourquoi ?

Parce que docker compose down supprime uniquement les conteneurs en gardant le volume intact, alors que l'option -v supprime aussi le volume qui stocke les données.


#### Q6. Le fichier front/Dockerfile contient deux instructions FROM. À quoi sert la première étape, et que contient l'image finale ?

la premiere etape permet grace à node.js de transformer le code en un site utilisable par le navigateur.

La seconde étape permet de générer une image beaucoup plus légère que la précédente en ne gardant que les fichiers du site déjà prêt sans node et le code source de départ.



#### Q7. À l'étape 5, la version a changé sans toucher au code. Quel est l'intérêt de passer la configuration par des variables d'environnement ?

il y a plusieurs intérêts, d'une part la sécurité, car les informations sensibles ne sont pas visibles dans git ou le code source . Cela permet également de changer les informations sans etre obligé de recompiler le code ou de créer une nouvelle image. 


#### Q8. Quelle différence entre npm ci et npm install ? Pourquoi npm ci convient-il mieux à un pipeline ?

"npm install" peut installer des mises à jour et modifier package-lock.json, tandis que "npm ci" installe strictement les versions exactes figées dans package-lock.json. Dans un pipeline, npm ci est indispensable car il est plus rapide et garantit que le serveur teste et compile le même code que le développeur .


#### Q9. Quels codes de sortie avez-vous obtenus à l'étape 3 ? Comment un outil de CI s'en sert-il ?

À l'étape 3, j'ai obtenu les codes 0 ou 1 selon si les tests passent ou non. L'outil de CI regarde ce chiffre pour décider de la suite. Si c'est 0, tout va bien et il continue, si c'est 1, il sait qu'il y a une erreur et arrête tout.

#### Q10. Les tests de l'API (api/tests/) et ceux du front (front/tests/unit/) ne testent pas la même chose. Pour chacun, dites ce qui est testé et s'il s'agit de tests unitaires ou d'intégration.

Les tests de l'API sont des tests d'intégration, ils vérifient les routes et les échanges avec la base de données.

Ceux du front sont des tests unitaires, ils vérifient des composants ou fonctions.


#### Q11. Citez deux avantages de la pull request par rapport à un push direct sur main, même pour un développeur seul.

Même quand on travaille seul, la pull request permet de lancer automatiquement les tests (CI) sur sa branche avant de toucher à main, ce qui évite de casser le code principal. 
Elle permet aussi de relire ses propres modifications pour repérer un oubli ou une erreur avant de valider.

#### Q12. Pourquoi le workflow commence-t-il par actions/checkout ?
Parce que la machine virtuelle lancée par GitHub démarre vide et actions/checkout est un outil qui télécharge automatiquement le code de notre dépôt dessus comme un git clone. Sinon les étapes suivantes ne trouveraient aucun fichier à tester.

#### Q13. Quand le lint a échoué, l'étape « Tests » s'est-elle exécutée ? Pourquoi ?
Non l'étape "Tests" ne s'est pas exécutée. Les étapes d'un job s'exécutent à la suite et dès que l'une d'elles échoue, le job s'arrête pour éviter de perdre du temps à lancer la suite sur du code déjà cassé.

#### Q14. Décrivez, en 4 étapes, votre démarche face à un pipeline rouge.
1 - Lire les logs pour comprendre d'ou vient l'erreur 
2 - Corriger l'erreur dans l'éditeur de code
3 - Mettre en stage (git add), faire un commit (git commit) puis poussé le code sur le dépot distant (git push)
4 - Observé les test se relancer et vérifier qu'ils repassent au vert
