Welcome to the 42HoursTuningTheBackend wiki!

# 作業のやり方

## イシューベースの開発

- イシューごとにブランチを切って、mainブランチに対してプルリクを投げる
- コードレビューしてマージ

## リンク

ローカル環境での開発
https://github.com/kohkubo/42HoursTuningTheBackend/blob/main/local/readme.md


## コマンド一覧

```
# docker立ち上げ
cd local && docker-compose -f docker-compose-local.yaml up

# local dirでテスト
bash localApiTestOnly.sh
```