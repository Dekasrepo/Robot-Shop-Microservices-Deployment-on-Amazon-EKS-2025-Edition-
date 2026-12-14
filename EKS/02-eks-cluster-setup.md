# Create an EKS cluster with a managed node group

Run the commands from a terminal with AWS CLI credentials configured for the intended AWS account and region. This example creates an EKS cluster and a managed EC2 node group; it does **not** create a Fargate-only cluster.

```bash
CLUSTER_NAME=robot-shop-demo
AWS_REGION=eu-west-3

 eksctl create cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --nodegroup-name robot-shop-workers \
  --node-type t3.medium \
  --nodes 3 \
  --nodes-min 2 \
  --nodes-max 3
```

Adjust the instance type and node count to the resource requests of the workloads. This is a learning-cluster example, not a production sizing recommendation. EKS, EC2, load balancer, EBS, public IPv4, and data-transfer charges may apply. Check current AWS pricing before creating resources.

## Delete the cluster when finished

Only run this after confirming the cluster name and region. Deleting the cluster does not replace checking for separately-created resources that may remain billable.

```bash
eksctl delete cluster --name "$CLUSTER_NAME" --region "$AWS_REGION"
```
