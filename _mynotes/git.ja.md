---
layout: default
title: "Using Git"
permalink: /mynotes/git.html
lang: ja
human_reviewed: false
---

{% include directory.html data=site.data.mynotes columns=5 section_breaks=2 %}



# Git の使い方
<hr style="height:4px;border:0;background:#4a90e2;">

## 目次

- **セットアップ** · [シャロークローン][clone] · [Git LFS](#git-lfs-large-file-storage)
- **ブランチ** · [ブランチの管理](#branches) · [ブランチ間でファイルをコピーする][files]
  · [コンフリクトの解消](#conflicts)
- **プルリクエスト** · [変更を複数の PR に分割する][split] · [PR またはマージリクエストを更新する][update]
- **履歴** · [履歴の表示と置き換え](#history) · [コミットを取り消す](#revert-or-undo-the-last-commit)
- **リリース** · [変更不可のリリースを公開する][publish] · [既存のタグを置き換える][replace]
- **GitHub Actions** · [個人用アクセストークン](#tokens-personal-access-tokens) · [シークレット](#secrets)
  · [別のリポジトリのワークフローをトリガーする](#triggering-a-workflow-in-another-repository)

[clone]: #clone-one-branch-or-tag-wo-history-with-submodules-wo-their-history-shallow
[files]: #take-specific-files-from-another-branch-not-a-full-merge
[split]: #how-to-split-several-changes-and-make-different-prs
[update]: #modify-an-existing-pull-request-or-merge-request
[publish]: #publish-an-immutable-release-and-move-its-major-version-tag
[replace]: #update-a-tag--release-rewrite-an-existing-tag

<br/>

## 単一のブランチまたはタグとそのサブモジュールを履歴なしでクローンする（シャロークローン）

```shell
git clone -b v1.2.3 --recurse-submodules --shallow-submodules --depth 1 [repo]
```

<br/>

## Git LFS (Large File Storage)

Git LFS をインストールし、ユーザーアカウントごとに一度だけ初期化します。

```shell
# macOS
brew install git-lfs

# Ubuntu/Debian
sudo apt install git-lfs

git lfs install
```

リポジトリで Git LFS を有効にし、Git LFS で保存するファイルの種類を選択します。

```shell
cd path/to/repository
git lfs track "*.zip"       # use a pattern or a specific file path
git add .gitattributes      # commit the tracking rules
git add path/to/archive.zip
git commit -m "Track ZIP files with Git LFS"
git push
```

`git lfs ls-files` を実行すると、追跡中のファイルが一覧表示されます。追跡パターンの設定は、新しく追加されるファイルにのみ
適用されます。すでに通常の Git でコミットしたファイルを LFS に移行するには、`git lfs migrate` が必要です。
このコマンドはリポジトリの履歴を書き換えます。

[目次に戻る](#contents)

<br/>

## ブランチ

新しいブランチを作成し、そのブランチに切り替えます。

```shell
git checkout -b branchname
```

既存のブランチに切り替えます。

```shell
git checkout branchname
```

branch1 の変更を branch2 に取り込みます（どちらか一方が main でも構いません）。履歴を整理するには `rebase` を使います。
両方のブランチの履歴を残すには `merge` を使います。
```shell
git checkout branch2
git merge/rebase branch1
```

ブランチをリモートにプッシュします。

```shell
git push -u origin branchname
```

リモートブランチを削除します。

```shell
git push origin --delete branchname
```

すべてのリモートブランチを一覧表示します。

- `git branch -r`：すべてのリモートブランチを一覧表示します
- `git branch -a`：すべてのブランチ（ローカルとリモート）を一覧表示します
- `git branch -vv`：各ブランチの最新コミットとともに、すべてのブランチを一覧表示します
- `git branch --merged`：現在のブランチにマージ済みのブランチを一覧表示します
- `git branch --no-merged`：現在のブランチにまだマージされていないブランチを一覧表示します

<br/>

## ブランチ全体をマージせずに、別のブランチから特定のファイルを取り込む

別のブランチ（またはコミットやタグ）から 1 つまたは数個のファイルだけが必要な場合は、ブランチ全体をマージせずに、
対象のパスだけを現在の作業ツリーに取り込みます。

> ⚠️ これらのコマンドは、指定したパスにあるローカルファイルを**上書き**します。対象ファイルの未コミットの変更は
> 失われます。判断に迷う場合は、まず `git status` を実行してください。

#### まず差分を確認する

```shell
git diff main..otherbranch -- path/to/file        # what would change in that file
git show otherbranch:path/to/file                 # print the file as it is on otherbranch
```

#### ファイルをコピーする（ローカルのファイルを置き換える）

```shell
# Modern (recommended). --source can be a branch, tag, or commit SHA.
git restore --source=otherbranch --staged --worktree -- path/to/file [more/files...]

# Classic equivalent (also stages the result):
git checkout otherbranch -- path/to/file [more/files...]
```

`git checkout <branch> -- <path>` は作業ツリーとインデックスの両方を更新します（変更はステージング済みになります）。
`git restore --source=<ref> -- <path>` はデフォルトでは作業ツリーのみを更新します。ステージングも行うには、
上記のように `--staged` を追加します。その後、通常どおりコミットします。

```shell
git add path/to/file        # only needed if the file is not already staged
git commit -m "Bring path/to/file from otherbranch"
```

#### ファイル内の一部の変更だけを取り込む（対話形式でハンクごとに選択）

単一のファイルの「マージ」に最も近い方法です。取り込むハンクを選択できます。

```shell
git restore -p --source=otherbranch -- path/to/file   # or: git checkout -p otherbranch -- path/to/file
```

#### 単一ファイルの厳密な 3-way マージ

`checkout`／`restore` はファイルを*置き換える*だけで、手元のファイルの内容とはマージしません。
同じファイルの 2 つのバージョンを実際に行単位でマージするには、`git merge-file` を使います。

```shell
git show otherbranch:path/to/file > /tmp/theirs       # their version
git show $(git merge-base HEAD otherbranch):path/to/file > /tmp/base   # common ancestor
git merge-file path/to/file /tmp/base /tmp/theirs     # merges into path/to/file, marks conflicts
```

<br/>

## コンフリクト

### 1. コンフリクトを解消する

- コンフリクトが発生しているファイルを確認します。

```shell
git status
```

* **テキストのコンフリクト（`UU` など）**：ファイルを開き、`<<<<<<< ======= >>>>>>>` で示された競合箇所を修正してから、次を実行します。

```shell
git add path
```

* **一方のバージョンを採用する**（ours または theirs を選択）

```shell
git checkout --ours  path   # keep our version (rebase source)
git checkout --theirs path  # keep their version (rebase target)
git add path
```

* **ファイルを削除する場合（例：`DU`／削除と変更のコンフリクト）**

```shell
git rm -- path
# if the file is already gone locally:
git rm --cached -- path
git add -u
```

### 2. リベースまたはマージを完了する

```shell
git rebase --continue   # repeat until it finishes
git push origin branch2
```

または
```shell
git commit -m "merge branch1 into branch2"
git push origin branch2
```

<br/>


### 未マージの状態を示すステータスコード

* `DD` 双方で削除
* `AU` 自分側で追加
* `UD` 相手側で削除
* `UA` 相手側で追加
* `DU` 自分側で削除 *（多くの場合、残すか削除するかを判断します。削除するには `git rm` を使います）*
* `AA` 双方で追加
* `UU` 双方で変更

[目次に戻る](#contents)

<br/>

## 複数の変更を分割して個別の PR を作成する方法

各プルリクエスト（PR）は、同じベースブランチ（通常は `origin/main`）を起点に作成します。1 つのコミットに目的の変更だけが
含まれている場合は、そのコミットを選びます。変更が複数のコミットにまたがる場合や、コミットに無関係なファイルが
含まれている場合は、ファイル単位で選びます。

リポジトリのルートから始めます。別の作業ツリーを使うと、元の作業ツリーでは `dev` をチェックアウトしたままにできます。
以下の例ではローカルの `dev` ブランチにコミット済みの変更を使うため、事前にプッシュする必要はありません。

```shell
git fetch origin
git log --oneline origin/main..dev --
git diff --name-status origin/main...dev --
original_repo=$(pwd)
git worktree add --detach ../pr-work origin/main
cd ../pr-work
```

### 1. 特定のコミットを選ぶ

`abc1234` をログに表示されたコミット ID に置き換えてください。チェリーピックすると、そのコミットによる変更が
新しいブランチに適用されます。関連するコミットが複数ある場合は、ID を古い順に並べます。

```shell
git switch --no-track -c pr-fix origin/main
git cherry-pick abc1234
git diff origin/main
git push -u origin pr-fix
```

### 2. 特定のファイルを選ぶ

例のパスを、取り込みたいファイルのパスに置き換えてください。Git は削除も含めて、指定したファイルを `dev` と同じ状態に
復元します。ステージング済みの差分を確認し、無関係な変更が含まれていないか、ファイルの復元によって `main` 上の
新しい変更が取り消されていないかを確認してください。

```shell
git switch --no-track -c pr-files origin/main
git restore --source=dev --staged --worktree -- path/to/file1 path/to/file2
git diff --cached
git commit -m "Describe the selected changes"
git push -u origin pr-files
```

ファイルに無関係な変更が含まれている場合は、上記の `git restore` の行を対話形式のコマンドに置き換えます。
ハンクを取り込むには `y`、スキップするには `n` と入力します。その後、`git diff --cached` から手順を続けます。

```shell
git restore -p --source=dev --staged --worktree -- path/to/file
```

プッシュするたびに、GitHub で `main` をベースブランチ、プッシュしたブランチを比較ブランチとして PR を作成します。
PR ごとに新しいブランチ名を使い、いずれかの手順を繰り返します。ある PR が別の PR に依存する場合は、依存先の PR が
マージされるのを待ち、`git fetch origin` を実行してから、依存する側のブランチを作成します。

完了したら、元の作業ツリーに戻り、追加した作業ツリーを削除します。

```shell
cd "$original_repo"
git worktree remove ../pr-work
```

<br/>

## 既存のプルリクエストまたはマージリクエストを更新する

**フォーク**からの GitHub のプルリクエスト（PR）または GitLab のマージリクエスト（MR）は、**そのフォーク内のソースブランチ**を
追跡し、**元のリポジトリのターゲットブランチ**（多くの場合 `main`）へのマージを提案します。フォークは独立した
リポジトリであり、フォークにもブランチがあります。ブラウザから直接、またはローカルクローンからのプッシュによって、
同じフォークの同じブランチにコミットを追加すると、オープン中のリクエストが自動的に更新されます。
新しいリクエストを作成する必要はありません。

### ブラウザでコードを更新する

フォークをクローンする必要はありません。ただし、ソースブランチを更新する権限は必要です。作成者は自分のフォークを
編集できます。作成者が GitHub で **Allow edits from maintainers** を、または GitLab で
**Allow contributions from members** を有効にすると、メンテナーも変更を加えられます。

1. 既存の PR または MR を開き、**マージ元のフォークとソースブランチ**を特定します。
2. ブラウザでそのフォークを開き、ソースブランチ（例：`my-feature`）を選択します。
3. ファイルを開き、Web エディターを使います。複数のファイルにまたがる変更には、GitHub の Web エディターまたは
   GitLab の Web IDE を使います。
4. 変更を確認し、**既存のソースブランチ**に直接コミットします。選択肢が表示された場合は、新しいブランチやリクエストを
   作成せず、既存のソースブランチを選択します。

既存の PR または MR に、それらのコミットが自動的に反映されます。リクエストのページで、更新された差分と
チェックの結果を確認してください。

ソースブランチを更新する権限があれば、レビューコメントで提案された変更を PR または MR 上で直接適用することも
できます。提案を適用すると、そのブランチにコミットが作成されます。更新権限のないレビュアーも変更を提案でき、
作成者または権限を持つメンテナーがその提案を適用できます。

### ローカルクローンからコードを更新する

#### 1) フォークとそのソースブランチを特定する

リクエストのページで、マージ元のフォークとブランチ（例：`your-user/repository` と `my-feature`）を確認します。
そのフォークのソースブランチへの書き込み権限が必要です。別のフォークを作成したり、別のブランチにプッシュしたりしても、
既存のリクエストは更新されません。

ローカルクローンで、各リモートがどのリポジトリを指しているかを確認します。

```shell
git remote -v
```

以下のコマンドでは、リクエストのマージ元のフォークを指す `fork` という名前のリモートを使います。すでに `origin` が
そのフォークを指している場合は、以下のすべてのコマンドで `fork` を `origin` に置き換えてください。そのフォークを指す
リモートがない場合は、GitHub または GitLab に表示されるフォークの SSH または HTTPS のクローン URL を使って追加します。

```shell
git remote add fork <fork-clone-url>
```

#### 2) フォーク内のソースブランチに切り替える

作業ツリーをクリーンな状態にしてから始めます。ブランチを切り替える前に、無関係な変更をコミットするかスタッシュします。

```shell
git status
git fetch fork
git switch my-feature
# If the branch does not exist locally, use this instead:
# git switch --track fork/my-feature
git pull --ff-only fork my-feature
```

プル時にブランチの履歴が分岐していると表示された場合は、ローカルとリモートのコミットを統合してから続行してください。

#### 3) ファイルを編集し、変更を確認してコミットし、フォークにプッシュする

依頼された変更を加え、関連するチェックを実行してから、次のコマンドを実行します。

```shell
git diff
git add path/to/file path/to/another-file
git diff --cached
git commit -m "Address review feedback"
git push fork HEAD:my-feature
```

`HEAD:my-feature` は、現在のコミットをフォークの既存のソースブランチにプッシュします。これで、元のリポジトリの
PR または MR に新しいコミットが反映されます。そのページで、更新された差分とチェックの結果を確認してください。

#### 4) 必要に応じてタイトルや説明を更新する

GitHub または GitLab で既存のリクエストを開き、タイトルや説明を編集します。これらの編集に Git のコミットは
不要です。変更範囲が変わった場合は、レビュアーが理解できるように最終的な変更内容を説明してください。

#### コミットを修正した場合やソースブランチをリベースした場合

プッシュ済みのコミットを修正（amend）またはリベースすると、履歴が書き換えられます。ブランチを共有している人と
調整したうえで、`git push --force-with-lease fork HEAD:my-feature` を使って同じリクエストを更新します。
リースの確認でプッシュが拒否された場合は、リモートの変更をフェッチして内容を確認してから再試行してください。
ブランチ保護によって強制プッシュが禁止されている場合があります。新しいコミットを追加すれば、履歴の書き換えを避けられます。

リクエストがマージされた後の変更は、新しいブランチと新しい PR または MR を使って提出してください。

[目次に戻る](#contents)

<br/>

## 履歴

### 特定のファイルのコミットと差分を表示する

```shell
git log -p -- path/to/file
```

### コミット履歴を 1 件につき 1 行で簡潔に表示する
```shell
git log --follow --date=short --pretty=format:"%h %ad %an %s" -- path/to/file
```

### リポジトリからすべての履歴を削除する

```shell
	git checkout --orphan new-main
	git add -A
	git commit -m 'new files'
	git branch -D main
	git branch -m main
	git push -f origin main
	git branch --set-upstream-to=origin/main main
```

<br/>

## 直近のコミットを打ち消す、または取り消す

直近のコミットを「取り消す」には、仕組みのまったく異なる 2 つの方法があります。そのコミットがすでにプッシュされているか
どうかで選びます。

#### プッシュ済み → `git revert`（安全に履歴を保持）

`git revert` は元のコミットを削除せず、その変更を打ち消す**新しい**コミットを作成します。履歴が保持され、
強制プッシュも不要なため、共有ブランチやプッシュ済みのブランチに適した方法です。

```shell
git revert HEAD          # opens an editor for the revert message
git revert --no-edit HEAD   # reuse the default message, no editor
git push
```

リバート自体を取り消すには、リバートで作成されたコミットをもう一度リバートします（`git revert HEAD`）。
まだローカルにしかない場合は、以下の reset コマンドでそのコミットを破棄することもできます。

#### ローカルのみ → `git reset`（履歴を書き換える）

コミットが**まだプッシュされていない**場合は、ブランチの参照先を 1 コミット前に戻します。変更がどう扱われるかは、
指定するオプションによって異なります。

```shell
git reset --soft  HEAD~1   # undo the commit, keep changes staged
git reset --mixed HEAD~1   # undo the commit, keep changes in the working tree (default)
git reset --hard  HEAD~1   # undo the commit AND discard the changes
```

> ⚠️ `--hard` を使うと、そのコミットによる変更が作業ツリーから完全に失われます。まず `git status` を実行し、
> 不安な場合は `git stash` も実行してください。

よくあるのは、作業内容を残したままコミットをやり直すケースです。`git reset --soft HEAD~1` を実行してから、
必要に応じて再度ステージングし、コミットします。

リセットせずに、直近のコミットのメッセージだけを修正したり、追加し忘れたファイルを含めたりすることもできます。

```shell
git commit --amend            # edit message and/or fold in staged changes
git commit --amend --no-edit  # keep the message, just add the staged changes
```

#### すでにプッシュしている場合

プッシュ済みのコミットをリセットすると履歴が書き換えられ、ファストフォワードできなくなるため、強制プッシュが必要です。
その間に他の人がプッシュしていた場合に更新を拒否する `--force-with-lease` の使用を推奨します。

```shell
git reset --hard HEAD~1
git push --force-with-lease
```

> ⚠️ この操作は自分が管理するブランチでのみ行ってください。共有履歴を書き換えると、他のクローンとの整合性が失われます。
> 共有ブランチでは、代わりに `git revert` を使ってください。

#### 誤って破棄したコミットを復元する

`reset` を実行しても、コミットはすぐには削除されません。以前のブランチの先端はしばらくの間 reflog に残ります。

```shell
git reflog                 # find the SHA of the lost commit
git reset --hard <sha>     # or: git cherry-pick <sha>
```

[目次に戻る](#contents)

<br/>

## 変更不可のリリースを公開し、メジャーバージョンタグの参照先を更新する

バージョン管理された GitHub Action やその他のプロジェクトでは、2 つのタグを使います。

* `v1.0.1` は変更不可のリリースタグです。参照先の変更やタグの再利用は絶対にしないでください。
* `v1` は互換性を示すタグで、参照先を随時更新します。`uses: owner/repository@v1` を指定したユーザーは、
  互換性のある最新の `v1.x.x` リリースを利用できます。

GitHub Release は `v1.0.1` に関連付けたままにする必要があります。参照先を変更するのは `v1` タグだけです。
それに合わせて参照先を変更する GitHub Release を別途用意する必要はありません。

#### 1) GitHub Release を公開する

リポジトリの GitHub ページで次の操作を行います。

1. **Releases** を開き、**Draft a new release** を選択します。
2. `v1.0.1` タグを作成または選択します。
3. リリースのタイトル、リリースノート、必要なアセットを追加します。


#### 2) メジャーバージョンタグを作成または更新する

固定のバージョンと、参照先を更新するメジャーバージョンを設定します。

```shell
version=v1.0.1
major=v1
```

必ず `v1.0.1` の GitHub Release を公開してから、`v1` がそのリリースを指すようにします。初回のリリースでは
`v1` が作成されます。以降のリリース（`v1.0.2`、`v1.1.2` など）では、同じコマンドで `v1` の参照先を最新の固定タグに
更新します。GitHub が作成したばかりのタグをフェッチし、ローカルの `v1` タグが `$version` の参照するコミットを
指すようにしてから、GitHub 上でそのタグだけを強制更新します。

```shell
git fetch origin tag "$version"
git tag -f "$major" "$version^{}"
git push --force origin "refs/tags/$major"
```

`^{}` 接尾辞によってバージョンタグの参照が解決され、`v1` はリリースコミットを直接指します。タグの参照先の変更は
ファストフォワードできない更新なので、強制更新が必要です（`v1` がまだ存在しない初回でも問題ありません）。
GitHub のタグルールセットで `v*.*.*` などの固定タグを保護し、更新を前提とするメジャーバージョンタグには変更を許可してください。

<br/>

## タグ／リリースを更新する（既存のタグを書き換える）

**次の変数を使います**

* `tag`：GitHub のタグ名（例：`v1.2.3`）
* `btag`：タグから作成する一時ブランチの名前
* `rtag`：タグの完全な参照パス（`refs/tags/<tag>`）。リモートタグの削除に使用します

例：`tag=v1.2.3`

```shell
btag="b$tag"
rtag="refs/tags/$tag"
```

#### 1) 既存のタグから一時ブランチを作成し、そのブランチに切り替える

```shell
git fetch origin --tags
git switch -c "$btag" "$tag"
```

#### 2) 変更を加えてコミットし、一時ブランチをプッシュする

```shell
git commit -am "Fixes for $tag"
git push -u origin "$btag"
```

#### 3) 古いコミットを指すローカルタグを削除し、新しい HEAD を指すタグをローカルに作り直す

（すでに `$btag` に切り替えているため、改めて `git switch "$btag"` を実行する必要はありません。）

```shell
git tag -d "$tag"
git tag "$tag"
```

#### 4) 新しいコミットを指すようにリモートタグを置き換える

まず古いリモートタグを削除し、次に新しいタグをプッシュします。
タグは慣例上変更しないものであり、多くのサーバーではファストフォワードできないタグの更新は強制しない限り拒否されます。
そのため、リモートタグの強制更新を明示的に指定します。

```shell
git push origin ":$rtag"
git push --force origin "$rtag"
```

#### 5) 必要に応じて GitHub Release とアセットを更新する
* リリースアセット（バイナリ、独自に作成した .tar.gz など）をアップロードしている場合：
   古いアセットを削除して新しいものをアップロードし、既存のリリースを更新します
   （またはリリースを削除して作り直します）。
   タグの参照先を変更しても、アップロード済みのアセットは置き換わりません。
* GitHub が生成するソースアーカイブ（「Source code (tar.gz/zip)」）のみを使う場合：
  通常はリリースをそのままにしておけます。引き続き「$tag 用」のリリースとして扱われ、生成されるアーカイブには
  更新後のタグが反映されます（キャッシュのため、反映に少し時間がかかることがあります）。
* リリースノートや変更履歴を更新する必要がある場合：
  既存のリリースノートを編集するか、$tag のリリースを削除して作り直します。

#### 6) 後処理：一時ブランチを削除する（リモートとローカル）

```shell
git push origin --delete "$btag"
git switch main
git branch -D "$btag"
```

[目次に戻る](#contents)

<br/>

## トークン（個人用アクセストークン）

**個人用アクセストークン（Personal Access Token、PAT）** は、リポジトリではなく**自分の個人アカウント**に
紐付けられた認証情報です。必ず次の場所で作成します。

```
Personal Settings > Developer Settings > Personal access tokens
```

間違えやすい重要なポイントが 2 つあります。

* トークンは**作成元のアカウントの権限を引き継ぎます**。リポジトリに対して操作を行う（ワークフローをトリガーする、
  プッシュする、プライベートイメージをプルする）には、そのアカウントが**対象のリポジトリ**に対して、
  操作に必要なアクセス権を持っている必要があります。
* GitHub がトークンの文字列を表示するのは、作成時の**一度だけ**です。後から設定画面やトークンを貼り付けた
  シークレットから値を読み出すことはできません。紛失した場合は再生成してください。

同じページで、既存のトークンを再生成（`regenerate`）して新しい値を取得することも、従来のトークン（classic）の
値を変えずにスコープを編集することもできます。有効期限は必ずカスタム設定してください。

### どのスコープ／権限が必要か

トークンの保存先のリポジトリではなく、**トークンを使って行う操作**に対応する行を選びます。

| 目的                                      | 従来のトークンのスコープ | 詳細設定トークンの権限          |
|-------------------------------------------|------------------------|--------------------------------|
| 別のリポジトリのワークフローを**トリガー**する（API） | `repo` / `public_repo` | **Actions → Read and write**   |
| `.github/workflows/*` ファイルを追加／編集する | `workflow`             | **Workflows → Read and write** |
| プライベートコンテナイメージをプルする         | `read:packages`        | **Packages → Read**            |

> ⚠️ よくある間違い：`workflow` スコープは、ワークフローファイルのコミット**専用**です。ワークフローの実行を
> *トリガー*することは**できません**。`workflow_dispatch` / `repository_dispatch` イベントを発生させるには、
> 従来のトークンでは `repo`（パブリックリポジトリの場合は `public_repo`）、詳細設定トークンでは
> **Actions: Read and write** が必要です。

### 直接リンク

* 詳細設定トークン（Fine-grained）：<https://github.com/settings/personal-access-tokens/new>
  → 所有者 `gemc`、リポジトリ（例：`gemc/clas12-systems`）、権限 **Actions: Read and write**
* 従来のトークン（Classic）：<https://github.com/settings/tokens/new>
  → スコープ：✅ `repo`（`public_repo` を含む）。プライベートイメージには `read:packages` を追加

ワークフローではなくローカルツールで使うトークンは、そのツールが読み込むファイルに保存してください。
通常はホームディレクトリ内のファイル（例：`.bob`）を使います。

<br/>

## シークレット

**GitHub Actions のシークレット**は、リポジトリの設定に保存される暗号化された変数です。そのリポジトリの
ワークフローは、実行時に {% raw %}`${{ secrets.SECRET_NAME }}`{% endraw %} を使って値を読み取ります。
値がログに出力されたり、リポジトリの閲覧者に表示されたりすることはありません。

次の 2 つは保存場所が異なるため、区別して扱ってください。

* **トークン**（`ghp_…` / `github_pat_…` という文字列）は、上記のとおり**自分の個人アカウント**で作成します。
* **シークレット**はその文字列の*コピー*であり、**シークレットを使用するワークフローがあるリポジトリ**に保存します。
  つまり、トリガー元のリポジトリに保存します。トリガーされる側のリポジトリ**ではありません**。

### 作成して保存する方法

1. **自分の個人アカウント**の Developer settings で**トークンを生成**します。ワークフローが操作する
   **対象リポジトリ**に必要なスコープ／権限を選択します（上の表を参照）。そのアカウントには、
   対象リポジトリへの書き込み権限が必要です。

2. 画面に表示された**トークンの値をコピー**します（表示されるのは一度だけです）。

3. **トークンを使用するワークフローがあるリポジトリにシークレットを追加します**
   - 対象のリポジトリで **Settings → Secrets and variables → Actions** に移動します
     （例：<https://github.com/gemc/pygemc/settings/secrets/actions>）
   - **New repository secret** をクリックします
   - Name：例 `GEMC_SRC_PAT`（ワークフローの YAML で参照する名前と一致させる必要があります）
   - Value：トークンを貼り付けます
   - **Add secret** をクリックします

<br/>

## 別のリポジトリのワークフローをトリガーする

組み込みの `GITHUB_TOKEN` では別のリポジトリのワークフローを**開始できない**ため、リポジトリをまたいで
ワークフローをトリガーするには、シークレットとして保存した PAT を使います。具体的には、**リポジトリ A** の
ワークフローから GitHub API を呼び出し、**リポジトリ B** のワークフローに実行を要求します。

次の 3 つが必要です。

1. **リポジトリ B への書き込み権限**を持つアカウントが所有し、Actions の実行をトリガーする権限を付与された **PAT**
   （従来のトークンでは `repo`、詳細設定トークンでは B に対する **Actions: Read and write**）。
   上記のトークンの表を参照してください。
2. **リポジトリ A**（トリガー元）に保存された、その PAT を格納する**シークレット**。
3. **リポジトリ B のワークフローで API からの実行要求を受け付けるトリガー**。対象ワークフローの `on:` ブロックに
   `workflow_dispatch:`（必要に応じて `inputs:` も）を追加します。追加しないと API 呼び出しが `404`／`422` を返します。

### ディスパッチ API の呼び出し（リポジトリ A のワークフロー内）

{% raw %}
```yaml
      - name: Trigger workflow_dispatch on repo B
        run: |
          curl --fail-with-body -X POST \
            -H "Accept: application/vnd.github+json" \
            -H "Authorization: Bearer ${{ secrets.B_PAT }}" \
            -H "X-GitHub-Api-Version: 2022-11-28" \
            https://api.github.com/repos/<owner>/<repoB>/actions/workflows/test.yml/dispatches \
            -d '{"ref":"main","inputs":{"triggered_by":"repo A"}}'
```
{% endraw %}

`inputs` のキーは、リポジトリ B のワークフローで `workflow_dispatch:` の下に宣言された `inputs:` のキーと
一致している必要があります。

### セキュリティ：`workflow_run` で連鎖的にトリガーされるワークフローを保護する

`on: workflow_run` を指定したワークフローは**特権付き**で実行され、シークレットや PAT を参照できます。
フォークからの PR に関連するイベントでも起動するため、ジョブに実行条件を設定してください。そうしないと、
フォークからの PR によって特権付きのステップが実行され、`workflow_run.head_sha` を使ってチェックアウトした
任意のコードが特権を持つ環境で実行されるおそれがあります。CodeQL が「特権付きコンテキストでの信頼できないコードの
チェックアウト」を問題として検出するのも、このためです。

**確認すべきフィールドは、ワークフローの連鎖のどの段階にいるかによって異なります**。これは間違えやすい点です。

* **1 段目** — `push`／`pull_request` で*直接*トリガーされたワークフローの実行を受けて起動する場合
  （例：`Test` の実行を受けて `on: workflow_run` で起動する `Deploy`）。`github.event.workflow_run.event` は
  元のイベントを示すため、`event == 'push'` を実行条件にします。

  {% raw %}
  ```yaml
      if: >-
        ${{
          github.event.workflow_run.conclusion == 'success' &&
          github.event.workflow_run.event == 'push'
        }}
  ```
  {% endraw %}

* **2 段目** — *それ自体が* `workflow_run` でトリガーされたワークフローの実行を受けて起動する場合
  （例：`on: workflow_run` で起動する `Deploy` の後に実行されるジョブ）。この段階では
  `workflow_run.event` は**常に `workflow_run`** であり、`push` になることはありません。
  `event == 'push'` を指定するとジョブは一度も実行されず、`event == 'workflow_run'` では常に条件を満たすため、
  保護になりません。代わりに、元のリポジトリを確認する条件を設定します。`head_*` フィールドには、
  ワークフローの連鎖を通じて元のソースの情報が引き継がれます。

  {% raw %}
  ```yaml
      if: >-
        ${{
          github.event.workflow_run.conclusion == 'success' &&
          github.event.workflow_run.head_repository.full_name == github.repository
        }}
  ```
  {% endraw %}

  `head_repository.full_name == github.repository` は、同じリポジトリへのプッシュでは true になり、
  フォークからの PR を起点とする連鎖では false になります。これにより、信頼できないコードのチェックアウトを防げます。

### このプロジェクトでの例

| トリガー元（リポジトリ A） | シークレット名（A 内） | トリガー先（リポジトリ B） | トークンに必要な権限（B 側） |
|-------------------------|-----------------------|----------------------|-------------------------|
| `gemc/pygemc`           | `GEMC_SRC_PAT`        | `gemc/src`           | src で Actions をトリガーする権限 |
| `gemc/src`              | `CLAS12_SYSTEMS_PAT`  | `gemc/clas12-systems`| clas12-systems で Actions をトリガーする権限 |

[目次に戻る](#contents)
