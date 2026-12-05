# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```

```

- STEP 4 の apply の最後の行：
- STEP 4 の `cloudfront_distribution_id`：
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text

```

- 気づき・疑問：

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E2W1SC0IX3BD19`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T05:41:47.087000+00:00 2026/12/05/[$LATEST]87d7e1d4de114c48a03c66eea6f3e3eb Using model: us.amazon.nova-lite-v1:0 2026-12-05T05:41:51.916000+00:00 2026/12/05/[$LATEST]87d7e1d4de114c48a03c66eea6f3e3eb Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、現時点でのリアルタイムの天気情報は提供できません。日本の天気は地域によって大きく異なるため、具体的な地域（例：東京、大阪、札幌など）を指定していただければ、一般的な天気パターンや気象情報の入手方法をお知らせすることができます。\n\n最新の天気情報を確認するには、以下の方法が一般的です：\n1. **気象庁のウェブサイト**：日本の気象庁の公式サイトでは、詳細な天気予報や気象情報を提供しています。\n2. **天気アプリ**：スマートフォンの天気アプリを利用すると、現在地や目的地の天気をリアルタイムで確認できます。\n3. **ニュースサイト**：多くのニュースサイトでも天気情報が提供されています。\n\nこれらのリソースを利用することで、最新の天気情報を入手することができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 179, "totalTokens": 187, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T05:41:51.928000+00:00 2026/12/05/[$LATEST]87d7e1d4de114c48a03c66eea6f3e3eb REPORT RequestId: bee4a40d-f6f5-4a27-b501-33878ed78e6a    Duration: 6506.30 ms Billed Duration: 6771 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 264.51 ms
```

- 気づき・疑問：Terraform で複数の AWS リソースを一括構築・管理できる仕組みや、API Gateway と Cognito による認証制御でログイン前のリクエストが 401 エラーでブロックされる挙動を確認できた。CloudWatch Logs から入力・出力トークン数や Lambda の実行時間・メモリ使用量を具体的に把握できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

- どこまで進んだか：基礎
- やったこと：
  - Terraform による初回デプロイ（36リソース）を完了し、CloudFront の公開 URL へアクセスした。
  - 仮パスワードでログインして新しいパスワードを設定し、チャット画面から質問を送信して応答を確認した。
  - ログイン前の `curl` リクエストが `401` で拒否されること、別ブラウザ（シークレットウィンドウ）ではログイン画面が表示されること、および CloudWatch Logs の実行ログを確認した。
  - `terraform state list` で構築リソースを整理し、月 300 回利用を仮定して無料利用枠を引く前の月額コストを試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：
    - ログイン前の API リクエスト（`curl -i -X POST .../prod/chat`）は `HTTP/2 401`（`UnauthorizedException`）で拒否された。
    - ログイン後にブラウザから質問を送信したところ、正常に応答が返った。CloudWatch Logs で確認した実測値は以下の通り。
      - 時刻：`2026-12-05T05:41:47Z`（開始）〜 `2026-12-05T05:41:51Z`（完了）
      - 使ったモデル：`us.amazon.nova-lite-v1:0`
      - トークン数：入力 `8` トークン、出力 `179` トークン（合計 `187` トークン）
      - 実行時間：`Duration: 6506.30 ms`（課金対象 `Billed Duration: 6771 ms`、メモリ使用量 `92 MB / 128 MB`）
  - **公開範囲**：
    - 画面の URL（CloudFront）自体はインターネットに公開されておりチャットアプリを作成した本人のみアクセスできる。
    - サインアップ（新規登録）機能は無効化されており、`terraform.tfvars` の `allowed_emails` に事前登録したメールアドレスのユーザーのみログイン・チャット送信ができる。
    - S3 バケットはパブリックアクセスをブロックしており、CloudFront の OAC（Origin Access Control）経由でのみ配信される。
  - **構成**（`terraform state list` による全 36 リソースの対応）：
    - **画面の保存・公開設定（S3）**：`aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.frontend[...]`、`aws_s3_object.config_js`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_cors_configuration.website`
    - **HTTPS 配信（CloudFront）**：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - **利用者認証（Cognito）**：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - **API の入口・認可・CORS（API Gateway）**：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、および CORS 用 `options` / `gateway_response` リソース群
    - **バックエンド処理（Lambda）**：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`
    - **実行権限（IAM）**：`aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - **ログ記録（CloudWatch Logs）**：`aws_cloudwatch_log_group.chat_lambda`
  - **月額試算（無料利用枠を引く前の金額で計算）**：
    - **前提**：自分 1 人が 1 日 10 回 × 30 日 = **月 300 回**質問すると仮定。1 回あたりの利用量は STEP 5 の実測値（入力 8 トークン・出力 179 トークン、Lambda 128 MB で課金時間 6.771 秒）を使用。
    - **Amazon Bedrock（`us.amazon.nova-lite-v1:0` / us-east-1 単価）**：
      - 入力単価 $0.06 / 100万トークン、出力単価 $0.24 / 100万トークン
      - 計算式：$300 \times (8 \times \frac{\$0.06}{1,000,000} + 179 \times \frac{\$0.24}{1,000,000}) = \$0.000144 + \$0.012888 = \mathbf{\$0.013032}$（約 $0.013）
    - **その他 AWS リソース（無料利用枠を引く前の概算）**：
      - **Lambda（128MB）**：リクエスト 300 件（$0.00006）＋ 253.91 GB-秒（$0.00423）＝ **約 $0.0043**
      - **API Gateway**：300 リクエスト（$3.50 / 100万件）＝ **約 $0.0011**
      - **CloudFront / S3 / CloudWatch Logs / Cognito**：通信量数 MB・ログ約 0.45 MB・MAU 1 名のため合計 **約 $0.0033**（Cognito を単価換算しても +$0.0055 程度）
    - **合計**：推論のみで **約 $0.013**、全リソース合計でも **約 $0.022（約 3〜4 円）**。なお、AWS の無料利用枠（Lambda 月 100 万件・40 万 GB-秒、Cognito 5 万 MAU など）の条件内であるため、実際の請求額は Bedrock 推論分（約 $0.013）のみとなる。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - **AI ツールを使った箇所**：`terraform state list` のリソース役割ごとの分類、および各 AWS サービスの単価に基づく月額試算の検算に AI ツールを利用した。
  - **自分で確かめた範囲**：`terraform apply` による環境構築、ブラウザ（通常およびシークレットウィンドウ）でのアクセス制御確認、`curl` による 401 応答確認、`aws logs tail` での実測ログ取得、`terraform state list` の実行はすべて自分の環境で手を動かして確認した。
- 気づき・疑問：
  - `terraform state list` を見ることで、画面からは見えない IAM ロールや OAC、CORS 用の設定など 36 個もの細かいリソースが連携してアプリが動いていることが具体的に理解できた。また、無料利用枠を引く前で計算しても個人利用（月 300 回）なら月額数円に収まる一方、利用者数や会話履歴（入力トークン）が増えると Bedrock のトークン課金が支配的になることが分かった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：


### 実装 の記録

- どこまで進んだか：実装
- 変更したところと理由：
  - `simplechat/terraform/terraform.tfvars` の `model_id` を `"us.amazon.nova-lite-v1:0"` から `"us.amazon.nova-micro-v1:0"` に変更した。
  - 理由：同じ Amazon Nova ファミリーの軽量モデル（Nova Micro）に切り替えることで、API 仕様を変更せずにコスト効率や応答文量・速度の違いを検証するため。
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース：
```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```
- 変更の前後の結果（同じ質問での違い）：
  - 同じ質問文「`今日の東京の天気は？`」を送信して比較した。
  - **変更前（`us.amazon.nova-lite-v1:0`）**：
    - トークン数：入力 `200` / 出力 `195`（合計 `395`）、実行時間 `4813.72 ms`
    - 回答傾向：番号付きリスト（1. 気象庁のウェブサイト、2. 天気アプリ、3. ニュースサイト＋具体的な放送局・新聞社名の例示）で丁寧かつ構造的に案内した。
  - **変更後（`us.amazon.nova-micro-v1:0`）**：
    - トークン数：入力 `9` / 出力 `75`（合計 `84`）、実行時間 `5435.10 ms`（コールドスタート `Init Duration: 281.52 ms` を含む）
    - 回答傾向：同じ結論（リアルタイム情報は提供できないため気象庁・天気アプリ・ニュースサイトを参照）を箇条書きなしの短い 1 段落（75 トークン）に端的にまとめて返答した。
- 戻し方と、戻した結果：
  - 戻し方：`terraform.tfvars` は Git 管理外のため、エディタで `model_id` を `"us.amazon.nova-lite-v1:0"` に書き戻し、再度 `terraform plan -out=day7.tfplan` と `terraform apply day7.tfplan` を実行した。
  - 戻した結果：`Plan: 0 to add, 1 to change, 0 to destroy.` → `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` となり、`terraform output model_id` が `"us.amazon.nova-lite-v1:0"` に戻ったことを確認した。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - **AI ツールを使った箇所**：変更箇所の選定アドバイスと、変更前後のログ数値・回答傾向の比較整理に AI ツールを利用した。
  - **自分で確かめた範囲**：`terraform.tfvars` の編集、`terraform plan` / `apply` の実行、ブラウザでの質問送信、CloudWatch Logs での実測値確認、および元のモデルへの切り戻しはすべて自分の手で実行して確認した。
- 気づき・疑問：
  - `terraform plan` を事前に確認することで、S3 や CloudFront などの他リソースに影響を与えず Lambda の環境変数 1 箇所だけ安全に更新できると確信してからデプロイできた。また、同じ Nova シリーズでも `nova-lite` は網羅的で丁寧な箇条書き、`nova-micro` は要点を絞った短い回答になる違いが確認できた。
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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
