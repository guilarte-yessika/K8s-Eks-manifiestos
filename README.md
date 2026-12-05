#  Despliegue
## Crear namespace
kubectl apply -f namespace.yaml

## Crear configuración
kubectl apply -f configmap.yaml

## Crear credenciales
kubectl apply -f mongodb-secret.yaml

## Crear base de datos
kubectl apply -f mongodb-deployment.yaml
kubectl apply -f mongodb-service.yaml

## Crear API
kubectl apply -f backend-deployment.yaml
kubectl apply -f backend-service.yaml

## Crear Frontend
kubectl apply -f frontend-deployment.yaml
kubectl apply -f frontend-service.yaml

---- Validaciones:

kubectl get deployments -n fintech

kubectl get pods -n fintech

kubectl get svc -n fintech

kubectl get pvc -n fintech

kubectl get configmap -n fintech

kubectl get secret -n fintech

