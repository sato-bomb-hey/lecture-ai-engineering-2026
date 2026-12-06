# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
  - ※ `allowed_emails` のアドレスの誤りを直すために plan を作り直し、`day7.tfplan` が上書きされたため、apply 後の state から `terraform state show -no-color aws_lambda_function.chat | sed -E '...'`（STEP 3 の手順 5 と同じ置き換え）で取得しました

```text
# aws_lambda_function.chat:
resource "aws_lambda_function" "chat" {
    architectures                  = [
        "x86_64",
    ]
    arn                            = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat"
    code_sha256                    = "9aZ+BU/jN1ZVWLociqKX6YSesmLjOEsGUNbSqNeEVFY="
    code_signing_config_arn        = null
    description                    = null
    filename                       = "./.build/chat_lambda.zip"
    function_name                  = "simplechat-chat"
    handler                        = "index.lambda_handler"
    id                             = "simplechat-chat"
    image_uri                      = null
    invoke_arn                     = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat/invocations"
    kms_key_arn                    = null
    last_modified                  = "2026-12-06T06:35:10.237+0000"
    layers                         = []
    memory_size                    = 128
    package_type                   = "Zip"
    publish                        = false
    qualified_arn                  = "arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:$LATEST"
    qualified_invoke_arn           = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat:$LATEST/invocations"
    region                         = "us-east-1"
    reserved_concurrent_executions = -1
    response_streaming_invoke_arn  = "arn:aws:apigateway:us-east-1:lambda:path/2021-11-15/functions/arn:aws:lambda:us-east-1:<ACCOUNT_ID>:function:simplechat-chat/response-streaming-invocations"
    role                           = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-chat-lambda-role"
    runtime                        = "python3.14"
    signing_job_arn                = null
    signing_profile_version_arn    = null
    skip_destroy                   = false
    source_code_hash               = "9aZ+BU/jN1ZVWLociqKX6YSesmLjOEsGUNbSqNeEVFY="
    source_code_size               = 4172
    source_kms_key_arn             = null
    tags                           = {}
    tags_all                       = {
        "Environment" = "Dev"
        "ManagedBy"   = "Terraform"
        "Project"     = "simplechat"
    }
    timeout                        = 30
    version                        = "$LATEST"

    environment {
        variables = {
            "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
            "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
        }
    }

    ephemeral_storage {
        size = 512
    }

    logging_config {
        application_log_level = null
        log_format            = "Text"
        log_group             = "/aws/lambda/simplechat-chat"
        system_log_level      = null
    }

    tracing_config {
        mode = "PassThrough"
    }
}
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
  - ※ その後、`allowed_emails` のアドレスの誤りを直して plan（`Plan: 1 to add, 0 to change, 1 to destroy.`、`aws_cognito_user` の作り直しだけ）を確かめてから apply し、`Apply complete! Resources: 1 added, 0 changed, 1 destroyed.` となりました
- STEP 4 の `cloudfront_distribution_id`：`E3QJ8TOBPA37JO`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（本文は `{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T06:51:24.555000+00:00 2026/12/06/[$LATEST]2b54afe962c445ab94ccc08bfbcdb457 Using model: us.amazon.nova-lite-v1:0
2026-12-06T06:51:27.656000+00:00 2026/12/06/[$LATEST]2b54afe962c445ab94ccc08bfbcdb457 Bedrock response: {"output": {"message": {"content": [{"text": "素晴らしい選択ですね！宿題を始める前に、以下のステップを踏むことで効率的に進めることができるかもしれません：\n\n1. **環境の準備**:\n    - 勉強に適した場所を選びます（静かで、明るく、快適な環境）。\n    - 必要な教科書、ノート、筆記用具を用意します。\n\n2. **タスクのリスト化**:\n    - すべての宿題をリストアップし、優先順位をつけます。\n    - 各タスクの完了に必要な時間を予想して、スケジュールを立てます。\n\n3. **目標設定**:\n    - 短期目標（例：1時間で2ページを終わらせる）と長期目標（例：今日中に全ての宿題を終わらせる）を設定します。\n\n4. **集中時間の設定**:\n    - 集中して取り組む時間を決めます（例：25分勉強、5分休憩という「ポモドーロ法」が効果的）。\n\n5. **休憩の計画**:\n    - 定期的に休憩を取り、リフレッシュします。\n\n6. **進捗の確認**:\n    - 各タスクを完了したら、チェックをつけていきます。\n\n宿題を進める中で、わからないことがあれば、遠慮なく質問してください。頑張ってください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 311, "totalTokens": 318, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T06:51:27.675000+00:00 2026/12/06/[$LATEST]2b54afe962c445ab94ccc08bfbcdb457 REPORT RequestId: 218b8bfc-f2a2-4515-b5ff-be20a3fed0aa	Duration: 4871.03 ms	Billed Duration: 5203 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 331.68 ms
```

- 気づき・疑問：
  - `terraform.tfvars` の `allowed_emails` にメールアドレスを打ち間違えて apply してしまい、招待メールが届きませんでした。アドレスを直して plan を作り直すと `1 to add, 0 to change, 1 to destroy` となり、`aws_cognito_user` だけが作り直され、Lambda や CloudFront には影響しないことを apply の前に確認できました。「plan を読んでから apply する」ことの意味を実感しました
  - 一方で、plan を同じ `day7.tfplan` に保存し直したため、STEP 3 の plan が上書きされて残りませんでした。記録として残したい plan は、ファイル名を分けて保存したほうがよいと思いました
  - 招待メールの送り直し（`admin-create-user --message-action RESEND`）で `UserNotFoundException` が出ましたが、原因は存在しないアドレスを指定したことでした。設定ファイルの値と、実際に入力した値を突き合わせることが大事だと感じました
  - ログの `usage` を見ると、1 回の質問は入力 7 トークン・出力 311 トークンで、出力のほうがずっと多いことが分かりました。`REPORT` では、実行時間が約 4.9 秒、メモリは 128 MB のうち 90 MB でした。待ち時間のほとんどは Bedrock の応答待ちと考えられ、Lambda の課金時間も応答の長さで決まりそうです
  - Codespaces ではなく、自分の PC の Dev Container（Docker Desktop）で演習しました。Windows の Git 設定（`core.autocrlf=true`）のままだと、シェルスクリプトの改行が CRLF になり、コンテナ内で動かなくなるため、`input` に変えてから取り直しました
  - 疑問：利用者が増えたときに、どこが最初にボトルネックになるのか（Bedrock の上限か、Lambda の同時実行数か）を知りたいです

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 5 までを終え、ログ・Terraform の定義・`terraform state list` をもとに、動作・公開範囲・構成・月額試算をまとめました
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

**動作**（STEP 5 の Lambda のログより）

| 項目 | 値 |
|---|---|
| 時刻 | 2026-12-06T06:51:24Z（質問の受付）〜 06:51:27Z（応答） |
| 使ったモデル | `us.amazon.nova-lite-v1:0`（自分のアカウントの Bedrock。共有の Bedrock には切り替わっていない） |
| トークン数 | 入力 7、出力 311、合計 318（会話の 1 回目） |
| 実行時間 | Duration 4871.03 ms（課金 5203 ms）、Init Duration 331.68 ms（コールドスタート） |
| メモリ | 128 MB のうち最大 90 MB を使用 |

**公開範囲**

| 対象 | 誰が使えるか | 根拠 |
|---|---|---|
| 画面の URL（CloudFront） | URL を知っていれば誰でも画面（HTML・JS・CSS）は開けます。HTTP は HTTPS に転送されます。国の制限はありません | `viewer_protocol_policy = "redirect-to-https"`、`geo_restriction` は `none` |
| 画面ファイルの S3 バケット | 直接は誰もアクセスできません。CloudFront（OAC）経由だけで読まれます | `aws_s3_bucket_public_access_block` ですべてブロック、`aws_cloudfront_origin_access_control` |
| ログイン | `allowed_emails` に書いたアドレスのユーザーだけです | `aws_cognito_user.allowed` |
| サインアップ | 誰もできません（画面に Create Account のタブもない） | `allow_admin_create_user_only = true` |
| チャットの API（`POST /chat`） | Cognito でログインしてトークンを持つ利用者だけです。ログインせずに呼ぶと API Gateway が `401 Unauthorized` を返し、Lambda は呼ばれません（STEP 5 で確認） | `authorization = "COGNITO_USER_POOLS"` |
| API の `OPTIONS` | 誰でも呼べます。ブラウザの CORS の事前確認用で、Lambda も Bedrock も呼びません | `authorization = "NONE"`（モックの応答） |

ログインしないとできないこと：チャットの質問を送り、Bedrock の回答を受け取ること（＝料金がかかる処理）。

**構成**（「演習で作るアプリ」の表の役割と、`terraform state list` のリソースの対応）

| 役割 | AWS のサービス | リソース |
|---|---|---|
| 画面の配信（CDN） | CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/..."]`（2 つ） |
| 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用の `aws_api_gateway_method.options` / `integration.options` / `integration_response.options` / `method_response.options` / `gateway_response.cors` |
| アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`（API Gateway からの呼び出しを許可）、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
| 回答の生成 | Bedrock（Nova Lite） | Bedrock 自体は Terraform で作らない。呼び出す権限が `aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel`、`bedrock:InvokeModelWithResponseStream`、共有の Bedrock 用の `sts:AssumeRole`）、モデル ID は `aws_lambda_function.chat` の環境変数 `MODEL_ID` |
| ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

`data.` で始まるもの（`data.archive_file.chat_lambda`、`data.aws_iam_policy_document.*` など）は、AWS にリソースを作らず、値を読み取ったり組み立てたりするだけのものです。

**月額試算**（推論＝Bedrock の分）

前提：

- 1 か月の質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
- 1 回あたりのトークン数：STEP 5 のログの `usage` から、入力 7・出力 311
- 単価（Amazon Nova Lite、us-east-1、オンデマンド）：入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークン（AWS Price List API の `USE1-NovaLite-input-tokens` と `USE1-NovaLite-output-tokens` で確認。`us.` のクロスリージョン推論でも、呼び出し元リージョンの単価）

計算：

- 1 回あたり = 7 × $0.06 / 1,000,000 ＋ 311 × $0.24 / 1,000,000 = $0.00000042 ＋ $0.00007464 = 約 $0.000075
- 月額 = 20,000 回 × $0.000075 = **約 $1.50 / 月**（1 ドル 150 円で約 225 円）

補足：

- 費用のほとんどは出力トークンです（出力の単価は入力の 4 倍で、トークン数も多い）
- 今回の値は会話の 1 回目です。会話を続けると、それまでの会話も入力に含まれるため、入力トークンは回を重ねるごとに増えます
- Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は、この試算に含めていません（無料利用枠を引く前の金額は別に確かめます）

- AI ツールを使った箇所と、自分で確かめた範囲：Claude Code を使いました。Bedrock の単価の取得（AWS Price List API）、`terraform state list` の結果と「演習で作るアプリ」の表との対応付け、Terraform の定義（`api_gateway.tf`・`frontend_hosting.tf`・`cognito.tf`）からの公開範囲の整理、月額の計算と記録の下書きです。ログの値、401 になること、ログインできるのは `allowed_emails` のアドレスだけであることは、自分で実行して確かめました
- 気づき・疑問：
  - 試算すると、推論の料金は月 20,000 回でも約 $1.5 と小さく、思っていたより安く感じました。その一方で、料金のほとんどは出力トークンで決まるため、回答を長くする指示や、会話の履歴をすべて送る作りにすると、費用が大きく変わりそうだと思いました
  - 公開範囲を整理すると、「画面は誰でも開けるが、お金がかかる処理（Lambda・Bedrock）は、ログインした人しか呼べない」という作りになっていました。認証を API Gateway で行うことで、ログインしていない呼び出しは Lambda まで届かず、料金もかからない点がよく考えられていると感じました
  - Bedrock 自体は Terraform で作らず、「呼び出す権限」と「モデル ID」だけを設定している点が、ほかのリソースと違うことに気づきました
  - 疑問：今回の試算には入れていない、Lambda・API Gateway・CloudFront などの料金は、同じ利用量だと推論と比べてどのくらいになるのでしょうか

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

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
- 削除後の確認：AWS CLI で、us-east-1 に `simplechat` の Lambda・API Gateway・Cognito ユーザープール・CloudWatch Logs のロググループ、S3 バケット、CloudFront ディストリビューションが、いずれも 0 件であることを確かめました
