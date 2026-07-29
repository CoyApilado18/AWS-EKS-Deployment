# Context 
### Create a Kubernetes cluster in AWS EKS.

# Goals
- Create a kubernetes cluster using EKS and deploy a sample containerized application. 
- Use ECR as the container registry.

# Commands and Notes
### Assuming you already have an existing AWS Account.

### Launch and connect to an EC2 instance.
#### In your AWS account, search and go to EC2, 
- Name your EC2 instance, 
- Image = Amazon Linux 2023 (free tier image)
- Instance type= t3 micro
- Keep Networking section and default security group which allows SSH traffic from anywhere (0.0.0.0/0) not a best practice but just to make connection easier later on, leave the default storage settings and launch instance. 
- To connect to your ec2 instance you can use EC2 instance connect for quick ssh or
- Create a key pair and you can use whatever ssh tool to connect to your ec2 instance or just the native ssh OpenSSH in your terminal. For SSH tool, I prefer Tabby, an open-source terminal emulator available directly for Linux. For this demo, I'll just use my native ssh in my Ubuntu terminal.
- Launch a terminal and lock down the file permission for your key pair 
chmod 400  <your-aws-key-pair.pem>
- Grab your EC2 instance's public IPv4 address and ec2 instance username and establish ssh connection then accept the Host Fingerprint.
ssh -i <your-aws-key-pair.pem> <ec2-instance-uname>@<ec2-public-IPv4-address>

### Launch an EKS cluster
- Install eksctl in the terminal
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv -v /tmp/eksctl /usr/local/bin
- Check the version
eksctl version

### Create an IAM Role for your EC2 insance
#### In AWS console go to IAM Role: 
- Select Role > Create Role.
- Trusted entity type = AWS service.
- Use case = EC2 > click Next.
- Permissions policies = AdministratorAccess (Just for demo we'll use AdministratorAccess but we should always follow the "principle of least privilege").
- Make sure the AdministratorAccess option is checked and select Next then enter a short description. 
- Create Role.

### Attach IAM Role to the EC2 instance
- In the EC2 intance console select your EC2 instance > Actions > Security > Modify IAM Role then select the IAM Role created above.

### Create EKS Cluster
eksctl create cluster \
--name coy-eks-cluster \
--nodegroup-name coy-eks-nodegroup \
--node-type t3.micro \
--nodes 3 \
--nodes-min 1 \
--nodes-max 3 \
--version 1.33 \
--region us-east-1




