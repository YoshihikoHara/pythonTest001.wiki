git clone https://github.com/zalando/postgres-operator.git

cd postgres-operator

kubectl create namespace postgres

kubectl create -f manifests/configmap.yaml -n postgres

* 以下の各ファイルのnamespaceを"default"から"postgres"に変更

　・manifests/operator-service-account-rbac.yaml

　・ui/manifests/ui-service-account-rbac.yaml

　・ui/manifests/deployment.yaml
　
* ui/manifests/service.yamlのtypeを"LoadBalancer"に変更する

　・ui/manifests/service.yaml
　
* ui/manifests/deployment.yamlのTARGET_NAMESPACE に "*" を指定する

　
kubectl create -f manifests/operator-service-account-rbac.yaml

ubectl create -f manifests/postgres-operator.yaml -n postgres

kubectl create -f manifests/api-service.yaml -n postgres

kubectl get all -n postgres

kubectl apply -f ui/manifests/ui-service-account-rbac.yaml

kubectl apply -f ui/manifests/deployment.yaml

kubectl apply -f ui/manifests/service.yaml

kind: "postgresql"
apiVersion: "acid.zalan.do/v1"
metadata:
  name: "acid-my-cluster"
  namespace: postgres
  labels:
    team: acid
spec:
  teamId: "acid"
  postgresql:
    version: "13"
  numberOfInstances: 2
  enableMasterLoadBalancer: true
  volume:
    size: "2Gi"
  resources:
    requests:
      cpu: 100m
      memory: 100Mi
    limits:
      cpu: 500m
      memory: 500Mi



