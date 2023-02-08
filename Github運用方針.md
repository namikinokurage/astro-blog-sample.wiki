## 開発フロー（Issueドリブン）

1. Github上で実装したい機能や不具合についてのIssueを作成する（ラベルは機能開発なら`enhancement`、不具合修正なら`bug`）  
1. 作成したIssueの番号でfeatureブランチを作成し機能開発 or 不具合修正  
コミットする際はコミットメッセージの末尾に`#{issue番号}`を追加する（ex. `git commit -m "コミットメッセージ #{issue番号}"`）
1. 作業が完了したら作業ブランチに対してプッシュする（ex. `git push origin 作業ブランチ名`）
1. Issueに対してすべての実装が完了したら、リリース用ブランチに対してPRを作成する（リリースブランチが存在しなければ新規作成）
1. PRの内容をチェックし問題がなければコメント欄に`close #{issue番号}`と記載しマージ、問題があれば修正しPRに対してコミットを追加する


## ブランチの命名規則
| ブランチ名           | 役割                           | 派生元 | マージ先 | 
| -------------------- | ------------------------------ | ------ | -------- | 
| main                 | 公開用ブランチ                 | -      | -        | 
| release/yyyymmdd     | リリース用ブランチ             | main   | main     | 
| feature/issue_#{issue番号} | 新規開発用ブランチ             | main   | release  | 
| hotfix/issue_#{issue番号}  | 公開中機能のバグ修正用ブランチ | main   | release  | 

## 参考サイト
[GitHub Issueを用いた開発手順](https://zenn.dev/ogakuzuko/articles/2250f7c7331106)