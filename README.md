# Mon App JS

Application JavaScript pour TP DevOps.

## Partie 01 - Validation locale (synthese)

Pour moi cette partie sert surtout a verifier que l'appli marche bien avant de passer au Docker/K8s. 
J'ai compris que les tests unitaires valident la logique du fichier utils.js, donc si `npm test` passe on a une base saine. 
Ensuite le lancement local m'a permis de voir l'interface et de tester des calculs comme un vrai utilisateur. 
Les endpoints `/health` et `/version` donnent un retour rapide sur l'etat interne, ca sera utile plus tard pour l'automatisation. 
Au final on s'assure que tout est stable et reproductible localement avant d'aller plus loin.

## Partie 02 - Conteneurisation Docker (synthese)

Ici j'ai compris l'interet de figer l'environnement pour que l'appli tourne pareil partout. 
Le Dockerfile sert a definir une image propre : base Node legere, installation des dependances, puis lancement du serveur. 
Le .dockerignore m'a montre qu'on peut gagner du temps en evitant d'envoyer des fichiers inutiles au build. 
En construisant puis en lancant l'image, on verifie que le conteneur expose bien l'appli comme en local. 
Commandes utilisees : `docker build -t mon-app-js:1.0 .` puis `docker run --rm -p 3000:3000 mon-app-js:1.0`.
Les endpoints health/metrics restent utiles pour s'assurer que tout est OK une fois isole dans Docker.

## Partie 03 - Docker Compose (synthese)

J'ai compris que Compose sert a decrire le service dans un fichier YAML pour tout lancer de facon simple et reproductible. 
Le fait d'avoir `build`, `ports` et `environment` au meme endroit rend la configuration plus claire qu'une commande longue. 
Ca prepare aussi la suite si on ajoute d'autres services plus tard. 
Commandes utilisees : `docker compose up` pour demarrer, `docker compose down` pour arreter.
