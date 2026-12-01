---
title: "ローカルDifyとWeb版は同じバージョン？WSL・Dockerで確認できること、できないこと"
emoji: "🔍"
type: "tech"
topics: ["dify", "docker", "wsl", "nginx", "windows"]
published: false
---

WindowsのWSLとDockerで動かしたローカルのDifyについて、バージョン・イメージID・nginxをコマンドで確認する方法をまとめました。あわせて、Web版（Cloud）と比べられる範囲を、公式の記述で整理します。所要時間は読んで15分、手を動かして30分ほどです。

:::message alert
先に結論です。ローカル側は、コマンドで確認できます。Web版（Cloud）のコンテナやイメージIDを見る公式の手順は、私が確認した範囲では見つかりませんでした（「存在しない」とは断定しません）。だから「Web版とイメージIDまで同じ」とは言えません。
:::

## 目的

読み終わると、次のことができます。

1. WSL2とDocker Desktopの設定を確認できる
2. バージョンを指定してDifyを取得し、状態を確認できる
3. `docker compose images` と `docker image ls --digests` の意味を説明できる
4. nginxについて、記録しておく項目を言える
5. Web版について「確認できたこと」と「確認できなかったこと」を分けて書ける

## 背景：なぜ確認するのか（Why）

ローカルで試した結果を、Web版での判断に使いたい場面があります。そのとき「同じバージョンのつもり」では、結果の意味が薄れます。そこで、ローカル側を確認して記録に残します。

ただし、比べられるものと比べられないものがあります。ここを混ぜないことが、この記事の主題です。

```mermaid
flowchart LR
  A["ローカル Dify"] --> B["確認できる<br/>バージョン・イメージ・nginx"]
  C["Web版 Cloud"] --> D["内部は確認手段が<br/>見つからなかった"]
  B --> E["記録して比較表へ"]
  D --> E
```

図の読み方：左のローカルは、コマンドで確認して記録に残せます。右のWeb版は、確認できなかったことを、そのまま「できなかった」と書きます。

## 手順（What / How）

### 1. WindowsにWSLを入れる

PowerShellを管理者で開いて、次を実行し、再起動します。

```powershell
wsl --install
```

Microsoft公式では、このコマンドは「WSLに必要な機能を有効にして、Ubuntuを入れる」ものです。要件は、Windows 10 バージョン2004以降（ビルド19041以降）、またはWindows 11です。

WSL1かWSL2かは、次で確認します。

```powershell
wsl -l -v
```

`-l` は `--list`、`-v` は `--verbose` の省略形です（公式の完全形は `wsl.exe --list --verbose`）。

### 2. Docker DesktopでWSLを使う

Docker公式では、WSL2バックエンドに、最低でもWSLバージョン2.1.5が必要です。Docker Desktopの設定で、次を確認します。

1. Settings の General で「Use WSL 2 based engine」を選ぶ
2. Settings の Resources の WSL Integration で、使うディストリビューションを有効にする

### 3. バージョンを指定してDifyを取得する

Difyのクイックスタートは、バージョンを指定して取得します。`<version>` は、リリースのタグです。

```bash
git clone --branch <version> --depth 1 https://github.com/langgenius/dify.git
cd dify/docker
cp .env.example .env
docker compose up -d
docker compose ps --all
```

1. `--branch <version>`：そのタグを取得します
2. `--depth 1`：履歴を最小にします（一般的なgitの意味。公式ページでの説明は確認していません）
3. `docker compose ps --all`：状態を確認します。公式の目安は、長く動くサービスが `Up` か `healthy`、`init_permissions` が終わると `Exited (0)` です

既存の環境を別のバージョンにするときは、公式のアップグレード手順を使います。`git fetch --tags origin` と `git checkout <version>` です。その前に `docker compose stop` でデプロイを止めて、バックアップします。データベースが書き込み中にならないようにするためです。

### 4. 今、どのバージョンで動いているか

公式のアップグレード手順のページには、動いているバージョンを確認するコマンドは、確認した範囲で書かれていませんでした。そこで、手元で確かめられる事実を使います。

1. 自分が `checkout` したタグ
2. `docker-compose.yaml` の `image:` 行

公式リポジトリのmainブランチを確認した時点では、`api` と `web` は `langgenius/dify-api:1.18.0`、`langgenius/dify-web:1.18.0`、nginxは `nginx:latest` でした。これは確認した時点の記述です。実際には、自分が取得したバージョンのファイルを見てください。

使われているイメージは、次で見られます。

```bash
docker compose images
```

Docker公式では「作られたコンテナが使っているイメージを一覧する」コマンドです。`-q` でIDだけ、`--format` で `table` か `json` を選べます。

### 5. イメージIDとダイジェスト

```bash
docker image ls --digests
```

`--digests` を付けると、ダイジェストも出ます。公式では、v2以降の形式のイメージは、内容に基づく識別子（digest）を持ちます。

詳細は次で見ます。

```bash
docker image inspect <イメージ>
```

「1つ以上のイメージの詳細情報を表示する」コマンドで、`--format` でJSONやテンプレートの形に絞れます。出力のフィールド名の例は、公式ページになかったので、ここでは扱いません。

### 6. nginxを確認する

composeでは、nginxは `nginx:latest` です。バージョン番号が固定されていません。

:::message
ここからは、公式の記述ではなく、私の補足です。タグが固定されていないので、取得した時期によってIDが変わる可能性があります。だから、イメージ名・IMAGE ID・取得した日を記録しておくと、あとで比べられます。この「変わりうる」という点は、確認した公式ページには書かれていません。
:::

設定は `dify/docker/nginx` の下にあります。公式のトラブルのページにも、`conf.d` を編集する手順があります。設定で挙動が変わる公式の例は、アップロード上限です。環境変数ドキュメントに、`NGINX_CLIENT_MAX_BODY_SIZE`（既定 `100M`）と書かれています。

## 比較表のひな形

| 項目 | ローカル | Web版 | 判定 |
|---|---|---|---|
| Dify（Community Edition）のバージョン | 取得したタグを記入 | 公式ブログのひな形に記載はあるが、番号は未記入 | 比較不可 |
| api・web のタグ | image 行を記入 | 確認手段が見つからなかった | 比較不可 |
| nginx のタグ・IMAGE ID | 記録 | 確認手段が見つからなかった | 比較不可 |
| 起動状態 | `ps --all` の結果 | － | － |

## つまずきポイント

1. 「バージョン番号が同じなら、中身も同じ」とは言えません。確認できるのは、自分のイメージのタグとIDだけです
2. `nginx:latest` を「いつも最新で、誰でも同じ」と思い込まないでください
3. `docker compose config` の出力は、公式のアップグレード手順で「機密を含むので非公開に」と書かれています。貼る前に確認してください

## おまけ：Cloudと公式ブログの関係

Dify公式ブログに、Cloudのリリース予告のページがあります。ただし、私が確認したときは、`{{CE_VERSION}}` などが未記入のひな形でした。「このリリースは Dify Community Edition ○○ に基づく」「一致するバージョンでローカルを立ち上げる」という文はありますが、実際のバージョン番号はありません。Cloudの実際の根拠としては使えません。

## 実務チートシート

ここからは、現場でそのまま使える形にまとめます。公式で裏が取れた部分と、私の補足を、はっきり分けています。

### 全体の流れ

```mermaid
flowchart TD
  S["検証したい版を決める"] --> P["版ごとにフォルダを分ける"]
  P --> N["ポート番号を分ける"]
  N --> U["docker compose up -d"]
  U --> C["ps --all で状態確認"]
  C --> I["images と ls --digests で記録"]
  I --> T["比較表に書く"]
  T --> W["Web版は確認できた範囲だけ書く"]
```

図の読み方：上から順に進みます。最後のWeb版は、確認できたことだけを書きます。

### A. ポート番号とフォルダを分ける

同じパソコンで2つの版を動かすとき、考えることは2つです。

1. フォルダを分ける（版ごとに `git clone --branch <version>`）
2. 公開するポート番号を分ける

```mermaid
flowchart LR
  B["ブラウザ"] -->|"localhost:80"| N1["版A nginx"]
  B -->|"localhost:8080"| N2["版B nginx"]
  subgraph F1["フォルダ dify-A"]
    N1 --> S1["api / web など"]
  end
  subgraph F2["フォルダ dify-B"]
    N2 --> S2["api / web など"]
  end
```

図の読み方：ブラウザから見ると、入口のポート番号で、どちらの版かが決まります。

公式で確認できたことは、次の3点です。

1. `EXPOSE_NGINX_PORT`（既定80）と `EXPOSE_NGINX_SSL_PORT`（既定443）は、Nginxにつながるホスト側のポート（環境変数ドキュメント）
2. Dockerの `-p HOST:CONTAINER` は、ホスト側とコンテナ側のポートの対応。例：`docker run -d -p 8080:80 nginx` を `http://localhost:8080` で開く（Docker公式）
3. Composeのプロジェクト名は、既定でディレクトリ名。優先順位は `-p`、`COMPOSE_PROJECT_NAME`、`name:`、ディレクトリ名の順（Docker公式）

```bash
# 版Bのフォルダで、docker/.env を編集（番号は説明用の例）
EXPOSE_NGINX_PORT=8080
EXPOSE_NGINX_SSL_PORT=8443
```

:::message alert
重要：版ごとにフォルダを分けても、各クローンの `dify/docker` は、ディレクトリ名がどれも `docker` です。Compose公式では、既定のプロジェクト名は「Composeファイルがあるディレクトリ名」です。そのため、同じプロジェクト名になる可能性があります。同じ名前の2つの環境を同時に動かしたときの挙動は、公式ページに記載がありませんでした。`-p <名前>`、環境変数 `COMPOSE_PROJECT_NAME`、`name:` のどれかで、名前を分けてください（優先順位は `-p` が最上位）。
:::

:::message
補足（公式外）：同じホストポートは、2つのサービスで同時に使えません。だから、HTTPSも使う場合は、`EXPOSE_NGINX_SSL_PORT` も分けます。他にホスト側へ公開されるポートがないかは、`docker compose ps --all` の出力で、自分の環境を見て確認してください。また、Difyの公式ドキュメントには、複数の版を同時に動かす手順は、確認した範囲では見つかりませんでした。この構成は、公式の部品を組み合わせた、私の整理です。
:::

### B. イメージの差分を確認する

```mermaid
flowchart TD
  A["版Aで images と ls --digests を保存"] --> D["版Bでも同じ方法で保存"]
  D --> E["2つのファイルを比べる"]
  E --> F{"差分あり？"}
  F -->|"あり"| G["どのサービスか記録"]
  F -->|"なし"| H["差分なしと記録"]
  G --> I["nginx か api か web かを分ける"]
```

図の読み方：同じ方法で2回記録して比べます。差があれば、どのサービスかを分けて書きます。

```bash
# 版Aのフォルダで
docker compose images > ../images-A.txt
docker image ls --digests > ../ls-A.txt
# 版Bのフォルダで
docker compose images > ../images-B.txt
docker image ls --digests > ../ls-B.txt
# 比べる（Linux / WSL の一般的なコマンド）
diff ../images-A.txt ../images-B.txt
```

`diff` は、2つのファイルの違いを出す一般的なコマンドです（公式ページでの確認はしていません）。`>` は、出力をファイルに保存する記号です。

Dify公式のアップグレード手順にも、差分を取る考え方があります。「更新の前に `docker compose config` の出力を保存して、更新の後に新しい出力と比べる」というものです。ただし、公式は「シークレットを含むので非公開にする」と書いています。保存したファイルを、チャットやissueに貼らないでください。

:::message
補足（公式外）：設定ファイルの差分は、`git diff <タグA> <タグB> -- docker/` で見る方法が使えます。これは一般的なgitの使い方で、Difyの公式ページには書かれていません。
:::

### C. ローカルとWeb版の判定

```mermaid
flowchart TD
  Q["比べたい項目"] --> R{"ローカルでコマンド確認できる？"}
  R -->|"できる"| L["ローカル欄に記録"]
  R -->|"できない"| X["ローカル欄に理由"]
  L --> V{"Web版で確認できる公式の手順は？"}
  V -->|"見つかった"| Y["Web版欄に記録"]
  V -->|"見つからない"| Z["確認できなかったと書く"]
```

図の読み方：Web版は、公式の手順が見つかった項目だけ記録します。見つからない項目は「見つからなかった」と書きます。「存在しない」とは書きません。

### D. 1枚にまとめたチートシート

| やりたいこと | コマンド・設定 | 公式で確認 |
|---|---|---|
| WSLを入れる | `wsl --install` | ○ |
| WSLのバージョン確認 | `wsl -l -v` | ○ |
| 版を指定して取得 | `git clone --branch <version> --depth 1` | ○（`--depth 1` の意味は未確認） |
| 版を切り替える | `git fetch --tags origin` → `git checkout <version>` | ○ |
| 公開ポートを変える | `docker/.env` の `EXPOSE_NGINX_PORT` | ○ |
| 状態を見る | `docker compose ps --all` | ○ |
| 使用イメージを見る | `docker compose images` | ○ |
| ダイジェストを見る | `docker image ls --digests` | ○ |
| イメージの詳細 | `docker image inspect <名前>` | ○（出力例は未確認） |
| 構成の差分用に保存 | `docker compose config`（機密あり） | ○ |
| 2つの出力を比べる | `diff` / `git diff` | ×（公式外の補足） |

## チェックリスト

- [ ] `wsl -l -v` でWSLのバージョンを確認した
- [ ] Docker Desktopで WSL Integration を有効にした
- [ ] バージョンを指定して取得し、`docker compose ps --all` で状態を確認した
- [ ] `docker compose images` と `docker image ls --digests` の結果を記録した
- [ ] 比較表に「確認できなかった」行を入れた
- [ ] 版ごとにフォルダとポート番号を分けた
- [ ] 2つの版の `images` と `ls --digests` を保存して比べた

## まとめ

ローカル側は、バージョン・イメージID・nginxを、コマンドで確認して記録できます。Web版の内部は、確認する公式の手順が見つかりませんでした。だから、確認できたことと、できなかったことを分けて書く。これが、この検証の結論です。

## 参考（公式）

- [Dify Docker Compose quick start / Upgrade](https://docs.dify.ai/en/self-host/quick-start/docker-compose)
- [Dify docker-compose.yaml](https://www.github.com/langgenius/dify/blob/main/docker/docker-compose.yaml)
- [Dify 環境変数](https://docs.dify.ai/en/self-host/configuration/environments)
- [Dify Cloud Release（ひな形）](https://dify.ai/blog/dify-cloud-release-previews)
- [docker image ls](https://docs.docker.com/reference/cli/docker/image/ls.md)
- [docker image inspect](https://docs.docker.com/reference/cli/docker/image/inspect.md)
- [docker compose images](https://docs.docker.com/compose/reference/images/)
- [Docker 公式（`-p`、Composeのプロジェクト名）](https://docs.docker.com/)
- [Docker Desktop WSL 2 backend](https://docs.docker.com/desktop/features/wsl.md)
- [Microsoft Learn: Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)

---

## 公開前チェック（著者用・公開時は削除）

- [ ] `docker image inspect` に渡せるのが、イメージ名かIDか（公式の書式は `IMAGE [IMAGE...]` で、名前かIDかの記載は未確認）を、実機で確認した

- [ ] 実機で全コマンドを実行した（**未実行**：本記事は公式ページの引用照合のみ）
- [ ] `docker-compose.yaml` の1.18.0を、公開時点のmainで再確認した
- [ ] Mermaidがプレビューで表示された
- [ ] 機密情報・社名が含まれていない
- [ ] `published: false` を `true` に変更した

## 【要確認】一覧

1. 実機でのコマンド実行（未実施）
2. `--depth 1` の意味（一般的なgit知識で、公式の説明は未確認）
3. `docker image inspect` の出力フィールド例（公式ページに無し）
4. `nginx:latest` が取得時期で変わりうる点（公式外の補足）
5. 1.18.0は確認時点のmain。公開時に再確認
6. Zennのフロントマターは一般的な仕様。最新仕様は未確認
7. 複数の版の同時起動は、Dify公式に手順が見つからず、公式の部品を組み合わせた構成（未検証）
8. `EXPOSE_NGINX_SSL_PORT` を分ける必要、`diff`、`git diff` は公式外の補足
9. 8080・8443 は説明用の例
