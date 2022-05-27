(+_+;)

## 開発フロー

heroku の設定をしてある前提

1. 開発用 branch の作成
1. 実装
1. takohachi-stg に `git push heroku YOUR_BRANCH:master` でアップロードしてテスト
1. stg で問題なければ PR を作成して、コードレビュー後に master にマージ
1. master を heroku に push する `git push heroku master`
1. heroku pipline で `Promote to production` を押す (`$ heroku pipelines:promote`)
1. 本番のたこ八の動作確認をして完了