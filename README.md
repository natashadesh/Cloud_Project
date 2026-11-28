# Cloud Security Platform

JavaScript SAST scanner, API penetration tester, and Terraform infrastructure.
The deployed website lets you submit scans, follow job status, and download reports.

## TA walkthrough: fresh checkout to cleanup

Follow steps 1–9 in order to deploy and evaluate the complete AWS application.
Run commands from the repository root (`Cloud_Project/`) unless stated otherwise.
Wait for each command to finish successfully before continuing.

### 1. Install the prerequisites

Use macOS, Linux, or WSL with Bash for the deployment commands. Install:

- [Git](https://git-scm.com/downloads).
- [Node.js 24](https://nodejs.org/en/download) and npm.
- [Terraform 1.5+](https://developer.hashicorp.com/terraform/install).
- [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).
- [Docker Desktop](https://docs.docker.com/desktop/) with Buildx, or Docker Engine
  with Buildx on Linux.

This Terraform configuration expects an **AWS Academy Learner Lab** account with
an existing IAM role named **LabRole**. Start the lab and Docker before deployment.
On Windows, run the commands and install the CLI tools inside WSL with Docker
Desktop's WSL integration enabled.

Check the tools in your terminal:

```sh
git --version
node --version
npm --version
terraform version
aws --version
docker info
docker buildx version
```

Node should report `v24.x`, AWS CLI should report `aws-cli/2.x`, and `docker info`
should connect to the running Docker daemon.

### 2. Get the project and install dependencies

For a fresh checkout:

```sh
git clone https://github.com/natashadesh/Cloud_Project.git
cd Cloud_Project
npm run install:deps
```

If you already have the project, open a terminal in its root and run only
`npm run install:deps`. This installs the root build tools, both scanners, and
the Job API dependencies using their lockfiles. Repeat when dependencies change.

### 3. Configure and verify AWS credentials

In the running AWS Academy lab, open **AWS Details → AWS CLI** and copy the
complete credentials block, including the session token.

On **macOS**, keep the block in your clipboard and run:

```sh
npm run aws:credentials
```

On **Linux or WSL**, save that block to a local file outside the repository,
then pass it to the same script (replace the example path):

```sh
npm run aws:credentials < /path/to/aws-lab-credentials.txt
```

The script verifies the credentials and updates the `[default]` profile in
`~/.aws/credentials`. Do not commit the credentials block or its file.
Use the default profile for this walkthrough; previously exported AWS credential
variables or another `AWS_PROFILE` can override the saved credentials.

Set the region and check the account before creating resources:

```sh
export AWS_REGION=us-east-1
export TF_VAR_aws_region=us-east-1
aws sts get-caller-identity --no-cli-pager
```

Confirm that `Account` is your intended lab account. Keep these region settings
in the same terminal for both Terraform configurations and image preparation.
If lab credentials expire, start/resume the lab and import a fresh block again,
including before cleanup if necessary.

### 4. Deploy shared infrastructure

```sh
terraform -chdir=terraform/shared init
terraform -chdir=terraform/shared apply
```

Review the proposed changes and type `yes` at the apply prompt. Wait for
`Apply complete!`. This creates the DynamoDB jobs table, both ECR repositories,
and the website/artifacts bucket setup. These resources must exist before images
can be pushed or apps deployed.

Terraform keeps separate local state in `terraform/shared/` and `terraform/apps/`.
Keep this checkout and its state files through cleanup; use the same account and
region throughout. State is Git-ignored, so a new clone does not inherit an
existing deployment's state.

### 5. Build and upload the application packages

```sh
npm run prepare:apps
```

This command:

1. Builds the Job API ZIP at `lambda/job-api/job-api.zip`.
2. Builds and pushes both the API-check and SAST analysis Docker images to ECR.
3. Saves the region and both image digests in
   `terraform/apps/image.auto.tfvars.json`.

The images target `linux/amd64`, including when built on an Apple Silicon Mac.
Wait for the final `Ready. Run: terraform -chdir=terraform/apps apply` message.
Preparation does not run Terraform apply. If it fails, fix the reported error
and rerun this step before continuing.

Keep the generated variables file: Terraform loads it automatically, and both
worker image digests are needed to enable both scanners.

### 6. Deploy the apps and website

```sh
terraform -chdir=terraform/apps init
terraform -chdir=terraform/apps apply
```

Review the changes, type `yes`, and wait for `Apply complete!`. This deploys the
Job API, API Gateway, both scanner Lambdas, the vulnerable test API, and frontend
files. Terraform generates the website's `config.json` with the Job API address.

Display the outputs again at any time:

```sh
terraform -chdir=terraform/apps output
```

Check that `api_check_function_name` and `analysis_function_name` are populated.
The other useful outputs are:

| Output | Purpose |
| --- | --- |
| `website_url` | Open this exact `http://` address in a browser to run scans. |
| `api_url` | Job API base URL. |
| `test_target_url` | Deployed vulnerable test API used by API checks. |

The test API uses fake data and is deployed automatically; no local servers are
required for the AWS demo.

### 7. Run both scans on the website

Open `website_url` from step 6. Use its `http://` scheme because this deployment
uses an S3 website endpoint.

**API check**

1. Choose **API check**.
2. Enter `/api/user?id=1` in **Path on the test API**.
3. Leave all tests selected and click **Run API check**.
4. Wait for the job to finish and the report to appear.
5. Read the findings and click **Download .txt** to save the report.

You can also try `/api/users` or `/api/data`. The worker scans the deployed test
API at the selected path. Findings and warnings are expected because that API is
deliberately vulnerable; an individual security test reporting `FAIL` is different
from the overall scan job failing.

**Code scan**

1. Choose **Code scan**.
2. Select the included `sast/backend/test-vulnerable.js` file.
3. Click **Upload and scan**.
4. Wait for the job to finish, inspect the findings, and download the report.

The sample contains intentionally vulnerable JavaScript and fake secrets, so
findings are expected. You may also upload one source file, a `.zip`, or a `.tar`,
up to 5 MB. Use non-sensitive test code.

For both flows, a successful job reaches `SUCCEEDED` and displays a report. Recent
job IDs are saved in the browser; `<website_url>/#job=<jobId>` reopens a job.

### 8. Optional: verify the deployed code-scan flow from the terminal

With the deployment still running:

```sh
node scripts/e2e-analysis.mjs sast/backend/test-vulnerable.js
```

This creates a real job, uploads the sample to S3, starts the scanner, polls for
completion, and prints the report. Expect job creation HTTP `201`, S3 upload
HTTP `204`, and final job status `SUCCEEDED`. It uses the API URL from this
checkout's apps Terraform outputs.

### 9. Clean up with Terraform destroy

Keep the AWS lab running and credentials current until both destroys finish.
Use the same checkout, account, and region used for deployment.

First destroy the apps:

```sh
terraform -chdir=terraform/apps destroy
```

Review the deletion plan, type `yes`, and wait for `Destroy complete!`.
Then destroy shared infrastructure:

```sh
terraform -chdir=terraform/shared destroy
```

Again, review the plan, type `yes`, and wait for `Destroy complete!`. This removes
the managed application resources, DynamoDB table/job records, and ECR
repositories/images. Destroy apps before shared so their dependencies still
exist during cleanup. If a destroy fails, resolve the error and rerun that
command before proceeding.

**The website and artifacts S3 buckets remain.** They are created/reused through
the AWS CLI for Learner Lab compatibility, so Terraform does not delete the
buckets themselves. Apps cleanup removes the deployed frontend files; uploaded
scan inputs, reports, and retained object versions can remain in the artifacts
bucket. If your lab requires removal of these remaining buckets and data, empty
all object versions and delete markers and delete the buckets in the S3 console.

Keep the local state files until cleanup is complete. You can then end the lab
session. A later deployment can reuse remaining buckets.

## Troubleshooting the walkthrough

| Symptom | What to check |
| --- | --- |
| Expired token, invalid credentials, or AWS verification failure | Start/resume the lab, copy the complete current credentials block, rerun step 3, and check for overriding AWS environment variables/profiles. |
| Docker daemon is unavailable | Start Docker Desktop/Engine and wait until `docker info` succeeds, then rerun step 5. |
| ECR repository/output is missing during preparation | Finish the shared apply in step 4, using the same account and region. |
| Missing `job-api.zip` or an absent scanner output | Rerun step 5 successfully, keep `image.auto.tfvars.json`, then apply apps again. Missing digests disable their corresponding workers. |
| Website cannot call the API | Use the exact deployed `website_url`; browser requests are allowed only from that origin. A local preview has a different origin. |
| Resources already exist after a fresh clone | Check whether another checkout manages this account/region. Use the original state or coordinate cleanup with its owner before deploying again. |

## Optional: run the scanner services locally

After installing dependencies in step 2, run each service in a separate terminal
from the repository root:

```sh
# Terminal 1: SAST scanner on localhost:3000
npm run start:sast
```

```sh
# Terminal 2: API penetration tester on localhost:3001
PORT=3001 npm run start:pentest
```

```sh
# Terminal 3: vulnerable test API on localhost:4000
npm run start:target
```

From a fourth terminal, check the services and run sample scans:

```sh
curl http://localhost:3000/health
curl http://localhost:3001/health
curl http://localhost:4000/health

curl -X POST http://localhost:3000/scan/file \
  -H 'Content-Type: application/json' \
  -d '{"filepath":"./test-vulnerable.js"}'

curl -X POST http://localhost:3001/scan/SQL_INJECTION \
  -H 'Content-Type: application/json' \
  -d '{"targetUrl":"http://localhost:4000/api/user?id=1"}'
```

Health checks return JSON status responses; scan requests return JSON findings.
The SAST file path is relative to the scanner's `sast/backend/` working directory.
Stop each service with **Ctrl+C**. These local services run independently of the
deployed website. Use `npm run dev:sast` or `PORT=3001 npm run dev:pentest` for
watch mode. API docs: [SAST](sast/backend/Readme.md) ·
[Pentest](pentest/backend/Readme.Md).

## Redeploying and development notes

- After a destroy, repeat steps 3–7. Repeat step 2 if dependencies changed.
  You can skip `init` for a Terraform directory that is already initialized.
- For app changes on an existing deployment, run `npm run prepare:apps`, then
  `terraform -chdir=terraform/apps apply`. Preparation rebuilds both images and
  the ZIP, using Docker's normal layer cache. For only the ZIP, use
  `npm run build:job-api`.
- The `terraform:shared` and `terraform:apps` npm commands run Terraform directly;
  output, validation, and destroy do not build packages.
- To use another region, set both `AWS_REGION` and `TF_VAR_aws_region` before
  creating any resources and keep them consistent for all steps.
- To scan another test API you own, prepare with
  `API_CHECK_TARGET_URL="https://your-test-api.example" npm run prepare:apps`, then
  apply apps. To restore the default target, remove `api_check_target_url` from
  `terraform/apps/image.auto.tfvars.json` and apply apps again.
- The frontend is plain HTML, CSS, and JavaScript in `frontend/`. For a visual
  local preview, create Git-ignored `frontend/config.json` containing
  `{"apiUrl":"<api_url output>"}` and serve it with `npx serve frontend`.
  API Gateway CORS permits the deployed website origin, so this preview can show
  the page but cannot call the deployed API. Terraform generates the deployed
  configuration and never uploads your local `config.json`.

## Team Git workflow

Start with a clean working tree. Update `main`, then create a branch for your task:

```sh
git switch main
git pull origin main
git switch -c <your-branch-name>
```

Replace `<your-branch-name>` with your branch name. Follow the setup and Terraform
steps above. After cleanup, commit and push your changes:

```sh
git add <files-you-changed>
git commit -m "Describe your change"
git push -u origin <your-branch-name>
```

Open a pull request into `main`. Merge after at least two teammates approve.

[Architecture proposal](docs/ARCHITECTURE.md).
