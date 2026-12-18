---
layout: default
title: "Using Git"
permalink: /mynotes/git.html
lang: fr
human_reviewed: false
---

{% include directory.html data=site.data.mynotes columns=5 section_breaks=2 %}



# Utiliser Git
<hr style="height:4px;border:0;background:#4a90e2;">

## Sommaire

- **Configuration** · [Clones superficiels][clone] · [Git LFS](#git-lfs-large-file-storage)
- **Branches** · [Gérer les branches](#branches) · [Copier des fichiers entre branches][files]
  · [Résoudre les conflits](#conflicts)
- **Pull requests** · [Répartir les modifications entre plusieurs PR][split] · [Mettre à jour une PR ou une MR][update]
- **Historique** · [Consulter ou remplacer l'historique](#history) · [Annuler un commit](#revert-or-undo-the-last-commit)
- **Versions** · [Publier une version immuable][publish] · [Remplacer un tag existant][replace]
- **GitHub Actions** · [Jetons d'accès personnels](#tokens-personal-access-tokens) · [Secrets](#secrets)
  · [Déclencher un workflow dans un autre dépôt](#triggering-a-workflow-in-another-repository)

[clone]: #clone-one-branch-or-tag-wo-history-with-submodules-wo-their-history-shallow
[files]: #take-specific-files-from-another-branch-not-a-full-merge
[split]: #how-to-split-several-changes-and-make-different-prs
[update]: #modify-an-existing-pull-request-or-merge-request
[publish]: #publish-an-immutable-release-and-move-its-major-version-tag
[replace]: #update-a-tag--release-rewrite-an-existing-tag

<br/>

## Cloner une branche ou un tag avec ses sous-modules, sans leurs historiques respectifs (clone superficiel)

```shell
git clone -b v1.2.3 --recurse-submodules --shallow-submodules --depth 1 [repo]
```

<br/>

## Git LFS (Large File Storage)

Installez Git LFS, puis initialisez-le une seule fois pour votre compte utilisateur :

```shell
# macOS
brew install git-lfs

# Ubuntu/Debian
sudo apt install git-lfs

git lfs install
```

Activez Git LFS dans un dépôt et sélectionnez les types de fichiers à stocker avec Git LFS :

```shell
cd path/to/repository
git lfs track "*.zip"       # use a pattern or a specific file path
git add .gitattributes      # commit the tracking rules
git add path/to/archive.zip
git commit -m "Track ZIP files with Git LFS"
git push
```

Exécutez `git lfs ls-files` pour afficher la liste des fichiers suivis. Le suivi des fichiers correspondant à
un motif ne s'applique qu'aux fichiers nouvellement ajoutés. Pour transférer vers LFS des fichiers déjà
enregistrés dans Git classique, utilisez `git lfs migrate`, qui réécrit l'historique du dépôt.

[Retour au sommaire](#contents)

<br/>

## Branches

Créer une branche et basculer sur celle-ci :

```shell
git checkout -b branchname
```

Basculer sur une branche existante :

```shell
git checkout branchname
```

Intégrer les modifications de branch1 dans branch2 (l'une des deux peut être main). Utilisez `rebase` pour
obtenir un historique linéaire. Vous pouvez aussi utiliser `merge` pour conserver l'historique des deux branches.
```shell
git checkout branch2
git merge/rebase branch1
```

Pousser une branche vers le dépôt distant :

```shell
git push -u origin branchname
```

Supprimer une branche distante :

```shell
git push origin --delete branchname
```

Afficher la liste de toutes les branches distantes :

- `git branch -r` : affiche toutes les branches distantes
- `git branch -a` : affiche toutes les branches (locales et distantes)
- `git branch -vv` : affiche toutes les branches avec leur dernier commit
- `git branch --merged` : affiche les branches fusionnées dans la branche courante
- `git branch --no-merged` : affiche les branches qui n'ont pas été fusionnées dans la branche courante

<br/>

## Récupérer certains fichiers d'une autre branche (sans fusion complète)

Si vous ne souhaitez récupérer qu'un ou quelques fichiers d'une autre branche (ou d'un commit ou d'un tag),
ne fusionnez pas toute la branche. Récupérez uniquement ces fichiers dans votre arbre de travail actuel.

> ⚠️ Ces commandes **écrasent** la copie locale des fichiers aux chemins indiqués. Toute modification non
> validée de ces fichiers est perdue. En cas de doute, exécutez d'abord `git status`.

#### Examiner d'abord les différences

```shell
git diff main..otherbranch -- path/to/file        # what would change in that file
git show otherbranch:path/to/file                 # print the file as it is on otherbranch
```

#### Copier les fichiers (remplacer la version locale)

```shell
# Modern (recommended). --source can be a branch, tag, or commit SHA.
git restore --source=otherbranch --staged --worktree -- path/to/file [more/files...]

# Classic equivalent (also stages the result):
git checkout otherbranch -- path/to/file [more/files...]
```

`git checkout <branch> -- <path>` met à jour à la fois l'arbre de travail et l'index (le fichier est donc
déjà indexé). `git restore --source=<ref> -- <path>` ne met à jour par défaut que l'arbre de travail.
Ajoutez `--staged` (comme ci-dessus) pour indexer également le fichier. Validez ensuite comme d'habitude :

```shell
git add path/to/file        # only needed if the file is not already staged
git commit -m "Bring path/to/file from otherbranch"
```

#### Ne récupérer que certaines modifications d'un fichier (en mode interactif, bloc par bloc)

C'est ce qui se rapproche le plus d'une « fusion » d'un seul fichier : choisissez les blocs à intégrer.

```shell
git restore -p --source=otherbranch -- path/to/file   # or: git checkout -p otherbranch -- path/to/file
```

#### Véritable fusion à trois voies d'un seul fichier

Les commandes `checkout` et `restore` *remplacent* le fichier sans fusionner son contenu avec le vôtre.
Pour effectuer une véritable fusion ligne par ligne de deux versions d'un fichier, utilisez `git merge-file` :

```shell
git show otherbranch:path/to/file > /tmp/theirs       # their version
git show $(git merge-base HEAD otherbranch):path/to/file > /tmp/base   # common ancestor
git merge-file path/to/file /tmp/base /tmp/theirs     # merges into path/to/file, marks conflicts
```

<br/>

## Conflits

### 1. Résoudre les conflits

- Identifiez les fichiers en conflit :

```shell
git status
```

* **Conflits de contenu (`UU`, etc.)** : ouvrez le fichier, résolvez les conflits signalés par les marqueurs `<<<<<<< ======= >>>>>>>`, puis :

```shell
git add path
```

* **Conserver une seule version** (choisissez la nôtre ou la leur) :

```shell
git checkout --ours  path   # keep our version (rebase source)
git checkout --theirs path  # keep their version (rebase target)
git add path
```

* **Supprimer le fichier (par ex. en cas de conflit `DU` entre suppression et modification)** :

```shell
git rm -- path
# if the file is already gone locally:
git rm --cached -- path
git add -u
```

### 2. Finaliser un rebasage ou une fusion

```shell
git rebase --continue   # repeat until it finishes
git push origin branch2
```

ou
```shell
git commit -m "merge branch1 into branch2"
git push origin branch2
```

<br/>


### Codes d'état des fichiers non fusionnés

* `DD` supprimé des deux côtés
* `AU` ajouté de notre côté
* `UD` supprimé de leur côté
* `UA` ajouté de leur côté
* `DU` supprimé de notre côté *(il faut souvent choisir de le conserver ou de le supprimer ; utilisez `git rm` pour le supprimer)*
* `AA` ajouté des deux côtés
* `UU` modifié des deux côtés

[Retour au sommaire](#contents)

<br/>

## Comment répartir plusieurs modifications entre des PR distinctes

Créez chaque pull request (PR) à partir de la même branche de base, généralement `origin/main`. Sélectionnez
un commit s'il contient exactement la modification souhaitée. Sélectionnez des fichiers si la modification
s'étend sur plusieurs commits ou si un commit inclut des fichiers sans rapport avec elle.

Placez-vous à la racine du dépôt. Un arbre de travail distinct vous permet de laisser votre arbre de travail
d'origine sur `dev`. Les exemples utilisent des modifications validées sur votre branche locale `dev`.
Vous n'avez donc pas besoin de pousser cette branche au préalable.

```shell
git fetch origin
git log --oneline origin/main..dev --
git diff --name-status origin/main...dev --
original_repo=$(pwd)
git worktree add --detach ../pr-work origin/main
cd ../pr-work
```

### 1. Sélectionner un commit précis

Remplacez `abc1234` par l'identifiant du commit indiqué dans l'historique. Le cherry-pick applique à la
nouvelle branche les modifications introduites par ce commit. Pour plusieurs commits liés, indiquez leurs
identifiants dans l'ordre, du plus ancien au plus récent.

```shell
git switch --no-track -c pr-fix origin/main
git cherry-pick abc1234
git diff origin/main
git push -u origin pr-fix
```

### 2. Sélectionner des fichiers précis

Remplacez les chemins donnés en exemple par ceux des fichiers souhaités. Git restaure les fichiers dans
leur intégralité tels qu'ils sont dans `dev`, y compris les éventuelles suppressions. Examinez les différences
indexées pour repérer les modifications sans rapport avec la PR ou les modifications plus récentes sur `main`
que la restauration des fichiers annulerait.

```shell
git switch --no-track -c pr-files origin/main
git restore --source=dev --staged --worktree -- path/to/file1 path/to/file2
git diff --cached
git commit -m "Describe the selected changes"
git push -u origin pr-files
```

Si un fichier contient des modifications sans rapport avec la PR, remplacez la ligne `git restore` ci-dessus
par sa forme interactive. Répondez `y` pour inclure un bloc ou `n` pour l'ignorer. Poursuivez ensuite avec
`git diff --cached`.

```shell
git restore -p --source=dev --staged --worktree -- path/to/file
```

Après chaque push, ouvrez une PR sur GitHub en choisissant `main` comme branche de base et la branche que
vous venez de pousser comme branche de comparaison. Répétez l'une des deux procédures en utilisant un nouveau
nom de branche pour chaque PR. Si une PR dépend d'une autre, attendez que cette dernière soit fusionnée,
puis exécutez `git fetch origin` avant de créer la branche dépendante.

Une fois l'opération terminée, revenez à l'arbre de travail d'origine et supprimez l'arbre supplémentaire.

```shell
cd "$original_repo"
git worktree remove ../pr-work
```

<br/>

## Modifier une pull request ou une merge request existante

Une pull request (PR) GitHub ou une merge request (MR) GitLab issue d'un **fork** suit une **branche source
de ce fork** et propose de la fusionner dans une **branche cible du dépôt d'origine** (souvent `main`). Un
fork est un dépôt distinct qui contient lui aussi des branches. Pour mettre à jour automatiquement une
demande ouverte, ajoutez des commits à la même branche du même fork, soit dans le navigateur, soit en les
poussant depuis un clone local. Il est inutile de créer une autre demande.

### Mettre à jour le code dans le navigateur

Vous n'avez pas besoin de cloner le fork. Vous devez toutefois avoir l'autorisation de modifier sa branche
source. L'auteur peut modifier son propre fork, et les mainteneurs peuvent y contribuer si l'auteur active
**Allow edits from maintainers** sur GitHub ou **Allow contributions from members** sur GitLab.

1. Ouvrez la PR ou la MR existante et identifiez son **fork source et sa branche source**.
2. Ouvrez ce fork dans le navigateur et sélectionnez la branche source, par exemple `my-feature`.
3. Ouvrez le fichier et utilisez l'éditeur web. Pour modifier plusieurs fichiers, utilisez l'éditeur web
   de GitHub ou le Web IDE de GitLab.
4. Examinez les modifications et validez-les directement sur la **branche source existante**. Si plusieurs
   options vous sont proposées, sélectionnez cette branche au lieu de créer une branche ou une demande.

La PR ou la MR existante inclut automatiquement ces commits. Examinez les différences mises à jour et les
résultats des vérifications sur la page de la demande.

Si vous avez l'autorisation de modifier la branche source, vous pouvez aussi appliquer directement dans la PR
ou la MR les modifications suggérées dans les commentaires de revue de code. L'application d'une suggestion
crée un commit sur cette branche. Les relecteurs qui n'ont pas cette autorisation peuvent suggérer des
modifications que l'auteur ou un mainteneur autorisé pourra appliquer.

### Mettre à jour le code depuis un clone local

#### 1) Identifier le fork et sa branche source

Repérez le fork et la branche sources sur la page de la demande, par exemple `your-user/repository` et
`my-feature`. Vous devez disposer d'un accès en écriture à la branche source de ce fork. Créer un autre fork
ou pousser les modifications vers une autre branche ne mettra pas à jour la demande existante.

Dans votre clone local, vérifiez vers quel dépôt pointe chaque référence distante :

```shell
git remote -v
```

Les commandes ci-dessous utilisent un dépôt distant nommé `fork` qui correspond au fork source de la demande.
Si ce fork est déjà votre `origin`, remplacez partout `fork` par `origin`. Si aucun dépôt distant configuré
ne correspond à ce fork, ajoutez-en un à l'aide de son URL de clonage SSH ou HTTPS fournie par GitHub ou GitLab :

```shell
git remote add fork <fork-clone-url>
```

#### 2) Basculer sur la branche source du fork

Commencez avec un arbre de travail propre. Avant de changer de branche, validez ou remisez (stash) toute
modification sans rapport avec la demande.

```shell
git status
git fetch fork
git switch my-feature
# If the branch does not exist locally, use this instead:
# git switch --track fork/my-feature
git pull --ff-only fork my-feature
```

Si le pull signale que les branches ont divergé, réconciliez les historiques local et distant avant de poursuivre.

#### 3) Modifier les fichiers, examiner les modifications, les valider et les pousser vers le fork

Effectuez les modifications demandées et lancez les vérifications pertinentes, puis :

```shell
git diff
git add path/to/file path/to/another-file
git diff --cached
git commit -m "Address review feedback"
git push fork HEAD:my-feature
```

`HEAD:my-feature` pousse votre commit courant vers la branche source existante du fork. La PR ou la MR du dépôt
d'origine inclut désormais les nouveaux commits. Examinez les différences mises à jour et les résultats des
vérifications sur la page de la demande.

#### 4) Mettre à jour le titre ou la description si nécessaire

Ouvrez la demande existante sur GitHub ou GitLab et modifiez son titre ou sa description. Ces modifications
ne nécessitent aucun commit Git. Si le périmètre de la demande a changé, décrivez la modification finale
pour que les relecteurs puissent la comprendre.

#### Si vous avez modifié des commits existants ou rebasé la branche source

Modifier ou rebaser des commits déjà poussés réécrit leur historique. Coordonnez-vous avec les personnes
qui partagent cette branche, puis utilisez `git push --force-with-lease fork HEAD:my-feature` pour mettre à
jour la même demande. Si la vérification du bail (lease) entraîne le rejet du push, récupérez et examinez
les modifications distantes avant de réessayer. Les règles de protection de la branche peuvent interdire
les push forcés. L'ajout d'un nouveau commit évite de réécrire l'historique.

Une fois la demande fusionnée, soumettez les modifications ultérieures dans une nouvelle branche et une
nouvelle PR ou MR.

[Retour au sommaire](#contents)

<br/>

## Historique

### Afficher les commits et les différences pour un fichier précis

```shell
git log -p -- path/to/file
```

### Historique compact, à raison d'une ligne par commit
```shell
git log --follow --date=short --pretty=format:"%h %ad %an %s" -- path/to/file
```

### Supprimer tout l'historique d'un dépôt :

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

## Annuler les modifications du dernier commit ou supprimer ce commit

Il existe deux façons très différentes d'« annuler » le dernier commit. Choisissez la méthode selon que le
commit a déjà été poussé ou non.

#### Commit déjà poussé → `git revert` (méthode sûre qui préserve l'historique)

`git revert` conserve le commit et crée un **nouveau** commit qui annule les modifications du précédent.
L'historique est préservé et aucun push forcé n'est nécessaire. C'est donc la méthode à privilégier pour une
branche partagée ou déjà poussée.

```shell
git revert HEAD          # opens an editor for the revert message
git revert --no-edit HEAD   # reuse the default message, no editor
git push
```

Pour annuler le commit d'annulation lui-même, appliquez-lui à son tour `git revert HEAD` ou, tant qu'il
est encore local, supprimez-le à l'aide des commandes reset ci-dessous.

#### Commit uniquement local → `git reset` (réécrit l'historique)

Si le commit n'a **pas** été poussé, faites reculer le pointeur de la branche d'un commit. Le sort des
modifications dépend de l'option choisie :

```shell
git reset --soft  HEAD~1   # undo the commit, keep changes staged
git reset --mixed HEAD~1   # undo the commit, keep changes in the working tree (default)
git reset --hard  HEAD~1   # undo the commit AND discard the changes
```

> ⚠️ `--hard` supprime définitivement de l'arbre de travail les modifications issues de ce commit. Exécutez
> d'abord `git status` (et, en cas de doute, `git stash`).

Cas courant : pour conserver votre travail tout en refaisant le commit, exécutez `git reset --soft HEAD~1`,
puis indexez et validez à nouveau les modifications selon vos besoins.

Corriger uniquement le message ou ajouter des fichiers oubliés au dernier commit sans réinitialiser la branche :

```shell
git commit --amend            # edit message and/or fold in staged changes
git commit --amend --no-edit  # keep the message, just add the staged changes
```

#### Si le commit a déjà été poussé

Réinitialiser la branche pour annuler un commit déjà poussé réécrit l'historique. Le push ne peut donc pas
s'effectuer en avance rapide (fast-forward) et doit être forcé. Privilégiez `--force-with-lease`, qui refuse
le push si quelqu'un d'autre a poussé des modifications entre-temps :

```shell
git reset --hard HEAD~1
git push --force-with-lease
```

> ⚠️ N'effectuez cette opération que sur une branche que vous contrôlez. Réécrire un historique partagé
> perturbe le fonctionnement des autres clones. Sur une branche partagée, utilisez plutôt `git revert`.

#### Récupérer un commit supprimé par erreur

`reset` ne supprime pas immédiatement les commits. L'ancienne pointe de la branche reste dans le reflog
pendant un certain temps :

```shell
git reflog                 # find the SHA of the lost commit
git reset --hard <sha>     # or: git cherry-pick <sha>
```

[Retour au sommaire](#contents)

<br/>

## Publier une version immuable et déplacer son tag de version majeure

Utilisez deux tags pour une action GitHub versionnée ou tout autre projet :

* `v1.0.1` est le tag immuable de la version publiée. Ne le déplacez jamais et ne le réutilisez jamais.
* `v1` est un tag de compatibilité mobile. Les utilisateurs qui spécifient `uses: owner/repository@v1`
  reçoivent la dernière version `v1.x.x` compatible.

La version publiée sur GitHub doit rester associée à `v1.0.1`. Seul le tag `v1` se déplace. Il n'existe pas
de publication GitHub mobile distincte.

#### 1) Publier la version sur GitHub

Sur la page GitHub du dépôt :

1. Ouvrez **Releases** et sélectionnez **Draft a new release**.
2. Créez ou sélectionnez le tag `v1.0.1`.
3. Ajoutez le titre, les notes de version et les éventuels fichiers associés.


#### 2) Créer ou mettre à jour le tag de version majeure

Définissez le tag de version immuable et le tag mobile de version majeure :

```shell
version=v1.0.1
major=v1
```

Attendez que la version `v1.0.1` soit publiée sur GitHub avant de faire pointer `v1` vers celle-ci. Lors de
la première publication, cette opération crée `v1`. À chaque publication ultérieure (`v1.0.2`, `v1.1.2`, etc.),
la même commande fait pointer `v1` vers le tag immuable le plus récent. Récupérez le tag que GitHub vient de
créer, faites pointer le tag local `v1` vers le commit référencé par `$version`, puis forcez la mise à jour
de ce seul tag sur GitHub :

```shell
git fetch origin tag "$version"
git tag -f "$major" "$version^{}"
git push --force origin "refs/tags/$major"
```

Le suffixe `^{}` déréférence le tag de version afin que `v1` pointe directement vers le commit de la version
publiée. Le forçage est nécessaire, car le déplacement d'un tag ne constitue pas une mise à jour en avance
rapide (il est sans conséquence la première fois, lorsque `v1` n'existe pas encore). Protégez les tags
immuables tels que `v*.*.*` à l'aide d'un ensemble de règles GitHub applicables aux tags, tout en autorisant
le déplacement des tags de version majeure prévus à cet effet.

<br/>

## Mettre à jour un tag ou une version publiée (réécrire un tag existant)

**Utilisez les variables suivantes**

* `tag` : nom du tag GitHub (par ex. `v1.2.3`)
* `btag` : nom de la branche temporaire créée à partir du tag
* `rtag` : chemin complet de la référence du tag (`refs/tags/<tag>`), utilisé pour la suppression à distance

Exemple : `tag=v1.2.3`

```shell
btag="b$tag"
rtag="refs/tags/$tag"
```

#### 1) Créer une branche temporaire à partir du tag existant et basculer sur celle-ci

```shell
git fetch origin --tags
git switch -c "$btag" "$tag"
```

#### 2) Effectuer les modifications, les valider et pousser la branche temporaire

```shell
git commit -am "Fixes for $tag"
git push -u origin "$btag"
```

#### 3) Supprimer le tag local pointant vers l'ancien commit et le recréer localement sur le nouveau HEAD

(Vous êtes déjà sur `$btag`, donc il est inutile d'exécuter à nouveau `git switch "$btag"`.)

```shell
git tag -d "$tag"
git tag "$tag"
```

#### 4) Remplacer le tag distant pour qu'il pointe vers le nouveau commit

Supprimez d'abord l'ancien tag distant, puis poussez le nouveau.
Forcez explicitement la mise à jour du tag distant, car les tags sont immuables par convention et de nombreux
serveurs rejettent les mises à jour de tags qui ne s'effectuent pas en avance rapide, sauf si elles sont forcées.

```shell
git push origin ":$rtag"
git push --force origin "$rtag"
```

#### 5) Mettre à jour la version publiée sur GitHub (et les fichiers associés) si nécessaire
* Si vous avez téléversé des fichiers associés à la version (binaires, archives .tar.gz personnalisées, etc.) :
   mettez à jour la publication existante en supprimant les anciens fichiers et en téléversant les nouveaux
   (ou supprimez et recréez la publication).
   Le déplacement du tag ne remplace pas les fichiers téléversés.
* Si vous utilisez uniquement les archives du code source générées par GitHub (« Source code (tar.gz/zip) ») :
  vous pouvez généralement laisser la publication telle quelle. Elle restera associée à $tag et les archives
  générées refléteront la mise à jour du tag (un bref délai est possible en raison de la mise en cache).
* Si les notes de version ou le journal des modifications doivent être mis à jour :
  modifiez les notes de version existantes ou supprimez et recréez la publication associée à $tag.

#### 6) Nettoyage : supprimer la branche temporaire (distante et locale)

```shell
git push origin --delete "$btag"
git switch main
git branch -D "$btag"
```

[Retour au sommaire](#contents)

<br/>

## Jetons d'accès personnels (Personal Access Tokens)

Un **jeton d'accès personnel (PAT)** est un moyen d'authentification associé à **votre compte personnel**,
et non à un dépôt. Vous le créez toujours à l'emplacement suivant :

```
Personal Settings > Developer Settings > Personal access tokens
```

Deux points essentiels qui prêtent facilement à confusion :

* Le jeton **hérite des autorisations du compte qui le crée**. Pour agir sur un dépôt (déclencher ses
  workflows, pousser des modifications, récupérer des images privées), ce compte doit disposer des droits
  correspondants sur **ce** dépôt.
* GitHub n'affiche la valeur du jeton **qu'une seule fois**, lors de sa création. Vous ne pouvez pas la
  consulter ultérieurement, que ce soit dans vos paramètres ou dans un secret où vous l'avez collée. Si
  vous la perdez, régénérez le jeton.

Sur la même page, vous pouvez régénérer un jeton existant (`regenerate`) pour obtenir une nouvelle valeur
ou modifier les étendues d'un jeton classique sans changer sa valeur. Définissez toujours une date
d'expiration personnalisée.

### De quelle étendue ou autorisation ai-je besoin ?

Choisissez la ligne en fonction de ce que le jeton doit **faire**, et non du dépôt dans lequel il est stocké :

| Objectif                                             | Étendue classique      | Autorisation granulaire        |
|------------------------------------------------------|------------------------|--------------------------------|
| **Déclencher** le workflow d'un autre dépôt (API)     | `repo` / `public_repo` | **Actions → Read and write**   |
| Ajouter ou modifier des fichiers `.github/workflows/*` | `workflow`             | **Workflows → Read and write** |
| Récupérer des images de conteneurs privées            | `read:packages`        | **Packages → Read**            |

> ⚠️ Erreur fréquente : l'étendue `workflow` sert **uniquement** à valider des fichiers de workflow. Elle
> ne permet **pas** de *déclencher* une exécution. Pour émettre un événement `workflow_dispatch` ou
> `repository_dispatch`, il vous faut l'étendue `repo` (`public_repo` pour les dépôts publics) avec un jeton
> classique ou l'autorisation **Actions: Read and write** avec un jeton à autorisations granulaires.

### Liens directs

* Jeton à autorisations granulaires : <https://github.com/settings/personal-access-tokens/new>
  → Propriétaire `gemc`, dépôt par ex. `gemc/clas12-systems`, autorisation **Actions: Read and write**
* Jeton classique : <https://github.com/settings/tokens/new>
  → Étendue : ✅ `repo` (inclut `public_repo`) ; ajoutez `read:packages` pour les images privées

Un jeton utilisé par un outil local (et non par un workflow) doit être enregistré dans un fichier lu par
cet outil, généralement dans le répertoire personnel, par exemple `.bob`.

<br/>

## Secrets

Un **secret GitHub Actions** est une variable chiffrée stockée dans les paramètres d'un dépôt. Les workflows
de ce dépôt y accèdent à l'exécution via {% raw %}`${{ secrets.SECRET_NAME }}`{% endraw %}.
Sa valeur n'apparaît jamais dans les journaux ni aux yeux des personnes qui consultent le dépôt.

Distinguez bien ces deux éléments, qui sont stockés à des emplacements différents :

* **Le jeton** (la chaîne `ghp_…` ou `github_pat_…`) est créé dans **votre compte personnel** (voir ci-dessus).
* **Le secret** est une *copie* de cette chaîne, stockée dans le dépôt **dont le workflow l'utilisera**,
  c'est-à-dire le dépôt à l'origine du déclenchement, et **non** celui dont le workflow est déclenché.

### Comment créer et stocker le secret

1. **Générez le jeton** dans votre **compte personnel** (Developer settings) en choisissant l'étendue ou
   l'autorisation adaptée au dépôt **cible** sur lequel le workflow doit agir (voir le tableau ci-dessus).
   Le compte doit disposer d'un accès en écriture à ce dépôt cible.

2. **Copiez la valeur du jeton** affichée à l'écran (visible une seule fois).

3. **Ajoutez le secret au dépôt dont le workflow l'utilise**
   - Dans ce dépôt, accédez à **Settings → Secrets and variables → Actions**
     (par ex. <https://github.com/gemc/pygemc/settings/secrets/actions>)
   - Cliquez sur **New repository secret**
   - Nom : par ex. `GEMC_SRC_PAT` (doit correspondre au nom référencé dans le fichier YAML du workflow)
   - Valeur : collez le jeton
   - Cliquez sur **Add secret**

<br/>

## Déclencher un workflow dans un autre dépôt

Le jeton intégré `GITHUB_TOKEN` **ne peut pas** lancer de workflows dans un autre dépôt. Le déclenchement
d'un workflow depuis un autre dépôt repose donc sur un PAT stocké sous forme de secret. Le workflow du
**dépôt A** appelle l'API GitHub pour déclencher le workflow du **dépôt B**.

Trois éléments sont nécessaires :

1. **Un PAT** appartenant à un compte disposant d'un **accès en écriture au dépôt B** et autorisant le
   déclenchement d'actions (étendue `repo` pour un jeton classique ou autorisation granulaire
   **Actions: Read and write** sur B). Voir le tableau de la section sur les jetons ci-dessus.
2. **Le secret** contenant ce PAT, stocké dans le **dépôt A** (à l'origine du déclenchement).
3. **Un déclencheur utilisable via l'API dans le workflow du dépôt B** — ajoutez `workflow_dispatch:`
   (avec éventuellement `inputs:`) au bloc `on:` du workflow cible, faute de quoi l'appel à l'API
   renverra `404`/`422`.

### L'appel de déclenchement (dans le workflow du dépôt A)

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

Les clés de `inputs` doivent correspondre aux paramètres `inputs:` déclarés sous `workflow_dispatch:` dans
le workflow du dépôt B.

### Sécurité : protéger les déclenchements en chaîne via `workflow_run`

Un workflow configuré avec `on: workflow_run` s'exécute **avec des privilèges élevés** (il a accès aux secrets
et aux PAT) et se déclenche également pour les événements liés aux PR issues de forks. Il faut donc soumettre
l'exécution du job à une condition. Sinon, une PR issue d'un fork pourrait atteindre l'étape privilégiée et
y faire récupérer du code via `workflow_run.head_sha`. C'est aussi pourquoi CodeQL signale la « récupération
de code non fiable dans un contexte privilégié ».

**Le champ à vérifier dépend de la position dans la chaîne** — c'est une source fréquente de confusion :

* **1er maillon** — le workflow surveillé est déclenché *directement* par `push` ou `pull_request` (par ex.
  `Deploy` s'exécute avec `on: workflow_run` à la suite de `Test`). `github.event.workflow_run.event`
  correspond à l'événement d'origine. Utilisez donc la condition `event == 'push'`.

  {% raw %}
  ```yaml
      if: >-
        ${{
          github.event.workflow_run.conclusion == 'success' &&
          github.event.workflow_run.event == 'push'
        }}
  ```
  {% endraw %}

* **2e maillon** — le workflow surveillé est *lui-même* déclenché par `workflow_run` (par ex. un job qui
  s'exécute après `Deploy`, lequel utilise déjà `on: workflow_run`). Ici, `workflow_run.event` vaut
  **toujours `workflow_run`**, jamais `push`. La condition `event == 'push'` empêche systématiquement
  l'exécution du job, tandis que `event == 'workflow_run'` est toujours vraie (aucune protection).
  Vérifiez plutôt le dépôt source. Les champs `head_*` transmettent les informations sur la source
  d'origine tout au long de la chaîne :

  {% raw %}
  ```yaml
      if: >-
        ${{
          github.event.workflow_run.conclusion == 'success' &&
          github.event.workflow_run.head_repository.full_name == github.repository
        }}
  ```
  {% endraw %}

  La condition `head_repository.full_name == github.repository` est vraie pour les push effectués dans le
  même dépôt et fausse pour les chaînes déclenchées par des PR issues de forks. Elle offre donc précisément
  la protection recherchée contre la récupération de code non fiable.

### Exemples dans ce projet

| Source du déclenchement (dépôt A) | Nom du secret (dans A) | Cible (dépôt B)       | Droits requis pour le jeton (sur B) |
|-----------------------------------|------------------------|-----------------------|-------------------------------------|
| `gemc/pygemc`                     | `GEMC_SRC_PAT`         | `gemc/src`            | Déclencher des actions sur src |
| `gemc/src`                        | `CLAS12_SYSTEMS_PAT`   | `gemc/clas12-systems` | Déclencher des actions sur clas12-systems |

[Retour au sommaire](#contents)
