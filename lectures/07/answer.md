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
- STEP 4 の `cloudfront_distribution_id`：E2YRZ5WQ77U5N6
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T06:36:15.195000+00:00 2026/12/05/[$LATEST]45f676f720984e44871decd65888995f Using model: us.amazon.nova-lite-v1:0
2026-12-05T06:36:17.063000+00:00 2026/12/05/[$LATEST]45f676f720984e44871decd65888995f Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はさまざまなことができるAIアシスタントです。以下にいくつかの例を挙げています：\n\n1. **情報提供**: 一般的な知識やトピックに関する質問に答えます。\n\n2. **言語サポート**: 英語や日本語だけでなく、他の多くの言語での会話や翻訳が可能です。\n\n3. **学習支援**: 数学、科学、歴史、文学などの学問的質問に対して説明や解説を提供します。\n\n4. **プログラミング**: コードの例示、デバッグのヒント、プログラミングに関する質問の回答ができます。\n\n5. **クリエイティブな支援**: 物語のアイデア、詩の作成、レシピの提案などクリエイティブな助言を提供します。\n\n6. **アドバイス**: 日常生活のアドバイス（例：勉強方法、キャリアプラン、健康管理）なども提供します。\n\n他にも色々なことができますので、具体的な質問やニーズがあれば、お知らせください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 221, "totalTokens": 230, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T06:36:17.074000+00:00 2026/12/05/[$LATEST]45f676f720984e44871decd65888995f REPORT RequestId: 969e4b7d-5999-4982-8c58-5a8a49b7421f       Duration: 3650.07 ms    Billed Duration: 3988 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 337.30 ms
```

- 気づき・疑問：
Terraformを使用することで、複数のAWSサービスをまとめて構築できることが分かった。また、ログからAIの回答に使用したトークン数や処理時間を確認できることを学んだ。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：AWS上に構築したチャットアプリの動作、公開範囲、構成を確認し、ログを基に月額費用を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
　　- 動作：2026年12月5日15時36分（日本時間）に動作を確認した。使用モデルはus.amazon.nova-lite-v1:0であり、入力9トークン、出力221トークン、合計230トークンであった。Lambdaの処理時間は3650.07msであった。
  - 公開範囲：画面はURLを知っていれば閲覧できるが、チャットの利用にはログインが必要である。ログインせずにAPIにアクセスするとHTTP/2 401が返された。また、新規ユーザーの登録は管理者に限定されている。
  - 構成：terraform state listを使用してリソースを確認した。
    - S3（aws_s3_bucket.website）：画面のファイルの保存
    - CloudFront（aws_cloudfront_distribution.website）：画面の配信
    - Cognito（aws_cognito_user_pool.chatbot）：ログイン認証
    - API Gateway（aws_api_gateway_rest_api.chatbot）：APIの受付
    - Lambda（aws_lambda_function.chat）：AIの呼び出し処理
    - Bedrock：AIによる回答の生成
    - IAM（aws_iam_role.chat_lambda）：権限の管理
    - CloudWatch（aws_cloudwatch_log_group.chat_lambda）：ログの保存
  - 月額試算：利用者100人、1日10回、月20日利用すると仮定し、月間質問数を20,000回とした。
    - 入力単価：100万トークンあたり0.06ドル
    - 出力単価：100万トークンあたり0.24ドル
    - 入力費用：20,000 × 9 ÷ 1,000,000 × 0.06 = 0.0108ドル
    - 出力費用：20,000 × 221 ÷ 1,000,000 × 0.24 = 1.0608ドル
    - 合計：1.0716ドル/月
    - 無料利用枠適用前の推論費用であり、その他のAWSサービスの費用は含まない。会話履歴が増えると費用も増加すると考えられる。
    - 参考：https://aws.amazon.com/bedrock/pricing/
    - 単価の出典：https://aws.amazon.com/blogs/machine-learning/customizing-text-content-moderation-with-amazon-nova/

- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを使用してコマンドの意味やログの内容、月額費用の計算方法を確認した。実際のコマンドの実行やチャットアプリの動作、ログの取得、リソース一覧の確認は自分で行った。
- 気づき・疑問：AIを利用したアプリは、複数のAWSサービスを組み合わせて構築されていることが分かった。また、ログから利用料金を試算できることを学んだ。会話が長くなった場合にどの程度費用が増えるのか気になった。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
