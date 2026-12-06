# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：# aws_lambda_function.chat will be created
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

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`： "E3KGID2ZYEC9UF"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：via: 1.1 b2465c27e2048825aff127084cf85746.cloudfront.net (CloudFront)
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：2026-12-06T15:26:37.939000+00:00 2026/12/06/[$LATEST]674d7335170a49f4b650d905dd5db544 Bedrock response: {"output": {"message": {"content": [{"text": "ジオパーク（Geopark）とは、地質学的に重要な地域や特徴的な地質構造、地形、鉱物資源、化石、または地球の歴史を物語る地質現象を保護し、地域社会の発展と教育のために活用する地域です。ジオパークは、ユネスコが推進する「ユネスコ世界ジオパークネットワーク（UNESCO Global Geoparks Network）」の一環として認定される地域です。\n\nジオパークの主な目的は、以下の通りです：\n\n1. **地質資産の保護**：ジオパークは、地質学的に重要な場所や特徴的な地形、岩石、化石などを保護し、その自然の価値を後世に伝えることを目指します。\n\n2. **地域社会の発展**：ジオパークは、地質資産を活用して地域社会の経済的発展を促進します。これには、ジオツーリズム（地質学的な観光）の促進が含まれます。\n\n3. **教育と研究**：ジオパークは、地質学の教育や研究の場として機能し、科学的知識の普及と啓発に努めます。\n\n4. **持続可能な開発**：ジオパークは、地域社会の持続可能な発展を支援し、環境保護と経済活動のバランスを取ることを目指します。\n\nジオパークは、地質学的価値だけでなく、文化的、歴史的、社会的価値も備えた地域であり、地域社会の多様なニーズに応えながら、地球の自然な遺産を保護する役割を果たしています。\n\n日本国内には、いくつかのジオパークがユネスコによって認定されており、それぞれが独自の地質学的特徴と魅力を持っています。例えば、富士・駿河湾ジオパーク、日光ジオパーク、屋久島ジオパークなどが有名です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 334, "outputTokens": 423, "totalTokens": 757, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

```text

```

- 気づき・疑問：動作するアプリを作成しデプロイしたのは良い経験になると思いました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：2026-12-06T15:26:37.956000+00:00　Using model: us.amazon.nova-lite-v1:0　"inputTokens": 334, "outputTokens": 423, "totalTokens": 757,　Duration: 3593.74 ms    Billed Duration: 3594 ms 使用できるのはメールアドレスを登録してある人のみ。月額試算：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回　 1回当たりのトークン数："totalTokens": 324,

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
