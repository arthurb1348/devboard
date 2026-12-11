## Réponses aux questions de cours J-5

### Q1. Votre pipeline était vert hier, il est rouge aujourd'hui et personne n'a poussé de code. Citez trois choses qui ont pu changer.

L’image du runner ubuntu-latest a été mise à jour,  
la base de Trivy signale désormais une vulnérabilité bloquante dans une dépendance déjà présente,   
le registre npm est temporairement indisponible au moment de npm ci.

### Q2. Pourquoi faut-il lire la première erreur d'un log, et pas la dernière ?

La première erreur du log donne souvent la piste la plus précise, la dernière "exit code 1".

### Q3. Un job e2e échoue une fois sur cinq et passe à la relance. Que faut-il faire, et que ne faut-il pas faire ?

Il faut conserver les logs et les captures Cypress de l’échec, reproduire le scénario et corriger la cause.  
Il ne faut pas relancer le test jusqu’au vert ou le désactiver.

### Q4. Quelle est la différence entre un incident et un problème ?

Un incident est une interruption ou une dégradation du service.  
Un problème est la cause, parfois encore inconnue, d’un ou plusieurs incidents.

### Q5. Pendant un incident, pourquoi décide-t-on souvent d'un retour arrière avant d'avoir compris la cause ?

Pendant l’incident, la priorité est de rétablir le service et de réduire l’impact sur les utilisateurs.

### Q6. Pourquoi le responsable d'incident ne devrait-il pas taper lui-même les commandes ?

Pour garder une vision d'ensemble et coordoner les taches.

### Q7. Que doit contenir un message aux utilisateurs pendant un incident ? Que ne doit-il pas contenir ? 

Il doit contenir les informations factuelles: impact, actions mises en places, résultats s'il y en a...  
Il ne doit pas contenir de spéculation: causes supposée, heure de résolution éstimée...

### Q8. Pourquoi « erreur humaine » n'est-il jamais une bonne conclusion de post-mortem ?

Car l'erreur aurait dut être empéchée ou détectée par le pipeline.

### Q9. À quoi sert un ADR, que le dossier technique ne fait pas ?

Il explique le pourquoi des choix d'architecture.

### Q10. Donnez trois sources de veille pour la chaîne de DevBoard, dont une consacrée à la sécurité.

https://github.blog/changelog/label/actions/
https://docs.docker.com/engine/release-notes/
https://github.com/advisories?utm