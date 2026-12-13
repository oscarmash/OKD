## Índice

- [¿Qué es Tekton?](#qué-es-tekton)
- [Instalación de Tekton](#instalación-de-tekton)
  - [Permisos](#permisos)
  - [Config custom](#config-custom)
  - [Publicar Tekton Dashboard](#publicar-tekton-dashboard)
  - [Custom Resources (CR) de Tekton](#custom-resources-cr-de-tekton)
- [Relay SMTP](#relay-smtp)
  - [Preparación del entorno](#preparación-del-entorno)
  - [Creación de los trabajos](#creación-de-los-trabajos)
  - [Construir y publicar nuestra imagen (Buildah)](#construir-y-publicar-nuestra-imagen-buildah)
  - [Verificaciones](#verificaciones)
  - [Desplegar Postfix](#desplegar-postfix)
  - [Test de envio de correo](#test-de-envio-de-correo)
  - [Actulizar contenedor](#actulizar-contenedor)
- [Compilación directa con código embebido (Inline Task)](#compilación-directa-con-código-embebido-inline-task)
  - [Creación del proyecto](#creación-del-proyecto)
  - [Creación de la Task](#creación-de-la-task)
  - [Lanzar el TaskRun](#lanzar-el-taskrun)
  - [Desplegar la aplicación](#desplegar-la-aplicación)
  - [Cambio de versión de la APP](#cambio-de-versión-de-la-app)
- [Pipeline CI completo con GitHub y PVC Workspace](#pipeline-ci-completo-con-github-y-pvc-workspace)
  - [Repositorio GitHub](#repositorio-github)
  - [Creamos el proyecto y configurar permisos](#creamos-el-proyecto-y-configurar-permisos)
  - [Creamos la Task git-clone y la pipeline](#creamos-la-task-git-clone-y-la-pipeline)

# ¿Qué es Tekton?

Una frase que define a Tekton sería: un **orquestador de tareas de CI/CD nativo de Kubernetes**

Puede realizar las siguientes funciones:
* Clonar un repositorio Git.
* Pasar tests unitarios o revisiones de seguridad.
* Llamar a una herramienta como Buildah para compilar la imagen a partir de un Dockerfile y subirla al registry.
* Si se lo indicas como último paso, aplicar los manifiestos con oc apply o kubectl para desplegar en el clúster.

# Instalación de Tekton

El catálogo actual (community-operators): Solo indexa los operadores de la comunidad. En ciertas versiones de OKD, la comunidad de Tekton no mantiene publicado un paquete OLM en community-operators. Vamos que que no existe ningún operador de Tekton dentro del catálogo community-operators de OKD :shit:

```
TEKTON_VERSION=v0.82.1

curl --fail --location --show-error \
  "https://infra.tekton.dev/tekton-releases/operator/previous/${TEKTON_VERSION}/release.yaml" \
  -o "tekton-operator-${TEKTON_VERSION}-kubernetes.yaml"
```

```
[root@bastion 01-installation]# oc apply -f tekton-operator-v0.82.1-kubernetes.yaml
```

```
[root@bastion 01-installation]# oc get pods -n tekton-operator -o wide
NAME                                      READY   STATUS    RESTARTS   AGE   IP            NODE                NOMINATED NODE   READINESS GATES
tekton-operator-75b7676647-46t44          2/2     Running   0          33s   10.130.4.16   worker03.ilba.cat   <none>           <none>
tekton-operator-webhook-dcd9f78f6-rvjfx   1/1     Running   0          32s   10.130.4.17   worker03.ilba.cat   <none>           <none>
```

## Permisos

```
[root@bastion 01-installation]# cat tekton-pipelines-scc.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ilba-tekton-pipelines-nonroot-v2
  namespace: tekton-pipelines

roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:openshift:scc:nonroot-v2

subjects:
  - kind: ServiceAccount
    name: tekton-events-controller
    namespace: tekton-pipelines

  - kind: ServiceAccount
    name: tekton-operators-proxy-webhook
    namespace: tekton-pipelines

  - kind: ServiceAccount
    name: tekton-pipelines-controller
    namespace: tekton-pipelines

  - kind: ServiceAccount
    name: tekton-pipelines-resolvers
    namespace: tekton-pipelines

  - kind: ServiceAccount
    name: tekton-pipelines-webhook
    namespace: tekton-pipelines

[root@bastion 01-installation]# oc apply -f tekton-pipelines-scc.yaml
```

```
[root@bastion 01-installation]# cat configure-scc.sh
#!/bin/bash

set -e

NAMESPACE="tekton-pipelines"

# ==========================================================
# TEKTON PIPELINES
# ==========================================================

oc adm policy add-scc-to-user nonroot-v2 \
  -z tekton-pipelines-controller \
  -z tekton-pipelines-webhook \
  -z tekton-events-controller \
  -z tekton-operators-proxy-webhook \
  -z tekton-pipelines-resolvers \
  -n "${NAMESPACE}"

# ==========================================================
# TEKTON TRIGGERS
# ==========================================================

oc adm policy add-scc-to-user nonroot-v2 \
  -z tekton-triggers-controller \
  -z tekton-triggers-webhook \
  -z tekton-triggers-core-interceptors \
  -n "${NAMESPACE}"

# ==========================================================
# TEKTON CHAINS
# ==========================================================

oc adm policy add-scc-to-user nonroot-v2 \
  -z tekton-chains-controller \
  -n "${NAMESPACE}"

# ==========================================================
# TEKTON DASHBOARD
# ==========================================================

oc adm policy add-scc-to-user nonroot-v2 \
  -z tekton-dashboard \
  -n "${NAMESPACE}"
```

## Config custom

Realizamos la configuración blobal de Tekton de limpieza de registros (pruner global). Afecta a todo el cluster:

* *result.disabled.true* Desactiva el componente opcional Tekton Results, el cual se utiliza para almacenar registros y resultados históricos en una base de datos externa. Con esto, no necesitaremos una BBDD de postgreSQL
* *pruner* Evita que la base de datos de Kubernetes (etcd) se sature con miles de pods y objetos históricos acumulados tras cada compilación.
  * *resources: [pipelinerun, taskrun]* Especifica qué objetos de Tekton debe limpiar automáticamente.
  * *keep: 3* Mantiene únicamente las últimas 3 ejecuciones por Pipeline/Task en cada namespace, borrando automáticamente todas las anteriores.
  * *schedule: "0 8 * * *"* Programa un cronjob interno que ejecuta esta tarea de purga todos los días a las 08:00 AM UTC.
* *targetNamespace: openshift-pipelines:* este campo no limita las reglas a ese namespace. Únicamente le indica al operador dónde están desplegados los pods del motor y los controladores del plano de control de Tekton.

Si en algún namespace crítico se necesita conservar el historial completo sin que el pruner global lo elimine, se puede excluir etiquetando o anotando ese namespace de la siguiwente manera. O bien se puede colocar esa misma anotación directamente en un PipelineRun específico que se quiera conservar indefinidamente.

```
[root@bastion 01-installation]# cat tekton_config.yaml
apiVersion: operator.tekton.dev/v1alpha1
kind: TektonConfig
metadata:
  name: config
spec:
  profile: all
  targetNamespace: tekton-pipelines
  config:
    nodeSelector:
      node-role.kubernetes.io/infra: ""
  pipeline:
    params: []
  result:
    disabled: true
  dashboard:
    readonly: true
  pruner:
    disabled: false
    resources:
      - pipelinerun
      - taskrun
    keep: 3
    schedule: "0 8 * * *"
  tektonpruner:
    disabled: true

[root@bastion 01-installation]# oc apply -f tekton_config.yaml
```

```
[root@bastion 01-installation]# oc rollout restart deployment/tekton-operator -n tekton-operator
```

```
[root@bastion 01-installation]# oc get pods -n tekton-pipelines -o wide
NAME                                                 READY   STATUS    RESTARTS   AGE   IP            NODE               NOMINATED NODE   READINESS GATES
tekton-events-controller-84fdc9495f-bdt8x            1/1     Running   0          63s   10.131.4.16   infra01.ilba.cat   <none>           <none>
tekton-operator-proxy-webhook-5cb86b9fbd-frc25       1/1     Running   0          63s   10.131.4.19   infra01.ilba.cat   <none>           <none>
tekton-pipelines-controller-6bd4d76764-fk2zw         1/1     Running   0          63s   10.131.4.15   infra01.ilba.cat   <none>           <none>
tekton-pipelines-remote-resolvers-5d6c59d884-4wfgg   1/1     Running   0          63s   10.131.4.17   infra01.ilba.cat   <none>           <none>
tekton-pipelines-webhook-7966445974-bff48            1/1     Running   0          63s   10.131.4.18   infra01.ilba.cat   <none>           <none>
```

## Publicar Tekton Dashboard

```
[root@bastion 01-installation]# vim route.yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: tekton-dashboard
  namespace: tekton-pipelines
spec:
  host: tekton.172.26.0.12.nip.io
  to:
    kind: Service
    name: tekton-dashboard
    weight: 100
  port:
    targetPort: 9097
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect
  wildcardPolicy: None

[root@bastion 01-installation]# oc apply -f route.yaml
```

![tekton-gui-01.png](images/tekton-gui.png)

Pondremos el link en el Dashboard de OKD

```
curl --fail --location --show-error \
  https://raw.githubusercontent.com/cncf/artwork/main/projects/tekton/icon/color/tekton-icon-color.svg \
  -o tekton-icon.svg
```

```
cat > tekton-console-link.yaml <<EOF
apiVersion: console.openshift.io/v1
kind: ConsoleLink
metadata:
  name: tekton-dashboard-link
spec:
  applicationMenu:
    section: CI/CD
    imageURL: "data:image/svg+xml;base64,$(base64 -w 0 tekton-icon.svg)"
  href: https://tekton.172.26.0.12.nip.io
  location: ApplicationMenu
  text: Tekton Dashboard
EOF
```

```
[root@bastion 04-ilba-tekton]# oc apply -f tekton-console-link.yaml
```

## Custom Resources (CR) de Tekton

Existen comandos custom de tekton, para validar que esté todo funcionando correctamente.
Resumen de los comandos principales:
* _oc get tektonconfig_	Estado global de la instalación de Tekton.
* _oc get tektonpipeline_	Motor de ejecución de pipelines y tareas.
* _oc get tektontrigger_	Automatización mediante eventos externos.
* _oc get tektonchain_	Firma, procedencia y trazabilidad de artefactos.
* _oc get tektondashboard_	Interfaz gráfica de administración y consulta.
* _oc get tektonresult_	Almacenamiento del histórico de ejecuciones.
* _oc get tektoninstallerset_	Estado detallado de los conjuntos de recursos instalados por el operador.

```
[root@bastion 01-installation]# oc get tektonconfig
NAME     VERSION   READY   REASON
config   v0.82.1   True

[root@bastion 01-installation]# oc get tektonpipeline
NAME       VERSION   READY   REASON
pipeline   v1.18.0   True

[root@bastion 01-installation]# oc get tektontrigger
NAME      VERSION   READY   REASON
trigger   v0.38.0   True

[root@bastion 01-installation]# oc get tektonchain
NAME    VERSION   READY   REASON
chain   v0.30.0   True

[root@bastion 01-installation]# oc get tektondashboard
NAME        VERSION   READY   REASON
dashboard   v0.74.0   True

[root@bastion 01-installation]# oc get tektoninstallerset
NAME                                                         READY   REASON
chain-config-sjdl5                                           True
chain-custom-chain-network-policies-qw8pd                    True
chain-m8m79                                                  True
chain-secret-lcc89                                           True
dashboard-main-deployment-9k84z                              True
dashboard-main-static-7nm4g                                  True
openshiftpipelinesascode-custom-pac-network-policies-j6q5z   True
openshiftpipelinesascode-main-deployment-5lqjm               True
openshiftpipelinesascode-main-static-bkxd6                   True
openshiftpipelinesascode-post-bwfzk                          True
pipeline-custom-pipeline-network-policies-vnz6r              True
pipeline-main-deployment-282gx                               True
pipeline-main-static-4mhxh                                   True
tektoncd-pruner-jkzp7                                        True
trigger-custom-triggers-network-policies-2t7w9               True
trigger-main-deployment-jtslf                                True
trigger-main-static-p86rh                                    True
validating-mutating-webhook-sbvpl                            True
```

# Relay SMTP

## Preparación del entorno

Creamos el NS

```
[root@bastion 31-ilba-smtp]# cat 01-NS.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ilba-smtp
  annotations:
    openshift.io/display-name: "SMTP Relay - Postfix"
    openshift.io/description: "Centralized Postfix SMTP relay for ILBA infrastructure using Gmail as smarthost"

[root@bastion 31-ilba-smtp]# oc apply -f 01-NS.yaml
```

```
[root@bastion 31-ilba-smtp]# cat 03-ImageStream.yaml
apiVersion: image.openshift.io/v1
kind: ImageStream
metadata:
  name: postfix
  namespace: ilba-smtp
  labels:
    app.kubernetes.io/name: postfix
    app.kubernetes.io/part-of: ilba-smtp

[root@bastion 31-ilba-smtp]# oc apply -f 03-ImageStream.yaml

[root@bastion 31-ilba-smtp]# oc get imagestream -n ilba-smtp
NAME      IMAGE REPOSITORY                                                     TAGS   UPDATED
postfix   image-registry.openshift-image-registry.svc:5000/ilba-smtp/postfix
```

```
[root@bastion 31-ilba-smtp]# vim 04-ServiceAccount.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: tekton-builder
  namespace: ilba-smtp
  labels:
    app.kubernetes.io/part-of: ilba-smtp

[root@bastion 31-ilba-smtp]# oc apply -f 04-ServiceAccount.yaml
```

```
[root@bastion 31-ilba-smtp]# vim 05-RoleBinding.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: tekton-builder-image-builder
  namespace: ilba-smtp
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:image-builder
subjects:
  - kind: ServiceAccount
    name: tekton-builder
    namespace: ilba-smtp

[root@bastion 31-ilba-smtp]# oc apply -f 05-RoleBinding.yaml
```

## Creación de los trabajos

Una Task define qué operaciones queremos ejecutar, no ejecuta nada hasta que creamos una TaskRun ;-)

```
[root@bastion 31-ilba-smtp]# cat Containerfile
FROM docker.io/library/debian:13-slim

LABEL maintainer="ILBA"
LABEL org.opencontainers.image.title="ILBA SMTP Relay"
LABEL org.opencontainers.image.description="Postfix SMTP Relay based on Debian 13"

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        postfix \
        libsasl2-modules \
        ca-certificates \
        swaks \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY entrypoint.sh /usr/local/bin/entrypoint.sh

RUN chmod 0755 /usr/local/bin/entrypoint.sh

RUN postconf -e 'maillog_file = /dev/stdout'

EXPOSE 2525/tcp

STOPSIGNAL SIGTERM

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
```

```
[root@bastion 31-ilba-smtp]# cat entrypoint.sh
#!/bin/sh
set -eu
echo "Starting ILBA Postfix SMTP Relay"
postfix check
exec postfix start-fg
```

```
oc create configmap postfix-build-context \
  --from-file=Containerfile \
  --from-file=entrypoint.sh \
  -n ilba-smtp \
  --dry-run=client -o yaml \
  > build-context.yaml

[root@bastion 31-ilba-smtp]# oc apply -f build-context.yaml
```

```
[root@bastion 31-ilba-smtp]# oc get cm postfix-build-context -n ilba-smtp
NAME                    DATA   AGE
postfix-build-context   2      15s
```

## Construir y publicar nuestra imagen (Buildah)

```
[root@bastion 31-ilba-smtp]# cat 50-buildah-scc.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: tekton-builder-privileged
  namespace: ilba-smtp
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:openshift:scc:privileged
subjects:
  - kind: ServiceAccount
    name: tekton-builder
    namespace: ilba-smtp

[root@bastion 31-ilba-smtp]# oc apply -f 50-buildah-scc.yaml
```

Buildah es una herramienta que sirve para construir imágenes de contenedores sin necesidad de utilizar Docker.

```
[root@bastion 31-ilba-smtp]# cat 51-task-buildah.yaml
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: buildah-build-push
  namespace: ilba-smtp
spec:
  description: "Build and push container images to the OKD registry"
  params:
    - name: IMAGE
      type: string
  workspaces:
    - name: source
  results:
    - name: IMAGE_DIGEST
      description: Digest of the published image
    - name: IMAGE_URL
      description: Published image URL
  volumes:
    - name: build-tmp
      emptyDir: {}
  steps:
    - name: build-and-push
      image: quay.io/buildah/stable:latest
      workingDir: $(workspaces.source.path)
      securityContext:
        privileged: true
        runAsUser: 0
      volumeMounts:
        - name: build-tmp
          mountPath: /var/tmp
      env:
        - name: IMAGE
          value: $(params.IMAGE)
        - name: REGISTRY
          value: image-registry.openshift-image-registry.svc:5000
        - name: STORAGE_DRIVER
          value: vfs
        - name: BUILDAH_ISOLATION
          value: chroot
      script: |
        #!/bin/bash
        set -euo pipefail

        echo "=== Buildah version ==="
        buildah version

        echo "=== Preparing build context ==="

        BUILD_CONTEXT=$(mktemp -d /var/tmp/postfix-build.XXXXXX)
        AUTHFILE=$(mktemp /var/tmp/buildah-auth.XXXXXX)

        trap 'rm -rf "${BUILD_CONTEXT}"; rm -f "${AUTHFILE}"' EXIT

        # Initialize registry authentication file
        printf '{"auths":{}}\n' > "${AUTHFILE}"
        chmod 0600 "${AUTHFILE}"

        cp -L Containerfile entrypoint.sh "${BUILD_CONTEXT}/"

        echo "=== Build context contents ==="
        ls -la "${BUILD_CONTEXT}"

        echo "=== Building image ==="

        buildah bud \
          --storage-driver=vfs \
          --isolation=chroot \
          --format=oci \
          --file="${BUILD_CONTEXT}/Containerfile" \
          --tag="${IMAGE}" \
          "${BUILD_CONTEXT}"

        echo "=== Authenticating against OKD registry ==="

        cat /var/run/secrets/kubernetes.io/serviceaccount/token | \
          buildah login \
            --authfile="${AUTHFILE}" \
            --tls-verify=false \
            --username=tekton-builder \
            --password-stdin \
            "${REGISTRY}"

        echo "=== Pushing image ==="

        buildah push \
          --storage-driver=vfs \
          --authfile="${AUTHFILE}" \
          --tls-verify=false \
          --digestfile="$(results.IMAGE_DIGEST.path)" \
          "${IMAGE}" \
          "docker://${IMAGE}"

        printf '%s' "${IMAGE}" > "$(results.IMAGE_URL.path)"

        echo "=== Image successfully published ==="
        echo "${IMAGE}"

[root@bastion 31-ilba-smtp]# oc apply -f 51-task-buildah.yaml
```

```
[root@bastion 31-ilba-smtp]# vim 52-pipeline.yaml
apiVersion: tekton.dev/v1
kind: Pipeline
metadata:
  name: build-postfix
  namespace: ilba-smtp
spec:
  params:
    - name: IMAGE
      type: string
  workspaces:
    - name: source
  tasks:
    - name: build-and-push
      taskRef:
        name: buildah-build-push
      params:
        - name: IMAGE
          value: $(params.IMAGE)
      workspaces:
        - name: source
          workspace: source

[root@bastion 31-ilba-smtp]# oc apply -f 52-pipeline.yaml
```

```
[root@bastion 31-ilba-smtp]# vim 53-pipelinerun.yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  generateName: build-postfix-
  namespace: ilba-smtp
spec:
  pipelineRef:
    name: build-postfix
  taskRunTemplate:
    serviceAccountName: tekton-builder
    podTemplate:
      nodeSelector:
        node-role.kubernetes.io/worker: ""
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: node-role.kubernetes.io/infra
                    operator: DoesNotExist
                  - key: node-role.kubernetes.io/storage
                    operator: DoesNotExist
                  - key: node-role.kubernetes.io/master
                    operator: DoesNotExist
  params:
    - name: IMAGE
      value: image-registry.openshift-image-registry.svc:5000/ilba-smtp/postfix:1.0.0
  workspaces:
    - name: source
      configMap:
        name: postfix-build-context
  timeouts:
    pipeline: 30m

[root@bastion 31-ilba-smtp]# oc create -f 53-pipelinerun.yaml
```

## Verificaciones

```
[root@bastion 31-ilba-smtp]# oc -n ilba-smtp  get pipelinerun
NAME                  SUCCEEDED   REASON   STARTTIME   COMPLETIONTIME
build-postfix-wn4dk   False       Failed   52s         15s

[root@bastion 31-ilba-smtp]# oc -n ilba-smtp  get taskrun
NAME                                 SUCCEEDED   REASON       STARTTIME   COMPLETIONTIME
build-postfix-wn4dk-build-and-push   False       StepFailed   55s         18s

[root@bastion 31-ilba-smtp]# oc -n ilba-smtp get pods -o wide
NAME                                     READY   STATUS   RESTARTS   AGE   IP            NODE                NOMINATED NODE   READINESS GATES
build-postfix-wn4dk-build-and-push-pod   0/1     Error    0          86s   10.130.4.22   worker03.ilba.cat   <none>           <none>

[root@bastion 31-ilba-smtp]# oc -n ilba-smtp get imagestream
NAME      IMAGE REPOSITORY                                                     TAGS    UPDATED
postfix   image-registry.openshift-image-registry.svc:5000/ilba-smtp/postfix   1.0.0   4 minutes ago
```

## Desplegar Postfix

```
[root@bastion 31-ilba-smtp]# vim 60-postfix-serviceaccount-scc.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: postfix
  namespace: ilba-smtp
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: postfix-anyuid
  namespace: ilba-smtp
subjects:
  - kind: ServiceAccount
    name: postfix
    namespace: ilba-smtp
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:openshift:scc:anyuid

[root@bastion 31-ilba-smtp]# oc apply -f 60-postfix-serviceaccount-scc.yaml
```

```
[root@bastion 31-ilba-smtp]# vim 61-postfix-configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: postfix-config
  namespace: ilba-smtp
data:
  main.cf: |
    # ==================================================
    # ILBA - SMTP Relay
    # ==================================================

    # Identity
    myhostname = smtp.ilba.cat
    mydomain = ilba.cat
    myorigin = $mydomain

    # Network
    inet_interfaces = all
    inet_protocols = ipv4
    mydestination =
    mynetworks = 0.0.0.0/0

    # Relay restrictions
    smtpd_relay_restrictions = permit_mynetworks, reject

    # Gmail smarthost
    relayhost = [smtp.gmail.com]:587

    # SMTP authentication
    smtp_sasl_auth_enable = yes
    smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
    smtp_sasl_security_options = noanonymous

    # TLS
    smtp_tls_security_level = secure
    smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
    smtp_tls_loglevel = 1

    # Queue
    queue_directory = /var/spool/postfix
    maximal_queue_lifetime = 1d
    bounce_queue_lifetime = 1d

    # Logging
    maillog_file = /dev/stdout

    # Miscellaneous
    biff = no
    append_dot_mydomain = no
    recipient_delimiter = +
    message_size_limit = 26214400

[root@bastion 31-ilba-smtp]# oc apply -f 61-postfix-configmap.yaml
```

Crearemos el Secret directamente desde el bastion, evitando almacenar la contraseña en nuestros manifiestos locales.

```
read -rp "Usuario Gmail: " SMTP_USER
read -rsp "Password de aplicación: " SMTP_PASSWORD
echo

printf '[smtp.gmail.com]:587 %s:%s\n' \
  "${SMTP_USER}" "${SMTP_PASSWORD}" | \
  oc -n ilba-smtp create secret generic postfix-sasl \
    --from-file=sasl_passwd=/dev/stdin \
    --dry-run=client -o yaml | oc apply -f -

unset SMTP_USER SMTP_PASSWORD
```

```
[root@bastion 31-ilba-smtp]# vim 62-postfix-pvc-deployment-svc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postfix-queue
  namespace: ilba-smtp
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: rook-ceph-block
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postfix
  namespace: ilba-smtp
  labels:
    app: postfix
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: postfix
  template:
    metadata:
      labels:
        app: postfix
    spec:
      serviceAccountName: postfix
      automountServiceAccountToken: false
      nodeSelector:
        node-role.kubernetes.io/worker: ""
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: node-role.kubernetes.io/infra
                    operator: DoesNotExist
                  - key: node-role.kubernetes.io/storage
                    operator: DoesNotExist
                  - key: node-role.kubernetes.io/master
                    operator: DoesNotExist
      terminationGracePeriodSeconds: 30
      containers:
        - name: postfix
          image: image-registry.openshift-image-registry.svc:5000/ilba-smtp/postfix:1.0.0
          imagePullPolicy: IfNotPresent
          securityContext:
            runAsUser: 0
            privileged: false
          command:
            - /bin/sh
            - -ec
          args:
            - |
              echo "=== Preparing Postfix configuration ==="

              cp /config/main.cf /etc/postfix/main.cf

              echo "=== Preparing SMTP credentials ==="

              umask 077
              cp /secrets/sasl_passwd /etc/postfix/sasl_passwd
              postmap /etc/postfix/sasl_passwd

              chmod 0600 /etc/postfix/sasl_passwd
              chmod 0600 /etc/postfix/sasl_passwd.db

              echo "=== Configuring SMTP listener ==="

              postconf -M# smtp/inet
              postconf -M \
                '2525/inet=2525 inet n - n - - smtpd'

              echo "=== Disabling Postfix chroot ==="

              postconf -F '*/*/chroot=n'

              echo "=== Initializing mail queue ==="

              postfix check

              echo "=== Starting Postfix ==="

              exec /usr/local/bin/entrypoint.sh

          ports:
            - name: smtp
              containerPort: 2525
              protocol: TCP
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
          startupProbe:
            tcpSocket:
              port: smtp
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:
            tcpSocket:
              port: smtp
            periodSeconds: 10
          livenessProbe:
            tcpSocket:
              port: smtp
            periodSeconds: 30
            failureThreshold: 3
          volumeMounts:
            - name: config
              mountPath: /config
              readOnly: true
            - name: credentials
              mountPath: /secrets
              readOnly: true
            - name: queue
              mountPath: /var/spool/postfix
      volumes:
        - name: config
          configMap:
            name: postfix-config
        - name: credentials
          secret:
            secretName: postfix-sasl
            defaultMode: 0400
        - name: queue
          persistentVolumeClaim:
            claimName: postfix-queue
---
apiVersion: v1
kind: Service
metadata:
  name: postfix
  namespace: ilba-smtp
  labels:
    app: postfix
spec:
  type: ClusterIP
  selector:
    app: postfix
  ports:
    - name: smtp
      port: 25
      targetPort: 2525
      protocol: TCP

[root@bastion 31-ilba-smtp]# oc apply -f 62-postfix-pvc-deployment-svc.yaml
```

## Test de envio de correo

```
oc -n ilba-smtp run smtp-test \
  --image=image-registry.openshift-image-registry.svc:5000/ilba-smtp/postfix:1.0.0 \
  --restart=Never \
  --rm -it \
  --command -- \
  swaks \
    --server postfix.ilba-smtp.svc.cluster.local \
    --port 25 \
    --from oscarmash@gmail.com \
    --to oscarmash@gmail.com \
    --header "Subject: ILBA - Prueba SMTP desde OKD" \
    --body "Primer correo enviado desde el cluster de OKD."
```

![gmail.png](images/gmail.png)

## Actulizar contenedor

```
[root@bastion ~]# cd manifests/31-ilba-smtp/
[root@bastion 31-ilba-smtp]# vim 53-pipelinerun.yaml
      value: image-registry.openshift-image-registry.svc:5000/ilba-smtp/postfix:1.0.1
```

Construiremos la imagen y la subiremos al nuestro registry:

```
[root@bastion 31-ilba-smtp]# oc create -f 53-pipelinerun.yaml
```

https://tekton.172.26.0.12.nip.io/#/pipelineruns


![Relay-SMTP-pipeline.png](images/Relay-SMTP-pipeline.png)

```
[root@bastion 31-ilba-smtp]# oc -n ilba-smtp get pipelinerun
NAME                  SUCCEEDED   REASON      STARTTIME   COMPLETIONTIME
build-postfix-65c78   True        Succeeded   114s        30s
```

Ahora lo desplegamos en nuestro cluster

```
[root@bastion 31-ilba-smtp]# vim 62-postfix-pvc-deployment-svc.yaml
          image: image-registry.openshift-image-registry.svc:5000/ilba-smtp/postfix:1.0.1

[root@bastion 31-ilba-smtp]# oc apply -f 62-postfix-pvc-deployment-svc.yaml

[root@bastion 31-ilba-smtp]# oc -n ilba-smtp describe pod | grep "Image:"
```

Test de envio

```
oc -n ilba-smtp run smtp-test \
  --image=image-registry.openshift-image-registry.svc:5000/ilba-smtp/postfix:1.0.1 \
  --restart=Never \
  --rm -it \
  --command -- \
  swaks \
    --server postfix.ilba-smtp.svc.cluster.local \
    --port 25 \
    --from oscarmash@gmail.com \
    --to oscarmash@gmail.com \
    --header "Subject: ILBA - SMTP Relay - Validacion v1.0.1" \
    --body "Prueba de funcionamiento del relay SMTP de ILBA tras la actualizacion de los paquetes y parches de seguridad de Debian 13 y la reconstruccion de la imagen mediante Tekton y Buildah."
```

![Relay-SMTP-test.png](images/Relay-SMTP-test.png)

# Compilación directa con código embebido (Inline Task)

Antes de emepzar este paso, hemos de tener el registry de OKD (en nuestro caso) o cualquier otro registry, para poder subir las imágenes

## Creación del proyecto

Creamos el proyecto y cambiamos de contexto:

```
[root@bastion ~]# oc new-project test-build --description="Prueba CI/CD PHP con Tekton"
[root@bastion ~]# oc project test-build
```

Crear la ServiceAccount para Tekton

```
[root@bastion ~]# oc create sa pipeline -n test-build
```

Asignamos SCC privileged para Buildah y permisos de edición en el namespace.

Recordar que: Buildah es una herramienta de línea de comandos para construir, modificar y manipular imágenes de contenedores, sin necesidad de ejecutar un demonio. Fué creado inicialmente por RedHat, pero ahora es un proyecto de código abierto que lo mantiene la comunidad.

```
[root@bastion ~]# oc adm policy add-scc-to-user privileged -z pipeline -n test-build
[root@bastion ~]# oc adm policy add-role-to-user edit -z pipeline -n test-build
```

## Creación de la Task

En el recurso *kind: Task*, se define cómo se hace el trabajo (los pasos lógicos, la imagen de Buildah, los scripts bash, las variables esperadas). Vamos esta es la plantilla.

La *Task* se define una sola vez en el clúster y no se toca más, a menos que cambies la lógica del script o la imagen de Buildah.

```
[root@bastion ~]# vim manifest/tekton-task.yaml
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: build-php-app
  namespace: test-build
spec:
  params:
    - name: IMAGE_TAG
      type: string
      description: "Etiqueta / versión de la aplicación"
      default: "v0.0.2"
    - name: IMAGE_NAME
      type: string
      description: "Nombre del ImageStream en OKD"
      default: "app-php"
  steps:
    - name: generate-and-build
      image: quay.io/buildah/stable:latest
      securityContext:
        privileged: true
      script: |
        #!/usr/bin/env bash
        set -e

        TAG="$(params.IMAGE_TAG)"
        NAME="$(params.IMAGE_NAME)"
        REGISTRY="image-registry.openshift-image-registry.svc:5000/test-build/${NAME}:${TAG}"

        echo "=== Iniciando compilacion de ${NAME} con tag: ${TAG} ==="

        # 1. Crear el codigo fuente PHP
        cat << PHP > index.php
        <!DOCTYPE html>
        <html>
        <head>
          <title>Prueba OKD Tekton + CI/CD</title>
          <style>
            body { font-family: sans-serif; background: #0f172a; color: #f8fafc; text-align: center; padding: 50px; }
            .card { background: #1e293b; padding: 30px; border-radius: 12px; display: inline-block; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.5); }
            h1 { color: #38bdf8; }
            .badge { background: #10b981; color: white; padding: 6px 12px; border-radius: 6px; font-weight: bold; }
          </style>
        </head>
        <body>
          <div class="card">
            <h1>Aplicacion PHP compilada con Tekton</h1>
            <p><span class="badge">ESTADO: MOTOR CI/CD OPERATIVO</span></p>
            <p><strong>Host / Pod:</strong> <?php echo gethostname(); ?></p>
            <p><strong>Fecha/Hora servidor:</strong> <?php echo date('Y-m-d H:i:s'); ?></p>
            <p><strong>Version PHP:</strong> <?php echo phpversion(); ?></p>
            <p><strong>Version APP:</strong> ${TAG}</p>
          </div>
        </body>
        </html>
        PHP

        # 2. Crear el Containerfile apuntando al DocumentRoot oficial de UBI PHP
        cat << 'DOCKERFILE' > Containerfile
        FROM registry.access.redhat.com/ubi9/php-81:latest
        COPY index.php /opt/app-root/src/index.php
        COPY index.php /var/www/html/index.php
        EXPOSE 8080
        CMD ["container-entrypoint", "/usr/libexec/s2i/run"]
        DOCKERFILE

        # 3. Compilar la imagen con Buildah
        buildah bud --tls-verify=false -t "${REGISTRY}" .

        # 4. Subir la imagen al registro interno de OKD
        buildah push --tls-verify=false "${REGISTRY}"

[root@bastion ~]# oc apply -f manifest/tekton-task.yaml
```

## Lanzar el TaskRun

La Task permanece inmutable. En cada prueba solo envías el TaskRun indicando el valor deseado de la versión:

```
[root@bastion ~]# vim manifest/tekton-taskrun.yaml
apiVersion: tekton.dev/v1
kind: TaskRun
metadata:
  generateName: run-build-php-
  namespace: test-build
spec:
  serviceAccountName: pipeline
  taskRef:
    name: build-php-app
  params:
    - name: IMAGE_TAG
      value: "v0.0.2"

[root@bastion ~]# oc create -f manifest/tekton-taskrun.yaml
```

Ver los logs en tiempo real:

```
[root@bastion ~]# oc logs -n test-build -l tekton.dev/task=build-php-app -c step-generate-and-build -f
=== Iniciando compilación de app-php con tag: v0.0.1 ===
STEP 1/4: FROM registry.access.redhat.com/ubi9/php-81:latest
Trying to pull registry.access.redhat.com/ubi9/php-81:latest...
Getting image source signatures
Checking if image destination supports signatures
Copying blob sha256:187eb7a70924ad9fc4cb9f1556a54768201a4ee4e6134b8b803e8b76dd10cce0
Copying blob sha256:24431058b73728c387089e7665e6f7171089f9bc580b84b9be8d28f8923b96b6
Copying blob sha256:1a928d1cbb14019c7e27793642f2f9ab16450931ecf4d5155a4a739d1c70f06a
....
```

Verificaremos que se ha subido la imagen al registry:

```
[root@bastion ~]# oc get is -n test-build
NAME      IMAGE REPOSITORY                                 TAGS     UPDATED
app-php   registry.172.26.0.12.nip.io/test-build/app-php   v0.0.1   14 seconds ago
```

## Desplegar la aplicación

```
[root@bastion ~]# cat manifest/tekton-app-php-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-php
  namespace: test-build
  labels:
    app: app-php
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app-php
  template:
    metadata:
      labels:
        app: app-php
    spec:
      containers:
        - name: php-web
          image: image-registry.openshift-image-registry.svc:5000/test-build/app-php:v0.0.1
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8080
              name: http
---
apiVersion: v1
kind: Service
metadata:
  name: app-php
  namespace: test-build
  labels:
    app: app-php
spec:
  ports:
    - name: http
      port: 8080
      targetPort: 8080
  selector:
    app: app-php
---
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: app-php
  namespace: test-build
spec:
  host: app-php.172.26.0.12.nip.io
  to:
    kind: Service
    name: app-php
  port:
    targetPort: http
  tls:
    termination: edge
    insecureEdgeTerminationPolicy: Redirect

[root@bastion ~]# oc apply -f manifest/tekton-app-php-deployment.yaml
```

```
[root@bastion ~]# oc -n test-build get deploy
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
app-php   1/1     1            1           102s

[root@bastion ~]# oc -n test-build get route
NAME      HOST/PORT                    PATH   SERVICES   PORT   TERMINATION     WILDCARD
app-php   app-php.172.26.0.12.nip.io          app-php    http   edge/Redirect   None
```

![Tekton v0.0.2](images/tekton-v002.png)

## Cambio de versión de la APP

Vamos a pasar de la versión v0.0.2 a la v0.0.68. Como podrás observar sólo se modifica el fichero *Task*

```
[root@bastion ~]# sed -i 's/value: .*/value: "v0.0.68"/' manifest/tekton-taskrun.yaml
[root@bastion ~]# oc create -f manifest/tekton-taskrun.yaml
[root@bastion ~]# oc set image deployment/app-php php-web=image-registry.openshift-image-registry.svc:5000/test-build/app-php:v0.0.68 -n test-build
```

![Tekton v0.0.68](images/tekton-v0068.png)


# Pipeline CI completo con GitHub y PVC Workspace

Concepto del flujo de trabajo

```
[ Repositorio GitHub ]
            │
            ▼ (git clone)
   [ Task 1: git-clone ]  ──(Escribe archivos)──► [ PVC / Storage ] 
                                                      │ (thin-csi)
   [ Task 2: buildah   ]  ◄──(Lee archivos)───────┘
            │
            ▼ (buildah bud & push)
[ Registro interno de OKD ]
```

## Repositorio GitHub

En nuestro repositorio git (github.com:oscarmash/testing.git), publicamos el código de la aplicación:

```
$ tree
.
├── README.md
└── tekton
    └── codigo
        ├── Containerfile
        └── index.php
```

Ficheros:
* [Containerfile](files/Containerfile)
* [index.php](files/index.php)

## Creamos el proyecto y configurar permisos

```
[root@bastion ~]# oc new-project test-build-github --description="CI/CD Tekton desde GitHub" --display-name="Test Build GitHub"
[root@bastion ~]# oc create sa pipeline -n test-build-github
```

Permisos para que Buildah ejecute en modo privilegiado

```
[root@bastion ~]# oc adm policy add-scc-to-user privileged -z pipeline -n test-build-github
```

Permisos para compilar y subir imágenes al registro interno en este namespace

```
[root@bastion ~]# oc adm policy add-role-to-user system:image-builder -z pipeline -n test-build-github
[root@bastion ~]# oc adm policy add-role-to-user registry-editor -z pipeline -n test-build-github
[root@bastion ~]# oc adm policy add-role-to-user edit -z pipeline -n test-build-github
```

Crearemos un token, para poder subir la imagen al registry:

```
TOKEN=$(oc create token pipeline --duration=8760h -n test-build-github)

oc create secret generic pipeline-token-manual \
  --from-literal=token="${TOKEN}" \
  -n test-build-github
```

## Creamos la Task git-clone y la pipeline

Los tres archivos representan los tres niveles de abstracción de Tekton: 
* tekton-github-task.yaml: la definición de los pasos individuales (Tasks)
* tekton-github-pipeline.yaml: la orquestación secuencial (Pipeline)
* tekton-github-pipeline-run.yaml: la ejecución real con parámetros y almacenamiento (PipelineRun)

```
[ tekton-github-pipeline-run.yaml ]
   ├── Parámetros: git-url, revision, tag (v1.0.0)
   ├── ServiceAccount: pipeline
   └── Workspace: PVC dinámico 5Gi (thin-csi en vSphere) ──┐
                                                           │
                                                           ▼ (Se inyecta como 'shared-workspace')
 [ tekton-github-pipeline.yaml ]                           │
   ├── Recibe parámetros y el workspace 'shared-workspace' │
   │                                                       │
   ├── Tarea 1: fetch-repository (git-clone) ◄─────────────┤ (output -> shared-workspace)
   │     - Clona en $(workspaces.output.path)              │
   │                                                       │
   └── Tarea 2: build-image (buildah-from-git) ◄───────────┘ (source -> shared-workspace)
         - Espera a Tarea 1 (runAfter)
         - Compila en $(workspaces.source.path)/tekton/codigo
         - Push a image-registry.openshift-image-registry.svc:5000/test-build-github/app-php:v1.0.0
```

```
[root@bastion ~]# vim manifest/tekton-github-task.yaml
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: git-clone
  namespace: test-build-github
spec:
  workspaces:
    - name: output
      description: "Directorio donde se descargará el repositorio"
  params:
    - name: url
      type: string
      description: "URL del repositorio GitHub"
    - name: revision
      type: string
      default: "main"
      description: "Rama a clonar"
  steps:
    - name: clone
      image: alpine/git:latest
      workingDir: $(workspaces.output.path)
      script: |
        #!/usr/bin/env sh
        set -e
        echo "=== Clonando $(params.url) rama $(params.revision) ==="
        rm -rf ./* ./.[!.]*
        git clone --depth 1 -b $(params.revision) $(params.url) .
        echo "=== Repositorio descargado en el Workspace ==="
        ls -la
---
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: buildah-from-git
  namespace: test-build-github
spec:
  params:
    - name: IMAGE_NAME
      type: string
      default: "app-php"
    - name: IMAGE_TAG
      type: string
      default: "v1.0.0"
  workspaces:
    - name: source
      description: "Workspace compartido donde reside el repositorio"
  volumes:
    - name: pipeline-token-vol
      secret:
        secretName: pipeline-token-manual
  steps:
    - name: build-and-push
      image: quay.io/buildah/stable:latest
      securityContext:
        privileged: true
      volumeMounts:
        - name: pipeline-token-vol
          mountPath: /var/run/custom-token
          readOnly: true
      workingDir: $(workspaces.source.path)/tekton/codigo
      script: |
        #!/usr/bin/env bash
        set -e

        DEST="image-registry.openshift-image-registry.svc:5000/test-build-github/$(params.IMAGE_NAME):$(params.IMAGE_TAG)"

        echo "=== Directorio de compilación: $(pwd) ==="
        ls -la

        echo "=== Compilando imagen con Buildah ==="
        buildah bud --tls-verify=false -t "${DEST}" .

        echo "=== Obteniendo token estático de 365 días ==="
        TOKEN=$(cat /var/run/custom-token/token)

        echo "=== Subiendo imagen al Registry interno en test-build-github ==="
        buildah push --tls-verify=false --creds="pipeline:${TOKEN}" "${DEST}"
```

Revisar: [Quién manda sobre quién (Pipeline vs PipelineRun)](#quién-manda-sobre-quién-pipeline-vs-pipelinerun)

```
[root@bastion ~]# vim manifest/tekton-github-pipeline.yaml
apiVersion: tekton.dev/v1
kind: Pipeline
metadata:
  name: php-github-pipeline
  namespace: test-build-github
spec:
  params:
    - name: git-url
      type: string
      default: "https://github.com/oscarmash/testing.git"
    - name: git-revision
      type: string
      default: "main"
    - name: image-tag
      type: string
      default: "v1.0.0"
  workspaces:
    - name: shared-workspace
  tasks:
    - name: fetch-repository
      taskRef:
        name: git-clone
      workspaces:
        - name: output
          workspace: shared-workspace
      params:
        - name: url
          value: $(params.git-url)
        - name: revision
          value: $(params.git-revision)

    - name: build-image
      taskRef:
        name: buildah-from-git
      runAfter:
        - fetch-repository
      workspaces:
        - name: source
          workspace: shared-workspace
      params:
        - name: IMAGE_TAG
          value: $(params.image-tag)
```

```
[root@bastion ~]# vim manifest/tekton-github-pipeline-run.yaml
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  generateName: run-php-github-
  namespace: test-build-github
spec:
  serviceAccountName: pipeline
  pipelineRef:
    name: php-github-pipeline
  params:
    - name: git-url
      value: "https://github.com/oscarmash/testing.git"
    - name: git-revision
      value: "main"
    - name: image-tag
      value: "v1.0.0"
  workspaces:
    - name: shared-workspace
      volumeClaimTemplate:
        spec:
          accessModes:
            - ReadWriteOnce
          storageClassName: thin-csi
          resources:
            requests:
              storage: 5Gi
```

```
[root@bastion ~]# oc apply -f manifest/tekton-github-task.yaml
[root@bastion ~]# oc apply -f manifest/tekton-github-pipeline.yaml
[root@bastion ~]# oc create -f manifest/tekton-github-pipeline-run.yaml
```

## Verificación del despliegue

```
[root@bastion ~]# oc -n test-build-github get pods
NAME                                        READY   STATUS      RESTARTS   AGE
affinity-assistant-f088bb4a9d-0             1/1     Running     0          70s
run-php-github-xnv6s-build-image-pod        1/1     Running     0          38s
run-php-github-xnv6s-fetch-repository-pod   0/1     Completed   0          70s
```

```
[root@bastion ~]# oc logs -n test-build-github -l tekton.dev/pipelineTask=fetch-repository -c step-clone -f
=== Clonando https://github.com/oscarmash/testing.git rama main ===
Cloning into '.'...
=== Repositorio descargado en el Workspace ===
total 16
drwxr-xr-x    4 root     root          4096 Sep 13 07:25 .
drwxrwxrwx    3 root     root            20 Sep 13 07:25 ..
drwxr-xr-x    7 root     root          4096 Sep 13 07:25 .git
-rw-r--r--    1 root     root            97 Sep 13 07:25 README.md
drwxr-xr-x    3 root     root          4096 Sep 13 07:25 tekton
```

```
[root@bastion ~]# oc logs -n test-build-github -l tekton.dev/pipelineTask=fetch-repository -c step-clone -f
[root@bastion ~]# oc logs -n test-build-github -l tekton.dev/pipelineTask=build-image -c step-build-and-push
=== Obteniendo token estático de 365 días ===
=== Subiendo imagen al Registry interno en test-build-github ===
Getting image source signatures
Copying blob sha256:170a67f16e84eec3036da2cec643eb61cc0b88f08f08b3266b435513c6238c9d
Copying blob sha256:bf64d54cdcb523e6527cea4518b667cdd0fd7176cefc22d170f55e2869a13a0b
Copying blob sha256:3b16343e4311ac8773c3828aa677934579618ae40b55a4e2bb2e956c6908e68e
Copying blob sha256:7c1031e4480b2b0d1f7b753087e3807af003befeabc5735d2ae56c508a30076c
Copying blob sha256:26ba1ef4a16de0881d328e5348b57546de9537aa885418dd81fdf2a6b0bbed0a
Copying config sha256:bd889432b9562a7e203652d28d9db4436b16a36b442d3cfbcf28b7ccbdd07008
Writing manifest to image destination
```

```
[root@bastion ~]# oc get is -n test-build-github
NAME      IMAGE REPOSITORY                                        TAGS     UPDATED
app-php   registry.172.26.0.12.nip.io/test-build-github/app-php   v1.0.0   59 seconds ago
```

# Quién manda sobre quién (Pipeline vs PipelineRun)

Los valores definidos en el Pipeline (en su campo default) son los que se usarán por defecto si el PipelineRun no define nada:

```
[ Pipeline (Plantilla) ]         ──► Define variables y valores DEFAULT (Respaldo)
         ▲
         │ (Si no envías nada, se usan los DEFAULT)
         │ (Si envías valores, estos MANDAN y SOBRESCRIBEN)
         │
[ PipelineRun (Ejecución) ]     ──► Pasa los valores REALES para esa compilación
```
Explicación:

* El Pipeline tiene los valores por defecto: Define qué variables existen y qué valor tomarán si nadie les pasa nada.
* El PipelineRun define los valores prioritarios: Si incluyes params en el PipelineRun, esos valores tienen prioridad absoluta y sobrescriben los default del Pipeline

# Imagen de Buildah

En entornos modernos como OKD 4.18 (donde el motor de ejecución es CRI-O en lugar de Docker), no existe el clásico servicio dockerd ni el socket /var/run/docker.sock.

La imagen de Buildah proporcionar el motor necesario para compilar, empaquetar y publicar imágenes de contenedor dentro de un pod de Kubernetes sin requerir un demonio Docker activo.

Buildah no necesita un demonio: Es una herramienta diseñada por Red Hat orientada a entornos OCI (Open Container Initiative)

La imagen de Buildah contiene todos los binarios necesarios (buildah bud, buildah push, buildah login) para compilar directamente desde un Containerfile o Dockerfile dentro del espacio de usuario del propio pod.

# Tekton Dashboard

Instalamos la última versión de Tekton Dashboard.
Como el manifiesto oficial de Tekton Dashboard presupone que el namespace tekton-pipelines ya existe en el clúster, lo crearemos.

```
oc create namespace tekton-pipelines
oc apply --filename https://storage.googleapis.com/tekton-releases/dashboard/latest/release.yaml
```

Exponemos el servicio mediante una Route de OKD, para poder acceder por navegador

```
oc create route edge tekton-dashboard \
  --service=tekton-dashboard \
  --port=http \
  --hostname=tekton.172.26.0.12.nip.io \
  -n tekton-pipelines
```

Comprobamos que el pod esté en ejecución

```
[root@bastion ~]# oc get pods -n tekton-pipelines -l app.kubernetes.io/name=dashboard
NAME                               READY   STATUS    RESTARTS   AGE
tekton-dashboard-699dcfc5b-qnng4   1/1     Running   0          46s
```

Verificamos el acceso

![tekton-gui-01.png](images/tekton-gui-01.png)

![tekton-gui-02.png](images/tekton-gui-02.png)
