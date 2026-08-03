# Context 
### Create a Kubernetes cluster in AWS EKS and deploy a containerized application. This is an ecommerce website using PHP:7.4 and the MariaDB image 10.5 for the database. See github repo https://github.com/CoyApilado18/learning-app-ecommerce-K8s-Resume-Challenge.git

# Goals
- Setup Kubernetes in a Public Cloud via AWS EKS and expose the website via a Kubernetes Service with type LoadBalancer having an accessible URL of the ecommerce app. 
- Use ECR as the container registry.

# Commands and Notes
### This demo assumed you already have an existing AWS Account.

### 1. Launch and connect to an EC2 instance.
#### In your AWS account, search and go to EC2, 
- Name your EC2 instance 
- Image = Amazon Linux 2023 (free tier image)
- Instance type= t3 micro
- Keep Networking section and default security group which allows SSH traffic from anywhere (0.0.0.0/0) not a best practice but just to make connection easier later on, leave the default storage settings and launch instance. 
- To connect to your ec2 instance you can use EC2 instance connect for quick ssh or
- Create a key pair and you can use whatever ssh tool to connect to your ec2 instance or just the native ssh OpenSSH in your terminal. For SSH tool, I prefer Tabby, an open-source terminal emulator available directly for Linux. For this demo, I'll just use my native ssh in my Ubuntu terminal.
- Launch a terminal and lock down the file permission for your key pair.  
```bash
chmod 400  <your-aws-key-pair.pem>
```

- Grab your EC2 instance's public IPv4 address and ec2 instance username and establish ssh connection then accept the Host Fingerprint.  
```bash
ssh -i your-aws-key-pair.pem ec2-instance-uname@ec2-public-IPv4-address
```
#### Launch an EKS cluster
- Install eksctl in the terminal  
```bash
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp  
sudo mv -v /tmp/eksctl /usr/local/bin
```

- Check the version  
```bash
eksctl version
```

#### Create an IAM Role for your EC2 insance. In AWS console go to IAM Role: 
- Select Role > Create Role.
- Trusted entity type = AWS service.
- Use case = EC2 > click Next.
- Permissions policies = AdministratorAccess (Just for demo we'll use AdministratorAccess but we should always follow the "principle of least privilege").
- Make sure the AdministratorAccess option is checked and select Next then enter a short description. 
- Create Role.

#### Attach IAM Role to the EC2 instance
- In the EC2 intance console select your EC2 instance > Actions > Security > Modify IAM Role then select the IAM Role created above.

#### Create EKS Cluster 
- This'll setup an EKS cluster named coy-eks-cluster, a node group named coy-eks-nodegroup, start with 3 EC2 instances (nodes) type = t3.micro specs (free tier), and automatically scale between 1(minimum) and 3nodes (max) based on demand.  
```bash
eksctl create cluster \
--name coy-eks-cluster \
--nodegroup-name coy-eks-nodegroup \
--node-type t3.micro \
--nodes 3 \
--nodes-min 1 \
--nodes-max 3 \
--version 1.33 \
--region us-east-1  
```
![image alt](https://github.com/CoyApilado18/AWS-EKS-Deployment/blob/60842cd84ab2c7c2775f4721a3e95a04dc00a178/images/EKS-cluster-creation-success.png)

- Check version  
```bash
eksctl version 
```

### 2. Setup Kubernetes Deployment
#### SSH to the EC2 instance and install Git and verify you've installed Git successfully.  
```bash
sudo dnf update  
sudo dnf install git -y  
git --version
```

- Configure Git  
```bash
git config --global user.name "your-name"  
git config --global user.email "your-email"
```
- Clone the repo for an ecommerce webapp.  
```bash
git clone https://github.com/CoyApilado18/learning-app-ecommerce-K8s-Resume-Challenge.git
```
#### Install and start docker then check the status.
```bash
sudo yum installl docker -y  
sudo service docker start  
sudo service docker status
```

- Check your username in the terminal and give Docker roo-level access and make sure your user has been added to Docker group.
```bash
whoami  
sudo usermod -a -G docker <username>  
groups ec2-user
```
### 3. Push the container image to Amazon ECR and in AWS console go to ECR and verify the ecomwebapp repository is created. 
- Create a new ECR repository  
```bash
aws ecr create-repository \
  --repository-name ecomwebapp \
  --image-scanning-configuration scanOnPush=true \  
```

![image alt](https://github.com/CoyApilado18/AWS-EKS-Deployment/blob/60842cd84ab2c7c2775f4721a3e95a04dc00a178/images/ECR-output.png)

- In the AWS ECR console click on "View push commands" and copy the first command then run it in the terminal. This i to authenticate and login to our ECR. Example command below:  
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 390844782909.dkr.ecr.us-east-1.amazonaws.com
```

- The second command is to build the image. The Dockerfile is in the docs dir.  
```bash
docker build -t <name-your-image> -f docs/Dockerfile .
```

- After the build completes, tag your image so you can push the image to this repository:  
```bash
docker tag ecomwebapp:latest 390844782909.dkr.ecr.us-east-1.amazonaws.com/ecomwebapp:v1
```

- Copy the last push commands to push to ECR. Example command below:  
```bash
docker push 390844782909.dkr.ecr.us-east-1.amazonaws.com/ecomwebapp:v1
```

- In the AWS ECR console under Repositories you should see the image exist in the ECR

### 4. Setup ecomwebapp for deployment 
- Install kubectl utility  
```bash
sudo curl -o /usr/local/bin/kubectl \
https://s3.us-west-2.amazonaws.com/amazon-eks/1.31.0/2024-09-12/bin/linux/amd64/kubectl
```

- Give permission to use kubectl and check if you have installed it properly.  
```bash
sudo chmod +x /usr/local/bin/kubectl  
kubectl version
```

- From the ECR ecomwebapp repo, copy the URI of Docker image. Then head over to the kubernetes/ecomwebapp/ dir. Modify the website-deployment.yaml file image and paste the URI copied from the ecomwebapp repo.  
```bash
vi website-deployment.yaml  
```
output:  
spec.containers.image: 390844782909.dkr.ecr.us-east-1.amazonaws.com/ecomwebapp:v1  

- Apply the manifest files in order; db first then the webapp  
```bash
k apply -f ecomdb/  
```

![image alt](https://github.com/CoyApilado18/AWS-EKS-Deployment/blob/60842cd84ab2c7c2775f4721a3e95a04dc00a178/images/ecomdb-success.png)  

and  
```bash
k apply -f ecomwebapp/  
```
![image alt](https://github.com/CoyApilado18/AWS-EKS-Deployment/blob/60842cd84ab2c7c2775f4721a3e95a04dc00a178/images/ecomwebapp-success.png)

- Verify objects created and your EXTERNAL-IP loadbalancer  

![image alt](https://github.com/CoyApilado18/AWS-EKS-Deployment/blob/60842cd84ab2c7c2775f4721a3e95a04dc00a178/images/eks-k8s-objects-created.png)

### Setup access to your cluster nodes.  
- EKS console > select "your-eks-cluster" > Compute > Node groups select "your-node-group". Banner says "Your current IAM principal doesn’t have access to Kubernetes objects on this cluster." This is because you don't have permission to see the nodes inside. The AWS IAM role we created are only access to your AWS resources and Kubernetes has its own way of managing access to the cluster.  
- In the EC2 instance command line, run the below to give yourself access to your k8s cluster. You can find your ARN in IAM > IAM Users (click on your user) ? Summary > ARN  
```bash
eksctl create iamidentitymapping --cluster nextwork-eks-cluster --arn your-user-arn --group system:masters --username admin --region your-region-code   
```
![image alt](https://github.com/CoyApilado18/AWS-EKS-Deployment/blob/f0ce93a82ef9402a1d4bcbefdf2c6a73a22306f7/images/eks-node-group-permission-output.png)

### Finish product. Open a browser and access your website using the loadbalancer External-IP.  
![image alt](https://github.com/CoyApilado18/AWS-EKS-Deployment/blob/c81e8f90d0f1365e7a7fb4d7b22159fc6c610034/images/Website-EKS-ui.png)


### Once done, Do not forget to delete your cluster and EC2 instance. 2 ways to delete your eks cluster:  
- In the UI, go to CloudFormation > click radio button beside your-eks-nodegroup > Delete stack. Once this is deleted successfully, follow the same steps to delete your eks-cluster in the same page.
- Or in the terminal just run:  
```bash
eksctl delete cluster --name name-of-eks-cluster --region your-region-code  
```

![image alt](https://github.com/CoyApilado18/AWS-EKS-Deployment/blob/c81e8f90d0f1365e7a7fb4d7b22159fc6c610034/images/eks-cluster-delete-success.png)  

- Once your EKS cluster is deleted successfully, delete your EC2 Instance: EC2 console > Select the checkbox next to your instance name > Instance state > Terminate (delete) instance.

