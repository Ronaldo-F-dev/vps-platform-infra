# ADR-005 - Stratégie de secrets, identité machine et rotation

- Statut : proposé (la rotation en cluster reste à démontrer, voir Preuves)
- Date : 2026-12-08

## Contexte
Aucun secret ne doit être en clair dans un dépôt, une capture, un log ou un README, y compris les secrets de
démonstration. Le pipeline a besoin de peu de secrets ; le cluster n'en a, pour l'instant, aucun applicatif.

## Inventaire
| Secret | Où il vit | Usage | Rotation |
|---|---|---|---|
| `GITHUB_TOKEN` | généré par GitHub à chaque run | publier dans GHCR | automatique (durée du job) |
| Identité de signature Cosign | jeton OIDC GitHub, certificat éphémère Sigstore | signer les images | aucune clé à gérer |
| `CONFIG_REPO_TOKEN` | secret GitHub du dépôt applicatif | PR de configuration | PAT fin, expire (90 jours), remplacé sans modifier le code |
| Mot de passe admin Argo CD initial | secret Kubernetes généré | première connexion | changé à la première connexion |
| Clés SSH d'administration | poste de l'administrateur | accès au VPS | selon `admin-access.md` |

## Décision
1. **Minimum nécessaire** : un secret GitHub par besoin, à portée de dépôt, jamais au niveau de l'organisation.
2. **OIDC plutôt que secret stocké** chaque fois que c'est possible : signature d'image sans clé, publication
   GHCR par `GITHUB_TOKEN`. Une clé qui n'existe pas ne peut pas fuiter.
3. **Aucun kubeconfig dans GitHub** (ADR-004). Argo CD tire ; la CI ne déploie pas.
4. **Remplacer `CONFIG_REPO_TOKEN`** par une GitHub App (jeton d'installation de 1 h) si le nombre de dépôts
   ou le besoin d'audit augmente. Un PAT fin à expiration est le compromis retenu pour un VPS unique.
5. **Secrets applicatifs dans le cluster** : pas de généralisation avant un lab External Secrets / Vault sur k3d.
   Tant que le lab n'est pas fait, l'application de démonstration n'utilise aucun secret.
6. **Secret de démonstration = vrai secret** : jamais dans Git, une capture, un log ni un README. Les captures
   sont relues avant d'être commitées dans `docs/evidence/`.
7. Les secrets Kubernetes sont chiffrés au repos dans le datastore (ADR-002) ; ils ne sont pas pour autant
   sûrs dans Git : un `Secret` ne se commite jamais, même en base64 (contrôlé par `check-prod-manifests.sh`).

## Alternatives écartées
- Vault permanent : trop coûteux en mémoire pour 11 Go sans besoin démontré ; lab seulement.
- SOPS / Sealed Secrets : valables, à comparer dans le lab avant de choisir.
- Clé Cosign stockée en secret GitHub : un secret de plus à protéger et à faire tourner.

## Conséquences
- Le pipeline ne fonctionne plus si `CONFIG_REPO_TOKEN` expire : date d'expiration notée, procédure dans
  `projet3-guide.md`.
- La sécurité de la signature repose sur la protection de la branche `main` et du workflow `ci.yml`.

## Preuves
- À compléter : rotation de `CONFIG_REPO_TOKEN` sans modification du dépôt (nouveau jeton, run relancé, PR ouverte).
- À compléter après le lab : rotation d'un secret de test dans le cluster, sans redéploiement manuel non tracé.
