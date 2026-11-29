
oc new-project ilba-goalert \
  --description="GoAlert is an open-source on-call scheduling, automated escalations, and notifications platform" \
  --display-name="GoAlert"

[root@bastion 54-ilba-goalert]# oc adm policy add-scc-to-group anyuid system:serviceaccounts:ilba-goalert

[root@bastion 54-ilba-goalert]# vim goalert-stack.yaml
apiVersion: v1
kind: Secret
metadata:
  name: goalert-secrets
  namespace: ilba-goalert
type: Opaque
stringData:
  POSTGRES_USER: "goalert"
  POSTGRES_PASSWORD: "CambiaEstaPasswordSegura123"
  POSTGRES_DB: "goalert"
  GOALERT_DB_URL: "postgres://goalert:CambiaEstaPasswordSegura123@goalert-postgres:5432/goalert?sslmode=disable"
---
apiVersion: v1
kind: Service
metadata:
  name: goalert-postgres
  namespace: ilba-goalert
  labels:
    app: goalert-postgres
spec:
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
  clusterIP: None
  selector:
    app: goalert-postgres
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: goalert-postgres
  namespace: ilba-goalert
spec:
  serviceName: goalert-postgres
  replicas: 1
  selector:
    matchLabels:
      app: goalert-postgres
  template:
    metadata:
      labels:
        app: goalert-postgres
    spec:
      containers:
        - name: postgres
          image: docker.io/library/postgres:17
          ports:
            - containerPort: 5432
              name: postgres
          env:
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          envFrom:
            - secretRef:
                name: goalert-secrets
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
          volumeMounts:
            - name: pgdata
              mountPath: /var/lib/postgresql/data
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "goalert", "-d", "goalert"]
            initialDelaySeconds: 10
            periodSeconds: 10
  volumeClaimTemplates:
    - metadata:
        name: pgdata
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: rook-ceph-block
        resources:
          requests:
            storage: 5Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: goalert
  namespace: ilba-goalert
  labels:
    app: goalert
spec:
  replicas: 1
  selector:
    matchLabels:
      app: goalert
  template:
    metadata:
      labels:
        app: goalert
    spec:
      securityContext:
        runAsNonRoot: true
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: goalert
          image: docker.io/goalert/goalert:latest
          ports:
            - containerPort: 8081
              name: http
          env:
            - name: GOALERT_LISTEN
              value: ":8081"
            - name: GOALERT_PUBLIC_URL
              value: "https://goalert.172.26.0.12.nip.io"
            - name: GOALERT_DB_URL
              valueFrom:
                secretKeyRef:
                  name: goalert-secrets
                  key: GOALERT_DB_URL
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
          readinessProbe:
            httpGet:
              path: /health
              port: 8081
            initialDelaySeconds: 10
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /health
              port: 8081
            initialDelaySeconds: 20
            periodSeconds: 20
---
apiVersion: v1
kind: Service
metadata:
  name: goalert
  namespace: ilba-goalert
  labels:
    app: goalert
spec:
  ports:
    - name: http
      port: 8081
      targetPort: 8081
  selector:
    app: goalert
---
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: goalert
  namespace: ilba-goalert
spec:
  host: goalert.172.26.0.12.nip.io
  to:
    kind: Service
    name: goalert
  port:
    targetPort: http
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect

[root@bastion 54-ilba-goalert]# oc apply -f goalert-stack.yaml

[root@bastion 54-ilba-goalert]# oc -n ilba-goalert get pvc
NAME                        STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS      VOLUMEATTRIBUTESCLASS   AGE
pgdata-goalert-postgres-0   Bound    pvc-adb95b04-ef41-46fe-bd80-bf37d9ea4efe   5Gi        RWO            rook-ceph-block   <unset>                 17s

[root@bastion 54-ilba-goalert]# oc -n ilba-goalert get pods
NAME                       READY   STATUS    RESTARTS   AGE
goalert-7b58df4486-ldwv6   1/1     Running   0          31s
goalert-postgres-0         1/1     Running   0          3m48s


oc exec -it deployment/goalert -n ilba-goalert -- \
  goalert add-user --admin --user admin --pass 'TuPasswordAdmin123'