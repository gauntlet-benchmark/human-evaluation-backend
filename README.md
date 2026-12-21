# Result Storage

Small FastAPI service for:

- validating auth codes against a configured app map
- serving testcase prompts from the local `tasks/` directory (task files are not included, see [Task files](#task-files))
- storing testcase state and uploading files to S3

## Runtime configuration

Required environment variables:

- `S3_BUCKET_NAME`
- `AUTH_CODE_MAP`

Optional environment variables:

- `S3_REGION` default `us-east-1`
- `S3_ENDPOINT_URL` default `https://s3.amazonaws.com`
- `S3_ACCESS_KEY` and `S3_SECRET_KEY` for local dev or non-AWS S3-compatible storage
- `S3_CREATE_BUCKET_IF_MISSING` default `false`
- `CORS_ALLOWED_ORIGINS` comma-separated list, default `http://localhost:3000`
- `CORS_ALLOW_ORIGIN_REGEX` regex, default `https://.*\.vercel\.app`

`AUTH_CODE_MAP` format:

```text
AUTH_CODE:APP_NAME:APP_URL,AUTH_CODE:APP_NAME:APP_URL
```

Example:

```text
ABC00000:circuit:https://circuit.example.com,XYZ98765:flightradar:https://flightradar.example.com
```

## Task files

The service needs task files to work, and they are **not included in this repository**. You have to provide your own.

For every `APP_NAME` used in `AUTH_CODE_MAP` there must be a file `tasks/<APP_NAME>.yaml`. Without it, `GET /testcase` returns `404 Testcase not found` for that app.

Format:

```yaml
test_cases:
- id: tc_example_001        # free-form identifier
  difficulty_level: easy    # free-form label
  prompt: |-                # text returned to the participant by GET /testcase
    # Task title
    ...
  gt: {}                    # ground truth for your own grading, never served by the API
```

- Test cases are addressed by their 1-based position in `test_cases`, so `number=1` is the first entry. Numbers 1 to 20 are accepted.
- Only `prompt` is read by the service. `id`, `difficulty_level` and `gt` are kept for offline evaluation.
- A test case can be started once per auth code, and its result must be uploaded within 40 minutes.

[tasks/example.yaml](tasks/example.yaml) is a placeholder that shows the format and matches the `example` app in `.env.example`. Other `tasks/*.yaml` files are git-ignored so that private task sets are not committed by accident.

## CORS

Default CORS behavior allows browser requests from:

- `http://localhost:3000`
- any `https://*.vercel.app` deployment URL

If you use a custom production domain, add it to `CORS_ALLOWED_ORIGINS`.

## Local run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

If you use AWS S3 in production, leave `S3_ACCESS_KEY` and `S3_SECRET_KEY` unset and let boto3 use the instance role credentials provided by AWS.

## AWS deployment

Recommended target: AWS App Runner.

Why App Runner fits this app:

- the service is a single stateless HTTP API
- it already exposes a simple health endpoint at `/health`
- it stores state and uploads in S3 instead of on local disk

### One-time AWS setup

1. Create an S3 bucket in the same region as the service.
2. Create an IAM policy for S3 access and attach it to an App Runner instance role. A starter policy is in [aws/iam/apprunner-s3-policy.json](aws/iam/apprunner-s3-policy.json); replace `YOUR_BUCKET_NAME` with your bucket.
3. Create the App Runner service and attach that instance role so the app can call S3 without static keys.
4. Configure runtime variables:
   - `S3_BUCKET_NAME`
   - `S3_REGION`
   - `S3_ENDPOINT_URL=https://s3.amazonaws.com`
   - `S3_CREATE_BUCKET_IF_MISSING=false`
   - `AUTH_CODE_MAP`

For production, treat `AUTH_CODE_MAP` as sensitive because it contains the auth codes. App Runner supports reading secrets and parameters into environment variables, so prefer AWS Systems Manager Parameter Store or AWS Secrets Manager over plain text service config.

### App Runner from ECR

Use this path if you want to build locally or in CI and deploy a container image.

1. Build the image:

```bash
docker build -t result-storage:latest .
```

2. Push the image to Amazon ECR.
3. Create an App Runner service from that ECR image.
4. Attach the App Runner access role for ECR if the repository is private.
5. Attach the same App Runner instance role for S3 access.
6. Set the same runtime variables as above and set the health check path to `/health`.

`apprunner.yaml` is not used for image-based App Runner services. For the ECR path, configure the port, health check, environment variables, and secrets in the App Runner service settings.

## Notes

- `Dockerfile` copies the `tasks/` directory into the image, so put your task files there before building. Without them, `/testcase` fails in container-based deployments.
- The app no longer requires static S3 keys. On AWS it will use the App Runner instance role automatically.
- Bucket auto-creation is off by default because production buckets should be created and permissioned outside the app.

## Citation

If you use this harness, please cite the GauntletBench paper:

```bibtex
@inproceedings{vysotskyi2027gauntlet,
  title     = {Running the Gauntlet: Hard Agentic Tasks},
  author    = {Vysotskyi, Mykola and Lin, Runqi and Biziel, Grzegorz and Zakrzewski, Michal and
               Montagna, Sebastian and Rynczak, Damian and Padarha, Shreyansh and Alhamoud, Kumail and
               Fu, Zihao and Lugoloobi, William and Rawal, Kai and Yershova, Hanna and Rumezhak, Taras and
               Li, Guohao and Barez, Fazl and Wu, Baoyuan and Drohomirecki, Arkadiusz and Russell, Chris and
               Summerfield, Christopher and Mahdi, Adam and Karpiv, Volodymyr and Torr, Philip and Bibi, Adel},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027}
}
```

## License

Released under the [Apache License 2.0](LICENSE).
