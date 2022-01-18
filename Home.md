# Welcome to the KubernetesKOPS wiki!
Here we are going to learn how to create kubernetes cluster using KOPS(Kubernetes Operations).
## Requirements
1. Domain Name - Godaddy
2. Route53 Domain - create a hosted zone
3. S3 Bucket - create a s3 bucket for storing the state of cluster
4. Management Server - t2.micro  - for kops
5. KOPS Binary (cluster management) & Kubectl Binary (for cluster operations) 
Repo: https://github.com/kubernetes/kops/releases
wget https://github.com/kubernetes/kops/releases/download/v1.20.1/kops-linux-amd64

chmod 700 kops-linux-amd64

mv kops-linux-amd64 /usr/local/bin/kops

curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

chmod 700 kubectl

mv kubectl /usr/local/bin/

kubectl


6. SSH Private and Public keys : for assigning to master and server nodes 
ssh-keygen -- for the master and nodes login
7. AWS Access and secret key, AWS CLI

sudo apt install unzip -y 

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

unzip awscliv2.zip

sudo ./aws/install

aws configure 
Enter access key and secret key

1 master and 2 nodes
