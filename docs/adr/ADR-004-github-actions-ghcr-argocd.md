# ADR-004 - Modèle GitHub Actions / GHCR / Argo CD et séparation des responsabilités

- Statut : proposé (à confirmer par la démo du Projet 3)
- Date : 2026-12-08

## Contexte
Le Projet 3 doit faire passer une modification applicative de GitHub à K3s sans donner à la CI un accès
administrateur au cluster. Hôte unique de ~11 Go de RAM : chaque composant permanent doit être justifié.

## Décision
- Deux dépôts distincts : `demo-service-platform` (code, tests, Dockerfiles, CI) et `vps-platform-gitops`
  (manifests et Applications Argo CD). La CI ne pilote jamais directement l'infrastructure.
- GitHub Actions teste, construit, publie l'image dans GHCR et ouvre une pull request de configuration sur
  `vps-platform-gitops` avec le nouveau tag et le digest.
- Argo CD tourne dans le cluster (modèle pull). Aucun kubeconfig n'est stocké dans GitHub.
- L'image est un artefact immuable : tag de version + digest, jamais `latest` seul.
- Promotion : dev automatique, staging par pull request, prod par pull request puis synchronisation manuelle.
- Rollback : `git revert` de la promotion, puis synchronisation. Jamais d'édition manuelle du cluster.
- Argo CD v3.6.4 (chart `argo-cd` 10.20.6), sans Dex, sans notifications, sans ApplicationSet :
  composants non justifiés à ce stade.
- Le droit d'Argo CD sur le cluster est borné par un `AppProject` : un dépôt, quatre namespaces.

## Alternatives écartées
- Déploiement par la CI (`kubectl apply` avec kubeconfig en secret GitHub) : surface de secrets inutile.
- Flux CD : équivalent fonctionnel ; Argo CD retenu pour son interface qui rend la démonstration lisible.
- Un seul dépôt pour code et configuration : la CI pourrait modifier la configuration sans relecture.

## Conséquences
- Argo CD consomme de la mémoire en permanence (limites cumulées ~770 Mi) ; à mesurer en Projet 5.
- Si le dépôt de configuration est privé, un secret d'accès existe dans le cluster (voir ADR-005).
- La CI a besoin d'un jeton limité à l'ouverture de pull requests sur le dépôt de configuration.
- Une panne d'Argo CD n'arrête pas les applications déjà déployées, elle arrête seulement les synchronisations.

## Preuves
- À compléter : dérive corrigée par Argo CD, rollback de prod par Git, consommation mesurée.
