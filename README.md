# 🤖 Robot-Shop Microservices Deployment on Amazon EKS (2025 Edition)

This repository contains a complete, production-ready deployment of the **Robot-Shop** microservices application on **Amazon Elastic Kubernetes Service (EKS)** using:

- AWS Load Balancer Controller (ALB Ingress)
- IAM Roles for Service Accounts (IRSA)
- EBS CSI Driver (for dynamic storage provisioning)
- Helm Charts
- eksctl
- Kubernetes networking & routing best practices

- Robot-Shop is a cloud-native microservices demo application that simulates an e-commerce platform.  
Deploying it on EKS provides a real-world scenario to practice DevOps, Kubernetes, and AWS cloud engineering skills.

-----

# 🚀 Project Overview

This project demonstrates how to:

- Deploy a multi-service application using Helm
- Configure an EKS cluster with the right node sizing
- Integrate IAM with Kubernetes using IRSA
- Install and configure the AWS Load Balancer Controller
- Expose Kubernetes workloads using **ALB Ingress**
- Enable persistent storage using the **EBS CSI Driver**
- Troubleshoot common EKS/Ingress issues

Ideal for:

- Cloud Engineers  
- DevOps Engineers  
- Solutions Architects  
- SAA-C03 / DVA / DevOps Pro learners  
- Anyone building production workloads on AWS

------

# 📌 Architecture Diagram
<img width="1200" height="928" alt="1_z5fKfkqatiV9qVCdUTgdpA" src="https://github.com/user-attachments/assets/0fbd0b0b-5e31-4485-8d4f-428ac12bc0e0" />


This diagram best aligns with your implementation, showing:

- ALB at the edge  
- Ingress Controller routing  
- Kubernetes Services  
- Robot-Shop pods  
- Amazon EKS worker nodes  
- IAM + IRSA relationships

-------

# 🧰 Prerequisites
Ensure the following tools are installed locally:

| Tool | Description | Install Link |
|------|-------------|--------------|
| **AWS CLI (v2+)** | Manage AWS resources | https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html |
| **kubectl** | Kubernetes CLI | https://kubernetes.io/docs/tasks/tools |
| **eksctl** | EKS cluster automation | https://eksctl.io |
| **Helm (v3)** | Kubernetes package manager | https://helm.sh |
| **AWS Account** | Required to create EKS cluster | N/A |
| **IAM Admin Permissions** | For IRSA, ALB controller, and CSI driver | N/A |

Optional but recommended:

- VS Code (YAML validation)
- jq (JSON processing)
- GitHub repository for storing YAML manifests

--------

# 🏗 Step 1 — Create an EKS Cluster
Robot-Shop runs over 13 microservices, and EKS system components use 6–8 pods.  
To avoid pod capacity issues, use **t3.medium** (not t3.small or t2.micro).

```bash
eksctl create cluster \
  --name my-cluster \
  --region eu-west-3 \
  --nodegroup-name my-nodegroup \
  --node-type t3.small \
  --nodes 3 \
  --nodes-min 2 \
  --nodes-max 3
```
This will create an EKS Cluster along with the node-group

<img width="1158" height="724" alt="Screenshot 2025-12-13 at 10 57 21" src="https://github.com/user-attachments/assets/cd6fa3fe-142c-46b3-92dd-3e332f5188bc" />

Why t3.small?
To stay within the free tier

For more pods capacity, i used 3 nodes as desired and 3 nodes as maximum (for development exnvironment). In production max should be above desires, say 5.

-------
# 🔐 Step 2 — Associate IAM OIDC Provider
1. EKS uses OIDC + IRSA to allow Kubernetes pods (like the ALB controller)
to assume AWS IAM roles securely.

```bash
export cluster_name=my-cluster

oidc_id=$(aws eks describe-cluster \
  --name $cluster_name \
  --query "cluster.identity.oidc.issuer" \
  --output text | cut -d '/' -f 5)
```
2. Check if OIDC already exists:
```bash
aws iam list-open-id-connect-providers | grep $oidc_id
````
3. if missing
```bash
eksctl utils associate-iam-oidc-provider \
  --cluster $cluster_name \
  --approve
```
<img width="962" height="156" alt="Screenshot 2025-12-13 at 11 00 45" src="https://github.com/user-attachments/assets/9362601f-bd0f-42e2-b360-3c52032f4b74" />


------

# 🌐 Step 3 — Install AWS Load Balancer Controller (ALB Ingress)

The ALB Controller manages:
- ALB creation
- Target groups
- Listener rules
- Ingress routing

3.1 Download latest IAM policy
(Older policies cause AccessDenied errors.)
```bash
curl -o iam_policy.json \
 https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/main/docs/install/iam_policy.json
```
3.2 Create IAM policy
```bash
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam_policy.json
```
3.3 Create service account + IAM role via IRSA
```bash
eksctl create iamserviceaccount \
  --cluster=$cluster_name \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --role-name AmazonEKSLoadBalancerControllerRole \
  --attach-policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve
````
<img width="1371" height="371" alt="Screenshot 2025-12-13 at 11 05 24" src="https://github.com/user-attachments/assets/b95056c4-01a1-481a-95a5-9a4efa9328ef" />

3.4 Install controller with Helm
```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update
```
```bash
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=$cluster_name \
  --set region=eu-west-3 \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set vpcId=<YOUR-VPC-ID>
```
<img width="932" height="285" alt="Screenshot 2025-12-13 at 11 10 13" src="https://github.com/user-attachments/assets/6970ee94-2f4e-4124-886d-640dc375de0e" />

Check status:
```bash
kubectl get pods -n kube-system | grep aws-load-balancer-controller
```
<img width="861" height="86" alt="Screenshot 2025-12-13 at 11 10 47" src="https://github.com/user-attachments/assets/ce1323c7-dba2-452d-a383-b0234d56e032" />

-----

# 💾 Step 4 — Install EBS CSI Driver (Recommended)
Enables dynamic provisioning of EBS-backed PersistentVolumes.

4.1 Create IAM role
```bash
eksctl create iamserviceaccount \
  --cluster=$cluster_name \
  --namespace=kube-system \
  --name=ebs-csi-controller-sa \
  --role-name AmazonEKS_EBS_CSI_DriverRole \
  --role-only \
  --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
  --approve
```
<img width="1240" height="448" alt="Screenshot 2025-12-13 at 11 24 11" src="https://github.com/user-attachments/assets/ff9dbc4c-67da-4393-84e9-347d47537d93" />

4.2 Create addon
```bash
eksctl create addon \
  --name aws-ebs-csi-driver \
  --cluster $cluster_name \
  --service-account-role-arn arn:aws:iam::<ACCOUNT_ID>:role/AmazonEKS_EBS_CSI_DriverRole \
  --force
```
<img width="1434" height="229" alt="Screenshot 2025-12-13 at 11 26 23" src="https://github.com/user-attachments/assets/2017a73c-28f7-40c7-a4d1-e5d182a747c6" />


------

# 🛠 Step 5 — Deploy Robot-Shop Using Helm

```bash
git clone https://github.com/Dekasrepo/Robot-Shop-Microservices-Deployment-on-Amazon-EKS-2025-Edition-.git
cd RobotShop-Project/EKS/helm

kubectl create namespace robot-shop
helm install robot-shop --namespace robot-shop .
```
To view namespace
```bash
kubectl get ns
```
<img width="491" height="134" alt="Screenshot 2025-12-13 at 11 31 57" src="https://github.com/user-attachments/assets/ea1e553d-ace8-4e0f-8c2d-2bfba36e0963" />


View pods:
```bash
kubectl get pods -n robot-shop
```

Ensure all the pods are running if not troubleshoot the issues.

<img width="607" height="334" alt="Screenshot 2025-12-13 at 11 32 43" src="https://github.com/user-attachments/assets/88b7666e-b7a5-4001-bef6-f5cd735cbf23" />


-------
# 🌍 Step 6 — Create ALB Ingress

Apply:
```bash
kubectl apply -f ingress.yaml
```
This will create a Load Balancer on the AWS console.

<img width="1199" height="348" alt="Screenshot 2025-12-13 at 16 10 08" src="https://github.com/user-attachments/assets/ca788fbf-b24d-40da-a1a0-71045d4ec974" />



Retrieve ALB address:
```bash

kubectl get ingress -A
```
<img width="1169" height="134" alt="Screenshot 2025-12-13 at 11 36 34" src="https://github.com/user-attachments/assets/1e7f747f-d607-4476-894e-963e38fa10c4" />

<img width="1211" height="736" alt="Screenshot 2025-12-13 at 11 41 33" src="https://github.com/user-attachments/assets/8062e4da-129f-4ebd-8af6-09be97376cb5" />


Paste the DNS-name on your favourite browser and access the application.

<img width="1340" height="795" alt="Screenshot 2025-12-13 at 11 38 04" src="https://github.com/user-attachments/assets/8942e6c8-13f2-425f-b91d-b880fd64eb56" />


Register and login into the application.

<img width="1343" height="752" alt="Screenshot 2025-12-13 at 11 38 51" src="https://github.com/user-attachments/assets/2a177902-c8ff-4fae-a174-954ca72edea3" />


Add Robots to Cart

<img width="1354" height="858" alt="Screenshot 2025-12-13 at 11 39 06" src="https://github.com/user-attachments/assets/21f4a6fe-ddd1-4a82-82a6-eb29a1738f6b" />

<img width="1366" height="855" alt="Screenshot 2025-12-13 at 11 39 37" src="https://github.com/user-attachments/assets/16e61998-6641-496a-8433-1793db942017" />


And pay the amount

<img width="1367" height="860" alt="Screenshot 2025-12-13 at 11 40 58" src="https://github.com/user-attachments/assets/2aa100bb-96ec-41b9-8b14-ff9ca929c536" />

--------

# 🧩 Troubleshooting 

❌ ALB shows 404 Fixed Response

Cause: outdated IAM policy
Fix: update IAM policy using latest version from AWS repo.

❌ Ingress has no ADDRESS

Check controller events:
```bash
kubectl describe ingress robot-shop -n robot-shop
```

❌ Pods not scheduling (Too Many Pods)

Solution: use t3.medium and at least 3 nodes.

-------

# 🎉 Deployment Complete

You now have a fully working EKS cluster with:
Microservices running in Kubernetes
ALB routing external traffic
Automated IAM via IRSA
Persistent storage driver
Production-grade networking

--------
# 📫 Author
If you found this helpful, connect on LinkedIn or Medium!
Linkedin: https://www.linkedin.com/in/jane-obikwelu/ 
Medium: https://medium.com/@janeobikwelu 


