## Minikube
```bash
# in MacOS
$ brew install minikube
```

NOTE: minikube는 container manager 가 필요합니다 (e.g. `Docker`, `colima`, ...)

## Colima
- a container runtime for MacOS
- Ref: https://github.com/abiosoft/colima
```bash
# 설치
$ brew install docker colima 
$ colima start
```
```bash
# 상태 확인
$ colima status
INFO[0000] colima is running using macOS Virtualization.Framework
INFO[0000] arch: aarch64
INFO[0000] runtime: docker
INFO[0000] mountType: virtiofs
INFO[0000] socket: unix:///Users/user/.colima/default/docker.sock
```
```bash
# colima 로 docker가 구동되고 있는지 확인
# colima 옆에 * 이 붙어있어야 올바르게 활성화 된 것
$ docker context ls
NAME        DESCRIPTION                               DOCKER ENDPOINT                                  ERROR
colima      colima                                    unix:///Users/user/.colima/default/docker.sock
default *   Current DOCKER_HOST based configuration   unix:///var/run/docker.sock
```
```bash
# context 를 colima 로 변경
$ docker context use colima
colima
Current context is now "colima"

# 확인
$ docker context ls
NAME       DESCRIPTION                               DOCKER ENDPOINT                                  ERROR
colima *   colima                                    unix:///Users/user/.colima/default/docker.sock
default    Current DOCKER_HOST based configuration   unix:///var/run/docker.sock
```