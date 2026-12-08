# Projet 3 : guide d'ensemble

## Les trois dépôts et qui fait quoi
| Dépôt | Contenu | Qui le modifie |
|---|---|---|
| `vps-platform-infra` | Hôte (Ansible), K3s, ADR, runbooks, journal de tests | l'administrateur |
| `vps-platform-gitops` | Manifests Kubernetes, Applications Argo CD | l'administrateur, et la CI par pull request |
| `demo-service-platform` | Code de l'application, tests, images, CI | les développeurs |

Séparer le code de la configuration est une décision (ADR-004) : la CI ne peut pas changer l'infrastructure
sans qu'une pull request soit relue.

## Le chemin d'une modification
1. Un commit sur `demo-service-platform` lance les tests, puis construit et publie les images dans GHCR.
2. La CI ouvre une PR sur `vps-platform-gitops` (tag + digest, overlay dev).
3. Le merge est vu par Argo CD, qui synchronise le cluster. Staging et prod se promeuvent par PR ; prod
   demande en plus une synchronisation manuelle.
Détails : `vps-platform-gitops/docs/argocd.md` et `docs/promotion-guide.md`.

## Mise en place unique (déjà faite ou à faire)
| Étape | État |
|---|---|
| Dépôt applicatif, tests, CI | fait |
| Images publiques dans GHCR | fait (visibilité changée à la main : l'API GitHub ne le permet pas) |
| Jeton `CONFIG_REPO_TOKEN` | fait |
| Installation d'Argo CD sur K3s | à faire (VPS éteint) |

### Renouveler `CONFIG_REPO_TOKEN`
1. https://github.com/settings/personal-access-tokens/new : un jeton fin, dépôt `vps-platform-gitops`
   uniquement, permissions Contents et Pull requests en lecture/écriture, expiration 90 jours.
2. `gh secret set CONFIG_REPO_TOKEN --repo Ronaldo-F-dev/demo-service-platform`, coller la valeur.
Ne jamais le coller dans un fichier, un commit ou une conversation.

## Ordre d'exécution quand le VPS est rallumé
1. Terminer les Projets 1 et 2 (`runbook-rebuild.md`, `k3s-runbook.md`), consigner les preuves.
2. `vps-platform-gitops/docs/bootstrap.md`, étape 4 : Argo CD puis l'application racine.
3. Vérifier que les 10 Applications sont `Synced` / `Healthy` (prod reste `OutOfSync` tant que non synchronisée).
4. Exécuter les tests du Projet 3 de `test-log.md` : dérive, promotion, rollback.
5. Enregistrer la démo : commit, CI, dev, staging, rollback.

## Ce qu'il faut savoir expliquer en entretien
- Pourquoi la CI ne déploie pas (surface de secrets, historique, modèle pull).
- Pourquoi tag **et** digest (immuabilité, traçabilité).
- Ce que `selfHeal` corrige et pourquoi prod est volontairement manuel.
- Les limites : un seul VPS, pas de HA, Redis sans persistance, namespaces sans isolation d'infrastructure.
