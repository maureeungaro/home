---
layout: default
title: "Using Git"
permalink: /mynotes/git.html
lang: it
human_reviewed: false
---

{% include directory.html data=site.data.mynotes columns=5 section_breaks=2 %}



# Usare Git
<hr style="height:4px;border:0;background:#4a90e2;">

## Indice

- **Configurazione** · [Cloni shallow][clone] · [Git LFS](#git-lfs-large-file-storage)
- **Branch** · [Gestire i branch](#branches) · [Copiare file tra branch][files]
  · [Risolvere i conflitti](#conflicts)
- **Pull request** · [Suddividere le modifiche in PR separate][split] · [Aggiornare una PR o una merge request][update]
- **Cronologia** · [Visualizzare o riscrivere la cronologia](#history) · [Annullare un commit](#revert-or-undo-the-last-commit)
- **Release** · [Pubblicare una release immutabile][publish] · [Sostituire un tag esistente][replace]
- **GitHub Actions** · [Token di accesso personali](#tokens-personal-access-tokens) · [Secret](#secrets)
  · [Attivare un workflow in un altro repository](#triggering-a-workflow-in-another-repository)

[clone]: #clone-one-branch-or-tag-wo-history-with-submodules-wo-their-history-shallow
[files]: #take-specific-files-from-another-branch-not-a-full-merge
[split]: #how-to-split-several-changes-and-make-different-prs
[update]: #modify-an-existing-pull-request-or-merge-request
[publish]: #publish-an-immutable-release-and-move-its-major-version-tag
[replace]: #update-a-tag--release-rewrite-an-existing-tag

<br/>

## Clonare un singolo branch o tag senza cronologia, inclusi i sottomoduli senza cronologia (shallow)

```shell
git clone -b v1.2.3 --recurse-submodules --shallow-submodules --depth 1 [repo]
```

<br/>

## Git LFS (Large File Storage)

Installa Git LFS, poi inizializzalo una sola volta per il tuo account utente:

```shell
# macOS
brew install git-lfs

# Ubuntu/Debian
sudo apt install git-lfs

git lfs install
```

Abilita Git LFS in un repository e seleziona i tipi di file da archiviare tramite LFS:

```shell
cd path/to/repository
git lfs track "*.zip"       # use a pattern or a specific file path
git add .gitattributes      # commit the tracking rules
git add path/to/archive.zip
git commit -m "Track ZIP files with Git LFS"
git push
```

Esegui `git lfs ls-files` per elencare i file tracciati. Una regola di tracciamento basata su un pattern
si applica solo ai file aggiunti successivamente. Per trasferire in LFS i file già inclusi in commit Git
senza LFS, occorre usare `git lfs migrate`, che riscrive la cronologia del repository.

[Torna all'indice](#contents)

<br/>

## Branch

Crea un nuovo branch e passa a quel branch:

```shell
git checkout -b branchname
```

Passa a un branch esistente:

```shell
git checkout branchname
```

Integra le modifiche di branch1 in branch2 (uno dei due può essere main). Usa `rebase` per mantenere una
cronologia lineare. In alternativa, puoi usare `merge` per conservare la cronologia di entrambi i branch.
```shell
git checkout branch2
git merge/rebase branch1
```

Invia un branch al repository remoto:

```shell
git push -u origin branchname
```

Elimina un branch remoto:

```shell
git push origin --delete branchname
```

Elenca tutti i branch remoti:

- `git branch -r`: elenca tutti i branch remoti
- `git branch -a`: elenca tutti i branch (locali e remoti)
- `git branch -vv`: elenca tutti i branch con il rispettivo ultimo commit
- `git branch --merged`: elenca i branch già integrati nel branch corrente
- `git branch --no-merged`: elenca i branch non ancora integrati nel branch corrente

<br/>

## Prelevare file specifici da un altro branch (senza eseguire un merge completo)

Se ti servono solo uno o pochi file da un altro branch (o da un commit o tag), evita di eseguire il merge
dell'intero branch e copia nel working tree corrente solo i file corrispondenti ai percorsi desiderati.

> ⚠️ Questi comandi **sovrascrivono** la copia locale dei file nei percorsi elencati. Eventuali modifiche
> non ancora incluse in un commit andranno perse. In caso di dubbi, esegui prima `git status`.

#### Visualizzare prima le differenze

```shell
git diff main..otherbranch -- path/to/file        # what would change in that file
git show otherbranch:path/to/file                 # print the file as it is on otherbranch
```

#### Copiare i file (sostituendo la versione locale)

```shell
# Modern (recommended). --source can be a branch, tag, or commit SHA.
git restore --source=otherbranch --staged --worktree -- path/to/file [more/files...]

# Classic equivalent (also stages the result):
git checkout otherbranch -- path/to/file [more/files...]
```

`git checkout <branch> -- <path>` aggiorna sia il working tree sia l'indice (le modifiche sono già in staging).
`git restore --source=<ref> -- <path>` aggiorna per impostazione predefinita solo il working tree. Aggiungi
`--staged` (come sopra) per aggiornare anche l'indice. Poi esegui il commit come di consueto:

```shell
git add path/to/file        # only needed if the file is not already staged
git commit -m "Bring path/to/file from otherbranch"
```

#### Prelevare solo alcune modifiche all'interno di un file (in modalità interattiva, hunk per hunk)

È l'operazione che più si avvicina al merge di un singolo file: scegli quali blocchi di modifiche (hunk) includere.

```shell
git restore -p --source=otherbranch -- path/to/file   # or: git checkout -p otherbranch -- path/to/file
```

#### Eseguire un vero merge a tre vie di un singolo file

`checkout`/`restore` *sostituiscono* il file senza integrarne il contenuto con quello della tua versione.
Per eseguire un vero merge riga per riga tra due versioni di un singolo file, usa `git merge-file`:

```shell
git show otherbranch:path/to/file > /tmp/theirs       # their version
git show $(git merge-base HEAD otherbranch):path/to/file > /tmp/base   # common ancestor
git merge-file path/to/file /tmp/base /tmp/theirs     # merges into path/to/file, marks conflicts
```

<br/>

## Conflitti

### 1. Risolvere i conflitti

- Controlla quali file presentano conflitti:

```shell
git status
```

* **Conflitti di testo (`UU`, ecc.)**: apri il file e risolvi i conflitti contrassegnati da `<<<<<<< ======= >>>>>>>`, poi:

```shell
git add path
```

* **Mantieni una sola versione** (scegli ours o theirs):

```shell
git checkout --ours  path   # keep our version (rebase source)
git checkout --theirs path  # keep their version (rebase target)
git add path
```

* **Se vuoi eliminare il file (ad es. conflitto `DU` tra eliminazione e modifica)**:

```shell
git rm -- path
# if the file is already gone locally:
git rm --cached -- path
git add -u
```

### 2. Completare un rebase o un merge

```shell
git rebase --continue   # repeat until it finishes
git push origin branch2
```

oppure
```shell
git commit -m "merge branch1 into branch2"
git push origin branch2
```

<br/>


### Codici di stato dei file con conflitti irrisolti

* `DD` eliminato da entrambi
* `AU` aggiunto da noi
* `UD` eliminato da loro
* `UA` aggiunto da loro
* `DU` eliminato da noi *(spesso occorre decidere se conservarlo o eliminarlo. Usa `git rm` per eliminarlo)*
* `AA` aggiunto da entrambi
* `UU` modificato da entrambi

[Torna all'indice](#contents)

<br/>

## Come suddividere più modifiche in PR separate

Crea ogni pull request (PR) a partire dallo stesso branch di base, di solito `origin/main`. Scegli un commit
se contiene esattamente la modifica desiderata. Scegli i file se la modifica è distribuita su più commit o
se un commit include file non pertinenti.

Parti dalla directory radice del repository. Un worktree separato ti permette di mantenere il checkout
originale su `dev`. Gli esempi usano modifiche già incluse nei commit del branch locale `dev`, quindi non
è necessario eseguire prima il push di quel branch.

```shell
git fetch origin
git log --oneline origin/main..dev --
git diff --name-status origin/main...dev --
original_repo=$(pwd)
git worktree add --detach ../pr-work origin/main
cd ../pr-work
```

### 1. Scegliere un commit specifico

Sostituisci `abc1234` con l'ID del commit riportato nel log. Il cherry-pick applica al nuovo branch le
modifiche introdotte da quel commit. Per applicare più commit correlati, elencane gli ID in ordine
cronologico, dal meno recente al più recente.

```shell
git switch --no-track -c pr-fix origin/main
git cherry-pick abc1234
git diff origin/main
git push -u origin pr-fix
```

### 2. Scegliere file specifici

Sostituisci i percorsi di esempio con quelli dei file desiderati. Git ripristina le versioni complete dei
file presenti in `dev`, applicando anche eventuali eliminazioni. Esamina il diff delle modifiche in staging
per individuare modifiche non pertinenti o interventi più recenti su `main` che il ripristino annullerebbe.

```shell
git switch --no-track -c pr-files origin/main
git restore --source=dev --staged --worktree -- path/to/file1 path/to/file2
git diff --cached
git commit -m "Describe the selected changes"
git push -u origin pr-files
```

Se un file contiene modifiche non pertinenti, sostituisci la riga `git restore` qui sopra con la forma
interattiva. Rispondi `y` per includere un hunk o `n` per saltarlo. Poi prosegui con `git diff --cached`.

```shell
git restore -p --source=dev --staged --worktree -- path/to/file
```

Dopo ogni push, apri una PR su GitHub con `main` come branch di base e il branch appena inviato come branch
di confronto. Ripeti una delle due procedure usando un nome di branch diverso per ogni PR. Se una PR dipende
da un'altra, attendi che venga completato il merge della prima ed esegui `git fetch origin` prima di creare
il branch della PR dipendente.

Al termine, torna al checkout originale e rimuovi il worktree aggiuntivo.

```shell
cd "$original_repo"
git worktree remove ../pr-work
```

<br/>

## Modificare una pull request o una merge request esistente

Una pull request (PR) di GitHub o una merge request (MR) di GitLab proveniente da un **fork** segue le
modifiche di un **branch sorgente di quel fork** e ne propone l'integrazione in un **branch di destinazione
del repository originale** (spesso `main`). Un fork è un repository separato e contiene a sua volta dei
branch. Per aggiornare automaticamente una richiesta aperta, aggiungi commit allo stesso branch dello stesso
fork, dal browser oppure tramite push da un clone locale. Non occorre creare un'altra richiesta.

### Aggiornare il codice nel browser

Non è necessario clonare il fork. Occorre comunque disporre dei permessi per aggiornare il branch sorgente.
L'autore può modificare il proprio fork e i maintainer possono contribuire se l'autore abilita
**Allow edits from maintainers** su GitHub o **Allow contributions from members** su GitLab.

1. Apri la PR o la MR esistente e identifica il **fork sorgente e il branch sorgente**.
2. Apri il fork nel browser e seleziona il branch sorgente, ad esempio `my-feature`.
3. Apri il file e usa l'editor web. Per modificare più file, usa l'editor web di GitHub o l'IDE web
   di GitLab.
4. Esamina le modifiche ed esegui il commit direttamente sul **branch sorgente esistente**. Se puoi
   scegliere, seleziona quel branch invece di creare un nuovo branch o una nuova richiesta.

La PR o la MR esistente include automaticamente questi commit. Esamina il diff aggiornato e i risultati
dei controlli nella pagina della richiesta.

Se hai il permesso di aggiornare il branch sorgente, puoi anche applicare direttamente nella PR o nella MR
le modifiche suggerite nei commenti di revisione. L'applicazione di un suggerimento crea un commit su quel
branch. I revisori privi di tale permesso possono suggerire modifiche che l'autore o un maintainer
autorizzato potrà applicare.

### Aggiornare il codice da un clone locale

#### 1) Identificare il fork e il relativo branch sorgente

Individua il fork e il branch sorgente nella pagina della richiesta, ad esempio `your-user/repository` e
`my-feature`. Devi avere accesso in scrittura al branch sorgente di quel fork. Creare un altro fork o
eseguire il push su un branch diverso non aggiorna la richiesta esistente.

Nel clone locale, controlla a quale repository punta ciascun remote:

```shell
git remote -v
```

I comandi seguenti usano un remote chiamato `fork` che punta al fork sorgente della richiesta. Se quel fork
corrisponde già a `origin`, sostituisci ovunque `fork` con `origin`. Se nessun remote punta a quel fork,
aggiungine uno usando l'URL SSH o HTTPS fornito da GitHub o GitLab per clonare il fork:

```shell
git remote add fork <fork-clone-url>
```

#### 2) Passare al branch sorgente del fork

Parti da un working tree pulito. Prima di cambiare branch, esegui il commit delle eventuali modifiche
non pertinenti oppure salvale temporaneamente nello stash.

```shell
git status
git fetch fork
git switch my-feature
# If the branch does not exist locally, use this instead:
# git switch --track fork/my-feature
git pull --ff-only fork my-feature
```

Se il pull segnala che i branch sono divergenti, riconcilia i commit locali e remoti prima di proseguire.

#### 3) Modificare i file, esaminare le modifiche, eseguire il commit e il push sul fork

Apporta le modifiche richieste ed esegui i controlli pertinenti, poi:

```shell
git diff
git add path/to/file path/to/another-file
git diff --cached
git commit -m "Address review feedback"
git push fork HEAD:my-feature
```

`HEAD:my-feature` invia il commit corrente al branch sorgente esistente del fork. La PR o la MR del
repository originale ora include i nuovi commit. Esamina il diff aggiornato e i risultati dei controlli
nella pagina della richiesta.

#### 4) Aggiornare il titolo o la descrizione se necessario

Apri la richiesta esistente su GitHub o GitLab e modificane il titolo o la descrizione. Queste modifiche
non richiedono un commit Git. Se l'ambito della richiesta è cambiato, descrivi la modifica finale in modo
che i revisori possano comprenderla.

#### Se hai modificato i commit con amend o eseguito il rebase del branch sorgente

Le operazioni di amend e rebase sui commit già inviati ne riscrivono la cronologia. Coordinati con chi
condivide il branch, poi usa `git push --force-with-lease fork HEAD:my-feature` per aggiornare la stessa
richiesta. Se il controllo del lease impedisce il push, esegui il fetch ed esamina le modifiche remote
prima di riprovare. La protezione del branch potrebbe vietare i push forzati. Aggiungendo un nuovo commit
eviti di riscrivere la cronologia.

Una volta completato il merge di una richiesta, invia le ulteriori modifiche tramite un nuovo branch e una
nuova PR o MR.

[Torna all'indice](#contents)

<br/>

## Cronologia

### Mostrare i commit e i relativi diff per un file specifico

```shell
git log -p -- path/to/file
```

### Cronologia compatta con una riga per commit
```shell
git log --follow --date=short --pretty=format:"%h %ad %an %s" -- path/to/file
```

### Rimuovere l'intera cronologia di un repository:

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

## Invertire o annullare l'ultimo commit

Esistono due modi molto diversi per «annullare» l'ultimo commit. La scelta dipende dal fatto che tu abbia
già eseguito o meno il push del commit.

#### Commit già inviato → `git revert` (sicuro, conserva la cronologia)

`git revert` non elimina il commit. Crea un **nuovo** commit che annulla le modifiche introdotte dal
precedente. La cronologia viene conservata e non occorre forzare il push, quindi è la scelta giusta per
un branch condiviso o già inviato al repository remoto.

```shell
git revert HEAD          # opens an editor for the revert message
git revert --no-edit HEAD   # reuse the default message, no editor
git push
```

Per annullare il revert stesso, basta eseguire il revert del revert (`git revert HEAD`) oppure, se è
ancora solo locale, eliminarlo con i comandi reset riportati di seguito.

#### Commit solo locale → `git reset` (riscrive la cronologia)

Se **non** hai ancora eseguito il push del commit, sposta il puntatore del branch indietro di un commit.
L'effetto sulle modifiche dipende dall'opzione scelta:

```shell
git reset --soft  HEAD~1   # undo the commit, keep changes staged
git reset --mixed HEAD~1   # undo the commit, keep changes in the working tree (default)
git reset --hard  HEAD~1   # undo the commit AND discard the changes
```

> ⚠️ `--hard` elimina definitivamente dal working tree le modifiche introdotte da quel commit. Esegui
> prima `git status` e, in caso di dubbi, `git stash`.

Un caso comune è quello in cui vuoi conservare il lavoro ma rifare il commit. Esegui `git reset --soft HEAD~1`,
poi, se necessario, aggiorna l'area di staging ed esegui nuovamente il commit.

Per correggere solo il messaggio o aggiungere all'ultimo commit i file dimenticati senza eseguire un reset:

```shell
git commit --amend            # edit message and/or fold in staged changes
git commit --amend --no-edit  # keep the message, just add the staged changes
```

#### Se hai già eseguito il push

Il reset di un commit già inviato riscrive la cronologia, quindi il push non è di tipo fast-forward e
deve essere forzato. È preferibile usare `--force-with-lease`, che rifiuta il push se nel frattempo
qualcun altro ne ha eseguito uno:

```shell
git reset --hard HEAD~1
git push --force-with-lease
```

> ⚠️ Esegui questa operazione solo su un branch che controlli. Riscrivere la cronologia condivisa
> compromette gli altri cloni. Su un branch condiviso, usa invece `git revert`.

#### Recuperare un commit eliminato per errore

`reset` non elimina immediatamente i commit. Il precedente commit in testa al branch rimane nel reflog
per qualche tempo:

```shell
git reflog                 # find the SHA of the lost commit
git reset --hard <sha>     # or: git cherry-pick <sha>
```

[Torna all'indice](#contents)

<br/>

## Pubblicare una release immutabile e spostare il tag della versione principale

Usa due tag per una GitHub Action con versioni numerate o per un altro progetto:

* `v1.0.1` è il tag immutabile della release. Non spostarlo né riutilizzarlo mai.
* `v1` è un tag di compatibilità mobile. Gli utenti che specificano `uses: owner/repository@v1` ricevono
  la release `v1.x.x` compatibile più recente.

La release di GitHub deve rimanere associata a `v1.0.1`. Si sposta solo il tag `v1`. Non esiste una
release di GitHub mobile separata.

#### 1) Pubblicare la release su GitHub

Nella pagina GitHub del repository:

1. Apri **Releases** e seleziona **Draft a new release**.
2. Crea (o seleziona) il tag `v1.0.1`.
3. Aggiungi il titolo della release, le note ed eventuali asset.


#### 2) Creare o aggiornare il tag della versione principale

Imposta la versione immutabile e il tag mobile della versione principale:

```shell
version=v1.0.1
major=v1
```

Fai puntare `v1` a `v1.0.1` solo dopo aver pubblicato la relativa release su GitHub. Alla prima release,
il comando crea `v1`. A ogni release successiva (`v1.0.2`, `v1.1.2`, ...) lo stesso comando aggiorna `v1`
in modo che punti al tag immutabile più recente. Recupera il tag appena creato da GitHub, fai puntare il
tag locale `v1` al commit indicato da `$version`, poi forza l'aggiornamento di quel solo tag su GitHub:

```shell
git fetch origin tag "$version"
git tag -f "$major" "$version^{}"
git push --force origin "refs/tags/$major"
```

Il suffisso `^{}` dereferenzia il tag della versione, così `v1` punta direttamente al commit della release.
È necessario forzare l'aggiornamento perché lo spostamento di un tag non è di tipo fast-forward (la
forzatura è innocua la prima volta, quando `v1` non esiste ancora). Proteggi i tag immutabili come
`v*.*.*` con un insieme di regole per i tag di GitHub, consentendo lo spostamento dei tag delle versioni
principali destinati a essere aggiornati.

<br/>

## Aggiornare un tag o una release (riscrivere un tag esistente)

**Usa queste variabili**

* `tag`: nome del tag su GitHub (ad es. `v1.2.3`)
* `btag`: nome del branch temporaneo creato a partire dal tag
* `rtag`: percorso completo del riferimento al tag (`refs/tags/<tag>`), usato per eliminarlo dal remoto

Esempio: `tag=v1.2.3`

```shell
btag="b$tag"
rtag="refs/tags/$tag"
```

#### 1) Creare un branch temporaneo a partire dal tag esistente e passare al nuovo branch

```shell
git fetch origin --tags
git switch -c "$btag" "$tag"
```

#### 2) Apportare le modifiche, eseguire il commit e il push del branch temporaneo

```shell
git commit -am "Fixes for $tag"
git push -u origin "$btag"
```

#### 3) Eliminare il tag locale che punta al vecchio commit e ricrearlo localmente sul nuovo HEAD

(Sei già su `$btag`, quindi non occorre eseguire di nuovo `git switch "$btag"`.)

```shell
git tag -d "$tag"
git tag "$tag"
```

#### 4) Sostituire il tag remoto facendolo puntare al nuovo commit

Prima elimina il vecchio tag remoto, poi invia quello nuovo.
Forza esplicitamente l'aggiornamento del tag remoto perché, per convenzione, i tag sono immutabili e molti
server rifiutano gli aggiornamenti dei tag che non sono di tipo fast-forward, a meno che non vengano forzati.

```shell
git push origin ":$rtag"
git push --force origin "$rtag"
```

#### 5) Aggiornare la release di GitHub (e gli asset) se necessario
* Se hai caricato asset della release (binari, archivi .tar.gz personalizzati, ecc.):
   aggiorna la release esistente rimuovendo i vecchi asset e caricando quelli nuovi
   (oppure elimina e ricrea la release).
   Lo spostamento del tag non sostituisce gli asset caricati.
* Se usi solo gli archivi del codice sorgente generati da GitHub (“Source code (tar.gz/zip)”):
  di solito puoi lasciare la release così com'è. Rimarrà associata a $tag e gli archivi generati
  rispecchieranno il tag aggiornato (l'aggiornamento potrebbe richiedere qualche istante a causa della cache).
* Se devi modificare le note di rilascio o il changelog:
  modifica le note di rilascio esistenti oppure elimina e ricrea la release per $tag.

#### 6) Pulizia: eliminare il branch temporaneo (remoto e locale)

```shell
git push origin --delete "$btag"
git switch main
git branch -D "$btag"
```

[Torna all'indice](#contents)

<br/>

## Token di accesso personali (Personal Access Token)

Un **Personal Access Token (PAT)** è una credenziale associata al **tuo account personale**, non a un
repository. Per crearlo, segui sempre questo percorso:

```
Personal Settings > Developer Settings > Personal access tokens
```

Due aspetti fondamentali su cui è facile fare confusione:

* Il token **eredita i permessi dell'account che lo crea**. Per operare su un repository (attivarne i
  workflow, eseguire il push, scaricare immagini private), l'account deve disporre dei permessi
  corrispondenti per **quel** repository.
* GitHub mostra la stringa del token **una sola volta**, al momento della creazione. Non è possibile
  recuperarla in seguito, né dalle impostazioni personali né da un secret in cui è stata incollata.
  Se la perdi, rigenera il token.

Dalla stessa pagina puoi rigenerare un token esistente con `regenerate` (ottenendo un nuovo valore) oppure
modificare gli ambiti di autorizzazione di un token classico senza cambiarne il valore. Imposta sempre
una data di scadenza personalizzata.

### Quale ambito di autorizzazione o permesso mi serve?

Scegli la riga in base a ciò che il token deve **fare**, non in base al repository in cui è memorizzato:

| Obiettivo                                             | Ambito del token classico | Permesso granulare             |
|-------------------------------------------------------|---------------------------|--------------------------------|
| **Attivare** il workflow di un altro repository (API) | `repo` / `public_repo`    | **Actions → Read and write**   |
| Aggiungere o modificare file `.github/workflows/*`    | `workflow`                | **Workflows → Read and write** |
| Scaricare immagini private di container               | `read:packages`           | **Packages → Read**            |

> ⚠️ Errore comune: l'ambito `workflow` serve **solo** per eseguire il commit dei file di workflow.
> **Non** consente di *avviare* un'esecuzione. Per generare un evento `workflow_dispatch` /
> `repository_dispatch` occorre l'ambito `repo` (`public_repo` per i repository pubblici) per un token
> classico oppure il permesso **Actions: Read and write** per un token con autorizzazioni granulari.

### Link diretti

* Token con autorizzazioni granulari: <https://github.com/settings/personal-access-tokens/new>
  → Proprietario `gemc`, repository ad es. `gemc/clas12-systems`, permesso **Actions: Read and write**
* Token classico: <https://github.com/settings/tokens/new>
  → Ambito: ✅ `repo` (include `public_repo`). Aggiungi `read:packages` per le immagini private

Un token usato da uno strumento locale (anziché da un workflow) va salvato in un file letto da quello
strumento, di solito nella directory home, ad esempio `.bob`.

<br/>

## Secret

Un **secret di GitHub Actions** è una variabile crittografata memorizzata nelle impostazioni di un
repository. I workflow di quel repository la leggono in fase di esecuzione tramite
{% raw %}`${{ secrets.SECRET_NAME }}`{% endraw %}.
Il valore non viene mai riportato nei log né mostrato a chi consulta il repository.

Tieni distinti i due elementi, che sono memorizzati in posizioni diverse:

* **Il token** (la stringa `ghp_…` / `github_pat_…`) viene creato nel **tuo account personale** (vedi sopra).
* **Il secret** è una *copia* di quella stringa, memorizzata nel repository **il cui workflow la utilizzerà**,
  ossia il repository da cui parte la richiesta di attivazione, **non** quello in cui viene avviato il workflow.

### Come crearlo e memorizzarlo

1. **Genera il token** nel tuo **account personale** (Developer settings), scegliendo l'ambito o il permesso
   per il repository **di destinazione** su cui deve operare il workflow (vedi la tabella sopra). L'account
   deve avere accesso in scrittura a quel repository.

2. **Copia il valore del token** mostrato sullo schermo (visibile una sola volta).

3. **Aggiungi il secret al repository il cui workflow lo utilizza**
   - Vai al repository → **Settings → Secrets and variables → Actions**
     (ad es. <https://github.com/gemc/pygemc/settings/secrets/actions>)
   - Fai clic su **New repository secret**
   - Nome: ad es. `GEMC_SRC_PAT` (deve corrispondere al nome indicato nel file YAML del workflow)
   - Valore: incolla il token
   - Fai clic su **Add secret**

<br/>

## Attivare un workflow in un altro repository

Il token integrato `GITHUB_TOKEN` **non può** avviare workflow in un altro repository, quindi per le
attivazioni tra repository si usa un PAT memorizzato come secret. Il workflow del **repository A** chiama
l'API di GitHub per avviare il workflow del **repository B**.

Servono tre elementi:

1. **Un PAT** appartenente a un account con **accesso in scrittura al repository B** e autorizzato ad
   attivare le Actions (ambito `repo` per un token classico o permesso granulare **Actions: Read and write**
   su B). Vedi la tabella nella sezione sui token.
2. **Il secret** contenente il PAT, memorizzato nel **repository A** (da cui parte l'attivazione).
3. **Un trigger attivabile tramite API nel workflow del repository B**. Aggiungi `workflow_dispatch:` (con
   eventuali `inputs:`) al blocco `on:` del workflow di destinazione, altrimenti la chiamata all'API
   restituisce `404`/`422`.

### La chiamata di dispatch (nel workflow del repository A)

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

Le chiavi di `inputs` devono corrispondere a quelle dichiarate in `inputs:` sotto `workflow_dispatch:` nel
workflow del repository B.

### Sicurezza: proteggere le attivazioni concatenate tramite `workflow_run`

Un workflow con `on: workflow_run` viene eseguito **con privilegi elevati** (può accedere ai secret e ai PAT)
e si attiva anche per gli eventi relativi alle PR provenienti da fork. Imposta quindi una condizione per
l'esecuzione del job, altrimenti una PR proveniente da un fork potrebbe raggiungere il passaggio privilegiato
e farvi eseguire codice prelevato tramite `workflow_run.head_sha`. È anche per questo che CodeQL segnala
"checkout of untrusted code in a privileged context".

**Il campo da controllare dipende dalla posizione nella catena**. È un punto su cui è facile sbagliare:

* **Primo passaggio** — il workflow osservato viene attivato *direttamente* da `push`/`pull_request` (ad es.
  `Deploy` viene eseguito con `on: workflow_run` al termine di `Test`). Il campo
  `github.event.workflow_run.event` contiene l'evento originale, quindi usa la condizione `event == 'push'`.

  {% raw %}
  ```yaml
      if: >-
        ${{
          github.event.workflow_run.conclusion == 'success' &&
          github.event.workflow_run.event == 'push'
        }}
  ```
  {% endraw %}

* **Secondo passaggio** — il workflow osservato viene attivato *a sua volta* da `workflow_run` (ad es.
  un job eseguito dopo `Deploy`, che viene già eseguito con `on: workflow_run`). In questo caso,
  `workflow_run.event` vale **sempre `workflow_run`**, mai `push`. Con `event == 'push'` il job non viene
  mai eseguito, mentre `event == 'workflow_run'` risulta sempre vera e non offre alcuna protezione.
  Controlla invece il repository di origine. I campi `head_*` conservano le informazioni sull'origine
  iniziale lungo tutta la catena:

  {% raw %}
  ```yaml
      if: >-
        ${{
          github.event.workflow_run.conclusion == 'success' &&
          github.event.workflow_run.head_repository.full_name == github.repository
        }}
  ```
  {% endraw %}

  La condizione `head_repository.full_name == github.repository` è vera per i push nello stesso repository
  e falsa per le catene avviate da PR provenienti da fork. Offre quindi esattamente la protezione necessaria
  contro il checkout di codice non attendibile.

### Esempi in questo progetto

| Origine dell'attivazione (repository A) | Nome del secret (in A) | Destinazione (repository B) | Permessi richiesti al token (su B) |
|-----------------------------------------|------------------------|-----------------------------|------------------------------------|
| `gemc/pygemc`                           | `GEMC_SRC_PAT`         | `gemc/src`                  | Attivare le Actions su src         |
| `gemc/src`                              | `CLAS12_SYSTEMS_PAT`   | `gemc/clas12-systems`       | Attivare le Actions su clas12-systems |

[Torna all'indice](#contents)
