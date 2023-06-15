# tanzu plugin 설치

* docker, screen 패키지 설치

```bash
`# apt update`
`# apt install docker.io`
`# systemctl enable docker`
```

- harbor SSL 인증서
    
    ```jsx
    $ cd /etc/docker
    $ mkdir -p ./certs.d/harbor.aikoo.net
    $ vim ca.crt
    
    미리 만들어논 Root ca를 복사하여 붙여넣음
    
    $ docker login harbor.aikoo.net
    
    root@ip-10-0-0-122:~# docker login harbor.aikoo.net
    Username: admin
    Password:
    WARNING! Your password will be stored unencrypted in /root/.docker/config.json.
    Configure a credential helper to remove this warning. See
    https://docs.docker.com/engine/reference/commandline/login/#credentials-store
    
    Login Succeeded
    ```
    

`# ls -al`

https://my.vmware.com/en/web/vmware/downloads/info/slug/infrastructure_operations_management/vmware_tanzu_kubernetes_grid/1_x

kubectl-linux-v1.22.9+vmware.1.gz

tanzu-cli-bundle-linux-amd64.tar.gz

`# tar -xzvf tanzu-cli-bundle-linux-amd64.tar.gz`

kubectl-linux-v1.22.9+vmware.1.gz

tanzu-cli-bundle-linux-amd64.tar.gz

cli

`# cd cli/core/v0.11.6`

`# install tanzu-core-linux_amd64 /usr/local/bin/tanzu`

`# tanzu` 

Tanzu CLI

Usage:
tanzu [command]

Available command groups:

… SKIP …

Use "tanzu [command] --help" for more information about a command.

Not logged in

`# tanzu init`

Checking for required plugins...
Installing plugin 'login:v0.11.6'
Installing plugin 'management-cluster:v0.11.6'
Installing plugin 'package:v0.11.6'
Installing plugin 'pinniped-auth:v0.11.6'
Installing plugin 'secret:v0.11.6'
Successfully installed all required plugins
✔  successfully initialized CLI

`# tanzu version`

version: v0.11.6
buildDate: 2022-05-20
sha: 90440e2b

* cli 폴더가 있는 tanzu 폴더로 이동 후 실행

`# tanzu plugin sync`

Checking for required plugins...
Installing plugin 'login:v0.11.6'
Installing plugin 'management-cluster:v0.11.6'
Installing plugin 'package:v0.11.6'
Installing plugin 'pinniped-auth:v0.11.6'
Installing plugin 'secret:v0.11.6'
Successfully installed all required plugins
✔  Done

`# tanzu plugin list`

NAME                          DESCRIPTION          SCOPE       DISCOVERY  VERSION  STATUS
login                                                            Standalone  default    v0.11.6  installed
management-cluster                                   Standalone  default    v0.11.6  installed
package                                                       Standalone  default    v0.11.6  installed
pinniped-auth                                             Standalone  default    v0.11.6  installed
secret                                                          Standalone  default    v0.11.6  installed

- tanzu bash-completion

```yaml
echo 'source <(tanzu completion bash)' >>~/.bashrc

sudo sh -c 'tanzu completion bash >/etc/bash_completion.d/tanzuctl'
```

* kind 를 설치해야 mgmt 클러스터 배포가 가능하나 매뉴얼상에는 없다.

`# curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.14.0/kind-linux-amd64`

`# chmod +x kind && mv ./kind /usr/local/bin/kind`

`# kind --help`