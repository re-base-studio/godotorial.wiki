Szia. Szóval Benedeknek éppen dolga van, te pedig csináltál valami vicceset a git-tel _(vagy csak már tele van a fasza, hogy hányszor magyarázta el)_.  
Na de se baj. Oldjuk meg közösen!

# Merre induljak el?
## [Remote visszautasította a push-t](#remote_rejected)
![image](https://github.com/user-attachments/assets/78556c1c-4e69-498d-9fdf-32d8f6ac935a)

***

## [Github azt mondja, hogy unable to merge](#github_merge_conflict)
![image](https://github.com/user-attachments/assets/cb5a3397-8873-4faa-a94b-295ae673406c)

***

## [Terminálom azt mondja, hogy merge conflict](#merge_conflict)  
![image](https://github.com/user-attachments/assets/50833e02-a9c3-4c7e-a5f3-d6398c582c84)

***

## [Pushra azt mondja, hogy no upstream branch](#upstream)
```sh
$ git push
fatal: The current branch [feature branch] has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin solaris
```

## [.tscn fájlok conflictolnak](#tscn_conflict)


<a id="remote_rejected"></a>
# A terminálom azt mondja, hogy "failed to push some refs"
## Fix:
```sh
$ git pull --rebase
$ git push
```
### Aszongya a pull után, hogy conflict. Mi legyen?
Refer to [resolving merge conflicts](#merge_conflict).
## Magyarázat:
Sikeresen egy branchre pusholtatok valakivel. Grat.  
Amikor te pusholsz, az azt jelenti, hogy a remote branchet te szeretnéd egyelőve tenni a lokális brancheddel. Viszont, mivel nálad nincsen meg a társad változtatása(i), ezért a git megvéd téged, nehogy felülírd őket. Ezért te lehúzod az ő változtatásait, majd a tieidet ráteszed az övére, majd visszanyomod a remote-ra.
### Miért a --rebase?
Egy sima `git pull` valójában egy `git fetch` majd egy `git merge`. Azaz egy regular `git pull` így néz ki:
![image](https://github.com/user-attachments/assets/77a12d1c-bcc0-4c93-91b1-08069360c6aa)  
Míg egy `git pull --rebase` valójában egy `git fetch` majd egy `git rebase`. Azaz egy `git pull --rebase` így néz ki:  
![image](https://github.com/user-attachments/assets/a159d59a-29ba-494c-9857-d86562b2ac32)  
Én a rebase-t szoktam erőltetni, mert nekünk nem releváns amikor visszanézünk a history-ra, hogy lokálisan egy branchre ki milyen sorrendbe committelt. Viszont cserébe egy szép, letisztult branch history-t kapunk, random fölösleges merge commitok nélkül.

<a id="github_merge_conflict"></a>
# Github nem hajlandó merge-ölni
## Fix:
```sh
$ git fetch
$ git merge origin/master # origin/[target_branch] az a branch, ami a pull requested targetja, valszeg master
```
Ezután resolve-olod a konfliktust vscode-ban. Minden felkiáltójeles fájlon végig mész, és manuálisan végig nézed, mi a jó megoldás. A felkiáltójeles fájlokat a `source control` menü alatt találod, valszeg legfelül lesznek. Rányomsz, hogy `resolve in editor`, majd ha feloldottad a fájlban a conflictot akkor `complete merge`. Ha erre azt mondja, hogy van még conflict a fájlban akkor menj vissza és oldd fel ezeket. Ha további segítség kell akkor refer to: "[How to resolve merge conflict](#merge_conflict)". Ha minden fájlban feloldottad:
```sh
$ git commit -m "Resolve conflict"
$ git push
```
És ezután hagyni fogja a github a merge-öt.
## Magyarázat:
Ha nem hagyja a github a PR-t, az azért van, mert más commitolt közben a target branchre. Először is lehúzod a változtatásokat a te gépredre. Mivel nem egy pull+checkoutot csináltál, ezért csak az `origin/[target branch]` branched fog updatelődni, a rendes `[target branch]` nem. Az `origin/[target branch]` az a te gépednek az elképzelése arról, hogy a remote hogyan néz ki.  
Ezt te merge-ölöd a saját branchedbe, azaz a `[target branch]` változtatásait beteszed a saját branchedbe. Ezután a git már tudja, hogy a te branched nincs lemaradva, ezért elfogadja a változtatásokat.

<a id="merge_conflict"></a>
# How to resolve a merge conflict
Tehát eljutottál oda, hogy fel kéne oldani egy merge conflictot. Gratula. Ez az egyetlen rész amihez gondolkodni is kell.  
![image](https://github.com/user-attachments/assets/f6379374-2255-46ec-bd8b-b1e2d69b9de3)  
> _"A merging az gyakorlatilag csak linalg, erre rájöttél már?"_ -Tamás Bálint Misius

És mily igaza van. Ha belegondolsz, neked van `A+B` és `A+C` és te `A+B+C`-t próbálsz csinálni. `A` az eredeti commit, ahol még összeért a branchetek, `B` a te változtatásaid és `C` a kollégád változtatásai. Te próbálod mind a hármat egyesíteni. Szóval kezdjünk is neki.  
## Fix:
Nyiss egy vscode-ot (erre fogok magyarázni) és nézd meg a source control tabot. Itt lesz legalább 1 fájl ami mellett van egy piros felkiáltójel.  
![image](https://github.com/user-attachments/assets/00336782-88cb-42d2-9fc5-ed4d6ebe3a96)  
Kattints rá ott a fájlra, ez fel fogja nyitni a fájlt, amiben lesznek bizonyos git-es jelölések, amik jelzik, hogy hol nem sikerült automatikusan merge-ölnie.  
![image](https://github.com/user-attachments/assets/6945f64d-74b6-4298-9918-0140317c7e82)  
Itt használhatod ezt a nézetet is, de én úgy vettem észre, hogy a merge editor sokkal hasznosabb tudd lenni.  
![image](https://github.com/user-attachments/assets/6e59611d-67ca-4636-801a-a5629b00a6be)  
Mit is látsz itt? Először is 3 ablakot. A bal felső az incoming, azaz amit a kolléga csinált, azaz `A+C`. Jobb felül a saját változtatásaidat látod, azaz `A+B`-t. Alul pedig az eredményt. Milyen lehetőségeid vannak minden konfliktusra?
- Elfutsz előlük és ignorálod
- Elfogadod a sajátod
- Elfogadod a kollégáét és elkezded imposztor szindróma jeleit mutatni  
Ha mindkettőtök változtatásai csak plusz sorok voltak, tehát nem change-ek, akkor még mindkettőtök változtatásait beleteheted, és még választhatsz is, hogy a tiedet vagy az övét akarod előre. Ha elfogadtad az egyiket, akkor a jobb felső sarokban van dedikált gomb arra, hogy "Jump to next unresolved conflict", és a result-tól jobbra írja, hogy hány conflict maradt még. Közben nyugodtan te is beleírhatsz a resultba, ha látod, hogy valami jobb lenne úgy (tudod... gondolkodás).  
Ha ezzel kész vagy, akkor "Complete merge". Ezután is beleírhatsz még a fájlba, ha úgy látod, hogy egyengetni kell egy merge-öt. Csak itt már kapsz language server-t legalább. Ezt ismételd meg az összes fájlra, kattints vissza a godot-ba, hogy szerencsétlennek legalább esélye legyen felfogni, hogy mit csinálsz és az esetleg szükséges meta fájljait megváltoztathassa, teszteld le a megoldásod, majd
```sh
$ git commit -m "Merge uwu"
$ git push
```
## Huh de elbasztam a merge-öt. kezdhetem valahogy előről?
```sh
$ git merge --abort
$ # Ezután megint be kell írnod a git merge [target branch] parancsot
```

<a id="upstream"></a>
# --set-upstream
## Fix:
ODA VAN ÍRVA BAZDMEG
## Magyarázat: 
Ez azért van, mert lehet, hogy neked triviális, hogy a `feture` branch-hez az `origin/feature` remote branch tartozik, de a gitnek nem. Erre 3 megoldásod van. Vagy mindig azt írod sima push helyett, hogy `git push origin [feature]`, vagy egy fokkal okosabb vagy és beállítod a branchedre, hogy mindig az adott branchet használja remote branchnek. Ez a:
```sh
$ git push --set-upstream origin [feature]
```
Viszont ezt meg kéne csinálnod minden branchnél. Helyette lehetsz még okosabb:
```sh
$ git config --global push.autoSetupRemote=true
```
Ez beállítja neked, hogy minden push-t úgy érzékeljen, hogy ott van benne a `--set-upstream`. Ha nem működik magában, mert láttam már ilyet, akkor lehet érdemes megpróbálni azt, hogy:
```sh
$ git config --global push.default=current
```
[Hosszabb magyarázat](https://stackoverflow.com/questions/37770467/why-do-i-have-to-git-push-set-upstream-origin-branch)

<a id="tscn_conflict"></a>
# Hogyan oldjunk fel tscn conflictot?
## Fix:
```sh
$ git checkout --ours <fájl>
VAGY
$ git checkout --theirs <fájl>
```
## Magyarázat:
Ha merge-ölsz és conflictol a fájl akkor 1:1 tudod checkoutolni a másik ágról jövő verziót (`--theirs`) vagy a saját verziódat (`--ours`). Ez akkor is nagyon hasznos ha már akkora a tscn fájl hogy egyszerűen nem tudja betölteni a diffet semmi sem. Mindig az ours az lesz amelyik branchen te éppen checkoutolva vagy (pl mainre merge-ölésnél a main, rebase-nél a feature branch).

# TODO:
- [x] automatic --set-upstream
- [x] conflict resolve magyarázat
- [ ] personal gitignore
- [ ] lfs
- [ ] hogyan kezdek el dolgozni
- [ ] nem hagyja a checkoutot/pullolni
- [ ] random fogalmak
- [x] how to resolve merge conflict