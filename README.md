<img width="1365" height="639" alt="pipeline main passed page" src="https://github.com/user-attachments/assets/80e13801-94dd-4e7c-9ea1-cdd82527109f" />

## Step 1: Create EC2 Instance

IAM user with **access keys and secret access keys**
## Step 2: Install ```AWS CLI```, ```Kubectl```, ```EKSCTL```:
 ```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

apt install unzip

unzip awscliv2.zip
```
- ```Kubectl``` - kubectl is the command-line tool used to interact with Kubernetes clusters.
```
curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.30.2/2024-07-12/bin/linux/amd64/kubectl

chmod +x kubectl

mv kubectl /usr/local/bin/kubectl
```    
- ```EKSCTL``` - eksctl is a command-line tool for managing Amazon EKS (Elastic Kubernetes Service) clusters.
```
curl -LO "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz"

tar -xzf eksctl_Linux_amd64.tar.gz

sudo mv eksctl /usr/local/bin/

eksctl version
```
## Step 3: Install GitLab Runner on Ubuntu 
```
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
```
## To install the latest version of GitLab Runner First update the package list.
```
sudo apt update
```
## Install the gitlab-runner.
```
sudo apt install gitlab-runner
```
## Now next we are going to register a runner.
```
sudo gitlab-runner register
```
<img width="1365" height="309" alt="gitlab runner registered" src="https://github.com/user-attachments/assets/c88b4d09-9887-4a48-9a7d-c8761f64dbc4" />

<img width="1365" height="636" alt="gitlab runner ui page" src="https://github.com/user-attachments/assets/67f5a01e-2ddf-4ab6-95af-0e27816f7b94" />

## Step 4: AWS Configure - 
        ○ Access Key - Your_Access_Key
        ○ Access Secret Key - Your Access_secret_key
        
## Step 5: Create EKS Cluster
```
eksctl create cluster --name nodejs-cloudwatch-project --region us-west-1 --node-type t3.micro --nodes-min 1 --nodes-max 2
```
## Step 6: Configure EKS Cluster
```
eksctl  create cluster --name flask-cloudwatch-project --region us-west-1
```

```
aws eks update-kubeconfig --name flask-cloudwatch-project --region us-west-1
```
## Step 7: Docker Installation 

```
sudo apt install docker.io -y
```

## Step 8: Give Permission Docker 

```
sudo usermod -aG docker $USER
sudo chmod 777 /var/run/docker.sock
```
<img width="1365" height="681" alt="masked variable secret" src="https://github.com/user-attachments/assets/b08ca609-9d84-46fd-a097-0961680390b7" />
<img width="1365" height="635" alt="44 times pipeline error" src="https://github.com/user-attachments/assets/ed97cb96-2b9f-4185-98ee-10f45c9144e2" />

## Step 9: Cloudwatch for Monitoring
```
curl https://raw.githubusercontent.com/aws-samples/amazon-cloudwatch-container-insights/main/k8s-quickstart/cwagent-custom-resource-definitions.yaml | kubectl apply --server-side -f -
```

```
curl https://raw.githubusercontent.com/aws-samples/amazon-cloudwatch-container-insights/main/k8s-quickstart/cwagent-operator-rendered.yaml | sed 's/{{cluster_name}}/'${ClusterName}'/g;s/{{region_name}}/'${RegionName}'/g' | kubectl apply -f -
```

