# Tanzu Cluster Delete (클러스터 삭제 절차)

# On AWS

- Management Cluster delete

```bash
tanzu config server delete [mgmt클러스터명]
tanzu mc delete [mgmt클러스터명]
```

- Workload Cluster delete

```bash
AWS_REGION=[리전] tanzu cluster delete [클러스터명]
kubectl config delete-context [클러스터명]
```

* 클러스터 삭제전 service, pods 등의 자원들을 먼저 삭제해 주는것을 추천한다.

혹시 모를 가비지 데이터가 남아있을 경우를 예방하기 위한 차원

* 클러스터 삭제시 설치시 사용된 인증서가 환경변수에 적용이 되어 있어야 정상적으로 삭제가 가능하다.

예) 클러스터 배포시 [[registry.tanzu.vmware.com](http://registry.tanzu.vmware.com/)](http://registry.tanzu.vmware.com) 에서 이미지를 제공 받았다면 환경변수에 아무것도 등록되어 있지 않아야하며, 만약 Private Registry를 통해 설치가 된 클러스터를 삭제 하고자 한다면 해당 Registry경로가 변수로 적용된 상태에서 삭제를 진행하여야 한다.