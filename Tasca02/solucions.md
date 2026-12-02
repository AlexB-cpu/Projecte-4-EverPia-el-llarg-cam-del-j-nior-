# Tasca02 – Solucions: Git, viatjant pel temps

**Repositori de proves:** [`projecte4-tasca02`](https://github.com/AlexB-cpu/projecte4-tasca02)

## Índex

- [Configuració prèvia](#configuració-prèvia)
- [Part 1: Bones pràctiques en la documentació de commits](#part-1-bones-pràctiques-en-la-documentació-de-commits)
- [Part 2: L'historial del repositori](#part-2-lhistorial-del-repositori)
- [Part 3: Recuperar versions anteriors del working directory](#part-3-recuperar-versions-anteriors-del-working-directory)
- [Part 4: Recuperar versions anteriors (commits) del repositori](#part-4-recuperar-versions-anteriors-commits-del-repositori)
- [Resum de comandes](#resum-de-comandes)

---

## Configuració prèvia

Es crea el repositori local i es configura la identitat de Git només per a aquest repositori:

```bash
git init -b main
git config user.name "Alex"
git config user.email "ukfinds99@gmail.com"
```

---

## Part 1: Bones pràctiques en la documentació de commits

Els missatges segueixen la convenció *Conventional Commits*: `tipus: descripció breu en imperatiu`.

| Tipus | Quan s'utilitza |
|-------|-----------------|
| `feat` | Nova funcionalitat o configuració |
| `fix` | Correcció d'un error |
| `docs` | Canvis només de documentació |
| `revert` | Desfer commits anteriors |

### 1.1 README.md i primer commit

Es crea `README.md` amb una breu descripció del repositori i es fa el primer commit:

```bash
git add README.md
git commit -m "docs: inicialitza la repositori de prova per tasca 2"
```

### 1.2 Fitxer de configuració de xarxa

Es crea `00-installer-config.yaml`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enps03:
      dhcp4: true
```

Com que afegeix una configuració nova, el commit és de tipus `feat`:

```bash
git add 00-installer-config.yaml
git commit -m "feat: afegeix configuració de xarxa amb DHCP a enps03"
```

---

## Part 2: L'historial del repositori

### 2.1 Historial detallat (`git log`)

```console
$ git log
commit 6fe41ad3cd1a4e51eeeeec40044c5397c58627a0
Author: Alex <ukfinds99@gmail.com>
Date:   Wed Dec 2 11:10:26 2026 +0100

    feat: afegeix configuració de xarxa amb DHCP a enps03

commit b6ae1fb7100671206a277f483987779a6d233bb0
Author: Alex <ukfinds99@gmail.com>
Date:   Wed Dec 2 11:10:26 2026 +0100

    docs: inicialitza la repositori de prova per tasca 2
```

Per a cada commit, `git log` mostra:

- **Hash** complet (SHA-1) que identifica el commit de manera única.
- **Autor**: nom i correu de qui l'ha fet.
- **Data** i hora.
- **Missatge** del commit.

### 2.2 Historial resumit (`git log --oneline`)

```console
$ git log --oneline
6fe41ad feat: afegeix configuració de xarxa amb DHCP a enps03
b6ae1fb docs: inicialitza la repositori de prova per tasca 2
```

Mostra una línia per commit amb el hash abreujat (7 caràcters) i la primera línia del missatge. És més pràctic per tenir una visió ràpida, però no mostra ni l'autor ni la data.

### 2.3 Historial a VS Code

A la vista **Control de codi font** (o amb l'extensió *Git Graph*) es veu el mateix historial de manera gràfica: cada commit amb el missatge, l'autor i la data, i la branca `main` apuntant al darrer commit.

![Historial del repositori a VS Code](img/01-historial-vscode.png)

### 2.4 Canvis del darrer commit (`git show HEAD`)

```console
$ git show HEAD
commit 6fe41ad3cd1a4e51eeeeec40044c5397c58627a0
Author: Alex <ukfinds99@gmail.com>
Date:   Wed Dec 2 11:10:26 2026 +0100

    feat: afegeix configuració de xarxa amb DHCP a enps03

diff --git a/00-installer-config.yaml b/00-installer-config.yaml
new file mode 100644
index 0000000..c431389
--- /dev/null
+++ b/00-installer-config.yaml
@@ -0,0 +1,6 @@
+network:
+  version: 2
+  renderer: networkd
+  ethernets:
+    enps03:
+      dhcp4: true
```

A més de la informació del commit, `git show` mostra el **diff**: el fitxer és nou (`new file mode`) i totes les línies apareixen amb `+` perquè s'han afegit.

A VS Code, en seleccionar el darrer commit es veu el mateix canvi, amb les línies afegides en verd.

![Darrer commit a VS Code](img/02-show-head-vscode.png)

> **Nota:** `HEAD` és el punter que apunta al darrer commit de la branca actual.

---

## Part 3: Recuperar versions anteriors del working directory

### 3.1 Simulació d'un error

S'edita `00-installer-config.yaml` i, per error, es canvia el nom de la interfície `enps03` per `eth0`:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: true
```

### 3.2 Estat del repositori

```console
$ git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   00-installer-config.yaml

no changes added to commit (use "git add" and/or "git commit -a")
```

Git indica que el fitxer està **modificat** al working directory però no s'ha afegit a l'staging area. A VS Code el fitxer apareix amb una **M**.

```console
$ git diff
@@ -2,5 +2,5 @@ network:
   version: 2
   renderer: networkd
   ethernets:
-    enps03:
+    eth0:
       dhcp4: true
```

![Fitxer modificat (M) a VS Code](img/03-fitxer-modificat.png)

> A la captura, la prova s'ha repetit sobre la versió final del fitxer: a l'esquerra el darrer commit i a la dreta el fitxer modificat per error amb `eth0`.

### 3.3 Descartar els canvis

```bash
git restore 00-installer-config.yaml
```

A VS Code es pot fer amb el botó dret sobre el fitxer → **Discard Changes**.

### 3.4 Comprovació

El fitxer torna a l'estat del darrer commit:

```console
$ cat 00-installer-config.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enps03:
      dhcp4: true

$ git status
On branch main
nothing to commit, working tree clean
```

El working directory, l'staging area i l'historial tornen a estar sincronitzats.

---

## Part 4: Recuperar versions anteriors (commits) del repositori

### 4.1 Tercer commit: IP estàtica a `enps03`

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enps03:
      dhcp4: false
      addresses: [192.168.1.100/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [192.168.1.1]
```

```bash
git commit -am "feat: configura IP estàtica a enps03"
```

### 4.2 Quart commit: interfície `enps08` amb DHCP

```yaml
    enps08:
      dhcp4: true
```

```bash
git commit -am "feat: afegeix la interfície enps08 amb DHCP"
```

### 4.3 Cinquè commit: canvi de DNS

Es canvia el DNS d'`enps03` a `8.8.8.8`. Com que la configuració inicial no funcionava, és una correcció (`fix`):

```yaml
      nameservers:
        addresses: [8.8.8.8]
```

```bash
git commit -am "fix: canvia el servidor DNS d'enps03 a 8.8.8.8"
```

### 4.4 Historial complet

```console
$ git log --oneline
0902d31 fix: canvia el servidor DNS d'enps03 a 8.8.8.8
16f539e feat: afegeix la interfície enps08 amb DHCP
f7f8046 feat: configura IP estàtica a enps03
6fe41ad feat: afegeix configuració de xarxa amb DHCP a enps03
b6ae1fb docs: inicialitza la repositori de prova per tasca 2
```

### 4.5 Revert fins a l'estat del segon commit

Per tornar a l'estat del segon commit (`6fe41ad`, DHCP a `enps03`) cal desfer els tres últims commits. `git revert` no esborra l'historial: crea un **commit nou** que inverteix els canvis.

```bash
git revert --no-commit HEAD~3..HEAD
git commit -m "revert: torna a la configuració DHCP d'enps03 del segon commit"
```

```console
$ git log --graph --oneline
* 74968ed revert: torna a la configuració DHCP d'enps03 del segon commit
* 0902d31 fix: canvia el servidor DNS d'enps03 a 8.8.8.8
* 16f539e feat: afegeix la interfície enps08 amb DHCP
* f7f8046 feat: configura IP estàtica a enps03
* 6fe41ad feat: afegeix configuració de xarxa amb DHCP a enps03
* b6ae1fb docs: inicialitza la repositori de prova per tasca 2

$ cat 00-installer-config.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enps03:
      dhcp4: true
```

El fitxer torna a tenir el contingut del segon commit, i l'historial conserva tots els commits anteriors més el nou commit de revert.

![Git Graph amb el commit de revert](img/04-git-graph-revert.png)

### 4.6 Explorar el quart commit

```console
$ git show 16f539e
commit 16f539ef946b2fe0c71e9e99f813af4c76043b33
Author: Alex <ukfinds99@gmail.com>
Date:   Wed Dec 2 11:10:26 2026 +0100

    feat: afegeix la interfície enps08 amb DHCP

diff --git a/00-installer-config.yaml b/00-installer-config.yaml
@@ -10,3 +10,5 @@ network:
           via: 192.168.1.1
       nameservers:
         addresses: [192.168.1.1]
+    enps08:
+      dhcp4: true
```

A VS Code, en fer clic sobre el quart commit i després sobre el fitxer, s'obre una pestanya amb l'estat del fitxer en aquell moment comparat amb el commit anterior: les **insercions en verd** (les dues línies d'`enps08`) i les **eliminacions en vermell** (en aquest commit no n'hi ha).

![Quart commit a VS Code](img/05-quart-commit.png)

### 4.7 Eliminar el darrer commit (`git reset`)

> ⚠️ `git reset --hard` reescriu l'historial i descarta canvis. No es recomana en commits ja pujats a un repositori compartit.

Historial abans del reset:

```console
$ git log --oneline
74968ed revert: torna a la configuració DHCP d'enps03 del segon commit
0902d31 fix: canvia el servidor DNS d'enps03 a 8.8.8.8
16f539e feat: afegeix la interfície enps08 amb DHCP
f7f8046 feat: configura IP estàtica a enps03
6fe41ad feat: afegeix configuració de xarxa amb DHCP a enps03
b6ae1fb docs: inicialitza la repositori de prova per tasca 2
```

S'elimina el darrer commit (el de revert):

```console
$ git reset --hard HEAD~1
HEAD is now at 0902d31 fix: canvia el servidor DNS d'enps03 a 8.8.8.8
```

L'arxiu torna a tenir la configuració estàtica amb el DNS `8.8.8.8`:

```console
$ cat 00-installer-config.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enps03:
      dhcp4: false
      addresses: [192.168.1.100/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8]
```

![Arxiu després del reset a VS Code](img/06-reset.png)

Estat i historial final:

```console
$ git status
On branch main
nothing to commit, working tree clean

$ git log --oneline
0902d31 fix: canvia el servidor DNS d'enps03 a 8.8.8.8
16f539e feat: afegeix la interfície enps08 amb DHCP
f7f8046 feat: configura IP estàtica a enps03
6fe41ad feat: afegeix configuració de xarxa amb DHCP a enps03
b6ae1fb docs: inicialitza la repositori de prova per tasca 2
```

El commit de revert ha desaparegut de l'historial i el working directory queda net.

---

## Resum de comandes

| Comanda | Què fa | Modifica l'historial? |
|---------|--------|-----------------------|
| `git log` | Historial detallat | No |
| `git log --oneline` | Historial resumit | No |
| `git show HEAD` | Canvis del darrer commit | No |
| `git status` | Estat del working directory i staging | No |
| `git restore <fitxer>` | Descarta canvis no confirmats | No |
| `git revert` | Crea un commit nou que desfà canvis | Afegeix un commit |
| `git reset --hard HEAD~1` | Elimina el darrer commit i els seus canvis | **Sí, l'esborra** |
