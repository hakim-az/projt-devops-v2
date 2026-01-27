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

## Partie 04 - Scan de securite avec Trivy (synthese)

J'ai compris que Trivy permet d'analyser une image Docker pour lister les CVE, aussi bien celles de l'OS de base que celles des dependances.
Le scan via Docker est pratique car on n'installe rien en local, on monte juste le socket Docker pour lire les images locales.
Le filtrage HIGH/CRITICAL aide a se concentrer sur les risques importants avant livraison.
Commandes utilisees :
`docker run --rm -v //./pipe/docker_engine://./pipe/docker_engine aquasec/trivy:latest image mon-app-js:1.0`
`docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image --severity HIGH,CRITICAL mon-app-js:1.0`
`docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image --severity HIGH,CRITICAL --format table -o TRIVY_REPORT.txt mon-app-js:1.0`

Rapport (resume) :

- Nombre de vuln. HIGH/CRITICAL : a completer.
- Origine principale : a completer (image de base ou dependances applicatives).
- Actions simples proposees : mise a jour de l'image de base (node:18-alpine -> version plus recente), mise a jour des dependances, nettoyage des packages inutiles.
