# 命名規則
基本は[公式ドキュメント](https://jp.vuejs.org/v2/style-guide/index.html)を参考に
- メソッドは`lowerCamel`
- HTMLの要素、属性は`kebab-case`
- Componentごとのファイル名は`kebab-case.js`
- メインのJSファイルは`main.js`

# branch規則
## `develop`
baseブランチ

作業を進める際は`develop`から派生させる

## `master`
release用のブランチ

`master`にmergeされた時点でCircleCIでDeployされる

## `develop_(#IssueNo)_(hoge)`
`develop`から派生させた作業用ブランチ

関連Issueの番号を付ける

PRが作成された時点で[DevelpTeamKanban](https://github.com/jphacks/D_2001/projects/1)のInProgressにPRが追加されるので

空PRを作成してタスクをPRに記入していきましょう

※PRが大きくなりそうな場合はPRを分けて、最初のPRでIssueCloseはしな出ください

## `fix_(hoge)`
fix用のブランチ

既に実装されている機能で何らかの修正を加える必要がある場合は`fix_(hoge)`で修正する

# PR規則
UnderConstruction👷‍♂️