# Hardware bookings & storage

Hardware bookings give your containerised workload exclusive, time-bounded
access to Tenstorrent Blackhole accelerators (`p150b`) without managing hosts
or Kubernetes directly.

## Code in the image, data & weights in S3

Do **not** bake training datasets or model weights into your Docker image.
Thatch separates your workload into two layers (similar to SageMaker training
jobs):

- **Container image (`registry.thatch.cloud`):** your runtime, libraries, and
  training or inference code, pinned by immutable `@sha256:` digest. Keeping
  images code-only makes pushes and pulls fast and lets you reuse one image
  across many datasets and checkpoints.
- **Object storage (`s3.thatch.cloud`):** your training datasets, base model
  weights, checkpoints, and trained outputs in your organisation's private
  Ceph S3 bucket (`thatch-t-<tenant_id_lower>`).

## How a booking runs (three-stage air-gapped execution)

Every booking executes in three stages so the accelerator container itself
never touches the internet:

1. **Stage in (`s3-stage-in`):** Before allocating a card, Thatch downloads
   each declared `inputs` channel from your S3 bucket onto an ephemeral local
   NVMe workspace under `/thatch/in/<channel>`. If a dataset or weight prefix
   is missing (`input_not_found`) or exceeds the channel budget
   (`input_too_large`), the booking fails fast with no card time billed.
2. **Execute (`network: none`):** Your pinned container runs with exclusive
   access to the booked Tenstorrent card(s), `/thatch/in` mounted read-only,
   and `/thatch/out` and `/thatch/logs` mounted read-write. Outbound network
   access is disabled.
3. **Stage out (`s3-stage-out`):** After your container exits (or reaches
   `max_runtime_seconds`), Thatch uploads everything written to `/thatch/out`
   and `/thatch/logs` back to your `output` S3 prefix, records the uploaded
   byte counts in the booking's `staging_receipt`, and wipes the ephemeral
   NVMe workspace.

## Read on

- [Object storage & S3 keys](storage.md) — mint S3 credentials and upload
  datasets and base weights to `s3.thatch.cloud`.
- [Container images](container-images.md) — authenticate to
  `registry.thatch.cloud`, push images, and capture immutable `@sha256:`
  digests.
- [Running a job](running-a-job.md) — launch a booking in the Portal with S3
  input channels, read `/thatch/in`, write `/thatch/out`, and download trained
  weights.
- [End-to-end examples](examples.md) — runnable demo repository
  ([Demo.Thatch.Bookings](https://github.com/Thatch-cloud/Demo.Thatch.Bookings))
  covering smoke checks, training from scratch, LoRA fine-tuning, Qwen3.8 chat,
  and document OCR.
