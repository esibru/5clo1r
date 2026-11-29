# Séance 9

**Projet de synthèse : déployer une application multi-tiers**

> Le temps imparti pour ce projet est de… deux semaines.

Depuis le début du cours, vous avez manipulé chaque brique séparément : des _Pods_ et des _Deployments_, des _Services_ et des IP _LoadBalancer_, Gateway API, des volumes persistants, des _ConfigMaps_ et des _Secrets_. Il est temps de les assembler.

Une application web « réelle » est rarement un seul conteneur. Elle se compose au minimum :

- d'une **application** (le _frontend_) qui traite les requêtes HTTP. Elle doit pouvoir être répliquée : elle est _stateless_ ;
- d'une **base de données** (le _backend_) qui conserve les données. Elle a une identité et un stockage propres : elle est _stateful_.

C'est ce que vous allez déployer, de A à Z, avec l'application de votre choix.

:::info Objectifs

- Concevoir l'architecture complète d'une application multi-tiers sur Kubernetes
- Distinguer une application _stateless_ d'une application _stateful_ et choisir l'objet adapté (_Deployment_ ou _StatefulSet_)
- Gérer la configuration avec des _ConfigMaps_ et des _Secrets_
- Exposer l'application _via_ Gateway API et la base de données _via_ une IP _LoadBalancer_
- Créer une image Docker personnalisée
- _L'application est accessible de l'extérieur par son nom, ses données survivent à la suppression des Pods_
:::

:::warning Remarque
Les probes _liveness_ et _readiness_ doivent toujours être définies, pour **tous** les conteneurs.

Tout est déployé à l'aide de manifestes YAML écrits par vos soins. L'utilisation de **Helm** pour déployer l'application ou sa base de données est **interdite**.
:::

## Choisir une application

— Tout le monde déploie WordPress ?  
— Non. Chacun le sien.

Chaque personne choisit **une application** dans la liste ci-dessous. Une application ne peut être choisie que par **une seule personne**.

:::danger Attribution
Avant de commencer, **notifiez l'enseignant** de l'application choisie. L'attribution se fait dans l'ordre des demandes : premier arrivé, premier servi. Une application déjà attribuée ne peut plus être choisie.

Les attributions sont enregistrées dans la feuille **Google Sheets** partagée par l'enseignant : consultez-la avant de faire votre choix.
:::

Toutes les images sont documentées sur Docker Hub. La colonne _Composant supplémentaire_ indique un second service _stateful_ à déployer, lui aussi, avec un _StatefulSet_.

| # | Application | Frontend (_Deployment_) | Backend (_StatefulSet_) | Composant supplémentaire (_StatefulSet_)
|:--|:--|:--|:--|:--
| 1 | YOURLS | [yourls](https://hub.docker.com/_/yourls) | [mysql](https://hub.docker.com/_/mysql) ou [mariadb](https://hub.docker.com/_/mariadb) | —
| 2 | Kutt | [kutt/kutt](https://hub.docker.com/r/kutt/kutt) | [postgres](https://hub.docker.com/_/postgres), [mysql](https://hub.docker.com/_/mysql) ou [mariadb](https://hub.docker.com/_/mariadb) | [redis](https://hub.docker.com/_/redis)
| 3 | PrivateBin | [privatebin/pdo](https://hub.docker.com/r/privatebin/pdo)¹ | [postgres](https://hub.docker.com/_/postgres), [mysql](https://hub.docker.com/_/mysql) ou [mariadb](https://hub.docker.com/_/mariadb) | —
| 4 | WordPress | [wordpress](https://hub.docker.com/_/wordpress) | [mysql](https://hub.docker.com/_/mysql) ou [mariadb](https://hub.docker.com/_/mariadb) | —
| 5 | BookStack | [linuxserver/bookstack](https://hub.docker.com/r/linuxserver/bookstack) | [mariadb](https://hub.docker.com/_/mariadb) | —
| 6 | Drupal | [drupal](https://hub.docker.com/_/drupal) | [postgres](https://hub.docker.com/_/postgres) ou [mariadb](https://hub.docker.com/_/mariadb) | —
| 7 | MediaWiki | [mediawiki](https://hub.docker.com/_/mediawiki) | [mariadb](https://hub.docker.com/_/mariadb) | —
| 8 | Redmine | [redmine](https://hub.docker.com/_/redmine) | [mysql](https://hub.docker.com/_/mysql) ou [postgres](https://hub.docker.com/_/postgres) | —
| 9 | Odoo | [odoo](https://hub.docker.com/_/odoo) | [postgres](https://hub.docker.com/_/postgres) | —
| 10 | Wallabag | [wallabag/wallabag](https://hub.docker.com/r/wallabag/wallabag) | [postgres](https://hub.docker.com/_/postgres) ou [mariadb](https://hub.docker.com/_/mariadb) | [redis](https://hub.docker.com/_/redis)
| 11 | Chevereto | [chevereto/chevereto](https://hub.docker.com/r/chevereto/chevereto) | [mariadb](https://hub.docker.com/_/mariadb) | [redis](https://hub.docker.com/_/redis)
| 12 | Rocket.Chat | [rocket.chat](https://hub.docker.com/_/rocket.chat)² | [mongo](https://hub.docker.com/_/mongo) (_replica set_) | —
| 13 | Redis Insight | [redis/redisinsight](https://hub.docker.com/r/redis/redisinsight) | [redis](https://hub.docker.com/_/redis) | —
| 14 | Nextcloud | [nextcloud](https://hub.docker.com/_/nextcloud) | [postgres](https://hub.docker.com/_/postgres) ou [mariadb](https://hub.docker.com/_/mariadb) | [redis](https://hub.docker.com/_/redis)
| 15 | Kibana | [kibana](https://hub.docker.com/_/kibana) | [elasticsearch](https://hub.docker.com/_/elasticsearch) | —
| 16 | OpenSearch Dashboards | [opensearchproject/opensearch-dashboards](https://hub.docker.com/r/opensearchproject/opensearch-dashboards) | [opensearchproject/opensearch](https://hub.docker.com/r/opensearchproject/opensearch) | —

¹ La documentation complète (configuration `conf.php`, exemple Kubernetes) se trouve sur la page de [privatebin/nginx-fpm-alpine](https://hub.docker.com/r/privatebin/nginx-fpm-alpine). Pour une base de données, utilisez bien l'image `privatebin/pdo`.

² L'image [rocketchat/rocket.chat](https://hub.docker.com/r/rocketchat/rocket.chat) publiée par l'éditeur peut également être utilisée. Attention : l'exemple de la documentation utilise une version de MongoDB obsolète.

:::warning
Les applications ne sont pas toutes de la même difficulté. Kibana, OpenSearch Dashboards et Nextcloud demandent plus de ressources (mémoire) et de configuration. Lisez la documentation de l'image **avant** de faire votre choix.
:::

## Architecture

L'architecture — avec une vue « haut niveau » — se présente comme suit :

![](seance-9-mermaid.png)

## Exigences

Le résultat attendu est décrit ci-dessous. **La manière d'y arriver vous appartient.**

|**Application** (_frontend_)
|:--
|L'application est déployée à l'aide d'un _Deployment_ utilisant **votre image personnalisée**
|Le _Deployment_ compte au minimum 2 _replicas_
|Un _Service_ de type _ClusterIP_ est associé au _Deployment_
|Une _HTTPRoute_ attachée à votre _Gateway_ (cf. [séance 6](./seance-6.md)) expose l'application
|Le _hostname_ de l'_HTTPRoute_ suit le _pattern_ `<application>.<matricule>.5clo1r.in.esigoto.info`

|**Base de données** (_backend_)
|:--
|La base de données est déployée à l'aide d'un _StatefulSet_
|Ses données sont stockées dans un volume persistant créé _via_ un `volumeClaimTemplates` utilisant la _StorageClass_ *local-path*
|Un _Service_ permet à l'application de joindre la base de données à l'intérieur du cluster (format du nom DNS : `<svc>.<ns>.svc.cluster.local`)
|Un second _Service_, de type _LoadBalancer_, permet d'accéder à la base de données depuis l'extérieur du cluster, sur son port standard
|L'IP _LoadBalancer_ de la base de données provient de votre _range_ (la dernière IP restant réservée à votre _Gateway_)
|Le composant supplémentaire éventuel (par ex. Redis) est lui aussi déployé à l'aide d'un _StatefulSet_ avec un volume persistant

|**Configuration**
|:--
|La configuration de l'application et de la base de données est gérée à l'aide de _ConfigMaps_ et de _Secrets_
|Ces valeurs sont transmises aux _Pods_ _via_ des variables d'environnement (ou un fichier, si l'application l'exige)

:::tip Note
_ConfigMap_ ou _Secret_ ? Le choix n'est pas anodin. Réfléchissez à la nature de chaque donnée de configuration pour utiliser à bon escient l'un ou l'autre, et soyez prêt·e à justifier vos choix.
:::

|**Image personnalisée**
|:--
|L'image est basée sur l'image officielle de l'application
|Elle ajoute **une couche supplémentaire** : un plugin, un thème, un module, un fichier de configuration…
|Elle est publiée sur un _registry_ Docker (par ex. [Docker Hub](https://hub.docker.com))

:::tip Remarque
Vous serez attentif et attentive à respecter une certaine **convention de nommage** pour tous vos objets Kubernetes.

Par exemple, pour l'application _monapp_ :
- `monapp-deployment`
- `monapp-db-statefulset`
- `monapp-db-secret`
- `monapp-config`
- `monapp-httproute`
:::

## Proposition d'étapes

— Par où je commence ?  
— Par où vous voulez. Mais voici un chemin possible.

:::info
Les étapes ci-dessous sont une **suggestion**. Vous êtes libre de les suivre, de les réordonner ou de procéder autrement : c'est à vous de construire votre démarche. Documentez-la dans votre rapport.
:::

1. **Lire la documentation** Docker Hub des images de votre application : quelles variables d'environnement sont nécessaires ? Quels répertoires contiennent des données ? Sur quel port écoute l'application ? Existe-t-il un _endpoint_ utilisable pour les probes ?
2. **Dessiner l'architecture** « bas niveau » : tous les objets Kubernetes (avec leur nom), leurs relations, les ports, les noms DNS et les IP utilisées.
3. **Préparer la configuration** : décider de ce qui va dans un _ConfigMap_ et de ce qui va dans un _Secret_.
4. **Déployer la base de données** (et le composant supplémentaire éventuel), puis vérifier qu'elle répond, depuis le cluster et depuis l'extérieur _via_ son IP _LoadBalancer_.
5. **Déployer l'application** avec l'image officielle et un seul _replica_, et l'exposer _via_ une _HTTPRoute_ : le plus simple d'abord.
6. **Créer l'image personnalisée**, la publier, puis l'utiliser dans le _Deployment_.
7. **Passer à 2 _replicas_** et tester l'application en profondeur : connexion, envoi de fichiers, administration…
8. **Éprouver l'architecture** : supprimer des _Pods_, redémarrer la base de données, vérifier que les données survivent.

## Questions

:::warning Questions
Quels sont les composants de votre application ? Lesquels sont _stateless_, lesquels sont _stateful_ ?

Quelles variables d'environnement placez-vous dans un _ConfigMap_ ? Lesquelles dans un _Secret_ ? Pourquoi ?

Pourquoi utiliser un _StatefulSet_ plutôt qu'un _Deployment_ pour la base de données ?

Avec quel client et quelle commande vous connectez-vous à la base de données depuis l'extérieur du cluster _via_ son IP _LoadBalancer_ ? Exposer une base de données sur une IP externe est-il une bonne pratique en production ? Pourquoi ?

Supprimez le _Pod_ de la base de données : que se passe-t-il ? Les données sont-elles conservées ?

Que contient la couche ajoutée à votre image ? Comment vérifier qu'elle est bien prise en compte par l'application déployée ?

Comment l'application trouve-t-elle la base de données ? Que se passe-t-il si la base de données n'est pas encore prête au démarrage de l'application ?

Avec 2 _replicas_, votre application fonctionne-t-elle correctement (connexion, envoi de fichiers, administration…) ? Si non, pourquoi ? Quelles sont — selon vous — les pistes pour la faire fonctionner avec plusieurs _replicas_ tout en garantissant la cohérence des données et des fichiers ?
:::

## Livrables

:::warning Livrables
Vous fournirez :
- le nom de l'application choisie et la confirmation de son attribution par l'enseignant
- le schéma d'architecture (bas niveau)
- la description de votre démarche (étapes suivies, difficultés rencontrées)
- le `Dockerfile` de votre image personnalisée et le lien vers celle-ci sur Docker Hub
- l'ensemble des manifestes YAML
- les réponses aux questions
:::

## Documentation

Outre la documentation Kubernetes habituelle (cf. [Informations techniques](./techniques.md)), la documentation Docker Hub des images de votre application sera votre meilleure alliée.
