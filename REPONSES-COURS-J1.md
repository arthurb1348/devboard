## Réponses aux questions de cours J-1

### Q1. Pourquoi livrer souvent de petits changements est-il moins risqué que de livrer rarement de gros changements ?

Car une faille ou une erreur dans la nouvelle version code est plus facilement gérable si elle ne concerne qu’une feature ou quelques blocs de codes que si elle contient des dizaines de milliers de lignes.  
Plus rapide à tester et à relire.

### Q2. Quelle question permet de distinguer livraison continue et déploiement continu ?

Déploiement continu = sans action humaine, contrairement à livraison continu.

### Q3. Comment un outil de CI sait-il qu'une étape a échoué ?

Par le code de sortie, différent de 0.

### Q4. Pourquoi place-t-on l'analyse statique avant les tests de bout en bout dans un pipeline ?

Car on commence par les tests les plus simples et les plus rapides avant de passer au tests end-to-end plus longs, si les premiers réussissent.

### Q5. Quelle est la différence entre l'environnement SIT et l'environnement UAT ?

Le SIT regroupe des tests automatiques, alors que l’UAT est un test par un utilisateur.

### Q6. Une banque veut tester une nouvelle version auprès de 2 % de ses clients avant de la généraliser. Quel type de mise en production choisit-elle ?

Canary.

### Q7. Pourquoi ne travaille-t-on jamais directement sur la branche main ?

Car la branche main sert uniquement pour le code déjà review prêt à être mis en production.

### Q8. Citez deux choses qu'une revue de code peut repérer et que des tests automatisés ne verront pas.
Une règle métier oublié ou le respect de certaines bonnes pratiques.
