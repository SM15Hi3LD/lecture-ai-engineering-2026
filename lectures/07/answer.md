# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E8GZDZW4W6NK6"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T12:51:46.704000+00:00 2026/12/06/[$LATEST]28a8c5b3cd8648f5955c632ef69f93a8 Using model: us.amazon.nova-lite-v1:0
2026-12-06T12:51:50.852000+00:00 2026/12/06/[$LATEST]28a8c5b3cd8648f5955c632ef69f93a8 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私が回答している時点での正確な日付を提供することはできません。日付は常に変化しており、具体的な日付を知るためには現在の時刻を確認する必要があります。日付を確認するには、お使いのデバイスのカレンダーアプリケーション、ウェブブラウザ、または時計アプリケーションをご確認ください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 72, "totalTokens": 79, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T12:51:50.854000+00:00 2026/12/06/[$LATEST]28a8c5b3cd8648f5955c632ef69f93a8 REPORT RequestId: 59534aaf-d1a4-4093-be05-83e7188d4e51    Duration: 5894.99 ms Billed Duration: 6238 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 342.51 ms
```

- 気づき・疑問：特になし

## 宿題

- どこまで進んだか：基礎
- やったこと：基礎の課題の回答を記載
- 基礎の記録：
  - 動作
    - 時刻
      - 2026-12-06T12:51:46.704000+00:00
    - 使ったモデル
      - us.amazon.nova-lite-v1:0
    - トークン数
      - inputTokens": 7, "outputTokens": 72, "totalTokens": 79
    - 実行時間
      - Duration: 5894.99 ms Billed Duration: 6238 ms
  - 公開範囲
    - 画面の URL・API・サインアップを使える人
      - aws_cognito_user.allowedで指定されているメールアドレスの所有者
    - ログインしないと何ができないか
      - chatアプリを利用できない
  - 構成
    - 画面の配信（CDN）
    ```text
     aws_cloudfront_distribution.website
     aws_cloudfront_origin_access_control.website
    ```
    - 画面ファイルの保存
    ```text
     aws_s3_bucket.website
     aws_s3_bucket_cors_configuration.website
     aws_s3_bucket_policy.website
     aws_s3_bucket_public_access_block.website
     aws_s3_object.config_js
     aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
     aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
     aws_s3_object.index_html
    ```
    - 利用者の認証
    ```text
     aws_cognito_user.allowed[0]
     aws_cognito_user_pool.chatbot
     aws_cognito_user_pool_client.chatbot
    ```
    - API の入口
    ```text
     aws_api_gateway_authorizer.cognito
     aws_api_gateway_deployment.chatbot
     aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
     aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
     aws_api_gateway_integration.chat_post
     aws_api_gateway_integration.options["chat"]
     aws_api_gateway_integration.options["root"]
     aws_api_gateway_integration_response.options["chat"]
     aws_api_gateway_integration_response.options["root"]
     aws_api_gateway_method.chat_post
     aws_api_gateway_method.options["chat"]
     aws_api_gateway_method.options["root"]
     aws_api_gateway_method_response.options["chat"]
     aws_api_gateway_method_response.options["root"]
     aws_api_gateway_resource.chat
     aws_api_gateway_rest_api.chatbot
     aws_api_gateway_stage.prod
    ```
    - アプリの処理
    ```text
     aws_lambda_function.chat
     aws_lambda_permission.api_gateway
    ```
    - 回答の生成
    - ログ
    ```text
     aws_cloudwatch_log_group.chat_lambda
    ```
  - 月額試算
    - 推論月額試算：$0.354
    - 前提
      - 利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
      - 1回あたりの入力・出力トークン数（演習STEP5のログ）："inputTokens": 7, "outputTokens": 72
      - 使ったモデルの入力・出力の単価
        - 使ったモデル：us.amazon.nova-lite-v1:0
        - 1Mトークンあたり単価：入力単価$0.06，出力単価$0.24
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所
    - モデルの1Mトークンあたり単価調査
  - 自分で確かめた範囲
    - その他すべて
- 気づき・疑問：
  - Amazon Bedrock（Amazon Nova Lite）に相当するリソースが見当たらなかったのは正しいか？
    - 演習STEP1の手順5で`ThrottlingException`（`Too many tokens per day`）が出ていたことと関係しているか？

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<アカウントID>-us-east-1 を削除しました。
