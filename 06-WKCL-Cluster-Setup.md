# WKCL Cluster Setup

* Jumpbox 에서 실행

`# cp .config/tanzu/tkg/clusterconfig/olw1b6tc23.yaml lewis-tkg-wkcl01.yaml`

`# vi .config/tanzu/tkg/clusterconfig/lewis-tkg-wkcl01.yaml`

AWS_AMI_ID: ami-0c0d6570e43ac145b
AWS_NODE_AZ: us-east-1a
AWS_NODE_AZ_1: ""
AWS_NODE_AZ_2: ""
AWS_PRIVATE_NODE_CIDR: ""
AWS_PRIVATE_NODE_CIDR_1: ""
AWS_PRIVATE_NODE_CIDR_2: ""
AWS_PRIVATE_SUBNET_ID: subnet-0860da83112078045
AWS_PRIVATE_SUBNET_ID_1: ""
AWS_PRIVATE_SUBNET_ID_2: ""
AWS_PUBLIC_NODE_CIDR: ""
AWS_PUBLIC_NODE_CIDR_1: ""
AWS_PUBLIC_NODE_CIDR_2: ""
AWS_PUBLIC_SUBNET_ID: subnet-02f71e1499a4d6504
AWS_PUBLIC_SUBNET_ID_1: ""
AWS_PUBLIC_SUBNET_ID_2: ""
AWS_REGION: us-east-1
AWS_SSH_KEY_NAME: lewis-tkg-key
AWS_VPC_CIDR: ""
AWS_VPC_ID: vpc-097d3c94fe4a1c365
BASTION_HOST_ENABLED: "true"
CLUSTER_CIDR: 100.96.0.0/11
**CLUSTER_NAME: lewis-tkg-wkcl01            << Cluster 명 변경**
CLUSTER_PLAN: dev
CONTROL_PLANE_MACHINE_TYPE: t3.large
ENABLE_AUDIT_LOGGING: ""
ENABLE_CEIP_PARTICIPATION: "false"
ENABLE_MHC: "true"
IDENTITY_MANAGEMENT_TYPE: none
INFRASTRUCTURE_PROVIDER: aws
LDAP_BIND_DN: ""
LDAP_BIND_PASSWORD: ""
LDAP_GROUP_SEARCH_BASE_DN: ""
LDAP_GROUP_SEARCH_FILTER: ""
LDAP_GROUP_SEARCH_GROUP_ATTRIBUTE: ""
LDAP_GROUP_SEARCH_NAME_ATTRIBUTE: cn
LDAP_GROUP_SEARCH_USER_ATTRIBUTE: DN
LDAP_HOST: ""
LDAP_ROOT_CA_DATA_B64: ""
LDAP_USER_SEARCH_BASE_DN: ""
LDAP_USER_SEARCH_FILTER: ""
LDAP_USER_SEARCH_NAME_ATTRIBUTE: ""
LDAP_USER_SEARCH_USERNAME: userPrincipalName
NODE_MACHINE_TYPE: t3.large
OIDC_IDENTITY_PROVIDER_CLIENT_ID: ""
OIDC_IDENTITY_PROVIDER_CLIENT_SECRET: ""
OIDC_IDENTITY_PROVIDER_GROUPS_CLAIM: ""
OIDC_IDENTITY_PROVIDER_ISSUER_URL: ""
OIDC_IDENTITY_PROVIDER_NAME: ""
OIDC_IDENTITY_PROVIDER_SCOPES: ""
OIDC_IDENTITY_PROVIDER_USERNAME_CLAIM: ""
OS_ARCH: amd64
OS_NAME: ubuntu
OS_VERSION: "20.04"
SERVICE_CIDR: 100.64.0.0/13
TKG_HTTP_PROXY_ENABLED: "false"

```bash
tanzu cluster create --file .config/tanzu/tkg/clusterconfigs/lewis-tkg-wkcl01.yaml
```

- workload cluster 배포가 완료되면, EC2 1set가 생긴다.(bastion,master,worker)

* 다중클러스터의 운영관리에 용이하도록 context등록

```bash
tanzu cluster kubeconfig get lewis-tkg-wkcl01 --admin

kubectl config get-contexts
```

CURRENT   NAME                                      CLUSTER            AUTHINFO                 NAMESPACE

*                 lewis-tkg-mgmt-admin@lewis-tkg-mgmt lewis-tkg-mgmt lewis-tkg-mgmt-admin 

                   lewis-tkg-wkcl01-admin@lewis-tkg-wkcl01 lewis-tkg-wkcl01 lewis-tkg-wkcl01-admin