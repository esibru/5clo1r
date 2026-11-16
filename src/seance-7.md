# Séance 7

**Stockage : Volumes**

> _Le système de fichiers d'un conteneur a la mémoire d'un poisson rouge._

Jusqu'ici, vos applications étaient _sans état_ (_stateless_) : on peut détruire un _Pod_ et en recréer un autre sans rien perdre. Une base de données, un CMS ou un simple dépôt de fichiers, eux, doivent **conserver leurs données**.

Or, **le système de fichiers d'un conteneur est éphémère** : il naît avec le conteneur et disparaît avec lui. Et vous l'avez vu dès la séance 4, un _Deployment_ n'hésite pas à supprimer un _Pod_ pour en recréer un autre.

Cela conduit à un problème : où écrire les données pour qu'elles survivent au redémarrage d'un conteneur… voire à la disparition du _Pod_ ?

C'est là où les **volumes** entrent en jeu.

:::info Objectifs

- Comprendre le cycle de vie des données dans un _Pod_
- Comprendre la différence entre un volume éphémère et un volume persistant
- Comprendre le modèle _PersistentVolume_, _PersistentVolumeClaim_ et _StorageClass_
- _Les données d'un Pod survivent à sa suppression_
:::

:::warning Remarque
L'image à utiliser est [docker.io/5clo1r/k8s-labo](docker.io/5clo1r/k8s-labo) (cf. [Informations techniques](./techniques.md)).

Les probes _liveness_ et _readiness_ doivent toujours être définies.
:::

Un [_Volume_](https://kubernetes.io/docs/concepts/storage/volumes/) est un répertoire accessible aux conteneurs d'un _Pod_, monté à un chemin choisi (`mountPath`). Ce qui distingue les différents types de volumes, c'est **leur durée de vie** et **l'endroit où sont réellement stockées les données** :

- _emptyDir_ : un répertoire vide, créé avec le _Pod_ et supprimé avec lui ;
- _ConfigMap_ et _Secret_ : injectent des éléments de configuration dans un _Pod_ (ce sera l'objet de la [séance 8](./seance-8.md)) ;
- _PersistentVolumeClaim_ : un stockage persistant, indépendant du cycle de vie du _Pod_.

:::tip
Pour observer le système de fichiers d'un _Pod_, exécutez un _shell_ dans le conteneur :

```bash
kubectl exec -it <pod-name> -- /bin/sh
```
:::

## Tâche 1

— Je redémarre, je perds tout ?  
— Ça dépend de ce qui redémarre.

De manière déclarative, créez un _Deployment_ avec un volume éphémère de type [_emptyDir_](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir).

Un _emptyDir_ est lié au **_Pod_**, pas au conteneur : il survit au redémarrage d'un conteneur, mais disparaît quand le _Pod_ est supprimé. Il sert typiquement d'espace de travail temporaire ou à partager des fichiers entre plusieurs conteneurs d'un même _Pod_.

### Exemple de _Pod_ avec un volume de type _emptyDir_

```yaml
---
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
    - name: my-container
      image: nginx
      volumeMounts:
        - name: shared
          mountPath: /usr/share/nginx/html
  volumes:
    - name: shared
      emptyDir: {}
```

|**Exigences**
|:--
|Le _Deployment_ doit avoir un _replica_
|Le _Volume_ doit être appelé *tmp-data*
|Le _Volume_ doit être accessible via le _path_ `/srv`

:::warning Questions
Quel est le contenu du fichier YAML pour créer le _Deployment_ avec un volume de type _emptyDir_ ?

Dans le _Pod_, créez un fichier `/srv/fichier`, puis supprimez le _Pod_. Observez le contenu du répertoire `/srv` dans le nouveau _Pod_ créé par le _Deployment_. Qu'observez-vous ? Pourquoi ?
:::

## Tâche 2

— Un volume qui meurt avec le _Pod_, ce n'est pas vraiment du stockage.  
— Il faudrait un disque qui ne dépend pas du _Pod_.

Nous voulons maintenant des données qui survivent à la suppression du _Pod_. Pour ce faire, le stockage doit exister **en dehors** du _Pod_, et le _Pod_ doit simplement le **réclamer**.

:::tip DÉFINITION
Un [**_PersistentVolume_**](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) (PV) est un espace de stockage du cluster (un disque, un partage NFS, un répertoire sur un nœud…). C'est une ressource à l'échelle du cluster, au même titre qu'un nœud.

Un **_PersistentVolumeClaim_** (PVC) est une **demande** de stockage faite dans un namespace : « il me faut 500Mi en lecture-écriture ». Kubernetes associe (_bind_) la demande à un PV qui y répond. Le _Pod_, lui, ne connaît que le PVC.

Une **_StorageClass_** décrit _comment_ créer un PV à la demande. Grâce à elle, il n'est pas nécessaire de créer les PV à la main : c'est le **provisionnement dynamique**.
:::

:::info
Le PVC est au stockage ce que le _Service_ est au réseau : une abstraction stable qui découple l'application de la ressource réelle. Le _Pod_ demande « du stockage », pas « le disque `/dev/sdb` du nœud 2 ».
:::

:::danger Remarque
Le `storageClassName` `local-path` est propre à notre environnement — _k3s_ en l'occurrence. Les _StorageClass_ dépendent du cluster et doivent donc être définies au préalable. Avec _k3s_ et _Minikube_, une _StorageClass_ de type _local-path_ est prédéfinie automatiquement : les données sont stockées dans un répertoire du nœud.
:::

De manière déclarative, créez un _Deployment_ avec un volume persistant _via_ un _PersistentVolumeClaim_.

### Exemple d'un _PersistentVolumeClaim_ utilisant une _StorageClass_ nommée **local-path**

```yaml
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 1Gi
```

### Exemple de _Pod_ utilisant un volume créé _via_ un _PersistentVolumeClaim_

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
    - name: app
      image: nginx
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: my-pvc
```

|**Exigences**
|:--
|Le _Deployment_ doit avoir un _replica_
|Le _Volume_ doit être appelé *tmp-data*
|Le _Volume_ doit être accessible via le _path_ `/srv`
|Le _Volume_ doit avoir une taille de 500Mi
|La _StorageClass_ à utiliser est *local-path*

:::warning Questions
Quel est le contenu du fichier YAML pour créer le _PersistentVolumeClaim_ ainsi que le _Deployment_ ?

Quel est l'état (_status_) du PVC juste après sa création ? Et après la création du _Deployment_ ? Quel PV lui est associé ? Comment le trouve-t-on ?

Dans le _Pod_, créez un fichier `/srv/fichier`, supprimez le _Pod_ et observez le contenu du répertoire `/srv` dans le nouveau _Pod_.

Que signifie l'_access mode_ `ReadWriteOnce` ? Quels sont les autres _access modes_ possibles ?

Supprimez le _Deployment_ : que deviennent le PVC et le PV ? Et si vous supprimez ensuite le PVC ?
:::

## Tâche 3

— Trois _replicas_, un seul disque… tout le monde écrit dans le même cahier ?  
— Il faudrait un cahier par élève. Et que chacun retrouve le sien.

Un _Deployment_ considère ses _Pods_ comme **interchangeables** : ils ont des noms aléatoires et partagent le même PVC. Une base de données répliquée, elle, a besoin que chaque instance ait **sa propre identité** et **son propre stockage**.

C'est le rôle du [**_StatefulSet_**](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) :

- les _Pods_ ont un nom stable et ordonné : `web-0`, `web-1`, `web-2`… ;
- ils sont créés, et supprimés, dans l'ordre ;
- chaque _Pod_ reçoit son propre PVC, généré à partir d'un modèle : le `volumeClaimTemplates`.

De manière déclarative, créez un _StatefulSet_ avec un volume _via_ un `volumeClaimTemplates`.

### Exemple partiel d'un _StatefulSet_ avec un `volumeClaimTemplates`

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  # …
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: [ "ReadWriteOnce" ]
        storageClassName: "my-storage-class"
        resources:
          requests:
            storage: 1Gi
```

|**Exigences**
|:--
|Le _StatefulSet_ doit avoir 3 _replicas_
|Le _Volume_ doit être appelé *tmp-data*
|Le _Volume_ doit être accessible via le _path_ `/srv`
|Le _Volume_ doit avoir une taille de 500Mi
|La _StorageClass_ à utiliser est *local-path*

:::warning Questions
Quel est le contenu du fichier YAML pour créer le _StatefulSet_ ?

Comment sont nommés les différents _PersistentVolumeClaims_ ? Quelle est la relation avec le nom des _Pods_ ?

Dans chaque _replica_, créez un fichier `/srv/fichier-<idReplica>`, supprimez les _Pods_, puis observez et comparez le contenu du répertoire `/srv` de chaque _Pod_. Chaque _Pod_ a-t-il retrouvé son volume ?

Passez le _StatefulSet_ à 1 _replica_ : que deviennent les PVC des _Pods_ supprimés ? Que se passe-t-il si vous repassez à 3 _replicas_ ?

Quelle est la différence entre un _Deployment_ et un _StatefulSet_ du point de vue du stockage ?
:::
