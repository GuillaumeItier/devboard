#### Q1. Dans l'onglet Actions, comment les jobs api et front sont-ils disposés sur le graphe de l'exécution ? Pourquoi ?

Ils sont disposés côte à côte (en parallèle) parce qu'aucun des deux n'utilise needs, par défaut, GitHub lance donc les jobs indépendants en même temps.


#### Q2. Relevez la couverture globale des lignes et celle des branches. Pourquoi celle des branches est-elle nettement plus basse ?

La couverture globale est de 94,34 % pour les lignes (50/53) et de 69,57 % pour les branches (16/23). La couverture des branches est plus basse parce qu'il suffit de passer une seule fois sur une ligne pour la valider, alors que valider toutes les branches oblige à tester chaque chemin d'une condition (if et else).
Les tests actuels vérifient surtout les cas normaux et oublient certains cas d'erreur, nous pouvons le constater en relevant les lignes rouges. 


#### Q3. Dans le rapport HTML, trouvez la ligne rouge de app.js. Quel cas n'est jamais testé ? Quel test faudrait-il écrire ?

Le cas jamais testé est la suppression (DELETE) d'une tâche qui n'existe pas ('Tache introuvable'). Il faudrait écrire un test qui envoie delete avec un ID inexistant et vérifie que l'API renvoie bien un statut 404.


#### Q4. Quel message avez-vous obtenu avec le seuil à 75 ? Quel code de sortie ? Que se passera-t-il dans le pipeline si la couverture passe sous un seuil ?

avec le seuil fixé à 75 %, le message obtenu est ERROR: Coverage for branches (69.56%) does not meet global threshold (75%) et le code de sortie renvoyé est 1. Dans le pipeline, si la couverture passe sous un seuil, l'exécution échoue et s'interrompt, ce qui bloque la validation de la pull request.


#### Q5. Pourquoi l'étape de publication porte-t-elle if: always() ? À quoi sert retention-days: 7 ?

L'instruction if: always() force la publication du rapport de couverture même si les tests échouent, afin de pouvoir consulter les résultats pour comprendre ce qui manque.
L'option retention-days: 7 permet de supprimer automatiquement ce fichier au bout de 7 jours pour éviter d'encombrer l'espace de stockage de GitHub.


#### Q6. Décrivez en une phrase ce que vérifie chacun des deux scénarios. Pourquoi le titre de la tâche créée contient-il Date.now() ?

Le premier scénario vérifie que la page d'accueil affiche le titre "DevBoard" et que le numéro de version de l'API est bien récupéré, tandis que le second vérifie le parcours complet d'ajout, de validation et de suppression d'une tâche. L'utilisation de Date.now() permet un nom unique à chaque exécution du test afin d'éviter les conflits avec des tâches existantes.


#### Q7. Pourquoi le job e2e dépend-il des jobs api et front ? Que se passerait-il, en temps et en minutes de calcul, sans ce needs ?

Le job e2e attend api et front pour vérifier d'abord que le code est valide avant de lancer un test long. Sans needs, les trois jobs démarreraient ensemble et on gagnerait un peu de temps d'attente, mais on gaspillerait du temps à exécuter e2e inutilement même si le code contient déjà une erreur.


#### Q8. Lors de l'échec, quelles étapes du job e2e se sont exécutées après « Lancer Cypress » ? Expliquez pourquoi chacune s'est exécutée ou non.

Les trois étapes suivantes (« Afficher les logs des conteneurs », « Publier les captures d'écran » et « Arrêter la stack ») se sont toutes exécutées. Les deux premières se sont lancées grâce à if: failure() (qui s'active uniquement en cas d'erreur) et la dernière grâce à if: always() (qui s'active dans tous les cas).


#### Q9. Pourquoi règle-t-on le nombre d'approbations requises à 0, alors qu'en entreprise on en exige au moins une ?

Je règle le nombre d'approbations à 0 car je travaille seul sur ce dépôt et GitHub interdit d'approuver sa propre pull request. En entreprise, on en exige au moins une pour qu'un autre développeur relise et valide le code avant la fusion.


#### Q10. Après avoir créé la règle, vous renommez le job « API - lint et tests » en « API ». Que devient votre prochaine pull request ? Comment corriger ?

Ma prochaine pull request sera bloquée indéfiniment car GitHub attendra toujours l'ancien nom " API - lint et tests" qui n'existe plus. Pour corriger cela, je dois modifier la règle de protection de la branche main sur GitHub, supprimer l'ancien nom et sélectionner le nouveau nom " API".

11:
Le symptôme était loin de la cause pour les pannes 7 et 8. Dans ces deux cas, le message d'erreur final n'indiquait pas le fichier modifié. J'ai trouvé la vraie cause en lisant l'étape "Afficher les logs des conteneurs" pour voir ce qui bloquait entre les services

Q12 :
C'est une bonne chose car cela empêche de baisser la qualité de vérification du projet. Si quelqu'un supprime des tests ou ajoute du code non testé, le pipeline bloque la fusion pour éviter de laisser passer des bugs.


### Partie 5 :

#### panne 2:
prediction:
Failed dans le test de couverture 

resultat:
Le job api a échoué à l'étape « Tests et couverture » avec l'erreur AssertionError: expected 200 to be 201 sur le test «  crée une tâche »


#### panne 3:
Les 5 tests restants ont réussi, mais le job api a échoué à l'étape "Tests et couverture" avec l'erreur ERROR: Coverage for branches (56.52%) does not meet global threshold (60%)

#### panne 4:
predictions: 
erreur lors de la lecture du fichier "ci.yml", donc aucun jobs ne s'execute.

resultats:
Aucun job n'a démarré. Le workflow a échoué immédiatement avant l'exécution avec le message Invalid workflow file: .github/workflows/ci.yml#L53 - You have an error in your yaml syntax on line 53 

#### panne 5 :
prediction :
je pense que le probleme va survnir avec la commande run ci, etant donné qu'il y aura un décallage entre package-lock.json et package.json.

resultats:
Le job api a échoué à l'étape "Installer les dépendances" avec les erreurs npm error code EUSAGE et Missing: dayjs@1.11.23 from lock file, car package.json et package-lock.json n'étaient plus synchronisés

#### panne7:
resultats:
Les jobs api et front ont réussi, mais le job e2e a échoué à l'étape "Lancer Cypress" avec l'erreur Timed out retrying after 4000ms ,car Nginx ne pouvait pas joindre l'API 

#### panne 8 :
resultats:
Les jobs api et front ont réussi, mais le job e2e a échoué à l'étape "Lancer la stack complète" (docker compose up -d --build --wait) car le conteneur api a été déclaré unhealthy