## Réponses aux questions J-4

### Q1. Que contient la configuration générée dans le conteneur, aux lignes listen et proxy_pass ? Pourquoi $proxy_host n'a-t-il pas été remplacé ?

listen 80 et proxy_pass http://api:3000;
$proxy_host reste intact car ce nom ne correspond à aucune variable d’environnement définie dans le conteneur. C’est nginx qui interprète $proxy_host lorsqu’il relaie une requête vers l’API. 

### Q2. À quoi servent les valeurs par défaut ajoutées dans le Dockerfile ? Que se passerait-il sans elles dans le job e2e de la CI ?

PORT=80 permet au front d’écouter sur le port attendu par Docker Compose. API_UPSTREAM=http://api:3000 indique à nginx comment joindre le service ap .  
Sans elles le job e2e échouerait .

### Q3. Pourquoi faire tourner le runner avec un utilisateur dédié ? Pourquoi cette précaution ne suffit-elle pas, si cet utilisateur appartient au groupe docker ?

Chaque job s’exécute avec les droits du compte qui lance le runner. Un compte dédié avec des droits limités permet de séparer les fichiers de la CI des fichiers personnels de l’utilisateur, notamment de ses clés SSH. 
Si ce compte appartient au groupe docker, il peut toutefois piloter le moteur Docker, qui fonctionne généralement avec les droits root. Un job dispose alors, via Docker, de privilèges équivalents à ceux de root sur la VM, même si le compte n’a pas accès à sudo.   

### Q4. Votre VM n'est pas joignable depuis Internet, et vous n'avez ouvert aucun port. Comment le runner reçoit-il quand même les jobs à exécuter ?

C’est le runner qui initie une connexion HTTPS sortante vers GitHub Actions sur le port 443. GitHub lui transmet les jobs par cette connexion. Tant que le runner fonctionne et que la VM peut joindre GitHub en HTTPS, aucun port entrant ni aucune redirection de port sur la box ne sont nécessaires.

### Q5. Quelle version affiche le pied de page du staging ? À quel commit correspond-elle (git log --oneline -1 sur main) ?

API version sha-f1b2f46 
f1b2f46 Merge pull request #29 from arthurb1348/ci/staging

### Q6. Après la seconde fusion, les tâches créées avant sont-elles toujours là ? Pourquoi ?

L’API écrit les tâches dans un fichier JSON sous /app/data. Ce dossier est monté sur le volume nommé devboard-data. Lors du déploiement, Docker Compose peut remplacer le conteneur de l’API tout en lui rattachant le même volume.   

### Q7. Pourquoi le job de staging vérifie-t-il la version avec curl, alors que docker compose up --wait a déjà réussi ?

docker compose up --wait confirme que le front a démarré et que l’API répond à son contrôle de santé interne. Une ancienne version de l’API pourrait aussi réussir ce contrôle. Le job appelle donc http://localhost:8080/api/health avec curl, en passant par nginx, puis vérifie que la réponse contient sha-f1b2f46 pour ce déploiement. Il confirme ainsi que la version attendue répond bien via le point d’entrée du staging.

### Q8. Pourquoi crée-t-on les services avec le tag main, et non avec 1.0.0 ?

Le tag main désigne la dernière image publiée depuis la branche main. Elle contient l’adaptation nécessaire à Render.  

### Q9. Pourquoi faut-il PORT = 10000 sur les deux services ? Comment le front tient-il compte de cette valeur ?

10000 est le port interne attendu par défaut par Render. Le front et l’API sont deux services distincts : chacun peut écouter sur son propre port 10000 sans conflit. 

### Q10. Les tâches que vous aviez créées en production avant la v1.1.0 sont-elles toujours là ? Pourquoi ? Que faudrait-il à une vraie application pour garder ses données ?

Non. Car l’API écrit les tâches dans /app/data/tasks.json.  
En staging, un volume Docker conserve ce fichier entre deux déploiements. En production, le service Render gratuit utilise un système de fichiers éphémère.  
Pour une vraie application, il faudrait un stockage persistant indépendant du cycle de vie de l’API, par exemple une base PostgreSQL.

### Q11. Combien de temps a duré le retour arrière, comparé à la publication de la v1.2.0 ? Pourquoi cette différence ? Pourquoi publier 1.2.1 plutôt que de republier une 1.2.0 corrigée ?

1 min 03 s pour le retour arrière vers 1.1.0, contre 2 min 11 s pour la publication de 1.2.0. 
Les images 1.1.0 existaient déjà sur GHCR. Le workflow a donc sauté leur construction, leur scan et leur publication. 
On publie le correctif sous 1.2.1 pour que chaque numéro de version désigne un contenu précis. 

### Q12. Selon vous, un retour arrière vers la version 1.0.0 fonctionnerait-il ? Justifiez à partir de ce que vous avez modifié en partie 1.

Non, le front 1.0.0 ne fonctionnerait pas correctement. Cette image date d’avant la modification de la partie 1. 

