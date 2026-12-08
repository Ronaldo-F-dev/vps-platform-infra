# Journal des tests du Projet 1

Règle : on ne coche que ce qui a été exécuté. Les lignes « À exécuter » le seront avec
`ansible-playbook playbooks/verify.yml -K` quand le serveur est joignable.

| Test | Résultat attendu | Statut | Date / preuve |
|---|---|---|---|
| SSH : root refusé, mot de passe refusé | `permitrootlogin no`, `passwordauthentication no` | Constaté lors de l'application du rôle (historique Git, `admin-access.md`) ; à reconfirmer par `verify.yml` | 2026-10-09 |
| sudo exige un mot de passe | invite de mot de passe | Vérifié (`admin-access.md`) | 2026-10-09 |
| UFW actif, entrée refusée par défaut, 22/80/443 | `ufw status numbered` | Vérifié (`ports-matrix.md`) | 2026-10-07 |
| Playbook idempotent (`idempotence-demo.yml`) | 2e lancement `changed=0` | Playbook présent ; sortie `changed=0` non archivée, à relancer | À exécuter |
| Mises à jour auto activées, sans reboot automatique | `Automatic-Reboot "false"` | Rôle appliqué ; à reconfirmer par `verify.yml` | À exécuter |
| fail2ban actif (jail sshd) | `fail2ban-client status sshd` | Rôle écrit, **pas encore appliqué** | À exécuter |
| Journaux persistants + healthcheck | timer actif, `journalctl -t host-healthcheck` | Rôle écrit, **pas encore appliqué** | À exécuter |
| `site.yml` rejoué avec les nouveaux rôles | 1er lancement : changes ; 2e : `changed=0` | **Pas encore appliqué** (VPS injoignable le 2026-10-22 : timeout port 22, cf. KI-001) | À exécuter |
| Syntaxe de `site.yml`, `verify.yml`, `backup-config.yml` | `--syntax-check` OK | OK | 2026-10-22 |
| Test de reconstruction sur un VPS neuf | socle reproduit | Non réalisé (pas de second serveur) | Écart assumé |
| Snapshot de départ | image restaurable | Impossible (contrainte formation) | Écart assumé, voir ADR-010 |

# Journal des tests du Projet 2

Écrit sans accès au VPS (injoignable). Aucune ligne n'est cochée : tout reste à exécuter.

| Test | Résultat attendu | Statut | Date / preuve |
|---|---|---|---|
| Syntaxe de `platform.yml`, `k3s-verify.yml`, `k3s-backup.yml` | `--syntax-check` OK | OK | 2026-12-08 |
| Manifests du dépôt GitOps construits hors cluster (`scripts/validate.sh`) | 7 kustomizations `OK` | OK | 2026-12-08 |
| Installation K3s + 2e passage | 1er : changes ; 2e : `changed=0` | Écrit, **pas appliqué** | À exécuter |
| Santé du cluster | `k3s-verify.yml` sans assertion en échec | À exécuter | |
| Aucun port inattendu depuis Internet | scan externe : 22, 80, 443 seulement | À exécuter | |
| Application minimale en HTTPS dans dev, staging, prod | `curl -I https://whoami.<env>.<base>` -> 200 | À exécuter | |
| Charge au-dessus du quota refusée | `scripts/test-quota.sh` : « exceeded quota » | À exécuter | |
| Compte de service sans accès inter-namespace | `scripts/verify-rbac.sh` sans échec | À exécuter | |
| NetworkPolicy effective (ADR-003) | `scripts/test-networkpolicy.sh` : dev -> prod bloqué | À exécuter | |
| Sauvegarde à froid du datastore | archive récupérée dans `backups/` | À exécuter | |

# Journal des tests du Projet 3

Écrit sans accès au VPS (éteint). Aucune ligne n'est cochée sauf la validation hors cluster.

| Test | Résultat attendu | Statut | Date / preuve |
|---|---|---|---|
| Applications Argo CD construites hors cluster (`scripts/validate.sh`) | 7 Applications, kustomize `OK` | OK | 2026-12-08 |
| Tests unitaires de l'application (`pytest api worker`) | 13 + 4 tests verts | OK (Python 3.15, fakeredis) | 2026-12-08 |
| Overlays demo construits hors cluster (`scripts/validate.sh`) | 3 overlays `OK`, 10 Applications | OK | 2026-12-08 |
| Images Docker construites (`docker compose build`) | 2 images non-root | À exécuter (Docker arrêté) | |
| Installation d'Argo CD et application racine | 7 Applications `Synced` / `Healthy` | À exécuter | |
| Dérive volontaire sur dev corrigée par Argo CD (`selfHeal`) | ressource restaurée sans action manuelle | À exécuter | |
| Promotion dev -> staging par pull request | staging `Synced` après merge | À exécuter | |
| Prod synchronisée seulement après validation explicite | prod `OutOfSync` jusqu'au clic | À exécuter | |
| Rollback de prod par `git revert` | version précédente, aucun `kubectl edit` | À exécuter | |
| Aucun secret ni image non traçable dans les manifests prod | contrôle de l'overlay prod | À exécuter | |
| CI : tests, build, publication GHCR, échec clair si tests KO | traces GitHub Actions | À exécuter | |

# Journal des tests du Projet 4

Les contrôles CI ont tourné en réel sur GitHub (2026-12-08). Les politiques Kyverno n'ont pas été appliquées (VPS éteint).

| Test | Résultat attendu | Statut | Date / preuve |
|---|---|---|---|
| `pip-audit` sur les dépendances | aucune CVE connue | OK après montée de Flask 3.1.0 -> 3.1.3 (2 CVE corrigées) | 2026-12-08 |
| `bandit` sur le code applicatif | aucun défaut medium+ | OK | 2026-12-08 |
| Trivy sur les images (CRITICAL corrigeables) | pas de CVE bloquante | OK, rapports en artefact | 2026-12-08, run CI `sha-0073167` |
| SBOM SPDX par image | artefact + attestation | OK (artefacts `sbom-*`) | 2026-12-08 |
| Signature Cosign keyless par digest | entrée Rekor créée | OK dans les logs du run ; vérification externe `cosign verify` non faite | 2026-12-08 |
| Checkov (Dockerfiles, manifestes, secrets, workflows) | rapport en audit | OK : 51 échecs triés sur les manifestes (voir `checkov-triage.md`), 0 sur infra | 2026-12-08 |
| Politiques Kyverno validées contre le schéma des CRD du chart | structure valide | OK (5 politiques) ; expressions CEL non évaluées | 2026-12-08 |
| Image non signée ou registre non autorisé signalé en audit | rapport Kyverno | À exécuter | |
| Même cas bloqué en prod avec `Deny` | admission refusée | À exécuter | |
| Manifeste sans limites refusé | admission refusée | À exécuter | |
| SBOM : retrouver un composant dans une image donnée | `jq` retrouve flask 3.1.3 | À exécuter | |
| Rotation de `CONFIG_REPO_TOKEN` sans modifier le dépôt | nouvelle PR après rotation | À exécuter | |
