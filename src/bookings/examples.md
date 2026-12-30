# End-to-end examples

The public **[Thatch-cloud/Demo.Thatch.Bookings](https://github.com/Thatch-cloud/Demo.Thatch.Bookings)** repository provides five complete, runnable examples covering the full S3 → Registry → Tenstorrent Blackhole card → S3 lifecycle.

## What is included

| Example | Workload | S3 input channels (`/thatch/in/...`) | Staged outputs (`/thatch/out/...`) | Recommended shape |
|---|---|---|---|---|
| `00-smoke` | Fast `<60s` pipeline & hardware verification | `dataset` | `summary.json`, `processed/` | `tt-p150-t120.1x1` |
| `01-train-from-scratch` | Causal Transformer LM trained from scratch | `dataset`, `config` | `model.pt`, `vocab.json`, `metrics.json`, `sample_generations.txt` | `tt-p150-t120.1x1` |
| `02-finetune-lora` | Offline PEFT LoRA fine-tuning from base weights | `weights`, `dataset` | `adapter/` (`adapter_model.safetensors`, `adapter_config.json`), `metrics.json` | `tt-p150-t120.1x1` |
| `03-chat-qwen3.8` | Air-gapped batch chat inference (Qwen3.8 / Qwen family) | `weights`, `prompts` | `completions.jsonl`, `benchmark.json` | `tt-p150-t120.1x1` or `1x2` (TP2 for 27B) |
| `04-image-ocr` | Batch document & image OCR (Tesseract or staged TrOCR/VLM) | `images`, `weights` (optional) | `ocr_results.jsonl`, `texts/*.txt`, `summary.json` | `tt-p150-t120.1x1` |

Every example also writes structured logs to `$THATCH_LOG_DIR` (`/thatch/logs`), which Thatch uploads under `<output>_logs/`.

## Quickstart

### 1. Clone and configure

```bash
git clone https://github.com/Thatch-cloud/Demo.Thatch.Bookings.git
cd Demo.Thatch.Bookings

cp .env.example .env
# Fill in THATCH_TENANT_ID (lowercase 26-char ULID), AWS_ACCESS_KEY_ID,
# AWS_SECRET_ACCESS_KEY (from app.thatch.cloud -> Storage), and THATCH_REGISTRY_USER.
source .env

# Log in to Thatch's private OCI registry
docker login registry.thatch.cloud -u "${THATCH_REGISTRY_USER}"
```

> **No `aws` CLI required:** `scripts/s3-upload.sh` and `scripts/s3-download.sh` use `aws` CLI when available and automatically fall back to a zero-dependency Python 3 stdlib SigV4 helper (`scripts/s3_tool.py`) otherwise.

### 2. Test locally inside Thatch's exact sandbox

Before pushing an image or booking card time, verify your container locally under the exact same air-gap and read-only root filesystem constraints (`--network none --read-only --cap-drop ALL`):

```bash
./scripts/run-local.sh 00-smoke
./scripts/run-local.sh 01-train-from-scratch
./scripts/run-local.sh 04-image-ocr
```

### 3. Upload inputs to `s3.thatch.cloud`

```bash
./scripts/s3-upload.sh 01-train-from-scratch
```

For weight-backed examples (`02-finetune-lora`, `03-chat-qwen3.8`, or neural `04-image-ocr`), pass a local weights directory as the second argument to upload base weights once to your bucket:

```bash
./scripts/s3-upload.sh 03-chat-qwen3.8 ./weights/qwen3.8
```

### 4. Build (`linux/amd64`) and push to `registry.thatch.cloud`

```bash
./scripts/build-and-push.sh 01-train-from-scratch v1
```

This builds for `linux/amd64`, pushes to `registry.thatch.cloud/tenants/<tenant_id_lower>/demo-01-train-from-scratch:v1`, and prints the immutable `@sha256:` reference.

> **Building on ARM64 workstations (Apple Silicon / GB10):** Enable QEMU `amd64` emulation once if your Dockerfile contains `RUN` instructions (`docker run --privileged --rm tonistiigi/binfmt --install amd64`), or build on an `x86_64` runner.
>
> **Bringing a Tenstorrent `tt-metal` / `vllm-tt` base image:** Pass your accelerator runtime image as the third argument to layer the example scripts directly onto it:
> ```bash
> ./scripts/build-and-push.sh 03-chat-qwen3.8 v1-tt "<your-tt-metal-or-vllm-tt-base-image>"
> ```

### 5. Launch the booking and download results

Render the ready-to-use booking payload and Portal fields using the printed digest:

```bash
./scripts/submit-booking.sh 01-train-from-scratch \
  "registry.thatch.cloud/tenants/${THATCH_TENANT_ID}/demo-01-train-from-scratch@sha256:<DIGEST>" \
  train-run-001
```

Launch the booking in **`https://app.thatch.cloud` → Card bookings** (or pass `--submit` with a tenant-admin control token). Once `state` reaches `ended`, download your trained weights, JSONL outputs, and logs:

```bash
./scripts/s3-download.sh train-run-001 ./results/train-run-001
```
