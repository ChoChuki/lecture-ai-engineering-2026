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

- どこまで進んだか：発展2 の 2-1 まで（2-2 は未実施）
- やったこと：Terraform で simplechat（Cognito・API Gateway・Lambda・Bedrock・CloudFront・S3）を AWS に初回デプロイし，動作・公開範囲・構成を確かめて，推論の月額を試算した（基礎）．モデルを Nova Lite から Nova Micro に変えて比べ（実装），LLM の接続先を Gemini API に変えて元に戻し（発展1），Lambda のバージョンとエイリアスで Blue/Green を作って，カナリア（10%）・切り替え・切り戻し・Terraform を通さない切り戻しを行った（発展2 の 2-1）．最後に AWS のリソースを片付けた．
- 基礎の記録（動作・公開範囲・構成・月額試算．実装・発展1・発展2 は下の欄に書きます）：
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
    - 前提：1 か月の質問数は 20,000 回（利用者 100 人 × 1 日 10 回 × 20 日）．1 回あたりのトークン数は STEP 5 のログの `usage` から入力 1・出力 201（1 回だけの測定で，会話の履歴は含まない）．モデルは `us.amazon.nova-lite-v1:0`（第 1 世代の Amazon Nova Lite で，Nova 2 Lite ではない）．単価は Amazon Bedrock の料金ページの Amazon Nova Lite（us-east-1，オンデマンド，Standard）で，入力 $0.06・出力 $0.24（どちらも 100 万トークンあたり）．
    - 計算：20,000 ×（1 × $0.06 ÷ 1,000,000 ＋ 201 × $0.24 ÷ 1,000,000）≒ $0.97 / 月．入力分は約 $0.001 で，ほぼ出力分の費用．
    - 補足：入力が 200 トークンの質問なら約 $1.20 / 月．Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない．
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツール（Claude）を使った箇所：STEP の手順の案内，plan の読み方の説明，answer.md の下書き，月額試算の計算と単価の調査（基礎）．実装・発展1・発展2 の変更（`terraform.tfvars`，`index.py`，IAM，エイリアス化の 5 ファイル）を適用するコマンドと，plan の最後の行を確かめてから apply する確認用のスクリプト（`ExecutedVersion` の集計やログの集計を含む），判断の基準の案，結果の読み取り，片付けのコマンド．
  - 自分で確かめた範囲：AWS のアカウント ID がポータルの表示と一致すること，plan の最後の行が追加 36・変更 0・削除 0 であること，ブラウザでログインして回答が返ること，未ログインの API が 401 になること，Lambda のログの内容（モデル・トークン数・実行時間），料金ページの単価が上の値と一致すること．
  - 実装・発展1・発展2 で自分で確かめた範囲：桃太郎の回答を日本語版 Wikipedia「桃太郎」の導入部と照らして，Micro の回答の誤りを確かめたこと．発展1 の差分の行数（`git diff --stat`）と，Secrets Manager の権限の対象が 1 つのシークレットに絞られていること．発展2 の判断の基準に同意したこと（2026-12-05 18:46，Green を出す前）．各段階の plan の最後の行と差分の行が想定どおりか，呼び出し回数，ログ，切り戻しの時間を，自分の端末で実行して出力を確かめたこと．
  - 確かめていない範囲：AI が書いたコードやスクリプトの中身は，1 行ずつは読んでいない（実行前に内容を照合し，plan の最後の行を確かめ，実行結果で確かめた）．コードの読み込みは，あとで行う予定．
  - AI の誤り：発展2 の最初の変更で，AI が差分ファイルを書き写すときに行を落とし，`corrupt patch` のエラーで適用が止まった（ファイルは変わらなかった）．そこで `sed` で書き換える方法に変えて，やり直した．また，Terraform を通さない変更のあとの plan に `Objects have changed outside of Terraform` が出ると案内したが，出なかった．
- 気づき・疑問：
  - 基礎：とても短い質問でも出力が 201 トークンになり，推論の費用はほぼ出力で決まった．出力の長さを抑えれば（`maxTokens`）費用も下がると思う．
  - 実装：Micro は単価が約 42% 安いが，1 回ずつの比較では費用は約 19% しか下がらなかった（Micro の出力が長かったため）．回答にも誤りがあった．ただし Lite も別の呼び出しで誤った筋を答えたので，1 回ずつの比較では優劣は言えない．モデルを替えるなら，同じ質問を何回も送って比べる必要があると思う．
  - 発展1：接続先を替えても，変わったのは `index.py` の呼び出し部分と IAM・環境変数だけで，API Gateway・Cognito・画面は変わらなかった．キーは Secrets Manager に置き，環境変数には ARN だけを渡したので，state や Git にキーが残らない．応答に `thoughtSignature` が含まれていたが，なぜ必要か，履歴に戻す必要があるかは調べていない．
  - 発展2：バージョンには作ったときの設定（環境変数）が固定されるので，`terraform.tfvars` の `model_id` を見ただけでは，いま利用者に届くモデルは分からない（今回は tfvars が micro のままで，バージョン 1 は lite を使った）．ログの `Using model:` で確かめる必要がある．Terraform 経由の切り替え・切り戻しは 28〜29 秒，AWS CLI は 1.4 秒だった．速さと，plan で差分を確かめられて履歴が残ることの兼ね合いだと思う．カナリアの Green は 4 回（コールドスタートを除くと 3 回）で，判断の根拠としては少なかった．件数の下限や質問の種類も，判断の基準に入れておくとよいと思う（疑問：どこまで増やせば十分と言えるのか）．

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - 変更したところ：`simplechat/terraform/terraform.tfvars` の `model_id` を，`us.amazon.nova-lite-v1:0`（Nova Lite．以下 Lite）から `us.amazon.nova-micro-v1:0`（Nova Micro．以下 Micro）に 1 か所だけ変えた．ほかのファイルは変えていない．
  - 理由：Amazon Bedrock の料金ページでは，Micro の単価が Lite より入力・出力とも約 42% 安い（Lite は入力 $0.06・出力 $0.24，Micro は入力 $0.035・出力 $0.14．どちらも 100 万トークンあたり）．このアプリはテキストだけを扱うので，Micro に変えて，費用がどれだけ下がるか，回答の質が落ちないかを確かめたかった．
  - モデルを変えるときの確認：権限は，Lambda の Bedrock 権限の対象（`Resource`）が `"*"` なので，変更は不要だった．API の形式は，Micro も Lite と同じ Nova 系で，`index.py` が送るリクエストのまま使えるので，`index.py` は変えていない．料金は上のとおり．
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース：`aws_lambda_function.chat` の 1 つだけで，`will be updated in-place`（作り直さずに，その場で更新）．変わるのは環境変数 `MODEL_ID` だけで，出力の `model_id` も同じ値に変わる．作成・削除・置き換えはなかったので，そのまま apply した（apply の最後の行は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）．

```text
  # aws_lambda_function.chat will be updated in-place
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
Plan: 0 to add, 1 to change, 0 to destroy.
```

- 変更の前後の結果（同じ質問での違い）：
  - 条件：同じ質問「桃太郎の話を3行で教えて」（会話の履歴なし）を，画面ではなく `aws lambda invoke` で 1 回ずつ送った（入力を完全に同じにするため）．どちらも `Init Duration` が出ているので，コールドスタートだった．ログは下に貼る（変更前は Lite の 2026-12-02 15:55，変更後は Micro の 16:04，どちらも日本時間）．
  - トークン数：入力はどちらも 11．出力は Lite が 53，Micro が 75（合計は 64 と 86）．
  - 実行時間：`Duration` は Lite が 2914.09 ms，Micro が 2740.74 ms で，ほとんど差はない（課金時間は 3190 ms と 3077 ms）．`Using model` から `Bedrock response` までの，Bedrock を呼んでいる時間は，Lite が約 1.18 秒，Micro が約 1.01 秒だった．最大メモリはどちらも 90 MB．
  - 1 回あたりの推論費用（上の単価で計算）：Lite は 11 × $0.06 ÷ 1,000,000 ＋ 53 × $0.24 ÷ 1,000,000 ≒ $0.0000134，Micro は 11 × $0.035 ÷ 1,000,000 ＋ 75 × $0.14 ÷ 1,000,000 ≒ $0.0000109 で，Micro のほうが約 19% 安い．Micro は出力が長かったので，単価の差（約 42%）ほどは下がらなかった．
  - 回答の内容：Lite は，桃から生まれた少年が鬼を倒して村を救う，というあらすじで，大きな誤りはなかった．Micro は「大きな桃から霊獣たちが現れ」「桃から出てきた霊獣たちと家族のように暮らす」と書いていたが，日本語版 Wikipedia「桃太郎」の導入部では，桃から生まれたのは男の子の桃太郎で，お供はイヌ・サル・キジとされている．霊獣が桃から出てくる話ではないので，Micro の回答には話の内容に誤りがあった．どちらも 3 文にまとまっていた．
  - 注意：測定は 1 回ずつで，`temperature` は 0.7 なので，同じ質問でも出力は毎回変わる．実際，Lite に戻したあとの呼び出しでは出力が 65 トークンで，1 回目の 53 と違った．さらに，発展1 のあとで Lite に戻したときの呼び出し（2026-12-02 17:26）では，出力が 95 トークンになり，桃から生まれた話ではなく，老夫婦の息子が鬼にさらわれる話を書いた（導入部の筋と合わない）．同じ Lite でも回答の質は呼び出しごとに変わるので，上の 1 回ずつの比べ方では，Micro のほうが質が低いとは言い切れない．出力トークン数や実行時間の差も，モデルの違いによるものかは，この測定だけでは言えない．

```text
2026-12-02T06:55:04.578000+00:00 2026/12/02/[$LATEST]40322c5b5c5e4172b6d9f548f02e05bc Using model: us.amazon.nova-lite-v1:0
2026-12-02T06:55:05.754000+00:00 2026/12/02/[$LATEST]40322c5b5c5e4172b6d9f548f02e05bc Bedrock response: {"output": {"message": {"content": [{"text": "昔、ある村に桃太郎という少年が生まれました。彼は巨大な桃から生まれたので、桃太郎と呼ばれました。桃太郎は悪鬼退治に出かけ、悪鬼たちを倒して村を救いました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 53, "totalTokens": 64, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T06:55:05.760000+00:00 2026/12/02/[$LATEST]40322c5b5c5e4172b6d9f548f02e05bc REPORT RequestId: 605ed8fe-c018-4ced-8bf9-484820d5aea7    Duration: 2914.09 ms Billed Duration: 3190 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 275.14 ms
2026-12-02T07:04:20.666000+00:00 2026/12/02/[$LATEST]50d2e00fd5714a2a893c43a0f095b1a0 Using model: us.amazon.nova-micro-v1:0
2026-12-02T07:04:21.672000+00:00 2026/12/02/[$LATEST]50d2e00fd5714a2a893c43a0f095b1a0 Bedrock response: {"output": {"message": {"content": [{"text": "桃太郎は、大きな桃から霊獣たちが現れ、悪鬼を倒す旅に出ます。仲間たちと共に鬼の住む島に辿り着き、鬼を打ち倒して村を救います。そして無事帰宅し、桃から出てきた霊獣たちと家族のように暮らすようになります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 75, "totalTokens": 86, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T07:04:21.674000+00:00 2026/12/02/[$LATEST]50d2e00fd5714a2a893c43a0f095b1a0 REPORT RequestId: 59c60b9a-8214-4013-a2ba-41579edbca10    Duration: 2740.74 ms Billed Duration: 3077 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 336.22 ms
```

- 戻し方と、戻した結果：
  - 戻し方：`terraform.tfvars` は Git に入っていないので，`git restore` は使えない．`model_id` の行を `sed` で `us.amazon.nova-lite-v1:0` に書き戻し，もう一度 plan と apply をした．
  - plan の最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`（`MODEL_ID` が `nova-micro` から `nova-lite` に戻るだけ）．apply の最後の行：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
  - 戻したあと：`terraform plan` は `No changes. Your infrastructure matches the configuration.` になった．ログの `Using model:` も Lite に戻っている（2026-12-02 16:10 の呼び出し）：

```text
2026-12-02T07:10:37.998000+00:00 2026/12/02/[$LATEST]df7c78a9d5024fb591828a58ef2becff Using model: us.amazon.nova-lite-v1:0
```

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  - 接続先：Google の Gemini API（外部の LLM API）．Lambda から HTTPS で `generateContent` を呼ぶ．Bedrock を呼ばなくなったので，共有の Bedrock への切り替えも使われない．
  - モデル：`gemini-3.5-flash-lite`．`terraform.tfvars` の `model_id` に書き，今までと同じ環境変数 `MODEL_ID` で Lambda に渡した．
  - 変えたファイル：`simplechat/lambda/index.py`（72 行を追加）と `simplechat/terraform/lambda.tf`（22 行を追加）．既存の Bedrock のコードは消さずに，`MODEL_ID` が `gemini` で始まるときだけ Gemini を呼ぶ分岐を足した（`git diff --stat` は 2 files changed，94 insertions，削除はなし）．
- API の仕様（認証・リクエストとレスポンスの形）：
  - 呼び出し：`POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent`．Python の標準ライブラリ `urllib.request` で書いたので，パッケージは追加していない．
  - 認証：ヘッダー `x-goog-api-key` にキーを入れる（Bedrock は Lambda の実行ロール，つまり IAM で認証していた）．
  - リクエスト：`contents` に会話の履歴を入れる．役割は `user` と `model`，本文は `parts: [{"text": ...}]`．生成の設定は `generationConfig`（`maxOutputTokens` 512，`temperature` 0.7，`topP` 0.9．Bedrock の `inferenceConfig` と同じ値）．画面とやりとりする履歴の役割は `assistant` のままにして，Gemini に送るときだけ `model` に変えた．
  - レスポンス：回答は `candidates[0].content.parts[0].text`，終了の理由は `finishReason`（今回は `STOP`），トークン数は `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`・`totalTokenCount`）．実際のログでは，`parts[0]` に `text` と `thoughtSignature` が一緒に入っていた．コードは `text` だけを使っている．
- API キーの渡し方：
  - 保存：Terraform を通さずに，AWS CLI で Secrets Manager に保存した（シークレット名 `simplechat/gemini-api-key`）．Terraform の変数や `aws_secretsmanager_secret_version` で渡すと state に平文で残るので，使っていない．キーは Codespaces の環境変数 `GEMINI_API_KEY` から渡したので，コマンドにも画面にも書いていない．
  - 権限など：`lambda.tf` に，`data "aws_secretsmanager_secret"`（名前から探すだけで，キーの値は state に入らない），`aws_iam_role_policy.chat_lambda_gemini_secret`（このシークレット 1 つだけを対象にした `secretsmanager:GetSecretValue`），Lambda の環境変数 `GEMINI_SECRET_ARN`（ARN だけを渡す）を追加した．Bedrock の呼び出し権限は，使わなくなるが，すぐ元に戻すので外していない．
  - 読み出し：`index.py` が `get_secret_value` でキーを読み，グローバル変数に入れて，その Lambda が動いている間は使い回す．キーはヘッダーにだけ入れ，ログには書かない．
  - plan と apply：plan の最後の行は `Plan: 1 to add, 1 to change, 0 to destroy.`．追加は IAM ポリシー 1 つ，変更は `aws_lambda_function.chat` の 1 つ（環境変数 `GEMINI_SECRET_ARN` の追加，`MODEL_ID` の変更，`source_code_hash`）で，削除・置き換えはなかった．IAM ポリシーの対象がこのシークレット 1 つだけであることを確かめてから apply した．apply の最後の行は `Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`
- 観測した失敗と、その原因・修正の根拠：
  - 観測した失敗：なし．Lambda から呼んだ 2 回とも `status: 200` で，ログに `Gemini API error:` や `Error:` の行は出なかった．キーの読み出し，429（無料枠のレート制限），timeout のどれにも当たらなかった．
  - 先に入れた備えと，その根拠（問題文の「合わせること」の表ごと）：
    - 認証・権限（401・403）：キーはヘッダーで渡す．権限は，plan でシークレット 1 つだけに絞られていることを確かめてから apply した．
    - 入力（400・422）：役割を `assistant` から `model` に変えて `contents` を作る．会話が `user` から始まることは，既存の `parse_request` が保証している．
    - 出力（空の回答）：`candidates` や `parts` が空のときは，Bedrock のときと同じ `No response content from the model` で 500 にして，ログに残す．今回の `usageMetadata` は，合計が入力と出力の和（9 + 47 = 56，17 + 7 = 24）で，`finishReason` は `STOP` だった．512 トークンの上限を思考で使い切って，回答が空になることはなかった．
    - 利用の上限（429）：HTTP のステータスと本文を `Gemini API error:` としてログに残してから，エラーにする（キーはヘッダーにあるので，ログには出ない）．
    - 時間（timeout）：Gemini への接続の待ち時間を 25 秒にして，API Gateway の上限（29 秒）より短くした．
  - 失敗ではないが気づいたこと：質問は「3行で」だったが，Gemini は 1 文だけで答えた．実装で使った Nova の Lite・Micro は 3 文だった．`finishReason` は `STOP` で，出力も 47 トークンしかないので，上限で切れたのではない．連携の不具合ではなく，モデルが指示にどこまで従うかの違いだと考える．
- 動作の結果（Lambda のログなど）：
  - 条件：実装と同じく，画面ではなく `aws lambda invoke` で送った（2026-12-02 17:17，日本時間）．apply の直後で，1 回目は `Init Duration` が出ているのでコールドスタート，2 回目はウォームスタートだった．テスト 1 は実装と同じ質問「桃太郎の話を3行で教えて」（履歴なし），テスト 2 は会話の履歴あり（user「私の名前は太郎です」，assistant「こんにちは，太郎さん」，質問「私の名前は何ですか？」）．
  - テスト 1：`status: 200`．回答は，桃から生まれた桃太郎が，犬・猿・キジを仲間にして鬼ヶ島で鬼を退治する，という 1 文だった（全文は下のログ）．日本語版 Wikipedia「桃太郎」の導入部（桃から生まれたのは桃太郎，お供はイヌ・サル・キジ，鬼ヶ島へ鬼退治に行く）と合っている．宝を持ち帰る以降は，導入部に書かれていないので確かめていない．トークン数は入力 9・出力 47（合計 56）．
  - テスト 2：`status: 200`．回答は「あなたの名前は太郎さんです」で，履歴が `contents` に正しく渡っている（`assistant` から `model` への変換が働いている）．トークン数は入力 17・出力 7（合計 24）．
  - 時間：テスト 1 は `Duration` 3155.89 ms（課金時間 3433 ms，`Init Duration` 276.47 ms）で，`Using model` から `Gemini response` までが約 1.45 秒．この中に，最初のキーの読み出しが入っている．テスト 2 は `Duration` 344.11 ms，同じ区間が約 0.33 秒で，キーは使い回されている．実装の Nova Lite（Bedrock を呼んでいる時間が約 1.18 秒，コールドスタート）と比べると，テスト 1 は同じくらいの 1 秒台だった．ただし出力の長さが違う（47 トークンと 7 トークン）ので，テスト 2 の速さは単純には比べられない．最大メモリは 92 MB（設定は 128 MB）．
  - 費用：Bedrock を呼んでいないので，Bedrock の料金はかからない．代わりに，Secrets Manager のシークレットの保存料（1 件あたり月 $0.40）がかかる（片付けで削除する）．Gemini API 側の料金は確かめていない．
  - ログ（`thoughtSignature` の値は長いので `…（省略）` に置き換えた）：

```text
2026-12-02T08:17:32.638000+00:00 2026/12/02/[$LATEST]099a23d1473b459aa2526e815e71d3db Using model: gemini-3.5-flash-lite
2026-12-02T08:17:34.084000+00:00 2026/12/02/[$LATEST]099a23d1473b459aa2526e815e71d3db Gemini response: {"candidates": [{"content": {"parts": [{"text": "桃から生まれた桃太郎が、犬・猿・キジを仲間にして鬼ヶ島へ行き、見事に鬼を退治して宝を持ち帰り、おじいさんとおばあさんと幸せに暮らしました。", "thoughtSignature": "…（省略）"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 9, "candidatesTokenCount": 47, "totalTokenCount": 56, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 9}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "HdQPa_uNIaqF1sgPq-as2Qw"}
2026-12-02T08:17:34.097000+00:00 2026/12/02/[$LATEST]099a23d1473b459aa2526e815e71d3db REPORT RequestId: 1f5bdfa9-aad4-44cd-8687-84ed3ab59e59    Duration: 3155.89 ms Billed Duration: 3433 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 276.47 ms
2026-12-02T08:17:36.352000+00:00 2026/12/02/[$LATEST]099a23d1473b459aa2526e815e71d3db Using model: gemini-3.5-flash-lite
2026-12-02T08:17:36.677000+00:00 2026/12/02/[$LATEST]099a23d1473b459aa2526e815e71d3db Gemini response: {"candidates": [{"content": {"parts": [{"text": "あなたの名前は太郎さんです。", "thoughtSignature": "…（省略）"}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 17, "candidatesTokenCount": 7, "totalTokenCount": 24, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 17}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "INQPa-XLGbego_UP6qaOWA"}
2026-12-02T08:17:36.696000+00:00 2026/12/02/[$LATEST]099a23d1473b459aa2526e815e71d3db REPORT RequestId: 744df873-a59f-454a-a855-28256c276aa3    Duration: 344.11 ms  Billed Duration: 345 ms Memory Size: 128 MB     Max Memory Used: 92 MB
```

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - 戻し方：`git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` で 2 つのファイルを戻した（そのあとの `git status --short` には何も出なかったので，ほかに変えたファイルはない）．`terraform.tfvars` は Git に入っていないので，`model_id` の行を `sed` で `us.amazon.nova-lite-v1:0` に書き戻した．
  - plan：変わるのは 2 つだけで，`aws_iam_role_policy.chat_lambda_gemini_secret will be destroyed`（Secrets Manager の権限が外れる）と `aws_lambda_function.chat will be updated in-place`（環境変数と `source_code_hash`）．最後の行は `Plan: 0 to add, 1 to change, 1 to destroy.`
  - apply の最後の行：`Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`
  - 戻したあと：`terraform plan` は `No changes. Your infrastructure matches the configuration.` になった．実装と同じく，画面ではなく `aws lambda invoke` で同じ質問を送ると `status: 200` で，ログの `Using model:` は `us.amazon.nova-lite-v1:0` に戻っていた（2026-12-02 17:26，日本時間）．Secrets Manager のシークレットは残してあり，片付けで削除する．
  - 注意：この回答は，桃から生まれた話ではなく，老夫婦の息子が鬼にさらわれる話になっていて，日本語版 Wikipedia「桃太郎」の導入部の筋と合わない（出力は 95 トークン）．同じ Lite でも呼び出しごとに回答が変わる例で，実装 の「注意」にも書いた．

```text
2026-12-02T08:26:16.942000+00:00 2026/12/02/[$LATEST]f6bccbf530f34ee1acb810d781ea010f Using model: us.amazon.nova-lite-v1:0
2026-12-02T08:26:18.342000+00:00 2026/12/02/[$LATEST]f6bccbf530f34ee1acb810d781ea010f Bedrock response: {"output": {"message": {"content": [{"text": "桃太郎は、ある日、鬼に村を荒らされた老夫婦から助けを求められます。老夫婦は、生まれたばかりの息子を鬼にさらわれ、助けを求めます。桃太郎は、犬、猿、雉の助けを借りて鬼退治に向かい、鬼たちを倒して老夫人の息子を取り戻し、平和を取り戻します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 95, "totalTokens": 106, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T08:26:18.363000+00:00 2026/12/02/[$LATEST]f6bccbf530f34ee1acb810d781ea010f REPORT RequestId: 05f70e71-0f37-4a4f-8fda-0202d1d7375f    Duration: 3230.66 ms Billed Duration: 3508 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 277.18 ms
```

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - 2026-12-05 18:46（日本時間）に，Blue（今のバージョン 1，Nova Lite）と Green（これから作る新しいバージョン）を比べる 4 項目を，Green を出す前に決めた．カナリアのあと，この 4 項目に照らして，切り替えか切り戻しかを決める．
    1. Green のログの `Error` の行が 0 件．
    2. コールドスタートを除いた `Duration` の中央値が，Green は Blue の 2 倍以内．
    3. Green の回答が空でなく，`stopReason` が `end_turn` で，質問（`Hello`）に沿ったあいさつになっている．
    4. Green の呼び出しが 3 回以上ある．3 回未満なら，30 回ずつ追加で呼ぶ（最大 3 ラウンド）．
- 2-1 Green の変更：
  - Green の変更は 1 か所だけ：`terraform.tfvars` の `model_id` を，すでにある行を書き換えて，`us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` にした．あわせて，`stable_version = "1"` と `canary_weight  = 0.1` の 2 行を加えた．
  - エイリアス化のためのコード変更は，Green を出す前に，別の段階として適用した（5 ファイル）：`lambda.tf` に `publish = true`（設定を変えるたびにバージョンを作る），`lambda_alias.tf` を新規作成（エイリアス `live`．`stable_version` と `canary_weight` で行き先と振り分けを決める），`variables.tf` に変数 `stable_version`・`canary_weight`，`outputs.tf` に `chat_lambda_latest_version`，`api_gateway.tf` の呼び出し先と Lambda の許可をエイリアスに変更．
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（apply：`Apply complete! Resources: 3 added, 3 changed, 2 destroyed.`）．適用後，最新のバージョンは 1，エイリアス `live` は 1 を指し，`routing` は空．API Gateway の `test-invoke-method` は 200，ログインなしの `POST` は 401 だった．
  - カナリア（Green に 10%）：`Plan: 0 to add, 2 to change, 0 to destroy.`（`aws_lambda_function.chat` と `aws_lambda_alias.live` の更新．apply：`Apply complete! Resources: 0 added, 2 changed, 0 destroyed.`）．適用後，エイリアスは `version = "1"` のままで，`AdditionalVersionWeights` が `"2": 0.1` になった．
  - 切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version` が `"1" -> "2"`，`routing_config` が消える．apply：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version` が `"2" -> "1"`．apply：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - 回数：エイリアス `live` を `aws lambda invoke` で 30 回呼び，`ExecutedVersion` を数えた．バージョン 1（Blue）が 26 回，バージョン 2（Green）が 4 回で，Green が 3 回以上あったので，追加の呼び出しは要らなかった（1 ラウンドで終了）．画面ではなく `aws lambda invoke` を使ったのは，実装と同じく，入力を同じにして，確実に数えるため．
  - ログで見た違い（30 回分）：
    - Blue（バージョン 1，`us.amazon.nova-lite-v1:0`）：`Error` の行 0，`Switching` の行 0，空の回答 0，`stopReason` はすべて `end_turn`（26 回）．コールドスタートを除いた `Duration` の中央値は 546 ms（25 回，370〜898 ms），コールドスタートは 1 回で 3418 ms．出力トークンは平均 62（38〜213）．
    - Green（バージョン 2，`us.amazon.nova-micro-v1:0`）：`Error` の行 0，`Switching` の行 0，空の回答 0，`stopReason` はすべて `end_turn`（4 回）．中央値は 373 ms（3 回，338〜418 ms），コールドスタートは 1 回で 2441 ms．出力トークンは平均 41（31〜54）．
    - 回答は，どちらも `Hello! How can I assist you today?` で始まるあいさつだった．`Using model:` の行で，バージョン 1 は Lite，バージョン 2 は Micro を使ったことが分かった．
  - 限界：Green は 4 回（コールドスタートを除くと 3 回）しかなく，中央値は目安にすぎない．ただし，Green でいちばん遅かった 418 ms も，Blue の中央値 546 ms より速かった．質問は `Hello` だけなので，知識を問う質問（実装の桃太郎）での回答の質は，この確認では分からない．
- 2-1 切り替えたか、切り戻したか、その理由：
  - 切り替えた．4 項目をすべて満たしたため：① `Error` の行は 0 件（`Switching` の行も 0 件），② Green の中央値 373 ms は Blue の 546 ms の 2 倍以内（Blue より速い），③ Green の 4 回とも回答は空でなく `end_turn`，④ Green は 4 回で 3 回以上．あわせて，Micro は単価が Lite より約 42% 安く，出力も短かった（平均 41 トークン，Blue は 62）．
  - 切り替えたあとは，`stable_version = "2"`，`canary_weight = 0` で，エイリアスは `version = "2"`，`routing` は空になり，30 回の呼び出しはすべてバージョン 2 だった．
  - そのあと，切り戻しの時間を測るために，意図的に切り戻した（問題が起きたからではない）．
- 2-1 切り戻しにかかった時間：
  - Terraform で `stable_version = "1"` に戻して，plan と apply をした合計が 28 秒（tfvars を書き換えてから apply が終わるまで．plan 16 秒，apply 12 秒）．そのうち `aws_lambda_alias.live` の更新そのものは 2 秒で，残りは Terraform 側の処理（状態の読み書きなど）にかかった時間と考えられる．切り替えのときは，plan と apply の合計が 29 秒だった．
  - 戻したあと：エイリアスは `version = "1"` になり，30 回の呼び出しはすべてバージョン 1．ログの `Using model:` は 30 回とも `us.amazon.nova-lite-v1:0` で，`terraform.tfvars` の `model_id` が `nova-micro` のままでも，バージョン 1 には作ったときの設定が固定されていた．最後の `terraform plan` は `No changes. Your infrastructure matches the configuration.` だった．
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - 操作：`aws lambda update-alias --function-name "${FN}" --name live --function-version 2` で，エイリアスを AWS CLI から直接バージョン 2 に変えた（課題文の例のとおり）．かかった時間は 1.441 秒（`time`）で，Terraform 経由の 28 秒よりずっと短い．直後の 10 回の呼び出しは，すべてバージョン 2 だった．
  - そのあとの `terraform plan`：`# aws_lambda_alias.live will be updated in-place`，`~ function_version = "2" -> "1"`，最後の行は `Plan: 0 to add, 1 to change, 0 to destroy.`（実物はバージョン 2，コードの `stable_version` は `"1"`）．grep で見た範囲では，`Objects have changed outside of Terraform` の表示は出ず，コードに合わせて戻す差分として表示された．
  - どちらにそろえたか：コードに実物を合わせた（`terraform apply`，12 秒，`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）．そのあと，10 回の呼び出しはすべてバージョン 1 で，`terraform plan` は `No changes.` だった．
  - 理由：今回の手動の変更は，記録も確認もなく，故障への対応でもなかった．コードは Git に履歴が残り，あとから確認できる状態なので，そちらを正とした．放っておいても，次の `terraform apply` で元に戻される．逆に，本当に障害が起きて，AWS CLI で安全なバージョンへ緊急に切り戻したのなら，すぐにコードを実物に合わせる（`stable_version` を書き換える）べきだと考える．そうしないと，次の `terraform apply` で，障害のあるバージョンに戻ってしまう．
- 2-2 使った AI と、指示（貼り付け）：未実施（2-2 には取り組まなかった．理由は，この欄の一番下に書く）
- 2-2 ① デプロイの報告と、自分の判断：未実施
- 2-2 ② カナリアの状況の報告と、自分の判断：未実施
- 2-2 ③ 切り替えの報告と、自分の判断：未実施
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：未実施．問題文の「できたところまでを提出します」に従って，2-1 までで提出する．2-2 には，確認を求める AI エージェントを Codespace に用意する必要があり，今回は用意しなかった．

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：記録が残っておらず，転記できなかった（`terraform plan -destroy -out=destroy.tfplan` で作った計画を `terraform apply destroy.tfplan` で実行した．`terraform destroy` と同じ削除で，`yes` を入力する手順だけを省いた）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-（アカウント ID）-us-east-1 を削除しました`（行末の句点は省いた．確認のためバケット名を入力して実行し，実行後に `aws s3api head-bucket` でバケットが存在しないことを確かめた）
- そのほか：発展1 で Secrets Manager に保存したシークレットは，`aws secretsmanager delete-secret --secret-id simplechat/gemini-api-key --force-delete-without-recovery` で削除した．AWS マネジメントコンソールの代わりに AWS CLI で，Lambda・S3・CloudFront・API Gateway・Cognito・CloudWatch Logs・Secrets Manager に `simplechat` のリソースが残っていないことを確かめた（どれも 0 件）．Codespace の中の Terraform のファイルは，発展2 の前の状態に戻した．