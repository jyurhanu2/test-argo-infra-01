### deployment

- cd 3.deployment
- kubectl apply -f 1.deploy-basic.yml
- kubectl get deploy
- kubectl get rs
- kubectl get pod
- kubectl get pod --show-labels
- kubectl get rs --show-labels
- kubectl scale deploy my-deploy --replicas=5
- kubectl get rs --show-labels 
- kubectl describe deploy my-deploy
- kubectl scale deploy my-deploy --replicas=3
- kubectl aplly -f 1.deploy-basic.yml
- kubectl get pod --show-labels
- kubectl get rs --show-labels
- kubectl describe deploy my-deploy
- kubectl describe pod | findstr "Image:"
- kubectl apply -f 1.deploy-basic.yml
- kubectl get rs --show-labels
- kubectl describe deploy my-deploy
- kubectl delete deploy my-deploy

- kubectl get namespace
- kubectl create namespace prod
- kubectl create namespace stage
- kubectl get namespace

### 2.deploy

- kubectl apply -f 2.deploy-prod.yml
- kubectl get deploy -n prod
- kubectl apply -f 3.deploy-stage.yml
- kubectl get deploy -n stage
- kubectl get pod -n prod
- kubectl get rs -n prod
- kubectl get rs
- kubectl get deploy --all-namespace
- kubectl get pod -o wide -n stage