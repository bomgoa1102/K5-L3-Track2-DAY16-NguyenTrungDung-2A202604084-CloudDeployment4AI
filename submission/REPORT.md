# Báo cáo Day 16 · Deploy chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và phương thức | AWS, AWS CLI và CloudFormation |
| Tên lab và Region | `day16-t-092`, `ap-southeast-1` (Singapore) |
| Release, provider và model | `v1`, `openai`, `gpt-6-luna` |
| Image digest | `sha256:35a5a668191058b3e25a90d4479e4b95254bff117f8597509fd4c64c5a964769` |

## Deploy và kiểm chứng API

CloudFormation cập nhật stack thành công, ECS service đạt trạng thái ổn định với một task Fargate đang chạy. Dòng xác nhận deploy:

```text
Deployed v1 (sha256:35a5a668191058b3e25a90d4479e4b95254bff117f8597509fd4c64c5a964769). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả `./aws/lab.sh verify` trên cloud; script kiểm tra `/healthz`, `/version` và `/chat`:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-6-luna", "provider": "openai", "request_id": "1e4bd80eb4064ac084ff10574cdb0e96", "reply": "Theo ghi chú Day 16:\n\n- **AWS:** Đưa image lên **ECR**, dùng **ECS** để điều phối service và **Fargate** làm compute; log được gửi đến **CloudWatch**.\n- **Google Cloud:** Lưu image trong **Artifact Registry**, chạy container bằng **Cloud Run**; log được gửi đến **Cloud Logging**."}
```

## Đối chiếu log

Dòng `chat_ok` từ CloudWatch khớp `request_id` và release trong response:

```text
2026-12-02T04:30:00.179000+00:00 ecs/chatbot/d2cf18bafc4b4f61a7afd2a8db708ae7 INFO:     chat_ok request_id=1e4bd80eb4064ac084ff10574cdb0e96 version=v1 latency_ms=13383 tool_calls=3
```

Release là `v1`; request có 3 tool calls và độ trễ 13.383 ms theo log.

## Identity, đường request và secret

IAM user `day16-lab` là deploy identity, dùng AWS CLI để tạo và cập nhật CloudFormation stack và đẩy image lên ECR. Runtime là ECS Fargate task; ECS task execution role kéo image, ghi log và đọc key, còn mã chatbot không cần ECS task role. Script lưu OpenAI key trong SSM Parameter Store dưới dạng `SecureString`; ECS inject key vào container lúc khởi động.

Máy gọi truy cập HTTP đến public IPv4 của Fargate task qua cổng 8080; security group chỉ cho phép IPv4 `/32` của máy chạy lab. Container gọi OpenAI qua HTTPS và ghi log tới CloudWatch. Endpoint HTTP của lab chỉ dùng dữ liệu mẫu.

## Cleanup

Đã lưu bằng chứng ở trên trước khi cleanup. Lệnh cho đúng cloud, phương thức và lab:

```bash
./aws/lab.sh destroy
```

Bằng chứng hoàn tất:

```text
cleanup_ok lab=day16-t-092
```

## Phần tự chọn hoặc lỗi còn gặp

Không thực hiện L4 tùy chọn.
