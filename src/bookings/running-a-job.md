# Running a job

Once you have uploaded your datasets and base weights to
[object storage](storage.md) and pushed your code image to
[registry.thatch.cloud](container-images.md), you are ready to launch a
Tenstorrent Blackhole booking.

## 1. Container filesystem contract

When your container starts on a Tenstorrent card, Thatch mounts your staged
workspace and sets the following environment variables:

| Container path | Environment variable | Access | Purpose |
|---|---|---|---|
| `/thatch/in/<channel>` | `THATCH_INPUT_DIR` (`/thatch/in`) | Read-only | Staged objects for each declared `inputs` channel (datasets, base weights, configs) |
| `/thatch/out` | `THATCH_OUTPUT_DIR` | Read-write | Trained model weights, checkpoints, evaluation metrics — uploaded to `output` after exit |
| `/thatch/logs` | `THATCH_LOG_DIR` | Read-write | Optional log files — uploaded under `<output>_logs/` after exit (subject to `THATCH_LOG_MAX_BYTES`) |

Write your final weights and artifacts under `$THATCH_OUTPUT_DIR` (or
`/thatch/out`). Anything written elsewhere inside the container filesystem is
discarded when the container exits.

## 2. Launch a booking in the Portal

1. Sign in to `https://app.thatch.cloud` as a tenant admin for your
   organisation.
2. Open **Card bookings**.
3. Fill in the **New card booking** form:
   - **Name:** e.g. `finetune-run-001` (1–63 alphanumeric characters or
     hyphens).
   - **Hardware shape:** e.g. `tt-p150-t120.1x1` (1 card) up to
     `tt-p150-t120.2x4` (8 cards).
   - **Max runtime (seconds):** between `60` and `604800` (7 days).
   - **Digest-pinned image:** full `@sha256:` digest from `docker push`, e.g.
     `registry.thatch.cloud/tenants/<tenant_id_lower>/train@sha256:<64-hex>`.
   - **S3 input channels (optional):** click **Add input** for each dataset or
     base-weight prefix, e.g.:
     - Channel `train` → `thatch://tenants/<tenant_id_lower>/datasets/v1/`
     - Channel `weights` → `thatch://tenants/<tenant_id_lower>/models/base/`
   - **Output S3 prefix:** must end with `/`, e.g.
     `thatch://tenants/<tenant_id_lower>/out/finetune-run-001/`.
4. Click **Launch booking**.

> **Authentication note:** Card bookings authenticate via your Portal session
> on `app.thatch.cloud` (or a tenant-admin control token). Inference API keys
> created for `/v1/chat/completions` are scoped strictly to model inference
> and are refused on `/v1/hardware-shape/bookings`.

Equivalent JSON payload sent to `POST /v1/hardware-shape/bookings`:

```json
{
  "name": "finetune-run-001",
  "class": "tt-p150-t120.1x1",
  "max_runtime_seconds": 3600,
  "image": "registry.thatch.cloud/tenants/<tenant_id_lower>/train@sha256:<64-hex>",
  "network": "none",
  "inputs": [
    {
      "channel": "train",
      "uri": "thatch://tenants/<tenant_id_lower>/datasets/v1/"
    },
    {
      "channel": "weights",
      "uri": "thatch://tenants/<tenant_id_lower>/models/base/"
    }
  ],
  "output": "thatch://tenants/<tenant_id_lower>/out/finetune-run-001/"
}
```

In this example:

- Objects under `s3://thatch-t-<tenant_id_lower>/datasets/v1/` are staged to
  `/thatch/in/train/`.
- Objects under `s3://thatch-t-<tenant_id_lower>/models/base/` are staged to
  `/thatch/in/weights/`.
- Everything your job writes to `/thatch/out/` is uploaded to
  `s3://thatch-t-<tenant_id_lower>/out/finetune-run-001/`, and files written
  to `/thatch/logs/` are uploaded to
  `s3://thatch-t-<tenant_id_lower>/out/finetune-run-001/_logs/`.

## 3. Monitor status and download outputs

Watch the booking progress (`queued` → `running` → `ended`) under
`https://app.thatch.cloud` → **Card bookings**, where you can also inspect the
exit code, billed minutes, and stop a running job early if needed.

Once `state` reaches `ended`, download your trained weights and logs from
`https://s3.thatch.cloud`:

```bash
aws --endpoint-url https://s3.thatch.cloud \
  s3 cp s3://thatch-t-<tenant_id_lower>/out/finetune-run-001/ ./results/ --recursive
```

## 4. Try complete runnable examples

For ready-to-run Dockerfiles, local sandbox test scripts (`--network none --read-only`), and sample datasets covering smoke checks, training from scratch, LoRA fine-tuning, Qwen3.8 batch chat, and image OCR, see [End-to-end examples](examples.md).
