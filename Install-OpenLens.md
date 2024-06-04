- Ref: https://github.com/MuhammedKalkan/OpenLens
![image](https://github.com/mulkong/Kubernetes_Study/assets/40512250/aa824824-7ddc-4dd2-85f5-f292a4ecc076)

### Why OpenLens?
- [Lens](https://github.com/lensapp/lens)는 Kubernetes cluster를 운영하기에 매우 유용한 IDE이지만, 유료 서비스라 로그인이 필요함.
- 따라서 Lens IDE 중 오픈소스 부분만을 활용해 무료로 공개한 OpenLens 를 사용 (공식적으로 제공하는 것은 아님)
> This is the Binary Build Repo for the [Lens repository](https://github.com/lensapp/lens.git) aka OpenLens. This build only includes the open source part of the Lens IDE and does not require login. This repo was created due to https://github.com/lensapp/lens/issues/5444.

### Installation
```bash
$ brew install --cask openlens
```

#### Optional) Pod Shell Extension
- Terminal을 통해 Pod workload 의 컨테이너 내부로 접근하게 해주는 extension을 설치.
- OpenLens > Extensions > @alebcay/openlens-node-pod-menu 입력 > Install 버튼 클릭
- 자세한 설치 가이드는 https://1minute-before6pm.tistory.com/47 를 참고