# Mon App JS

Application JavaScript pour TP DevOps.

## Partie 01 - Validation locale (synthese)

Pour moi cette partie sert surtout a verifier que l'appli marche bien avant de passer au Docker/K8s. 
J'ai compris que les tests unitaires valident la logique du fichier utils.js, donc si `npm test` passe on a une base saine. 
Ensuite le lancement local m'a permis de voir l'interface et de tester des calculs comme un vrai utilisateur. 
Les endpoints `/health` et `/version` donnent un retour rapide sur l'etat interne, ca sera utile plus tard pour l'automatisation. 
Au final on s'assure que tout est stable et reproductible localement avant d'aller plus loin.
