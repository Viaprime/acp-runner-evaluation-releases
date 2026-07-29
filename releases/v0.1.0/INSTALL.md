# ACP Runner Self-Serve Evaluation v0.1.0

This public validation release supports a bounded, local, offline, no-call evaluation using synthetic and internal evidence. It does not authorize hosted runtime, live repository mutation, customer-data intake, payment collection, production use, or network telemetry.

## Acquire and verify

1. Download these four assets from the exact `v0.1.0` release:
   - `acp-runner-self-serve-evaluation-v0.1.0-374ede49801a32ffb50cfa48f431585e1963ec5307771fe22b0502eeb5bde8be.zip`
   - `SHA256SUMS`
   - `release-manifest.json`
   - `INSTALL.md`
2. In the download directory, run `sha256sum -c SHA256SUMS`.
3. Extract the ZIP into a fresh local directory.
4. Run `python3 bin/validate-release` from the extracted directory.

The complete archive SHA-256 is:

```text
374ede49801a32ffb50cfa48f431585e1963ec5307771fe22b0502eeb5bde8be
```

## Evaluate

Open `viewer/index.html` locally and follow `docs/EVALUATION.md` and `runbook/operator-demo-runbook.md`.

The included activation recorder/exporter accepts explicit, synthetic caller input. Do not include secrets, credentials, customer data, repository URLs, or production paths.

No founder contact, human call, login, credentials, production repository, or bespoke configuration is required.

## Safe removal

Delete the extracted package and any caller-created activation journal/export directory. Removal does not contact a service or mutate a repository.

The archive's embedded `LICENSE-NOTICE.md` remains authoritative and grants no license or other rights.
