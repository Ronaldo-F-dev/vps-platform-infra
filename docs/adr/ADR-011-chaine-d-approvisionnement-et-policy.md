# ADR-011 - Chaîne d'approvisionnement : scan, SBOM, signature et politiques d'admission

- Statut : proposé (blocage à décider après lecture des rapports d'audit)
- Date : 2026-12-08

## Contexte
Le Projet 4 ajoute des contrôles graduels de la source au cluster, avec des exceptions traçables. Un scan réussi
ne prouve pas la sécurité : les contrôles réduisent le risque et laissent une trace d'audit.

## Décision
**Contrôles CI (demo-service-platform)**
- `bandit` (code) et `pip-audit` (dépendances) : bloquants. `pip-audit` a déjà trouvé deux CVE dans Flask 3.1.0,
  corrigées par la montée en 3.1.3.
- Checkov : **audit**, sans blocage. Dockerfiles et manifestes Kubernetes ; sur le dépôt infra, secrets en clair et workflows (Checkov n'a pas de cadre Ansible).
- Trivy sur chaque image publiée, par digest : bloquant sur CRITICAL corrigeable (`ignore-unfixed`), exceptions
  uniquement dans `.trivyignore` avec motif, propriétaire et expiration.
- Syft : SBOM au format SPDX JSON pour chaque image, conservé comme artefact du run et attaché à l'image
  comme attestation Cosign.
- Cosign **keyless** : signature de chaque image par son digest, identité = workflow `ci.yml` sur `main`
  (jeton OIDC GitHub, certificat éphémère Sigstore, entrée dans le journal de transparence Rekor).
- La promotion (`propose-release`) dépend de la réussite de ces contrôles.

**Modèle de confiance**
On fait confiance à l'identité `https://github.com/Ronaldo-F-dev/demo-service-platform/.github/workflows/ci.yml@refs/heads/main`
émise par `https://token.actions.githubusercontent.com`. Aucune clé privée n'est stockée. Limite : quiconque peut
modifier `ci.yml` sur `main` peut produire des images « valides » : protection de branche et relecture requises.

**Politiques d'admission (Kyverno)**
- Kyverno v1.20 (chart 3.10.0). Cette version n'exécute plus les anciennes `ClusterPolicy` : les politiques
  utilisent `ValidatingPolicy` et `ImageValidatingPolicy` (`policies.kyverno.io/v1`).
- Cinq politiques, toutes en **Audit** au départ : signature des images, registres autorisés, non-root,
  requests/limits sur les Deployments, étiquettes obligatoires.
- Passage en blocage progressif : d'abord staging, puis prod, politique par politique, après lecture des rapports
  et création des exceptions nécessaires.
- Cosign est épinglé en v2.6.6 (et non 3.x) pour rester sur le format de signature que Kyverno sait vérifier.

## Alternatives écartées
- Blocage immédiat : risque de casser des déploiements légitimes avant d'avoir compris les faux positifs.
- Gatekeeper / OPA : équivalent ; Kyverno retenu pour des politiques en YAML/CEL et la vérification Cosign native.
- SonarQube, Harbor : trop gourmands en RAM pour un VPS unique ; labs seulement.

## Conséquences
- Kyverno consomme de la mémoire en permanence (limites cumulées ~512 Mi) : à mesurer au Projet 5.
- Le scan de fond (`backgroundController`) est désactivé : les ressources déjà présentes ne sont pas rescannées.
- Si le webhook de Kyverno est indisponible, la politique d'échec détermine si l'admission est bloquée :
  à tester avant le passage en blocage.

## Preuves
- Run CI : trois contrôles verts, SBOM et rapports Trivy en artefacts, signatures et attestations créées (2026-12-08).
- À compléter sur le cluster : rapports d'audit Kyverno, image non signée signalée puis refusée, manifeste sans
  limites refusé.
