# Signed Helm charts: PoC release pipeline to an OCI registry

This PoC publishes one chart (`newrelic-logging`) to an OCI registry (GHCR) and signs it. It lives in `.github/workflows/release-signed-oci.yml`. The production `release.yml`, `gh-pages` and `index.yaml` are not touched.

Baseline recorded by the workflow: 23 chart directories under `charts/` in this checkout (the challenge text says 24), 0 signed artifacts before the PoC.

## Why signing matters

Charts install RBAC, DaemonSets, webhooks and privileged agents, and they carry the license key. A tampered chart is a direct path to cluster compromise.

- **Integrity**: the consumer can prove the package is byte-identical to what CI produced.
- **Authenticity**: the consumer can prove who published it (a key, or this repo's workflow identity), not only who controls the hosting.
- **Hosting is not the trust root**: a leaked `K8S_AGENTS_BOT_TOKEN`, a rewritten release asset, a poisoned `gh-pages` branch or a compromised CDN mirror all serve valid HTTPS content. Signatures survive a compromised host.
- **Compliance**: SLSA, SSDF and OpenSSF Scorecard (`Signed-Releases`) expect verifiable provenance.
- **Auditability**: signature plus provenance tie each artifact to a commit, workflow run and builder.

## Threat model

| Threat | Without signing | With this PoC |
|---|---|---|
| Registry or release asset replaced after publication | Undetected | Digest no longer matches signature, `cosign verify` fails |
| Stolen bot token pushes a malicious chart | Looks legitimate | No valid signature for the workflow identity, verification fails |
| Chart built from a fork or another workflow | Looks legitimate | Certificate identity differs, verification fails |
| Chart modified in transit or on a mirror | Only HTTPS protects it | `helm verify` hash check fails |
| Compromise of the signing workflow itself | Not covered | Not covered. Mitigate with branch protection, tag rules and pinned actions |
| Compromise of Sigstore or GitHub OIDC | Not covered | Not covered. Rekor transparency log makes misuse detectable |

## What the workflow does

1. `publish`: `helm dependency build`, `helm lint`, `helm package --sign` (helm provenance with an ephemeral GPG key), `helm push` to `oci://ghcr.io/<owner>/charts` (uploads tgz and `.prov` in one manifest), captures the digest, then signs **the digest**:
   - `cosign sign` keyless (GitHub OIDC, recorded in Rekor).
   - `actions/attest-build-provenance` (SLSA provenance, stored in the registry).
   - Re-verifies in the same job.
2. `verify`: clean runner, no checkout, only public information. Runs `cosign verify`, `gh attestation verify` and `helm pull --verify`, and checks that the pulled digest is the signed one.
3. `negative`: each of these must fail, otherwise the job fails:
   - `cosign verify` with an unexpected signer identity.
   - `helm verify` on a tampered tgz with the original `.prov`.
   - `cosign verify` on a tampered chart pushed to the registry (unsigned digest).
   - `helm verify` with a different GPG key.

No long-lived private key exists. The GPG key is generated per run, deleted from the runner after packaging, and only its public half is published as the `gpg-public-key` artifact. Cosign keyless uses short-lived certificates.

## Consumer verification

Replace `<owner>`, `<version>` and `<digest>` (the run summary prints the digest).

```bash
REF=ghcr.io/<owner>/charts/newrelic-logging

# 1. Signature bound to the workflow identity (cosign keyless)
cosign verify "$REF@<digest>" \
  --certificate-identity "https://github.com/<owner>/helm-charts/.github/workflows/release-signed-oci.yml@refs/heads/<branch-or-tag-ref>" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com

# 2. SLSA build provenance
gh attestation verify "oci://$REF@<digest>" --owner <owner>

# 3. Helm provenance (needs the public key from the run artifacts)
helm pull "oci://$REF" --version <version> --verify --keyring pubring.gpg
```

Cosign version note: `sigstore/cosign-installer@v3` signs with cosign 2.x, which stores the signature as a legacy `sha256-<digest>.sig` tag. Cosign 3.x looks for the new bundle format by default and answers `no matching signatures exist`. With cosign 3.x add `--new-bundle-format=false --use-signed-timestamps=false` (verified locally with cosign v3.1.7). Moving the workflow to a cosign 3.x signer would remove the need for these flags.

For identities from tag runs, use `refs/tags/signed-chart-...` as the ref. A regex form (`--certificate-identity-regexp`) is also possible.

## Comparison of techniques

| Technique | Implemented | Pros | Cons |
|---|---|---|---|
| Helm provenance (GPG) | Yes, ephemeral key | Native `helm verify` and `helm install --verify`, works with HTTP repos and OCI | Key custody and distribution. An ephemeral key proves integrity but not identity unless the public key is published from a trusted channel. A persistent key means a long-lived secret in CI |
| Cosign keyless | Yes, main method | No long-lived keys, identity tied to repo and workflow, Rekor log | Needs Sigstore availability, verification is not part of `helm install`, consumers must run `cosign` |
| SLSA build provenance | Yes | Proves how, where and from which commit it was built | Complements a signature, does not replace it. Needs `gh` or `slsa-verifier` |
| Cosign with managed key | Documented only | Works air-gapped or with a private Sigstore | Rotation and custody are on us |
| Notation (Notary v2) | Documented only | Registry-native, X.509 trust stores, fits enterprise PKI | More setup, fewer Helm-focused docs, needs a CA or KMS plugin |

## Recommendation for the production repository

1. Publish charts to an OCI registry in addition to the current HTTP repo, and sign every digest with **cosign keyless** from the release workflow. Pin the verification identity to the release workflow and `master` or release tags.
2. Add **SLSA build provenance** in the same job for auditability.
3. Keep **helm provenance** only if a persistent GPG key can be managed in KMS and its public key is published on a trusted channel. It is the only option that works with `helm install --verify` and classic HTTP repos.
4. Evaluate **Notation** if customers need an enterprise PKI trust store.

## Follow-ups (out of scope)

- Admission enforcement (Kyverno, Sigstore policy-controller) for the chart image and chart artifacts.
- Migrating the remaining charts and changing `release.yml`.
- Production key custody decisions.
- Pinning third-party actions by commit SHA.

## Evidence

Fill in after running the workflow in the fork:

- Run URL: https://github.com/vjripoll/helm-charts/actions/runs/50265359887 (commit `c09b00f4`, all 3 jobs green)
- Pushed digest: `sha256:c4d6e3ff3bcdbc1184ed2ca9dcc53f736365fc8581a89f9057a2e7f84f8e2579`
- SLSA attestation: https://github.com/vjripoll/helm-charts/attestations/83368119
- `verify` job: cosign verify, `gh attestation verify` and `helm pull --verify` passed, and the pulled digest matched the signed one.
- `negative` job: wrong identity rejected, tampered chart rejected by `helm verify`, unsigned tampered artifact (`sha256:e0a66762...`) rejected by cosign, unknown GPG signer rejected.
