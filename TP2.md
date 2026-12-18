# TP DevOps 2 – Le pipeline CI/CD

## Étape 1

### 1. Pourquoi est-il nécessaire que Jenkins puisse communiquer avec VM-K8s et VM-Registry ?

Jenkins est hébergé sur une machine virtuelle dédiée, en dehors du cluster. Il pilote le pipeline et a donc besoin d'accéder à deux cibles :

VM-Registry : pour pousser (docker push) les images construites, que le cluster viendra ensuite télécharger.
VM-K8s : pour appliquer les déploiements (kubectl apply) sur l'API Kubernetes à l'aide du jeton d'authentification configuré dans jenkins-kubeconfig.

### 2. Quel est le rôle de Jenkins dans la chaîne CI/CD ?

Jenkins est l'orchestrateur du pipeline. Il surveille le dépôt Git, déclenche un build à chaque nouveau commit, puis exécute les étapes décrites dans le `Jenkinsfile` (*Pipeline as Code*) : récupération du code, build des images, publication, déploiement. Il renvoie aussi un feedback au développeur pour le tenir au courant de l'état du pipeline (succès ou échec, logs).

## Étape 2

### 1. Quelles opérations réalisées manuellement dans le TP1 ont été automatisées par Jenkins ?

Récupération du code (git clone / git pull) depuis le dépôt.
Construction des 5 images Docker (docker build).
Déclenchement automatique à chaque changement : le polling SCM repère les nouveaux commits et relance le pipeline sans intervention manuelle.

### 2. Que se passe-t-il si la construction de l'image `calculator-sub` échoue ?

Si la construction de l'image calculator-sub échoue alors le pipeline s'arrête donc les étapes suivantes ne sont pas exécutées. Le build est marqué comme failure, et l'erreur est visible dans la sortie de la console. Aucune image cassée n'est publiée ni déployée : la version en place continue de tourner.

### 3. Quelles opérations faudrait-il faire pour mettre en place un Webhook GitHub ?

Avec un webhook, c'est GitHub qui contacte Jenkins. Il faudrait :
Rendre Jenkins accessible depuis Internet : IP flottante publique et ouverture du port dans le groupe de sécurité.
Dans le job Jenkins, activer le trigger « GitHub hook trigger for GITScm polling » à la place du polling.
Configurez un webhook dans les paramètres du dépôt GitHub pour déclencher le pipeline Jenkins à chaque push.

## Étape 3

### 1. Pourquoi Jenkins doit-il disposer d'un accès à l'API Kubernetes ?

Toute action sur le cluster passe par l'API Kubernetes. Comme Jenkins est hors du cluster, il a besoin de l'adresse de l'API et d'un token avec les bons droits sans quoi il ne peut pas exécuter `kubectl apply`, et le déploiement reste manuel.

### 2. Quelles étapes du job Jenkins correspondent à la CI, et lesquelles correspondent à la CD ?

- **CI** : checkout du code et build des images.
- **Continuous Delivery** : push des images dans le Registry. Elles sont alors prêtes à être déployées.
- **Continuous Deployment** : déploiement automatique sur Kubernetes (`kubectl apply`), sans intervention humaine.

### 3. Quel est le parcours d'une modification, du `git push` jusqu'à l'application Calculator ?

| Étape | Outil |
|---|---|
| 1. Le développeur pousse un commit | Git / GitHub |
| 2. Jenkins détecte le commit (polling) et récupère le code | Jenkins |
| 3. Construction des images | Docker |
| 4. Publication des images | Docker Registry |
| 5. Application des manifestes | kubectl / API Kubernetes |
| 6. Kubernetes récupère les nouvelles images et remplace les pods (rolling update) | Kubernetes |
| 7. L'utilisateur accède à la nouvelle version via les Services | Calculator |
