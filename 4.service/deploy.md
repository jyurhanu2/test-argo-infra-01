### service

- cd 4.service
- kubectl get ns
- kubectl delete namespace deliverly
- kubectl create namespace deliverly
- kubectl get pod -n delivery
- kubectl get deploy -n delivery
- kubectl apply -f ./
- kubectl get pod -n delivery
- docker pull nginx:latest
- kubectl get po -n delivery -o wide
- kubectl apply -f ./
- kubectl get po -n delivery -o wide

### ClusterIp

- kubectl apply -f ./
- kubectl get svc -n delivery
- kubectl get endpoints -n delivery
- kubectl get pod -n deliver -o wide
- kubectl get pod -n delivery -o wide
- kubectl apply -f ./
- kubectl get pod -n deliver -o wide
- kubectl get endpoints -n delivery

### pod

- kubectl apply -f ./
- kubectl get pod
- kubectl exec -it pod-test -- sh
curl
curl front-svc.delivery:12345
exit
- kubectl delete namespace delivery
- kubectl get pod
- kubectl delete pod pod-test
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.1/deploy/static/provider/cloud/deploy.yaml
- kubectl get namespace
- kubectl get pod -n ingress-nginx


### ingress

- kubectl create namespace delivery
- kubectl apply -f ./
- kubectl get ingressClass
- kubectl get svc -n ingress-nginx
- kubectl get rs -n delivery
- kubectl get pod -n delivery
- kubectl get pod -n delivery -o wide
- kubectl delete namespace -n delivery
- kubectl delete namespace delivery
- kubectl apply -f ./
- kubectl get deploy -n delivery
- kubectl get nodes
- kubectl get namespace
- kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.1/deploy/static/provider/cloud/deploy.yaml
- kubectl get pod -n ingress-nginx 
- kubectl get namespace
- kubectl create namespace delivery
- kubectl get namespace
- kubectl apply -f ./
- kubectl get deploy -n delivery
- kubectl get svc -n delivery
-
- kubectl exec -n delivery nginx-deploy-5bfdd6b654-7xh8s -- sh -c "echo test01 > /usr/share/nginx/html/index.html"
- kubectl delete namespace delivery
- kubectl get pod
- kubectl delete pod pod-test
