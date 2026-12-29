# Running a job

Once you have uploaded your datasets and base weights to
[object storage](storage.md) and pushed your code image to
[registry.thatch.cloud](container-images.md), you are ready to launch a
Tenstorrent Blackhole booking.

## 1. Mint an API key

To submit and poll bookings from scripts or CI, create an API key in the
Portal:

1. Sign in at `https://app.thatch.cloud`.
2. Open **Developers** and click **Create API key**.
3. Copy the secret immediately — it is shown once.

See [API keys](../account/api-keys.md) and
[Authentication](../getting-started/authentication.md) for key permissions and
rotation guidance. You can also create and monitor bookings interactively in
the Portal under **Bookings**.

## 2. Container filesystem contract

When your container starts on a Tenstorrent card, Thatch mounts your staged
workspace and sets the following environment variables:

| Container path | Environment variable | Access | Purpose |
|---|---|---|---|
| `/thatch/in/<channel>` | `THATCH_INPUT_DIR` (`/thatch/in`) | Read-only | Staged objects for each declared `inputs` channel (datasets, base weights, configs) |
| `/thatch/out` | `THATCH_OUTPUT_DIR` | Read-write | Trained model weights, checkpoints, evaluation metrics — uploaded to `output` after exit |
| `/thatch/logs` | `THATCH_LOG_DIR` | Read-write | Optional log files — uploaded under `<output>/logs/` after exit (subject to `THATCH_LOG_MAX_BYTES`) |

Write your final weights and artifacts under `$THATCH_OUTPUT_DIR` (or
`/thatch/out`). Anything written elsewhere inside the container filesystem is
discarded when the container exits.

## 3. Submit a booking

Send a `POST` request to `https://api.thatch.cloud/v1/hardware-shape/bookings`
with your pinned image digest, input channels, and output prefix:

```bash
curl -sS -X POST https://api.thatch.cloud/v1/hardware-shape/bookings \
  -H "Authorization: Bearer <YOUR_THATCH_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "finetune-run-001",
    "class": "tt-p150-t120.1x1",
    "max_runtime_seconds": 3600,
    "image": "registry.thatch.cloud/tenants/<tenant_id_lower>/train@sha256:<64-hex>",
    "inputs": [
      {
        "channel": "train",
        "uri": "thatch://<TENANT_ID>/datasets/v1/"
      },
      {
        "channel": "weights",
        "uri": "thatch://<TENANT_ID>/models/base/"
      }
    ],
    "output": "thatch://<TENANT_ID>/out/finetune-run-001/"
  }'
```

In this example:

- Objects under `s3://thatch-t-<tenant_id_lower>/datasets/v1/` are staged to
  `/thatch/in/train/`.
- Objects under `s3://thatch-t-<tenant_id_lower>/models/base/` are staged to
  `/thatch/in/weights/`.
- Everything your job writes to `/thatch/out/` is uploaded to
  `s3://thatch-t-<tenant_id_lower>/out/finetune-run-001/`.

## 4. Check status and download outputs

Poll the booking by ID (or watch it in `https://app.thatch.cloud` →
**Bookings**):

```bash
curl -sS https://api.thatch.cloud/v1/hardware-shape/bookings/<BOOKING_ID> \
  -H "Authorization: Bearer <YOUR_THATCH_API_KEY>"
```

When `state` reaches `ended`, check `primary_status` (`Completed`, `Failed`,
or `Stopped`) and `staging_receipt` (`outcome`, `output_bytes`, `log_bytes`).
Then pull your trained weights and logs down from `https://s3.thatch.cloud`:

```bash
aws --endpoint-url https://s3.thatch.cloud \
  s3 cp s3://thatch-t-<tenant_id_lower>/out/finetune-run-001/ ./results/ --recursive
```
