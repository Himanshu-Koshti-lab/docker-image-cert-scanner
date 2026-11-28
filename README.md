# docker-image-cert-scanner

GitHub Actions practice workflows that pull a Docker image, find the certificate files inside it, and report the certificates whose **subject or issuer** contains a given name.

All workflows are **manual** (`workflow_dispatch`). Run them from **Actions → _select workflow_ → Run workflow**, or with the GitHub CLI:

```bash
gh workflow run <workflow-file>.yml -f image_name=nginx -f image_version=1.27
```

## How they work (common flow)

1. **Build image reference** – combines `image_name` and `image_version` into one reference (defaults to `:latest`).
2. **Pull Docker image** – `docker pull` on the runner.
3. **Scan** – runs the image as root with `/bin/sh` and runs `find /` for `*.crt`, `*.cer`, `*.pem`, `*.der`. Then runs `openssl x509 -subject -issuer -dates` on each file and matches the output against the search name (case-insensitive).
4. **Job summary** – writes a results table to the run's summary page.
5. **Upload artifact** – saves the result file(s) as a build artifact.

## Workflows

| Workflow file | Display name | Search name | Image ref formats | Artifact |
|---|---|---|---|---|
| [`withCertName.yml`](.github/workflows/withCertName.yml) | Check Docker by cert name | **Input** (`cert_name`) | name, `name:tag`, `name@sha256:…` | `matching-certificate-results` |
| [`certScan.yml`](.github/workflows/certScan.yml) | Check cert in image | `Himanshu` (hard-coded) | name, `name:tag`, `name@sha256:…` | `himanshu-certificate-results` |
| [`scanWithSha.yml`](.github/workflows/scanWithSha.yml) | Check Docker Image Certificates using Sha | `Himanshu` (hard-coded) | name, `name:tag`, `repo/name:tag`, `name@sha256:…` | `docker-certificate-results` |
| [`simple-workflow.yml`](.github/workflows/simple-workflow.yml) | Check Docker Image Certificates | `Himanshu` (hard-coded) | name + tag only | `docker-certificate-results` |

### 1. `withCertName.yml` — Check Docker by cert name *(recommended)*

The most complete version: the search text is an input instead of being hard-coded.

| Input | Required | Description |
|---|---|---|
| `image_name` | yes | `nginx`, `nginx:1.27`, or `nginx@sha256:…` |
| `image_version` | no | Tag. Leave empty if `image_name` already has a tag or digest |
| `cert_name` | yes | Text to look for in the certificate subject/issuer, e.g. `Himanshu` |

- Passes `cert_name` and each certificate path into the container through environment variables (`-e`), not by inserting them into the script text, so quotes or spaces in the values can't break the command.
- The result file lists **only matching certificates** (path, subject, issuer, validity dates).
- Fails if `image_version` is given together with a tag or digest in `image_name`.

```bash
gh workflow run withCertName.yml -f image_name=nginx:1.27 -f cert_name=Himanshu
```

### 2. `certScan.yml` — Check cert in image

Same flow as above, but the search name is hard-coded to `Himanshu`.

| Input | Required | Description |
|---|---|---|
| `image_name` | yes | `nginx`, `nginx:1.27`, or `nginx@sha256:…` |
| `image_version` | no | Tag. Leave empty if `image_name` already has a tag or digest |

- Starts one container per certificate file and lists only the matches in `himanshu-certificates.txt`.

### 3. `scanWithSha.yml` — Check Docker Image Certificates using Sha

Adds digest (`@sha256:`) support and more detailed tag checks to the simple workflow.

| Input | Required | Description |
|---|---|---|
| `image_name` | yes | `nginx`, `nginx:1.27`, `myrepo/app:1.0`, or `nginx@sha256:…` |
| `image_version` | no | Tag. Leave empty if `image_name` already has a tag or digest |

- Lists **all** certificate files found, then checks them all in one container (faster than one container per file).
- Prints the final line `RESULT: Himanshu certificate FOUND / NOT FOUND`.
- Uploads the whole `certificate-results/` folder (`certificates.txt`, `all-certificates.txt`).

### 4. `simple-workflow.yml` — Check Docker Image Certificates

The first, simplest version.

| Input | Required | Description |
|---|---|---|
| `image_name` | yes | `nginx` or `myregistry/myapp` (without a tag) |
| `image_version` | no | Tag. Defaults to `latest` |

- Always builds `image_name:image_version`, so `image_name` can't include a tag or digest.
- If the image has no `openssl`, it falls back to a plain-text `grep` of the certificate file.
- No `set -euo pipefail`, so a failing step may not stop the job.

## Known limitations

- **Image needs `/bin/sh`, `find` and `openssl`.** Distroless/scratch images fail. Without `openssl`, certificates are skipped silently (only `simple-workflow.yml` has a fallback).
- **`.der` files are not decoded.** `openssl x509` reads PEM by default, so DER certificates need `-inform DER`.
- **Only the first certificate in a bundle is checked.** Files like `/etc/ssl/certs/ca-certificates.crt` hold many certificates, but `openssl x509` reads just the first one.
- **A registry with a port is treated as a tag.** `localhost:5000/app` matches the `*:*` check in `certScan.yml`, `withCertName.yml` and `scanWithSha.yml`, so it is pulled as written (`:latest` is not added) and `image_version` is rejected.
- **`certScan.yml` puts the certificate path inside a single-quoted shell string.** A path containing `'` breaks the command.
- **Inputs are inserted straight into `run:` scripts** (`${{ inputs.* }}`). This is low risk because only people with write access can trigger `workflow_dispatch`, but passing inputs through `env:` is the safer pattern.

## License

See [LICENSE](LICENSE).
