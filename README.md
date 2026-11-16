# DevOps Playground 🚀

[![DevOps Playground CI](https://github.com/AleX-GOM98/devops-playground/actions/workflows/ci.yml/badge.svg)](https://github.com/AleX-GOM98/devops-playground/actions/workflows/ci.yml)

Projeto incremental desenvolvido para estudos práticos de **DevOps**, **Platform Engineering**, **Cloud Native** e **SRE**, utilizando um ambiente próximo ao encontrado em projetos corporativos.

O objetivo é construir uma aplicação .NET evoluindo gradualmente desde o desenvolvimento local até um ambiente completo com CI/CD, Kubernetes, observabilidade, infraestrutura como código e GitOps.

---

## 📚 Objetivos

- Praticar Git e GitHub Flow
- Automatizar pipelines com GitHub Actions
- Containerizar aplicações com Docker
- Orquestrar containers com Kubernetes
- Implementar GitOps com ArgoCD
- Provisionar infraestrutura com Terraform
- Automatizar configurações com Ansible
- Monitorar aplicações com Prometheus e Grafana
- Aplicar boas práticas de DevOps e Cloud Native

---

# 🏗 Arquitetura Atual

```text
Developer
     │
     │ git push
     ▼
GitHub
     │
     ├── GitHub Actions
     │      ├── Restore
     │      ├── Build
     │      ├── Test
     │      ├── Docker Build
     │      └── Push GHCR
     │
     ▼
GitHub Container Registry
     │
     ▼
Helm Chart
     │
     ▼
ArgoCD
     │
     │ GitOps / Auto Sync
     ▼
Kubernetes (Kind)
     │
     ├── Ingress NGINX
     ├── API (.NET)
     └── PostgreSQL
```

# 🛠 Tecnologias

### Linguagem

- .NET 8
- C#

### Versionamento

- Git
- GitHub
- GitHub Flow

### CI/CD

- GitHub Actions
- GitHub Container Registry (GHCR)

### Containers

- Docker
- Docker Compose

### Banco de Dados

- PostgreSQL
- Entity Framework Core

### Kubernetes 

- Kind
- kubectl
- Helm
- Kustomize

### GitOps

- ArgoCD
- Applications
- Projects
- Auto Sync
- Self Heal
- Helm integration
- GitOps declarativo

### Observabilidade

- Prometheus
- Grafana
- Alertmanager
- Prometheus Operator
- Node Exporter
- kube-state-metrics
- kube-prometheus-stack

### Infraestrutura (planejado)

- Terraform
- Ansible

---

# 📂 Estrutura do Projeto

```text
.
├── .github/
│   └── workflows/
├── ansible/
├── docker/
├── docs/
├── helm/
│   └── devops-playground/
├── kubernetes/
├── observability/
├── scripts/
├── security/
├── src/
│   ├── DevOpsPlayground.Api
│   ├── DevOpsPlayground.Application
│   ├── DevOpsPlayground.Domain
│   └── DevOpsPlayground.Infrastructure
└── tests/
```

---

# 🔄 Pipeline CI

A pipeline executa automaticamente:

- Checkout do código
- Setup do .NET
- Restore
- Build
- Testes automatizados
- Build da imagem Docker
- Publicação da imagem no GitHub Container Registry

---

# ⛵ Helm

A aplicação é distribuída por meio de um Helm Chart localizado em:

```text
helm/devops-playground
```

O Chart contém templates para:

- Namespace
- ConfigMap
- Secrets
- PostgreSQL
- API
- PersistentVolumeClaim
- Ingress

Principais comandos:

```bash
helm lint ./helm/devops-playground

helm template devops-playground ./helm/devops-playground

helm install devops-playground ./helm/devops-playground

helm upgrade devops-playground ./helm/devops-playground
```

---


# 🌿 Estratégia de Branches

Este projeto segue o **GitHub Flow**.

Branches utilizadas:

```
main
feature/*
bugfix/*
docs/*
hotfix/*
refactor/*
test/*
chore/*
```

Todo desenvolvimento ocorre em branches específicas e é integrado à `main` por meio de Pull Requests.

---

# 🏷 Versionamento

O projeto utiliza **Semantic Versioning**.

| Versão | Conteúdo |
|---------|-----------|
| v0.1.0 | Ambiente inicial |
| v0.2.0 | Linux e Shell Script |
| v0.3.0 | Git e GitHub Flow |
| v0.4.0 | Aplicação .NET |
| v0.5.0 | Docker e Docker Compose |
| v0.6.0 | GitHub Actions e CI |
| v0.7.0 | Kubernetes (Kind, Deployments, Services, Ingress, PVCs) |
| v0.8.0 | Helm Charts, Templates, ConfigMaps, Secrets e Releases |
| v0.9.0 | GitOps com ArgoCD, Applications, Projects e Auto Sync |
| v0.10.0 | Observabilidade com Prometheus, Grafana, Alertmanager, Node Exporter e kube-state-metrics |
---

# ▶ Como executar

## Clonar

```bash
git clone git@github.com:AleX-GOM98/devops-playground.git
```

## Restaurar

```bash
dotnet restore
```

## Compilar

```bash
dotnet build
```

## Executar testes

```bash
dotnet test
```

## Docker

```bash
docker compose up -d
```

## Kubernetes

Aplicar os manifestos:

```bash
kubectl apply -k kubernetes/base
```

## Helm

Renderizar os templates:

```bash
helm template devops-playground ./helm/devops-playground
```

Instalar:

```bash
helm install devops-playground ./helm/devops-playground
```

Atualizar:

```bash
helm upgrade devops-playground ./helm/devops-playground
```

---

# 🔄 GitOps com ArgoCD

O projeto utiliza o ArgoCD para implementar um fluxo GitOps sobre o cluster Kubernetes.

O Helm Chart da aplicação é utilizado como fonte de definição dos recursos Kubernetes, enquanto o ArgoCD monitora o repositório Git e mantém o estado do cluster sincronizado com o estado desejado.

## Recursos utilizados

- ArgoCD Application
- ArgoCD Project
- Helm Chart
- Auto Sync
- Self Heal
- Automated Prune

# 📊 Observabilidade

A partir da Semana 10, o projeto possui uma stack completa de observabilidade baseada no `kube-prometheus-stack`, implantada no Kubernetes com Helm e ArgoCD.

## Componentes

- **Prometheus:** coleta métricas do cluster Kubernetes e das aplicações.
- **Grafana:** disponibiliza dashboards e visualização das métricas.
- **Alertmanager:** gerencia alertas.
- **Node Exporter:** coleta métricas dos nós Kubernetes.
- **kube-state-metrics:** expõe métricas sobre os objetos do Kubernetes.

## Arquitetura

```text
GitHub
   |
   v
ArgoCD
   |
   +-- prometheus-crds
   |       |
   |       v
   |   Prometheus Operator CRDs
   |
   +-- kube-prometheus-stack
           |
           +-- Prometheus
           +-- Grafana
           +-- Alertmanager
           +-- Node Exporter
           +-- kube-state-metrics
```

## Gerenciamento dos CRDs

Os CRDs do Prometheus Operator são gerenciados por uma Application independente da stack principal:

```text
observability/
├── prometheus-crds/
│   └── application.yaml
└── kube-prometheus-stack/
    ├── application.yaml
    ├── values.yaml
    └── README.md
```

- A Application `prometheus-crds` instala o chart `prometheus-operator-crds` separadamente.
- A Application `kube-prometheus-stack` define `crds.enabled=false`, evitando que o chart principal também tente instalar os CRDs.
- Essa separação evita conflitos de gerenciamento dos CRDs entre os charts Helm; o ArgoCD gerencia cada etapa por sua Application.
- A Application dos CRDs usa `ServerSideApply=true` e `prune: false` para evitar a exclusão automática de CRDs em uso.

Versões utilizadas:

- `prometheus-operator-crds`: `33.0.2`
- `kube-prometheus-stack`: `88.2.0`

Para o bootstrap, aplique e sincronize `prometheus-crds` primeiro; depois, sincronize `kube-prometheus-stack`. A stack utiliza serviços `NodePort`. A validação da Semana 10 incluiu reconstruir o cluster Kind e verificar o funcionamento dos componentes da observabilidade e da aplicação.

### Semana 10 - Observabilidade

- Implementação da stack `kube-prometheus-stack` via ArgoCD.
- Criação da Application `prometheus-crds` separada.
- Gerenciamento dos CRDs do Prometheus Operator.
- Integração entre Helm, ArgoCD e Kubernetes.
- Instalação de Prometheus, Grafana, Alertmanager, Node Exporter e kube-state-metrics.
- Configuração de serviços NodePort e uso de ServerSideApply.
- Reconstrução do cluster Kind e validação completa do ambiente.

## Fluxo GitOps

```text
GitHub
   │
   ▼
ArgoCD
   │
   ▼
Helm Chart
   │
   ▼
Kubernetes

---

# 📈 Roadmap

- [x] Semana 1 - Ambiente
- [x] Semana 2 - Linux
- [x] Semana 3 - Git
- [x] Semana 4 - .NET
- [x] Semana 5 - Docker
- [x] Semana 6 - GitHub Actions
- [x] Semana 7 - Kubernetes
- [x] Semana 8 - Helm
- [x] Semana 9 - ArgoCD
- [x] Semana 10 - Observabilidade com Prometheus e Grafana
- [ ] Semana 11 - Terraform
- [ ] Semana 12 - Ansible
- [ ] Semana 13 - Segurança
- [ ] Semana 14 - Projeto Final

---

# 📄 Licença

Projeto desenvolvido exclusivamente para fins de estudo e evolução profissional em DevOps e Cloud Engineering.