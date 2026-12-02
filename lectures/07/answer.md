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
- STEP 4 の `cloudfront_distribution_id`：`E3HRVQBULFQJAA`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T04:10:45.623000+00:00 2026/12/02/[$LATEST]2ffb09f3e5264b948e588f0da86fd90d Using model: us.amazon.nova-lite-v1:0
2026-12-02T04:10:47.038000+00:00 2026/12/02/[$LATEST]2ffb09f3e5264b948e588f0da86fd90d Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I help you today? If you have any questions or need assistance with anything, feel free to ask and I'll do my best to provide you with helpful information and support. Whether you're looking for advice, information on a particular topic, or just want to chat, I'm here to help. \n\nIf you're interested in learning something new, I can provide you with information on a wide range of subjects, including science, history, technology, and more. If you're looking for advice on a personal matter, such as relationships, career decisions, or mental health, I can offer you general guidance and resources that may be helpful. \n\nRemember that while I'm here to provide information and support, it's always a good idea to consult with a qualified professional for personalized advice and guidance. I hope you find what you're looking for, and feel free to reach out if you have any further questions or need assistance in the future."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 201, "totalTokens": 202, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T04:10:47.041000+00:00 2026/12/02/[$LATEST]2ffb09f3e5264b948e588f0da86fd90d REPORT RequestId: d9b64015-ee34-4cf3-9043-7d7ef076d2cb    Duration: 3222.54 ms    Billed Duration: 3581 ms    Memory Size: 128 MB    Max Memory Used: 90 MB    Init Duration: 357.69 ms
```

- 気づき・疑問：Lambda の Bedrock 権限は，アクションが `InvokeModel` 系の 2 つに絞られている一方で，対象（`Resource`）は `"*"` で，どのモデルでも呼べる設定になっていた．


## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraform で simplechat（Cognito・API Gateway・Lambda・Bedrock・CloudFront・S3）を AWS に初回デプロイし，公開 URL でのログインと回答，未ログインの API の拒否，Lambda のログを確かめ，推論の月額を試算した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-02 13:10（日本時間）に画面から 1 回質問し，回答が返った．Lambda のログでは，使ったモデルは `us.amazon.nova-lite-v1:0`，トークン数は入力 1・出力 201（合計 202，`stopReason` は `end_turn`）だった．実行時間は 3222.54 ms（課金時間 3581 ms），メモリは 128 MB の設定に対して最大 90 MB を使った．`Init Duration` が 357.69 ms あるので，この呼び出しはコールドスタートだった．`Switching` の行は出ていないので，共有の Bedrock には切り替わらず，自分のアカウントの Bedrock を使った．
  - 公開範囲：
    - 画面の URL：URL を知っていれば誰でも開けるが，表示されるのはログイン画面で，使えるのは `allowed_emails` に書いたアドレスの利用者だけ．画面からのサインアップはできない（Cognito は管理者だけが利用者を作成する設定）．
    - API（`/chat`）：Cognito のトークンが必要．ログインせずに `curl` で呼ぶと `401`（`UnauthorizedException`）が返り，Lambda は呼ばれない．
    - 画面ファイルの S3 バケット：一般公開をすべて禁止していて，CloudFront 経由でだけ読める（設定は plan で確認）．
    - ログインしないとできないこと：チャット（Bedrock への質問）．
  - 構成：
    - 画面の配信（CDN）：CloudFront（`aws_cloudfront_distribution.website`，`aws_cloudfront_origin_access_control.website`）
    - 画面ファイルの保存：S3（`aws_s3_bucket.website`，パブリックアクセスのブロック・バケットポリシー・CORS の設定，`aws_s3_object` の 4 ファイル）
    - 利用者の認証：Cognito（`aws_cognito_user_pool.chatbot`，`aws_cognito_user_pool_client.chatbot`，`aws_cognito_user.allowed[0]`）
    - API の入口：API Gateway（`aws_api_gateway_rest_api.chatbot`．`/chat` に Cognito オーソライザー，ステージは `prod`）
    - アプリの処理：Lambda（`aws_lambda_function.chat`，実行ロール `aws_iam_role.chat_lambda`，Bedrock の呼び出し権限 `aws_iam_role_policy.chat_lambda_bedrock`）
    - 回答の生成：Bedrock（Nova Lite）．Terraform ではリソースを作らず，Lambda への権限と環境変数 `MODEL_ID` で指定する
    - ログ：CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`，保持期間 7 日）
  - 月額試算：
    - 前提：1 か月の質問数は 20,000 回（利用者 100 人 × 1 日 10 回 × 20 日）．1 回あたりのトークン数は STEP 5 のログの `usage` から入力 1・出力 201（1 回だけの測定で，会話の履歴は含まない）．モデルは `us.amazon.nova-lite-v1:0`．単価は Amazon Bedrock の料金ページの Nova Lite（us-east-1，オンデマンド）で，入力 $0.30・出力 $2.50（どちらも 100 万トークンあたり）．
    - 計算：20,000 ×（1 × $0.06 ÷ 1,000,000 ＋ 201 × $0.24 ÷ 1,000,000）≒ $0.97 / 月。入力分は約 $0.001 で、ほぼ出力分の費用.
    - 補足：入力が 200 トークンの質問なら約 $1.20 / 月．Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない．
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツール（Claude）を使った箇所：STEP の手順の案内，plan の読み方の説明，answer.md の下書き，月額試算の計算と単価の調査．
  - 自分で確かめた範囲：AWS のアカウント ID がポータルの表示と一致すること，plan の最後の行が追加 36・変更 0・削除 0 であること，ブラウザでログインして回答が返ること，未ログインの API が 401 になること，Lambda のログの内容（モデル・トークン数・実行時間），料金ページの単価が上の値と一致すること．
- 気づき・疑問：とても短い質問でも出力が 201 トークンになり，推論の費用はほぼ出力で決まった．出力の長さを抑えれば（`maxTokens`）費用も下がると思う．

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
