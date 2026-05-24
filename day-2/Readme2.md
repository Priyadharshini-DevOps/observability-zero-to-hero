Create EKS Cluster Access
Verify current IAM identity
aws sts get-caller-identity
Create EKS access entry
aws eks create-access-entry \
  --cluster-name observability \
  --principal-arn arn:aws:iam::192292427591:user/Nobel \
  --type STANDARD
Associate EKS admin access policy
aws eks associate-access-policy \
  --cluster-name observability \
  --principal-arn arn:aws:iam::192292427591:user/Nobel \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster
Configure kubectl Access
Update kubeconfig
aws eks update-kubeconfig \
  --name observability \
  --region us-east-1
Verify cluster access
kubectl get nodes

Expected before nodegroup creation:

No resources found
Associate IAM OIDC Provider
eksctl utils associate-iam-oidc-provider \
  --region us-east-1 \
  --cluster observability \
  --approve
Create Managed Nodegroup
eksctl create nodegroup \
  --cluster=observability \
  --region=us-east-1 \
  --name=observability-ng-private \
  --node-type=t3.medium \
  --nodes-min=2 \
  --nodes-max=3 \
  --node-volume-size=20 \
  --managed \
  --asg-access \
  --external-dns-access \
  --full-ecr-access \
  --appmesh-access \
  --alb-ingress-access \
  --node-private-networking
Verify Worker Nodes
kubectl get nodes

Expected:

NAME                          STATUS   ROLES    AGE   VERSION
ip-10-0-x-x.ec2.internal     Ready    <none>   ...
Optional Verification Commands
Verify OIDC provider
aws eks describe-cluster \
  --name observability \
  --region us-east-1 \
  --query "cluster.identity.oidc.issuer" \
  --output text
Check cluster info
kubectl cluster-info
Check namespaces
kubectl get ns
