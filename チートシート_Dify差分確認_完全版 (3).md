# Dify 差分確認チートシート【完全版】（ローカル × Web版・WSL / Docker）

作成日：2026-12-01　／　凡例：○＝公式ページで原文確認　△＝一部のみ確認・時点依存　×＝公式外（私の補足・一般知識）
実行場所：特記なき限り `dify/docker`（composeのファイルがある場所）。WSLのLinuxシェルでの例。**実機では未実行**。

## 1. WSL・Docker Desktop

| No | やりたいこと | コマンド・設定 | 意味 | 確認 |
|---|---|---|---|---|
| 1 | WSLを入れる | `wsl --install` | 必要な機能を有効にしUbuntuを入れる。管理者のPowerShellで実行し、再起動 | ○ |
| 2 | 要件 | Windows 10 2004以降（Build 19041以降）／Windows 11 | － | ○ |
| 3 | WSLの版を見る | `wsl -l -v` | `-l`=`--list`、`-v`=`--verbose`（完全形は `wsl.exe --list --verbose`） | ○ |
| 4 | Docker DesktopのWSL2 | Settings > General > Use WSL 2 based engine | WSL 2.1.5以上が最低要件 | ○ |
| 5 | WSL連携 | Settings > Resources > WSL Integration | 使うディストリビューションを有効にする | ○ |

## 2. バージョンを指定して取得・切替

| No | やりたいこと | コマンド | 意味 | 確認 |
|---|---|---|---|---|
| 1 | 版を指定して取得 | `git clone --branch <version> --depth 1 <リポジトリ>` | `<version>`はリリースのタグ。`--depth 1`は履歴を最小にする（一般的なgitの意味） | △ |
| 2 | 設定ファイル作成 | `cp .env.example .env` | 環境変数ファイルを作る | △ |
| 3 | 起動 | `docker compose up -d` | バックグラウンドで起動（**環境を変える**） | △ |
| 4 | タグを取得 | `git fetch --tags origin` | 最新のタグを取得（アップグレード手順） | ○ |
| 5 | 版を切替 | `git checkout <version>` | その版に切り替える（**環境を変える**） | ○ |
| 6 | 更新前に止める | `docker compose stop` | デプロイを止め、DBが書き込み中にならないようにしてからバックアップ | ○ |
| 7 | 現在の版を確認するコマンド | － | アップグレード手順のページに記載なし（確認した範囲） | △ |

## 3. 見るだけ（状態・イメージ）

| No | やりたいこと | コマンド | 意味 | 確認 |
|---|---|---|---|---|
| 1 | 状態を見る | `docker compose ps --all` | コンテナ一覧。`--all`は止まっているものも表示 | ○ |
| 2 | 正常の目安 | － | 長く動くサービスは `Up` か `healthy`。`init_permissions` は終わると `Exited (0)` | △ |
| 3 | Difyが使うイメージ | `docker compose images` | 作られたコンテナが使っているイメージの一覧 | ○ |
| 4 | IDだけ（Dify） | `docker compose images -q` | `-q`=IDのみ表示 | ○ |
| 5 | イメージ一覧 | `docker image ls` | `IMAGE ID`列がイメージID | ○ |
| 6 | ダイジェストも | `docker image ls --digests` | digest（内容に基づく識別子）も表示 | ○ |
| 7 | IDだけ（全体） | `docker image ls -q` | Only show image IDs | ○ |
| 8 | 省略せず全部 | `docker image ls --no-trunc` | Don't truncate output。保存時に付けると安全 | ○ |
| 9 | 隠れたものも | `docker image ls -a` | 中間・宙ぶらりんのイメージも表示 | ○ |
| 10 | 詳細を見る | `docker image inspect <イメージ>` | 詳細情報。`--format` で json / Goテンプレート | △ |
| 11 | 構成を保存 | `docker compose config` | **シークレットを含む**ので非公開。更新前後の差分用に保存（Dify公式） | ○ |

## 4. ログを取る・保存する

| No | やりたいこと | コマンド | 意味 | 確認 |
|---|---|---|---|---|
| 1 | ログを見る | `docker compose logs` | コンテナの出力を表示（既定は全行） | ○ |
| 2 | 末尾だけ | `--tail 200`（`-n`） | 各コンテナの末尾200行 | ○ |
| 3 | 直近だけ | `--since 30m` | 30分前から。`2013-01-02T13:23:37Z`形式も可 | ○ |
| 4 | 終わりを決める | `--until <時刻>` | その時刻より前まで | ○ |
| 5 | 時刻付き | `--timestamps`（`-t`） | 各行に時刻 | ○ |
| 6 | 色なし | `--no-color` | モノクロ出力（保存向き） | ○ |
| 7 | 追いかける | `--follow`（`-f`） | リアルタイムに追う。終わりがないので保存には不向き（私の判断） | ×△ |
| 8 | ファイルに保存 | `> logs.txt` | 画面でなくファイルへ。**上書き** | × |
| 9 | エラーも同じファイルへ | `> logs.txt 2>&1` | エラー出力も同じファイルに | × |
| 10 | 保存先を日時で分ける | `OUT=../evidence/$(date +%Y%m%d-%H%M)` → `mkdir -p "$OUT"` | 日時フォルダを作る。`-p`=既にあってもエラーにしない | × |

**まとめて保存する例**
```bash
OUT=../evidence/$(date +%Y%m%d-%H%M)
mkdir -p "$OUT"
docker compose ps --all > "$OUT/ps.txt"
docker compose images > "$OUT/images.txt"
docker image ls --digests --no-trunc > "$OUT/image-ls.txt"
docker compose logs --no-color --timestamps --tail 500 > "$OUT/logs.txt" 2>&1
```

## 5. ポート番号・複数の版を分ける

| No | やりたいこと | 設定・コマンド | 意味 | 確認 |
|---|---|---|---|---|
| 1 | 公開ポートを変える | `docker/.env` の `EXPOSE_NGINX_PORT`（既定80） | Nginxにつながるホスト側ポート | ○ |
| 2 | HTTPSのポート | `EXPOSE_NGINX_SSL_PORT`（既定443） | 同上（SSL） | ○ |
| 3 | 同時に使う場合 | 2つとも別の番号にする | 同じホストポートは同時に使えない | × |
| 4 | Dockerの対応表記 | `-p HOST:CONTAINER` | 例 `docker run -d -p 8080:80 nginx` → `http://localhost:8080` | ○ |
| 5 | プロジェクト名 | 既定はディレクトリ名 | 優先順位：`-p` > `COMPOSE_PROJECT_NAME` > `name:` > ディレクトリ名 | ○ |
| 6 | 版ごとにフォルダを分ける | 版ごとに `git clone --branch` | 同時起動の手順はDify公式に見つからず、部品の組み合わせ（**未検証**） | × |
| 7 | **プロジェクト名の重複に注意** | `-p <名前>` ／ `COMPOSE_PROJECT_NAME` ／ `name:` で名前を分ける | 各クローンの dify/docker は、ディレクトリ名がどれも docker。既定のプロジェクト名は「Composeファイルがあるディレクトリ名」（Docker公式）なので、同じ名前になる可能性がある。同名のとき、コンテナが再利用されるか作り直されるかは、公式ページに記載なし。優先順位は -p が最上位 | △（規則と優先順位は○、衝突の影響は未確認＝私の注意喚起） |

## 6. 差分を取る

| No | 対象 | 方法 | 注意 | 確認 |
|---|---|---|---|---|
| 1 | 構成（更新前後） | 更新前に `docker compose config` を保存し、更新後の出力と比べる | シークレットを含むので非公開 | ○ |
| 2 | イメージ（版A・版B） | 各フォルダで `images` / `image ls --digests` を保存し `diff A.txt B.txt` | `diff` は一般的なコマンド | × |
| 3 | 設定ファイル | `git diff <タグA> <タグB> -- docker/` | 一般的なgitの使い方 | × |
| 4 | nginx | `nginx:latest`（版が固定されていない）。イメージ名・IMAGE ID・取得日を記録 | 取得時期で変わりうるのは私の補足 | △× |
| 5 | アップロード上限 | `NGINX_CLIENT_MAX_BODY_SIZE`（既定100M） | 上限に関与（環境変数ドキュメント） | ○ |

## 7. ローカル × Web版 比較表

| 項目 | ローカル | Web版 | 判定 |
|---|---|---|---|
| Difyのバージョン | 取得したタグ | 公式ブログのCloud予告は未記入のひな形。実際の番号は確認できず | 比較不可 |
| api・web のタグ | `docker-compose.yaml` の `image:` 行（確認時点のmainは1.18.0） | 確認手段が見つからなかった | 比較不可 |
| nginx | `nginx:latest`・IMAGE ID | 確認手段が見つからなかった | 比較不可 |
| コンテナの状態・ログ | `ps` / `logs` | 確認手段が見つからなかった | 比較不可 |
| アプリのLogsタブ（会話・実行） | あり（既定は無期限保持） | あり（Sandboxは30日で削除） | 比較可（条件をそろえた場合） |
| Workflow実行ログの書き出し | － | Settings > Archived logs（月ごとのZIP・CSV） | Web版のみ |
| 会話ログの書き出し | － | 記載が見つからなかった | 確認できず |

## 8. 消す操作の注意【最重要】

**消す前の鉄則：先に「見る」「保存する」。消したあとは、確認したかった状態に戻れません。**
凡例：危険度 ★★★＝データが戻らない可能性が高い／★★＝環境が変わる／★＝限定的（★の段階づけは私の判断で、公式の分類ではありません）。「戻せるか」は、公式に書かれている範囲だけを書き、書かれていない場合は「書かれていない」としています。

### 8-1. 消すコマンド一覧

| No | 危険度 | コマンド | 何が消えるか（公式の説明） | 戻せるか | 確認 |
|---|---|---|---|---|---|
| 1 | ★★★ | `wsl --unregister <ディストリ名>` | そのディストリビューションの全データ・設定・ソフトウェア（"all data, settings, and software associated with that distribution will be permanently lost"） | 公式：永久に失われる | ○ |
| 2 | ★★★ | `docker exec -it docker-api-1 flask reset-encrypt-key-pair` | 全ワークスペースのLLM認証情報とツール認証情報（ビルトイン・カスタム・MCP）が削除される。再入力が必要 | 公式：「この操作は元に戻せません」 | ○ |
| 3 | ★★★ | `docker compose down -v`（`--volumes`） | コンテナ・ネットワークに加え、Composeファイルで宣言された名前付きボリュームと、コンテナに付いた匿名ボリュームを削除 | 戻せるとは書かれていない | ○ |
| 4 | ★★★ | `docker system prune --volumes` | 未使用のコンテナ・ネットワーク・イメージ等に加え、匿名ボリューム。公式：既定ではボリュームは「大事なデータを消さないため」削除されない | 戻せるとは書かれていない | ○ |
| 5 | ★★★ | `docker volume prune` | 未使用の匿名ローカルボリューム（`-a`で未使用の全ボリューム） | 戻せるとは書かれていない | ○ |
| 6 | ★★ | `docker system prune` | 未使用のコンテナ・ネットワーク・イメージ（dangling と未使用）、ビルドキャッシュ。実行前に "Are you sure you want to continue? [y/N]" と確認が出る | 戻せるとは書かれていない | ○ |
| 7 | ★★ | `docker system prune -a` | 上記に加え、未使用のイメージをすべて（dangling だけでなく） | 戻せるとは書かれていない | ○ |
| 8 | ★★ | `docker image prune -f` | 未使用イメージ。`-f` は確認プロンプトなしで実行 | 戻せるとは書かれていない | ○ |
| 9 | ★★ | `docker compose down` | コンテナとネットワークを削除（"Stop and remove containers, networks"） | － | ○ |
| 10 | ★★ | `docker compose down --rmi all`（`local`） | サービスが使うイメージも削除。`local` はカスタムタグの無いイメージのみ | 戻せるとは書かれていない | ○ |
| 11 | ★★ | `docker compose down --remove-orphans` | Composeファイルに無いサービスのコンテナも削除 | － | ○ |
| 12 | ★ | `docker image rm <イメージ>` | イメージを削除。タグが複数ある場合は、タグだけが消える。実行中コンテナのイメージは `-f` なしでは消せない | － | ○ |
| 13 | ★★ | `docker image rm -f <イメージ>` | 実行中コンテナのイメージも強制削除（"Force removal of the image"） | － | ○ |
| 14 | ★★ | `git checkout <version>` | 作業ツリーが別の版に切り替わる。tracked ファイルを編集していた場合は、先にstashする（公式のアップグレード手順2） | 公式に記載なし | ○ |
| 15 | ★★ | `cp .env.example .env`（既存の`.env`がある場合） | 既存の設定を上書きする恐れ。公式：テンプレートを既存ファイルに上書きコピーすると、上書き設定（overrides）が失われる | 公式：discards your overrides | ○ |
| 16 | ★★ | `> ファイル名`（リダイレクト） | 同名ファイルを上書きし、前の内容が消える | 一般的なシェルの動作 | × |
| 17 | ★★★ | `rm -rf <フォルダ>` | フォルダを丸ごと削除（`docker/volumes/` や `evidence/` を消さないこと） | 一般的なLinuxの動作。公式ページ未確認 | × |

### 8-2. Difyのアプリ・ログを消す操作

| No | 危険度 | 操作 | 内容（公式の説明） | 確認 |
|---|---|---|---|---|
| 1 | ★★★ | Web版 Sandbox のログ保持 | Sandboxプランは、全種類のログが30日保持。古い記録は完全に削除され、プランを上げても戻らない | ○ |
| 2 | ★★ | Web版 アーカイブ月の削除 | 削除できるのはワークスペースのオーナーのみ。ダウンロード準備したZIPは24時間有効 | ○ |
| 3 | ★★ | セルフホストのログ自動削除 | `WORKFLOW_LOG_CLEANUP_ENABLED` と `WORKFLOW_LOG_RETENTION_DAYS`（既定30）、`ENABLE_CLEAN_MESSAGES` と `SANDBOX_EXPIRED_RECORDS_RETENTION_DAYS`（既定30）。有効にすると毎日の定期処理で削除。既定では無期限保持 | ○ |
| 4 | ★ | 会話・ログの削除 | 会話やログを消しても、その中でアップロードされたファイルは消えない（"does not erase the files uploaded in them"） | ○ |

### 8-3. 差分確認で「消してはいけないもの」

| No | 守るもの | 理由 | 確認 |
|---|---|---|---|
| 1 | `docker/volumes/` | 公式がアップグレード前のバックアップ対象に挙げている | ○ |
| 2 | `docker/.env`、各サービスの`.env`、カスタムのComposeファイル | 同上（バックアップ対象） | ○ |
| 3 | `local_sandbox` の名前付きボリューム（使っている場合） | 同上（別途バックアップ） | ○ |
| 4 | 外部のデータベース・ストレージ | 同上（"any external databases and storage"） | ○ |
| 5 | 保存したログ・`images.txt` 等の証拠（`evidence/`） | 消すと、確認したかった状態を再現できない | × |
| 6 | コンテナ（`down`の前に） | コンテナを消すと、そのコンテナのログが取れなくなる可能性。**先に `logs` を保存**（公式未確認・一般的な理由） | × |
| 7 | イメージ（`image rm` / `prune` の前に） | 消すとIMAGE IDの確認ができなくなる。**先に `images` / `image ls --digests --no-trunc` を保存** | × |

### 8-4. 消す前のチェック（この順で）

```mermaid
flowchart TD
  A["消したい"] --> B{"先に見る・保存した？<br/>ps / images / image ls / logs"}
  B -->|"いいえ"| C["先に保存する"]
  C --> B
  B -->|"はい"| D{"docker/volumes と .env を<br/>バックアップした？"}
  D -->|"いいえ"| E["docker compose stop → コピー"]
  E --> D
  D -->|"はい"| F{"コマンドの説明を<br/>公式で読んだ？"}
  F -->|"いいえ"| G["公式を読む"]
  G --> F
  F -->|"はい"| H["影響範囲が最小のコマンドを選ぶ"]
  H --> I["実行"]
```

| No | チェック | OK |
|---|---|---|
| 1 | 見る・保存するコマンドを先に実行した（`ps`、`images`、`image ls --digests --no-trunc`、`logs`） | □ |
| 2 | `docker compose stop` で止めてから、`docker/volumes/`・`.env` 等をコピーした | □ |
| 3 | 実行するコマンドの公式の説明を読んだ（特に `-v` `-a` `--volumes` `-f` `--rmi`） | □ |
| 4 | `-v` / `--volumes` / `-a` / `-f` を付けていない（付ける理由が説明できる場合のみ付ける） | □ |
| 5 | 対象の名前を確認した（`wsl --unregister` のディストリ名、`rm -rf` のパス） | □ |
| 6 | 消した後に影響がないか、`docker compose ps --all` で確認する準備がある | □ |
| 7 | 迷ったら、消さずに止める（`docker compose stop`）か、別のフォルダに移して様子を見る | □ |

### 8-5. 影響が小さい代わりの方法

| やりたいこと | 消す方法（危険） | 代わりの方法 |
|---|---|---|
| 一時的に止めたい | `docker compose down` | `docker compose stop`（デプロイを止める。公式のアップグレード手順でも使用） |
| 別の版を試したい | 既存フォルダを消す | 別のフォルダに `git clone --branch <version>`（＋ポート番号を分ける） |
| 古いイメージが気になる | `docker system prune -a` | まず `docker image ls` で確認し、必要なものだけ `docker image rm <イメージ>`（実行中は消せない） |
| 設定を変えたい | `.env` を作り直す | `.env.example` と `.env` を比べ、既存ファイルを更新する（公式の方針） |
| WSLを整理したい | `wsl --unregister` | 先に `wsl --export <ディストリ名> <ファイル名>`（公式にあるエクスポート）。なお、エクスポートが復元に十分かは公式ページ未確認 |
| ログを減らしたい | 自動削除を有効にする | 先に必要な期間のログを保存してから設定する |

## 9. 注意（やってはいけないこと）

| No | 注意 | 理由 |
|---|---|---|
| 1 | `docker compose config` の出力を貼らない | シークレットを含む（Dify公式） |
| 2 | `>` は上書き | 同名で保存し直すと前の内容が消える。日時フォルダで分ける |
| 3 | `logs` は `--tail` なしだと全行 | 既定が `all`（公式） |
| 4 | `up` / `checkout` / `stop` は先に実行しない | 確認したい状態が変わる。見る・保存するが先 |
| 5 | ログを貼る前に目で確認 | 機密が入るかどうかは公式未確認 |
| 6 | 「存在しない」と断定しない | Web版の内部確認は「手順が見つからなかった」まで |

## 10. 未確認・要確認

| No | 項目 |
|---|---|
| 1 | 実機でのコマンド実行（全て未実施） |
| 2 | `docker image inspect` に渡せるのが名前かIDか（公式は `IMAGE [IMAGE...]` のみ）。出力のID項目名も未確認 |
| 3 | `docker compose config` のDocker公式のコマンド説明 |
| 4 | `docker-compose logs`（Dify公式の表記）と `docker compose logs` の関係 |
| 5 | `docker-compose.yaml` の1.18.0は確認時点のmain。自分のcheckout版を見る |
| 6 | 8080・8443等の番号は説明用の例 |
| 7 | 「戻せるか」欄：公式に書かれていない場合は「書かれていない」。復元できるかどうかは未確認 |
| 8 | `docker compose down`（`-v`なし）でボリュームが残る点は、`-v`の説明からの読み取り。既定の動作の明文は未確認 |
| 9 | コンテナを消すとログが取れなくなる点は、一般的な理由で公式未確認 |
| 10 | `rm -rf`、リダイレクトの上書きは一般的なシェルの動作で、公式ページ未確認 |
| 11 | `wsl --export` で復元に十分かは未確認 |
| 12 | 削除系ページは2026-12-01に取得ツール経由で確認。内容は更新されうる |
| 13 | 危険度（★）の段階づけは私の判断 |
| 14 | 同じプロジェクト名の2つの環境を同時に動かしたときの挙動は、公式ページに記載なし（2026-12-02再確認） |
| 15 | 「既定ではボリュームは大事なデータを消さないため削除されない」は、公式英文の日本語訳（意訳） |

## 参考（公式）
- [Dify Docker Compose quick start / Upgrade](https://docs.dify.ai/en/self-host/quick-start/docker-compose)
- [Dify 環境変数](https://docs.dify.ai/en/self-host/configuration/environments)
- [Dify Cloud: Logs](https://docs.dify.ai/en/cloud/use-dify/monitor/logs.md) ／ [セルフホスト: Logs](https://docs.dify.ai/en/self-host/use-dify/monitor/logs.md)
- [docker compose logs](https://docs.docker.com/reference/cli/docker/compose/logs.md) ／ [ps](https://docs.docker.com/reference/cli/docker/compose/ps.md) ／ [images](https://docs.docker.com/compose/reference/images/)
- [docker compose down](https://docs.docker.com/reference/cli/docker/compose/down.md) ／ [system prune](https://docs.docker.com/reference/cli/docker/system/prune.md) ／ [image rm](https://docs.docker.com/reference/cli/docker/image/rm.md) ／ [image prune](https://docs.docker.com/reference/cli/docker/image/prune.md) ／ [volume prune](https://docs.docker.com/reference/cli/docker/volume/prune.md)
- [Microsoft Learn: WSL basic commands](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)
- [docker image ls](https://docs.docker.com/reference/cli/docker/image/ls.md) ／ [inspect](https://docs.docker.com/reference/cli/docker/image/inspect.md)
- [Docker Desktop WSL 2 backend](https://docs.docker.com/desktop/features/wsl.md)
- [Microsoft Learn: Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
