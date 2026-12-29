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

## Logging in and pushing

Ask Thatch support for your organisation's scoped registry pusher credentials
if you have not received them yet, then authenticate with `docker login`:

```bash
docker login registry.thatch.cloud -u <YOUR_REGISTRY_USER>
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
