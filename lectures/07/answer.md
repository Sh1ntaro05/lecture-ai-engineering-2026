# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-d50c6818df944d5aac00b9f65b"
- STEP 4 の `cloudfront_distribution_id`："E37W6UICSC35IE"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）："https://zu89p5iueb.execute-api.us-east-1.amazonaws.com/prod/"
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T03:00:05.207000+00:00 2026/12/02/[$LATEST]3a1287a8a3f64331b08efc8d5de4c569 Using model: us.amazon.nova-lite-v1:0
2026-12-02T03:00:06.354000+00:00 2026/12/02/[$LATEST]3a1287a8a3f64331b08efc8d5de4c569 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I help you today? If you have any questions or need assistance with anything, feel free to ask and I'll do my best to provide you with useful information and guidance. Whether you're looking for advice, information on a particular topic, or just want to have a conversation, I'm here to help. So, what's on your mind? \nBut if you just wanted to say hi, I appreciate it and I'm here if you need anything!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 102, "totalTokens": 103, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T03:00:06.361000+00:00 2026/12/02/[$LATEST]3a1287a8a3f64331b08efc8d5de4c569 REPORT RequestId: e03a4eba-6326-4660-8bca-3443eb2db5b7    Duration: 3090.44 ms    Billed Duration: 3466 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 374.81 ms
2026-12-02T03:00:30.999000+00:00 2026/12/02/[$LATEST]3a1287a8a3f64331b08efc8d5de4c569 Using model: us.amazon.nova-lite-v1:0
2026-12-02T03:00:32.512000+00:00 2026/12/02/[$LATEST]3a1287a8a3f64331b08efc8d5de4c569 Bedrock response: {"output": {"message": {"content": [{"text": "This chatbot is powered by Open Assistant, an open source project that aims to create a large language model capable of understanding and generating natural language text. The project is a collaborative effort by a community of volunteers, and it is built on top of a variety of open source technologies, including the PyTorch deep learning framework and the Hugging Face Transformers library. The goal of Open Assistant is to make advanced natural language processing capabilities accessible to everyone, regardless of their technical expertise or resources. It is also designed to be transparent, with the project's code and data available to the public, so that anyone can inspect and improve the model. The project is still in development, but the team behind it is actively working to improve the model and expand its capabilities. If you're interested in learning more about Open Assistant or contributing to the project, you can visit the official website or join the community on GitHub."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 115, "outputTokens": 181, "totalTokens": 296, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T03:00:32.514000+00:00 2026/12/02/[$LATEST]3a1287a8a3f64331b08efc8d5de4c569 REPORT RequestId: 1ca37a22-814e-437e-99ed-ca064b100a42    Duration: 1514.83 ms    Billed Duration: 1515 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`maxTokens`を512から1024に変更.返事が長い場合に途中でと切れてしまうため．
- plan の差分（最後の行と、変わるリソース）：`0 to add, 1 to change, 0 to destroy.`
- 変更の前後の結果（同じ質問での違い）： 変更前は出力内容が途中で切れていたが，変更後は出力トークン数が804で512を超える出力をすることができることを確認した．
- 戻し方と、戻した結果：再び`maxTokens`を512にした．
```bash
git restore simplechat/lambda/index.py
cd simplechat/terraform
terraform plan -out=day7.tfplan
terraform apply day7.tfplan
```
戻した結果，また出力トークン数が512を超えて途中で途切れた．

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Gemini API（無料枠のキー）、`gemini-3.5-flash-lite`
- API の仕様（認証・リクエストとレスポンスの形）：
  - 呼び出し先：`POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent`
  - 認証：ヘッダー `x-goog-api-key`
  - リクエスト：`contents`（役割は `user`・`model`、本文は `parts[].text`）、`generationConfig`（`maxOutputTokens` 512、`temperature` 0.7、`topP` 0.9）
  - レスポンス：回答は `candidates[0].content.parts[].text`、終了理由は `candidates[0].finishReason`、トークン数は `usageMetadata`
  - 画面とやりとりする `conversationHistory` の役割は `assistant` のままにし、Gemini に送るときだけ `model` に変える
- API キーの渡し方：AWS CLI で Secrets Manager の `simplechat/gemini-api-key` に保存。Terraform は `data` でシークレットを参照し、Lambda の実行ロールにこのシークレットだけの `secretsmanager:GetSecretValue` を付け、環境変数 `GEMINI_SECRET_ARN` で ARN を渡す。Lambda は読み出したキーをグローバル変数に保持する
- plan の差分：`Plan: 1 to add, 1 to change, 0 to destroy.`（追加は `aws_iam_role_policy.chat_lambda_gemini_secret`、更新は `aws_lambda_function.chat` の `source_code_hash` と環境変数 `MODEL_ID`・`GEMINI_SECRET_ARN`）。Bedrock の権限は残した
- 観測した失敗と、その原因・修正の根拠（デプロイ前に、失敗の条件をわざと作って確かめた。`index.py` の試験では Secrets Manager を偽物に置き換え、Gemini API は実際に呼んだ）：

| 条件 | Gemini API の応答 | 原因と、コードでの扱い |
|---|---|---|
| `MODEL_ID` が Bedrock のモデル ID のまま | 404 `NOT_FOUND` | モデル名が違う。`terraform.tfvars` の `model_id` を変える。画面には 502 を返す |
| 不正な API キー | 400 `API_KEY_INVALID` | 認証の失敗でも 401 ではなく 400 だったので、本文の `reason` をログに残す。画面には 502 を返す |
| API キーのヘッダーなし（`curl`） | 403 `PERMISSION_DENIED` | 認証のヘッダー `x-goog-api-key` が必要 |
| Bedrock と同じ `messages` を送る（`curl`） | 400 `Unknown name "messages"` | 入力の形が違う。`contents` に変換する |
| 待ち時間の上限を 0.01 秒にする | （こちらで打ち切り） | 通常の上限は 25 秒（API Gateway の 29 秒より短くする）。画面には 504 を返す |

  429（利用の上限）は観測していない（コードでは画面に 429 を返す）。

- 画面からの確認（ログインして 2 問を送り、どちらも回答が返った）：

| 質問 | `finishReason` | 入力 / 出力トークン | Duration |
|---|---|---|---|
| 1 問目 | `MAX_TOKENS` | 20 / 508 | 4655 ms |
| 2 問目（会話の続き） | `MAX_TOKENS` | 550 / 508 | 5307 ms |

  どちらも `maxOutputTokens` 512 の上限で、回答が文の途中で切れた（HTTP は 200 なので、画面ではエラーにならない）。直すなら、`maxOutputTokens` を増やすか、短く答えるように指示する。今回はコードを変えていない。2 問目は会話の履歴が加わり、入力トークンが 20 から 550 に増えた。

- 動作の結果（Lambda のログなど）：`aws lambda invoke` で 2 問を送り、どちらも 200。ログインのトークンなしで API を呼ぶと 401。ログ（回答の本文は省略）：

| 質問 | `Using model:` | `finishReason` | 入力 / 出力トークン | Duration | Max Memory Used |
|---|---|---|---|---|---|
| Hello | `gemini-3.5-flash-lite` | `STOP` | 2 / 9 | 5722 ms（Init 335 ms） | 91 MB |
| 桃太郎の話を3行で教えて | `gemini-3.5-flash-lite` | `STOP` | 9 / 47 | 4010 ms | 91 MB |

- AI ツールを使った箇所：Claude Code が、コードと Terraform の変更、上の失敗の試験、シークレットの作成、plan・apply、`aws lambda invoke` とログの確認、この記録の下書きを行った。自分で確かめた範囲：公開 URL の画面にログインして質問し、回答が返ること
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
