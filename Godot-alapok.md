## Nodeok, scenek
felejts el mindent amit eddig a unityből tudtál. 
**godotban minden (unityben eddig) component egy node.** 
pl. van sprite node, audio node, collider node stb. 

a nodeokat fa struktúraként kezeljünk, van egy gyökér, annak gyerekei, azoknak is lehetnek és így tovább. 
egységbezárás és hasonló fancy szavak céljából érdemes viszont csoportosítanunk ezeket a nodeokat.

a node fa ágait igény szerint scenené alakíthatjuk, csoportosíthatjuk. kicsit talán hasonlít a unity prefabekhez, de mégsem ugyan az.

érthető? nyugi én sem értettem először, segítségképp itt egy példa:

1. először létre kell hoznunk a gyökeret (én itt most egy üres 2D nodeot hoztam létre, de bármilyen node lehet gyökér)

    ![kép](https://github.com/KI-2-NE/godotorial/assets/91968230/d89333ac-5f7f-4dd1-b5a8-7e2228609aaf)

2. a gyökérhez most már adhatunk hozzá nodeokat, ctrl+A, vagy jobb klikk és hozzáadsz nodeot

    ![kép](https://github.com/KI-2-NE/godotorial/assets/91968230/c06b7f4c-329b-46a1-b8c2-11c99eb1fbb7)

3. hozzáadhatunk még egy rakás másik nodeot, azokhoz is nodeot, attól függ mit csinálunk, a példa kedvéért egy hangforrást hozzáadunk
4. elmentjuk a scenet, legyen ez egy coin ami hangot ad ha felvesszük
5. ez a scene maga is lehetne a fő scene ami megjelenik futtatáskor, de nyilván egyetlen coinnak nincs értelme, csináljuk hát egy páját, egy új scenet
6. az új scenebe behúzhatjuk a coinunkat, et voilá, belerakhatunk többet is, és az eredetit módosítva vele változik az összes példánya

7. tegyük fel egy meglévő ágat szeretnénk scenené alakítani, hogy máshol is fel lehessen használni, ehhez jobb klikk Save Branch as Scene...
8. utólagos szerkesztéshez ha megnyitjuk egy külön fülön tudjuk szerkeszteni, ahol saját maga a gyökér

## Scriptek

nodeokkal nagyon sok mindent meg lehet csinálni, de nem mindent, szóval programozzunk egy kicsit.

scripteket nodeokhoz tudunk hozzáadni (paragrafus és zöld +), ekkor a node osztályából örököl a scriptünk

![kép](https://github.com/KI-2-NE/godotorial/assets/91968230/c88a9609-93fc-4110-8787-833765b21e76)

![kép](https://github.com/KI-2-NE/godotorial/assets/91968230/d47998b8-e567-4109-879e-95cec798788c)

scriptekről még lesz szó bőven





