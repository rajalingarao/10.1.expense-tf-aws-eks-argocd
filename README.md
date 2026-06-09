# How to delete unnecessary files: 

```
for d in 00-vpc/ 10-sg/ 30-bastion/ 40-eks/; do
  echo "Removing from $d:"
  echo "  $d/.terraform"
  echo "  $d/.terraform.lock.hcl"
  rm -rf "$d/.terraform" "$d/.terraform.lock.hcl"
  echo "deleted files from $d"
done
```
# Infrastructure creation and deletion

```
for i in 00-vpc/ 10-sg/ 30-bastion/ 40-eks/ ; do cd $i; terraform init; cd .. ; done 
```
```
for i in 00-vpc/ 10-sg/ 30-bastion/ 40-eks/  ; do cd $i; terraform plan; cd .. ; done 
```
```
for i in 00-vpc/ 10-sg/ 30-bastion/ 40-eks/  ; do cd $i; terraform apply -auto-approve; cd .. ; done 
```
```
for i in 40-eks/ 30-bastion/ 10-sg/ 00-vpc/; do cd $i; terraform destroy -auto-approve; cd .. ; done 
```

### Admin activities

**Bastion**
* SSH to bastion host
* run below command and configure the credentials.
```
aws configure
```
* get the kubernetes config using below command
```
aws eks update-kubeconfig --region us-east-1 --name expense-dev
```
* Now you should be able to connect K8 cluster
```
kubectl get nodes
```

**RDS**:
* Connect to RDS using bastion:
```
mysql -h mysql.lithesh.shop -u root -pExpenseApp1
```


argocd documentation:
-------------------------------
https://argo-cd.readthedocs.io/en/stable/

kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml


k9s:
------------
https://github.com/derailed/k9s

Via Webi for Linux and macOS
curl -sS https://webinstall.dev/k9s | bash


Install Argocd CLI:
-----------------------------
https://argo-cd.readthedocs.io/en/stable/cli_installation/

curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64

https://argo-cd.readthedocs.io/en/stable/getting_started/
argocd admin initial-password -n argocd


We can open argocd on browser using load balancer service.

username: admin
password: 

Managing the cluster:
create a repo called eks-cluster-argocd

git clone eks-cluster-argocd url

everything is application inside argocd. It has source(github), destination is EKS cluster