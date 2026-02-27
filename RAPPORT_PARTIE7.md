# Partie 7 - Gestion de l'etat et applications scalables (rapport)

## Etape 0 - Mise a jour du code pour les tests de charge

Fichier modifie :
- `app-backend.js` (endpoint `/heavy` avec message explicatif et charge CPU)

Remarque :
- L'activation se fait via `FEATURE_HEAVY=true` dans la ConfigMap.

## A. Scalabilite automatique avec HPA

Fichiers YAML :
- `k8s/deployment.yaml` (ajout requests/limits CPU/RAM)
- `k8s/hpa.yaml` (HPA min 2 / max 6 / 60% CPU)
- `k8s/configmap.yaml` (ajout `FEATURE_HEAVY`)

Commandes utilisees (exemple) :
- `kubectl apply -f k8s/configmap.yaml`
- `kubectl apply -f k8s/deployment.yaml`
- `kubectl apply -f k8s/hpa.yaml`
- `kubectl get hpa -n tp-devops-calculatrice`
- `kubectl get pods -n tp-devops-calculatrice -w`

Prerquis metrics-server :
- `kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml`
- Patch TLS (si TARGETS <unknown> en local) :
  `kubectl patch deployment metrics-server -n kube-system --type='json' -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'`

Test de charge (apres port-forward) :
- `kubectl port-forward -n tp-devops-calculatrice svc/mon-app-js-svc 8081:3000`
- `while($true) { curl http://localhost:8081/heavy?ms=500; Start-Sleep -Milliseconds 100 }`

Reponses :
1. Le HPA ne scale pas immediatement a cause d'une fenetre de stabilisation (cooldown) qui evite les oscillations.
2. Un HPA base uniquement sur le CPU est insuffisant pour des transferts massifs (I/O, reseau, latence), car la saturation peut venir d'autres ressources.

## B. Auto-healing et haute disponibilite

Commandes utilisees :
- `kubectl get pods -n tp-devops-calculatrice -w`
- `kubectl delete pod <pod-name> -n tp-devops-calculatrice`
- `kubectl describe deployment mon-app-js -n tp-devops-calculatrice`

Reponses :
1. Le Pod est recree automatiquement par le ReplicaSet.
2. L'IP change au redemarrage, mais l'acces reste stable via le Service.
3. Le ReplicaSet maintient le nombre de replicas (sous controle du Deployment).

## C. Mises a jour fluides (rolling update) et rollback

Commandes utilisees :
- `kubectl set image deployment/mon-app-js mon-app-js=mon-app-js:2.0 -n tp-devops-calculatrice`
- `kubectl rollout status deployment/mon-app-js -n tp-devops-calculatrice`
- `kubectl set image deployment/mon-app-js mon-app-js=mon-app-js:non-existant -n tp-devops-calculatrice`
- `kubectl rollout undo deployment/mon-app-js -n tp-devops-calculatrice`

Reponses :
1. Les readiness probes evitent d'envoyer du trafic sur des Pods pas encore prets.
2. `maxSurge` = nombre de Pods supplementaires crees pendant la mise a jour.
3. `maxUnavailable` = nombre maximal de Pods indisponibles pendant la mise a jour.

## D. Gestion de l'etat : Redis avec StatefulSet

Fichiers YAML :
- `k8s/redis-headless.yaml` (Service headless)
- `k8s/redis-statefulset.yaml` (StatefulSet Redis + PVC)

Commandes utilisees :
- `kubectl apply -f k8s/redis-headless.yaml`
- `kubectl apply -f k8s/redis-statefulset.yaml`
- `kubectl get pods -n tp-devops-calculatrice`

Test de persistance :
- `kubectl exec -it redis-0 -n tp-devops-calculatrice -- redis-cli`
- `set test "DevOps_Power"`
- `kubectl delete pod redis-0 -n tp-devops-calculatrice`
- `kubectl exec -it redis-0 -n tp-devops-calculatrice -- redis-cli`
- `get test`

Reponses :
1. Le Service headless fournit un DNS stable par Pod (ex: redis-0.redis-service).
2. Le Pod cree s'appelle `redis-0`.
3. L'identite stable est critique pour la replication et le routage des donnees en cluster.
4. Avec 3 replicas, Kubernetes cree un PVC par Pod (pas un volume partage).
5. Le stockage persistant permet aux donnees de survivre aux redemarrages, contrairement a Docker seul.

## Captures Partie 7

- heavy_endpoint.jpg : appel /heavy en boucle (200 OK)
- hpa_created.jpg : kubectl get hpa
- pods_scaling.jpg : pods qui montent en charge
- top_pods.jpg : consommation CPU avec kubectl top
- auto_healing.jpg : suppression d'un pod et recreation
- rollout_status.jpg : suivi rollout status
- rollback.jpg : retour arriere apres image invalide
- statefulset_pods.jpg : presence de redis-0
- headless_service.jpg : service redis en ClusterIP None
- redis_persistence.jpg : donnees persistantes apres suppression du pod
