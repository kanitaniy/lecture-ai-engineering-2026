# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Releasing state lock. This may take a few moments...
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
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
```text

```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-922b17638f5e287c3d0d820d72"
- STEP 4 の `cloudfront_distribution_id`：EHN2UL31J0FOY
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-06T11:23:41.551000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:23:42.223000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Bedrock response: {"output": {"message": {"content": [{"text": "こんばんは！今日は何か特別な計画はありますか？何かお手伝いできることがあれば教えてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 31, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:23:42.231000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 REPORT RequestId: 50513901-cb04-42d0-beb5-02d072ce8a85    Duration: 2504.77 ms  Billed Duration: 2871 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 366.11 ms
2026-12-06T11:23:48.152000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:23:48.957000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Bedrock response: {"output": {"message": {"content": [{"text": "私はオープンアシスタントというAIチャットボットです。世界中のさまざまな質問に答え、情報を提供し、お手伝いできることを喜んでいます。あなたが私に質問したり、話したいことがあれば、どうぞ遠慮なくどうぞ。私はできる限りお手伝いします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 45, "outputTokens": 67, "totalTokens": 112, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:23:48.959000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 REPORT RequestId: 5a509f55-9cfd-489d-9bb1-8786db9d3c41    Duration: 807.40 ms   Billed Duration: 808 ms Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-06T11:24:07.792000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:24:08.355000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの天気情報を提供することはできません。東京の明日の天気については、最新の気象情報を提供するウェブサイトやアプリをチェックすることをお勧めします。例えば、ウェザーニュースや天気予報アプリなどが便利です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 125, "outputTokens": 61, "totalTokens": 186, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:24:08.356000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 REPORT RequestId: 47d0774b-e209-4aed-be3d-0aaf46e70d3f    Duration: 564.66 ms   Billed Duration: 565 ms Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-06T11:24:21.987000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:24:22.685000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Bedrock response: {"output": {"message": {"content": [{"text": "日本の首都は東京です。東京は世界で最も人口の多い首都圏の一つであり、政治、経済、文化、教育、技術の中心地として知られています。東京には多くの観光スポット、博物館、公園、ショッピング街、レストランがあり、国内外から多くの訪問者を引き付けています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 195, "outputTokens": 70, "totalTokens": 265, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:24:22.690000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 REPORT RequestId: f5314ef7-9fe3-475f-9f01-8df7dc103c3e    Duration: 703.85 ms   Billed Duration: 704 ms Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-06T11:24:34.867000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:24:35.880000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの天気情報を提供することはできません。最新の天気情報については、気象情報を提供するウェブサイトやアプリをチェックすることをお勧めします。例えば、ウェザーニュースや天気予報アプリなどが便利です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 271, "outputTokens": 58, "totalTokens": 329, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:24:35.891000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 REPORT RequestId: 2d86ceba-ed3d-4be9-9c8c-52124ba3b8f4    Duration: 1023.53 ms  Billed Duration: 1024 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-06T11:24:43.109000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:24:43.806000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Bedrock response: {"output": {"message": {"content": [{"text": "日本の首都は東京です。東京は日本で最も人口の多い都市であり、政治、経済、文化、教育、技術の中心地として知られています。東京には多くの観光スポット、博物館、公園、ショッピング街、レストランがあり、国内外から多くの訪問者を引き付けています。また、東京は世界的に有名な交通システムで知られており、地下鉄、バス、鉄道などの公共交通機関が発達しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 334, "outputTokens": 99, "totalTokens": 433, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:24:43.808000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 REPORT RequestId: 5a9422c6-1db1-4daf-aa72-3884c25f25a8    Duration: 716.10 ms   Billed Duration: 717 ms Memory Size: 128 MB     Max Memory Used: 91 MB
2026-12-06T11:24:54.931000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:24:55.785000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、現在の日本の首相に関する情報はリアルタイムで提供することができません。日本の首相は、国会議員の中から選出され、その任期は通常4年です。最新の情報については、信頼できるニュースサイトやメディアをチェックすることをお勧めします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 446, "outputTokens": 65, "totalTokens": 511, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:24:55.787000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 REPORT RequestId: 00e8438e-31c9-4e1d-a376-519ce5b6c278    Duration: 855.49 ms   Billed Duration: 856 ms Memory Size: 128 MB     Max Memory Used: 91 MB
2026-12-06T11:25:18.530000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:25:19.306000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Bedrock response: {"output": {"message": {"content": [{"text": "東京大学は、日本の最高レベルの国立大学の一つであり、1877年に設立されました。東京大学は、教育、研究、社会への貢献において世界的に認められており、特に自然科学、工学、医学、人文科学、社会科学などの分野で高い評価を受けています。東京大学は、国内外から多くの優秀な学生、教員、研究者を擁し、日本の高等教育機関として重要な役割を果たしています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 519, "outputTokens": 105, "totalTokens": 624, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:25:19.310000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 REPORT RequestId: bc37f722-841f-45ab-9837-730e5209578c    Duration: 780.34 ms   Billed Duration: 781 ms Memory Size: 128 MB     Max Memory Used: 91 MB
2026-12-06T11:25:26.482000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:25:27.465000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Bedrock response: {"output": {"message": {"content": [{"text": "東京大学のキャンパスは、東京の本郷キャンパスと駒場キャンパスの2つの主要なキャンパスに分かれています。本郷キャンパスは、東京の文京区にあり、東京大学のほとんどの学部と大学院がここにあります。駒場キャンパスは、東京の世田谷区にあり、主に理学部と工学部がここにあります。また、東京大学は、全国にいくつかの附属施設や研究所を持っており、これらの施設はさまざまな分野で研究や教育活動を行っています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 632, "outputTokens": 123, "totalTokens": 755, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:25:27.470000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 REPORT RequestId: d3e14e11-72e1-468e-ab6f-e15eee38e1e7    Duration: 988.90 ms   Billed Duration: 989 ms Memory Size: 128 MB     Max Memory Used: 91 MB
2026-12-06T11:26:00.470000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:26:01.369000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私はAIアシスタントであり、人間のように好みや感情を持つことはできません。私は人間のニーズや質問に答え、情報を提供することを目的としています。ただし、人間のニーズや好みを理解し、それに応えるための情報を提供することは可能です。もしあなたが興味がある分野やトピックがあれば、私が提供できる情報をお聞かせください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 766, "outputTokens": 93, "totalTokens": 859, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:26:01.371000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 REPORT RequestId: 1041f87d-3a58-482e-98c7-df16459d30bc    Duration: 904.55 ms   Billed Duration: 905 ms Memory Size: 128 MB     Max Memory Used: 91 MB
2026-12-06T11:26:32.446000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:26:35.322000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Bedrock response: {"output": {"message": {"content": [{"text": "ソフトウェアエンジニアリングとは、ソフトウェアの設計、開発、テスト、保守を行う専門的な分野です。ソフトウェアエンジニアリングは、ソフトウェア製品の品質、効率性、信頼性を確保するために、システム設計、ソフトウェアアーキテクチャ、ソフトウェア開発プロセス、品質保証、ソフトウェアテストなどのさまざまな技術やプロセスを組み合わせて使用します。\n\nソフトウェアエンジニアリングは、さまざまな業界や分野で使用されており、ウェブアプリケーション、モバイルアプリケーション、組み込みシステム、ゲーム、ビジネスアプリケーションなどの幅広いソフトウェア製品に適用されます。ソフトウェアエンジニアリングは、開発チームがプロジェクトの目標を達成し、顧客のニーズを満たし、プロジェクトの期限を守り、コストを抑えることができるように支援します。\n\nソフトウェアエンジニアリングは、ソフトウェア開発プロセスを効率化し、ソフトウェア製品の品質を確保するために、さまざまなツールや技術を使用します。例えば、ソフトウェアエンジニアリングでは、モデル駆動型アプローチ、アジリティ、DevOps、クラウドコンピューティング、人工知能などの新しい技術やアプローチが使用されています。\n\nソフトウェアエンジニアリングは、ソフトウェア開発プロセスを管理し、ソフトウェア製品の品質を確保するために、さまざまなフレームワークやメソドロジーを使用します。例えば、ソフトウェアエンジニアリングでは、ウォーターフォールモデル、アジャイル開発、スクラム、カンバン、RUP、DSDMなどのフレームワークやメソドロジーが使用されています。\n\n以上がソフトウェアエンジニアリングについての簡単な紹介です。ソフトウェアエンジニアリングは、ソフトウェア製品の設計、開発、テスト、保守を行う専門的な分野であり、さまざまなツール、技術、フレームワーク、メソドロジーを使用します。ソフトウェアエンジニアリングは、ソフトウェア製品の品質を確保し、開発チームがプロジェクトの目標を達成し、顧客のニーズを満たし、プロジェクトの期限を守り、コストを抑えることができるように支援します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 872, "outputTokens": 438, "totalTokens": 1310, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:26:35.331000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 REPORT RequestId: 3a831b29-30b8-40c4-8257-43cd1c108068    Duration: 2884.83 ms  Billed Duration: 2885 ms        Memory Size: 128 MB     Max Memory Used: 91 MB
2026-12-06T11:26:53.850000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T11:26:56.521000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）は、機械学習モデルのパラメータを効率的に調整するためのテクニックです。LoRAは、大規模なニューラルネットワークモデルのパラメータを更新する代わりに、モデルの小さな部分に焦点を当て、その部分のパラメータのみを更新することで、モデルの調整を高速化し、メモリ使用量を削減します。\n\nLoRAは、特に大規模な言語モデルやコンピュータービジョンモデルの転移学習や微調整に役立ちます。LoRAは、モデルの小さな部分に焦点を当てることにより、モデルの全体的なパラメータ数を減少させ、メモリ使用量を削減し、モデルの調整時間を短縮します。これにより、大規模なニューラルネットワークモデルの調整がより簡単になり、より多くのデータセットやタスクに適用できるようになります。\n\nLoRAは、ニューラルネットワークモデルの小さな部分を、低ランク行列の形で表現します。この低ランク行列は、モデルの小さな部分のパラメータを効率的に更新するために使用されます。LoRAは、ニューラルネットワークモデルの小さな部分のパラメータを更新することで、モデルの全体的なパラメータ数を減少させ、メモリ使用量を削減し、モデルの調整時間を短縮します。\n\n以上がLoRAについての簡単な紹介です。LoRAは、ニューラルネットワークモデルの小さな部分に焦点を当て、その部分のパラメータのみを更新することで、モデルの調整を高速化し、メモリ使用量を削減するテクニックです。LoRAは、大規模なニューラルネットワークモデルの転移学習や微調整に役立ち、ニューラルネットワークモデルの小さな部分を低ランク行列の形で表現することで、モデルの全体的なパラメータ数を減少させ、メモリ使用量を削減し、モデルの調整時間を短縮します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1275, "outputTokens": 449, "totalTokens": 1724, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T11:26:56.531000+00:00 2026/12/06/[$LATEST]fcb3dee9cf184a91bd469e9ca964e4e5 REPORT RequestId: 832adfa5-2485-47ed-b8a7-b6fc2fad04d2    Duration: 2691.38 ms  Billed Duration: 2692 ms        Memory Size: 128 MB     Max Memory Used: 91 MB



```text

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
    動作: 実行時刻は2026/12/6 20:23、使用モデルはamazon.nova-lite、トークン数は1724, 実行時間2691.38 ms
    公開範囲：allowed_emailsで指定されたメールアドレスのみ。ログインしないと401エラー
    構成：フロントエンドはS3上のコンテンツとそれを配信するCloudFront、認証はCognito、APIはAPI Gateway、バックエンドはLambda
    月額試算：20000*(0.3+2.5)=56,000 USD
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
バケット simplechat-tfstate-(ACCOOUNTID)-us-east-1 を削除しました。