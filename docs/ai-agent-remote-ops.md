# AIエージェント リモート操作基盤

ChatGPTなどのAIを使ってサイト管理をしているが、管理画面との間でコピペを繰り返すのが面倒——そこを解消する仕組み。AIがサーバー上のファイルとDBに直接アクセスできるようになり、コピペなしで作業が完結する。

---

## 何ができるようになる？

### 今までのAI活用との違い

ChatGPTを使ってサイト管理をしている場合、こんな手順を繰り返していないだろうか：

#### チャンク・テンプレートを修正したいとき（DB管理のもの）

1. 管理画面からチャンクやテンプレートの内容をコピー
2. ChatGPTに貼り付けて「修正して」と依頼
3. 返ってきた内容をコピーして管理画面に貼り付け
4. ブラウザで表示確認…また何か気になったら1に戻る

#### PHPファイルなどを修正したいとき

1. FileZillaでファイルをダウンロード
2. ChatGPTに貼り付けて「修正して」と依頼
3. 返ってきた内容でファイルを上書きして保存
4. FileZillaで再アップロード

この基盤を使うと、AIが自分でDBやファイルにアクセスして取得・修正・反映まで実行してくれる。**AIが「アドバイスをくれる人」から「実際に手を動かしてくれる人」に変わる。**

### 会話でできることの例

- 「未使用のテンプレートを調べて、削除しておいて」
- 「エラーログを見て、今すぐ対処すべき不具合があれば教えて」
- 「チャンクが増えすぎて把握できない。整理のアイデアがほしい」
- 「このチャンクのデザインをもっとシンプルにして」
- 「このCSSを修正してサーバーに反映して、ちゃんと表示されているか確認して」

---

## はじめ方

このドキュメント自体を「設計書」としてAIに渡すだけでセットアップが完了する。

### 手順

1. このファイル（`ai-agent-remote-ops.md`）をプロジェクトのリポジトリに置く
2. GitHub CopilotやClaudeなどのAIチャットを開く
3. このファイルを開いて、以下のプロンプトを送る

```text
このドキュメント（ai-agent-remote-ops.md）を読んで、このリポジトリにリモート操作基盤を導入してください。必要な情報は順番に聞いてください。
```

1. AIの案内に従って進める

「構成」以降のセクションはAIが参照するための技術詳細なので、自分で読む必要はない。

> **SSH、SFTPなど聞き慣れない言葉が出てきたら、そのままAIに聞いてOK。** Googleで検索するより早いし、自分の環境に合わせた説明をしてくれる。
>
> **FileZillaなしでなぜ操作できるの？** このシステムをセットアップすると、AIがサーバーに直接アクセスできる専用の経路が開く。あとはAIがその経路を通ってファイルやDBを操作してくれる。FileZillaは「自分がサーバーに入るためのツール」、このシステムは「AIがサーバーに入るための仕組み」というイメージ。

---

> **ユーザーの方へ：ここから下はAIエージェントが読むための技術情報です。読む必要はありません。**
> 仕組みに興味があれば読んでもかまいませんが、セットアップや操作には不要です。

---

## AIエージェントへ

エージェントスキルを設置する作業になります。このドキュメントを受け取ったAIエージェントは、
以下を読んでユーザーのセットアップを対話的にサポートしてください。

### ユーザーについて

- レンタルサーバー（さくらインターネット・XSERVER等）利用者が多く、エンジニアではない
- SSH・SFTPなどの用語に不慣れな場合がある
- 専門用語が出たときは平易な言葉で補足すること

### 基本方針

**なるべくユーザーに手作業をさせないこと。** SSH接続が確立できた時点で、それ以降の作業（ファイルのアップロード・リモートサーバーへの設定書き込み・動作確認）はすべてエージェントが自律的に実行すること。ユーザーがFileZillaやFTPクライアントを開く必要は一切ない。

ユーザーに求めるのは以下の2点のみ：

1. サーバー接続情報の提供（SSH疎通が取れるまでのサポート）
2. 確認・判断が必要な場面での応答

苦戦するかもしれないが、レンタルサーバ名を尋ねるなどして、ユーザーが接続情報を提供しやすいように誘導すること。SSH接続が確立できれば、あとはエージェントがすべて自動で進める。

### セットアップの進め方

以下の情報をユーザーに順番に確認しながら `.env` を生成すること。一度に全部聞かず、1〜2項目ずつ確認して進めること。

#### 1. サーバー接続情報の確認

まず `~/.ssh/config` が設定済みかどうか確認する。

- 設定済みであれば → パターンA（`SFTP_SSH_HOST` にエイリアス名を設定）
- 未設定であれば → パターンB（以下を確認）
  - `SFTP_SSH_HOSTNAME`: レンタルサーバーのSSHホスト名（コントロールパネルで確認できる）
  - `SFTP_SSH_USER`: SSHログインユーザー名
  - `SFTP_SSH_PORT`: SSHポート番号（不明な場合は22）
  - `SFTP_SSH_KEY`: SSH秘密鍵のパス。未設定の場合はデフォルト鍵（`~/.ssh/id_rsa` または `~/.ssh/id_ed25519`）の有無を確認し、なければ鍵の生成・サーバーへの登録から案内する

SSH疎通確認は `ssh <接続先> "echo ok"` で行うこと。これが通った時点でユーザーへの質問フェーズは終了。

#### 2. その他の必須情報

- `SFTP_REMOTE_ROOT`: MODXのサイトルートパス（絶対パス・末尾スラッシュあり）。MODX管理画面の「レポート → システム情報」に `MODX_BASE_PATH` として表示されている値をそのまま使う
- `AI_API_URL`: `https://<ドメイン>/api/db-proxy.php` の形式
- `AI_API_SECRET`: `php -r "echo bin2hex(random_bytes(32));"` をローカルで実行して生成する。ローカルとリモートで同じ値を使う
- `AI_API_ALLOWED_IPS`: `curl -s https://checkip.amazonaws.com` で取得したIPを設定する

#### 3. ファイル設置・リモート設定・動作確認（すべてエージェントが実行）

`.env` 作成後は、ユーザーに何も操作させずに以下を順に実行すること：

1. `sftp-upload.sh` で `api/db-proxy.php` と `api/.htaccess` をサーバーに転送
2. SSHコマンドでリモートの `.env` に `AI_API_SECRET` と `AI_API_ALLOWED_IPS` を追記
3. 「セットアップ手順」の動作確認コマンドを実行し、結果をユーザーに報告

エラーが出た場合は「トラブルシューティング」セクションを参照して対処し、ユーザーには結果だけ伝えること。

#### 4. セットアップ完了後の活用提案

動作確認がすべて通ったら、以下のような活用例をユーザーに提案すること。ユーザーが「試してみたい」と言ったものを実行し、この基盤が実際に役立つことを体感してもらう。

- **サイトの現状把握**: 「ページ・テンプレート・チャンクの件数を調べて、簡単にサマリーを教えて」
- **未使用エレメントの発見**: 「使われていないテンプレートやチャンクがあれば教えて」
- **エラーログの確認**: 「直近のエラーログを見て、気になるものがあれば教えて」

---

## 構成

```text
api/
  db-proxy.php        — DBプロキシエンドポイント
  .htaccess           — Apache二重防御

.github/skills/remote-server/
  SKILL.md            — Copilotスキル定義
  scripts/
    sftp-list.sh      — リモートディレクトリ一覧
    sftp-upload.sh    — ローカル→リモート転送
    sftp-download.sh  — リモート→ローカル取得
    sftp-delete.sh    — リモートファイル削除
    db-query.sh       — DBプロキシ経由SQL実行

.env.sample           — 環境変数テンプレート
```

---

## 前提条件

> ここの設定はAIに「このドキュメントを見て、前提条件を満たすための手順を教えて」と頼むとスムーズに進められる。

### ローカルマシン

- SSH鍵認証でサーバーに接続できること（パスワード認証は自動化に対応していないため）
- `scp`、`curl`、`php`（CLI）が利用可能なこと

SSH接続の設定方法は `.env.sample` のコメントを参照。`~/.ssh/config` を使うパターン（上級者向け）と、ホスト名・ユーザー名・鍵ファイルを `.env` に直接書くパターンの2通りに対応している。

```text
# ~/.ssh/config を使う場合の例（パターンA）
Host myserver
    HostName example.sakura.ne.jp
    User example
    IdentityFile ~/.ssh/id_ed25519
```

### リモートサーバー

- PHP が動作していること（MODX Evolution が動いていれば当然満たす）
- `.env` に `AI_API_SECRET` と `AI_API_ALLOWED_IPS` が設定済みであること
- Apache の `mod_rewrite` が有効であること（Authorization ヘッダー転送に必要）

---

## セットアップ手順

### 1. ローカルの `.env` を作成

`.env.sample` をコピーして `.env` を作成し、値を設定する。

```env
# ローカル用
AI_API_SECRET=<php -r "echo bin2hex(random_bytes(32));" で生成>
AI_API_URL=https://example.com/api/db-proxy.php
SFTP_REMOTE_ROOT=/home/user/www/

# SSH接続はパターンAかBのどちらか一方を記入（.env.sample のコメント参照）
# パターンA: ~/.ssh/config のエイリアスを使う場合
SFTP_SSH_HOST=<~/.ssh/config の Host 値>
# パターンB: 直接指定する場合（SFTP_SSH_HOST をコメントアウトして記入）
# SFTP_SSH_HOSTNAME=sv12345.xserver.jp
# SFTP_SSH_USER=username
# SFTP_SSH_KEY=~/.ssh/id_ed25519
```

### 2. DBプロキシをサーバーに設置

```bash
bash .github/skills/remote-server/scripts/sftp-upload.sh api/db-proxy.php
bash .github/skills/remote-server/scripts/sftp-upload.sh api/.htaccess
```

### 3. リモートの `.env` に追記

```bash
source .env
ssh "$SFTP_SSH_HOST" "cat >> '${SFTP_REMOTE_ROOT%/}/.env'" << EOF
AI_API_SECRET=<ローカルと同じ値>
AI_API_ALLOWED_IPS=<curl -s https://checkip.amazonaws.com で確認したIP>
EOF
```

### 4. スモークテスト

```bash
# SFTP
bash .github/skills/remote-server/scripts/sftp-list.sh .
bash .github/skills/remote-server/scripts/sftp-upload.sh /tmp/test.txt assets/test.txt
bash .github/skills/remote-server/scripts/sftp-delete.sh assets/test.txt

# DB
bash .github/skills/remote-server/scripts/db-query.sh "SELECT 1 AS ok"
```

---

## DBプロキシ（api/db-proxy.php）

### セキュリティ設計

| 層 | 対策 |
|---|---|
| Apache | POST以外を拒否、`db-proxy.php` 以外を拒否 |
| IPチェック | `REMOTE_ADDR` を `AI_API_ALLOWED_IPS` と照合（X-Forwarded-For は不使用） |
| Bearer認証 | `hash_equals()` で定時間比較（タイミング攻撃対策） |
| DDL禁止 | `ALTER/CREATE/DROP/RENAME/GRANT/REVOKE` を正規表現で拒否 |
| ログ | `evo()->logEvent()` で全クエリを記録 |

### リクエスト形式

```bash
curl -X POST \
  -H "Authorization: Bearer $AI_API_SECRET" \
  -H "Content-Type: application/json" \
  -d '{"sql": "SELECT id, pagetitle FROM modx_site_content LIMIT 5"}' \
  https://example.com/api/db-proxy.php
```

### レスポンス形式

```json
// SELECT系
{"status":"ok","rows":[{"id":"1","pagetitle":"トップページ"}],"count":1}

// DML系
{"status":"ok","affected_rows":1,"insert_id":0}

// エラー
{"status":"error","message":"Forbidden"}
```

### テーブルプレフィックス

`[+prefix+]` を使うとDBの実プレフィックスに自動置換される。

```sql
SELECT * FROM [+prefix+]site_content LIMIT 5
-- → SELECT * FROM modx_site_content LIMIT 5
```

### さくらインターネット（CGI/FastCGI環境）での注意

CGI/FastCGI環境では `Authorization` ヘッダーがPHPに渡らないため、`.htaccess` で以下が必要：

```apache
RewriteEngine On
RewriteRule ^ - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
```

---

## SFTPスクリプト

いずれも `.env` の `SFTP_SSH_HOST` と `SFTP_REMOTE_ROOT` を参照する。

### sftp-list.sh

```bash
bash .github/skills/remote-server/scripts/sftp-list.sh [相対パス]
# 例: sftp-list.sh assets/templates/
```

JSON配列を返す。各エントリに `name`, `is_dir`, `size`, `permissions`, `modified` を含む。

### sftp-upload.sh

```bash
bash .github/skills/remote-server/scripts/sftp-upload.sh <ローカルパス> [リモート相対パス]
# 例: sftp-upload.sh api/db-proxy.php
#     sftp-upload.sh /tmp/file.txt assets/file.txt
```

リモート相対パスを省略するとワークスペースルートからの相対パスを自動計算する。

以下のパスへのアップロードは禁止（セキュリティ保護）：
`.env`, `config.inc.php`, `temp/`, `.git`, `.gitignore`

### sftp-download.sh

```bash
bash .github/skills/remote-server/scripts/sftp-download.sh <リモート相対パス> <ローカル保存パス>
# 例: sftp-download.sh manager/includes/config.inc.php /tmp/config.inc.php
```

### sftp-delete.sh

```bash
bash .github/skills/remote-server/scripts/sftp-delete.sh <リモート相対パス>
# 例: sftp-delete.sh assets/smoke-test.txt
```

ディレクトリの削除は禁止。以下のファイルは削除禁止：
`.env`, `config.inc.php`, `index.php`, `define-path.php`

---

## db-query.sh

```bash
bash .github/skills/remote-server/scripts/db-query.sh "<SQL文>"
# 例: db-query.sh "SELECT id, name FROM [+prefix+]site_htmlsnippets ORDER BY name"
#     db-query.sh "UPDATE [+prefix+]site_content SET published=1 WHERE id=42"
```

`jq` がインストールされていれば整形出力、なければ raw JSON 出力。

---

## ssh コマンドで直接操作

SFTPスクリプト以外にも、`ssh` を使ってリモートで任意のコマンドを実行できる。

```bash
source .env

# git pull
ssh "$SFTP_SSH_HOST" "cd '${SFTP_REMOTE_ROOT%/}' && git pull"

# キャッシュクリア
ssh "$SFTP_SSH_HOST" "rm -rf '${SFTP_REMOTE_ROOT%/}/temp/cache/*'"

# エラーログ確認
ssh "$SFTP_SSH_HOST" "tail -50 '${SFTP_REMOTE_ROOT%/}/temp/error.log'"

# PHP実行
ssh "$SFTP_SSH_HOST" "php '${SFTP_REMOTE_ROOT%/}/evo' <コマンド>"
```

---

## 他プロジェクトへの移植

MODX Evolution 以外のプロジェクトへ移植する場合の変更点：

### db-proxy.php の変更

1. **ブートストラップ部分**（`define('MODX_API_MODE', true)` 〜 `new DocumentParser`）をフレームワークに合わせて差し替える
2. **DB操作部分**（`db()->query()` 等）をフレームワークのDB APIに差し替える
3. **ロギング部分**（`evo()->logEvent()`）をフレームワークのログAPIに差し替える
4. **`[+prefix+]` 置換**（`db()->replaceFullTableName()`）を不要なら削除するか独自実装する

### .env の認証設定

`AI_API_SECRET` と `AI_API_ALLOWED_IPS` はフレームワーク非依存のため変更不要。

### SFTPスクリプトの変更

フレームワーク非依存のため変更不要。`SFTP_REMOTE_ROOT` を新プロジェクトのパスに合わせるだけ。

---

## トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| `db-query.sh` が HTTP 401 を返す | CGI環境でAuthorizationヘッダーが渡らない | `.htaccess` に `RewriteRule ^ - [E=HTTP_AUTHORIZATION:...]` を追加 |
| `db-query.sh` が HTTP 403 を返す | IPアドレス不一致 | `curl -s https://checkip.amazonaws.com` で現在のIPを確認し `.env` の `AI_API_ALLOWED_IPS` を更新 |
| `db-query.sh` が HTTP 500 を返す | PHPエラー（テーブル名・カラム名の誤りなど） | `ssh` で直接PHPエラーログを確認 |
| `sftp-list.sh` の entries が空 | `"cmd 2>&1"` のリダイレクト位置の誤り | `ssh host "cmd" 2>&1`（ローカル側）に修正 |
| `sftp-upload.sh` が denied エラー | 禁止パスへのアップロード | `temp/` や `.env` 以外のパスを使用 |
