# Perguntas de Entrevista - Semana 11: Logs com Loki, Promtail e LogQL

---

## Conceitos Fundamentais

### 1. O que é o Grafana Loki e como ele difere do ELK Stack (Elasticsearch, Logstash, Kibana)?

**Resposta esperada:**
- Loki é um sistema de agregação de logs **leve** e **custo-efetivo**
- **Diferença principal**: Loki indexa apenas **metadados (labels)**, não o conteúdo completo do log
- ELK indexa todo o texto → mais caro (CPU, RAM, disco), mais lento para ingestão
- Loki usa mesma filosofia do Prometheus: labels para busca, armazenamento de chunks comprimidos
- Loki não faz full-text search; usa **LogQL** (similar a PromQL) para filtrar por labels + parsing

---

### 2. Explique a arquitetura do Loki (Componentes: Ingester, Querier, Compactor, etc.)

**Resposta esperada:**
- **Distributor**: Recebe logs, valida, divide em streams, encaminha para ingesters
- **Ingester**: Escreve logs em memória, faz flush para storage (chunks + index), replica (replication_factor)
- **Querier**: Executa consultas LogQL, busca em ingesters (dados recentes) e storage (dados antigos)
- **Query Frontend**: Cache de resultados, parallelização de queries, retry
- **Compactor**: Compacts chunks, cria index boltdb-shipper, aplica retenção (delete)
- **Ruler**: Avalia regras de alerta e recording rules sobre logs
- **Table Manager**: Gerencia tabelas/partições no storage (schema config)

---

### 3. O que é o Promtail e qual seu papel na arquitetura?

**Resposta esperada:**
- Agente de coleta de logs (similar ao Promtail do Prometheus node_exporter)
- Roda como **DaemonSet** (um por nó Kubernetes)
- Descobre targets via **Kubernetes Service Discovery** (kubernetes_sd_configs)
- Faz **tail** de arquivos de log dos containers (via CRI/Docker socket)
- Enriquece logs com **labels** (namespace, pod, container, labels do pod)
- Envia para Loki via **HTTP API** (`/loki/api/v1/push`)
- Mantém **positions file** para não perder logs em restart

---

### 4. O que são "labels" no Loki e por que são importantes?

**Resposta esperada:**
- Labels são **pares chave-valor** que identificam um stream de logs (ex: `{app="api", namespace="prod"}`)
- **Índice primário** do Loki - busca rápida O(1) por label
- **Cardinalidade**: Número de combinações únicas de labels
  - **Alta cardinalidade** (ex: `request_id`, `user_id`, `timestamp`) → **EVITAR** → explode índice, OOM, lentidão
  - **Baixa cardinalidade** (ex: `app`, `namespace`, `environment`, `pod`) → **IDEAL**
- Labels definem **tenant** (multi-tenancy) e **retenção** por stream

---

## LogQL - Linguagem de Consulta

### 5. Diferença entre **Log Selector** e **Filter Expression** no LogQL?

**Resposta esperada:**
- **Log Selector** (entre chaves `{}`): Filtra pelo **índice** (labels) - **rápido**
  - Ex: `{app="api", namespace="prod"} |= "error"`
- **Filter Expression** (pipeline após selector): Processa **conteúdo** do log - **mais lento**
  - Operadores: `|=`, `!=`, `|~`, `!~` (regex)
  - Pipeline stages: `| json`, `| logfmt`, `| regexp`, `| label_format`, `| unpack`
- **Regra de ouro**: Filtrar o máximo possível no **selector** (labels), mínimo no **pipeline**

---

### 6. Como extrair campos de um log JSON no LogQL?

**Resposta esperada:**
```logql
# Log: {"level":"error","msg":"timeout","service":"payment","duration_ms":5000}
{app="api"} | json | level="error" | service="payment" | duration_ms > 1000
```
- `| json` faz parsing automático
- Campos viram **labels temporários** para filtragem
- Para usar em agregações: `| unwrap duration_ms` → converte para número

---

### 7. Explique **Range Vectors** e funções de agregação no LogQL (ex: `rate`, `count_over_time`)

**Resposta esperada:**
- **Range vector**: Seleção de logs em uma janela de tempo `[5m]`, `[1h]`
- `count_over_time({app="api"} [5m])` → Contagem de logs por stream nos últimos 5 min
- `rate({app="api"} |= "error" [1m])` → Taxa de erros por segundo (por stream)
- `sum by (namespace) (rate({app="api"} [5m]))` → Agrega taxa por namespace
- **Diferença do PromQL**: LogQL opera sobre **logs**, não métricas pré-calculadas
- Útil para: alertas de taxa de erro, throughput de logs, detecção de anomalias

---

### 8. Como criar um dashboard de "Top 10 erros por serviço" no Grafana com Loki?

**Resposta esperada:**
```logql
# Query para Top 10 erros
topk(10, sum by (service, error_message) (count_over_time({app=~".+"} |= "error" | json | unwrap error_message [1h])))
```
- `| json` extrai campos
- `unwrap` converte string para número se necessário
- `sum by` agrega por labels desejados
- `topk` pega top N
- No Grafana: Table ou Bar Gauge visualization

---

## Operação e Troubleshooting

### 9. O que acontece se o Loki ficar sem disco? Como configurar retenção?

**Resposta esperada:**
- Loki para de aceitar writes (ingester retorna 503)
- **Retenção configurada em `limits_config`:**
  ```yaml
  limits_config:
    retention_period: 168h  # 7 dias
  table_manager:
    retention_deletes_enabled: true
    retention_period: 168h
  ```
- **Compactor** executa deletes periódicos
- **Storage**: filesystem (boltdb-shipper) ou S3/GCS/Azure Blob
- **Monitorar**: `loki_disk_space_remaining_bytes`, `loki_boltdb_shipper_active_indexes`

---

### 10. Promtail em CrashLoopBackOff - Como diagnosticar?

**Resposta esperada:**
```bash
# 1. Ver logs
kubectl logs -n monitoring -l app=promtail --previous

# 2. Causas comuns:
# - Permissão no socket CRI (/run/containerd/containerd.sock)
# - RBAC faltando (ClusterRole/ClusterRoleBinding)
# - Config inválido (yaml malformado no values)
# - OOM (memória insuficiente para buffer)
# - Não consegue resolver DNS do Loki

# 3. Verificar config efetiva
kubectl exec -n monitoring -l app=promtail -- cat /etc/promtail/config.yml
```

---

### 11. Como correlacionar **Logs (Loki)** + **Métricas (Prometheus)** + **Traces (Jaeger)** no Grafana?

**Resposta esperada:**
- **Exemplar correlation**: Incluir `traceID` nos logs (OpenTelemetry)
- No Grafana: Data source Loki → "Derived fields" → Transformar `traceID` em link para Jaeger
- No Grafana: Data source Prometheus → "Exemplars" → Link de métrica para trace
- **Unified view**: Dashboard com painéis de logs, métricas e traces lado a lado
- **Correlação temporal**: Mesmo range de tempo nos 3 painéis

---

### 12. O que é **structured metadata** no Loki (v2.9+) e para que serve?

**Resposta esperada:**
- Metadados **não indexados** anexados a cada linha de log
- Diferente de labels: **não afetam cardinalidade**, não criam streams separados
- Uso: `traceID`, `spanID`, `request_id`, `user_id` (alta cardinalidade)
- Config no Promtail:
  ```yaml
  pipeline_stages:
    - json:
        expressions:
          traceID: trace_id
    - labels:
        traceID:  # Isso criaria label - EVITAR
    - structured_metadata:
        traceID:  # Isso NÃO cria label - CORRETO
  ```
- Consulta: `{app="api"} | __structured_metadata__.traceID = "abc123"`

---

## Boas Práticas e Arquitetura

### 13. Quais são as **boas práticas de labels** no Loki para evitar problemas de cardinalidade?

**Resposta esperada:**
| ✅ Bons Labels (Baixa Cardinalidade) | ❌ Maus Labels (Alta Cardinalidade) |
|--------------------------------------|-------------------------------------|
| `app`, `service`, `component`        | `request_id`, `trace_id`, `user_id` |
| `namespace`, `environment`           | `session_id`, `transaction_id`      |
| `pod`, `container` (controlado)      | `ip_address`, `url_path` (raw)      |
| `level` (error, warn, info)          | `timestamp`, `duration_ms`          |
| `kubernetes_node`                    | `error_message` (texto livre)       |

- **Regra**: < 100k streams únicos por tenant
- Use **structured metadata** para alta cardinalidade
- Use **pipeline stages** para extrair e filtrar, não para criar labels

---

### 14. Como fazer **multi-tenancy** no Loki?

**Resposta esperada:**
- Habilitar: `auth_enabled: true` no config do Loki
- Header `X-Scope-OrgID` identifica tenant
- Promtail envia header via `tenant_id` no config
- Cada tenant tem: isolamento de dados, queries, retenção, alertas
- Em Kubernetes: um Loki cluster serve múltiplos namespaces/clusters
- **Trade-off**: Complexidade operacional vs isolamento

---

### 15. Diferença entre **boltdb-shipper** e **tsdb** (novo) no Loki?

**Resposta esperada:**
| Característica | boltdb-shipper (Legado) | TSDB (Novo, v2.7+) |
|----------------|-------------------------|---------------------|
| Index | Boltdb files no storage | Index nativo no storage (similar a Prometheus) |
| Performance | Boa para reads recentes | Melhor para queries longas e high cardinality |
| Compaction | Compactor separado | Compaction integrada |
| Schema | v11 | v13 (TSDB) |
| Recomendação | Estável, compatível | **Padrão recomendado** para novos clusters |

---

## Cenários Práticos

### 16. Cenário: Aplicação .NET logando em JSON estruturado. Como configurar Promtail para extrair `LogLevel`, `SourceContext`, `RequestId`?

**Resposta esperada:**
```yaml
promtail:
  config:
    scrape_configs:
      - job_name: kubernetes-pods
        pipeline_stages:
          - docker: {}
          - cri: {}
          - json:
              expressions:
                level: Level
                source: SourceContext
                requestId: RequestId
                traceId: TraceId
          - labels:
              level:
              source:
          - structured_metadata:
              requestId:
              traceId:
        kubernetes_sd_configs:
          - role: pod
```

---

### 17. Cenário: Precisa alertar quando taxa de erros > 5% por 5 minutos. Como configurar no Loki Ruler?

**Resposta esperada:**
```yaml
# loki-rules.yaml
groups:
  - name: error-rate-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum by (app, namespace) (
            rate({app=~".+"} |= "error" | json | level="error" [5m])
          ) 
          / 
          sum by (app, namespace) (
            rate({app=~".+"} [5m])
          ) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Taxa de erro > 5% em {{ $labels.app }}"
          description: "{{ $value | humanizePercentage }} de erros nos últimos 5 min"
```
- Deploy via ConfigMap + Loki Ruler ou Grafana Alerting

---

### 18. Cenário: Logs pararam de aparecer no Grafana após deploy da aplicação. Checklist de diagnóstico.

**Resposta esperada:**
1. **Aplicação logando?** `kubectl logs -n devops-playground deploy/devops-api`
2. **Promtail rodando?** `kubectl get pods -n monitoring -l app=promtail`
3. **Promtail vendo o pod?** Verificar labels do pod: `kubectl get pods -n devops-playground --show-labels`
4. **Labels batem?** `app=devops-api` ou `app.kubernetes.io/name`?
5. **Loki recebendo?** `curl http://loki.monitoring:3100/metrics | grep loki_distributor_lines_received_total`
6. **Query correta?** Testar no Grafana Explore: `{namespace="devops-playground"}`
7. **ArgoCD sincronizado?** `argocd app get loki` e `argocd app get devops-playground`

---

### 19. Como fazer **backup/restore** dos dados do Loki?

**Resposta esperada:**
- **Filesystem storage**: Backup do diretório `/loki` (chunks + index + boltdb)
- **S3/GCS**: Versionamento do bucket + lifecycle policies
- **Retenção**: Não apagar manualmente - deixar Compactor gerenciar
- **Restore**: Restaurar arquivos no storage, reiniciar Loki
- **Atenção**: Schema version deve ser compatível (v11 → v11)

---

### 20. Qual a estratégia de **migração** do Loki v2 (boltdb-shipper) para v3 (TSDB)?

**Resposta esperada:**
1. Upgradear chart para versão com TSDB (loki-stack 2.12+ / loki 2.9+)
2. Mudar `schema_config` para v13 (TSDB)
3. **Não migra dados antigos automaticamente** - roda ambos schemas em paralelo
4. Dados v11 expiram naturalmente (retenção)
5. Novos dados vão para TSDB
6. Monitorar: `loki_tsdb_*` metrics

---

## Referências de Estudo

- [Loki Documentation](https://grafana.com/docs/loki/latest/)
- [LogQL Reference](https://grafana.com/docs/loki/latest/logql/)
- [Promtail Configuration](https://grafana.com/docs/loki/latest/clients/promtail/configuration/)
- [Loki Best Practices](https://grafana.com/docs/loki/latest/best-practices/)
- [Structured Metadata](https://grafana.com/docs/loki/latest/structured-metadata/)
- [Loki Ruler/Alerting](https://grafana.com/docs/loki/latest/alerting/)
- [TSDB Migration Guide](https://grafana.com/docs/loki/latest/operations/tsdb-migration/)