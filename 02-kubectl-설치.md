# kubectl 설치

* kubectl-linux-v1.22.9+vmware.1.gz 파일이 위치한 디렉토리로 이동

`# gunzip kubectl-linux-v1.22.9+vmware.1.gz`

`# install kubectl-linux-v1.22.9+vmware.1 /usr/local/bin/kubectl`

`# kubectl` 

kubectl controls the Kubernetes cluster manager.

Find more information at: https://kubernetes.io/docs/reference/kubectl/overview/

Basic Commands (Beginner):
create        Create a resource from a file or from stdin
expose        Take a replication controller, service, deployment or pod and expose it as a new Kubernetes service
… SKIP …

Usage:
kubectl [flags] [options]

Use "kubectl <command> --help" for more information about a given command.
Use "kubectl options" for a list of global command-line options (applies to all commands).

* kubectl 명령어 bash_completion 적용

```yaml
`# vi ~/.bashrc`

<맨 아래 추가>
source <(kubectl completion bash)
alias k=kubectl
complete -F __start_kubectl k
```

<source로 적용>

`# source ~/.bashrc`