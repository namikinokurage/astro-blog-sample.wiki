## 開発フロー（Issueドリブン）

## ブランチの命名規則
| ブランチ名           | 役割                           | 派生元 | マージ先 | 
| -------------------- | ------------------------------ | ------ | -------- | 
| main                 | 公開用ブランチ                 | -      | -        | 
| release/yyyymmdd     | リリース用ブランチ             | main   | main     | 
| feature/#{issue番号} | 新規開発用ブランチ             | main   | release  | 
| hotfix/#{issue番号}  | 公開中機能のバグ修正用ブランチ | main   | release  | 

## 参考サイト
[GitHub Issueを用いた開発手順](https://zenn.dev/ogakuzuko/articles/2250f7c7331106)