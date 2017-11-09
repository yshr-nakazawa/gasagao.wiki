# event_app

### 環境構築手順
1. GitHubからクローン  
$ git clone git&#8203;@github.com:DiveintoCode-corp/event_app.git
2. gemをインストール  
$ bundle install
3. データベース作成  
$ rake db:create
4. テーブル作成  
$ rake db:migrate  

### elasticsearchのubuntu16.04へのインストール
https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html  
1. JDK8インストール  
$ apt-get install openjdk-8-jdk  
2. elasticsearchインストール  
$ wget -qO - https&#58;//artifacts.elastic.co/GPG-KEY-elasticsearch | apt-key add -  
$ apt-get install apt-transport-https  
$ echo "deb https&#58;//artifacts.elastic.co/packages/5.x/apt stable main" | tee -a /etc/apt/sources.list.d/elastic-5.x.list  
$ apt-get update  
$ apt-get install elasticsearch  
以下バージョンはREADME作成時の最新なので適宜変更してください  
$ wget https&#58;//artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.4.deb  
$ sudo dpkg -i elasticsearch-5.6.4.deb  
3. elasticsearchの起動  
$ service elasticsearch start  
（service elasticsearch statusで起動しているか確認）  
4. APIに応答するか確認  
$ curl http&#58;//localhost:9200/  
5. 設定ファイルの編集（3,4がうまくいかない場合）  
起動確認して起動していない場合やAPIの応答がない場合は設定ファイルを修正する  
/etc/elasticsearch/elasticsearch.yml  
アクセス元をローカル以外も許可する場合、  
#network.host: 192.168.0.1 -> network.host: 0.0.0.0  
と設定しますが、環境によってこれが原因で起動しない場合があります。  
その場合  
network.bind_host:  
network.publish_host:  
を適宜設定したほうが良いようです。  
/etc/elasticsearch/jvm.options  
デフォルトで2Gbyteのメモリを確保しようとするのでメモリが足りない場合は修正する  
-Xms2g -> -Xms1g  
-Xmx2g -> -Xmx1g  

### プラグインのインストール
$ elasticsearch-plugin install analysis-icu  
$ elasticsearch-plugin install analysis-kuromoji  

### eventモデルのelasticsearchインデックス作成
$ rake elasticsearch:create_index_event

### eventの既存データからelasticsearchインデックスへのインポート
$ rake elasticsearch:import_event  
イベントの登録、更新で自動的にインデックスを更新するようになっています。  
elasticsearchを起動していない状態でアプリケーションを実行する場合は  
event.rbのinclude EventSearchableをコメントアウトしてください。  

### ローカルでの動作確認
1. railsサーバ起動  
$ bin/rails s -b 0.0.0.0
2. ブラウザで下記にアクセス  
http&#58;//localhost:3000/

### プルリクエストのWIP
1. 作業が完了していない場合、修正中の場合、タイトルに [WIP] と付ける
2. 作業が完了したらタイトルの [WIP] を外す
3. 修正完了のコメントを書く、slackでレビュワーに伝える
