# event_app
 
## 環境構築手順

- GitHubからクローン  
git clone git&#8203;@github.com:DiveintoCode-corp/event_app.git
- gemをインストール  
bundle install
- データベース作成  
rake db:create
- テーブル作成  
rake db:migrate 

## ローカルでの動作確認

- railsサーバ起動  
bin/rails s -b 0.0.0.0
- ブラウザで下記にアクセス  
http&#58;//localhost:3000/