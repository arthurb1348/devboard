## Réponses aux questions J-1

### Q1. Quels sont les trois dossiers ou fichiers principaux du projet, et le rôle de chacun ?

front : contient contient l’interface Vue et transmet les demandes de l’user à l’API.  
api : contient l’API, traite les requêtes et interagit avec le fichier json.  
nginx.conf : contient la configuration de nginx pour faire le lien entre le front et l’API.

### Q2. Lisez front/nginx.conf. Quand le navigateur demande /api/tasks, à qui nginx transmet-il la requête ? Et pour / ?

Pour /api/tasks nginx transmet la requêtes à l’API, pour / nginx sert directement index.html.

### Q3. Que signifie l'état healthy affiché pour le service api ? Quelle ligne de docker-compose.yml le produit ?

Que le test de l’API est réussi, il est produit par la ligne :  
test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/api/health"]

### Q4. Pourquoi le service front attend-il que l'API soit healthy avant de démarrer ?

Car le service front dépend de service_healthy pour démarrer.

### Q5. Les tâches survivent à docker compose down mais pas à docker compose down -v. Pourquoi ?

Car docker compose down supprime le conteneur et conserve le volume contrairement à docker compose down -v qui supprime aussi les volumes.

### Q6. Le fichier front/Dockerfile contient deux instructions FROM. À quoi sert la première étape, et que contient l'image finale ?

La première étape sert à compiler la partie front avec node, l’image finale contient le front compilé, nginx et sa config.

### Q7. À l'étape 5, la version a changé sans toucher au code. Quel est l'intérêt de passer la configuration par des variables d'environnement ?

Cela permet de tester la même image avec différentes configurations.

### Q8. Quelle différence entre npm ci et npm install ? Pourquoi npm ci convient-il mieux à un pipeline ?

npm install : installe les dépendances de package.json en tenant compte de package-lock.json, peut créer ou mettre à jour ce dernier.  
npm ci : Exige un package-lock.json cohérent avec package.json.
Car il garantit une installation propre et reproductible pour un même environnement.

### Q9. Quels codes de sortie avez-vous obtenus à l'étape 3 ? Comment un outil de CI s'en sert-il ?

Code 1 avec la ligne inutile, code 0 sans, un outil de CI s’en sert pour savoir si un test à réussi ou échoué.

### Q10. Les tests de l'API (api/tests/) et ceux du front (front/tests/unit/) ne testent pas la même chose. Pour chacun, dites ce qui est testé et s'il s'agit de tests unitaires ou d'intégration.

api/tests/ : tests d’intégration, testent le comportement de l’API.  
front/tests/unit/ : tests unitaires, testent le comportement du composant TaskItem.vue.

### Q11. Citez deux avantages de la pull request par rapport à un push direct sur main, même pour un développeur seul.

Vérifier les changements avant la fusion et faciliter la relecture.

### Q12. Pourquoi le workflow commence-t-il par actions/checkout ?

Car actions/checkout récupère le code du dépôt pour la révision et le place sur la machine qui exécute le job.

### Q13. Quand le lint a échoué, l'étape « Tests » s'est-elle exécutée ? Pourquoi ?

Non. Dans un même job, une étape s’exécute uniquement si les étapes précédentes ont réussi.

### Q14. Décrivez, en 4 étapes, votre démarche face à un pipeline rouge.

1. Ouvrir le log
2. trouver l’étape qui a échoué, puis le morceau de code responsable de l’échec.
3. corriger.
4. Pousser et vérifier que le pipeline repasse bien au vert.
