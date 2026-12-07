# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Saved the plan to: day7.tfplan To perform exactly these actions, run the following command to apply: terraform apply "day7.tfplan" Releasing state lock. This may take a few moments... 
(aie2026-exercises) @yoshifumiohnuma-ops ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ 

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

```

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

Outputs:

api_gateway_url = "https://eey2mz4a4e.execute-api.us-east-1.amazonaws.com/prod/"
aws_account_id = "296386798658"
aws_region = "us-east-1"
chat_api_endpoint = "https://eey2mz4a4e.execute-api.us-east-1.amazonaws.com/prod/chat"
chat_lambda_function_name = "simplechat-chat"
cloudfront_distribution_id = "E1HK16J9QJ8JJ1"
cloudfront_url = "https://d1b7xreatfwad3.cloudfront.net"
model_id = "us.amazon.nova-lite-v1:0"
user_pool_client_id = "7c515n0uofnrfm3n7nnuae2299"
user_pool_id = "us-east-1_Q94P8idwd"
website_bucket_name = "simplechat-web-5e5c5a7e48d4a8a849b0e4f67a"

- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E1HK16J9QJ8JJ1"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 
content-type: application/json
content-length: 26
date: Mon, 07 Dec 2026 06:39:41 GMT
x-amz-apigw-id: IAIrNFvRoAMEnCA=
x-amzn-requestid: 67f788ba-d9bc-44e5-b308-296ee30db0fa
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront
via: 1.1 2aa6f75b24353149c5a850f1525e1aa2.cloudfront.net (CloudFront)
x-amz-cf-pop: SIN3-P4
x-amz-cf-id: mr6uY_v7PGSZ9yCLP9nrvfUJ_j-kyCyjpIHLJIQU2wJldzvYsoaXbQ==
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
(aie2026-exercises) @yoshifumiohnuma-ops ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
>   --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-07T06:38:49.740000+00:00 2026/12/07/[$LATEST]5387371a85a54503a19957d5539856f5 Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:38:51.798000+00:00 2026/12/07/[$LATEST]5387371a85a54503a19957d5539856f5 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私の名前はOpen Assistant (略してOA)です。私はオープンソースのAIアシスタントで、多くの人々が質問に答えたり、情報を提供したりするのを手伝っています。私が持っている知識は、さまざまな分野に及んでいます。例えば、科学、技術、歴史、文化、芸術など、幅広いトピックについて質問することができます。私が提供できる情報は、私のトレーニングデータに含まれているものに限られていますが、常に学習して更新されているので、できるだけ最新の情報を提供するよう努めています。\n\n私が得意とするのは、質問に対する明確で簡潔な回答を提供することです。時には、より複雑なトピックについて説明することもできますが、その場合はできるだけわかりやすく説明するよう心がけています。また、質問に対して偏った見解を提供したり、個人的な意見を表明したりすることは避けています。私が提供する情報は、できるだけ客観的で公平であることを目指しています。\n\nさらに、私は多言語対応で、日本語の他にも多くの言語で会話することができます。もしあなたが他の言語で質問したい場合は、遠慮なく私に尋ねてください。\n\n要するに、私は質問に答え、情報を共有し、できるだけ多くの人々が知識を得るのを手伝うことに専念しているAIアシスタントです。何か質問やトピックがあれば、遠慮なく私に尋ねてください。喜んでお手伝いします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 332, "totalTokens": 339, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:38:51.801000+00:00 2026/12/07/[$LATEST]5387371a85a54503a19957d5539856f5 REPORT RequestId: 912acc22-5b20-4dd3-a6fc-c46b0994713f    Duration: 3767.45 ms    Billed Duration: 4125 ms        Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 357.55 ms
(aie2026-exercises) @yoshifumiohnuma-ops ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
- AWS上へSimpleChatを初回デプロイした。
- 公開画面へログインし、質問と回答を確認した。
- CloudWatch Logsからレスポンス、トークン数、実行時間、メモリ使用量を確認した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
## 動作・ログ

- 実行時刻：2026-12-07 06:38:49 UTC
- 使用モデル：`us.amazon.nova-lite-v1:0`
- リクエストID：`912acc22-5b20-4dd3-a6fc-c46b0994713f`
- 入力トークン数：7
- 出力トークン数：332
- 合計トークン数：339
- Lambda実行時間：3,767.45 ms
- 課金対象時間：4,125 ms
- 結果：チャット画面から送信した質問に対して回答が返ることを確認した。
- 備考：初期化時間は357.55 msだった。

### 追加の動作ログ

- 実行時刻：2026-12-07 06:51:04 UTC
- リクエストID：`68a3a2b7-f3a0-4c68-a978-f93031b38fb6`
- 使用モデル：`us.amazon.nova-lite-v1:0`
- 入力トークン数：351
- 出力トークン数：216
- 合計トークン数：567
- Lambda実行時間：3,850.19 ms
- 課金対象時間：4,208 ms
- メモリ設定：128 MB
- 最大使用メモリ：90 MB
- 初期化時間：357.70 ms
- 結果：追加の質問に対する回答を確認した。

- AI ツールを使った箇所と、自分で確かめた範囲：
- 構成、ログ内容、質問しその結果の確認

- 気づき・疑問：
- 1回目は入力7トークンだったが、2回目は会話履歴を含むため入力351トークンになった。
- 会話履歴が長くなると、1回の質問でも入力トークン数が増え、推論費用や処理時間に影響する可能性がある。
- 1回目と2回目で、Lambdaの最大使用メモリはどちらも90 MBだった。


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
- `terraform destroy` の最後の行：
Destroy complete! Resources: 36 destroyed.

- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
stateバケットを削除しました。

(aie2026-exercises) @yoshifumiohnuma-ops ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws s3api head-bucket \
  --bucket simplechat-tfstate-296386798658-us-east-1 \
  --profile lecture-practical-ai-engineering \
  --region us-east-1

aws: [ERROR]: An error occurred (404) when calling the HeadBucket operation: Not Found
(aie2026-exercises) @yoshifumiohnuma-ops ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws sso logout --profile lecture-practical-ai-engineering
(aie2026-exercises) @yoshifumiohnuma-ops ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ 
