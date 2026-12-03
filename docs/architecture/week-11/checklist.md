# Checklist - Semana 11: Logs com Loki, Promtail e LogQL

---

## ✅ Entregáveis Obrigatórios

### Infraestrutura
- [ ] **Loki** deployado via ArgoCD (Application `loki` sincronizada)
- [ ] **Promtail** rodando como DaemonSet em todos os nós
- [ ] **PVC do Loki** bound com 5Gi disponíveis
- [ ] **Retenção de 7 dias** configurada e validada
- [ ] **Schema v11** (boltdb-shipper + filesystem) configurado

### Integração
- [ ] **Datasource Loki** aparecendo automaticamente no Grafana (via sidecar)
- [ ] **Logs da aplicação .NET** visíveis no Grafana Explore
- [ ] **Labels automáticos** funcionando: `namespace`, `pod`, `container`, `app`
- [ ] **Structured metadata** para `traceId`, `requestId` (preparado para Semana 12)

### Documentação
- [ ] `observability/loki/README.md` completo
- [ ] `observability/loki/values.yaml` versionado
- [ ] `observability/loki/application.yaml` versionado
- [ ] `docs/troubleshooting/week-11/loki-promtail.md` criado
- [ ] `docs/architecture/week-11/architecture-update.md` criado
- [ ] `docs/architecture/week-11/interview-questions.md` criado
- [ ] `docs/architecture/week-11/checklist.md` criado (este arquivo)
- [ ] `README.md` atualizado com Semana 11

### Versionamento
- [ ] Tag Git `v0.11.0` criada
- [ ] Conventional Commits usados na branch da Semana 11
- [ ] Pull Request revisada e mergida na `main`
- [ ] CHANGELOG atualizado (se aplicável)

---

## 🧪 Validações Técnicas

### Loki
- [ ] `kubectl get pods -n monitoring loki-0` → `1/1 Running`
- [ ] `kubectl get pvc -n monitoring data-loki-0` → `Bound`
- [ ] `kubectl exec -n monitoring loki-0 -- cat /etc/loki/local-config.yaml` → config correta
- [ ] API `/ready` respondendo: `curl http://loki.monitoring:3100/ready`
- [ ] Métricas expostas: `curl http://loki.monitoring:3100/metrics | grep loki_`

### Promtail
- [ ] `kubectl get daemonset -n monitoring promtail` → `DESIRED=CURRENT=READY=3` (3 nós Kind)
- [ ] `kubectl logs -n monitoring -l app=promtail --tail=20` → sem erros
- [ ] Config efetiva válida: `kubectl exec -n monitoring -l app=promtail -- cat /etc/promtail/config.yml`
- [ ] Enviando para Loki: `curl http://loki.monitoring:3100/metrics | grep promtail_lines_sent_total`

### Grafana + Loki
- [ ] Datasource "Loki" em Configuration → Data Sources → Type: Loki
- [ ] Query `{app="devops-api"}` retorna logs no Explore
- [ ] Query `{namespace="devops-playground"}` retorna logs de todos os pods
- [ ] Filtro por label: `{app="devops-api", namespace="devops-playground"}`
- [ ] Pipeline LogQL: `{app="devops-api"} |= "error" | json | level="error"`
- [ ] Range vector: `rate({app="devops-api"} [5m])` gera gráfico
- [ ] Dashboard de logs criado (opcional mas recomendado)

### ArgoCD
- [ ] `argocd app get loki` → `Sync Status: Synced`, `Health Status: Healthy`
- [ ] `argocd app get loki` → `Auto Sync: Enabled`, `Prune: true`, `Self Heal: true`
- [ ] Sync manual funciona: `argocd app sync loki --dry-run` → sem erros

---

## 🐛 Troubleshooting Validado

### Cenários Testados
- [ ] **Loki pod deletado** → Recriado automaticamente (Self Heal)
- [ ] **Promtail pod deletado** → Recriado no mesmo nó (DaemonSet)
- [ ] **Erro 500 na API** → Log capturado e buscável com `|= "error"`
- [ ] **Cluster Kind reiniciado** → Bootstrap completo via ArgoCD (ordem: crds → kps → loki → app)

### Problemas Conhecidos Documentados
- [ ] PVC Pending no Kind → Solução: local-path-provisioner documentado
- [ ] Promtail RBAC → ClusterRole/ClusterRoleBinding criados pelo chart
- [ ] Grafana sem datasource → Sidecar labels + grafana_datasource=1 documentado
- [ ] Loki OOMKilled → Limits de memória ajustados no values.yaml
- [ ] Cardinalidade alta → Structured metadata para traceId/requestId documentado

---

## 📚 Conhecimentos Consolidados

### Conceitos
- [ ] Diferença Loki vs ELK (indexação por labels vs full-text)
- [ ] Arquitetura Loki: Distributor, Ingester, Querier, Compactor, Ruler
- [ ] Promtail: DaemonSet, Kubernetes SD, Pipeline Stages
- [ ] Labels vs Structured Metadata (cardinalidade)
- [ ] LogQL: Selectors, Filter Expressions, Pipeline Stages, Range Vectors
- [ ] Retenção e Compaction no Loki

### Prática
- [ ] Deploy Loki Stack via Helm + ArgoCD
- [ ] Configuração de values.yaml para ambiente Kind
- [ ] Debug de coleta de logs (promtail logs, positions file)
- [ ] Criação de queries LogQL para dashboards
- [ ] Correlação logs-métricas no Grafana
- [ ] Troubleshooting real de PVC, RBAC, DNS, OOM

### Boas Práticas
- [ ] Labels de baixa cardinalidade apenas
- [ ] Structured metadata para alta cardinalidade
- [ ] Pipeline stages: parse → label → structured_metadata
- [ ] Retenção configurada no limits_config + table_manager
- [ ] Multi-tenancy preparado (auth_enabled=false por enquanto)
- [ ] ServerSideApply no ArgoCD para CRDs grandes

---

## 🎯 Próximos Passos (Semana 12)

- [ ] Instrumentar aplicação .NET com OpenTelemetry SDK
- [ ] Configurar OTLP Exporter → Jaeger Collector
- [ ] Deploy Jaeger via ArgoCD (namespace monitoring)
- [ ] Correlacionar: TraceID nos logs (structured_metadata) → Link Grafana → Jaeger
- [ ] Dashboards unificados: RED Metrics + Logs + Traces
- [ ] Atualizar documentação e checklist Semana 12

---

## 📝 Assinatura

**Semana concluída em:** _______________  
**Validado por:** _______________  
**Tag Git:** `v0.11.0`  
**Commit:** _______________