Szia. Szóval Benedeknek éppen dolga van, te pedig csináltál valami vicceset a git-tel _(vagy csak már tele van a fasza, hogy hányszor magyarázta el)_.  
Na de se baj. Oldjuk meg közösen!

# Merre induljak el?
- [Remote visszautasította a push-t](#remote_rejected)
![image](https://github.com/user-attachments/assets/78556c1c-4e69-498d-9fdf-32d8f6ac935a)
- [Github azt mondja, hogy unable to merge](#github_merge_conflict)
![image](https://github.com/user-attachments/assets/cb5a3397-8873-4faa-a94b-295ae673406c)

<a id="remote_rejected"></a>
# A terminálom azt mondja, hogy "failed to push some refs"
## Fix:
```sh
$ git pull --rebase
$ git push
```
### Aszongya a pull után, hogy conflict. Mi legyen?
Refer to resolving merge conflicts.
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
Ezután resolve-olod a konfliktust vscode-ban. Minden felkiáltójeles fájlon végig mész, és manuálisan végig nézed, mi a jó megoldás. A felkiáltójeles fájlokat a `source control` menü alatt találod, valszeg legfelül lesznek. Rányomsz, hogy `resolve in editor`, majd ha feloldottad a fájlban a conflictot akkor `complete merge`. Ha erre azt mondja, hogy van még conflict a fájlban akkor menj vissza és oldd fel ezeket. Ha minden fájlban feloldottad:
```sh
$ git commit -m "Resolve conflict"
$ git push
```
És ezután hagyni fogja a github a merge-öt.
## Magyarázat:
Hajnali 1 van, ha eljutok gamejamig oda, hogy megírjam ezt a részt akkor megírom, ha nem akkor gatyesz. Csak csináld azt amit ideírtam xd.

# TODO:
- [ ] automatic --set-upstream
- [ ] conflict resolve magyarázat
- [ ] personal gitignore
- [ ] lfs
- [ ] hogyan kezdek el dolgozni