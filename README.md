# harvester-cluster-charts

Harvester 위에 **RKE2 / K3s** 게스트 클러스터를 자동으로 프로비저닝하는 Rancher Cluster Template Helm 차트입니다.
공식 [cluster-template-examples](https://github.com/rancher/cluster-template-examples) 구조를 기반으로 Harvester 환경에 맞게 작성하였습니다.

<br>

## 프로젝트 구조

```
harvester-cluster-charts/
├── rke2-chart/              # RKE2 클러스터 템플릿
├── k3s-chart/               # K3s 클러스터 템플릿
└── environments/            # 환경별 values
    ├── rke2/
    │   ├── dev-values.yaml
    │   ├── stage-values.yaml
    │   └── prod-values.yaml
    └── k3s/
        ├── dev-values.yaml
        ├── stage-values.yaml
        └── prod-values.yaml
```

<br>

## 빠른 시작

### 사전 준비

1. **Rancher에 Harvester Cloud Credential 등록**
   ```
   Rancher UI → Cluster Management → Cloud Credentials → Create
   Provider: Harvester
   Endpoint: https://<HARVESTER_IP>:30443
   Token: <HARVESTER_API_TOKEN>
   ```

2. **values 파일 수정**
   ```bash
   vi environments/rke2/dev-values.yaml
   ```
   ```yaml
   cloudCredentialSecretName: "cattle-global-data:cc-58rvh"  # Secret 이름 확인
   cluster:
     name: rke2-dev
   kubernetesVersion: "v1.34.3+rke2r1"
   nodepools:
   - name: rke2-dev-pool
     imageName: vm-ns/image-tth9v        # Harvester 리소스 이름 사용
     networkName: vm-ns/service-vm-vlan
     vmNamespace: vm-ns
   ```

### 배포

RKE2 dev 환경

```bash
helm install --namespace fleet-default \
  --create-namespace \
  --kubeconfig rancher-kubeconfig.yaml \
  --values environments/rke2/dev-values.yaml \
  rke2-dev rke2-chart/
```

K3s dev 환경

```bash
helm install --namespace fleet-default \
  --create-namespace \
  --kubeconfig rancher-kubeconfig.yaml \
  --values environments/k3s/dev-values.yaml \
  k3s-dev k3s-chart/
```

상태 확인

```bash
kubectl --kubeconfig rancher-kubeconfig.yaml \
  get cluster rke2-dev -n fleet-default -w
```
