# Fail case in Deployment

- 이하의 내용은 Jumpbox에 설정한 내용을 가지고 Deploy를 진행하며 발생한 Error 상황과 이에 대한 대응에 대한 내용을 기술한다.

<aside>
💡 **Case1. Kind 없음**

- Jumpbox 내에 kind 가 없을 경우 deploy중 아래와 같은 Error 메세지를 출력한다.

**[ERROR LOG내용] >** [0628 05:06:36.68775]: init.go:176] unable to set up management cluster, : unable to create bootstrap cluster: failed to create kind cluster tkg-kind-cat8n7qd5nq0c5602gl0: failed to init node with kubeadm: command "docker exec --privileged tkg-kind-cat8n7qd5nq0c5602gl0-control-plane kubeadm init --skip-phases=preflight --config=/kind/kubeadm.conf --skip-token-print --v=6" failed with error: exit status 1

**[해결방안] >** curl -Lo ./kind [https://kind.sigs.k8s.io/dl/v0.14.0/kind-linux-amd64](https://kind.sigs.k8s.io/dl/v0.14.0/kind-linux-am4) 로 kind binary를 다운로드하여 /usr/local/bin/kind 로 cp 혹은 mv 한다.

</aside>

<aside>
💡 **Case2. Disk 부족**

- ….

**[ERROR LOG내용]** > [0628 05:50:43.89002]: init.go:176] unable to set up management cluster, : unable to create management cluster: unable to apply cluster configuration: kubectl apply failed, output: [[cluster.cluster.x-k8s.io/lewis-tkg-mgmt](http://cluster.cluster.x-k8s.io/lewis-tkg-mgmt)](http://cluster.cluster.x-k8s.io/lewis-tkg-mgmt) unchanged error: error validating "/tmp/kubeapply-3318185337": error validating data: ValidationError(AWSCluster.spec): unknown field "network" in io.x-k8s.cluster.infrastructure.v1alpha3.AWSCluster.spec; if you choose to ignore these errors, turn validation off with --validate=false : exit status 1

**[해결방안]** > 정확한 원인은 모르나 해당 메세지 발생 당시 root disk 사용률 99% 였으며, 이를 40GiB로 증설 후에는 해당 메세지가 나오지 않았다.

</aside>

<aside>
💡 **Case3. IAM Policy 문제**

- IAM 인증 문제로 인한 Deloy실패로 보임. (AWS CloudFormation이 필수인가..??)

**[ERROR LOG내용]** > [0629 02:07:40.22113]: init.go:176] unable to set up management cluster, : unable to wait for cluster and get the cluster kubeconfig: error waiting for cluster to be provisioned (this may take a few minutes): cluster creation failed, reason:'InstanceProvisionFailed @ Machine/lewis-tkg-mgmt-control-plane-8z77g', message:'1 of 2 completed’

**[해결방안]** > IAM의 Permissions policies에 SecretManagerReadWrite 권한을 추가해줘야한다.

IAM > 사용자 > 사용자명 > 권한탭의 권한추가 > SecretManagerReadWrite 검색 후 추가

![AWS IAM Permissions policies](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f3794071-0f65-4b68-a6a9-b5a492bc5634/Untitled.png)

AWS IAM Permissions policies

</aside>

<aside>
💡 **Case4. Kind Cluster garbage문제**

- Management Cluster 삭제 후 재설치시 기존의 MC정보로 인한 오류

**[ERROR LOG내용]** > unable to create bootstrap cluster failed to create kind cluster

**[해결방안]** 

kind get clusters
kind delete cluster --name [위에 조회된 클러스터]

</aside>

<aside>
💡 **Case5. TKG on AWS, VPC 리소스 제한 으로 인한 Deploy 실패**

- VPC 리소스 사용 제한 으로 인한 Deploy 실패

**[ERROR LOG내용]**

[cluster control plane is still being initialized: VpcReconciliationFailed, cluster infrastructure is still being provisioned: VpcReconciliationFailed]

web socket connection established

sending pending 0 logs to UI

fail to write log message to web socketfail to write log message to web socket

Failure while deploying management cluster, Here are some steps to investigate the cause:

Debug:

fail to write log message to web socketfail to write log message to web socket    kubectl get po,deploy,cluster,kubeadmcontrolplane,machine,machinedeployment -A --kubeconfig /root/.kube-tkg/tmp/config_p248a5LM

kubectl logs deployment.apps/<deployment-name> -n <deployment-namespace> manager --kubeconfig /root/.kube-tkg/tmp/config_p248a5LM

fail to write log message to web socketfail to write log message to web socket

To clean up the resources created by the management cluster:

tanzu management-cluster delete

fail to write log message to web socketfail to write log message to web socketunable to set up management cluster, : unable to wait for cluster and get the cluster kubeconfig: error waiting for cluster to be provisioned (this may take a few minutes): timed out waiting for cluster creation to complete: [cluster control plane is still being initialized: VpcReconciliationFailed, cluster infrastructure is still being provisioned: VpcReconciliationFailed]

**[해결방안]** 

AWS UI를 사용하여 불필요 VPC를 삭제 후 다시 실행

or

TKG Deploy 시 기존의 VPC 를 활용한다면 정상적으로 Deploy 된다.

</aside>