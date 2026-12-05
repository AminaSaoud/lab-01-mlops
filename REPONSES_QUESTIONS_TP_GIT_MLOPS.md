# Réponses aux questions --- TP Git MLOps CI/CD

## 1. Dépôt Git et organisation GitFlow

### 1.1. Quelle est la différence entre un dépôt local et un dépôt distant ?

Le dépôt local est la copie du projet enregistrée sur l'ordinateur du
développeur. Il contient les fichiers et l'historique Git sur lesquels
on travaille. Le dépôt distant est une copie hébergée sur un serveur,
par exemple GitHub. Il permet de partager le code, de sauvegarder le
travail et de collaborer avec d'autres développeurs.

### 1.2. Pourquoi créer `develop` plutôt que développer directement sur `main` ?

La branche `main` représente normalement la version stable du projet. La
branche `develop` sert à intégrer et tester les nouvelles
fonctionnalités avant leur livraison. Cette séparation évite
d'introduire directement dans la version stable du code qui est encore
en cours de développement.

### 1.3. Quel est le rôle de `git push -u origin develop` ?

Cette commande envoie la branche locale `develop` vers le dépôt distant
nommé `origin`. L'option `-u` configure également la branche distante
`origin/develop` comme branche de suivi. Lors des prochains échanges,
des commandes plus simples comme `git push` et `git pull` pourront être
utilisées sans préciser systématiquement la branche distante.

------------------------------------------------------------------------

## 2. Variables, secrets et environnements GitHub

### 2.1. Pourquoi `F1_GATE_THRESHOLD` est-il une variable ordinaire ?

`F1_GATE_THRESHOLD` contient un seuil de validation du modèle, par
exemple `0.70`. Cette valeur est un paramètre de configuration qui n'est
pas confidentiel. Elle peut donc être stockée dans les variables GitHub
Actions et être consultée ou modifiée sans exposer une information
sensible.

### 2.2. Pourquoi une clé d'accès SSH ou un token réel doit-il être stocké comme secret ?

Une clé SSH privée ou un token donne accès à un compte, un dépôt ou un
service. S'il est exposé dans le code ou dans les journaux du workflow,
une personne non autorisée pourrait l'utiliser. GitHub Secrets permet de
stocker ces informations de manière protégée et de les injecter dans les
workflows sans les écrire directement dans les fichiers.

### 2.3. Quelle différence existe-t-il entre une branche Git et un environnement de déploiement ?

Une branche Git est une ligne de développement dans l'historique du
code, par exemple `develop`, `main` ou `release/1.3.0`. Un environnement
de déploiement représente une cible dans laquelle l'application ou le
modèle est livré, par exemple `staging` ou `production`. Une branche
organise le code et son évolution, tandis qu'un environnement décrit
l'endroit et les conditions dans lesquels le résultat est déployé.

------------------------------------------------------------------------

## 3. Workflow GitHub Actions et livraison MLOps

### 3.1. Pourquoi faut-il se positionner sur `develop` avant de commiter le workflow ?

`develop` est la branche d'intégration des changements du projet. En y
ajoutant le workflow, on rend la configuration CI/CD disponible pour les
prochaines branches et les futures intégrations. Cela évite de modifier
directement `main`, qui doit rester la référence de la version stable.

### 3.2. Pourquoi le job `cd` n'est-il pas exécuté sur une branche `feature/*` ?

Une branche `feature/*` contient une fonctionnalité en cours de
développement et qui n'a pas encore été validée pour la livraison. Dans
le workflow du TP, la condition du job `cd` autorise son exécution
uniquement lors d'un push sur `main`. Le déploiement simulé est donc
réservé au code intégré dans la branche principale.

### 3.3. Quel est le rôle de `needs: ci` ?

`needs: ci` indique que le job concerné dépend du job `ci`. Il ne
démarre qu'après la réussite de CI. Si CI échoue, le job dépendant est
normalement ignoré, ce qui empêche de poursuivre la validation ou la
livraison avec un code qui n'a pas passé les contrôles initiaux.

### 3.4. Quelle différence existe-t-il entre le cache pip et les artefacts ML ?

Le cache pip conserve des paquets Python déjà téléchargés afin
d'accélérer les installations lors des exécutions suivantes. Les
artefacts ML sont les fichiers produits par le pipeline, comme le modèle
entraîné, les métadonnées et les rapports de métriques. Le cache sert
principalement à améliorer la vitesse du workflow, tandis que les
artefacts servent à conserver et transmettre les résultats d'une
exécution, notamment entre les jobs de validation et de déploiement.

### 3.5. Que se passe-t-il si le F1-score est inférieur au seuil de validation ?

Le script de Quality Gate compare le F1-score obtenu au seuil configuré
dans `F1_GATE_THRESHOLD`. Si le score est inférieur au seuil, le script
termine avec un code d'erreur et le job MLOps Validation échoue. Comme
le job `cd` dépend de la validation, le déploiement n'est pas exécuté.
Le modèle n'est donc pas livré par ce workflow.

### 3.6. Pourquoi le workflow applique-t-il davantage de contrôles sur `release/*` que sur `feature/*` ?

Une branche `feature/*` sert à développer et vérifier rapidement une
modification ; le workflow y exécute principalement les contrôles CI.
Une branche `release/*` prépare une version destinée à être intégrée
dans `main`. Elle doit donc passer des contrôles supplémentaires,
notamment l'exécution du pipeline DVC, l'entraînement et le Quality Gate
sur le F1-score. Ces vérifications réduisent le risque de livrer une
version de qualité insuffisante.

### 3.7. Pourquoi faut-il réintégrer les éventuelles corrections de release dans `develop` ?

Des corrections peuvent être apportées pendant la stabilisation d'une
release. Si elles restent uniquement dans la branche release ou dans
`main`, la branche `develop` risque de ne pas les contenir. La
réintégration permet de conserver un historique cohérent et d'éviter que
les mêmes problèmes réapparaissent dans les prochaines versions.

### 3.8. Comment ajouter une approbation manuelle avant une livraison en production ?

Il faut créer un environnement GitHub nommé `production`, puis
configurer ses règles de protection, notamment les réviseurs requis
(*Required reviewers*), si cette option est disponible pour le dépôt et
le plan utilisé. Le job de déploiement doit ensuite déclarer
`environment: production`. GitHub mettra alors le job en attente jusqu'à
l'approbation d'une personne autorisée. Les secrets et variables propres
à la production peuvent également être associés à cet environnement.

------------------------------------------------------------------------

## Conclusion

Ce laboratoire montre comment organiser le développement avec GitFlow et
automatiser les contrôles d'un projet MLOps avec GitHub Actions. Les
branches permettent de séparer le développement, l'intégration et la
préparation des versions. Le pipeline CI/CD vérifie le code, exécute le
pipeline DVC, contrôle la qualité du modèle à l'aide du F1-score et
autorise la livraison simulée uniquement lorsque les conditions prévues
sont satisfaites.
