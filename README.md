# Static Expo OTA publish workflow

This repository contains the reusable GitHub workflow and its bundled Node 24 publisher that validate, sign, and publish an approved Expo export as a static `multipart/mixed` manifest and immutable assets in one R2 bucket. The publisher does not build the app, serve HTTP requests, or select a native runtime.

The workflow checks out `byulmaru/expo-ota` at `refs/heads/main` into a separate `.publisher` directory before running the tracked bundle. That checkout requires this repository to be public; it is currently private, and the visibility change is a separate audited operation. Public visibility makes the workflow callable by anyone but does not grant publishing credentials: the job skips callers whose `github.repository_owner_id` is not `29172280`, and Vault trust remains the hard credential boundary.

The legacy Expo OTA Worker deployment was deleted on 2026-09-09; its custom domain is detached and no `/v1/...` path is active. Recovery would require an explicit redeploy from Git history and is not automatic. This README records the static endpoint's configured routing/header state, not full static-host validation or device-application proof.

As of 2026-09-09, the R2 custom domain `expo-ota.byulmaru.co` is configured/enabled and DNS is R2-proxied. UI configuration shows manifest cache bypass active. An independent edge check verified TLS, static routing, and manifest-only `expo-protocol-version: 1` / `expo-sfv-version: 0` headers; the empty R2 bucket (0 B) correctly returned an HTML 404 with `cf-cache-status: DYNAMIC`, which does not prove positive manifest cache behavior. No real release has returned HTTP 200 or produced signature, asset, or device-application proof.

The workflow must receive an already-built, approved export from the calling repository. The calling workflow owns the approved commit and any environment approval; within each caller repository, the reusable publisher workflow serializes publishes for the `(project, platform, channel, runtimeVersion)` tuple. Separate caller repositories are not coordinated by this concurrency group and should use distinct `project` namespaces for independent publication streams. The publisher source is trusted from this repository's reviewed `main` ref, not from the caller's commit.

## Static object paths and response contract

- `GET /releases/{project}/{platform}/{channel}/{runtime}/manifest.json`
- `GET /releases/{project}/assets/launch/{lowercase-sha256-hex}` for the launch bundle
- `GET /releases/{project}/assets/{lowercase-sha256-hex}.{normalized-extension}` for regular assets

The publisher writes these prospective static objects directly to R2. Serving them requires the configured public host. The route tuple maps directly to these keys:

```text
releases/{project}/{platform}/{channel}/{runtime}/manifest.json
releases/{project}/assets/launch/{lowercase-sha256-hex}
releases/{project}/assets/{lowercase-sha256-hex}.{normalized-extension}
```

`project`, `platform`, `channel`, and `runtime` identify the fixed manifest URL. Asset objects are scoped only to `project`; the same bytes with the same normalized regular extension or the launch role have one key and URL across every platform, channel, runtime version, and update ID in that project. The publisher validates `runtime` as a non-empty raw URL path segment containing only RFC 3986 unreserved characters (`A-Z`, `a-z`, `0-9`, `-`, `.`, `_`, `~`) and rejects values ending with `.`, while URL path segments are percent-encoded and R2 keys retain their exact input values.

The manifest object has a `multipart/mixed; boundary=...` content type. Its first part is the JSON manifest:

```text
Content-Disposition: form-data; name="manifest"
Content-Type: application/json
expo-signature: sig="<base64>", keyid="main", alg="rsa-v1_5-sha256"
```

The `expo-signature` value signs exactly the JSON bytes in that part. The signature is not duplicated in custom object metadata. Asset objects use project-scoped content-addressed keys: launch bundles use the reserved role path `releases/{project}/assets/launch/{sha256}`, and regular assets use `releases/{project}/assets/{sha256}.{normalized-extension}`. They are served with `public, max-age=31536000, immutable`; the manifest uses `private, no-store`. Regular extensions are lowercased for object identity and URL construction. Identical bytes with the same normalized extension or launch role are deduplicated across every platform, channel, runtime version, and update ID within one project; this identity does not merge different media-type aliases. `If-None-Match: *` keeps an existing immutable object from being uploaded again. The publisher does not automatically list or delete assets.

Publisher storage is uncompressed: manifest and asset objects must be written without `content-encoding` (an explicit `identity` value is accepted). Every `PutObject` includes the object's SHA-256 digest in the standard base64 `ChecksumSHA256` field so R2 validates the bytes during the write; the publisher does not read objects back after uploading.

Before a device can consume a static manifest URL, the public host/CDN must route the exact encoded host/path to the matching R2 object and return these top-level response headers:

```text
expo-protocol-version: 1
expo-sfv-version: 0
```

It must preserve the manifest `Content-Type` and multipart bytes, avoid content encoding transformations, and bypass or revalidate caching for the fixed manifest path. Asset paths may use immutable CDN caching. The publisher writes the R2 object headers needed for storage, but configuring the public host, response headers, TLS, and cache behavior is an external deployment prerequisite.

The static endpoint is fixed to one project, platform, channel, and runtime tuple and must be consumed by a host that supports the Expo `multipart/mixed` response structure. It does not perform dynamic request-header negotiation or per-request signing-key selection.

## Publishing and asset retention contract

Publisher CI owns the release proof: it validates the export, hashes every asset, signs the exact JSON bytes embedded in the multipart body, and uploads every object with a SHA-256 checksum that R2 validates during the write. It uploads immutable project-scoped assets before replacing the fixed tuple manifest and does not purge an external CDN cache. The publisher needs only the R2 object-write permissions required for these uploads; it does not perform list/delete cleanup.

The channel is part of the manifest URL in this contract. It must be a non-empty safe path segment containing only letters, numbers, dots, underscores, or hyphens, except for `.` and `..`; `dev`, `prod`, `staging`, and `production` are example values. Publishing to a channel therefore requires the publisher to produce a manifest and signature that match the destination tuple, while its asset references may reuse the same project-scoped global URLs.

Rollback should republish known-good assets in a new multipart manifest with a new UUID and a strictly later `createdAt`, sign the exact JSON part bytes, and overwrite the fixed tuple object. The shared global asset objects remain available for any manifest that references them. Copying older bytes only changes what the static host serves; an older `createdAt` does not force clients that already applied a newer update to downgrade.

Existing tuple-local release objects from the previous layout and legacy flat `assets/{sha256}` objects are outside publisher scope. After every desired tuple has been republished so its manifest references the new project-scoped URLs, they may be removed as a one-time external/manual migration. The weekly `.github/workflows/prune.yml` deletes old launch bundles that no manifest references. Unreferenced regular assets remain until separately approved external cleanup. See the [Expo asset response contract](https://docs.expo.dev/technical-specs/expo-updates-1/#asset-response).

## Reusable Vault publisher workflow

Application repositories should call the reusable workflow after exporting and uploading the approved export artifact. The caller passes the artifact name, release tuple, and its `signing_private_key` workflow secret. The workflow downloads the caller artifact, joins the existing private Tailnet, authenticates to Vault with GitHub OIDC, reads only the R2 credential object from `secret/data/expo-ota/r2`, maps the canonical service variables into the publisher's required inputs, and runs the checked-out Node 24 bundle with the caller-provided signing key.

The caller must have the non-secret Tailscale variables `TAILSCALE_AUDIENCE` and `TAILSCALE_OAUTH_CLIENT_ID`, plus `EXPO_OTA_PUBLIC_BASE_URL`, `EXPO_OTA_R2_BUCKET`, and `CLOUDFLARE_ACCOUNT_ID`, available from its repository or organization configuration. The reusable workflow uses Byulmaru OpenBao for the R2 credentials and uses the same address as the GitHub OIDC audience. The workflow does not rely on variables from this repository's private configuration.

The existing R2 `expo-ota-publish` role and policy are present in Kubernetes `main` after PR #98. The role at the `github-actions` JWT mount is bound to `repository_owner_id=29172280` and the exact `job_workflow_ref` `byulmaru/expo-ota/.github/workflows/publish.yml@refs/heads/main`, allowing approved callers across the `byulmaru` organization while keeping the publisher workflow pinned to this repository and ref. Its policy retains read access to the dedicated KV v2 API path `secret/data/expo-ota/r2`; signing-key access belongs to each caller's own protected workflow and is passed to this reusable workflow through the required `signing_private_key` secret. Public repository visibility and workflow callability do not bypass either credential boundary.

```yaml
jobs:
  publish-ota:
    needs: export
    permissions:
      actions: read
      contents: read
      id-token: write
    uses: byulmaru/expo-ota/.github/workflows/publish.yml@refs/heads/main
    with:
      artifact_name: expo-ota-export
      project: kosmo-native
      platform: ios
      channel: prod
      runtime_version: '1.0.0'
      expo_client_path: expo-client.json
    secrets:
      signing_private_key: ${{ secrets.EXPO_OTA_SIGNING_PRIVATE_KEY }}
```

The artifact named by `artifact_name` must contain the export directory contents with `metadata.json` at its root. If `expo_client_path` is provided, that path must also identify a public Expo config JSON object inside the artifact. The caller remains responsible for producing that artifact from the approved source. The reusable workflow reads the shared R2 credentials from Vault on its runner at publish time and receives the caller's signing key through `secrets.signing_private_key`.

## Publisher workflow inputs and outputs

The reusable workflow is the supported publishing entrypoint. The caller should export the app at the approved commit, retain the complete export directory as the workflow artifact, apply any required GitHub environment approval, and serialize publishes for the same `(project, platform, channel, runtimeVersion)` tuple before calling the workflow. The workflow owner guard accepts only repositories with `repository_owner_id=29172280`; Vault remains the source of R2 credentials, while the caller owns retrieval and handoff of its signing secret.

`platform` accepts `ios` or `android`; `channel` is a required non-empty safe path segment containing only letters, numbers, dots, underscores, or hyphens, except for `.` and `..`; `dev`, `prod`, `staging`, and `production` are example values. `runtime-version` is an opaque Expo compatibility identifier: it must use only RFC 3986 unreserved characters and must not end with `.`, but it has no required length or hash format. `project` is a required URL and R2 namespace such as `kosmo-native` and may contain only letters, numbers, dots, underscores, and hyphens. `keyid` is optional and defaults to `main`; it uses the same safe segment characters. The caller's concurrency key must include `project` along with `platform`, `channel`, and `runtime-version`.

### Inputs and outputs

The workflow inputs are `artifact_name`, `project`, `platform`, `channel`, `runtime_version`, `expo_client_path`, and `keyid`; `runtime_version` is required, `expo_client_path` is optional, and `keyid` is optional. `expo_client_path` is resolved relative to the export artifact root and defaults to omitted. The required `signing_private_key` workflow secret is passed by the caller and maps to the publisher's signing input. The workflow maps `EXPO_OTA_PUBLIC_BASE_URL`, `EXPO_OTA_R2_BUCKET`, and `CLOUDFLARE_ACCOUNT_ID` into the publisher's required service inputs, while Vault supplies only the R2 access key ID and secret access key. The reusable workflow checks out and executes the tracked Node 24 publisher bundle directly. The R2 access key ID, secret access key, and signing key are publishing credentials; callers must never commit them. `keyid` is fixed when the manifest is published and is not combined with `runtime_version` for secret storage.

Each caller must bundle the public certificate matching the `keyid` used for its signing key. Certificate lifecycle and rotation remain caller-owned.

The publisher writes `update-id` (the UUID in the published manifest) and `manifest-url` (the public URL for the fixed tuple manifest) for its run step. The reusable workflow exposes these as the caller-visible `update_id` and `manifest_url` outputs, and writes the same values with the project, platform, channel, and runtime version to the GitHub Actions job summary. A caller can consume them through `needs.<publish-job>.outputs.update_id` and `needs.<publish-job>.outputs.manifest_url` without requesting the manifest again. A successful run means the export was validated, its JSON manifest part was signed, assets were uploaded with SHA-256 checksums, and the fixed multipart manifest object was written; the publisher does not read objects back after uploading. It does not mean that a native binary was built, the static host is live, or a device has applied the update.

The generated manifest deliberately uses `metadata: {}`. For backward compatibility, `extra` remains `{}` when `expo_client_path` is omitted. When that optional workflow input (or the equivalent Action input `expo-client-path`) is provided, the publisher validates the referenced file as a JSON object and copies its full contents to `extra.expoClient` before signing the manifest. This config is public release data, not a place for secrets; callers that depend on `Constants.expoConfig` should explicitly pass the approved public config file.

The manifest URL uses the supplied `public-base-url` followed by the exact encoded `releases/{project}/{platform}/{channel}/{runtime}/manifest.json` key. Launch and regular asset URLs use the same supplied origin followed by their exact encoded `releases/{project}/assets/launch/{sha256}` or `releases/{project}/assets/{sha256}.{normalized-extension}` key. The publisher writes to the supplied `r2-bucket` and writes immutable assets with `public, max-age=31536000, immutable` plus the static multipart manifest with `private, no-store`.

### Export artifact contract

The artifact named by `artifact_name` must contain the root of an approved Expo CLI export, not a source checkout and not a fresh build request. The workflow downloads it to `.artifacts/expo-export`; that directory must contain the Expo export `metadata.json` in the v0 Metro shape and every file referenced by that metadata:

```text
.artifacts/expo-export/
├── metadata.json
├── <bundle path from metadata.json>
├── assets/
│   └── <asset files referenced by metadata.json>
└── <optional file identified by expo_client_path>
```

The metadata inventory has `version: 0`, `bundler: "metro"`, and a platform entry under `fileMetadata` containing one `bundle` path and `assets` entries with `path` and `ext`. Paths must stay inside `.artifacts/expo-export`, resolve to regular files, and be present exactly as referenced. When `expo_client_path` is provided, it must point to a regular file inside the same root; the publisher rejects missing, malformed, or non-object JSON before any R2 write. Each Expo asset filename is an opaque Expo-provided `key` identifier and is preserved as the manifest asset `key`; it is separate from the lowercase hexadecimal SHA-256 R2 object key and its normalized extension or launch role. The publisher computes SHA-256 for R2 checksums and signed manifest `hash` values, which use standard base64 and base64url encodings respectively. The launch asset uses its SHA-256 hexadecimal bundle key in the manifest and the reserved `launch` object path. Do not pre-compress files; this publisher stores manifest and assets without `content-encoding`.

Build and approval remain caller-owned. For example, the calling workflow can run `expo export --platform ios --output-dir .artifacts/expo-export` and upload that directory as an artifact in an earlier job, then the reusable workflow downloads it in the protected publish job before running the trusted bundle. The export must come from the same approved source and release metadata that the workflow records; the publisher does not rebuild or silently replace it.

## Development

```sh
CI=true pnpm install --frozen-lockfile
CI=true pnpm check:action
CI=true pnpm test:action
CI=true pnpm build:action
```

`pnpm test:action` covers the publisher tests, and `pnpm check:action` type-checks its Node 24 source. `pnpm build:action` creates the packaged Node 24 publisher entrypoint at `action/dist/index.cjs`; the reusable workflow checks out and runs this tracked bundle. Publishing still requires the caller's explicit workflow invocation, protected secrets, static-host configuration, and release approval; local development commands do not deploy a Worker or publish a release.
