---
layout: default
title: "Using Git"
permalink: /mynotes/git.html
lang: zh
human_reviewed: false
---

{% include directory.html data=site.data.mynotes columns=5 section_breaks=2 %}



# 使用 Git
<hr style="height:4px;border:0;background:#4a90e2;">

## 目录

- **设置** · [浅克隆][clone] · [Git LFS](#git-lfs-large-file-storage)
- **分支** · [管理分支](#branches) · [在分支之间复制文件][files]
  · [解决冲突](#conflicts)
- **拉取请求** · [将变更拆分为多个独立的 PR][split] · [更新 PR 或合并请求][update]
- **历史记录** · [查看或替换历史记录](#history) · [撤销提交](#revert-or-undo-the-last-commit)
- **发布** · [发布不可变版本][publish] · [替换已有标签][replace]
- **GitHub Actions** · [个人访问令牌](#tokens-personal-access-tokens) · [机密](#secrets)
  · [触发另一个仓库中的工作流](#triggering-a-workflow-in-another-repository)

[clone]: #clone-one-branch-or-tag-wo-history-with-submodules-wo-their-history-shallow
[files]: #take-specific-files-from-another-branch-not-a-full-merge
[split]: #how-to-split-several-changes-and-make-different-prs
[update]: #modify-an-existing-pull-request-or-merge-request
[publish]: #publish-an-immutable-release-and-move-its-major-version-tag
[replace]: #update-a-tag--release-rewrite-an-existing-tag

<br/>

## 克隆单个分支或标签及其子模块，均不包含历史记录（浅克隆）

```shell
git clone -b v1.2.3 --recurse-submodules --shallow-submodules --depth 1 [repo]
```

<br/>

## Git LFS（大文件存储）

安装 Git LFS，然后为你的用户账户执行一次初始化：

```shell
# macOS
brew install git-lfs

# Ubuntu/Debian
sudo apt install git-lfs

git lfs install
```

在仓库中启用 Git LFS，并选择要用它存储的文件类型：

```shell
cd path/to/repository
git lfs track "*.zip"       # use a pattern or a specific file path
git add .gitattributes      # commit the tracking rules
git add path/to/archive.zip
git commit -m "Track ZIP files with Git LFS"
git push
```

运行 `git lfs ls-files` 可列出已跟踪的文件。按模式跟踪文件只会影响新添加的文件；要将已通过常规 Git
方式提交的文件迁移到 LFS，需要使用 `git lfs migrate`，该命令会重写仓库历史记录。

[返回目录](#contents)

<br/>

## 分支

创建新分支并切换到该分支：

```shell
git checkout -b branchname
```

切换到已有分支：

```shell
git checkout branchname
```

将 branch1 的变更合并到 branch2（其中一个分支可以是 main）。使用 `rebase` 可使提交历史更加简洁。
也可以使用 `merge` 来保留两个分支的历史记录。
```shell
git checkout branch2
git merge/rebase branch1
```

将分支推送到远程仓库：

```shell
git push -u origin branchname
```

删除远程分支：

```shell
git push origin --delete branchname
```

列出所有远程分支：

- `git branch -r`：列出所有远程分支
- `git branch -a`：列出所有分支（本地和远程）
- `git branch -vv`：列出所有分支及其最近一次提交
- `git branch --merged`：列出已合并到当前分支的分支
- `git branch --no-merged`：列出尚未合并到当前分支的分支

<br/>

## 从另一个分支获取指定文件（不合并整个分支）

如果只想从另一个分支（或提交、标签）获取一个或几个文件，无需合并整个分支——只需将指定路径下的文件
复制到当前工作树中即可。

> ⚠️ 这些命令会**覆盖**所列路径下的本地副本。对这些文件所做的任何未提交变更都将丢失。
> 如果不确定，请先运行 `git status`。

#### 先预览差异

```shell
git diff main..otherbranch -- path/to/file        # what would change in that file
git show otherbranch:path/to/file                 # print the file as it is on otherbranch
```

#### 复制文件（替换本地版本）

```shell
# Modern (recommended). --source can be a branch, tag, or commit SHA.
git restore --source=otherbranch --staged --worktree -- path/to/file [more/files...]

# Classic equivalent (also stages the result):
git checkout otherbranch -- path/to/file [more/files...]
```

`git checkout <branch> -- <path>` 会同时更新工作树和索引（即变更已暂存）。
`git restore --source=<ref> -- <path>` 默认只更新工作树——如上所示，加上 `--staged`
即可同时暂存变更。然后按常规方式提交：

```shell
git add path/to/file        # only needed if the file is not already staged
git commit -m "Bring path/to/file from otherbranch"
```

#### 只获取文件中的部分变更（以交互方式逐块选择）

这是最接近“合并”单个文件的做法：自行选择要引入的变更块。

```shell
git restore -p --source=otherbranch -- path/to/file   # or: git checkout -p otherbranch -- path/to/file
```

#### 对单个文件进行真正的三方合并

`checkout`/`restore` 会*替换*文件，不会将其内容与你的文件内容合并。要对同一文件的两个版本进行
真正的逐行合并，请使用 `git merge-file`：

```shell
git show otherbranch:path/to/file > /tmp/theirs       # their version
git show $(git merge-base HEAD otherbranch):path/to/file > /tmp/base   # common ancestor
git merge-file path/to/file /tmp/base /tmp/theirs     # merges into path/to/file, marks conflicts
```

<br/>

## 冲突

### 1. 解决冲突

- 查看哪些文件存在冲突：

```shell
git status
```

* **文本冲突（`UU` 等）**：打开文件，解决 `<<<<<<< ======= >>>>>>>` 标记的冲突，然后执行：

```shell
git add path
```

* **保留其中一方的版本**（选择 ours 或 theirs）：

```shell
git checkout --ours  path   # keep our version (rebase source)
git checkout --theirs path  # keep their version (rebase target)
git add path
```

* **如果想删除该文件（例如 `DU`，即一方删除、另一方修改所产生的冲突）**：

```shell
git rm -- path
# if the file is already gone locally:
git rm --cached -- path
git add -u
```

### 2. 完成变基或合并

```shell
git rebase --continue   # repeat until it finishes
git push origin branch2
```

或
```shell
git commit -m "merge branch1 into branch2"
git push origin branch2
```

<br/>


### 未合并状态码

* `DD` 双方均已删除
* `AU` 我方添加
* `UD` 对方删除
* `UA` 对方添加
* `DU` 我方删除 *（通常需要决定保留还是删除；使用 `git rm` 删除）*
* `AA` 双方均已添加
* `UU` 双方均已修改

[返回目录](#contents)

<br/>

## 如何拆分多项变更并分别创建 PR

每个拉取请求（PR）都应从同一个基础分支开始，通常是 `origin/main`。如果某次提交恰好只包含你需要的变更，
就按提交选择。如果变更涉及多次提交，或某次提交包含无关文件，就按文件选择。

从仓库根目录开始操作。使用单独的工作树可以让原来的工作树继续停留在 `dev` 分支上。
以下示例使用本地 `dev` 分支中已提交的变更，因此无需先推送该分支。

```shell
git fetch origin
git log --oneline origin/main..dev --
git diff --name-status origin/main...dev --
original_repo=$(pwd)
git worktree add --detach ../pr-work origin/main
cd ../pr-work
```

### 1. 挑选指定提交

将 `abc1234` 替换为日志中的提交 ID。拣选（cherry-pick）会将该提交引入的变更应用到新分支。
如果有多个相关提交，请按时间从早到晚的顺序列出它们的 ID。

```shell
git switch --no-track -c pr-fix origin/main
git cherry-pick abc1234
git diff origin/main
git push -u origin pr-fix
```

### 2. 挑选指定文件

将示例路径替换为所需文件的路径。Git 会将这些文件完整恢复到 `dev` 中的状态，包括删除操作。
检查已暂存的差异，确认是否包含无关修改，以及恢复这些文件是否会撤销 `main` 上较新的变更。

```shell
git switch --no-track -c pr-files origin/main
git restore --source=dev --staged --worktree -- path/to/file1 path/to/file2
git diff --cached
git commit -m "Describe the selected changes"
git push -u origin pr-files
```

如果某个文件包含无关修改，请将上面的 `git restore` 命令替换为交互式命令。
输入 `y` 以包含当前变更块，或输入 `n` 以跳过。然后继续执行 `git diff --cached`。

```shell
git restore -p --source=dev --staged --worktree -- path/to/file
```

每次推送后，在 GitHub 上创建 PR，以 `main` 为基础分支，以刚推送的分支为对比分支。
为每个 PR 使用新的分支名，重复上述任一操作流程。如果某个 PR 依赖另一个 PR，请等待被依赖的 PR 合并，
然后运行 `git fetch origin`，再创建有依赖关系的分支。

完成后，返回原来的工作树并移除额外的工作树。

```shell
cd "$original_repo"
git worktree remove ../pr-work
```

<br/>

## 修改已有的拉取请求或合并请求

来自**派生仓库（fork）**的 GitHub 拉取请求（PR）或 GitLab 合并请求（MR）会跟踪**该派生仓库中的源分支**，
并提议将其合并到**原始仓库中的目标分支**（通常是 `main`）。派生仓库是一个独立的仓库，同样包含分支。
无论是在浏览器中添加提交，还是从本地克隆推送提交，只要提交到同一派生仓库的同一分支，
就会自动更新尚未关闭的请求，无需另建请求。

### 在浏览器中更新代码

无需克隆派生仓库，但仍需拥有更新其源分支的权限。作者可以编辑自己的派生仓库，
当作者在 GitHub 上启用 **Allow edits from maintainers** 或在 GitLab 上启用
**Allow contributions from members** 时，维护者也可以提交修改。

1. 打开已有的 PR 或 MR，确定其**源派生仓库和源分支**。
2. 在浏览器中打开该派生仓库，选择源分支，例如 `my-feature`。
3. 打开文件并使用网页编辑器。如果变更涉及多个文件，请使用 GitHub 的网页编辑器或
   GitLab 的 Web IDE。
4. 检查变更并将其直接提交到**已有的源分支**。如果系统提供多个选项，请选择该分支，
   不要创建新分支或新请求。

已有的 PR 或 MR 会自动包含这些提交。请在请求页面上查看更新后的差异和各项检查的结果。

如果拥有更新源分支的权限，也可以直接在 PR 或 MR 中应用评审意见里建议的变更。
应用建议会在该分支上创建一次提交。没有相应权限的评审者可以提出建议，由作者或获授权的维护者应用。

### 从本地克隆更新代码

#### 1) 确定派生仓库及其源分支

在请求页面上找到源派生仓库和源分支，例如 `your-user/repository` 和 `my-feature`。
你需要对该派生仓库的源分支拥有写入权限。创建另一个派生仓库或推送到其他分支都不会更新已有请求。

在本地克隆中，检查每个远程仓库别名指向哪个仓库：

```shell
git remote -v
```

以下命令使用名为 `fork` 的远程仓库别名，指向请求的源派生仓库。如果 `origin` 已指向该派生仓库，
请将以下所有命令中的 `fork` 替换为 `origin`。如果尚无远程仓库别名指向它，请使用 GitHub 或 GitLab
提供的该派生仓库的 SSH 或 HTTPS 克隆 URL 添加一个：

```shell
git remote add fork <fork-clone-url>
```

#### 2) 切换到派生仓库中的源分支

确保工作树干净：切换分支前，先提交或贮藏（stash）所有无关的变更。

```shell
git status
git fetch fork
git switch my-feature
# If the branch does not exist locally, use this instead:
# git switch --track fork/my-feature
git pull --ff-only fork my-feature
```

如果拉取时提示分支已分叉，请先整合本地和远程的提交，再继续操作。

#### 3) 编辑文件、检查变更、提交并推送到派生仓库

按要求进行修改并运行相关检查，然后执行：

```shell
git diff
git add path/to/file path/to/another-file
git diff --cached
git commit -m "Address review feedback"
git push fork HEAD:my-feature
```

`HEAD:my-feature` 会将当前提交推送到派生仓库中已有的源分支。原始仓库中的 PR 或 MR 随即会包含这些新提交。
请在请求页面上查看更新后的差异和各项检查的结果。

#### 4) 如有需要，更新标题或描述

在 GitHub 或 GitLab 上打开已有请求并编辑其标题或描述。这些修改无需创建 Git 提交。
如果变更范围发生了变化，请说明最终的变更内容，以便评审者理解。

#### 如果你修订了提交或对源分支进行了变基

修订已推送的提交或对其进行变基会重写提交历史。请先与共同使用该分支的其他人协调，然后使用
`git push --force-with-lease fork HEAD:my-feature` 更新同一个请求。如果租约检查未通过，导致推送被拒绝，
请先获取并检查远程变更，再重试。分支保护规则可能禁止强制推送。追加新提交可以避免重写历史。

请求合并后，请通过新分支和新的 PR 或 MR 提交后续变更。

[返回目录](#contents)

<br/>

## 历史记录

### 显示指定文件的提交记录及差异

```shell
git log -p -- path/to/file
```

### 以每条提交一行的紧凑格式显示历史记录
```shell
git log --follow --date=short --pretty=format:"%h %ad %an %s" -- path/to/file
```

### 移除仓库的所有历史记录：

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

## 还原或撤销最后一次提交

“撤销”最后一次提交有两种截然不同的方式。请根据该提交是否已推送来选择。

#### 已推送 → `git revert`（安全，保留历史记录）

`git revert` 不会删除原提交，而是创建一个**新**提交来抵消原提交的变更。这样既能保留历史记录，
又无需强制推送，因此适用于共享分支或已推送的分支。

```shell
git revert HEAD          # opens an editor for the revert message
git revert --no-edit HEAD   # reuse the default message, no editor
git push
```

要撤销还原操作本身，只需再次还原上一次还原提交（`git revert HEAD`）；如果该提交仍只存在于本地，
也可以使用下面的重置命令将其丢弃。

#### 仅存在于本地 → `git reset`（重写历史记录）

如果该提交**尚未**推送，请将分支指针回退到上一次提交。如何处理变更取决于所用的选项：

```shell
git reset --soft  HEAD~1   # undo the commit, keep changes staged
git reset --mixed HEAD~1   # undo the commit, keep changes in the working tree (default)
git reset --hard  HEAD~1   # undo the commit AND discard the changes
```

> ⚠️ `--hard` 会永久丢弃工作树中来自该提交的变更。请先运行 `git status`，如果不确定，
> 还应先运行 `git stash`。

常见情形：保留修改但重新提交——先执行 `git reset --soft HEAD~1`，然后按需重新暂存或提交。

只修改最后一次提交的提交信息或补充遗漏的文件，无需重置：

```shell
git commit --amend            # edit message and/or fold in staged changes
git commit --amend --no-edit  # keep the message, just add the staged changes
```

#### 如果提交已推送

重置已推送的提交会重写历史记录，因此接下来的推送属于非快进更新，必须强制推送。建议优先使用
`--force-with-lease`，如果期间有其他人推送了提交，它会拒绝本次推送：

```shell
git reset --hard HEAD~1
git push --force-with-lease
```

> ⚠️ 仅在你掌控的分支上执行此操作。重写共享历史记录会导致其他克隆出现问题。
> 在共享分支上，请改用 `git revert`。

#### 恢复误删的提交

`reset` 不会立即删除提交；原来的分支顶端提交会在引用日志（reflog）中保留一段时间：

```shell
git reflog                 # find the SHA of the lost commit
git reset --hard <sha>     # or: git cherry-pick <sha>
```

[返回目录](#contents)

<br/>

## 发布不可变版本并移动其主版本标签

为采用版本管理的 GitHub Action 或其他项目使用两个标签：

* `v1.0.1` 是不可变的发布标签。切勿移动或重用该标签。
* `v1` 是一个可移动的兼容性标签。指定 `uses: owner/repository@v1` 的用户会获得最新的
  兼容版本 `v1.x.x`。

GitHub Release 必须始终与 `v1.0.1` 关联。只有 `v1` 标签会移动，不存在单独随之移动的 GitHub Release。

#### 1) 发布 GitHub Release

在仓库的 GitHub 页面上：

1. 打开 **Releases** 并选择 **Draft a new release**。
2. 创建（或选择）`v1.0.1` 标签。
3. 添加发布标题、发布说明及相关附件。


#### 2) 创建或更新主版本标签

设置不可变的版本号和可移动的主版本标签：

```shell
version=v1.0.1
major=v1
```

只有在 `v1.0.1` 的 GitHub Release 发布后，才能将 `v1` 指向该版本。首次发布时，此操作会创建
`v1`；此后每次发布（`v1.0.2`、`v1.1.2` 等）时，同一命令都会将 `v1` 更新为指向最新不可变标签对应的提交。
获取 GitHub 刚创建的标签，将本地 `v1` 标签指向 `$version` 引用的提交，然后仅强制更新
GitHub 上的该标签：

```shell
git fetch origin tag "$version"
git tag -f "$major" "$version^{}"
git push --force origin "refs/tags/$major"
```

`^{}` 后缀会对版本标签进行解引用，使 `v1` 直接指向发布所对应的提交。移动标签属于非快进更新，因此需要
强制更新（首次发布时 `v1` 尚不存在，强制更新也不会造成问题）。使用 GitHub 标签规则集保护
`v*.*.*` 这类不可变标签，同时允许移动需要随版本更新的主版本标签。

<br/>

## 更新标签或发布版本（重写已有标签）

**使用以下变量**

* `tag`：GitHub 标签名（例如 `v1.2.3`）
* `btag`：基于该标签创建的临时分支名
* `rtag`：标签的完整引用路径（`refs/tags/<tag>`），用于删除远程标签

示例：`tag=v1.2.3`

```shell
btag="b$tag"
rtag="refs/tags/$tag"
```

#### 1) 基于已有标签创建临时分支并切换到该分支

```shell
git fetch origin --tags
git switch -c "$btag" "$tag"
```

#### 2) 进行修改、提交并推送临时分支

```shell
git commit -am "Fixes for $tag"
git push -u origin "$btag"
```

#### 3) 删除指向旧提交的本地标签，在新的 HEAD 处重新创建本地标签

（你已经在 `$btag` 分支上，因此无需再执行 `git switch "$btag"`。）

```shell
git tag -d "$tag"
git tag "$tag"
```

#### 4) 替换远程标签，使其指向新提交

先删除旧的远程标签，再推送新标签。
请显式强制更新远程标签，因为按照惯例，标签是不可变的，许多服务器会拒绝非强制的非快进标签更新。

```shell
git push origin ":$rtag"
git push --force origin "$rtag"
```

#### 5) 如有必要，更新 GitHub Release（及附件）
* 如果你上传过发布附件（二进制文件、自定义 .tar.gz 归档等）：
   请移除旧附件并上传新附件，以更新现有发布版本
   （也可以删除并重新创建该发布版本）。
   移动标签不会替换已上传的附件。
* 如果只使用 GitHub 自动生成的源码归档（“Source code (tar.gz/zip)”）：
  通常可以保留现有发布版本不变；它仍会与 $tag 关联，自动生成的归档也会随标签更新
  （由于缓存的影响，可能需要稍等片刻）。
* 如果需要更改发布说明或更新日志：
  可以编辑现有发布说明，也可以删除并重新创建 $tag 对应的发布版本。

#### 6) 清理：删除临时分支（远程和本地）

```shell
git push origin --delete "$btag"
git switch main
git branch -D "$btag"
```

[返回目录](#contents)

<br/>

## 令牌（个人访问令牌）

**个人访问令牌（PAT）** 是与**你的个人账户**绑定的凭据，不与仓库绑定。
始终在以下位置创建令牌：

```
Personal Settings > Developer Settings > Personal access tokens
```

有两点很容易弄错：

* 令牌**继承创建该令牌的账户的权限**。要对某个仓库执行操作（触发其工作流、推送、拉取私有镜像），
  该账户必须对**该仓库**拥有相应的访问权限。
* GitHub 仅在创建时**显示一次**令牌字符串。之后便无法再次读取，无论是从账户设置中，
  还是从粘贴了该令牌的机密中都无法读取。如果丢失令牌，请重新生成。

你可以对已有令牌执行 `regenerate`（生成新值），也可以直接修改经典令牌的权限范围（令牌值不变）。
这两项操作都在同一页面上完成。请务必设置自定义过期日期。

### 我需要哪些权限范围或权限？

请根据令牌需要**执行的操作**选择对应的行，而不是根据存放令牌的仓库来选择：

| 目标                                      | 经典令牌的权限范围        | 细粒度令牌的权限                 |
|-------------------------------------------|------------------------|--------------------------------|
| **触发**另一个仓库的工作流（通过 API）      | `repo` / `public_repo` | **Actions → Read and write**   |
| 添加或编辑 `.github/workflows/*` 文件      | `workflow`             | **Workflows → Read and write** |
| 拉取私有容器镜像                           | `read:packages`        | **Packages → Read**            |

> ⚠️ 常见错误：`workflow` 权限范围**仅**用于提交工作流文件，**不能**用于*触发*工作流运行。
> 要触发 `workflow_dispatch` / `repository_dispatch`，经典令牌需要具备 `repo` 权限范围
> （公开仓库使用 `public_repo`），细粒度令牌则需要具备 **Actions: Read and write**
> 权限。

### 直达链接

* 细粒度令牌：<https://github.com/settings/personal-access-tokens/new>
  → 所有者为 `gemc`，仓库例如 `gemc/clas12-systems`，权限为 **Actions: Read and write**
* 经典令牌：<https://github.com/settings/tokens/new>
  → 权限范围：✅ `repo`（包含 `public_repo`）；如需拉取私有镜像，请添加 `read:packages`

供本地工具（而非工作流）使用的令牌应保存在该工具会读取的文件中，通常位于用户主目录下，例如 `.bob`。

<br/>

## 机密

**GitHub Actions 机密（secret）** 是存储在仓库设置中的加密变量。该仓库中的工作流在运行时通过
{% raw %}`${{ secrets.SECRET_NAME }}`{% endraw %} 读取它；
其值不会输出到日志中，也不会向浏览该仓库的任何人显示。

请区分以下两项，它们存储在不同的位置：

* **令牌**（`ghp_…` / `github_pat_…` 字符串）在**你的个人账户**中创建（见上文）。
* **机密**是该字符串的一份*副本*，存储在**使用该机密的工作流所在的仓库**中，也就是
  发起触发操作的仓库，**而非**被触发的仓库。

### 如何创建并存储机密

1. 在你的**个人账户**（Developer settings）中**生成令牌**，根据工作流要操作的**目标**仓库
   选择相应的权限范围或权限（见上表）。该账户必须对目标仓库拥有写入权限。

2. **复制屏幕上显示的令牌值**（仅显示一次）。

3. **将机密添加到使用该机密的工作流所在的仓库**
   - 进入该仓库 → **Settings → Secrets and variables → Actions**
     （例如 <https://github.com/gemc/pygemc/settings/secrets/actions>）
   - 点击 **New repository secret**
   - 名称：例如 `GEMC_SRC_PAT`（必须与工作流 YAML 中引用的名称一致）
   - 值：粘贴令牌
   - 点击 **Add secret**

<br/>

## 触发另一个仓库中的工作流

内置的 `GITHUB_TOKEN` **无法**启动其他仓库中的工作流，因此跨仓库触发需要使用以机密形式存储的 PAT。
具体做法是由**仓库 A** 的工作流调用 GitHub API，触发**仓库 B** 的工作流。

需要满足以下三个条件：

1. **一个 PAT**，由对**仓库 B 拥有写入权限**的账户持有，并具备触发 Actions 所需的权限
   （经典令牌的 `repo` 权限范围，或细粒度令牌对 B 的 **Actions: Read and write** 权限）。参见上面的令牌表格。
2. **保存该 PAT 的机密**，存储在**仓库 A**（触发源）中。
3. **仓库 B 的工作流支持调度触发**——在目标工作流的 `on:` 块中添加 `workflow_dispatch:`
   （可选配 `inputs:`），否则 API 调用会返回 `404`/`422`。

### 调度调用（在仓库 A 的工作流中）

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

`inputs` 中的键必须与仓库 B 的工作流中 `workflow_dispatch:` 下声明的 `inputs:` 中的键一致。

### 安全性：为 `workflow_run` 链式触发设置防护条件

使用 `on: workflow_run` 的工作流以**特权模式**运行（可以访问机密和 PAT），来自派生仓库的 PR 事件也会触发它。
因此，必须为作业设置执行条件，否则来自派生仓库的 PR 可能触发特权步骤，并使其执行通过
`workflow_run.head_sha` 检出的任意代码。这也是 CodeQL 会报告“在特权上下文中检出不受信任的代码”的原因。

**应检查哪个字段取决于工作流在触发链中的位置**——这一点很容易弄错：

* **第 1 跳**——监听由 `push`/`pull_request` *直接*触发的工作流（例如 `Deploy` 通过
  `on: workflow_run` 监听 `Test`）：`github.event.workflow_run.event` 表示原始事件，
  因此使用 `event == 'push'` 作为防护条件。

  {% raw %}
  ```yaml
      if: >-
        ${{
          github.event.workflow_run.conclusion == 'success' &&
          github.event.workflow_run.event == 'push'
        }}
  ```
  {% endraw %}

* **第 2 跳**——监听*本身*就由 `workflow_run` 触发的工作流（例如在 `Deploy` 之后运行的作业，
  而 `Deploy` 已通过 `on: workflow_run` 触发）：此时 `workflow_run.event` **始终为
  `workflow_run`**，绝不会是 `push`。使用 `event == 'push'` 会导致作业永远无法运行；使用
  `event == 'workflow_run'` 则总能通过检查（起不到保护作用）。此时应改为检查源仓库——
  `head_*` 字段会沿触发链传递原始来源信息：

  {% raw %}
  ```yaml
      if: >-
        ${{
          github.event.workflow_run.conclusion == 'success' &&
          github.event.workflow_run.head_repository.full_name == github.repository
        }}
  ```
  {% endraw %}

  对于同一仓库内的推送，`head_repository.full_name == github.repository` 为真；对于源自派生仓库 PR 的
  触发链，该条件为假，正好可以防止检出不受信任的代码。

### 本项目中的示例

| 触发源（仓库 A）          | 机密名称（在 A 中）      | 目标（仓库 B）        | 令牌所需权限（在 B 中）          |
|-------------------------|-----------------------|----------------------|-------------------------|
| `gemc/pygemc`           | `GEMC_SRC_PAT`        | `gemc/src`           | 在 src 中触发 Actions  |
| `gemc/src`              | `CLAS12_SYSTEMS_PAT`  | `gemc/clas12-systems`| 在 clas12-systems 中触发 Actions |

[返回目录](#contents)
