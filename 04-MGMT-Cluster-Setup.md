# MGMT Cluster Setup

- ❤ UI 설치 시 harbor root 인증서를 base 64로 encoding 한 후에 export로 환경변수를 잡아놓고 작업해야 함.
    
    ```jsx
    export TKG_CUSTOM_IMAGE_REPOSITORY="harbor.aikoo.net/tanzu"
    export TKG_IMAGE_REPO="projects.registry.vmware.com/tkg"
    export TKG_CUSTOM_IMAGE_REPOSITORY_CA_CERTIFICATE=LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSURTRENDQWpDZ0F3SUJBZ0lCQVRBTkJna3Foa2lHOXcwQkFRc0ZBREE4TVFzd0NRWURWUVFHRXdKTFVqRVMKTUJBR0ExVUVDZ3dKVEVKTklHTnZjbkF1TVJrd0Z3WURWUVFEREJCb1lYSmliM0l1WVdscmIyOHVibVYwTUI0WApEVEl5TURreE5URXhNRGcwT1ZvWERUTXlNRGt4TWpFeE1EZzBPVm93UERFTE1Ba0dBMVVFQmhNQ1MxSXhFakFRCkJnTlZCQW9NQ1V4Q1RTQmpiM0p3TGpFWk1CY0dBMVVFQXd3UWFHRnlZbTl5TG1GcGEyOXZMbTVsZERDQ0FTSXcKRFFZSktvWklodmNOQVFFQkJRQURnZ0VQQURDQ0FRb0NnZ0VCQUtjeXpGbUtKS1ViVi85QXFlelc1T1NBOHBvcQo2WURVUjlYT2h4UGJibFNRaUVxTkM0dTRlMS9ib1h1K1podTV5eTdaVnlJTUhvcDU3ZkcyUnVIR2pZZm5xWWJECnlNcDlnYWlqS3QvTTFhN216Njd1eUtBWFc0SnE3WDU1dkhjRExuUlRmNHRHZC96SFo2NHVsT0pNdmZjZmVEbEMKaE4xWjJETTNuSVkxTUFYTHN5U1RPTW1zQlJoL0dHd2ZmTXA4KzlQckptKyt4Qy8rend4SFJ0dkFSVThiSGx5Zgpyb2ZuZUNnd2Jpcy9kOVNTMVVPNnB3a2lrWXlBQzkxK253Nmg2OHdFbEdrRkljbUVSamdLaVdralRBRUhUbHl0ClhiWncxL0pUSGdmSko3VWpuN2JTSkZPYmh4WGVhS0FEdG5vT2Nid3RFb01LUnl3WE5wNFF2cGMxU3RrQ0F3RUEKQWFOVk1GTXdFZ1lEVlIwVEFRSC9CQWd3QmdFQi93SUJBREFkQmdOVkhRNEVGZ1FVN0VlMy9jZWhJUEdUSXowOApvcTRWSVFtemNXa3dDd1lEVlIwUEJBUURBZ0VHTUJFR0NXQ0dTQUdHK0VJQkFRUUVBd0lBQnpBTkJna3Foa2lHCjl3MEJBUXNGQUFPQ0FRRUFRSE8xeWlRUDVaNXZPRUdCbE84S29uQlJBKytaK3dmTHVydklZZmNEaDNNUHZzYmQKSk9HU29KcElXQURpQk1TaGs5RDBEV25Qd0xZNk5iVlJBNFVrWUJBOWsxSW1TTlFYeWw2TTNBaUQ0WUt4RmEwNgpNcVRoenlsNSt0RC9Uak1hMnpzaWFyZDJDYVlWcDY2S2tnRUxMM3d1cisvdXdQak5EdGNwV2VtOGV4TGY2T1cvCmRDeUhqcURITU0vM1J5NTZWcE1lbGF3TUJGTExvcDZ2ekpzTzEvWG9WVkZSdWpWU2g0RDhUcDR3cW5ybklYYysKTXB2RHpUd1dGWkNsaFZiQjJDZ3RjVnNmL1RGU3BnenhiQzFTbE41N2J3a3lwQWp2N2VuNmR0aDlJNFRpNEt3cAoyZ0dqNWlIMEp3S1NMV0pPVmRSK2NMQUJ6eDU2SjdMUTBrNENDdz09Ci0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0K
    export TKG_CUSTOM_IMAGE_REPOSITORY_SKIP_TLS_VERIFY=false
    export TKG_BOM_IMAGE_TAG="v1.5.4"
    ```
    

- ❤ export로 harbor registry를 등록하고 management 배포 해야함
- ❤ harbor registry를 등록하면, registry.tanzu.vmware를 바라보지 않아서 tkg 설치시 에러가 발생함 , 미리 image를 harbor에 저장

- Deployment Tanzu Kubernetes Grid on
    - TKG 를 AWS 에 배포하기 위해 AWS credential을 만들어 주는 과정이 필요하다.
    - credential을 만들어 주지 않더라도 One-time Credential을 통해 인증이 가능하다

# **😎 탄주  UI 설치**

`# tanzu management-cluster create --ui --bind {localhost}:8080`

localhost: ipconfig 로 확인하면 나오는 IP를 넣어준다. (AWS기준 PrivateIP)

방화벽 allow 8080 

* 여기서 부터 Web-browser를 활용하여 클러스터 셋업을 진행한다.

- chrome 실행 - *Node’s Public IP:8080* 접속

- **IaaS Provider(AWS) 인증**

![TKG-deploy1.PNG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/106f91c2-2577-4506-9d73-f77f786e21a3/TKG-deploy1.png)

* 액세스 키 ID 및 SECRET 액세스 키의 경우 AWS의 IAM의 Credential을 최초 생성할 때 확인할 수 있다.

- **VPC 선택**

![TKG-deploy2.PNG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d54edd90-a4d5-414d-8112-7714eef85783/TKG-deploy2.png)

* Jumpbox 와 동일한 VPC로 선택하여 진행

![TKG-deploy3.PNG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/194143b9-b47a-4513-b8b8-e029022f74dc/TKG-deploy3.png)

- **클러스터 환경 설정**

* Development 의 경우 controlplane 1node로 구성이 가능하며, Production의 경우 controlplane 3node구성이 권장 된다.

- **Metadata**

![TKG-deploy4.PNG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1de5cf83-2074-484f-b9a3-c3c54884b551/TKG-deploy4.png)

* 클러스터가 구성된 지리적 위치 및 63글자 이내의 부가 설명, release 버전 등의 Key/value를 입력하는 부분이며 필수적으로 채워져야하는 필드는 아니다.

- **K8S Network settings**

![TKG-deploy5.PNG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2e11751c-e127-4f36-94b4-ae8636457161/TKG-deploy5.png)

* svc 및 pod 네트워크 대역을 설정하는 부분이며, cni는 Antrea를 기본으로 사용한다.

- **(Optional) ID Management**

![TKG-deploy6.PNG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/aae00d46-57ab-48c2-86b9-8f7390d1d610/TKG-deploy6.png)

* 필수적으로 수반되는 기능은 아니며 OIDC or LDAP을 사용하는 유저에게 필요하다. 

이 부분은 재차확인필요!

- **노드 OS 이미지**

![TKG-deploy7.PNG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1ce1ab7a-c54f-4951-875f-c96b9a4b3f0e/TKG-deploy7.png)

* Deploy되는 Node가 사용할 OS이미지를 선택한다. 기본적으로 ubuntu와 amazon linux가 제공된다.

- **CEIP(Customer Experience Improvement Program)**

![TKG-deploy8.PNG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ceafebd3-0b27-457d-8df0-854c489c2677/TKG-deploy8.png)

* 사용자의 경험을 기반으로한 피드백을 제공할 것인가에 대한 동의서로 보이나, 이는 체크해제하고 진행하였다.

- **MGMT Cluster 배포 성공**

![Deploy SUCCESS!!!!](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/72302d42-05df-4325-bd9a-870988048ae0/Untitled.png)

Deploy SUCCESS!!!!

- **Deploy 완료시 나오는 메세지**

Performing move...
Discovering Cluster API objects
Moving Cluster API objects Clusters=1
Creating objects in the target cluster
Deleting objects from the source cluster
Waiting for additional components to be up and running...
Waiting for packages to be up and running...
You can now access the management cluster lewis-tkg-mgmt by running 'kubectl config use-context lewis-tkg-mgmt-admin@lewis-tkg-mgmt'

Management cluster created!

You can now create your first workload cluster by running the following:

tanzu cluster create [name] -f [file]


> 참조 매뉴얼 링크
> 

https://docs.vmware.com/en/VMware-Tanzu-Kubernetes-Grid/1.5/vmware-tanzu-kubernetes-grid-15/GUID-mgmt-clusters-deploy-ui.html#iaas-aws