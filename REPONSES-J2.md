## Réponses aux questions J-2

### Q1. Dans l'onglet Actions, comment les jobs api et front sont-ils disposés sur le graphe de l'exécution ? Pourquoi ?

Ils sont dans le même bloc, car ils s'exécutent en parallèle ( pas de needs:)

### Q2. Relevez la couverture globale des lignes et celle des branches. Pourquoi celle des branches est-elle nettement plus basse ?

lignes : 94.33%  
branches: 76.92%  
La couverture des branches est plus basse parce qu’une condition peut être exécutée sans que les tests vérifient ses deux issues. 

### Q3. Dans le rapport HTML, trouvez la ligne rouge de app.js. Quel cas n'est jamais testé ? Quel test faudrait-il écrire ?

La suppression d’une tâche qui n’existe pas, il faudrait écrire un test d’intégration qui envoie une requête DELETE avec un identifiant absent des données de test.

### Q4. Quel message avez-vous obtenu avec le seuil à 75 ? Quel code de sortie ? Que se passera-t-il dans le pipeline si la couverture passe sous un seuil ?

ERROR: Coverage for branches (69.56%) does not meet global threshold (75%)  
code: 1   
Le test échouera et le pipeline passera au rouge.

### Q5. Pourquoi l'étape de publication porte-t-elle if: always() ? À quoi sert retention-days: 7 ?

Pour produire le rapport peu importe la réussite ou l’échec des tests.  
À conserver le rapport 7 jours avant de le supprimer.

### Q6. Décrivez en une phrase ce que vérifie chacun des deux scénarios. Pourquoi le titre de la tâche créée contient-il Date.now() ?

Le premier scénario contrôle l’affichage de l’app et la version de l’API, le second contrôle l’ajout, le cochage et la suppression d’une tâche.

### Q7. Pourquoi le job e2e dépend-il des jobs api et front ? Que se passerait-il, en temps et en minutes de calcul, sans ce needs ?

Car il est plus long à réaliser et qu’il est inutile de tester le fonctionnement du parcours utilisateur complet si au moins un test unitaire ou d'intégration échoue.  
Une perte de temps à réaliser des tests voués à l'échec d’avance.

### Q8. Lors de l'échec, quelles étapes du job e2e se sont exécutées après « Lancer Cypress » ? Expliquez pourquoi chacune s'est exécutée ou non.

Afficher les logs des conteneurs, car if: failure() indique l'exécution uniquement en cas d'échec.  
Publier les captures d'écran, idem.  
Arrêter la stack, car if: always() indique l'exécution dans tous les cas.

### Q9. Pourquoi règle-t-on le nombre d'approbations requises à 0, alors qu'en entreprise on en exige au moins une ?

Car sinon on serait obligé d’avoir une review pour merge une PR.

### Q10. Après avoir créé la règle, vous renommez le job « API - lint et tests » en « API ». Que devient votre prochaine pull request ? Comment corriger ?

La fusion de la prochaine pull request est bloquée, même si le job API réussit. La règle de protection de main attend toujours un résultat sous le nom API - lint et tests.  
Il faut remplacer API - lint et tests par API dans la liste des contrôles obligatoires de main. 

### Q11. Pour quelles pannes le symptôme apparaissait-il loin de sa cause ? Comment avez-vous remonté jusqu'à elle ?

la 7 et la 8, en consultant les logs.

### Q12. La panne 3 ne casse aucun test, et pourtant le pipeline est rouge. Pourquoi est-ce une bonne chose ?

Car ça évite de déployer une grande quantité de code non-testé.