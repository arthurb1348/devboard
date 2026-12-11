## Réponses aux questions de cours J-3

### Q1. Pourquoi ne reconstruit-on pas l'image pour la production, alors qu'on l'a déjà construite pour le staging ?

Pour déployer exactement l’image qui a passé les tests.

### Q2. DevBoard est en 2.3.4. Vous ajoutez une route d'API sans rien casser. Quelle est la nouvelle version ?

2.4.0

### Q3. À quoi sert le fichier package-lock.json, et pourquoi npm ci le respecte-t-il à la lettre ?

Il enregistre les versions exactes des dépendances installées, y compris les dépendances indirectes. npm ci le respecte à la lettre pour que l'installation soit reproductible.

### Q4. Pourquoi l'ordre des instructions d'un Dockerfile compte-t-il ?

Docker construit l’image par étapes et réutilise son cache pour construire en réuitilisant toutes les étapes qui sont identiques depuis le dernier build jusqu'à la 1ere qui change.

### Q5. Vous avez écrit COPY .env puis RUN rm .env dans un Dockerfile. Le secret est-il dans l'image ? Pourquoi ?

Oui, si le fichier a été copié dans une couche de l’image finale. rm le masque dans la couche suivante, mais son contenu reste présent dans la couche créée par COPY.

### Q6. Pourquoi ne déploie-t-on jamais le tag latest en production ?

Pour savoir exactement quelle version tourne.

### Q7. Le scan trouve une faille CRITICAL sans correctif disponible. Que fait le workflow de DevBoard, et pourquoi ?

Le workflow la laisse passer car pas de correctif disponible.

### Q8. Pourquoi npm audit ne suffit-il pas à sécuriser une image Docker ?

Car il recherche uniquement les vulnérabilités connues dans les dépendances npm.

### Q9. Pourquoi désigner une action tierce par l'empreinte de son commit plutôt que par un tag ?

Un tag peut être déplacé vers un autre commit.

### Q10. Votre PR a un quality gate « Failed » mais les trois jobs de la CI sont verts. Comment est-ce possible ?

Les contrôles évaluent des choses différentes.
