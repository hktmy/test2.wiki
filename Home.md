(sawaタスク？)
- viを入れよ
- 最悪nano http://dotnsf.blog.jp/archives/1066662653.html

-----

## 1部 GitHub公開までの一連の流れ

前提:バージョン管理システムでgitを主に使う。GitHubかGitLabになるかはテーマによる。昔はsvnだった。

## 一番最初

#### 作業ディレクトリをgitの初期化せよ
```
$ git init
```

<br>

## コミットまでの操作

- gitは段階がある
![スクリーンショット_2020-08-16_13.31.56](uploads/11523856a416ee459344e9604f5ed288/スクリーンショット_2020-08-16_13.31.56.png)
- なにか変更したらgit statusで確認する癖をつけるとよい
- というわけで何かファイルを用意

#### 状態確認せよ ※1

```
$ git status
```

#### addせよ

```
$ git add a.txt
```
- 状態確認せよ ※1

#### commitせよ
```
$ git commit -m 'aを追加するよ！'
```
- 状態確認せよ ※1
- commitするとcleanの状態になるのを確認せよ

#### commitログをみよ
```
$git log
```

<br>

## コードの差分を見る

#### commitログを、コード差分も含め表示せよ
```
$git log -p
```

#### stage前の、コード差分を表示せよ
```
$git diff  
```

#### stageの、コード差分を表示せよ
```
$git diff --cached
```

<br>

## GitHubと連携する (リモートにpushできるようにする)

#### githubにログインして「new repository」ボタンを押して項目を埋めながらリポジトリを作成せよ
- https://github.com/
- リポジトリ名は二人で変えるように

#### 作成したリポジトリと関連付けをせよ (push先にする)
```
$git remote add origin パス(HTTPS or SSH)
```
- リポジトリ作成するといろいろ書いてくれている

#### リポジトリ先にpush (進んだ分のcommitログがリモートにアップロードされるようなイメージ)
```
$git push -u origin master
```
- git push が成功すれば、その後は「-u」オプションは省略してOKらしい

#### リポジトリ先にファイルがうpされているのを確認せよ
- いろいろみてみよう。commitツリーがgithubからも確認できるのをみてみよう。

<br>

## 開発した分のコードをGitHubにpushする

#### 何かファイルを変更し、そのcommitをpushせよ
- pushはcleanの状態でないとできないのを確認せよ
- こうやってコードが追加されていくのを掴む

#### git cloneして、相方の最新版のリポジトリを取得せよ
```
$git clone 対象のリポジトリのパス(HTTPS or SSH) ローカルで動かすフォルダ名<任意>
```

#### リモートの方が何か更新された場合、以下のコマンドで最新版の状態に持ってこれるのを確認せよ
```
$git pull origin master
```

<br>

----休憩----

<br>

## 2部 ブランチ

branchの使い方を知るコマンドを確認せよ
```
$ git help branch
```

#### 現在のbranchを確認せよ ※2
```
$ git branch
```

#### masterのbranchがベースに進んでいくのを把握せよ
- pushコマンドなどをあたらめて確認してみよう

#### branchを新しく作るべし
```
$ git branch ブランチ名
```
- 現在のbranchを確認せよ ※2

#### branchを切り替えるべし
```
$ git checkout ブランチ名 
```
- branchはcleanな状態でないと切り替えれないので注意
- `$git stash`で一時保存という手もある。https://qiita.com/chihiro/items/f373873d5c2dfbd03250

#### branchの名前を変更せよ (例：hoge → develop)
masterにcheckoutしている場合
```
$ git branch -m hoge develop
```
hogeにcheckoutしている場合は以下でも可
```
$ git branch -m develop
```

#### ブランチを削除せよ
```
$ git branch -d ブランチ名
```
- 削除するbranchからはcheckoutしておく必要があるのも確認せよ

ブランチが枝分かれしている場合 (≒何かコミットで進んでいる場合)
```
$ git branch -D ブランチ名
```
- そうゆうときは`-D`せよといういう文章がでてくる

#### branchを新しく作ってそのままcheckoutする合わせ技を確認せよ
```
$ git checkout -b ブランチ名
```
- 現在のbranchを確認せよ ※2

<br>

## ブランチ機能を使ってマージする

#### masterの続きに、新しいブランチで追加された変更がくるように、mergeせよ
```
$ git merge ブランチ名
```
- masterにcheckoutしてからやる

#### 2つのブランチの編集箇所が被ったコミットが進んでいるとコンフリクトするのを体験せよ

#### コンフリクトが起きてしまったらまずは落ち着いてabortしてmergeする前に戻してみよう
```
$ git merge --abort
```
- コマンドは表示される

#### 再度コンフリクトを起こすべし

#### git status で状態を確認し、提示されているファイルを見るべし (以下例)
```
aaa
bbb
ccc
<<<<<<< HEAD
ddd
=======
eee
>>>>>>> hoge
```

#### 以下のコマンドでcommitツリーを確認し、HEADの位置を確認せよ
```
$ log --graph --all --color --pretty='%x09%h %s %C(red)%d%C(reset)'
```
- HEADは自分が作業している現在地

#### branchのcheckoutをして、HEADの位置が切り替わっているのを確認せよ
- ひとまずabortして確認

#### 再度コンフリクトを確認せよ
```
aaa
bbb
ccc
<<<<<<< HEAD
ddd 　　　　　　　← masterではこうなっている
=======
eee　　　　　　　 ← ブランチではこうなっている
>>>>>>> hoge
```

#### コンフリクトを修正せよ
```
aaa
bbb
ccc
eee
```
- `<<<<<<< HEAD` や `=======` や `>>>>>>> hoge` は消す

#### merge作業を進めよ
- git statusで状態確認
- 直したら git add <ファイル名> せよと書いてあるので、直した対象のファイルをaddする
- git statusで状態確認
- 直したら git commit せよと書いてあるのでする (コミットメッセージはなくても良い)
```
git commit
```
- メッセージ編集画面がでる。mergeのときのテンプレメッセージがでるのでそのままでも良い

#### git logや、commitツリー、git branchを確認せよ

#### そもそもmasterが進んでしまった場合、既存branchをmasterから派生させるよう調整したい場合を考えよ

#### masterから分岐したことにしたいブランチにチェックアウトした上でgit rebaseせよ
```
$ git rebase master
```

#### コンフリクトが起きるのを確認せよ

#### 前回同様abortでrebase作業を取り消せるので、混乱したらabortしていったんやめるのもOK
```
$ git rebase --abort
```

#### git brはこうなるのを確認せよ
```
$ git branch
* (no branch, rebasing ブランチ名)
  ブランチ名
  master
```

#### addして直したらcommitではなくcontinueで完了せよ
```
$git rebase --continue
```

#### 一本線のコミットツリーになったのを確認せよ

#### Fast-Forward (FF) なマージ、Fast-Forward (FF) でないマージを確認せよ
- 一本線のコミットツリーになるようマージするのをFast-Forward (FF) なマージ
- ブランチから分岐してマージする方法をFast-Forward (FF) でないマージという
![スクリーンショット_2020-08-16_18.31.16](uploads/39f3f6c28653816ac4ea48ffc9694ac6/スクリーンショット_2020-08-16_18.31.16.png)

#### ブランチでmasterの変更をした場合で考える。デフォルトだとFFのマージとなり、`--no-ff`をつけるとFFでないマージになるのを確認せよ

![スクリーンショット_2020-08-16_18.33.53](uploads/c307b4e1653624f402cae3aadc565c2c/スクリーンショット_2020-08-16_18.33.53.png)

#### どっちがいいの？
- FFだとブランチがあったことがわかりにくい。ブランチによって修正を管理する体制が多い
- GitHubはFFでないマージにしている。GitHubのプルリクエスト(マージ)に従うならばFFでないマージを我々はしている…と思ってください
  - だいたいはFFでないマージをしているケースが多い、と思ってください

#### gitで複数人で開発するイメージ

![スクリーンショット_2020-08-17_9.17.08](uploads/21f3017241ac0983b516996b052f50cf/スクリーンショット_2020-08-17_9.17.08.png)

<br>

----休憩----

<br>


## GitHubでプルリクを投げる

#### ブランチを切ってpushしてみよ。GitHubにあるか確認せよ
```
$ git push origin ブランチ名
```

#### 相方のリポジトリのbranchを確認せよ

git fetchでリモートのbranch情報が取得できる
```
$ git fetch origin 
```
ローカルにremoteのbranchを取得
```
$ git branch ブランチ名(自由) origin/ブランチ名
```

#### git pullではなく `git fetch → git merge origin/branch名` の方が理解するには良いというススメ
```
$ git fetch
$ git merge origin/master
```
- = `git pull`
  - http://dqn.sakusakutto.jp/2012/11/git_pull.html より

#### GitHubにpushしたプランチを削除せよ
- UIで削除の場合、リモートの削除状態を反映させるには↓
```
$ git fetch --prune (git fetch --pでも可)
```
- ローカル→remoteのコマンドだとこの辺から https://qiita.com/yuu_ta/items/519ea47ac2c1ded032d9

#### 自分のリポジトリで変更ブランチを作って、pushし、プルリクをなげよ
- UIから解説
- approve機能を説明
- 差分が見えるのとコメントが打てるのを確認せよ

#### 相手のリポジトリをcloneし、あたらしいファイルを追加し、push、プルリクをなげよ
- ファイル追加は全部++になる

#### pushしなくていいファイルは.gitignoreでアップロードしないようにせよ
```
$ vi .gitignore
```
- logファイルやバイナリファイル、コンパイルしたら自動で生成されるファイル群ディレクトリ)などはignoreすることがある

#### 新しいプルリクを作り、masterを編集することでコンフリクトを起こし、プルリクでコンフリクトを修正せよ

#### masterはブランチからのマージ(プルリク)でしかコミットできないように保護せよ



----休憩----

<br>

## 3部 ローカルでのいろいろな作業方法

前提：過去改ざんはpushするまでのローカルだったらいくらでもしてよい

## 分割してコミット
#### 複数行編集し、行で分割してコミットせよ
```
$ git add -p
```
- eを押す
- +のところだけ残すようにする
- stageとstage前に分離されるので、コミットしていって分けてく。既存のと違うものがでると怒られる(いろいろ難しさはある)

## 状態を戻す

#### commitしたものをstageに戻すのじゃ
```
$ git reset --soft HEAD^
```
- `^` の数で何個まで戻るか指定できる。(HEAD~1 で数字指定も可能)↑は一個前に戻る例 (だいだい1つ前に戻るまでのパターンが多い気がする)

#### stageからstage前に戻すのじゃ
```
$ git reset HEAD ファイル名
```
- git status すると書いてある

#### stage前からuntrackに戻すのじゃ (=修正を完全になくす)
```
$ git checkout -- ファイル名 
```
- git status すると書いてある

#### (reset における `--soft` vs `--hard`)
コミットは戻るがstage(変更)は残る
```
$ git reset --soft HEAD^ 
```

コミットは戻り、stage(変更)も消える
```
$ git reset --hard HEAD^
```

<br>

## 過去改ざんはremoteだと簡単にできない (強制的にやる方法はある)

#### commit logをみて、最後に編集したコミットログがなくなっているのを確認せよ

#### リモートの過去と違いがあるとpushできないのを確認せよ

#### ローカルの内容でリモートを強制的に上書きする方法を確認せよ
```
$git push -f origin master
```
- **この `-f` はこの1年はなるべく使わないようにしてほしい**。どうしてもしたいときは一度相談して欲しい

#### ここで訳わかんなくなったら一度フォルダを消して、git cloneしなおせばいいという発想を体験せよ

#### どうしてもリモートのコミットを取り消したいときはrevertで取り消すようにせよ
```
$ git revert <commitのハッシュ>
```
commitのハッシュはcommitログで確認せよ。commitログには全てユニークなハッシュが与えられていることを確認せよ
```
$ git log
```

コミットを取り消すというコミットが新しく進むイメージ。 `たいていの場合は過去を修正しなくても将来に向かって直せばいいのです by先輩`

<br>

## ローカルでの過去改ざん方法いろいろ

#### 1個前のコミットメッセージを変える
```
$ git commit ammend
```

#### git reset --softをつかって、3つのコミットを１つのcommitにせよ
下をやるとcommit3つ分がstageにあるのがわかる。そのままcommitし直すテク
```
$ git reset --soft HEAD^^^
$ git commit m '新しいメッセージ'
```

#### git rebase -i による改ざんを把握せよ (個人的に一番おすすめ)
```
$ git rebase -i HEAD^
```

- `^` の数で何個まで戻るか指定できる。(HEAD~1 で数字指定も可能)↑は一個前に戻る例

```
pick 4342070 gggとhhh追加

# Rebase 0454f9e..4342070 onto 0454f9e (1 command)
#
# Commands:
# p, pick = use commit
# r, reword = use commit, but edit the commit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like "squash", but discard this commit's log message
# x, exec = run command (the rest of the line) using shell
# d, drop = remove commit
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out
```

- ピックアップしたコミットの現時点でpickになっているところを「Commands:」に従って記述し、上書きする (以下は今回実践する機能)
  - p, pick：コミットの利用を指示する (ハッシュ値＋commitメッセージのところをpickにしつつ並べ替えると、その順番にコミットを並べ替えれる)
    - GitHubが時刻通りに並び替えられるのでこれはちょい微妙かも？(仕様を確認して良い)
  - r, reword：コミットメッセージを変更する
  - e, edit：コードの修正をする
  - s, squash：前のコミットと合体させる
  - d, drop:コミットを削除する

#### rで一個前のコミットメッセージを変更せよ

#### eで1個前と2個前のコードを変えよ。コンフリクトを起こして直す練習をしても良い (`git add -p` との合わせ技も良い)

#### dで一個前のコミットを削除せよ

<br>

## gitコマンドのエイリアス

#### エイリアスを設定してみよ (例)
```
[core]
	editor = vim
	pager = less
	autocrlf = input
[diff]
	algorithm = histogram
[color]
	ui = auto
	diff = auto
	grep = auto
	status = auto
	branch = auto
	interactive = auto
[alias]
	f = fetch -p
	pull = fetch -p
	st = status
	br = branch
	ci = commit
	ck = checkout
	re = remote -v
	diffc = diff --cached
	logp = log -p
	logs = log --stat
	logg = log --graph --date=format:'%y-%m-%d(%a) %T' --pretty=format:'%h %C(green)%cd %C(blue)%ad %C(green)%cn %C(blue)%an %C(green)%ce %C(blue)%ae %C(reset)%s'
	loga = log --graph --all --color --pretty='%x09%h %s %C(red)%d%C(reset)'
#[user]
#	email = 
#	name = 
```

<br>

## Git Flow
前提：開発(自動テスト)→レビュー→マージ→最終テスト→デプロイ という感じで進む。
前提：↑をこなすにあたり、gitの運用でも完璧なのを打ち出すのは難しい。そこで、有名なgitにおけるリポジトリのモデルを紹介する(Git flowとGitHub flow)
#### Git flowとGitHub flowの違いを確認せよ
- https://www.atmarkit.co.jp/ait/articles/1708/01/news015.html

#### Git flow補足
- 基本的にはmasterとdevelop
  - masterとdevelopはブランチのプルリクのみを許す形態(単独のコミットはブロック)
- 機能追加はdevelopでやる。masterはデプロイしているコード
- リリース作業がある場合があるので、いったんreleaseブランチを切り、必要な作業を行う
  - リリース作業とdevelop開発を同時にやると最新版がとれなくなるので、リリースブランチを一回挟むことで対応(自己解釈)
- masterとdevvelopに最新情報をマージさせ、リリースが一区切りする(マージ後はリリースブランチ削除)
- たまにdevelopでとかでなく、緊急で対応しないといけないものがある。そのときはmasterから派生させるhotfixを使う
- 大体この運用でしているので覚える！！

#### GitHub flow補足
- masterとfeatureブランチのみで、すぐデプロイされるイメージ

#### Git flowはプラグインがあるので使ってみよ
https://qiita.com/tanishi/items/09e72c65c0a0c9e1cc10

#### Git flowを初期化せよ
```
$ git flow init -d
```
- 途中からでもできるが、不要はbranchは消しておこう

#### 作成されたブランチをひとまずpush
```
$ git push --all
```

#### feature branchを作成せよ (git brで作成しなくてもよくなる)
```
$ git flow feature start <ブランチ名>
```
- featureブランチ以外もこれで作成する
- 自分がどのブランチにいても決まっている派生元からブランチが生まれる

#### feature branchをGitHubにpushせよ (=`git push origin ブランチ名` のところ)
```
$ git flow feature publish <ブランチ名>
```

github flowコマンドは２つだけを使う感じで良さそう
![スクリーンショット_2020-08-17_0.20.19](uploads/faf46a4e46630ebcb99b5741feabf2df/スクリーンショット_2020-08-17_0.20.19.png)

## その他
- gitをUIで動かせる [Sourcetree](https://www.sourcetreeapp.com/) を使っても良い
- コミットメッセージは現在系(命令形)がいいらしい https://minus9d.hatenablog.com/entry/2014/02/11/125222
- 余力があれば cherry-pick