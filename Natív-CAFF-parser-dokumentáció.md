# CAFF parser
Az alábbiakban a házi feladathoz elkészített CAFF parser dokumentációja olvasható. A parsert `C++` nyelven készítettük el.
## Fordítás
A forráskód fordításához mi a [CLion](https://www.jetbrains.com/clion/) programot, és az abban található [CMake](https://cmake.org/) eszközt használtuk.
## Használat
A lefordított parser program használatához 4 argumentum megadása szükséges:

|#|Argumentum |Leírás|
|--|--|--|
|1.|`--if`|Kapcsoló, amely azt jelzi, hogy a következő argumentum az `[input file path]`.  |
|2.|`[input file path]`|Útvonal a feldolgozandó `.caff` fájlhoz.|
|3.|`--of`|Kapcsoló, amely azt jelzi, hogy a következő argumentum az `[output file name]`.  |
|4.|`[output file name]`|Útvonal és fájlnév a kimeneti fájlokhoz, kiterjesztés **nélkül**.|


Az 1. és 3. argumentum sorrendje felcserélhető (ekkor nyilvánvalóan a 2-4. is cserélődik).
A program futtatása után a megadott kimeneti célhelyre két fájl generálódik: egy `.gif` az eredeti fájl animációjával, illetve egy `.json`, amely a `.caff`-ban tárolt metaadatokat tartalmazza további feldolgozás céljából.

## Felhasznált külső könyvtárak
A parser megírásához a következő külső forráskódokat használtuk fel:
- a GIF készítéshez [Charlie Tangora `gif.h` könyvtárát](https://github.com/charlietangora/gif-h/blob/master/gif.h)
- a JSON sorosításhoz [Niels Lohmann `json.hpp` könyvtárát](https://github.com/nlohmann/json/blob/develop/single_include/nlohmann/json.hpp)

## A program felépítése
A parser program a két külső könyvtáron kívül három fájlból áll: 

### parserClasses.hpp
Ebben a fájlban vannak definiálva a parsoláshoz szükséges osztályok és azok függvényei.
<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/21568c325e9b6e3f794c585e865ff739db79f0ab/images/caff_diagram.png"/><br>
  <b>parserClasses.hpp osztálydiagram</b>
</p>

A CAFF és CIFF fájlformátum dokumentációja alapján ezeknek C++ osztályokra leképzett modelljei a `Ciff` és `Caff` osztály.

A beolvasás segítésére hivatott struktúra a `CaffBlock`, mely a CAFF fájl egy blokkjának adatait reprezentálja.

A hibás CAFF fájlformátum jelzésére létrehoztunk egy `CaffFormatErrorException` kivételt, mely tárolja az adott formátumhibát szöveges formátumban.
Ezt hiba esetén kiírja a program a standard kimenetre.

###  parserClasses.cpp

Ez a fájl tartalmazza a beolvasást végző függvények implementációját, valamint egy segédfüggvényt a formátum ellenőrzésére.

Minden osztály beolvasó függvénye egy `ifstream` típusú referenciát vár, melyen keresztül beolvashatja az adott osztályhoz tartozó adatokat. A beolvasás a fájlformátumok dokumentációja alapján történik, adott méretnyi adatot olvasunk be az adott tagváltozóba, megfelelő típusra konvertálva. Ezután a beolvasott méretek alapján beolvasásra kerülnek az előre nem definiált hosszúságú elemek. Az objektum beolvasása után pedig összehasonlításra kerülnek a megadott méretek és a hozzájuk tartozó parsolt adatok mérete. Ha ezek eltérnek, akkor egy `CaffFormatErrorException` kivételt dob a program az adott eltérésre utaló szöveggel, melyet a main.cpp-ben kezelünk le.

A ` bool magicCheck()` segédfüggvény pedig egy egyszerű `char[]` összehasonlító, hogy segítse a `magic` adatrészek ellenőrzését.

###  main.cpp

A teljes parsolás folyamatát ebben a fájlban valósítottuk meg, mely felhasználja a két említett külső könyvtárat és a `parserClasses`-t.

Első lépésként ellenőrzi a megadott argumentumokat, majd azok alapján megnyitja a CAFF fájlt és nekilát az olvasásnak. A beolvasás `CaffBlock`-onként történik. Először beolvassuk az azonosítóját, majd a hosszát és az azonosító alapján meghívjuk a `Caff` objektum megfelelő adattagjának a `read` függvényét. Miután ez visszatér, ellenőrizzük, hogy tényleg a megadott hosszúságú blokkot olvastunk-e be és ha igen, akkor folytatjuk a következő blokkal, ha pedig nem, akkor `CaffFormatErrorExceptiont` dobunk a megfelelő hiabüzenettel. 

Ez a folyamat egy `try-catch` blokkban van, így minden formátum kivételt elkapunk, ha előfordul ilyen. Ekkor kiírjuk a standard kimenetre a hibaüzenetet, majd leállítjuk a programot.

Sikeres beolvasás után a `gif.h` könyvtár `GifWriter` objektumának segítségével létrehozzuk a gif fájlt a beolvasott szélesség, hosszúság alapján.

Ezután már csak a metaadatok kimentése van hátra, amit a `json.h` könyvtárnak köszönhetően egy `json` C++ objektumba tudunk menteni, aminek létezik `<<` operátora, így könnyen fájlba írható.

## Memory-leak ellenőrzés
Az ellenőrzéshez a [_valgrind_](https://www.valgrind.org/) eszközt használtuk. A program nem talált memóriaszivárgást a programban:
```
tothb@tb:~/parser$ valgrind --leak-check=yes ./a.out --if examples/1.caff --of out/valgrind
==1658== Memcheck, a memory error detector
==1658== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==1658== Using Valgrind-3.13.0 and LibVEX; rerun with -h for copyright info
==1658== Command: ./a.out --if examples/1.caff --of out/valgrind
==1658== 
Parsing ended successfully.
==1658== 
==1658== HEAP SUMMARY:
==1658==     in use at exit: 0 bytes in 0 blocks
==1658==   total heap usage: 158 allocs, 158 frees, 37,463,753 bytes allocated
==1658== 
==1658== All heap blocks were freed -- no leaks are possible
==1658== 
==1658== For counts of detected and suppressed errors, rerun with: -v
==1658== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

## Dinamikus ellenőrzés - AFL
A komponens a CAFF bemeneten rossz formátumú fájlt is kaphat, ezért tesztelni szükséges esetlegesen rosszindulatú CAFF fájlok ellen. Ehhez az [_American Fuzzy Lop_](https://github.com/google/AFL) nevű fuzzing eszközt használtuk.

### 1. futtatás
Az első indítás viszonylag gyorsan (nagyjából 3-4 perc) generált kb. 90 hibás bemenetet. Hamar kiderült, hogy két pontenciális hibás esetet nem kezeltünk le:
1. a külső JSON komponens által dobott hibákat,
2. valamint azt az esetet, ha a `creator` várt hosszúsága túl nagy és emiatt nem sikerül megfelelő méretű memóriát foglalni.

A hibák [javítása után](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/commit/9ac9a9bbf0319467ed06a580879a184f0f6c9a49) következett egy új, már sikeresebb AFL futtatás.

### 2. futtatás
A második futás 6 óra elteltével talált [egy hibás bemenetet](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/parser/examples/run2_fail.caff), a gif generálásánál volt egy nem kezelt hiba, melyet [javítottunk](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/commit/37f3496900699d30bd7ea96c4277ef140fcc4e70).

![AFL run2](https://raw.githubusercontent.com/Maxtr0n/team123-szamitogep-biztonsag/main/images/afl_run2_final.png)

A képernyőkép készítése után nem sokkal sajnos a virtuális gép, amiben az AFL futott, összeomlott, ezért elölről kezdtük a futtatást.

### 3. futtatás
Ez a futás 4 szálon, kb. 21,5 óráig tartott. Az AFL összesen nagyjából 460-461 ezer esetet próbált végig, s ebből egy hibát sem fedezett fel.

![AFL run3](https://raw.githubusercontent.com/Maxtr0n/team123-szamitogep-biztonsag/main/images/afl_run3_final.png)