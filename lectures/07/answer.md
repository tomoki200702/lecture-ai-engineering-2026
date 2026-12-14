# 第7回 解答

## 演習

- STEP 3　`Plan: 36 to add, 0 to change, 0 to destroy.`
- 変更計画のうち Lambda の部分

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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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

- STEP 4　`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- CloudFront 配信 ID　`E3DJ4LUPK6T7EV`
- STEP 5　ログイン前の画面取得は HTTP 200、認証情報なしでの POST /chat は `HTTP/1.1 401 Unauthorized`。同じ入口でも、画面を開く操作と質問の送信で必要な認証が違った。

- Lambda の実行ログ（日本時間。リクエストIDは伏せた）

```text
2026-12-14T16:56:48.916+09:00 Using model: us.amazon.nova-lite-v1:0
2026-12-14T16:56:52.709+09:00 Bedrock response: {"output": {"message": {"content": [{"text": "CDN（Content Delivery Network）は、インターネット上のコンテンツを世界中のユーザーに迅速かつ効率的に配信するサービスです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 13, "outputTokens": 30, "totalTokens": 43, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T16:56:52.717+09:00 REPORT RequestId: <REQUEST_ID> Duration: 5618.05 ms Billed Duration: 5966 ms Memory Size: 128 MB Max Memory Used: 92 MB Init Duration: 347.62 ms
```

## 宿題

**取り組んだレベル　基礎**

### 動作と公開範囲

配布されたアプリをビルドし、講座のStudentロールで、作成だけの計画であることを確認して適用した。CloudFrontから画面は誰でも取得できるが、S3の直接公開はブロックされている。Cognitoは管理者が登録したユーザーに限り、画面から自由に新規登録はできない。API GatewayはPOST時にトークンを検証する。

今回は初回ログインのために演習用ユーザーを設定し、画面と同じAmplifyの認証機能をNode.jsで使って検証した。未認証時は401だった。ログイン後に「CDNの役割を日本語で一文で説明してください。」と送ると200になり、世界中の利用者にコンテンツを効率よく配信するという回答が返った。16時56分のCloudWatch Logsで、Nova Liteの入力13、出力30トークン、Lambdaの実行時間5618.05msを確認した。

### 構成

- S3にHTML・JS・CSSを保存し、CloudFrontが配信する。Terraformのstateは別の非公開S3バケットに置いた。
- Cognitoが利用者を認証し、API Gatewayがトークンを検証する。Lambdaが会話履歴と質問をBedrockへ送り、回答を返す。実行の記録はCloudWatch Logsで追える。

### 月額試算

利用者50人が1日8回、月20日質問すると8,000回。今回と同じ長さの質問と回答を仮定した。米国のNova Liteの入力100万トークンあたり0.06ドル、出力0.24ドルの単価を使うと、月の推論料は次の通り。

- 入力　8,000 × 13 × 0.06 ÷ 1,000,000 ＝ 0.00624ドル
- 出力　8,000 × 30 × 0.24 ÷ 1,000,000 ＝ 0.05760ドル
- 合計　**0.06384ドル／月**。無料枠適用前の推論分のみ。配信、API、Lambda、ログ、ストレージ等は含めていない。

[Amazon Bedrock 料金](https://aws.amazon.com/bedrock/pricing/) ／ [AWS公式のモデル別単価表](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)

### 気づきとAIの利用範囲

短い質問でも費用の約9割が出力分になった。過去の会話も入力に含めるので、同じ質問数でも会話が続くほどこの見積もりからずれていく。次は会話の往復数を変えて使用量を比べたい。

講座用AWSの初期設定には本人が参加した。ビルド、Terraformの実行、認証前後の通信確認、ログの集計と記述にはCodexを利用した。確認したのは配信の応答とAPI経由の会話で、ブラウザでの手入力による会話は未検証。

## 片付け

2026年12月14日、提出後に完了。

- 作成した36件と削除計画の対象が一致することを確認し、保存した削除計画を適用した。
- Terraform の最終行　`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`
- `terraform state list` が空になった後、AWS SDKで管理用バケットの全バージョンと削除マーカーを消してからバケットを削除した。表示は `Confirmed state empty. Deleted simplechat-tfstate-<ACCOUNT_ID>-us-east-1.`
- AWS SDKでCloudFront、Lambda、Cognito、API Gateway、配信用・管理用の両S3バケット、Lambda用IAMロール、CloudWatch Logsのロググループが残っていないことを確認した。
- ローカルで作業したため、今回起動したCodespaceはない。
