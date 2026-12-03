# Atualização da Arquitetura - Semana 11: Logs Centralizados

---

## Visão Geral da Evolução

### Antes (Semana 10 - Métricas apenas)
```text
┌─────────────────────────────────────────────────────────────────┐
│                      Kubernetes Cluster (Kind)                  │
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │  Aplicação   │    │  Prometheus  │    │     Grafana      │  │
│  │  (.NET API)  │───▶│  (Metrics)   │───▶│  (Dashboards)    │  │
│  └──────────────┘    └──────────────┘    └──────────────────┘  │
│         │                   │                    │               │
│         │                   ▼                    │               │
│         │            ┌──────────────┐            │               │
│         └───────────▶│ Alertmanager │            │               │
│                      └──────────────┘            │               │
└─────────────────────────────────────────────────────────────────┘
```

### Depois (Semana 11 - Métricas + Logs)
```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Kubernetes Cluster (Kind)                            │
│                                                                             │
│  ┌──────────────┐                                                          │
│  │  Aplicação   │                                                          │
│  │  (.NET API)  │                                                          │
│  └──────┬───────┘                                                          │
│         │                                                                   │
│         ├──▶ stdout/stderr (container logs)                                │
│         │                                                                   │
│         ▼                                                                   │
│  ┌─────────────────────┐     ┌──────────────┐     ┌──────────────────┐    │
│  │      Promtail       │────▶│     Loki     │◀───▶│     Grafana      │    │
│  │   (DaemonSet)       │     │  (StatefulSet)│     │  (Logs + Metrics)│    │
│  └─────────────────────┘     └──────────────┘     └──────────────────┘    │
│         │                           │                    │                  │
│         │                           │                    │                  │
│         ▼                           ▼                    ▼                  │
│  ┌─────────────────────┐     ┌──────────────┐     ┌──────────────────┐    │
│  │  Service Discovery  │     │  Persistence │     │  LogQL Queries   │    │
│  │  (K8s SD Configs)   │     │  (PVC 5Gi)   │     │  Dashboards/Explore│   │
│  └─────────────────────┘     └──────────────┘     └──────────────────┘    │
│                                                                             │
│  ┌──────────────┐    ┌──────────────┐     ┌──────────────────┐            │
│  │  Prometheus  │    │ Alertmanager │     │  Correlation     │            │
│  │  (Metrics)   │───▶│  (Alerts)    │     │  (TraceID link)  │            │
│  └──────────────┘    └──────────────┘     └──────────────────┘            │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Componentes Adicionados

### 1. Loki (StatefulSet)
| Aspecto | Configuração |
|---------|-------------|
| **Replicas** | 1 (single node, HA futuramente) |
| **Storage** | PVC 5Gi, storageClass `standard` |
| **Retenção** | 7 dias (168h) |
| **Schema** | v11 (boltdb-shipper + filesystem) |
| **Porta** | 3100 (HTTP), 9095 (gRPC) |
| **Auth** | Desabilitado (dev local) |

### 2. Promtail (DaemonSet)
| Aspecto | Configuração |
|---------|-------------|
| **Deployment** | DaemonSet (1 por nó) |
| **Descoberta** | Kubernetes SD (role: pod, node) |
| **Coleta** | CRI (containerd) + Docker fallback |
| **Labels auto** | namespace, pod, container, app, instance |
| **Envio** | HTTP push para `loki.monitoring.svc:3100` |
| **Posições** | `/tmp/positions.yaml` (arquivo local) |

### 3. Integração Grafana
- **Datasource Loki** auto-registrado via sidecar
- **Explore**: Aba dedicada para LogQL
- **Dashboards**: Painéis mistos (logs + métricas)
- **Correlação**: TraceID como derived field → link para Jaeger (futuro)

---

## Fluxo de Dados

### Coleta de Logs
```text
1. Aplicação .NET escreve logs estruturados (JSON) no stdout
   │
   ▼
2. Container runtime (containerd) captura stdout/stderr
   │
   ▼
3. Promtail (DaemonSet) faz tail via CRI socket
   │
   ▼
4. Pipeline stages processam:
   - docker/cri: parse formato container
   - json: extrai campos (level, message, traceId, etc.)
   - labels: cria labels de baixa cardinalidade (app, namespace)
   - structured_metadata: anexa alta cardinalidade (traceId, requestId)
   │
   ▼
5. Promtail envia batch para Loki API (/loki/api/v1/push)
   │
   ▼
6. Loki Distributor valida, divide em streams, encaminha para Ingester
   │
   ▼
7. Ingester: memória → flush chunks + index → storage (PVC)
```

### Consulta de Logs
```text
1. Usuário faz query LogQL no Grafana Explore
   │
   ▼
2. Grafana proxy request para Loki Querier
   │
   ▼
3. Querier:
   - Dados recentes (< 2h): consulta Ingester direto
   - Dados antigos: lê chunks do storage (PVC/S3)
   │
   ▼
4. Retorna streams + entries para Grafana
   │
   ▼
5. Grafana renderiza: tabela, gráfico, logs brutos
```

---

## Labels e Cardinalidade - Decisões de Design

### Labels Criados (Baixa Cardinalidade)
```yaml
# Via kubernetes_sd_configs + relabel_configs
- namespace: devops-playground, monitoring, kube-system...
- pod: devops-api-7b9c5d6f-xyz, postgres-0, promtail-xyz...
- container: devops-api, postgres, promtail...
- app: devops-api, postgres, prometheus, grafana...
- instance: devops-playground (helm release)
- node: kind-control-plane, kind-worker, kind-worker2
```

### Structured Metadata (Alta Cardinalidade - NÃO indexados)
```json
// Via pipeline_stages > structured_metadata
{
  "traceId": "abc123def456",
  "spanId": "span789",
  "requestId": "req-xyz-123",
  "userId": "user-456"
}
```

### Rationale
- **~50 streams únicos** (namespace × app × pod) - bem dentro do limite (100k)
- **TraceID/RequestID** não criam streams separados - evita cardinalidade explosiva
- **Correlação** via structured metadata + Grafana derived fields

---

## ArgoCD - Nova Application

### observability/loki/application.yaml
```yaml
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
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```

### Ordem de Bootstrap (Atualizada)
```bash
# 1. CRDs do Prometheus Operator
argocd app sync prometheus-crds

# 2. Stack Prometheus/Grafana
argocd app sync kube-prometheus-stack

# 3. NOVO: Stack Loki/Promtail
argocd app sync loki

# 4. Aplicação principal
argocd app sync devops-playground
```

---

## Validação da Semana 11

### Checklist Técnico
- [ ] Loki StatefulSet `1/1 Running` no namespace `monitoring`
- [ ] Promtail DaemonSet `DESIRED=CURRENT=READY=NÓS` no namespace `monitoring`
- [ ] PVC `data-loki-0` `Bound` com 5Gi
- [ ] Datasource "Loki" visível no Grafana (Configuration → Data Sources)
- [ ] Query `{app="devops-api"}` retorna logs no Grafana Explore
- [ ] Filtros funcionam: `{namespace="devops-playground"} |= "error"`
- [ ] Labels aparecem: `namespace`, `pod`, `container`, `app`
- [ ] Retenção: logs de 3+ dias ainda acessíveis
- [ ] ArgoCD: `Sync Status: Synced`, `Health Status: Healthy`

### Testes de Troubleshooting Realizados
- [ ] Deletar pod `loki-0` → Self Heal recria
- [ ] Deletar pod `promtail-xyz` → DaemonSet recria no mesmo nó
- [ ] Gerar erro na API (`GET /api/clientes/999`) → Buscar `{app="devops-api"} |= "error"`
- [ ] Reiniciar cluster Kind → Bootstrap completo via ArgoCD funciona

---

## Próximos Passos (Semana 12 - Tracing)

### Jaeger + OpenTelemetry
1. **Instrumentar aplicação .NET** com OpenTelemetry SDK
2. **Exporter OTLP** → Jaeger Collector
3. **Jaeger** deployado via ArGoCD (namespace `monitoring`)
4. **Correlação**: TraceID nos logs (structured metadata) → link Grafana Loki → Jaeger
5. **Dashboards**: RED metrics (Rate, Errors, Duration) + Traces + Logs unificados

### Arquitetura Alvo (Semana 12)
```text
┌─────────────────────────────────────────────────────────────────────┐
│                      Observabilidade Completa (3 Pilares)           │
│                                                                     │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐                        │
│   │ Metrics │    │  Logs   │    │ Traces  │                        │
│   │Prometheus│    │  Loki   │    │ Jaeger  │                        │
│   └────┬────┘    └────┬────┘    └────┬────┘                        │
│        │              │              │                              │
│        └──────────────┼──────────────┘                              │
│                       ▼                                              │
│              ┌─────────────────┐                                    │
│              │     Grafana     │                                    │
│              │  (Unified View) │                                    │
│              └─────────────────┘                                    │
└─────────────────────────────────────────────────────────────────────┘
```