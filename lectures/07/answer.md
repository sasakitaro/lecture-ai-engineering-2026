# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E4TO2MJB0S8J3`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-08T14:37:21.412000+00:00 2026/12/08/[$LATEST]9567445f646945f6867bdd7116aeb176 Using model: us.amazon.nova-lite-v1:0
2026-12-08T14:37:22.684000+00:00 2026/12/08/[$LATEST]9567445f646945f6867bdd7116aeb176 Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！いかがお過ごしですか？今日は何か特別なことを予定していますか、それともゆっくり過ごす予定でしょうか。何かお手伝いできることや話したいことがありましたら、お気軽におっしゃってくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 60, "totalTokens": 66, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-08T14:37:22.693000+00:00 2026/12/08/[$LATEST]9567445f646945f6867bdd7116aeb176 REPORT RequestId: 300754c0-f27a-4a2e-826d-78563c74cdd7    Duration: 3211.87 ms    Billed Duration: 3606 ms   Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 393.33 ms
```

- 気づき・疑問：
  - 最初の plan は `terraform.tfvars` を書き換える前に実行してしまい、`AWS account ID not allowed` で止まった。`allowed_account_ids` の安全装置が、意図しないアカウントへの適用を防ぐ仕組みとして実際に働くことを確認できた。
  - 自分のアカウントの Bedrock がそのまま使えた（ログに `Switching to the shared Bedrock role` の行は出なかった）。
  - apply の約 3 分のうち、ほとんどが CloudFront の作成時間だった。ほかのリソースは数秒で作成された。
  - 初回の呼び出しは `Init Duration: 393.33 ms` が加わっており、コールドスタートの影響が見えた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：配布アプリを Terraform で自分用の AWS アカウントにデプロイし（plan を読んでから apply）、画面からのログインと質問、ログイン前の API が 401 になること、Lambda のログを確認した。ログのトークン数と Bedrock の単価から、推論の月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-08 14:37（UTC）に、画面から「こんばんは」を送信。モデルは `us.amazon.nova-lite-v1:0`。トークン数は入力 6・出力 60（計 66）、`stopReason` は `end_turn`。Lambda の実行時間は 3211.87 ms（コールドスタートの Init 393.33 ms を含む。課金対象 3606 ms）、メモリ使用量は 90 MB / 128 MB。
  - **公開範囲**：
    - 画面（CloudFront の URL）：URL を知っていれば誰でも開ける。画面ファイルを置く S3 バケットは一般公開をすべて禁止しており（`block_public_*` = true）、CloudFront（OAC）経由でしか読めない。
    - API（`/chat` の POST）：Cognito のログインで得たトークンが必要。ログインせずに呼ぶと、API Gateway が 401 を返す（Lambda は呼ばれず、ログにも出ない）。
    - サインアップ：画面からはできない（`allow_admin_create_user_only = true`）。ログインできるのは `allowed_emails` に書いた 1 アドレスだけ。
    - ログインしないとできないこと：質問の送信（Bedrock の呼び出し）。画面を表示するところまではログインなしでできる。
  - **構成**（役割と、作られたリソース）：

    | 役割 | 作られたリソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`・`config_js`・`frontend[...]` |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.*`、`aws_api_gateway_integration.*`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod` ほか |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
    | 回答の生成 | Amazon Bedrock（Nova Lite）。呼び出す権限は `aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel`・`InvokeModelWithResponseStream`、共有ロール用の `sts:AssumeRole`） |
    | ログ | `aws_cloudwatch_log_group.chat_lambda`（保持 7 日） |

  - **月額試算**（推論のみ）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月。モデルは Amazon Nova Lite（us-east-1、オンデマンド）。単価は入力 $0.06・出力 $0.24（いずれも 100 万トークンあたり。講義資料に記載の Amazon Bedrock pricing の値）。
    - ケース A（今回のログどおり：入力 6、出力 60 トークン）：20,000 ×（6 × $0.06 ＋ 60 × $0.24）÷ 1,000,000 = 20,000 × $0.00001476 ≒ **$0.30/月**
    - ケース B（会話を続けて履歴が入力に積み上がる想定：入力 500、出力 300 トークン）：20,000 ×（500 × $0.06 ＋ 300 × $0.24）÷ 1,000,000 = 20,000 × $0.000102 ≒ **$2.04/月**
    - 出力の単価は入力の 4 倍で、どちらのケースも出力側が費用の大半を占める。ただし会話が長くなると、履歴の分だけ入力トークンが増えていく。
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs にも利用量に応じた料金がかかる（上の金額には含めていない）。無料利用枠の条件は別に確かめる必要がある。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude）：手順の整理、plan の確認ポイントの読み合わせ、エラー（`AWS account ID not allowed`）の原因の説明、plan からのアカウント ID の伏せ字化、構成表と月額試算の計算、この answer.md の下書き。
  - 自分で確かめた範囲：Codespaces でのコマンド実行（ログイン、plan、apply、curl、ログ）、`terraform.tfvars` の編集、ブラウザでのログイン・パスワード変更・質問の送信、plan の最後の行と apply の結果、401 の応答、ログの内容。
- 気づき・疑問：
  - plan を読んでから apply し、保存した plan ファイルを apply に渡すことで、「読んだ内容だけが反映される」流れを体験できた。
  - 推論の費用は 1 回あたりでは非常に小さいが、会話の履歴を毎回送る作りのため、長い会話では入力トークンが増え続ける点に注意が必要だと感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-09。宿題は基礎までとし、実装以降は行わないと決めたため）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
- 残存確認：AWS マネジメントコンソール（us-east-1）で、S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs に `simplechat` のリソースが残っていないことを確認した。
