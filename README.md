# Documentación de Ilba

## OKD

> **Filosofía principal:** *"Everything is an Operator"* — Equipo de Ingeniería de Red Hat.

### Recursos y Referencias
* Documentación de la Comunidad: [okd.io](https://okd.io)
* Documentación Oficial del Producto: [docs.okd.io](https://docs.okd.io)

### Índice de Contenidos

#### Introducción y Comparativas
* :construction: [KubeSpray vs OKD](./OKD/KubeSpary-vs-OKD/README.md) *(En construcción)*
* :construction: [Mantenimiento diario](./OKD/mantenimiento-diario/README.md) *(En construcción)*

#### Documentación

* [Project vs Namespace](./OKD/DOC/Project_vs_NS/README.md)

#### Instalación y Gestión de Nodos
* [Instalación: UPI (User-Provisioned Infrastructure)](./OKD/Install-UPI/README.md) :one:
* [Añadir nodo al clúster de OKD](./OKD/add_worker/README.md)
* [Configuración de nodos mediante MachineConfig (MCO)](./OKD/MachineConfig/README.md)
  * [motd](./OKD/MachineConfig/motd/README.md)
  * [chronyd](./OKD/MachineConfig/chronyd/README.md)
* [Cluster Version Operator (CVO)](./OKD/CVO/README.md) :arrow_left: (Update OpenShift)

#### Interfaz y Operaciones
* [Labels / Taints / Tolerations](./OKD/labels_taints_tolerations/README.md) :three:
* [Identity providers](./OKD/identity_providers/README.md) (Usuarios)
* [Consola Web (GUI)](./OKD/GUI/README.md)
* [Personalización de errores del Ingress](./OKD/Custom_Ingress/README.md)
* Registry
  * [OpenShift Image Registry](./OKD/registry/OpenShiftImageRegistry/README.md)
* [Insights](./OKD/insights/README.md)
* [SCC (Security Context Constraints)](./OKD/SCC/README.md)
* [Thanos](./OKD/Thanos/README.md)
* Alertmanager
  * [AlertmanagerReceiversNotConfigured](./OKD/Alertmanager/AlertmanagerReceiversNotConfigured/README.md)
  * [ClusterOperatorDown](./OKD/Alertmanager/ClusterOperatorDown/README.md) :two:
* CI/CD
  * [ArgoCD](./OKD/CI_CD/ArgoCD/README.md)
  * [Tekton](./OKD/CI_CD/Tekton/README.md)
* Instalar Apps
  * [LibreNMS](./OKD/APPS/LibreNMS/README.md)
    * [Oxidized](./OKD/APPS/Oxidized/README.md)
  * [Vikunja](./OKD/APPS/vikunja/README.md)
  * [MinIO](./OKD/APPS/MinIO/README.md)
  * [Vault](./OKD/APPS/Vault/README.md)
* [KubeVirt](./OKD/KubeVirt/README.md)
* [User Workload Monitoring (UWM)](./OKD/UWM/README.md)

#### LDAP

* [Instalación de IDM](./OKD/LDAP/IDM/README.md)

#### Seguridad

* [File Integrity Operator (FIO)](./OKD/seguridad/FIO/README.md)
* [Compliance Operator](./OKD/seguridad/Compliance_Operator/README.md) (Hardering K8S)
* [Container Security Operator (CSO)](./OKD/seguridad/CSO/README.md) :shit:

#### Building & Automation
* [S2I (Source-to-Image)](./OKD/Building_Automation/S2I/README.md)
* Dockerfile (Containerfile)
* [Tekton](./OKD/CI_CD/Tekton/README.md)

#### Almacenamiento
* [Configuración de vSphere CSI Driver](./OKD/Storage/CSI-vSphere/README.md) :four: :one:
* [Configuración de Rook (Ceph)](./OKD/Storage/Rook-Ceph/README.md) :four: :two:

#### Redes (OVN-Kubernetes)
* :construction: [NetworkPolicies](./OKD/OVN-Kubernetes/NetworkPolicy/README.md) *(En construcción)*
* [Egress IP Address](./OKD/OVN-Kubernetes/egressIPaddress/README.md)

---
# Cosas que me faltan a estudiar

* Envoy + kuadrant
* Red Hat Advanced Cluster Security Operator (RHACS / StackRox)
* [deschedule](https://docs.okd.io/4.14/nodes/scheduling/nodes-descheduler.html)
* Loki
* OADP (OpenShift API for Data Protection)
* OKD conectado a un servidor LDAP/Active Directory
* Cifrado de Tráfico Nodo a Nodo (IPsec / WireGuard en OVN-Kubernetes)
* Configurar redes secundarias en el clúster para separar el tráfico de gestión, almacenamiento o redes industriales del tráfico normal de pods.
* [ODF (OpenShift Data Foundation)](https://docs.redhat.com/en/documentation/red_hat_openshift_data_foundation/4.22) con LSO (Local Storage Operator)
* Webs a revisar:
  * [my openshift blog](https://myopenshiftblog.com/setting-up-s3-bucket-storage-on-a-single-node-openshift-sno-cluster/)
  * [ODK Blog](https://okd.io/blog/)
* I/O Scheduler (elevator=none)
* Pruning
  * ImagePruner
  * Automatizar la limpieza de recursos (oc adm prune / oc adm prune builds)
* Tuning post-install
  * KubeletConfig (KubeletConfig.md)
  * I/O de disco y Kernel Tuning (IO_disc_Kernel_Tuning.md)
  * Descheduler (Descheduler.md)
* Storage
  * Rook-Ceph
  * NooBaa
  * La GUI nativa de Ceph (Ceph Dashboard) + ConsoleLink en OKD
* Comando "butane"
* [Post-install](https://docs.okd.io/4.22/post_installation_configuration/configuring-private-cluster.html)
* kind: Tuned
* ETCD (disc performance)

```
podman run --volume /var/lib/etcd:/var/lib/etcd:Z quay.io/openshift-scale/etcd-perf:latest
```

