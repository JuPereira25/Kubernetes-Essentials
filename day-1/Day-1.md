**Kubernetes Essentials — Day 1 | Anotações do curso**

## 1. CONTAINERS

### O que é um container?

- Isolamento de recursos/processos da aplicação. (Recursos: CPU, IO, memória, banco de dados, front e backend.)

### cgroups

- Responsável pelo isolamento de CPU e memória.

### namespaces

- Responsável pelo isolamento de usuários e processos etc.

### O que é um container engine?

- Responsável pela criação do container, ver se está saudável e configurações como volume, rede etc.

### O que é um container runtime?

- Faz a conexão entre o engine e o kernel.

### OCI (OPEN CONTAINER INITIATIVE)

- Grupo que criou algumas normalizações.

---

## 2. KUBERNETES

### O que é?

- Orquestrador de containers como controlar e gerenciar etc.

### WORKERS

- Responsável pela aplicação, as máquinas etc.

### CONTROL PLANE

- Responsável por controlar os clusters (saúde, capacidade etc.).

### Componentes do Control Plane

**etcd**
- Guarda os estados dos clusters.

**kube APIServer**
- Funciona como a interface de comunicação do cluster.

**Kube scheduler**
- Decide em qual node cada pod será executado, levando em conta recursos disponíveis e outras restrições.

**Kube-controller-manager**
- Controla o estado do cluster, garantindo que o estado atual sempre se aproxime do estado desejado. Se algo sair do lugar, ele age para corrigir.

### Componentes dos Workers

**Kubelet**
- Agente que verifica se está tudo ok com os nodes dos clusters.

**kube Proxy**
- Faz a comunicação dos pods com o resto do mundo. Ex: expõe ou conecta com serviços externos.

### TCP E UDP dos componentes

| Componente | Porta | Protocolo |
|---|---|---|
| KUBE APISERVER | 6443 | TCP |
| ETCD | 2379-2380 | TCP |
| KUBE-STEDULLER | 10251 | TCP |
| KUBELET | 10250 | TCP |
| KUBE-CONTROLLER | 10252 | TCP |
| NodePort | 30000 - 32767 | TCP |
| WEAVE NET | 6783-6784 | TCP/UDP |

---

## 3. INTRODUÇÃO A PODS, REPLICA SETS, DEPLOYMENTS E SERVICE

### PODS

- Menor unidade é o PODS, e um PODS pode conter CONTAINERS. Os CONTAINERS dentro de um POD compartilham o mesmo recurso.

### DEPLOYMENT

- Responsável por definir como vai se vai ter 3 replicas, se vai ter image nginx, controller dos pods etc.

### Replica sets

- Responsável por garantir as replicas (é um controller).

### Service

- Responsável por fazer os pods fiquem externos.

### kubectl

- Comandos para gerenciar os clusters e containers no Kubernetes.

### kind-kind

---

## 4. CRIANDO O PRIMEIRO CLUSTER

### Kubernetes – Day 1 | Kind

#### 4.1. Arquivo de configuração do cluster

**Arquivo:** `cluster.yml`

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
```

**Descrição:**

- `kind: Cluster`: define que será criado um cluster.
- `apiVersion`: versão da API de configuração do Kind.
- `control-plane`: nó responsável pelo gerenciamento do Kubernetes.
- `worker`: nós responsáveis por executar as aplicações.

#### 4.2. Criar o cluster

```bash
kind create cluster --config cluster.yml --name giropops
```

Cria um cluster chamado giropops com 3 Nodes.

#### 4.3. Listar os clusters

```bash
kind get clusters
```

Mostra os clusters existentes.

#### 4.4. Verificar os Nodes

```bash
kubectl get nodes
```

Lista os Nodes do cluster.

#### 4.5. Verificar os Pods de todos os namespaces

```bash
kubectl get pods -A
```

Lista todos os Pods do Kubernetes.

#### 4.6. Verificar informações do cluster

```bash
kubectl cluster-info
```

Exibe informações do Control Plane e dos serviços do cluster.

#### 4.7. Verificar o contexto atual

```bash
kubectl config current-context
```

Mostra qual cluster o kubectl está utilizando.

**Resultado esperado:**

```bash
kind-giropops
```

#### 4.8. Listar os Nodes com mais detalhes

```bash
kubectl get nodes -o wide
```

Exibe informações adicionais, como IP, versão e sistema operacional.

#### 4.9. Excluir o cluster

```bash
kind delete cluster --name giropops
```

Remove o cluster criado.

---

## 5. COMANDOS KUBECTL

### Listar Deployments

```bash
kubectl get deployment
```

```bash
kubectl get deployment -A
```

### Listar Services

```bash
kubectl get service
```

### Listar ReplicaSets

```bash
kubectl get replicaset
```

---
