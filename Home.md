(+_+;)

## 開発フロー

heroku の設定をしてある前提

1. 開発用 branch の作成
2. 実装
3. takohachi-stg に `git push heroku YOUR_BRANCH:master` でアップロードしてテスト
4. stg で問題なければ PR を作成して、コードレビュー後に master にマージ
5. heroku pipline で `Promote to production` を押す
6. 本番のたこ八の動作確認をして完了