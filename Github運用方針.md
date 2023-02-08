## 開発フロー（Issueドリブン）

1. Github上でissueを作成する（ラベルは機能開発なら`enhancement`、不具合修正なら`bug`）  
1. 作成したissueの番号でfeatureブランチを作成し作業  
コミット時は末尾に`#{issue番号}`を追加する（ex. `git commit -m "コミットメッセージ #{issue番号}"`）
1. 作業が完了したら作業ブランチに対してプッシュする（ex. `git push origin 作業ブランチ名`）
1. Issueに対してすべての実装が完了したら、リリース用ブランチに対してPRを作成する
1. PRに問題がなければ`close #{issue番号}`とコメントしマージ、問題があれば修正しコミットを追加する


## ブランチの命名規則
| ブランチ名           | 役割                           | 派生元 | マージ先 | 
| -------------------- | ------------------------------ | ------ | -------- | 
| main                 | 公開用ブランチ                 | -      | -        | 
| release/yyyymmdd     | リリース用ブランチ             | main   | main     | 
| feature/issue_#{issue番号} | 新規開発用ブランチ             | main   | release  | 
| hotfix/issue_#{issue番号}  | 公開中機能のバグ修正用ブランチ | main   | release  | 

## 参考サイト
[Issue駆動開発とは](https://gist.github.com/Enchan1207/0ea2c7a7d6a3c16aea5683435d1972f8)

[GitHub Issueを用いた開発手順](https://zenn.dev/ogakuzuko/articles/2250f7c7331106)

[【Git】ブランチの命名規則を調べてたらIssueドリブン開発という存在を知った](https://qiita.com/c6tower/items/fe2aa4ecb78bef69928f)

[GitHubがデフォルトで用意しているIssueラベルの意味](https://qiita.com/maeda_t/items/4344bdeabcc6a18a34cc)