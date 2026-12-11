## Réponses aux questions de cours J-2

### Q1. Pourquoi la pyramide des tests place-t-elle beaucoup de tests unitaires à la base et peu de tests de bout en bout au sommet ?

Pour tester un maximum de petits test peu couteux avant de ne lancer les tests lourds que si les tests unitaires et d'intégrations on réussis.

### Q2. Un test passe en local mais échoue dans le pipeline. Citez deux causes possibles.

une version différente de Node.js entre le poste et le runner, ou un fichier de test présent en local mais absent du dépôt.

### Q3. Deux jobs d'un même workflow n'ont pas de needs. Comment s'exécutent-ils ?

GitHub Actions peut les lancer en parallèle si des runners sont disponibles.

### Q4. À quoi servent if: failure() et if: always() dans un job de tests de bout en bout ?

if: failure() permet d’exécuter une étape après un échec. 
if: always() permet d’exécuter une étape quel que soit le résultat des tests.

### Q5. Pourquoi le job e2e dépend-il des jobs api et front ?

Le parcours E2E utilise les deux composants, il démarre donc une fois leurs contrôles réussis pour évite de lancer toute la stack si un test de front ou api échoue.

### Q6. Votre projet affiche 100 % de couverture des lignes. Est-il sans bug ? Pourquoi ?

Non pas forcément. La couverture indique seulement que chaque ligne mesurée a été exécutée, mais pas forcément la vérification du résultat.

### Q7. Quelle est la différence entre couverture des lignes et couverture des branches ?

La couverture des lignes indique le pourcentage de lignes couvertes.  
La couverture des branches indique celui des conditions dont les 2 issues ont été testées.

### Q8. Qu'est-ce qu'un test instable, et pourquoi est-il dangereux pour une équipe ?

C’est un test qui peut réussir ou échouer sur le même code. Il ralentit l’équipe et l’habitue à relancer un pipeline rouge jusqu’à ce qu’il passe.

### Q9. Seul sur un projet, pourquoi règle-t-on le nombre d'approbations requises à 0 ?

GitHub ne permet pas à l’auteur d’une PR d’approuver sa propre PR. Exiger une approbation bloquerait donc la fusion en l’absence d’un autre relecteur.

### Q10. Face à un pipeline rouge, pourquoi chercher la première erreur du log plutôt que la dernière ?

La première erreur du log donne souvent la cause à corriger, la derniere donne souvent "Process completed with exit code 1".
