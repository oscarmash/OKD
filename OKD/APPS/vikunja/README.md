```
[root@bastion 55-vikunja]# cat 00-namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ilba-vikunja
  labels:
    app.kubernetes.io/name: vikunja
  annotations:
    openshift.io/display-name: "ILBA - Vikunja"
    openshift.io/description: "Task and Project Management"
```

```
[root@bastion 55-vikunja]# cat 01-vikunja-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: vikunja-secret
  namespace: ilba-vikunja
  labels:
    app.kubernetes.io/name: vikunja
type: Opaque
stringData:
  VIKUNJA_SERVICE_SECRET: "4450d5f2836b5fcd9a672f904adc109d0e1473f74ec59831160f16f1d9aac127"
```

```
[root@bastion 55-vikunja]# cat 02-vikunja-values.yaml
vikunja:
  image:
    repository: vikunja/vikunja
    tag: "2.8.0"
    pullPolicy: IfNotPresent
  controller:
    replicas: 1
    strategy: Recreate
  nodeSelector:
    node-role.kubernetes.io/worker: ""
  podSecurityContext:
    runAsNonRoot: true
    fsGroup: 1000800000
    seccompProfile:
      type: RuntimeDefault
  securityContext:
    allowPrivilegeEscalation: false
    capabilities:
      drop:
        - ALL
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 512Mi
  persistence:
    data:
      enabled: true
      accessMode: ReadWriteOnce
      size: 2Gi
      storageClass: rook-ceph-block
      mountPath: /app/vikunja/files
    database:
      enabled: true
      accessMode: ReadWriteOnce
      size: 2Gi
      storageClass: rook-ceph-block
      mountPath: /db
  ingress:
    main:
      enabled: false
  configMaps:
    config:
      enabled: true
      data:
        config.yml: |
          service:
            publicurl: "https://vikunja.172.26.0.12.nip.io/"
  env:
    VIKUNJA_DATABASE_TYPE: "sqlite"
    VIKUNJA_DATABASE_PATH: "/db/vikunja.db"
    VIKUNJA_SERVICE_SECRET:
      valueFrom:
        secretKeyRef:
          name: vikunja-secret
          key: VIKUNJA_SERVICE_SECRET
    VIKUNJA_SERVICE_ENABLEREGISTRATION: "false"
    TZ: "Europe/Madrid"
```

```
helm install vikunja \
  oci://ghcr.io/go-vikunja/helm-chart/vikunja \
  --version 2.6.0 \
  --namespace ilba-vikunja \
  -f 02-vikunja-values.yaml
```

```
[root@bastion 55-vikunja]# oc -n ilba-vikunja get pods -o wide
NAME                       READY   STATUS    RESTARTS   AGE   IP           NODE                NOMINATED NODE   READINESS GATES
vikunja-5b8f97fb4f-bs67z   1/1     Running   0          31s   10.130.4.9   worker03.ilba.cat   <none>           <none>
```

```
[root@bastion 55-vikunja]# cat 03-vikunja-route.yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: vikunja
  namespace: ilba-vikunja
  labels:
    app.kubernetes.io/name: vikunja
spec:
  host: vikunja.172.26.0.12.nip.io
  to:
    kind: Service
    name: vikunja
    weight: 100
  port:
    targetPort: 3456
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
  wildcardPolicy: None
```

```
oc -n ilba-vikunja exec -it deployment/vikunja -- \
  /app/vikunja/vikunja user create \
  --username oscar \
  --email oscarmash@gmail.com
```

```
oc -n ilba-vikunja exec deployment/vikunja -- \
  /app/vikunja/vikunja testmail oscarmash@gmail.com
```

Procedimiento:

* Crear la tarea
  * ASSIGN TO USER  -> usuario que lo ha de hacer
  * SET DUE DATE  -> fecha en la que se ha de hacer
  * SET REPEATING INTERVAL -> intervalo de repeticiones
  * SET REMINDERS -> como nos avisará
* Una vez hecha la tarea
  * MARK TASK DONE!