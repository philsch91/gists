# AWS CLI

## Installation
```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "/tmp/awscliv2.zip"
mkdir -pv /tmp/awscliv2
unzip /tmp/awscliv2.zip -d /tmp/awscliv2
sudo /tmp/awscliv2/aws/install --update
which aws # /usr/local/bin/aws
aws --version
sudo rm -v /tmp/awscliv2.zip
sudo rm -rv /tmp/awscliv2
```

## Known Errors

`ImportError: cannot import name 'DEFAULT_CIPHERS' from 'urllib3.util.ssl_' (/home/<user>/.local/lib/python3.8/site-packages/urllib3/util/ssl_.py)`

```
pip install 'urllib3<2'
```

## IAM

```
aws iam get-role --role-name AWSServiceRoleForEC2Spot
aws iam list-roles --query "Roles[?starts_with(Path, '/aws-service-role/')].RoleName"
aws iam create-service-linked-role --aws-service-name spot.amazonaws.com

# s3-replication-policy
## replicate objects from source to destination bucket
s3:ReplicateObject

## read the rule from the source bucket
s3:GetReplicationConfiguration

## read each object version to replicate
s3:GetObjectVersionForReplication

## replicate object ACLs
s3:GetObjectVersionAcl

## replicate object tags
s3:GetObjectVersionTagging

## write tags on the destination
s3:ReplicateTags

## replicate delete markers
s3:ReplicateDelete

# confirm permission boundary policy exists
aws iam get-policy --policy-arn arn:aws:iam::<account-id>:policy/boundary-policy

# create the new replication policy with correct permissions
aws iam create-policy \
  --policy-name s3-replication-policy \
  --description "Allows S3 replication from <account-id>-bucket to <account-id>-bucket-ew3" \
  --policy-document '{ ... }'

# create the new replication role with s3.amazonaws.com trust policy and permission boundary
aws iam create-role \
  --role-name s3-replication-role \
  --description "Assumed by S3 service to replicate <account-id>-bucket to <account-id>-bucket-ew3" \
  --assume-role-policy-document '{"Principal": {"Service": "s3.amazonaws.com" }, ...}' \
  --permissions-boundary arn:aws:iam::<account-id>:policy/boundary-policy \
  --tags '[...]'

# attach the new policy to the new role
aws iam attach-role-policy \
  --role-name s3-replication-role \
  --policy-arn arn:aws:iam::<account-id>:policy/s3-replication-policy

# add batchoperations.s3.amazonaws.com to the assume role trust policy document
aws iam update-assume-role-policy \
  --role-name s3-replication-role \
  --policy-document '{"Principal": {"Service": ["s3.amazonaws.com", "batchoperations.s3.amazonaws.com"] } ... }'

# add s3:InitiateReplication to the policy (v2)
aws iam create-policy-version \
  --policy-arn arn:aws:iam::<account-id>:policy/s3-replication-policy \
  --set-as-default \
  --policy-document '{ ... s3:InitiateReplication ... }'

# add s3:PutInventoryConfiguration to the policy (v3) as required by the manifest generator
aws iam create-policy-version \
  --policy-arn arn:aws:iam::<account-id>:policy/s3-replication-policy \
  --set-as-default \
  --policy-document '{ ... s3:PutInventoryConfiguration ... }'
```

### configure
```
aws configure --profile <profile-name>
less .aws/credentials
env | grep AWS_PROFILE
export AWS_PROFILE=<profile-name>

aws sts assume-role --role-arn arn:aws:iam::<account-id>:role/<role-name> --role-session-name "<role-session-name>"

export AWS_ACCESS_KEY_ID=abcd
export AWS_SECRET_ACCESS_KEY=abcd
export AWS_SESSION_TOKEN=abcd

aws sts get-caller-identity [--debug]

# TODO: check `eval "$(aws configure export-credentials --profile $profile_name --format env)"`

unset AWS_ACCESS_KEY_ID
unset AWS_SECRET_ACCESS_KEY
unset AWS_SESSION_TOKEN
```

### configure sso
```
aws configure sso-session

export AWS_CONFIGURE_SSO_DEFAULT_SSO_START_URL="https://domain.awsapps.com/start"
export AWS_CONFIGURE_SSO_DEFAULT_SSO_REGION="eu-central-1"

aws configure set profile.$1.sso_start_url $AWS_CONFIGURE_SSO_DEFAULT_SSO_START_URL
aws configure set profile.$1.sso_region $AWS_CONFIGURE_SSO_DEFAULT_SSO_REGION

aws configure get profile.$1.sso_start_url
aws configure get profile.$1.sso_region

aws configure sso --profile $1

# ~/.aws/config
[default]
sso_start_url = https://<org>.awsapps.com/start
sso_account_id = 012345678910
sso_role_name = InfraAdmin
sso_region = eu-central-1
region=eu-central-1
output=json

[sso-session <org>-sso-session]
sso_start_url = https://<org>.awsapps.com/start
sso_region = eu-central-1
sso_registration_scopes = sso:account:access

[profile <org>-sso-profile]
sso_start_url = https://<org>.awsapps.com/start
sso_account_id = 012345678910
sso_role_name = InfraAdmin
sso_region = eu-central-1
region = eu-central-1

[profile <org>-sso-session-profile]
sso_session = <org>-sso-session
sso_account_id = 012345678910
sso_role_name = InfraAdmin
sso_region = eu-central-1
region = eu-central-1

[profile test]
source_profile = <section([...])-in-home/.aws/credentials>
role_arn = arn:aws:iam::012345678910:role/admin-assumerole
region=eu-central-1
output=json
```

## sso
```
# TODO: review export-credentials
aws configure export-credentials --profile default | jq -r '.SecretAccessKey|.SessionToken'
aws sso list-accounts --access-token <access-token>
## aws sso login --profile
1. aws sso login --profile <profile-name>
# `aws sso login` does not set the AWS_PROFILE var
# and use the sso_role_name of the profile
# as per `aws sts get-caller-identity`
2. export AWS_PROFILE=<profile-name>
3. aws sts get-caller-identity
4. aws sts assume-role --role-arn <role-arn>
# missing: a command to auto-export credentials like `eval "$(aws configure export-credentials --profile <profile-name> --format env)"`
5. export AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_SESSION_TOKEN
6. aws sts get-caller-identity
7. aws configure export-credentials

## aws sso login --session-name
1. aws sso login --session-name <session-name>
```

## EC2
```
# get NAT gateways (source IPs) for EC2 and EKS
#a <profile-name>
aws ec2 describe-nat-gateways --output json | jq -r '.NatGateways[].NatGatewayAddresses[].PrivateIp'

# describe route table routes that point at a TransitGatewayId
# vs. local, a NAT gateway, an internet gateway, or a VPC endpoint's prefix list
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=<vpc-id>"

# find TGW attachments for a VPC
aws ec2 describe-transit-gateway-vpc-attachments \
  --filters "Name=vpc-id,Values=<vpc-id>" \
  --query 'TransitGatewayVpcAttachments[].{Id:TransitGatewayAttachmentId,TgwId:TransitGatewayId,State:State}' \
  --region eu-central-1 \
  --output table

# list VPC attachments on TGW
aws ec2 describe-transit-gateway-vpc-attachments \
  --filters "Name=transit-gateway-id,Values=<tgw-id>" \
  --query 'TransitGatewayVpcAttachments[].{Id:TransitGatewayAttachmentId,VpcId:ResourceId,State:State,Tags:Tags}' \
  --region eu-central-1 \
  --output json

# list attachment types on TGW
aws ec2 describe-transit-gateway-attachments \
  --filters "Name=transit-gateway-id,Values=<tgw-id>" \
  --query 'TransitGatewayAttachments[].{Id:TransitGatewayAttachmentId,ResourceType:ResourceId,ResourceOwnerId:ResourceOwnerId,State:State}' \
  --region eu-central-1 \
  --output table
```

### VPC endpoint (VPCE) creation
```
# 1. get (private internal EKS worker) subnets
# 2. search dedicated security groups
aws ec2 describe-security-groups
# 3. create security group named with service or subnet tags
# sg_in-tcp-443_abs-intake-b
aws ec2 create-security-group
# 4. create security group rules for subnets
# named with common subnet name, like sgr_in-tcp-443_subnet_private-internal_86
# 5. add security group rules to security group
aws ec2 authorize-security-group-ingress
# 6. search shared vpc endpoint
aws ec2 describe-vpc-endpoints
# 7. create vpc endpoint for subnets and security groups
aws ec2 create-vpc-endpoint

## Security Group
aws ec2 describe-security-groups --filters '[{"Name": "group-name", "Values": ["<sg-name-1>","<sg-name-2>"]}, {"Name": "vpc-id", "Values": ["<vpc-id-1>","<vpc-id-2>"]}, {"Name": "ip-permission.cidr", "Values": ["<subnet-cidr>"]}]' --region <region-code>

### returns GroupId for security group ID
aws ec2 create-security-group --group-name sg-<id> --description 'Inbound TCP 443' --vpc-id vpc-<id> --tag-specifications '[{"ResourceType": "security-group", "Tags": [{"Key": "Name", "Value": "sg-<id>"},{"Key": "Owner", "Value": "<owner>"}]}]' --region <region-code> --dry-run

### pass GroupId for security group ID via --group-id
aws ec2 authorize-security-group-ingress --group-id sg-<id> [--group-name <group-id>] --ip-permissions '[{"IpProtocol": "tcp", "FromPort": 443, "ToPort": 443, "IpRanges": [{"CidrIp": "192.168.1.0/24"},{"CidrIp": "192.168.2.0/24"}], "UserIdGroupPairs": [{"GroupId": "sg-<id>"}]}]' --region <region-code> --dry-run

## VPCE
aws ec2 describe-vpc-endpoints --filters '[{"Name": "group-name", "Values": ["<sg-name-1>","<sg-name-2>"]}, {"Name": "vpc-id", "Values": ["<vpc-id-1>","<vpc-id-2>"]}, {"Name": "ip-permission.cidr", "Values": ["<subnet-cidr>"]}, {"Name": "ip-permission.from-port", "Values": ["443"]}]' --region <region-code>

### pass GroupId for security group ID via --security-group-ids
aws ec2 create-vpc-endpoint --vpc-id vpc-<id> --service-name com.amazonaws.<region-code>.secretsmanager --vpc-endpoint-type Interface --subnet-ids subnet-1 subnet-2 subnet-3 --security-group-ids sg-1 sg-2 sg-3 --tag-specifications '[{"ResourceType": "vpc-endpoint", "Tags": [{"Key": "Name", "Value": "vpce_ecr_dkr"},{"Key": "Owner", "Value": "<owner>"}]}]' --region <region-code> --dry-run
```

## ELB
```
LB_HOSTNAME=$(kubectl -n <namespace-with-ingress-nginx-controller-deployment> get service/ingress-nginx-controller -o json | jq -r '.status.loadBalancer.ingress[0].hostname')
aws elb describe-load-balancers --load-balancer-names $LB_HOSTNAME | jq -r '.LoadBalancerDescriptions[].Subnets'
```

## EKS
```
aws eks describe-cluster --name <cluster-name> | jq -r '.cluster.resourcesVpcConfig.subnetIds'
aws eks describe-cluster --name <cluster-name> | jq -r '.cluster.resourcesVpcConfig.clusterSecurityGroupId'
aws eks describe-cluster --name <cluster-name> | jq -r '.cluster.resourcesVpcConfig.securityGroupIds'
aws eks describe-cluster --name <cluster-name> | jq -r '.cluster.resourcesVpcConfig.publicAccessCidrs'
aws eks describe-cluster --name <cluster-name> | jq -r .cluster.certificateAuthority.data | base64 -d
aws eks describe-cluster --name <cluster-name> | jq -r .cluster.endpoint
aws eks describe-cluster --name <cluster-name> --query 'cluster.encryptionConfig'

aws eks list-identity-provider-configs --cluster-name <cluster-name> [--region <region>]

aws eks associate-identity-provider-config --cluster-name <cluster-name> --oidc="<oidc-definition-json>"

aws eks describe-identity-provider-config --cluster-name <cluster-name> --identity-provider-config='{"type":"oidc", "name":"saml-org-com"}'

String identityProviderConfigJson=sh(script: "aws eks list-identity-provider-configs --cluster-name <cluster-name>", returnStdout: true)
LinkedHashMap identityProviderConfig = readJSON(text: identityProviderConfigJson, returnPojo: true)
if (identityProviderConfig["identityProviderConfigs"].size() == 0) {
    sh(script: """
        export jsonClient='{"identityProviderConfigName": "saml-org-com", "issuerUrl": "https://saml.org.com/oauth/", "clientId": "<client-id>", "usernameClaim": "email", "usernamePrefix": "oidc:", "groupsClaim": "groups", "groupsPrefix": "oidc:"}'
        aws eks associate-identity-provider-config --cluster-name <cluster-name> --oidc="\${jsonClient}"
    """)
}

## eks list-nodegroups
aws eks list-nodegroups --cluster <cluster-name>

## eks update-cluster-config
aws eks update-cluster-config --name <cluster-name> --logging '{"clusterLogging":[{"types":["audit"],"enabled":true},{"types":["api","authenticator","controllerManager","scheduler"],"enabled":false}]}' [--profile <profile-name>] [--region <region>]

## eks list-addons
aws eks list-addons --cluster-name <cluster-name>

## eks update-addon
aws eks update-addon --cluster-name <cluster-name> --addon-name <addon-name> --addon-version <addon-version> --service-account-role-arn arn:aws:iam::111122223333:role/role-name --configuration-values '{}' --resolve-conflicts PRESERVE

## eks list-insights
aws eks list-insights --region <region-code> --cluster-name <cluster-name>

# drain node (instance) first
aws autoscaling terminate-instance-in-auto-scaling-group --instance-id <instance-id> --should-decrement-desired-capacity [--region <region>]

# eksctl
eksctl get nodegroup --cluster=<cluster-name> [--name=<nodegroup-name>]
eksctl scale nodegroup --cluster=<cluster-name> --name=<nodegroup-name> --nodes=<desired-count>  [--nodes-min=<min-size> ] [--nodes-max=<max-size>] [--wait]

# cordon + drain nodes and nodegroup
eksctl drain nodegroup --cluster=<clusterName> --name=<nodegroupName>
# uncordon nodes and nodegroup
eksctl drain nodegroup --cluster=<clusterName> --name=<nodegroupName> --undo

# drain all pods from the nodegroup, delete nodes and nodegroup
eksctl delete nodegroup --cluster=<clusterName> --name=<nodegroupName>
# delete nodes and nodegroup
eksctl delete nodegroup --cluster=<clusterName> --name=<nodegroupName> --disable-eviction

# aws ssm get-parameter
aws ssm get-parameter --name /aws/service/ami-windows-latest/Windows_Server-<release>-English-<Core|Full>-EKS_Optimized-<kubernetes-version> --region eu-central-1 --output json
{
    "Parameter": {
        "Name": "/aws/service/ami-windows-latest/Windows_Server-2022-English-Core-EKS_Optimized-1.35",
        "Type": "String",
        "Value": "{\"image_name\":\"Windows_Server-2022-English-Core-EKS_Optimized-1.35-2026.09.14\",\"image_id\":\"ami-0ae186f48ab37644d\",\"eks_runtime_version\":\"Containerd version: 2.1.7\",\"kubelet_version\":\"1.35.7\",\"release_version\":\"1.35-2026.09.14\"}",
        "Version": 12,
        "LastModifiedDate": "2026-09-16T21:09:22.861000+02:00",
        "ARN": "arn:aws:ssm:eu-central-1::parameter/aws/service/ami-windows-latest/Windows_Server-2022-English-Core-EKS_Optimized-1.35",
        "DataType": "text"
    }
}

aws ssm get-parameter --name /aws/service/ami-windows-latest/Windows_Server-2022-English-Core-EKS_Optimized-1.35 --region eu-central-1 --output json | jq -r '.Parameter.Value | fromjson | .image_name'
Windows_Server-2022-English-Core-EKS_Optimized-1.35-2026.09.14

aws ssm get-parameter --name /aws/service/ami-windows-latest/Windows_Server-2022-English-Core-EKS_Optimized-1.35/image_id --region eu-central-1 --output json
{
    "Parameter": {
        "Name": "/aws/service/ami-windows-latest/Windows_Server-2022-English-Core-EKS_Optimized-1.35/image_id",
        "Type": "String",
        "Value": "ami-0ae186f48ab37644d",
        "Version": 12,
        "LastModifiedDate": "2026-09-16T21:09:22.950000+02:00",
        "ARN": "arn:aws:ssm:eu-central-1::parameter/aws/service/ami-windows-latest/Windows_Server-2022-English-Core-EKS_Optimized-1.35/image_id",
        "DataType": "text"
    }
}

aws ssm get-parameter --name /aws/service/ami-windows-latest/Windows_Server-2022-English-Core-EKS_Optimized-1.35/image_id --query "Parameter.Value" --region eu-central-1 --output text
ami-0ae186f48ab37644d

# aws ec2 describe-images
## "Location": "amazon/Windows_Server..." -> amazon/ prefix -> global AWS AMI catalog
## .spec.amiSelectorTerms[0].owner: "amazon" and .spec.amiSelectorTerms[0].name: "Windows_Server-2022-English-Core-EKS_Optimized-1.35<-2026.09.14|*>" in EC2NodeClass.v1.karpenter.k8s.aws
aws ec2 describe-images --image-ids <ami-id> --query "Images[*].{OwnerId:OwnerId, Alias:OwnerAlias, Location:ImageLocation, Name:Name}" --region eu-central-1 --output json
[
    {
        "OwnerId": "999352223265",
        "Alias": null,
        "Location": "amazon/Windows_Server-2022-English-Core-EKS_Optimized-1.35-2026.09.14",
        "Name": "Windows_Server-2022-English-Core-EKS_Optimized-1.35-2026.09.14"
    }
]

aws ec2 describe-images --image-ids <ami-id> --query "Images[0].OwnerId" --region eu-central-1 --output text
```

### ENIConfig.crd.k8s.amazonaws.com
```
kubectl get eniconfig.crd.k8s.amazonaws.com -A
kubectl get eniconfig/<pods-subnet-az-name|<nodes-subnet-id>> -o jsonpath='{"subnet: "}{.spec.subnet}{"\n"}{"securityGroups: "}{range .spec.securityGroups[*]}{@}{" "}{end}{"\n"}'
```

### EKS + EC2 Windows
```
kubectl -n kube-system get cm/amazon-vpc-cni -o jsonpath='{.data.enable-windows-ipam}'

# EC2Launch
Get-Content C:\ProgramData\Amazon\EC2Launch\log\agent.log
# Get user script file path
# Example: C:\Windows\system32\config\systemprofile\AppData\Local\Temp\EC2Launch1658446796\UserScript.ps1
Select-String -Path "C:\ProgramData\Amazon\EC2Launch\log\agent.log" -Pattern "UserScript.ps1"
Select-String -Path "C:\ProgramData\Amazon\EC2Launch\log\agent.log" -Pattern "Script file"
# Read user script file
Get-Content C:\Windows\system32\config\systemprofile\AppData\Local\Temp\EC2Launch1658446796\UserScript.ps1
# Get user script output file
# Example: C:\Windows\system32\config\systemprofile\AppData\Local\Temp\EC2Launch1658446796\output.tmp
Select-String -Path "C:\ProgramData\Amazon\EC2Launch\log\agent.log" -Pattern "Output file"
# Read user script output file
Get-Content C:\Windows\system32\config\systemprofile\AppData\Local\Temp\EC2Launch1658446796\output.tmp

# Pods
Get-Content C:\var\log\pods\<namespace>_<name>-<pod-id>\<container>\0.log
# Containers
Get-Content C:\var\log\containers\<container-name>-<id>_<namespace>_<workload-name>-<id>.log

# containerd
dir C:\ProgramData\containerd\root\io.containerd.snapshotter.v1.windows\snapshots\
& "C:\Program Files\containerd\ctr.exe" -n k8s.io images list
```

## S3
```
aws s3 ls s3://<bucket-name>
# no output because bucket was empty

aws s3 ls s3://<bucket-name>/<path>/<object>
2022-12-22 18:55:50         20 test.txt

# upload (copy)
aws s3 cp test.txt s3://bucket-name/test.txt
upload: test.txt to s3://bucket-name/test.txt

# read/get (copy)
aws s3 cp <S3-URL> - | less

## s3api

# check versioning on source and destination buckets
aws s3api get-bucket-versioning --bucket <account-id>-bucket
aws s3api get-bucket-versioning --bucket <account-id>-bucket-ew3

# inspect the IAM role used by the replication rule
aws iam get-role --role-name s3-replication-role [--query 'Role.RoleId' --output text]

# list policies attached to that role
aws iam list-attached-role-policies --role-name s3-replication-role
aws iam list-role-policies --role-name s3-replication-role

# read the policy document
aws iam get-policy-version \
  --policy-arn arn:aws:iam::<account-id>:policy/s3-replication-policy \
  --version-id v3

# read permission boundary to confirm s3:PutInventoryConfiguration is allowed
aws iam get-policy-version \
  --policy-arn arn:aws:iam::<account-id>:policy/boundary-policy \
  --version-id v3

# check destination bucket policy
aws s3api get-bucket-policy --bucket <account-id>-bucket-ew3

# check bucket regions
aws s3api get-bucket-location --bucket <account-id>-bucket
aws s3api get-bucket-location --bucket <account-id>-bucket-ew3

# update the bucket replication rule to reference the new role
aws s3api put-bucket-replication \
  --bucket <account-id>-bucket \
  --replication-configuration '{"Role": "arn:aws:iam::<account-id>:role/s3-replication-role", ... }'

# get the bucket replication configuration
aws s3api get-bucket-replication --bucket "<bucket-name>"

# get replication status
aws s3api head-object --bucket <bucket-name> --key <object-path> --query "ReplicationStatus"

# verify objects in destination bucket
aws s3api list-objects-v2 --bucket <account-id>-bucket-ew3

## s3control

# create the batch replication job manually
# returns job ID
aws s3control create-job \
  --account-id <account-id> \
  --operation '{"S3ReplicateObject":{}}' \
  --manifest-generator '{
    "S3JobManifestGenerator": {
      "SourceBucket": "arn:aws:s3:::<account-id>-bucket",
      "EnableManifestOutput": false,
      "Filter": {"EligibleForReplication": true}
    }
  }' \
  --report '{"Enabled":false}' \
  --priority 10 \
  --role-arn arn:aws:iam::025337410881:role/s3-replication-role \
  [--policy-document '{ ... s3:PutInventoryConfiguration ... }']
  --no-confirmation-required \
  --region eu-central-1

# monitor job progress
aws s3control describe-job \
  --account-id <account-id> \
  --job-id <job-id> \
  --region eu-central-1
```

## SecretsManager
```bash
aws secretsmanager list-secrets

KUBE_CONFIG_STRING="$(cat </path/to/kube/config> | jq -Rs .)"
aws secretsmanager create-secret \
  --name <config-secret-path> \
  --secret-string "{\"kubeconfig\": ${KUBE_CONFIG_STRING}}"

# alternatively
AWS_SECRET_KUBE_CONFIG_JSON_STRING=$(jq -n --rawfile kc </path/to/kube/config> '{"kubeconfig": $kc}')
echo $AWS_SECRET_KUBE_CONFIG_JSON_STRING | aws secretsmanager create-secret \
    --name <config-secret-path> \
    --secret-string file:///dev/stdin
```

## SSM
```
### returns Name for parameter
aws ssm describe-parameters --parameter-filters "Key=Name,Option=Contains,Values=<name>"
aws ssm describe-parameters --parameter-filters "Key=Name,Option=Contains,Values=s3-state-bucket"
aws ssm get-parameter --name <name> --with-decryption --query Parameter.Value
```

## ECR
```
aws ecr get-login-password | docker login --username AWS --password-stdin <aws-account-id>.dkr.ecr.<aws-region>.amazonaws.com # updates $HOME/.docker/config.json
aws ecr describe-repositories --registry-id <aws-account-id> | jq -r '.repositories[].repositoryName'
aws ecr list-images --registry-id <aws-account-id> --repository-name <repo-name>
aws ecr describe-images --registry-id <aws-account-id> --repository-name <repo-name> [--query 'sort_by(imageDetails,& imagePushedAt)[*]' | --query 'sort_by(imageDetails,& imagePushedAt)[-1].imageTags[0]']
```

### ECR Public

#### Docker Registry HTTP API V2
```
curl -iSs https://ecr-public.aws.com/docker/library/redis:7.2.11-alpine
HTTP/2 401
date: Wed, 22 Oct 2025 07:51:35 GMT
content-type: application/json; charset=utf-8
content-length: 58
docker-distribution-api-version: registry/2.0
www-authenticate: Bearer realm="https://ecr-public.aws.com/token/",service="public.ecr.aws",scope="aws"
proxy-support: Session-Based-Authentication

{"errors":[{"code":"DENIED","message":"Not Authorized"}]}
```

```
TOKEN=$(curl -Ls -X GET "https://ecr-public.aws.com/token?service=public.ecr.aws&scope=repository:docker/library/redis:pull" | jq -r '.token')
curl -iSs -H "Authorization: Bearer $TOKEN" https://ecr-public.aws.com/v2/docker/library/redis/manifests/7.2.11-alpine
```

## CloudWatch
```
aws logs put-retention-policy --log-group-name /aws/eks/<cluster-name>/cluster --retention-in-days 14 [--profile <profile-name>] [--region eu-central-1]
```

## CloudTrail
```
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=ReplicateObject --query "Events[?ReadOnly=='false']"
```
