# MGMT Cluster 배포 후

* Jumpbox 에서 실행

```yaml
# tanzu login

? Select a server lewis-tkg-mgmt      ()
✔  successfully logged in to management cluster using the kubeconfig lewis-tkg-mgmt
Checking for required plugins...
All required plugins are already installed and up-to-date
```

```yaml
# tanzu mc get

NAME         NAMESPACE   STATUS   CONTROLPLANE  WORKERS  KUBERNETES        ROLES       PLAN
lewis-tkg-mgmt  tkg-system  running        1/1               1/1      v1.22.9+vmware.1  management  dev

Details:

NAME                                                               READY  SEVERITY  REASON  SINCE  MESSAGE
/lewis-tkg-mgmt                                                    True                     116m
├─ClusterInfrastructure - AWSCluster/lewis-tkg-mgmt                True                     116m
├─ControlPlane - KubeadmControlPlane/lewis-tkg-mgmt-control-plane  True                     116m
│ └─Machine/lewis-tkg-mgmt-control-plane-hzdgj                     True                     116m
└─Workers
└─MachineDeployment/lewis-tkg-mgmt-md-0                          True                     116m
└─Machine/lewis-tkg-mgmt-md-0-85d7d6d679-74dbn                 True                     116m
```

```yaml
# tanzu mc kubeconfig get --admin

Credentials of cluster 'lewis-tkg-mgmt' have been saved
You can now access the cluster by running 'kubectl config use-context lewis-tkg-mgmt-admin@lewis-tkg-mgmt'
```
