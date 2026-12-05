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
      + source_code_hash               = "yr8KS91rKOG5qhpSU52R/WVXcLel5qjRTdAml51NOro="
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
- STEP 4 の `cloudfront_distribution_id`：`E297EUSK4H544G`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T02:53:18.155000+00:00 2026/12/05/[$LATEST]6102d79662634246b4da6ac3001c9229 Using model: us.amazon.nova-lite-v1:0
2026-12-05T02:53:19.377000+00:00 2026/12/05/[$LATEST]6102d79662634246b4da6ac3001c9229 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの天気情報は提供できません。天気については、お住まいの地域の天気予報ウェブサイトやアプリをご確認ください。例えば、日本の場合は、ウェザーニュース、tenki.jp、Yahoo!天気などを利用すると良いでしょう。また、スマートフォンの天気アプリも便利です。具体的な地域名を教えていただければ、一般的な天気予報の見方についてアドバイスすることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 103, "totalTokens": 110, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T02:53:19.398000+00:00 2026/12/05/[$LATEST]6102d79662634246b4da6ac3001c9229 REPORT RequestId: 5700f8d6-5786-4589-b0f7-be662f8c40bb	Duration: 3006.72 ms	Billed Duration: 3352 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 344.33 ms
2026-12-05T02:53:47.066000+00:00 2026/12/05/[$LATEST]6102d79662634246b4da6ac3001c9229 Using model: us.amazon.nova-lite-v1:0
2026-12-05T02:53:47.581000+00:00 2026/12/05/[$LATEST]6102d79662634246b4da6ac3001c9229 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need help with something, feel free to ask. Whether it's about a specific topic, a problem you're facing, or just looking for some information, I'm here to help. 😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 115, "outputTokens": 57, "totalTokens": 172, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T02:53:47.583000+00:00 2026/12/05/[$LATEST]6102d79662634246b4da6ac3001c9229 REPORT RequestId: 7527d84e-90fc-4e1e-ac18-9f765884b2e5	Duration: 517.41 ms	Billed Duration: 518 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：CloudFrontのURLにログインして、ハーランドの所属チームについて複数回質問した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - CloudFront経由でLambdaにアクセスし、AIからの応答を確認した
  - AIからの応答内容を確認し、期待通りの回答が得られた。2025年の所属情報は分からないようだったので、学習は2024以前までの情報に基づいていると考えられる。
  - 公開範囲はURLを知っている人なら誰でもアクセス可能である。
  - ログインしないとチャットの質問と回答が出来ない
  - 月額試算（推論）：約 $0.46 / 月
    - 1. 質問数：20,000 回 / 月
      - 利用者 100 人 × 1 日 10 回 × 20 日
    - 2. トークン数：入力 61、出力 80（1 回あたり）
      - STEP 5 のログの `usage` にある 2 回分の平均
      - 1 回目は入力 7・出力 103
      - 2 回目は入力 115・出力 57（1 回目の会話が入力に含まれる）
    - 3. 単価：入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークン
      - モデルは `us.amazon.nova-lite-v1:0`（Nova Lite、us-east-1、オンデマンド）
    - 4. 計算：約 $0.46 / 月
      - 20,000 ×（61 × $0.06 / 100 万 ＋ 80 × $0.24 / 100 万）
      - ＝ 20,000 ×（$0.00000366 ＋ $0.0000192）
      - ＝ 20,000 × $0.00002286 ≒ $0.46
- AI ツールを使った箇所と、自分で確かめた範囲：
  - 月額試算はAIツールを使った
  - 画面やログは自分で確認した
- 気づき・疑問：
  - CloudFront経由でのアクセスやログインの挙動については問題なく動作していることを確認した
  - AWSのサービスが細かく分かれていて良く分からなかったが、その一部について理解することが出来た。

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
