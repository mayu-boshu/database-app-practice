# database-app-practice

## 概要
COACHTECH 教材 Tutorial 9-3「データベース操作ハンズオン演習」で作成した成果物です。
商品一覧ページをつくりました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- MySQL
- マイグレーション、シーダー
- 
## 学んだこと
- マイグレーションファイルの作成
- マイグレーションを実行
- ルーティングを設定
- ProductControllerを作成し、クエリビルダでデータを取得
- ルーティングを設定
- Bladeファイルを配置

## 動作確認

# database-app-practiceで確認したい場合
cd ~/laravel-practice/9-3-9_hands-on/database-app-sample
./vendor/bin/sail down

cd ~/laravel-practice/9-3-9_hands-on/database-app-practice
./vendor/bin/sail up -d
# マイグレーションとシーダーを実行
./vendor/bin/sail artisan migrate
./vendor/bin/sail artisan db:seed --class=ProductSeeder

# database-app-sampleで確認したい場合
cd ~/laravel-practice/9-3-9_hands-on/database-app-practice
./vendor/bin/sail down

cd ~/laravel-practice/9-3-9_hands-on/database-app-sample
./vendor/bin/sail up -d


