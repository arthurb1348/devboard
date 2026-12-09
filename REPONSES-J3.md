## Réponses aux questions J-2

### Q1. Relevez les notes de fiabilité (Reliability), de sécurité (Security) et de maintenabilité (Maintainability) de DevBoard, ainsi que le verdict du quality gate.

fiabilité (Reliability): A  
sécurité (Security): C   
maintenabilité (Maintainability): A   
verdict du quality gate: Not computed 

### Q2. Qu'a répondu docker compose exec api whoami ? Pourquoi est-il préférable que l'API ne tourne pas en root ?

node, pour respecter le principe du moindre privilège.

### Q3. Que se serait-il passé sans le docker compose down -v de l'étape 2 ? Pourquoi ?

node n’aurait pas pu écrire dans l’ancien volume, car il a été créé par root.

### Q4. Quelle était la taille de l'image de l'API avant et après ? Qu'est-ce qui explique la différence ?

263 MB puis 260 MB, la différence s’explique par la suppression de npm.

### Q5. Comparez les deux résultats. Où se trouvent les failles éventuelles, et menacent-elles les utilisateurs de DevBoard ? Pourquoi cela change-t-il l'urgence de la correction ?

Dans l'environnement de dev donc elles ne menacent pas les utilisateurs. Car les dépendances concernées par ces failles ne feront pas partie de l'image qui part en production.

### Q6. Quels tags portent vos deux images ? D'où vient chacun, et pourquoi le v du tag Git a-t-il disparu ?

1.0.0 : Le modèle {{version}} reprend la version complète.  
1.0 : Le modèle {{major}}.{{minor}} conserve uniquement la version majeure et la version mineure.  
latest : docker/metadata-action ajoute automatiquement cet alias pour une version stable.  
Avec type=semver, l’action interprète v1.0.0 comme la version 1.0.0 et utilise cette valeur pour former les tags Docker.  

### Q7. Pourquoi la publication sur GHCR n'a-t-elle demandé la création d'aucun secret ? Que se passerait-il si le job n'avait pas la permission packages: write ?

GitHub Actions génère automatiquement un jeton GITHUB_TOKEN pour chaque job. Le workflow l’utilise pour se connecter à GHCR, et la permission packages: write l’autorise à publier l’image.  
Sans cette permission, la construction et le scan Trivy pourraient réussir sur le runner, mais GHCR refuserait le push à l’étape « Publier l’image ». Le job passerait au rouge et la nouvelle version de l’image ne serait pas publiée.

### Q8. Quelle version affiche /api/health ? Pourquoi, alors que vous n'avez passé aucune variable d'environnement au lancement ?

1.0.0  
À la construction, le workflow transmet 1.0.0 au Dockerfile via l’argument ARG APP_VERSION. L’instruction ENV APP_VERSION=$APP_VERSION enregistre cette valeur comme variable d’environnement par défaut dans l’image.   
Au lancement, le conteneur hérite de cette variable et l’API la lit avec process.env.APP_VERSION.

### Q9. Quels paquets vulnérables Trivy a-t-il trouvés, avec quelle gravité et quelle version corrigée ? Retrouvez-vous les paquets signalés par npm audit ? Qu'est-ce qui a été publié pour l'API ?

body-parser, high, 1.20.3 pour la première faille et 1.20.9 pour la seconde   
path-to-regexp, high, 0.1.10, 0.1.12 et 0.1.13   
qs, high,  6.7.3  
Oui.  
Aucune image devboard-api:0.0.2-test n’a été publiée par cette exécution. Trivy a renvoyé le code d’erreur 1 et GitHub Actions a marqué l’étape « Publier l’image » comme skipped. 

### Q10. Quelles sont les trois sources surveillées par ce fichier ? Pourquoi est-il utile de surveiller aussi les actions GitHub, alors qu'elles sont désignées par une empreinte fixe ?

npm, docker et github-actions.  
Épingler une action par son empreinte SHA garantit que le pipeline exécute toujours le même code. Si un correctif de sécurité est publié, le workflow continue donc d’utiliser l’ancienne révision. Dependabot peut proposer une PR qui remplace le SHA par celui de la version corrigée.

### Q11. La branche test/scan-rouge contenait une version d'Express pleine de failles. Pourquoi Dependabot n'a-t-il émis aucune alerte ?

Les alertes de sécurité Dependabot s’appuient sur les dépendances de la branche par main. 

### Q12. Quel verdict SonarQube Cloud a-t-il rendu, et pour quelle condition ? Pourquoi ESLint n'a-t-il rien signalé ? La fusion était-elle bloquée ?

check failure on line R66
Refactor this function to not always return the same value.
pour la condition: 
if (task.done) {
    return 'Terminée';
  } else {
    return 'Terminée';
  }

ESLint est resté vert parce qu’aucune règle activée dans api/eslint.config.js ne signale un if et un else dont les deux branches sont identiques. 
