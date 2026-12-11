## Réponses aux questions de cours J-3

### Q1. Quelle est la différence entre l'environnement d'intégration et l'environnement de recette ?

L’intégration sert à vérifier que les composants fonctionnent ensemble. 
La recette sert à valider que l’application répond au besoin métier avant sa mise en production. 

### Q2. Pourquoi l'adresse de l'API ne doit-elle pas être écrite dans l'image du front ?

Car l’adresse dépend de l’environnement.

### Q3. Pourquoi votre VM peut-elle servir de serveur de staging alors qu'elle n'est pas joignable depuis Internet ?

Le runner installé sur la VM ouvre lui-même une connexion HTTPS sortante vers GitHub sur le port 443. Il reçoit le job, télécharge les images depuis GHCR et les démarre localement avec Docker Compose. 

### Q4. Pourquoi GitHub déconseille-t-il les runners auto-hébergés sur les dépôts publics ?

Toute personne peut proposer du code dans une pull request. Si un workflow exécute ce code sur un runner auto-hébergé, il s’exécute avec les droits du compte du runner. 

### Q5. Citez trois barrières qui protègent votre runner, et ce que chacune empêche.

Les jobs de CI des PR utilisent runs-on: ubuntu-latest. Dans le workflow prévu, le code et les tests proposés dans une PR s’exécutent sur une machine GitHub éphémère, sans accès direct à la VM de staging. 
Le job de staging exige github.ref == 'refs/heads/main'. Un tag ou un simple push sur une branche de test ne déclenche pas ce job sur la VM. 
La protection de main impose des contrôles avant fusion. Une PR dont un contrôle obligatoire échoue ne peut pas suivre le parcours normal de fusion jusqu’au déploiement.

### Q6. Le staging est-il en déploiement continu ou en livraison continue ? Et la production ?

Staging : déploiement continu. 
Production : livraison continue.

### Q7. Pourquoi ne faut-il jamais écrire ${{ inputs.version }} directement dans une commande run ?

Car cela permettrait une injection de script, notament via une PR. 

### Q8. Quelle stratégie de mise en production aurait limité l'incident de CrowdStrike ? Pourquoi ?

Un déploiement canari, suivi d’un déploiement par vagues.  
La mise à jour aurait d’abord atteint un petit groupe.  
La détection des premiers plantages aurait permis de suspendre la diffusion avant d’exposer le reste du parc. 

### Q9. Pourquoi ne peut-on pas toujours revenir à n'importe quelle ancienne version ?

Un retour arrière de l’image ne restaure pas les données. 

### Q10. Que doit contenir la partie « Prérequis » d'une procédure de déploiement, et que ne doit-elle jamais contenir ?

Elle doit permettre à la personne qui déploie de vérifier qu’elle peut commencer : environnement cible, outils et versions nécessaires, droits requis, runner disponible, images accessibles et variables à configurer.  
Elle ne doit jamais contenir leur valeur réelle : mot de passe, jeton, clé privée ou URL de déclenchement secrète. 
