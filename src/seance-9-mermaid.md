```mermaid
graph TB
    Client([Client])
    HTTPRoute[HTTPRoute <br/>application.matricule.5clo1r.in.esigoto.info]
    Gateway[Gateway <br/>dernière IP du range]
    Service[Service ClusterIP]
    App[Application <br/>Deployment ≥ 2 replicas]

    Client --> |HTTP| Gateway
    Gateway --> HTTPRoute
    HTTPRoute --> Service
    Service --> App
    App --> CM
    App --> Secret

    Client2([Client BDD])
    LoadBalancer[Service LoadBalancer <br/>IP du range]
    Service2[Service BDD]
    DB[Base de données <br/>StatefulSet]

    Client2 --> LoadBalancer
    LoadBalancer --> DB
    App --> Service2
    Service2 --> DB
    DB --> Secret
    DB --> PVC

    CM[ConfigMap]
    Secret
    PVC[PersistentVolumeClaim]
```
