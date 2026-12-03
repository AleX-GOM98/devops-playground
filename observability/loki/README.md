# Loki Stack - Semana 11

## Objetivo

Implementar centralização de logs no projeto DevOps Playground utilizando **Grafana Loki** e **Promtail**, integrando com a stack de observabilidade existente (Prometheus + Grafana).

---

## Componentes

| Componente | Descrição |
|------------|-----------|
| **Loki** | Agregador de logs leve, inspirado no Prometheus, que indexa apenas metadados (labels) |
| **Promtail** | Agente de coleta de logs que roda em cada nó (DaemonSet) e envia para o Loki |
| **Grafana** | Já existente no kube-prometheus-stack - usado para visualização via LogQL |

---

## Arquitetura

```text
┌─────────────────────────────────────────────────────────────────┐
│                        Cluster Kubernetes (Kind)                │
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐  │
│  │  Aplicação  │    │  Promtail   │    │       Loki          │  │
│  │  (.NET API) │───▶│  (DaemonSet)│───▶│  (StatefulSet)      │  │
│  └─────────────┘    └─────────────┘    └──────────┬──────────┘  │
│                                                   │             │
│  ┌───────────────────────────────────────────────┘             │
│  │                        Grafana (já existente)               │
│  │                    Consulta via LogQL                        │
│  └────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Deploy via ArgoCD

O Loki é deployado como uma Application separada no ArGoCD:

```yaml
# observability/loki/application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: loki
  namespace: argocd
spec:
  source:
    repoURL: https://grafana.github.io/helm-charts
    chart: loki-stack
    targetRevision: 2.12.0
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

## Configuração Principal (values.yaml)

### Loki
- **Persistência**: PVC de 5Gi com storageClass `standard`
- **Retenção**: 7 dias (168h)
- **Schema**: v11 (boltdb-shipper + filesystem)
- **Autenticação**: Desabilitada (ambiente local)

### Promtail
- **DaemonSet**: Roda em todos os nós
- **Coleta**: Logs de containers via CRI/Docker
- **Labels automáticos**: namespace, pod, container, app, instance
- **Envio**: Para `http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/push`

### Integração Grafana
- Grafana **não** é instalado pelo loki-stack (já existe no kube-prometheus-stack)
- Sidecar de datasources configurado para auto-registrar o Loki no Grafana existente
- Datasource: `Loki` → `http://loki.monitoring.svc.cluster.local:3100`

---

## LogQL - Exemplos de Consultas

### Básicas
```logql
# Todos os logs da aplicação
{app="devops-api"}

# Logs de erro
{app="devops-api"} |= "error"

# Logs de um namespace específico
{namespace="devops-playground"}

# Logs de um pod específico
{pod="devops-api-7b9c5d6f-xyz"}
```

### Com Filtros Avançados
```logql
# Erros nos últimos 15 minutos
{app="devops-api"} |= "error" | json | level="error"

# Requisições HTTP com status 5xx
{app="devops-api"} | json | status_code >= 500

# Latência alta (> 1s)
{app="devops-api"} | json | duration > 1000000000

# Contar erros por pod
sum by (pod) (count_over_time({app="devops-api"} |= "error" [5m]))
```

### Range Vectors (para gráficos)
```logql
# Taxa de erros por minuto
rate({app="devops-api"} |= "error" [1m])

# Throughput de logs
rate({app="devops-api"} [5m])

# Quantis de latência (p50, p95, p99)
histogram_quantile(0.50, rate({app="devops-api"} | json | __name__="http_request_duration_seconds_bucket" [5m]))
histogram_quantile(0.95, rate({app="devops-api"} | json | __name__="http_request_duration_seconds_bucket" [5m]))
histogram_quantile(0.99, rate({app="devops-api"} | json | __name__="http_request_duration_seconds_bucket" [5m]))
```

---

## Troubleshooting

### Loki não inicia (PVC Pending)
```bash
# Verificar storage class
kubectl get sc

# Verificar PVC
kubectl get pvc -n monitoring

# Se não houver storage class padrão, criar:
kubectl patch storageclass standard -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

### Promtail não coleta logs
```bash
# Verificar se Promtail está rodando
kubectl get pods -n monitoring -l app=promtail

# Ver logs do Promtail
kubectl logs -n monitoring -l app=promtail

# Verificar permissões RBAC
kubectl auth can-i get pods --as=system:serviceaccount:monitoring:promtail
```

### Grafana não mostra datasource Loki
```bash
# Verificar se sidecar criou o datasource
kubectl get secret -n monitoring -l grafana_datasource=1

# Forçar resync do ArgoCD
argocd app sync loki
```

### Cluster Kind sem persistência
O Kind não tem provisionador dinâmico por padrão. Opções:
1. Usar `hostPath` no PV (simples para dev)
2. Instalar `local-path-provisioner`
3. Usar `rancher/local-path-provisioner`

---

## Validação da Semana 11

### Checklist
- [ ] Loki deployado via ArgoCD (Application `loki` sincronizada)
- [ ] Promtail rodando como DaemonSet em todos os nós
- [ ] PVC do Loki bound e com 5Gi disponíveis
- [ ] Datasource Loki aparecendo no Grafana automaticamente
- [ ] Consulta LogQL básica funcionando: `{app="devops-api"}`
- [ ] Logs da aplicação .NET aparecendo no Grafana (Explore)
- [ ] Filtros por label (namespace, pod, container) funcionando
- [ ] Retenção de 7 dias configurada e validada

### Testes de Troubleshooting
1. **Deletar pod do Loki** → Verificar Self Heal do ArGoCD
2. **Parar Promtail** → Verificar se logs param de chegar
3. **Gerar erro na API** → Buscar com `{app="devops-api"} |= "error"`
4. **Recriar cluster Kind** → Validar rebuild completo via ArGoCD

---

## Próximos Passos (Semana 12 - Tracing)

- Implementar **Jaeger** para distributed tracing
- Instrumentar aplicação .NET com **OpenTelemetry**
- Correlacionar logs (Loki) + métricas (Prometheus) + traces (Jaeger)
- Configurar exemplos de traces no Grafana

---

## Referências

- [Loki Documentation](https://grafana.com/docs/loki/latest/)
- [Promtail Configuration](https://grafana.com/docs/loki/latest/clients/promtail/configuration/)
- [LogQL Reference](https://grafana.com/docs/loki/latest/logql/)
- [loki-stack Helm Chart](https://github.com/grafana/helm-charts/tree/main/charts/loki-stack)
- [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)