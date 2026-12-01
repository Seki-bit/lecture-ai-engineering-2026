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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E2BAB0HAOGO0MC"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-01T09:11:08.761000+00:00 2026/12/01/[$LATEST]9d306a53eddc40528602c77d8d955616 Using model: us.amazon.nova-lite-v1:0
2026-12-01T09:11:12.585000+00:00 2026/12/01/[$LATEST]9d306a53eddc40528602c77d8d955616 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドコンピューティングとオンプレミス（オンプレ）は、ITインフラストラクチャにおける主要なデプロイメントモデルですが、それぞれの違いは以下の通りです：\n\n### クラウドコンピューティング\n\n#### 特徴\n1. **サービスの提供**:\n   - クラウドサービスプロバイダー（CSP）がリモートサーバー上でリソースを提供します。\n   - インフラストラクチャ（IaaS）、プラットフォーム（PaaS）、ソフトウェア（SaaS）など、様々なサービスレベルが提供されます。\n\n2. **スケーラビリティ**:\n   - 必要に応じてリソースを簡単にスケールアップまたはスケールダウンできます。\n   - 需要の変動に柔軟に対応できます。\n\n3. **コスト**:\n   - 多くの場合、従量制課金モデル（例：AWSの「ペイ・アズ・ユー・ゴー」）です。\n   - 初期投資が少なく、ランニングコストが可変的です。\n\n4. **アクセス**:\n   - インターネットを通じて、どこからでもアクセス可能です。\n   - モバイルデバイスやリモートワークに適しています。\n\n5. **メンテナンス**:\n   - インフラストラクチャのメンテナンス、アップグレード、障害対応はCSPが担当します。\n   - オンサイトのハードウェアやソフトウェアのメンテナンスが不要です。\n\n### オンプレミス\n\n#### 特徴\n1. **サービスの提供**:\n   - 自社の施設内でハードウェアやソフトウェアを所有し、管理します。\n   - データセンターやサーバールームに設置されます。\n\n2. **スケーラビリティ**:\n   - 物理的な制限があるため、スケールアップにはハードウェアの追加が必要です。\n   - 柔軟性が低い場合があります。\n\n3. **コスト**:\n   - 初期投資が大きく、ハードウェアやソフトウェア、データセンターの維持費が必要です。\n   - ランニングコストは比較的固定的です。\n\n4. **アクセス**:\n   - 物理的な場所からアクセスする必要があります。\n   - リモートアクセスには追加のセキュリティ対策が必要です。\n\n5. **メンテナンス**:\n   - ハードウェアとソフトウェアのメンテナンス、アップグレード、"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 13, "outputTokens": 512, "totalTokens": 525, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T09:11:12.602000+00:00 2026/12/01/[$LATEST]9d306a53eddc40528602c77d8d955616 REPORT RequestId: 1bc98162-14b9-42ca-9999-9bc72e816999     Duration: 5589.87 ms    Billed Duration: 5952 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 361.33 ms
```

- 気づき・疑問：ログでは stopReason が max_tokens で、回答が文の途中で終わっていた。出力トークン数の上限を増やすと回答は最後まで出るのか、料金や応答時間にどの程度影響するのか気になった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

１：基礎
やったこと：ログの確認をして宿題の基礎を進めた
基礎の記録："stopReason": "max_tokens", "usage": {"inputTokens": 13, "outputTokens": 512, "totalTokens": 525, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T09:11:12.602000+00:00 2026/12/01/[$LATEST]9d306a53eddc40528602c77d8d955616 REPORT RequestId: 1bc98162-14b9-42ca-9999-9bc72e816999     Duration: 5589.87 ms    Billed Duration: 5952 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 361.33 ms
→動作（ログで確認したこと）：時刻（＝2026-12-01 09:11）・使ったモデル（＝us.amazon.nova-lite-v1:0）・トークン数（＝入力13、出力512（合計525））・実行時間（＝約５．５９秒）
公開範囲：画面はURLを知っていれば開けるが、チャット利用にはログインが必要。未ログインのAPI呼び出しは401。サインアップはできず、許可されたメールアドレスのみ利用できる。
⇒構成：aws_cloudfront_distribution.website→画面配信
　　　　aws_s3_bucket.website→画面ファイル保存
　　　　aws_s3_bucket.website→ユーザー認証
　　　　aws_api_gateway_rest_api.chatbot→APIの入り口
　　　　aws_lambda_function.chat→アプリ処理
　　　　aws_cloudwatch_log_group.chat_lambda→ログ
⇒月額試算：前提→月の利用者１００人かつ平均１０回/日の利用とする→100*10*30=30,000
今回の観測は525トークン→平均６００トークンと想定（インプット５０、アウトプット５５０）
USD 0.30（Price per 1M input tokens）、USD 2.50（Price per 1M output tokens）
30,000*50=1,500万トークン  1,500万/100万*USD0.30=0.45
30,000*550=16,500万トークン  16,500万トークン/100万*USD2.50=41.25ドル
→41.70ドル/月
AIを使った箇所：月額試算の計算や前提部分の壁打ち、そして構成のファイルの確認。それ以外は自身で確認した。
### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：max_tokensを512から1024に変更した。理由は、回答がstopReason: "max_tokens" で途中終了していたから。
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy.aws_lambda_function.chat が in-place 更新（source_code_hash の変更）
- 変更の前後の結果（同じ質問での違い）：質問（＝オンプレミスとクラウドの違いについて）
→同じ質問を送り、変更前は出力512トークンで回答が途中で切れていた。maxTokens を512から1024に変更した後は、出力768トークンで回答が最後まで表示された。入力はどちらも13トークン。実行時間は変更前が約5.59秒、変更後が約5.52秒だった。今回の結果では、出力上限を増やしたことで、より長い回答を最後まで得られた。
- 戻し方と、戻した結果：maxTokens を1024から512に戻し、planでLambdaのみの更新であることを確認してapplyした。apply後に同じ質問を送り、変更前と同様に出力上限で回答が切れることを確認した。
気づき疑問：maxTokens を512から1024に変更したところ、変更前は出力512トークンで途中終了していた回答が、変更後は768トークンで最後まで表示された。今回の実行時間は変更前が約5.59秒、変更後が約5.52秒だったが、1回の結果だけでは速度への影響は判断できない。出力上限を上げると回答を最後まで生成しやすくなる一方、出力トークン数や料金が増える可能性がある。回答が切れない範囲で、上限をどう決めるのがよいか疑問に思った。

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
