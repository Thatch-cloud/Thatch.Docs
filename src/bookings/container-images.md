# Container images

Hardware bookings pull container images from Thatch's private OCI registry at
`registry.thatch.cloud`, scoped strictly to your organisation's namespace:

```text
registry.thatch.cloud/tenants/<tenant_id_lower>/<image-name>:<tag>
```

Pushes to any other tenant namespace are rejected at the edge with `403
Forbidden`.

## What belongs in the image

Keep your container image focused on **code and runtime dependencies** (Python,
PyTorch, TT-NN, training scripts, entrypoints). Store training datasets, base
model weights, and checkpoints in [object storage](storage.md) so you can
iterate on data and weights without rebuilding or re-pushing multi-gigabyte
container layers.

Because booking containers run with `network: none`, install all Python and
system packages at `docker build` time — your container cannot run `pip
install` or download weights from Hugging Face at runtime.

## Sandbox posture (`hostUsers: false` and read-only root)

Booking containers execute inside Kubernetes user namespaces (`hostUsers: false`)
with `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, and all
Linux capabilities dropped:

- **Keep the default container UID `0`:** Do not set a custom non-root `USER`
  directive (such as `USER 65532`) in your booking `Dockerfile`. Container UID
  `0` is already mapped to an unprivileged host UID via user namespaces, and
  the booking start barrier requires UID `0` to prepare `/run/thatch-wrapper`.
- **Set `TMPDIR` before importing PyTorch/Transformers:** Because `/` and
  `/tmp` are read-only, PyTorch (`torch._dynamo`) and Hugging Face libraries
  will fail at import time if no writable temp directory exists. Bootstrap a
  short-lived temp directory under `$THATCH_LOG_DIR/.tmp` before `import torch`
  and delete it via `atexit` before exit. See
  [End-to-end examples](examples.md) for a working template.

## Creating registry credentials & logging in

You can mint and revoke scoped container registry push tokens self-service in
the Portal:

1. Sign in to `https://app.thatch.cloud` and open **Storage** (`/storage`).
2. Scroll to **Container registry credentials**, enter a label (for example
   `ci-image-push`), and select **Create registry token**.
3. Copy the generated username (`thatch_reg_<id>`) and one-time secret
   (`thatch_rk_...`) — the secret is shown only once and cannot be retrieved
   again (you can hold up to 6 active tokens per organisation and revoke any
   token immediately from the same page).

Authenticate Docker with your token:

```bash
echo "<YOUR_TOKEN_SECRET>" | docker login registry.thatch.cloud \
  -u thatch_reg_<id> --password-stdin
```

Build for `linux/amd64` and push to your tenant path:

```bash
docker build --platform linux/amd64 \
  -t registry.thatch.cloud/tenants/<tenant_id_lower>/train:v1 .

docker push registry.thatch.cloud/tenants/<tenant_id_lower>/train:v1
```

## Capturing the immutable digest

Bookings require an **immutable `@sha256:` digest**, never a mutable tag like
`:v1` or `:latest`. This guarantees every run executes the exact image bytes
you reviewed.

`docker push` prints the digest at the end of the push, or you can inspect it
locally:

```bash
docker inspect --format='{{index .RepoDigests 0}}' \
  registry.thatch.cloud/tenants/<tenant_id_lower>/train:v1
```

Example output:

```text
registry.thatch.cloud/tenants/01kwew26q5cfj2gmfc48jndtn2/train@sha256:ebc32f687f6672f59f1180811cb7eb70358ddcdfc61608924238b4a2606e1a97
```

Use that full `@sha256:...` reference as the `image` field when
[running a job](running-a-job.md).
