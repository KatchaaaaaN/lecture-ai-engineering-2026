# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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
- STEP 4 の `cloudfront_distribution_id`："E1G81TTK79UOO4"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：{"message":"Unauthorized"}
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-13T07:27:15.177000+00:00 2026/12/13/[$LATEST]68bd32b5a4ea4fa893b7347a376631e6 Using model: us.amazon.nova-lite-v1:0
2026-12-13T07:27:19.067000+00:00 2026/12/13/[$LATEST]68bd32b5a4ea4fa893b7347a376631e6 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いが必要ですか？何か質問や話したいことがありましたら、お気軽にどうぞ。楽しい会話ができると嬉しいです！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 40, "totalTokens": 42, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T07:27:19.070000+00:00 2026/12/13/[$LATEST]68bd32b5a4ea4fa893b7347a376631e6 REPORT RequestId: 826364ec-3c9b-4f3f-8bf2-3eebdffe5e0b        Duration: 5511.07 msBilled Duration: 5805 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 293.26 ms
2026-12-13T07:27:23.114000+00:00 2026/12/13/[$LATEST]68bd32b5a4ea4fa893b7347a376631e6 Using model: us.amazon.nova-lite-v1:0
2026-12-13T07:27:23.779000+00:00 2026/12/13/[$LATEST]68bd32b5a4ea4fa893b7347a376631e6 Bedrock response: {"output": {"message": {"content": [{"text": "今日はどんなことをして過ごしていますか？今日は特別な予定がありますか、それともゆっくりとした時間を過ごしているのでしょうか？何か話したいことや、今日は何か新しいことを始めたとか、もしあればぜひ教えてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 48, "outputTokens": 52, "totalTokens": 100, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T07:27:23.780000+00:00 2026/12/13/[$LATEST]68bd32b5a4ea4fa893b7347a376631e6 REPORT RequestId: 31fc9dc4-6153-48c6-9b3e-4579d4164abd        Duration: 666.89 msBilled Duration: 667 ms  Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-13T07:27:29.764000+00:00 2026/12/13/[$LATEST]68bd32b5a4ea4fa893b7347a376631e6 Using model: us.amazon.nova-lite-v1:0
2026-12-13T07:27:30.429000+00:00 2026/12/13/[$LATEST]68bd32b5a4ea4fa893b7347a376631e6 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、現時点での正確な日付は提供できません。しかし、お手伝いできることがあれば、喜んでお手伝いします！何か質問や話したいことがありましたら、ぜひ教えてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 109, "outputTokens": 54, "totalTokens": 163, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T07:27:30.430000+00:00 2026/12/13/[$LATEST]68bd32b5a4ea4fa893b7347a376631e6 REPORT RequestId: feee8f04-cd96-46e1-980e-4f306b349b1d        Duration: 666.71 msBilled Duration: 667 ms  Memory Size: 128 MB     Max Memory Used: 92 MB

```

- 気づき・疑問：
実装はできたがコードやシステムが複雑でよくわらなかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作
    - 確認時刻：2026-12-13 07:27:15 〜 07:27:30（UTC）
    - 使ったモデル：us.amazon.nova-lite-v1:0
    - トークン数：1回目（入力2 / 出力40）、2回目（入力48 / 出力52）、3回目  （入力109 / 出力54）
    - 実行時間：初回約5.51秒（コールドスタート約0.29秒含む）、2・3回目は約  0.67秒（使用メモリ最大 92 MB / 128 MB）
  - 公開範囲
    - 画面の URL（CloudFront）：URLを知っていればログイン画面は開けるが、画面上に新規登録（Create Account）の機能はない。ログインなしで API を呼ぶと 401 エラーで拒否され、Lambda も起動しない。
  - 構成
  `terraform state list` で確認した全36個のリソース（`aws_*`）と、アプリの役割の対応は以下の通り。

| 役割 | AWS サービス | 該当する Terraform リソース（主なもの） |
| :--- | :--- | :--- |
| 画面の配信（CDN） | Amazon CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | Amazon S3 | `aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`（CSS/JS） |
| 利用者の認証 | Amazon Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | Amazon API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS関連（`options` / `cors`） |
| アプリの処理 | AWS Lambda（Python） | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
| 回答の生成 | Amazon Bedrock | `aws_iam_role_policy.chat_lambda_bedrock`（Lambda からモデルを呼び出す権限） |
| ログ | Amazon CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

※ 上記のほか、既存のアカウント情報やポリシーを参照するための `data.*` が8個含む。
  - 月額試算  Amazon Nova Lite の単価（米国内・Standard従量料金：100万トークンあたり 入力 $\$0.06$ / 出力 $\$0.24$）を使って試算
    - 1か月の質問数を $20,000$ 回（例：利用者 $100$ 人 $\times$ 1日 $10$ 回 $\times$ $20$ 日）4 と仮定し、今回の3回目の実測値（入力 $109$ トークン、出力 $54$ トークン）を1回あたりの平均的なやり取りとして当てはめると、次のように計算できる。
      - 月間の総トークン数入力合計：$20,000 \times 109 = 2,180,000$ トークン（$2.18 \times 10^6$ トークン）出力合計：$20,000 \times 54 = 1,080,000$ トークン（$1.08 \times 10^6$ トークン）
      - 推論の月額計算4 $$\text{推論の月額} = 2.18 \times \$0.06 + 1.08 \times \$0.24 = \$0.1308 + \$0.2592 = \$0.39\text{／月}$$
  

- 気づき・疑問：
演習の結果から基礎の内容をまとめることができた。

```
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

```
## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：state に管理中のリソースはありません。

