# Troubleshooting - Semana 11: Loki + Promtail

## Problemas Comuns e Soluções

---

### 1. Loki Pod em Pending (PVC não bindado)

**Sintoma:**
```bash
kubectl get pods -n monitoring
NAME                              READY   STATUS    RESTARTS   AGE
loki-0                            0/1     Pending   0          5m
```

```bash
kubectl describe pvc data-loki-0 -n monitoring
Events:
  Warning  FailedBinding  10s (x5 over 1m)  persistentvolume-controller  no persistent volumes available for this claim
```

**Causa:** Kind não tem provisionador dinâmico de volumes por padrão.

**Solução 1 - Instalar local-path-provisioner (Recomendado):**
```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.30/deploy/local-path-storage.yaml

kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

**Solução 2 - Usar hostPath (Desenvolvimento rápido):**
Editar `values.yaml` do Loki:
```yaml
loki:
  persistence:
    enabled: false  # Desabilita PVC, usa emptyDir
```
⚠️ **Atenção:** Logs perdidos ao reiniciar pod.

**Solução 3 - Criar PV manualmente:**
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: loki-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: standard
  hostPath:
    path: /mnt/data/loki
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-loki-0
  namespace: monitoring
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard
  resources:
    requests:
      storage: 5Gi
  volumeName: loki-pv
```

---

### 2. Promtail não coleta logs (RBAC)

**Sintoma:**
```bash
kubectl logs -n monitoring -l app=promtail
level=error msg="failed to list pods" error="pods is forbidden: User \"system:serviceaccount:monitoring:promtail\" cannot list resource \"pods\" in API group \"\" at the cluster scope"
```

**Causa:** ServiceAccount do Promtail não tem permissões RBAC.

**Solução:** O chart `loki-stack` já cria o ClusterRole/ClusterRoleBinding. Verificar se foram aplicados:
```bash
kubectl get clusterrole | grep promtail
kubectl get clusterrolebinding | grep promtail
```

Se não existirem, aplicar manualmente:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: promtail
rules:
  - apiGroups: [""]
    resources: ["pods", "nodes", "namespaces"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: promtail
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: promtail
subjects:
  - kind: ServiceAccount
    name: promtail
    namespace: monitoring
```

---

### 3. Grafana não mostra datasource Loki

**Sintoma:** No Grafana (Explore), dropdown de datasources não mostra "Loki".

**Causa:** Sidecar do Loki não criou o datasource no Grafana do kube-prometheus-stack.

**Solução 1 - Verificar se sidecar está configurado:**
```yaml
# values.yaml do loki-stack
grafana:
  enabled: false
  sidecar:
    datasources:
      enabled: true
      default: true
```

**Solução 2 - Verificar labels no Grafana do kube-prometheus-stack:**
O Grafana do kube-prometheus-stack precisa ter labels para o sidecar encontrar:
```bash
kubectl get deployment -n monitoring grafana -o yaml | grep -A5 "labels:"
```

Deve ter:
```yaml
labels:
  grafana_datasource: "1"
```

Se não tiver, patchar:
```bash
kubectl patch deployment grafana -n monitoring -p '{"spec":{"template":{"metadata":{"labels":{"grafana_datasource":"1"}}}}}'
```

**Solução 3 - Criar datasource manualmente no Grafana:**
1. Acessar Grafana → Configuration → Data Sources → Add data source
2. Selecionar **Loki**
3. URL: `http://loki.monitoring.svc.cluster.local:3100`
4. Access: `Proxy`
5. Save & Test

---

### 4. Loki consome muita memória (OOMKilled)

**Sintoma:**
```bash
kubectl get pods -n monitoring
NAME      READY   STATUS      RESTARTS   AGE
loki-0    0/1     OOMKilled   3          10m
```

**Causa:** Limites de memória muito baixos para volume de logs.

**Solução:** Aumentar limites no `values.yaml`:
```yaml
loki:
  resources:
    requests:
      cpu: 200m
      memory: 512Mi
    limits:
      cpu: 1000m
      memory: 2Gi
```

Também ajustar config do Loki para limitar ingestion:
```yaml
loki:
  config:
    limits_config:
      ingestion_rate_mb: 10
      ingestion_burst_size_mb: 20
      per_stream_rate_limit: 10MB
      per_stream_rate_limit_burst: 20MB
```

---

### 5. Logs não aparecem no Grafana (Label mismatch)

**Sintoma:** Query `{app="devops-api"}` retorna vazio, mas `{namespace="devops-playground"}` funciona.

**Causa:** Promtail não está aplicando label `app` corretamente.

**Verificar labels coletados:**
```bash
# No Grafana Explore, usar query:
{namespace="devops-playground"} | json | __labels__
```

**Solução - Ajustar pipeline_stages no Promtail:**
```yaml
promtail:
  config:
    scrape_configs:
      - job_name: kubernetes-pods
        pipeline_stages:
          - docker: {}
          - cri: {}
          - labels:
              app:
              app_kubernetes_io_name:
              app_kubernetes_io_instance:
        kubernetes_sd_configs:
          - role: pod
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_label_app]
            target_label: app
          - source_labels: [__meta_kubernetes_pod_label_app_kubernetes_io_name]
            target_label: app
            replacement: $1
            action: replace
```

**Verificar labels do pod da aplicação:**
```bash
kubectl get pods -n devops-playground --show-labels
```
Deve ter label `app=devops-api` ou `app.kubernetes.io/name=devops-playground`.

---

### 6. Erro de conexão Loki → Grafana (DNS)

**Sintoma:** Grafana mostra "Failed to connect to Loki" ao testar datasource.

**Causa:** DNS do cluster não resolve `loki.monitoring.svc.cluster.local`.

**Verificar:**
```bash
# De dentro de um pod no cluster
kubectl run -it --rm --restart=Never curl --image=curlimages/curl -- nslookup loki.monitoring.svc.cluster.local
kubectl run -it --rm --restart=Never curl --image=curlimages/curl -- curl -v http://loki.monitoring.svc.cluster.local:3100/ready
```

**Solução:** Usar FQDN correto ou IP do service:
```bash
kubectl get svc -n monitoring loki
# NAME   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
# loki   ClusterIP   10.96.123.45    <none>        3100/TCP   1h
```

No datasource do Grafana, usar: `http://loki.monitoring.svc.cluster.local:3100` ou `http://10.96.123.45:3100`

---

### 7. ArgoCD não sincroniza Loki (CRD conflict)

**Sintoma:**
```bash
argocd app sync loki
# Error: cannot patch "loki" with kind LokiStack: LokiStack.loki.grafana.com "loki" is invalid: metadata.annotations: Too long: must have at most 262144 bytes
```

**Causa:** Annotations muito grandes (geralmente `kubectl.kubernetes.io/last-applied-configuration`).

**Solução:** Adicionar `ignoreDifferences` no Application:
```yaml
ignoreDifferences:
  - group: loki.grafana.com
    kind: LokiStack
    jsonPointers:
      - /metadata/annotations
```

Ou usar `ServerSideApply=true` no syncOptions (já configurado no application.yaml).

---

### 8. Logs duplicados ou fora de ordem

**Sintoma:** Mesmo log aparece múltiplas vezes ou fora de ordem temporal.

**Causa:** Promtail reiniciando e reenviando positions, ou múltiplos Promtails coletando mesmo log.

**Solução:**
```yaml
promtail:
  config:
    positions:
      filename: /tmp/positions.yaml
    # Garantir apenas 1 réplica por nó
  daemonset:
    updateStrategy:
      type: RollingUpdate
```

Verificar se não há múltiplos DaemonSets:
```bash
kubectl get daemonset -n monitoring | grep promtail
```

---

### 9. Loki não retém logs por 7 dias

**Sintoma:** Logs mais antigos que 1-2 dias desaparecem.

**Verificar config de retenção:**
```bash
kubectl exec -n monitoring loki-0 -- cat /etc/loki/local-config.yaml | grep -A5 retention
```

**Solução:** Ajustar no `values.yaml`:
```yaml
loki:
  config:
    limits_config:
      retention_period: 168h  # 7 dias
    table_manager:
      retention_deletes_enabled: true
      retention_period: 168h
    chunk_store_config:
      max_look_back_period: 168h
```

---

### 10. Cluster Kind reiniciado - Tudo para de funcionar

**Sintoma:** Após reiniciar o PC/Kind, pods em CrashLoopBackOff ou Pending.

**Checklist de recuperação:**
```bash
# 1. Verificar nodes
kubectl get nodes

# 2. Recriar cluster se necessário
kind delete cluster --name devops-playground
kind create cluster --name devops-playground --config kind-config.yaml

# 3. Reinstalar Ingress NGINX
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# 4. Reinstalar ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 5. Sincronizar Applications na ordem:
argocd app sync prometheus-crds
argocd app sync kube-prometheus-stack
argocd app sync loki
argocd app sync devops-playground
```

---

## Comandos Úteis de Debug

```bash
# Status geral
kubectl get all -n monitoring

# Logs Loki
kubectl logs -n monitoring loki-0

# Logs Promtail (em um nó específico)
kubectl logs -n monitoring -l app=promtail --tail=100

# Ver config do Loki
kubectl exec -n monitoring loki-0 -- cat /etc/loki/local-config.yaml

# Ver config do Promtail
kubectl exec -n monitoring -l app=promtail -- cat /etc/promtail/config.yml

# Testar query LogQL via API
curl -G -s "http://loki.monitoring.svc.cluster.local:3100/loki/api/v1/query" \
  --data-urlencode 'query={app="devops-api"}' \
  --data-urlencode 'limit=10'

# Ver PVCs
kubectl get pvc -n monitoring

# Ver storage classes
kubectl get sc

# Forçar resync ArgoCD
argocd app sync loki --prune
```

---

## Validação Pós-Fix

Após corrigir qualquer problema, validar:

1. **Loki saudável:** `kubectl get pods -n monitoring loki-0` → `1/1 Running`
2. **Promtail em todos os nós:** `kubectl get daemonset -n monitoring promtail` → `DESIRED = CURRENT = READY = NÚMERO_DE_NÓS`
3. **Logs aparecendo:** No Grafana Explore, `{app="devops-api"}` retorna logs recentes
4. **Retenção:** Logs de 1-7 dias atrás ainda disponíveis
5. **ArgoCD sincronizado:** `argocd app get loki` → `Sync Status: Synced` e `Health Status: Healthy`