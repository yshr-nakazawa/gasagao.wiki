### elasticsearchのubuntu16.04へのインストール
1．JDK8インストール  
apt-get install openjdk-8-jdk  
2．elasticsearchインストール  
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | apt-key add -  
apt-get install apt-transport-https  
echo "deb https://artifacts.elastic.co/packages/5.x/apt stable main" | tee -a /etc/apt/sources.list.d/elastic-5.x.list  
apt-get update  
apt-get install -y elasticsearch  
3.elasticsearchの起動  
service elasticsearch start  
（service elasticsearch statusで起動しているか確認）  
4.APIに応答するか確認  
curl http://localhost:9200/  
5.設定ファイルの編集  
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