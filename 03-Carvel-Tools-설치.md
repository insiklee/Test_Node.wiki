# Carvel Tools 설치

* tanzucli 설치 과정에서 .tar.gz 파일을 압축해제 헀다면 cli 디렉토리 내에 Carvel tools 설치에 필요한 압축파일들이 있다.

- Install ytt

`# cd cli`

`cli# gunzip ytt-linux-amd64-v0.37.0+vmware.1.gz`

`cli# chmod ugo+x  ytt-linux-amd64-v0.37.0+vmware.1`

$ mv ytt-linux-xx /usr/local/bin/ytt

- Install kapp

`cli# gunzip kapp-linux-amd64-v0.42.0+vmware.2.gz`

`cli# chmod ugo+x kapp-linux-amd64-v0.42.0+vmware.2`

`cli# mv kapp-linux-amd64-v0.42.0+vmware.2 /usr/local/bin/kapp`

- Install kbld

`cli# gunzip kbld-linux-amd64-v0.31.0+vmware.1.gz`

`cli# chmod ugo+x kbld-linux-amd64-v0.31.0+vmware.1`

`cli# mv kbld-linux-amd64-v0.31.0+vmware.1 /usr/local/bin/kbld`

- Install imgpkg

`cli# gunzip imgpkg-linux-amd64-v0.22.0+vmware.1.gz`

`cli# chmod ugo+x imgpkg-linux-amd64-v0.22.0+vmware.1`

`cli# mv imgpkg-linux-amd64-v0.22.0+vmware.1 /usr/local/bin/imgpkg`

```jsx
gzip -d -f tanzu/cli/*.gz

sudo cp tanzu/cli/imgpkg-linux-amd64-* /usr/local/bin/imgpkg

sudo cp tanzu/cli/kapp-linux-amd64-* /usr/local/bin/kapp

sudo cp tanzu/cli/kbld-linux-amd64-* /usr/local/bin/kbld

sudo cp tanzu/cli/ytt-linux-amd64-* /usr/local/bin/ytt

sudo chmod +x /usr/local/bin/*
```