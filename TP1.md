# TP1 - DevOps

## Checkpoint 1

1. Le rôle de VM-K8S est de maintenir l'état du cluster, prendre les décisions de déploiement et de faire du monitoring. Les noeuds workers, quant à eux, s'ocuppe de l'exécution des applications.

2. Le Docker Registry est sur une VM différente du Master K8S pour des raisons de sécurité, de séparation des responsabilités (organisation), de performance (Registery -> espace disque, mémoire, bande passante et Master -> CPU, mémoire) et de maintenance.

3. Les opérations importantes sont : 
    - Désactivation du swap car nécessaire pour l'installation de K8s.
    - Configuration des modules réseaux
    - Installation de contenerd. Contenerd est un moteur de conteneurisation tout comme Docker mais il est le moteur par défaut de K8s.
    - Installation K8s
    - Initialisation du Cluster avec la vm-k8s comme master
    - Configuration de la commande kubectl et join mour les noeuds workers

## Checkpoint 2

1. Le deployment permet de déclarer le nombre de replicas et l'état souhaité. On ne déploie pas directement le pod à la main car si ce dernier s'arrête (avec un déploiement à la main) alors rien ne se passe. Alors que si l'on passe par deployment alors ce dernier s'assure qu'il y ait toujours le bon nombre de replicas.  

2. Une image Docker est un modèle contenant l'application, ses dépendances et sa configuration, qui sert à créer des conteneurs. Un Pod est la plus petite unité déployable dans Kubernetes : il héberge un ou plusieurs conteneurs qui utilisent généralement une même image Docker. Un Deployment est un objet Kubernetes qui permet de gérer les Pods automatiquement, notamment en contrôlant leur nombre, leur création, leur suppression et leur remplacement en cas de problème.

3. Le principe de réconcilation correspond à l'observation de l'état actuel et la comparaison avec l'état souhaité. Si les deux diffèrent alors le deployment s'occupe remettre en adéquation la réalité avec la demande. 

## Checkpoint 3

1. On ne peut pas utiliser directement l'adresse IP du Pod calculator-calc pour permettre à un utilisateur d'accéder à l'application car ce dernier est amené à disparaître puis être remplacé par un autre (reconciliation).

2. Kubernetes sait que le Service calculator-calc doit transmettre les requêtes au Pod correspondant grâce au selector défini dans le Service. Celui-ci recherche les Pods possédant les labels correspondants. Kubernetes associe alors le Service à ces Pods et utilise leurs adresses IP et leurs ports pour acheminer les requêtes.

3. Le port exposé correspond au port sur lequel le conteneur écoute pour recevoir les requêtes.
Le port cible (targetPort) correspond au port du conteneur vers lequel le Service Kubernetes redirige les requêtes.
Le NodePort correspond au port ouvert sur chaque nœud du cluster, permettant aux utilisateurs externes au cluster d'accéder au Service Kubernetes. Contrairement au ClusterIP, qui rend le Service accessible uniquement depuis l'intérieur du cluster.

## Checkpoint 4

1. Ils utilisent seulement un port de type ClusterIP car la porte d'entrée du service est calc-service qui s'occupe ensuite lui-meme de rediriger la requete vers le bon service. Donc ceux sont des services cachés, internes

2. Grâce au service, K8s est capable de connaitre tous les pods disponible pour realiser la requete. Il se charge ensuite d'en choisir un (load balancing) et NAT l'adresse IP vers le pod avec le service correspondant.

3. Cette solution n'est pas adaptée à Kubernetes car les adresses IP des Pods sont dynamiques et peuvent changer lorsqu'ils sont redémarrés ou remplacés. C'est pourquoi le frontend est configuré pour communiquer avec un Service Kubernetes dont l'adresse reste stable et qui se charge de rediriger les requêtes vers les Pods backend correspondants.
