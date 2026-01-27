# Partie 6 - Deploiement Kubernetes (rapport)

## A. Namespaces et Contexts

Commandes utilisees :
- `kubectl apply -f k8s/namespace.yaml`
- `kubectl config set-context --current --namespace=tp-devops-calculatrice`
- `kubectl get ns`
- `kubectl get all -n tp-devops-calculatrice`
- `kubectl get all` (pour comparer avec le namespace par defaut si besoin)
- `kubectl get all -n default` (pour comparer explicitement avec le namespace default)

Fichier YAML :
- `k8s/namespace.yaml` (namespace dedie au projet)

Reponses :
1. Un namespace dedie isole les ressources du projet pour eviter les conflits, limiter les droits et garder un cluster propre.
2. Appliquer un YAML sans `metadata.namespace` cree la ressource dans le namespace par defaut du contexte (souvent `default`).
3. Un namespace est un espace logique dans un cluster, alors que le cluster est l'ensemble des noeuds et de la plane de controle Kubernetes.
4. Le contexte par defaut evite d'oublier le namespace lors des prochains `kubectl apply/get`, donc tout reste isole.
5. La verification se fait avec `kubectl get all -n tp-devops-calculatrice` et l'absence des ressources dans `kubectl get all` du namespace courant.
6. En cluster partage, le namespace dedie evite les collisions de noms, facilite le monitoring, et permet de separer les quotas et RBAC.

Note :
- Si `kubectl get all` affiche "No resources found", c'est normal apres avoir mis `tp-devops-calculatrice` comme namespace par defaut. Utiliser `kubectl get all -n default` pour comparer.

## B. Creation d'un Pod applicatif simple

Fichier YAML :
- `k8s/pod.yaml` (Pod simple avec un seul conteneur et port 3000)

Commandes utilisees :
- `kubectl apply -f k8s/pod.yaml`
- `kubectl get pods -n tp-devops-calculatrice`
- `kubectl describe pod mon-app-js-pod -n tp-devops-calculatrice`
- `kubectl logs mon-app-js-pod -n tp-devops-calculatrice`

Reponses :
1. Une image Docker est un modele immuable, un conteneur est une instance en execution d'une image, et un Pod est l'unite Kubernetes qui peut regrouper un ou plusieurs conteneurs partageant le meme reseau et stockage.
2. Si on supprime un Pod cree directement, il disparait simplement (il n'est pas recrée automatiquement).
3. Un Pod seul n'apporte ni auto-reparation, ni mise a l'echelle, ni mises a jour progressives (il faut un Deployment/ReplicaSet).

## C. Exposition du Pod via un Service

Fichiers YAML :
- `k8s/service.yaml` (Service ClusterIP sur le port 3000)
- `k8s/pod.yaml` (labels utilises par le Service)

Commandes utilisees :
- `kubectl apply -f k8s/pod.yaml`
- `kubectl apply -f k8s/service.yaml`
- `kubectl get svc -n tp-devops-calculatrice`
- `kubectl port-forward -n tp-devops-calculatrice svc/mon-app-js-svc 3000:3000`

Reponses :
1. Le Service fournit un point d'acces stable pour joindre le Pod et load-balancer entre pods si besoin.
2. Si l'IP du Pod change, le Service continue de fonctionner car il selectionne les Pods via labels.
3. Les labels etiquettent les ressources et les selectors permettent de cibler celles qui correspondent (ex: associer un Service aux Pods).

## D. Externalisation de la configuration avec ConfigMap

Fichiers YAML :
- `k8s/configmap.yaml` (LOG_LEVEL, REDIS_HOST)
- `k8s/pod.yaml` (variables d'environnement via ConfigMap)

Commandes utilisees :
- `kubectl apply -f k8s/configmap.yaml`
- `kubectl apply -f k8s/pod.yaml`
- `kubectl delete pod mon-app-js-pod -n tp-devops-calculatrice`
- `kubectl apply -f k8s/pod.yaml` (recreation pour injecter la ConfigMap)
- `kubectl describe pod mon-app-js-pod -n tp-devops-calculatrice`

Reponses :
1. La config ne doit pas etre dans l'image pour garder une image unique et reutilisable selon les environnements (dev, test, prod).
2. Modifier une ConfigMap ne met pas a jour automatiquement les variables d'environnement deja chargees dans un Pod.
3. Il faut redemarrer les Pods si la config doit etre rechargee (ou utiliser un mecanisme de reload applicatif).

Note :
- Un Pod deja cree ne peut pas etre mis a jour pour ajouter des variables d'environnement, il faut le recreer.

## E. Gestion des informations sensibles avec Secret

Fichiers YAML :
- `k8s/secret.yaml` (mot de passe Redis)
- `k8s/pod.yaml` (REDIS_PASSWORD via Secret)

Commandes utilisees :
- `kubectl apply -f k8s/secret.yaml`
- `kubectl delete pod mon-app-js-pod -n tp-devops-calculatrice`
- `kubectl apply -f k8s/pod.yaml`
- `kubectl describe pod mon-app-js-pod -n tp-devops-calculatrice`

Reponses :
1. Une ConfigMap contient de la config non sensible, un Secret est destine aux donnees sensibles (encodage base64, droits plus stricts possibles).
2. Par defaut, un Secret n'est pas chiffre en etcd sans configuration specifique (il faut activer l'encryption at rest et limiter les droits).
3. Kubernetes ne redemarre pas automatiquement les Pods apres modification d'un Secret pour eviter des redemarrages non maitrisés et parce que la mise a jour n'est pas toujours necessaire.

## F. Deploiement du service Redis

Fichiers YAML :
- `k8s/redis-deployment.yaml` (Deployment Redis)
- `k8s/redis-service.yaml` (Service ClusterIP redis-service)
- `k8s/configmap.yaml` (REDIS_HOST=redis-service)

Commandes utilisees :
- `kubectl apply -f k8s/redis-deployment.yaml`
- `kubectl apply -f k8s/redis-service.yaml`
- `kubectl apply -f k8s/configmap.yaml`
- `kubectl delete pod mon-app-js-pod -n tp-devops-calculatrice`
- `kubectl apply -f k8s/pod.yaml`
- `kubectl get pods -n tp-devops-calculatrice`
- `kubectl get svc -n tp-devops-calculatrice`
- `kubectl logs mon-app-js-pod -n tp-devops-calculatrice`

Reponses :
1. Redis est une base cle-valeur en memoire, utile comme cache, base rapide ou broker.
2. Il fonctionne avec un modele cle/valeur en RAM et peut persister sur disque si besoin.
3. Dans ce projet, Redis centralise les donnees pour garder l'historique et partager l'etat entre pods.
4. Redis ne doit pas etre expose a l'exterieur pour eviter les acces non autorises et limiter la surface d'attaque.
5. L'application utilise le nom du Service car l'IP d'un Pod ou d'un Service peut changer; le DNS reste stable.
6. Un Redis expose en externe serait accessible depuis l'exterieur et poserait des risques de securite et de couts.

## G. Deploiement final via un Deployment

Fichier YAML :
- `k8s/deployment.yaml` (3 replicas, probes, ConfigMap/Secret)

Commandes utilisees :
- `kubectl apply -f k8s/deployment.yaml`
- `kubectl delete pod mon-app-js-pod -n tp-devops-calculatrice`
- `kubectl get deploy -n tp-devops-calculatrice`
- `kubectl get pods -n tp-devops-calculatrice`

Reponses :
1. Un Pod est une instance unique, un Deployment gere des replicas et assure la disponibilite et les mises a jour.
2. Kubernetes recree les Pods car le Deployment (via ReplicaSet) maintient l'etat desire.
3. Un redemarrage de conteneur garde le meme Pod, une recreation de Pod change l'objet (nouvel IP, nouveaux metadonnees).

Validation :
- Deployment mon-app-js en 3/3 (pods Running).

## Questions de synthese

1. Progression logique Pod -> Service -> Deployment : on part d'un Pod pour executer l'app, on ajoute un Service pour un acces stable, puis un Deployment pour la haute dispo et les mises a jour.
2. Kubernetes apporte l'orchestration : auto-reparation, mise a l'echelle, deploiements progressifs, reseau/service discovery, et separation config/secret.
3. L'auto-guerison est assuree par le Deployment via le ReplicaSet (controleur).
4. Bonnes pratiques appliquees : namespace dedie, Service ClusterIP interne, ConfigMap/Secret pour la config, probes liveness/readiness, replicas pour la HA.

## Captures realisees (commandes)

- `kubectl get nodes`
- `kubectl apply -f k8s/namespace.yaml`
- `kubectl get ns`
- `kubectl apply -f k8s/pod.yaml`
- `kubectl get pods -n tp-devops-calculatrice`
- `kubectl apply -f k8s/service.yaml`
- `kubectl get svc -n tp-devops-calculatrice`
- `kubectl port-forward -n tp-devops-calculatrice svc/mon-app-js-svc 3000:3000`
- `kubectl apply -f k8s/configmap.yaml`
- `kubectl apply -f k8s/secret.yaml`
- `kubectl apply -f k8s/redis-deployment.yaml`
- `kubectl apply -f k8s/redis-service.yaml`
- `kubectl apply -f k8s/deployment.yaml`
- `kubectl get deploy -n tp-devops-calculatrice`
