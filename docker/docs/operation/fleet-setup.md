# Fleet セットアップ手順

作業場所: `docker/containers/el-stack/`  
版: 8.5.2

# 1. 作業ディレクトリへ移動する

```plaintext
何をするか:
  el-stack のディレクトリへ移動し、OrbStack とコンテナの状態を確認する。

何のためか:
  以降の編集対象は docker-compose.yaml と .env であり、コマンドもこの場所で打つ。
  Mac では Docker の本体が OrbStack なので、止まっていると docker compose が失敗する。

補足:
  起動済みなら orb start は何もしないか、起動済みと出る。
  この時点では es01 es02 es03 kibana の4つが見えればよい。
```

```bash
cd docker/containers/el-stack
orb start
docker compose ps
```

# 2. `.env` にパスワードを追加する

```plaintext
何をするか:
  .env に ELASTIC_PASSWORD と KIBANA_PASSWORD を追加する。

何のためか:
  Security をオンにすると、Elasticsearch へ入るときにパスワードが必要になる。
  ELASTIC_PASSWORD は管理者 elastic 用で、Kibana ログインと curl 確認に使う。
  KIBANA_PASSWORD は Kibana が ES に繋ぐ kibana_system 用で、画面ログインには使わない。

補足:
  パスワードは英数字のみ、6文字以上。次の setup が記号入りを想定していない。
  LICENSE=basic は無償ライセンスの明示。省略しても basic になる。
```

```env
LICENSE=basic
ELASTIC_PASSWORD=（英数字6文字以上）
KIBANA_PASSWORD=（英数字6文字以上）
```

# 3. CA とノード証明書を作る

```plaintext
何をするか:
  compose に setup サービスと certs volume を追加し、起動時に CA とノード証明書を作る。

何のためか:
  Security オンの複数ノードでは、相手が本物かを証明書で確かめる。
  CA はその証明書を発行する親で、es01 es02 es03 の証明書はすべてこの CA が署名する。
  同じ CA を信頼していれば、ノード同士も Kibana も相手を受け入れられる。

補足:
  証明書は certs volume に保存し、es01〜es03 と Kibana が同じものを読む。
  setup は証明書作成のあと、ES の起動を待ち、kibana_system のパスワードを設定して終了する。
```

`docker-compose.yaml` の `services:` 直下に、次を追加する。

```yaml
  setup:
    image: docker.elastic.co/elasticsearch/elasticsearch:${STACK_VERSION}
    volumes:
      - certs:/usr/share/elasticsearch/config/certs
    user: "0"
    command: >
      bash -c '
        if [ x${ELASTIC_PASSWORD} == x ]; then
          echo "Set the ELASTIC_PASSWORD environment variable in the .env file";
          exit 1;
        elif [ x${KIBANA_PASSWORD} == x ]; then
          echo "Set the KIBANA_PASSWORD environment variable in the .env file";
          exit 1;
        fi;
        if [ ! -f config/certs/ca.zip ]; then
          echo "Creating CA";
          bin/elasticsearch-certutil ca --silent --pem -out config/certs/ca.zip;
          unzip config/certs/ca.zip -d config/certs;
        fi;
        if [ ! -f config/certs/certs.zip ]; then
          echo "Creating certs";
          echo -ne \
          "instances:\n"\
          "  - name: es01\n"\
          "    dns:\n"\
          "      - es01\n"\
          "      - localhost\n"\
          "    ip:\n"\
          "      - 127.0.0.1\n"\
          "  - name: es02\n"\
          "    dns:\n"\
          "      - es02\n"\
          "      - localhost\n"\
          "    ip:\n"\
          "      - 127.0.0.1\n"\
          "  - name: es03\n"\
          "    dns:\n"\
          "      - es03\n"\
          "      - localhost\n"\
          "    ip:\n"\
          "      - 127.0.0.1\n"\
          > config/certs/instances.yml;
          bin/elasticsearch-certutil cert --silent --pem -out config/certs/certs.zip --in config/certs/instances.yml --ca-cert config/certs/ca/ca.crt --ca-key config/certs/ca/ca.key;
          unzip config/certs/certs.zip -d config/certs;
        fi;
        echo "Setting file permissions";
        chown -R root:root config/certs;
        find . -type d -exec chmod 750 \{\} \;;
        find . -type f -exec chmod 640 \{\} \;;
        echo "Waiting for Elasticsearch availability";
        until curl -s --cacert config/certs/ca/ca.crt https://es01:9200 | grep -q "missing authentication credentials"; do sleep 30; done;
        echo "Setting kibana_system password";
        until curl -s -X POST --cacert config/certs/ca/ca.crt -u "elastic:${ELASTIC_PASSWORD}" -H "Content-Type: application/json" https://es01:9200/_security/user/kibana_system/_password -d "{\"password\":\"${KIBANA_PASSWORD}\"}" | grep -q "^{}"; do sleep 10; done;
        echo "All done!";
      '
    healthcheck:
      test: ["CMD-SHELL", "[ -f config/certs/es01/es01.crt ]"]
      interval: 1s
      timeout: 5s
      retries: 120
```

`volumes:` に次を追加する。

```yaml
  certs:
```

できるファイルの例:

- `certs/ca/ca.crt` … CA 証明書
- `certs/ca/ca.key` … CA の秘密鍵
- `certs/es01/es01.crt` / `es01.key` … es01 用
- `certs/es02/` / `certs/es03/` … 同様

# 4. 各 ES ノードを Security ON にする

```plaintext
何をするか:
  es01 es02 es03 の Security を ONにする (クラスタ全体に鍵をかける)
  各ノードには「自分用の証明書と秘密鍵」と、クラスタ共通の CA（ca.crt のコピー）を渡す。
  CA は1つで、証明書だけがノードごとに違う。

何のためか:
  Fleet は、Security ON のクラスタでないと Agent を有効化できない
　各esノードへの通信 (9200番) を HTTPS化するため
  各esノード間の通信 (9300番) を TLS にするため

補足:
  TLS は通信を暗号化する仕組みで、設定名は transport.ssl。
  証明書ファイル名はノード名に合わせる。es02 に es01 の証明書を書くと起動に失敗する。
  証明書ができるまで ES を起動しないよう、setup の完了待ちも入れる。
```

es01 / es02 / es03 で、Security OFF の3行を次に置き換える。証明書ファイル名はノード名に合わせる。

```yaml
- ELASTIC_PASSWORD=${ELASTIC_PASSWORD}
- xpack.security.enabled=true
- xpack.security.http.ssl.enabled=true
- xpack.security.http.ssl.key=certs/es01/es01.key
- xpack.security.http.ssl.certificate=certs/es01/es01.crt
- xpack.security.http.ssl.certificate_authorities=certs/ca/ca.crt
- xpack.security.http.ssl.verification_mode=certificate
- xpack.security.transport.ssl.enabled=true
- xpack.security.transport.ssl.key=certs/es01/es01.key
- xpack.security.transport.ssl.certificate=certs/es01/es01.crt
- xpack.security.transport.ssl.certificate_authorities=certs/ca/ca.crt
- xpack.security.transport.ssl.verification_mode=certificate
- xpack.license.self_generated.type=${LICENSE}
```

各ノードに volume と起動待ちを追加する。

```yaml
    depends_on:
      setup:
        condition: service_healthy
    volumes:
      - es01-data:/usr/share/elasticsearch/data
      - certs:/usr/share/elasticsearch/config/certs
```

es02 / es03 は証明書パスと data volume 名の `es01` を、自分のノード名に変える。

# 5. Kibana -> ESへの接続プロトコルを HTTP -> HTTPSに変更する

```plaintext
何をするか:
  Kibana が Elasticsearch（es01）へ繋ぐ接続先を http://es01:9200 から https://es01:9200 に変える。
  Kibana が ES に入るための専用ユーザー kibana_system と、ES の証明書を確認するための CA を渡す。
  (kibana は 常にes01に接続する。es01越しに02,03のシャードも確認する)

何のためか:
  Kibana は画面担当で、データの本体は Elasticsearch 側にある。
  Security オンのあとの 9200 番は HTTP では受け付けない。
  接続ユーザーは Kibana 専用の kibana_system。画面ログインは elastic。

補足:
  パスワードは手順2の KIBANA_PASSWORD。
  HTTPS では相手の証明書確認が必要なので、手順3の CA を Kibana にも渡す。
  画面の言語設定 I18N_LOCALE=ja-JP はそのまま残す。
```

```yaml
- ELASTICSEARCH_HOSTS=https://es01:9200
- ELASTICSEARCH_USERNAME=kibana_system
- ELASTICSEARCH_PASSWORD=${KIBANA_PASSWORD}
- ELASTICSEARCH_SSL_CERTIFICATEAUTHORITIES=config/certs/ca/ca.crt
```

volume を追加する。

```yaml
- certs:/usr/share/kibana/config/certs
```

# 6. クラスタを作り直す

```plaintext
何をするか:
  docker compose down -v で volume を消し、Security オンの状態で起動し直す。

何のためか:
  今の data volume は Security オフで作られている。
  設定だけオンにすると、古い状態が残って起動やログインが失敗することがある。
　一度消して作り直す

補足:
  -v は名前付き volume を消す指定。消えるのはラボの ES データと作り直し前の証明書。
  手順書、docker-compose.yaml、.env は消えない。
  作り直した直後はデータが空だが、この段階では問題ない。
  setup が Exited (0) なら、証明書作成とパスワード設定は成功。
```

```bash
docker compose down -v
docker compose up -d
docker compose ps
```

`setup` は `Exited (0)`、ES 3台と Kibana は Up であること。

# 7. Security ON を確認する

```plaintext
何をするか:
  パスワードなしでは入れないこと、正しい CA と elastic なら入れることを確認する。

何のためか:
  コンテナが Up でも、Security が意図どおりとは限らない。
  守りたい入口が閉じていて、正しい鍵なら入れる状態かを先に確かめる。

補足:
  自前 CA なので、curl には --cacert で CA を渡す。
  _cat/nodes で名前が3つ見えれば、3台は同じクラスタに参加できている。
  Kibana に elastic でログインできることまで見る。
  ここが通るまで、Fleet の設定には進まない。
```

```bash
# HTTP では入れないことを確認する（Empty reply になればよい）
curl -sS http://localhost:9200

# ホストで curl するため、es01 から CA 証明書をコピーする
docker compose cp es01:/usr/share/elasticsearch/config/certs/ca/ca.crt ./ca.crt

# CA と elastic で HTTPS 接続できることを確認する（パスワードを聞かれる）
curl -sS --cacert ./ca.crt -u elastic https://localhost:9200

# 3台が同じクラスタに入っていることを確認する
curl -sS --cacert ./ca.crt -u elastic 'https://localhost:9200/_cat/nodes?v'
```

Kibana 画面に elastic で入れることを確認する。ブラウザで `http://localhost:5601` を開き、`elastic` でログインする。

# 8. Kibana に Fleet 用の暗号化キーを追加する

```plaintext
何をするか:
  .env と Kibana に、32文字以上の暗号化キーを追加して Kibana を入れ直す。

何のためか:
  Fleet の秘密情報（Agent に渡す鍵など）は、Kibana が扱える形（Saved Object）にしておく。
  保存先は Elasticsearch（.kibana 系インデックス）。
  Kibana は暗号化してから ES に書き、自分のキーであとから読み戻す。
  ES 上では秘密の欄は暗号文になる。このキーが無いと Fleet は止まってしまう。

補足:
  このキーは手順2のログインパスワードとは別物。画面ログインには使わない。
  一度決めたキーは変えない。変えると、以前暗号化したデータを読めなくなる。
  ログイン後に「管理 → Fleet」が開けば、Fleet Server を追加する準備は完了。
```

`.env`:

```env
KIBANA_ENCRYPTION_KEY=（32文字以上）
```

Kibana の environment:

```yaml
- XPACK_ENCRYPTEDSAVEDOBJECTS_ENCRYPTIONKEY=${KIBANA_ENCRYPTION_KEY}
```

```bash
docker compose up -d
```

Kibana にログインし、管理 → Fleet を開く。

# 9. Fleet 画面で Fleet Server の追加情報を出す

```plaintext
何をするか:
  Kibana の Fleet 画面で、あとから Fleet Server を起動するための材料を揃える。
  起動そのものは手順10以降で行う。

  次の4つをする。
  1. 今の Elasticsearch の証明書のフィンガープリントを確認する
     (接続先が本物か確かめるため、証明書の識別番号を確認する)
  2. Fleet Server の URL を https://localhost:8220 で登録する
  3. データの送り先を https://es01:9200 に直す
     (初期値は http://localhost:9200 のため)
  4. Quick Start で Fleet Server 用ポリシーを作り、次の3つをメモする
     - サービス用トークン (Fleet Server が ES に入るための鍵)
     - ポリシー ID (Fleet Server 用の指示書の番号)
     - Elasticsearch の URL (ポリシー、メトリクス等の集積場所)

何のためか:
  Fleet Server の起動には、サービス用トークンとポリシー ID が必要。
  これらの値は自分で作らず、Fleet 画面が発行する。
  受付 URL が未登録だと、ポリシー生成へ進めない。
  送り先が初期値のままだと、あとで Fleet Server が ES に届かない。
  フィンガープリントは、接続先の ES が本物かを確かめるために使う。

補足:
  Fleet Server の URL は https://localhost:8220。
  初期表示の https://fleet-server-host.com:8220 は入力例。
  ホスト欄へ直接打つだけでは登録されない。先に 設定 で登録する。
  Elasticsearch の送り先は https://es01:9200。
  初期値の http://localhost:9200 や、https://localhost:9200 のままでは使えない。
  フィンガープリントの計算は CUI、画面への貼り付けは GUI。
  画面の install コマンドは値を控えるために見る。Mac では実行しない。
  控える値は、サービス用トークン、ポリシー ID、Elasticsearch の URL。
  この時点では Fleet Server コンテナはまだ無くてよい。
  画面を閉じるとトークンを見失うことがあるので、控えてから次へ進む。
  手順10へ進む前に、設定画面の出力ホストが https://es01:9200 であることを確認する。
```

作業場所は `docker/containers/el-stack/`。

## 9-1. 今の CA を取り直し、フィンガープリントを出す

クラスタを作り直したあとは、手元の `ca.crt` が古いまま残ることがある。今の es01 から取り直す。証明書の中身は変えず、コピーして識別番号を出すだけ。

```bash
docker compose cp es01:/usr/share/elasticsearch/config/certs/ca/ca.crt ./ca.crt
openssl x509 -in ./ca.crt -noout -fingerprint -sha256
openssl x509 -in ./ca.crt -noout -fingerprint -sha256 | awk -F= '{print $2}' | tr -d ':'
```

1つ目の `openssl` は、コロン付きの番号を出す。表示例:

```plaintext
sha256 Fingerprint=AA:BB:CC:...
```

2つ目の `openssl` は、画面用に加工する。`Fingerprint=` とコロンを除く。表示例:

```plaintext
AABBCC...
```

画面に貼るのは、加工後の英数字だけの行。加工前の `AA:BB:CC:...` はコロンがあるのでエラーになる。エラー文は Base64 と出るが、このラボの Kibana 8.5.2 ではコロンを除いた16進を貼る。Base64 の値（末尾が `=` のもの）も、この画面では受け付けない。

この値は `.env` には書かない。手順9-3の出力設定に貼る。貼るまで控えておく。忘れても、同じコマンドでもう一度出せる。

## 9-2. Fleet Server の URL を登録する

1. Kibana に `elastic` でログインし、Fleet を開く
2. 上のタブから **設定** を開く
3. **Fleetサーバーホスト** の **ホストを編集** を押す
4. ホストURL に `https://localhost:8220` を入れる
5. **設定を保存して適用** を押す
6. 確認が出たら **保存してデプロイ** を押す
7. 一覧に `https://localhost:8220` が出ていることを確認する

保存確認の **保存してデプロイ** を押すまで、登録は残らない。すでに一覧にあれば、この小節は飛ばしてよい。

## 9-3. Elasticsearch の出力を直す

同じ **設定** 画面の **アウトプット** で、`default` / Elasticsearch の行を編集する。

1. アクション列の編集（鉛筆）を押す
2. ホスト を `https://es01:9200` に変える
3. **Elasticsearch CA信頼できるフィンガープリント（任意）** に、手順9-1で加工した値（コロンなしの16進）を入れる
4. **設定を保存して適用** を押す
5. 確認が出たら **保存してデプロイ** を押す
6. 一覧のホストが `https://es01:9200` になっていることを確認する
7. もう一度編集を開き、フィンガープリント欄に値が入っていることを確認する

Fleet Server は Docker ネットワーク上の `es01` へ HTTPS で繋ぐ。`localhost:9200` は Fleet Server コンテナ自身を指すので使えない。ホストが `https://localhost:9200` のままでも、手順10へは進まない。

## 9-4. Quick Start でポリシーを作り、値を控える

1. 上のタブから **エージェント** を開く
2. **Quick Start** が選ばれていることを確認する
3. **Fleetサーバーホスト** で `https://localhost:8220` を選ぶ
4. **Fleetサーバーポリシーの生成** を押す
5. **Fleetサーバーポリシーが作成されました。** と出るまで待つ
6. **2 Fleetサーバーを一元化されたホストにインストール** に出るコマンドから、次を控える

控える値:

| 画面の項目 | 控える値 | このラボでの意味 |
| --- | --- | --- |
| `--fleet-server-service-token=` の右 | サービス用トークン | Fleet Server が ES に入る鍵。手順10で `.env` に書く |
| `--fleet-server-policy=` の右 | ポリシー ID。例: `fleet-server-policy` | Fleet Server 用の指示書の番号 |
| `--fleet-server-es=` の右 | 画面の ES URL | 表示が `https://localhost:9200` でも、compose には `https://es01:9200` を使う |

Linux Tar / Mac / Windows のどれを開いても、控える3項目は同じ。コマンド自体は実行しない。

今作ったポリシーは Fleet Server 用。中の統合は `fleet_server-1` と `system-1` の2つ。収集用 Agent のポリシーは、まだ作らない。

ポリシー ID は、**エージェントポリシー** の **Fleet Server Policy** を開いても確認できる。URL 末尾が `fleet-server-policy` なら、その文字列が ID。

手順10へ進む条件:

- Fleetサーバーホストが `https://localhost:8220`
- 出力ホストが `https://es01:9200`
- サービス用トークンとポリシー ID を控えてある

# 10. compose に Fleet Server を追加する

```plaintext
何をするか:
  compose に fleet-server サービスを追加し、手順9で控えた値を渡す。

何のためか:
  Fleet Server は、あとで Agent が登録しに来る受付。
  中身は Elastic Agent。役割は受付で、データノードとは別コンテナにする。
  収集用 Agent とは仕事が違うので、コンテナも分ける。

補足:
  イメージの版は ES / Kibana と同じ 8.5.2。
  Elasticsearch へは https://es01:9200 で繋ぐ。
  画面の --fleet-server-es が http://localhost:9200 でも、ここは https://es01:9200 にする。
  受付ポートは 8220。ホスト側にも公開する。手順9の Fleet URL と揃える。
  CA の volume と FLEET_SERVER_ELASTICSEARCH_CA は、es01 の HTTPS 証明書を信頼するため。
  FLEET_SERVER_HOST=0.0.0.0 は、コンテナの外（Mac 側の localhost:8220）から届くようにするため。
  user: root は、公式の Docker 例に合わせる。
```

`docker-compose.yaml` の `services:` に次を追加する。`setup` より前でも後でもよい。

```yaml
  fleet-server:
    image: docker.elastic.co/beats/elastic-agent:${STACK_VERSION}
    container_name: fleet-server
    user: root
    depends_on:
      - kibana
    environment:
      # agentをFleetとして起動する
      - FLEET_SERVER_ENABLE=true
      # 外部からの8220宛(自身)の通信を許可する
      - FLEET_SERVER_HOST=0.0.0.0
      # Fleetの接続先を定義(es01)
      - FLEET_SERVER_ELASTICSEARCH_HOST=https://es01:9200
      # 上記接続先を信頼するための、CAファイルの格納場所を定義
      - FLEET_SERVER_ELASTICSEARCH_CA=/usr/share/elastic-agent/certs/ca/ca.crt
      # FleetがESに入るた目の鍵
      - FLEET_SERVER_SERVICE_TOKEN=${FLEET_SERVER_SERVICE_TOKEN}
      # 使用するポリシーのID
      - FLEET_SERVER_POLICY_ID=（画面のポリシー ID）
    volumes:
      - certs:/usr/share/elastic-agent/certs
    ports:
      - 8220:8220
    mem_limit: ${KIBANA_MEM_LIMIT}
```

`.env` にサービス用トークンを追加する。

```env
FLEET_SERVER_SERVICE_TOKEN=（画面のトークン）
```

ポリシー ID は、手順9で控えた値を `FLEET_SERVER_POLICY_ID` に書く。Quick Start の既定は `fleet-server-policy`。

# 11. Fleet Server を起動して確認する

```plaintext
何をするか:
  Fleet Server を起動し、Kibana の Fleet 画面で正常になることを確認する。

何のためか:
  コンテナが Up でも、受付として動けていなければ Agent を登録できない。
  正常なら、あとで Agent を登録できる状態。

補足:
  先にログへエラーが出ていないかを見る。
  登録トークンは、あとで Agent を登録するときの合言葉。
  Fleet URL は、Agent が繋ぐ受付の住所。
  この手順では、収集用 Agent の登録とデータ取り込みまではやらない。
```

```bash
docker compose up -d
docker compose ps
docker compose logs fleet-server
```

`fleet-server` が Up であること。続けて Kibana の Fleet → **エージェント** で、Fleet Server が正常になること。

手順9の画面が **3 接続の確認** のままなら、接続完了の表示も見る。

控える:

- Fleet URL: `https://localhost:8220`
- 登録トークン: Fleet → **登録トークン**
