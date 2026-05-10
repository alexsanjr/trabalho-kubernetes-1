# trabalho-kubernetes-1

Atividade: cluster Kubernetes usando **K3D** com **Horizontal Pod Autoscaler (HPA)**.

Regras atendidas pelos manifests em `k8s/`:

- HPA com alvo de **50% de CPU** e **50% de memória** (veja `k8s/hpa.yaml`).
- Limite de **100 requisições simultâneas** no Ingress via Traefik `Middleware` (veja `k8s/middleware.yaml` + `k8s/ingress.yaml`).

## Pré-requisitos

- Docker
- `kubectl`
- `k3d`

## Subir o cluster (exemplo)

```bash
k3d cluster create aluno --agents 2
```

## Build e import da imagem no k3d

O `Deployment` usa `image: aluno-api:latest`. Para o cluster enxergar a imagem local:

```bash
docker build -t aluno-api:latest .
k3d image import aluno-api:latest -c aluno
```

## Aplicar os manifests

```bash
kubectl apply -f k8s/
```

## Validar métricas e HPA

O HPA depende do `metrics-server`.

```bash
kubectl -n kube-system get deploy metrics-server
kubectl top nodes
kubectl top pods
kubectl get hpa
```

Se o `kubectl get hpa` mostrar `cpu: <unknown>` / `memory: <unknown>`, normalmente é porque:

- o `metrics-server` não está pronto, ou
- o `Deployment` não tem `resources.requests` (o HPA em % precisa disso).
