```
[root@bastion 05-ilba-vault]# cat 00-NameSpace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ilba-vault
  annotations:
    openshift.io/display-name: "HashiCorp Vault"
    openshift.io/description: "HashiCorp Vault is a centralized secrets management system for securing credentials, tokens and sensitive data across the ILBA infrastructure."

[root@bastion 05-ilba-vault]# oc apply -f 00-NameSpace.yaml
```

```
[root@bastion 05-ilba-vault]# cat values.yaml
global:
  enabled: true
  openshift: true
  tlsDisable: true

injector:
  enabled: false

server:
  enabled: true

  nodeSelector:
    node-role.kubernetes.io/infra: ""

  tolerations: []

  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 512Mi

  dev:
    enabled: false

  ha:
    enabled: false

  standalone:
    enabled: true

    config: |-
      ui = true

      disable_mlock = true

      listener "tcp" {
        tls_disable     = 1
        address         = "[::]:8200"
        cluster_address = "[::]:8201"
      }

      storage "file" {
        path = "/vault/data"
      }

  dataStorage:
    enabled: true
    size: 5Gi
    mountPath: /vault/data
    storageClass: rook-ceph-block
    accessMode: ReadWriteOnce

  auditStorage:
    enabled: false

  readinessProbe:
    enabled: true
    path: "/v1/sys/health?sealedcode=204&uninitcode=204"

  livenessProbe:
    enabled: true
    path: "/v1/sys/health?sealedcode=204&uninitcode=204"
    initialDelaySeconds: 30

  service:
    enabled: true
    publishNotReadyAddresses: true

  authDelegator:
    enabled: false

  route:
    enabled: false

  ingress:
    enabled: false

ui:
  enabled: true
  serviceType: ClusterIP

csi:
  enabled: false
```

```
helm upgrade --install vault hashicorp/vault \
  --namespace ilba-vault \
  --version 0.35.0 \
  -f values.yaml
```

```
[root@bastion 05-ilba-vault]# cat 01-route.yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: vault
  namespace: ilba-vault
spec:
  host: vault.172.26.0.12.nip.io
  to:
    kind: Service
    name: vault
    weight: 100
  port:
    targetPort: 8200
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
  wildcardPolicy: None
```

```
[root@bastion 05-ilba-vault]# oc apply -f 01-route.yaml
```

```
[root@bastion 05-ilba-vault]# oc -n ilba-vault logs vault-0
[root@bastion 05-ilba-vault]# oc -n ilba-vault exec vault-0 -- vault status
Key                Value
---                -----
...
Initialized        false
Sealed             true
...
```

```
[root@bastion 05-ilba-vault]# oc -n ilba-vault exec -it vault-0 -- \
  vault operator init \
    -key-shares=5 \
    -key-threshold=3
 
Unseal Key 1: mMQuIMHZgJb5CY8ZmjhDXyANelqi3dVVICgmbryabQtq
Unseal Key 2: AhSCQODz6cZKY543ych+8D+6/IAI80RDxviSiTIfCDWQ
Unseal Key 3: Rqw8ffqWLpHSnzZyGWXmTHVXAfOD9tdqYiNn1IPC7SaZ
Unseal Key 4: W5jBrcIX2QUKIkKE8WAgkVSWCxNuyyxjhntLfUCDy7sD
Unseal Key 5: xPSxoc3i7f+ZlUziARbj5kHk/m4cgY+EAR6f4ERFX76h

Initial Root Token: hvs.EldiKLOEHCZHvxgdpls2Avc2
```

# Script

```
/etc/vault-unseal/
├── vault.conf
└── unseal.keys

/usr/local/sbin/
└── vault-unseal.sh

/etc/cron.d/
└── vault-unseal
```

```
[root@bastion 05-ilba-vault]# cat /etc/vault-unseal/vault.conf
[root@bastion 05-ilba-vault]# cat /etc/vault-unseal/unseal.keys
```

```
[root@bastion 05-ilba-vault]# vim /usr/local/sbin/vault-unseal.sh
```

```
[root@bastion 05-ilba-vault]# cat /etc/cron.d/vault-unseal
```