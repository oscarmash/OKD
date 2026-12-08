## Índice

* [¿Qué es Tekton?](#qué-es-tekton)
* [Instalación de Tekton](#instalación-de-tekton)
* [Compilación directa con código embebido (Inline Task)](#compilación-directa-con-código-embebido-inline-task)
  * [Creación del proyecto](#creación-del-proyecto)
  * [Creación de la Task](#creación-de-la-task)
  * [Lanzar el TaskRun](#lanzar-el-taskrun)
  * [Desplegar la aplicación](#desplegar-la-aplicación)
  * [Cambio de versión de la APP](#cambio-de-versión-de-la-app)
* [Pipeline CI completo con GitHub y PVC Workspace](#pipeline-ci-completo-con-github-y-pvc-workspace)
  * [Repositorio GitHub](#repositorio-github)
  * [Creamos el proyecto y configurar permisos](#creamos-el-proyecto-y-configurar-permisos)
  * [Creamos la Task git-clone y la pipeline](#creamos-la-task-git-clone-y-la-pipeline)
  * [Verificación del despliegue](#verificación-del-despliegue)
* [Quién manda sobre quién (Pipeline vs PipelineRun)](#quién-manda-sobre-quién-pipeline-vs-pipelinerun)
* [Imagen de Buildah](#imagen-de-buildah)
* [Tekton Dashboard](#tekton-dashboard)


# ¿Qué es Tekton?

Una frase que define a Tekton sería: un **orquestador de tareas de CI/CD nativo de Kubernetes**

Puede realizar las siguientes funciones:
* Clonar un repositorio Git.
* Pasar tests unitarios o revisiones de seguridad.
* Llamar a una herramienta como Buildah para compilar la imagen a partir de un Dockerfile y subirla al registry.
* Si se lo indicas como último paso, aplicar los manifiestos con oc apply o kubectl para desplegar en el clúster.

# Instalación de Tekton

El catálogo actual (community-operators): Solo indexa los operadores de la comunidad. En ciertas versiones de OKD, la comunidad de Tekton no mantiene publicado un paquete OLM en community-operators. Vamos que que no existe ningún operador de Tekton dentro del catálogo community-operators de OKD :shit:


## Forma 1 de instalarlo

```
[root@bastion ~]# oc get catalogsource -n openshift-marketplace
NAME                  DISPLAY               TYPE   PUBLISHER   AGE
community-operators   Community Operators   grpc   Red Hat     6d20h
```

Desplegaremos Tekton Operator del upstream directamente.

```
[root@bastion ~]# oc apply -f https://storage.googleapis.com/tekton-releases/operator/latest/release.yaml
```

```
[root@bastion ~]# oc get pods -n tekton-operator
NAME                                       READY   STATUS    RESTARTS   AGE
tekton-operator-5889466b74-m4dwt           2/2     Running   0          17s
tekton-operator-webhook-5f68fd688b-j7zg5   1/1     Running   0          17s
```

## Forma 2 de instalarlo

```
[root@bastion 01-installation]# TEKTON_VERSION=v0.82.1

[root@bastion 01-installation]# curl --fail --location --show-error \
  "https://infra.tekton.dev/tekton-releases/operator/previous/${TEKTON_VERSION}/openshift-release.yaml" \
  -o "tekton-operator-${TEKTON_VERSION}.yaml"

[root@bastion 01-installation]# oc apply -f tekton-operator-v0.82.1.yaml
```

```
[root@bastion ~]# oc get pods -n openshift-operators -o wide
NAME                                            READY   STATUS    RESTARTS   AGE     IP           NODE                NOMINATED NODE   READINESS GATES
openshift-pipelines-operator-56c6d7b6b9-xfkdj   2/2     Running   0          3m37s   10.130.4.4   worker03.ilba.cat   <none>           <none>
tekton-operator-webhook-7787559db-w4gr7         1/1     Running   0          3m37s   10.130.4.3   worker03.ilba.cat   <none>           <none>

[root@bastion 01-installation]#  oc get pods -n openshift-pipelines -o wide
NAME                                                     READY   STATUS             RESTARTS        AGE   IP            NODE                NOMINATED NODE   READINESS GATES
tekton-chains-controller-647767db5-hd7lc                 1/1     Running            0               15m   10.128.4.10   worker04.ilba.cat   <none>           <none>
tekton-events-controller-5594bf6567-7fqtm                1/1     Running            0               16m   10.131.2.9    worker02.ilba.cat   <none>           <none>
tekton-operator-proxy-webhook-5fd8d5998f-fqqkq           1/1     Running            0               16m   10.130.4.8    worker03.ilba.cat   <none>           <none>
tekton-pipelines-controller-5dc9fbb58c-qmpn6             1/1     Running            0               16m   10.130.4.5    worker03.ilba.cat   <none>           <none>
tekton-pipelines-remote-resolvers-6db69c8c58-7hltq       1/1     Running            0               16m   10.130.4.7    worker03.ilba.cat   <none>           <none>
tekton-pipelines-webhook-679686d975-zvrpj                1/1     Running            0               16m   10.128.4.7    worker04.ilba.cat   <none>           <none>
tekton-results-api-77b65ff8df-5rxkv                      0/1     Running            7 (3m49s ago)   15m   10.130.4.9    worker03.ilba.cat   <none>           <none>
tekton-results-postgres-0                                0/1     ImagePullBackOff   0               15m   10.130.4.12   worker03.ilba.cat   <none>           <none>
tekton-results-retention-policy-agent-7b4d77bc79-lvxfg   0/1     Error              5 (4m10s ago)   15m   10.131.4.14   infra01.ilba.cat    <none>           <none>
tekton-results-watcher-84bf65db74-5jw24                  1/1     Running            0               15m   10.131.2.14   worker02.ilba.cat   <none>           <none>
tekton-triggers-controller-64448569f9-tqf85              1/1     Running            0               16m   10.131.2.10   worker02.ilba.cat   <none>           <none>
tekton-triggers-core-interceptors-59c8f5ffd9-2cx6m       1/1     Running            0               16m   10.131.4.12   infra01.ilba.cat    <none>           <none>
tekton-triggers-webhook-777cd497f8-xhxjz                 1/1     Running            0               16m   10.128.4.8    worker04.ilba.cat   <none>           <none>
```

:warning: Problema: quiere descargarse una imagen de redhat

```
[root@bastion 01-installation]# oc -n openshift-pipelines describe pod tekton-results-postgres-0
Events:
  Type     Reason                  Age                 From                     Message
  ----     ------                  ----                ----                     -------
  Warning  FailedScheduling        16m (x4 over 16m)   default-scheduler        0/12 nodes are available: pod has unbound immediate PersistentVolumeClaims. not found
  Normal   Scheduled               16m                 default-scheduler        Successfully assigned openshift-pipelines/tekton-results-postgres-0 to worker03.ilba.cat
  Normal   SuccessfulAttachVolume  16m                 attachdetach-controller  AttachVolume.Attach succeeded for volume "pvc-12a8c826-e474-49ce-a98a-a1615770aee6"
  Normal   AddedInterface          16m                 multus                   Add eth0 [10.130.4.12/23] from ovn-kubernetes
  Normal   Pulling                 13m (x5 over 16m)   kubelet                  spec.containers{postgres}: Pulling image "registry.redhat.io/rhel9/postgresql-15@sha256:90ec347a35ab8a5d530c8d09f5347b13cc71df04f3b994bfa8b1a409b1171d59"
  Warning  Failed                  13m (x5 over 16m)   kubelet                  spec.containers{postgres}: Failed to pull image "registry.redhat.io/rhel9/postgresql-15@sha256:90ec347a35ab8a5d530c8d09f5347b13cc71df04f3b994bfa8b1a409b1171d59": unable to pull image or OCI artifact: pull image err: initializing source docker://registry.redhat.io/rhel9/postgresql-15@sha256:90ec347a35ab8a5d530c8d09f5347b13cc71df04f3b994bfa8b1a409b1171d59: unable to retrieve auth token: invalid username/password: unauthorized: Please login to the Red Hat Registry using your Customer Portal credentials. Further instructions can be found here: https://access.redhat.com/RegistryAuthentication; artifact err: image reference: get manifest from ref: create image source: unable to retrieve auth token: invalid username/password: unauthorized: Please login to the Red Hat Registry using your Customer Portal credentials. Further instructions can be found here: https://access.redhat.com/RegistryAuthentication
  Warning  Failed                  13m (x5 over 16m)   kubelet                  spec.containers{postgres}: Error: ErrImagePull
  Normal   BackOff                 66s (x63 over 16m)  kubelet                  spec.containers{postgres}: Back-off pulling image "registry.redhat.io/rhel9/postgresql-15@sha256:90ec347a35ab8a5d530c8d09f5347b13cc71df04f3b994bfa8b1a409b1171d59"
  Warning  Failed                  66s (x63 over 16m)  kubelet                  spec.containers{postgres}: Error: ImagePullBackOff
```

Realizamos la configuración blobal de Tekton de limpieza de registros (pruner global). Afecta a todo el cluster:

* *result.disabled.true* Desactiva el componente opcional Tekton Results, el cual se utiliza para almacenar registros y resultados históricos en una base de datos externa.
* *pruner* Evita que la base de datos de Kubernetes (etcd) se sature con miles de pods y objetos históricos acumulados tras cada compilación.
  * *resources: [pipelinerun, taskrun]* Especifica qué objetos de Tekton debe limpiar automáticamente.
  * *keep: 3* Mantiene únicamente las últimas 3 ejecuciones por Pipeline/Task en cada namespace, borrando automáticamente todas las anteriores.
  * *schedule: "0 8 * * *"* Programa un cronjob interno que ejecuta esta tarea de purga todos los días a las 08:00 AM UTC.
* *targetNamespace: openshift-pipelines:* este campo no limita las reglas a ese namespace. Únicamente le indica al operador dónde están desplegados los pods del motor y los controladores del plano de control de Tekton.

Si en algún namespace crítico se necesita conservar el historial completo sin que el pruner global lo elimine, se puede excluir etiquetando o anotando ese namespace de la siguiwente manera. O bien se puede colocar esa misma anotación directamente en un PipelineRun específico que se quiera conservar indefinidamente.

```
oc annotate namespace <PROYECTO> operator.tekton.dev/prune.skip="true"
```

Ejemplo de pruner global:

```
[root@bastion ~]# vim manifest/tekton_config.yaml
apiVersion: operator.tekton.dev/v1alpha1
kind: TektonConfig
metadata:
  name: config
spec:
  targetNamespace: openshift-pipelines
  pipeline:
    params: []
  result:
    disabled: true
  pruner:
    resources:
      - pipelinerun
      - taskrun
    keep: 3
    schedule: "0 8 * * *"
```

```
[root@bastion ~]# oc delete tektonconfig config
[root@bastion ~]# oc apply -f manifest/tekton_config.yaml
```

```
[root@bastion ~]# oc adm policy add-scc-to-user anyuid -z tekton-pipelines-controller -n openshift-pipelines
[root@bastion ~]# oc adm policy add-scc-to-user anyuid -z tekton-pipelines-webhook -n openshift-pipelines
[root@bastion ~]# oc adm policy add-scc-to-group anyuid system:serviceaccounts:openshift-pipelines
[root@bastion ~]# oc adm policy add-scc-to-group privileged system:serviceaccounts:openshift-pipelines
[root@bastion ~]# oc adm policy add-scc-to-group privileged system:serviceaccounts:tekton-operator
```

```
[root@bastion ~]# oc delete rs --all -n openshift-pipelines
[root@bastion ~]# oc rollout restart deployment/tekton-operator -n tekton-operator
```

```
[root@bastion ~]# oc get pods -n openshift-pipelines
NAME                                                READY   STATUS    RESTARTS   AGE
tekton-chains-controller-7fcf49767-8868h            1/1     Running   0          8s
tekton-events-controller-84ddbdc948-4n28v           1/1     Running   0          68s
tekton-operator-proxy-webhook-6c7dcbddf5-n7r2k      1/1     Running   0          68s
tekton-pipelines-controller-7b85df8565-gqlpg        1/1     Running   0          68s
tekton-pipelines-remote-resolvers-db6db9996-dxv5l   1/1     Running   0          68s
tekton-pipelines-webhook-7d48c76b87-lk2h4           1/1     Running   0          68s
tekton-triggers-controller-5b8b78d66-7nk82          1/1     Running   0          29s
tekton-triggers-core-interceptors-767bfd459-8s467   1/1     Running   0          29s
tekton-triggers-webhook-8579b6f968-kb5pv            1/1     Running   0          29s
```

```
[root@bastion ~]# oc get tektonpipeline
NAME       VERSION   READY   REASON
pipeline   v1.3.1    True

[root@bastion ~]# oc get tektontrigger
NAME      VERSION   READY   REASON
trigger   v0.33.0   True

[root@bastion ~]# oc get tektonchain
NAME    VERSION   READY   REASON
chain   v0.25.1   True

[root@bastion ~]# oc get tektonresult
NAME     VERSION   READY   REASON
result   v0.16.0   True
```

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
