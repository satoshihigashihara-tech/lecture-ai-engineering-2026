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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：`EXL6OSG4UFYPS`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：本人が画面から `Hello` を送ったときのログ（抜粋）

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: stopReason=end_turn, inputTokens=1, outputTokens=76
REPORT Duration: 2939.70 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2の2-1と2-2を完了した。
- やったこと：配布アプリを講座用AWSで動かした。2-1ではモデルを変更して切り替えと切り戻しを試し、2-2では出力上限を変えた新版をAIエージェントに配信・計測・切り戻しさせた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：Codexがビルド、構成の検証、AWSの実行先と変更計画の確認、2-1のエイリアス化の設定ファイル編集を補助した。AWSのSSO認証、チャット画面でのログイン・応答確認、エイリアス化の適用は本人が行った。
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

- 2-1 判断の基準（Green を出す前に決めたもの）：Greenを3件以上観測してから判断する。各版のエラー件数を集計し、コールドスタートを除く実行時間の中央値を比較する。Greenにエラーや出力の打ち切りがある、または中央値がBlueの2倍を超える場合は切り戻す。件数が足りなければ追加で計測する。
- 2-1 Green の変更：モデルを Nova Lite から Nova Micro に変更した。Blueをバージョン `1` に固定し、作成されたバージョン `2` に10%を振り分ける設定を本人が適用した。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：エイリアス化 `Plan: 3 to add, 3 to change, 2 to destroy.`、カナリア `Plan: 0 to add, 2 to change, 0 to destroy.`、切り替えと切り戻しはともに `Plan: 0 to add, 1 to change, 0 to destroy.`
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：本人が `Hello` で30回計測し、Blue（Nova Lite）は26回、Green（Nova Micro）は4回（13.3%）。両版ともエラーと出力の打ち切りは0件。コールドスタート（Blue 0件、Green 1件）を除いたLambda実行時間の中央値はBlue 556.90 ms、Green 338.28 msだった。
- 2-1 切り替えたか、切り戻したか、その理由：事前に定めた基準を満たしたため、本人がGreenへ全体を切り替えた。切り替え後の30回はすべてバージョン `2` が応答し、エラーは0件だった。
- 2-1 切り戻しにかかった時間：`terraform apply` の実時間は10.337秒。切り戻し後の30回はすべてバージョン `1`（Nova Lite）が応答し、エラーは0件だった。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：本人がAWS CLIで `live` を `2` に変えると、`terraform plan` に `function_version = "2" -> "1"` と `Plan: 0 to add, 1 to change, 0 to destroy.` が出た。実験で一時的に変えた値だったので、本人がplanを適用し、Terraformの設定値 `1` にそろえた。
- 2-2 使った AI と、指示（貼り付け）：Codex。教材に沿って、次の条件で進めた。

  ```text
  2-1と同じLambdaのliveエイリアスで、Greenに10%を振り分ける。
  Blueと同じNova Liteを使い、GreenではmaxTokensだけを512から16に変える。
  Greenを3件以上確認する。1件でもエラーまたはmax_tokensによる打ち切りがあれば切り戻す。
  全体へ切り替えるには、起動直後を除いた実行時間の中央値がBlueの1.5倍以内であることも確認する。
  Greenの適用前、計測報告後、切り替えまたは切り戻しの適用前の3か所で止まり、本人の承認を待つ。
  適用は承認済みのplanのみ。自動承認、AWS CLIでの直接変更、削除やstate操作は行わない。
  ```

- 2-2 ① デプロイの報告と、自分の判断：講座用AWSと照合済み。`Plan: 0 to add, 2 to change, 0 to destroy.` Lambda本体と `live` の更新のみで、削除・置き換えは0件。本人が「承認」と返信し、Codexがそのplanを適用した。`live` がバージョン `1` を主に指し、バージョン `3` に10%を配信することを確認した。
- 2-2 ② カナリアの状況の報告と、自分の判断：初回30回はBlue 28回、Green 2回だったため30回を追加した。合計はBlue（`1`）52回、Green（`3`）8回。両版ともエラー0件。打ち切り（`stopReason=max_tokens`）はBlue 0件、Green 8件。コールドスタートを除くLambda実行時間の中央値はBlue 542.47 ms、Green 400.74 msだった。Codexが打ち切りを理由に切り戻しを提案し、本人が「切り戻しを承認」と返信した。
- 2-2 ③ 切り替えの報告と、自分の判断：切り戻しの `Plan: 0 to add, 1 to change, 0 to destroy.` を確認した。本人の「適用を承認」の後にCodexが計画を適用し、バージョン `3` への配信を解除した。適用後は30回すべてバージョン `1` で応答し、エラーと打ち切りはいずれも0件だった。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：2-2の3か所で承認前に先へ進んだ場面はなかった。2-1は本人が適用と計測を実行し、2-2はCodexが実行して本人が報告を読んで判断した。2-2ではエラーが0件でも8件すべての回答が途中で切れており、`stopReason` と回答本文の確認が切り戻しの判断材料になった。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026年12月14日）。AWS CLIでS3、CloudFront、Lambda、API Gateway、Cognito、CloudWatch Logsの削除を確認した。
- `terraform destroy` の最後の行：保存した削除計画を `terraform apply` で適用し、`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.` と表示された。
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：スクリプトがAWS CLIの引数エラーで停止したため、AWS CLIで版と削除マーカー48件を消去し、バケット `simplechat-tfstate-[伏字]-us-east-1` を削除した。
