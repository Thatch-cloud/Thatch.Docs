# Object storage & S3 keys

Each organisation with a storage entitlement receives an isolated Ceph S3
bucket at `https://s3.thatch.cloud`:

```text
thatch-t-<tenant_id_lower>
```

where `<tenant_id_lower>` is your 26-character organisation ULID in lowercase.

## Minting an S3 key

S3 credentials are separate from [API keys](../account/api-keys.md). They are
used with S3 clients (`aws` CLI, `boto3`, `rclone`, etc.) to upload datasets
and base weights and download trained outputs.

1. Sign in to the Portal at `https://app.thatch.cloud` as an organisation
   admin.
2. Open **Storage**.
3. Click **Create S3 key**, give it a label (for example `training-cli`), and
   copy the **Access key ID** and **Secret access key**.

The secret access key is shown once at creation and cannot be retrieved later.
You can rotate or revoke keys at any time from the same page; revocation takes
effect immediately in Ceph RGW.

## Uploading datasets and base model weights

`https://s3.thatch.cloud` enforces HTTPS, AWS Signature Version 4
(`AWS4-HMAC-SHA256`), and path-style bucket URLs. Requests outside your
organisation's bucket prefix are refused at the edge.

### Using AWS CLI

Configure path-style addressing once, then export your S3 credentials:

```bash
aws configure set default.s3.addressing_style path

export AWS_ACCESS_KEY_ID="<YOUR_ACCESS_KEY_ID>"
export AWS_SECRET_ACCESS_KEY="<YOUR_SECRET_ACCESS_KEY>"
export AWS_DEFAULT_REGION="us-east-1"

# Create your canonical bucket once (idempotent)
aws --endpoint-url https://s3.thatch.cloud \
  s3 mb s3://thatch-t-<tenant_id_lower>

# Upload training data
aws --endpoint-url https://s3.thatch.cloud \
  s3 cp ./dataset/ s3://thatch-t-<tenant_id_lower>/datasets/v1/ --recursive

# Upload base model weights (optional)
aws --endpoint-url https://s3.thatch.cloud \
  s3 cp ./base-weights/ s3://thatch-t-<tenant_id_lower>/models/base/ --recursive

# Verify uploaded objects
aws --endpoint-url https://s3.thatch.cloud \
  s3 ls s3://thatch-t-<tenant_id_lower>/ --recursive
```

### Using Python (`boto3`)

```python
import boto3
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://s3.thatch.cloud",
    region_name="us-east-1",
    aws_access_key_id="<YOUR_ACCESS_KEY_ID>",
    aws_secret_access_key="<YOUR_SECRET_ACCESS_KEY>",
    config=Config(signature_version="s3v4", s3={"addressing_style": "path"}),
)

s3.upload_file("train.parquet", "thatch-t-<tenant_id_lower>", "datasets/v1/train.parquet")
```

## Referencing objects in a booking (`thatch://`)

Inside a booking request, every input and output URI must lie under your
organisation's lowercase tenant prefix:

```text
thatch://tenants/<tenant_id_lower>/datasets/v1/
thatch://tenants/<tenant_id_lower>/models/base/
thatch://tenants/<tenant_id_lower>/out/run-001/
```

Thatch resolves `thatch://tenants/<tenant_id_lower>/<prefix>` to your bucket
`thatch-t-<tenant_id_lower>` during `s3-stage-in` and `s3-stage-out`. A
trailing `/` stages every object under that prefix; omitting it stages a
single object (or prefix if multiple keys share it).

## Downloading trained outputs and logs

After a booking finishes, download everything written to `/thatch/out` (at
`<output>`) and `/thatch/logs` (at `<output>_logs/`) from your configured
output prefix:

```bash
aws --endpoint-url https://s3.thatch.cloud \
  s3 cp s3://thatch-t-<tenant_id_lower>/out/run-001/ ./results/ --recursive
```
