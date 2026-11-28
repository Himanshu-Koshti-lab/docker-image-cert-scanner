# docker-image-cert-scanner

A GitHub Actions workflow that pulls a Docker image, finds every certificate file inside it, and reports the certificates whose **subject or issuer** contains a given name.

## Workflow: `cert-scan.yml` — Scan Docker image for certificates

File: [`.github/workflows/cert-scan.yml`](.github/workflows/cert-scan.yml) · Trigger: manual (`workflow_dispatch`)

### Inputs

| Input | Required | Description |
|---|---|---|
| `image_name` | yes | Image reference: `nginx`, `nginx:1.27`, `ghcr.io/org/app:1.0`, `localhost:5000/app`, or `nginx@sha256:…` |
| `image_version` | no | Tag to add when `image_name` has none. Defaults to `latest`. Must be empty if `image_name` already has a tag or digest |
| `cert_name` | yes | Text to search for in the certificate subject/issuer (case-insensitive, matched literally), e.g. `Himanshu` |

### Run it

From **Actions → Scan Docker image for certificates → Run workflow**, or with the GitHub CLI:

```bash
gh workflow run cert-scan.yml -f image_name=nginx -f image_version=1.27 -f cert_name=DigiCert
gh workflow run cert-scan.yml -f image_name=nginx@sha256:<digest> -f cert_name=Himanshu
```

### Steps

1. **Build image reference** – trims the inputs and checks they're valid, then builds the final image reference. A tag is only looked for in the last path component, so a registry port such as `localhost:5000/app` is not mistaken for a tag.
2. **Pull Docker image** – `docker pull`.
3. **Extract certificate files** – runs `docker create` + `docker export` on the image and copies out the regular files ending in `.crt`, `.cer`, `.cert`, `.pem`, `.der` (case-insensitive). The image is **never run**, so images without a shell, `find` or `openssl` (distroless, `scratch`) work too. Symlinks are skipped so the same file isn't counted twice.
4. **Find matching certificates** – checks each file on the runner with the runner's own `openssl`:
   - PEM files are split, so **every certificate in a bundle** (e.g. `/etc/ssl/certs/ca-certificates.crt`) is checked, not just the first.
   - DER files are decoded with `-inform DER`.
   - Files that contain no certificate (e.g. a `.pem` private key) are listed as unreadable.
5. **Job summary** – a table on the run page with the counts of files, certificates parsed, matches and unreadable files, followed by the matching certificates.
6. **Upload results** – the `certificate-results` artifact:

| File | Contents |
|---|---|
| `matching-certificates.txt` | Path (and position in the bundle), subject, issuer, validity dates of each match |
| `all-certificate-files.txt` | Every certificate-like file found in the image |
| `unreadable-files.txt` | Files with a certificate extension that contain no certificate openssl can read |

### Safety

- Inputs reach the scripts only through environment variables, never through `${{ }}` inside `run:`. Quotes, `$(...)` or other shell syntax in an input cannot break or inject commands.
- The workflow token is limited to `permissions: contents: read`.

## History

Before this workflow, the repo had four practice workflows (`simple-workflow.yml`, `scanWithSha.yml`, `certScan.yml`, `withCertName.yml`). They ran the image's own `/bin/sh` and `openssl`, so they:

- failed on distroless/scratch images;
- read only the first certificate in a bundle;
- skipped DER files;
- mistook a registry port for a tag.

All four were replaced by `cert-scan.yml`. They are still in the git history.

## License

See [LICENSE](LICENSE).
