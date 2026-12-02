# Day 16 · Deploy chatbot trên cloud

L3/L4 · Giai đoạn 2 · Track 2. Dùng chatbot có sẵn để build image, deploy lên AWS hoặc Google Cloud, gọi một model và theo dõi một request từ API đến log. Core được chấm trên một lượt chạy; L4 là tự chọn.

> [!IMPORTANT]
> **Cleanup resource cloud sau khi lưu bằng chứng, kể cả khi deploy lỗi hoặc dừng giữa chừng.** Resource có thể tiếp tục phát sinh chi phí. Chạy lệnh cleanup đúng branch từ gốc repo, giữ nguyên checkout, `.states/`, `LAB_NAME`, Region và account hoặc project đến khi thấy `cleanup_ok lab=...`; lưu dòng này làm bằng chứng. Nếu lỗi, kiểm tra resource còn lại trong Console và nhờ trợ giảng khi cần. AWS Secrets Manager secret tự tạo có bước xóa riêng bên dưới.

## CP0 · Chuẩn bị

Chọn **một cloud và một method deploy**, dùng tên lab khác cho mỗi branch. Tên bắt đầu bằng `day16-`, dài tối đa 30 ký tự, chỉ gồm chữ thường, số hoặc dấu gạch ngang và kết thúc bằng chữ hoặc số. Dùng sandbox và mã nhóm được lớp cấp. Chạy lệnh từ gốc repo.

| Cloud | Method | Deploy | Cleanup |
| --- | --- | --- | --- |
| AWS | Terraform | `./aws/lab.sh deploy-tf v1` | `./aws/lab.sh destroy-tf` |
| AWS | CLI | `./aws/lab.sh deploy v1` | `./aws/lab.sh destroy` |
| Google Cloud | Terraform | `./gcp/lab.sh deploy-tf v1` | `./gcp/lab.sh destroy-tf` |
| Google Cloud | CLI | `./gcp/lab.sh deploy v1` | `./gcp/lab.sh destroy` |

Cần Bash, Docker đang chạy với Buildx, Python 3.9+, curl và CLI của cloud đã chọn. Với Terraform cần thêm Terraform 1.9+ và jq; CLI cloud vẫn cần để xác thực, đăng nhập registry, cập nhật secret và xem log. `deploy-tf` tự chạy `terraform init` và `terraform apply`; `destroy-tf` dùng state của lượt deploy. Kiểm tra:

```bash
terraform version
jq --version
```

### Provider và model

Nếu chưa có `.env`, sao chép `.env.example` thành `.env` và điền:

```dotenv
LLM_PROVIDER=gemini
LLM_MODEL=gemini-3.1-flash-lite
LLM_API_KEY=
```

Điền API key của provider. Model cần hỗ trợ tool calling và tài khoản API phải có quyền sử dụng. Các model sau là ví dụ và là mặc định khi để trống `LLM_MODEL`:

| `LLM_PROVIDER` | Ví dụ `LLM_MODEL` | Nguồn key |
| --- | --- | --- |
| `openai` | `gpt-4.1-mini` | OpenAI Platform |
| `gemini` | `gemini-3.1-flash-lite` | Google AI Studio / Gemini API |
| `claude` | `claude-haiku-5-5` | Anthropic Claude API |
| `deepseek` | `deepseek-flash` | DeepSeek API |
| `openrouter` | `openai/gpt-4.1-mini` | OpenRouter, dùng được cho lượt test |

```bash
python3 app/read_key.py .env --settings
python3 app/read_key.py .env >/dev/null && printf 'LLM key configured\n'
```

Giữ `.env` trên máy cá nhân. Script đưa key vào runtime dưới tên `LLM_API_KEY`; environment variable cùng tên trong shell ghi đè `.env`. Nếu nâng cấp lab có image tag cũ, dùng tag mới để build image hỗ trợ các variable này.

### Đăng nhập AWS

Nếu dùng IAM Identity Center lần đầu, chạy `aws configure sso --profile day16-sandbox`, chọn account và role được cấp. Nếu có profile sandbox, thay tên profile bên dưới. Dùng terminal mới khi chuyển sang SSO để credential cũ không ghi đè profile.

```bash
export AWS_PROFILE=day16-sandbox  # Bỏ nếu dùng credential mặc định.
export AWS_REGION=us-east-1
export LAB_NAME="day16-<MA_NHOM>"
aws sso login --profile "$AWS_PROFILE"
aws sts get-caller-identity
export STUDENT_CIDR="$(curl -4fsS https://checkip.amazonaws.com)/32"
```

Đối chiếu `Account` và identity trong `Arn` với thông tin lớp cấp. Nếu được cấp IAM access key, dùng `aws configure --profile day16-sandbox` thay cho SSO; nếu dùng phiên tạm, nạp cả session token theo hướng dẫn lớp. Giữ credential trong profile hoặc terminal, chỉ điền model key vào `.env`. AWS CLI và Terraform AWS provider cùng đọc `AWS_PROFILE`. `STUDENT_CIDR` là IPv4 `/32` của máy gọi API; Terraform tự lấy IPv4 máy chạy lệnh nếu không đặt variable này. Nếu lớp cấp CloudFormation service role cho branch CLI, đặt `AWS_CLOUDFORMATION_ROLE_ARN`.

### Đăng nhập Google Cloud

Dùng project sandbox có billing và tài khoản được cấp quyền:

```bash
gcloud auth login
export GCP_PROJECT=PROJECT_ID_DUOC_CAP
export GCP_REGION=us-central1
export LAB_NAME="day16-<MA_NHOM>"
gcloud auth list --filter=status:ACTIVE --format='value(account)'
gcloud projects describe "$GCP_PROJECT" --format='value(projectId)'
```

Với Terraform, script lấy access token tạm thời từ phiên gcloud active và truyền cho Google provider qua `GOOGLE_OAUTH_ACCESS_TOKEN`; project và Region lấy từ các variable trên. Nếu phiên hết hạn, đăng nhập lại. Project cần bật Artifact Registry, Cloud Run, IAM và Secret Manager. Nếu quản trị viên đã bật API, đặt `GCP_ENABLE_APIS=0` cho branch CLI; nếu được phép tự bật cho Terraform, chạy `TF_VAR_enable_project_services=true ./gcp/lab.sh deploy-tf v1`. Các API cấp project vẫn bật sau cleanup.

### Test local tùy chọn

```bash
docker buildx build --load -t day16-chatbot:local app
(
  read -r LLM_PROVIDER LLM_MODEL < <(python3 app/read_key.py .env --settings)
  export LLM_PROVIDER LLM_MODEL
  LLM_API_KEY="$(python3 app/read_key.py .env)" docker run --rm \
    -p 127.0.0.1:8080:8080 --env LLM_PROVIDER --env LLM_MODEL --env LLM_API_KEY day16-chatbot:local
)
```

Ở terminal khác chạy `DAY16_SERVICE_URL=http://127.0.0.1:8080 python3 app/smoke.py`. Dừng container trước khi dùng Cloud Run Proxy ở cổng 8080.

## CP1 · Deploy

Chạy lệnh deploy trong bảng CP0 từ cùng terminal đã cấu hình. Script build và push image, cấu hình runtime key và chờ service deploy. Lưu dòng `Deployed`, release và image digest `sha256:...`. Với GCP CLI, nếu đầu ra chỉ hiện URL, xem digest:

```bash
IMAGE="${GCP_REGION:-us-central1}-docker.pkg.dev/$GCP_PROJECT/$LAB_NAME/chatbot:v1"
gcloud artifacts docker images describe "$IMAGE" --project "$GCP_PROJECT" \
  --format='value(image_summary.digest)'
```

AWS dùng ECR, ECS Fargate và CloudWatch; Google Cloud dùng Artifact Registry, Cloud Run và Cloud Logging. Image tag bất biến: dùng release mới khi thay đổi code.

## CP2–CP3 · Verify và đối chiếu

Chạy `verify` và `logs` của cloud đã chọn, ví dụ AWS:

```bash
./aws/lab.sh verify
./aws/lab.sh logs
```

`verify` gọi health check (`/healthz` trên AWS, `/ready` trên Cloud Run), `/version` và `/chat`. Lưu `DAY16_SMOKE` có `status: ok`, `version`, `provider`, `model`, `reply` và `request_id`. Tìm dòng `chat_ok` trong log của cùng cloud, khớp `request_id` và release; lưu cả `latency_ms` và `tool_calls`. Trong report, phân biệt deploy identity và runtime identity, mô tả đường request tới container và nơi runtime nhận key.

Có thể gọi AWS API thủ công:

```bash
BASE_URL="$(./aws/lab.sh endpoint)"
curl -fsS "$BASE_URL/healthz"
curl -fsS "$BASE_URL/version"
curl -fsS "$BASE_URL/chat" -H 'Content-Type: application/json' \
  --data '{"message":"Theo Day 16, vai trò của Fargate là gì?"}'
```

Với Google Cloud, `verify` dùng ID token; caller cần `run.routes.invoke`, ví dụ qua `roles/run.invoker` trên service. Có thể chạy `./gcp/lab.sh proxy` trong một terminal, rồi gọi `/ready`, `/version` và `/chat` qua `http://127.0.0.1:8080` ở terminal khác. Hoặc gọi HTTPS trực tiếp:

```bash
BASE_URL="$(./gcp/lab.sh endpoint)"
{ printf 'Authorization: Bearer '; gcloud auth print-identity-token; } |
  curl -fsS -H @- "$BASE_URL/ready"
```

### Kiến trúc và cấu hình AWS

CloudFormation của branch CLI được định nghĩa trong [aws/infra.yaml](aws/infra.yaml); branch Terraform ở [aws/terraform/main.tf](aws/terraform/main.tf). ECR giữ image; ECS service giữ một Fargate task, trỏ đến image digest, health check `/healthz` và gửi stdout/stderr qua `awslogs` tới CloudWatch. Hai subnet nằm ở hai Availability Zone, route table đi qua Internet Gateway; task có public IPv4 để kéo image và gọi LLM qua HTTPS. Security group nhận TCP 8080 chỉ từ IPv4 `/32` của học viên và cho phép HTTPS outbound. Endpoint HTTP của lab giới hạn theo IP và chỉ dùng dữ liệu mẫu; khi task thay thế, lấy URL mới bằng `endpoint`.

Execution role kéo image từ ECR repo của stack, ghi log streams và đọc đúng ARN chứa key. `ecr:GetAuthorizationToken` cần `Resource: '*'` vì action không hỗ trợ resource scope. Chatbot chỉ gọi LLM provider nên container không cần ECS task role. Mặc định key từ `.env` hoặc shell được lưu trong SSM Parameter Store `SecureString` và ECS inject qua `Secrets` khi task khởi động. Terraform tạo parameter riêng theo provider; để thay key đã lưu của cùng provider, dùng secret ARN mới hoặc cleanup lab cũ rồi deploy lại sau khi cập nhật `.env`.

Có thể dùng AWS Secrets Manager secret cùng account và Region:

```bash
export AWS_LLM_SECRET_ARN="$(./aws/lab.sh create-secret)"
./aws/lab.sh deploy v1
```

Hoặc export ARN được cấp trước khi deploy, kể cả với Terraform. Nếu dùng KMS key do nhóm quản lý, cấp `kms:Decrypt` trên đúng key cho execution role. Khi secret đổi, khởi động task mới. Terraform state giữ ARN tham chiếu.

### Kiến trúc và cấu hình Google Cloud

Cloud Run chạy container bằng image digest, Cloud Logging nhận log, IAM xác thực caller, và ứng dụng dùng runtime service account riêng. Mặc định script tạo Secret Manager secret, cấp `roles/secretmanager.secretAccessor` trên đúng secret cho service account và thêm secret version khi deploy; đặt `GCP_SECRET_VERSION` nếu dùng version có sẵn. Terraform state giữ tham chiếu secret version; giá trị key được ghi bằng gcloud. Có thể đặt `TF_VAR_invoker_member=user:EMAIL_HOC_VIEN` trước Terraform deploy để cấp quyền caller cụ thể. Xem [gcp/terraform/main.tf](gcp/terraform/main.tf).

Trong sandbox riêng với key lab ngắn hạn, branch CLI có thể chạy `GCP_KEY_STORE=env ./gcp/lab.sh deploy v1` để đưa key vào environment variable của revision. Người có quyền đọc cấu hình revision có thể đọc key; dùng Secret Manager với project dùng chung.

## L4 · Release và rollback tùy chọn

Trước cleanup, deploy `v2`, verify, rồi deploy lại `v1` bằng cùng method và kiểm tra `version`. Với Google Cloud CLI cũng có thể ghi revision hiện tại trước khi deploy `v2`, sau đó đưa traffic về revision cũ:

```bash
gcloud run services update-traffic "$LAB_NAME" --project "$GCP_PROJECT" --region "$GCP_REGION" --to-revisions "REVISION_CU=100"
```

## CP4 · Cleanup và nộp report

Lưu bằng chứng trước, dừng Cloud Run Proxy nếu có, rồi chạy lệnh cleanup đúng hàng CP0. Terraform giữ state tại `aws/terraform/.states/` hoặc `gcp/terraform/.states/` đến khi hoàn tất. Nếu thiếu state, sai chủ sở hữu hoặc thiếu quyền, kiểm tra checkout, identity và cloud variable trước khi thử lại. CLI AWS xóa stack, ECS, ECR images, log group, VPC và Parameter Store do solution tạo; Terraform cleanup SSM parameter do lab quản lý. Google Cloud xóa service, secret của lab nếu có, service account và Artifact Registry repo. Nếu tự tạo AWS Secrets Manager secret, lên lịch xóa riêng:

```bash
aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"
```

Tạo report từ mẫu, không ghi đè report đã có:

```bash
mkdir -p submission
cp -n REPORT_TEMPLATE.md submission/REPORT.md
```

Report cần gồm cloud, method, tên lab, Region, release, provider, model, image digest; dòng deploy và `DAY16_SMOKE`; dòng `chat_ok` khớp `request_id` và release; giải thích identity, đường request và secret; lệnh cleanup, tên lab và `cleanup_ok lab=...`. Nếu thử L4, ghi kết quả `v1 → v2 → v1`; nếu bị chặn, ghi bước, lỗi và phần đã xác minh. Có thể đính kèm ảnh đã che thông tin tài khoản. Chỉ giữ dữ liệu mẫu và thông tin được phép chia sẻ; loại key, token, `.env`, Terraform state và thông tin tài khoản riêng khỏi bài nộp. Nộp theo kênh và deadline giảng viên công bố; nếu nộp bằng repo, kiểm tra report và tệp đính kèm trước khi gửi link.

### Rubric core · 100 điểm

| Mốc | Điểm | Bằng chứng |
| --- | ---: | --- |
| Deploy | 25 | Cloud, method, tên lab, Region (5); service chạy trên cloud (10); release và image digest (10). |
| Verify | 30 | Health đạt (5); đúng release, provider, model (5); câu trả lời thật từ `/chat` (15); `request_id` trong response (5). |
| Log | 20 | `chat_ok` từ cloud đã chọn khớp `request_id` (15); đúng release và số tool calls (5). |
| Giải thích | 10 | Phân biệt deploy và runtime identity (5); đường request và cách runtime nhận key (5). |
| Cleanup | 15 | Đúng lệnh và tên lab (5); xác nhận hoàn tất hoặc bằng chứng resource đã được revoke (10). |

## Xử lý lỗi

| Tín hiệu | Kiểm tra |
| --- | --- |
| Đăng nhập hoặc quyền lỗi | Account/project active, Region, identity và quyền sandbox. |
| Build hoặc push lỗi | Docker đang chạy, tên lab và registry đúng; dùng tag mới khi nội dung thay đổi. |
| `verify` trả 502 | Key khớp provider, model có quyền truy cập và hỗ trợ tool calling; đọc log request. |
| Cloud Run từ chối hoặc endpoint lỗi | URL, caller identity, quyền Cloud Run Invoker, `/ready` và request log của revision. |
| ECS timeout | Task healthy và IPv4 hiện tại nằm trong `STUDENT_CIDR`. |
| Không thấy `cleanup_ok` | Kiểm tra lỗi và resource còn lại trong Console trước khi nộp. |

## Ghi chú cho giảng viên

Cấp mỗi học viên hoặc nhóm mã riêng, AWS account/profile hoặc Google Cloud project, Region và thông tin đăng nhập sandbox; nếu dùng chung sandbox, phân quyền giữa nhóm qua IAM. Script dùng biên nhận trong checkout để chặn va chạm tên vô ý. AWS CLI cần quyền tạo, cập nhật, xem, xóa stack; giới hạn `iam:PassRole` nếu dùng CloudFormation service role; cấp quyền ECR của lab và `ecr:GetAuthorizationToken`, kiểm tra ECS, EC2, CloudWatch và quản lý SSM theo prefix nhóm. Terraform cần quyền tạo, xem và cleanup resource trong cấu hình AWS, gồm IAM execution role và ECS service-linked role nếu chưa có.

Google Cloud cần quyền quản lý repository, service, service account và secret, sử dụng runtime service account, đọc log và gọi Cloud Run; runtime service account cần quyền đọc secret lab. Trước buổi học, clone mới và dùng phiên học viên chạy toàn bộ deploy, verify, logs và cleanup của method tương ứng; xác nhận smoke test, `chat_ok` và `cleanup_ok`, rồi xử lý quyền bị từ chối. Nếu mất checkout hoặc cleanup bản CLI cũ không có biên nhận, xác nhận nhóm và resource trong cloud console trước khi xóa; giữ state trên máy đến khi xử lý xong.

Tài liệu tham khảo: [hướng dẫn Console và xác thực CLI có ảnh](output/pdf/day16-cloud-console-cli.pdf), [cài Terraform](https://developer.hashicorp.com/terraform/install), [AWS CLI và Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_AWSCLI_Fargate.html), [Cloud Run](https://docs.cloud.google.com/run/docs/deploying). Repo gồm `app/` cho chatbot và kiểm chứng API, `aws/` và `gcp/` cho script và cấu hình cloud, `output/pdf/` cho hướng dẫn có ảnh.
