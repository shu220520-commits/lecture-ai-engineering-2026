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
- STEP 4 の `cloudfront_distribution_id`："E1R68MBTOHPH4N"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
[{"text": "もちろんです！私は以下のことができます：\n\n1. **質問に回答する：** さまざまなトピックに関する質問に回答します（例：歴史、科学、技術、文化、言語など）。\n\n2. **情報提供：** 特定のトピックについて詳細な情報や説明を提供します。\n\n3. **文章作成：** エッセイ、レポート、ストーリー、またはビジネス文書などの文章を書くのを手伝います。\n\n4. **言語翻訳：** 主要な言語間の翻訳を行えます。\n\n5. **学習支援：** 勉強のアドバイスや特定の科目の理解を助ける説明を提供します。\n\n6. **プログラミングの質問：** プログラミング言語に関する質問やコードの解説をします。\n\n7. **アドバイス：** 一般的なアドバイス（例：キャリア、健康、生活習慣）を提供します。\n\n8. **クイズやテスト：** 特定のトピックに関するクイズやテストを作成します。\n\n9. **創造的なアイデア：** アイデア出しやブレインストーミングのお手伝い。\n\n10. **エンターテイメント：** ジョークやトリビアなど、楽しい情報を提供します。\n\n具体的に何をしたいのか教えていただければ、より具体的なサポートを提供できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 301, "totalTokens": 307, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

```

- 気づき・疑問：今回課題の最中に自分のメールアドレスを入力間違えしてテンポラリーパスワードのメールが届かないという事象が起こってしまった。実際の運用でも起こりうるミスであり、注意することが必要だと感じた。また、課題の通り進めただけではあるが、自分が想定していた以上に簡単に作成することができた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：質問に対して回答が問題なく生成できる。自分の能力を超えたことに対してできないと回答できる。
公開範囲：ほかアカウントや何も入力しない状態ではログインできない
構成：
| サービス | 役割 | 対応するリソース（中心） | 関連リソース |

| CloudFront | 画面を HTTPS で配信する（CDN） | `aws_cloudfront_distribution.website` | `aws_cloudfront_origin_access_control.website` |
| S3 | 画面のファイル（HTML/JS/CSS）を置く | `aws_s3_bucket.website` | `aws_s3_bucket_policy.website`<br>`aws_s3_bucket_public_access_block.website`<br>`aws_s3_bucket_cors_configuration.website`<br>`aws_s3_object.index_html`<br>`aws_s3_object.config_js`<br>`aws_s3_object.frontend[...]` |
| Cognito | ログインと利用者の管理 | `aws_cognito_user_pool.chatbot` | `aws_cognito_user_pool_client.chatbot`<br>`aws_cognito_user.allowed[0]` |
| API Gateway | API の入口。ログイン済みか確認して Lambda に渡す | `aws_api_gateway_rest_api.chatbot` | `aws_api_gateway_stage.prod`<br>`aws_api_gateway_deployment.chatbot`<br>`aws_api_gateway_authorizer.cognito`<br>`aws_api_gateway_resource.chat`<br>`aws_api_gateway_method.*` / `aws_api_gateway_integration.*` など |
| Lambda | チャットの処理を実行し、Bedrock を呼び出す | `aws_lambda_function.chat` | `aws_lambda_permission.api_gateway`<br>`aws_cloudwatch_log_group.chat_lambda`<br>`aws_iam_role.chat_lambda`<br>`aws_iam_role_policy_attachment.chat_lambda_basic` |
| Bedrock | 生成 AI で応答を作る | なし（AWS が提供するモデルを使うため、Terraform では作成しない） | `aws_iam_role_policy.chat_lambda_bedrock`（Lambda からの呼び出しを許可） |
月額試算：推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）で計算します.
質問数は２万回仮定
20,000　* (6*0.06USD/1M token+301*0.24USD/1M token)= 1.452 USD(233.37円)

- AI ツールを使った箇所と、自分で確かめた範囲：構成についてどのリソースがそれぞれどこに当てはまるかの確認をAIツールを使用して確認した。terraform state listを実行する際のエラーについて確認した。動作や公開範囲、月額試算については自分で検討した。


- 気づき・疑問：予想していたより月額試算が低く、個人で使用する想定であれば、金額はそれほど気にしなくてもよいのではないかと思った。質問を繰り返すと予想以上に質問Tokenが使われて、試算と合わなくなる可能性については気を付けなければならないと感じた。実際にLLMを使用したアプリを作成する場合には、入力Tokenの挙動について注意すべきと感じた。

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-●●●●●●●●●●●●●-us-east-1 を削除しました。
