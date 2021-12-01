## Tesztelés feladata

Cél, hogy a specifikációban megfogalmazott [funkcionális követelmények](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/wiki/K%C3%B6vetelm%C3%A9nyek) meglétét és elvárt működését ellenőrizzük.

## Adatbázis kezdőállapota

Néhány teszteset vizsgálatához célszerű, ha már tartalmaz az adatbázis pár dummy adatot, ennek érdekében a kezdőállapot a következőképpen néz ki: 3 adatbázis táblát használunk (User, CaffFile és Comment táblák). User-ből van **10 db Standard** (Role: 1) és **10 db Admin** (Role: 0) (1.ábra). **Caff fájlból 10 db** található összesen a rendszerben (2.ábra), ebből 5db a legelső standard useré (UserId: 62), a többi véletlenszerű. Kommentből véletlenszerű mennyiség van bent fájlonként, jelen esetben összesen **37 db** (3.ábra).

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/db/users.PNG" width="100%"/><br>
  <b>1. ábra: User tábla.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/db/caffs.PNG" width="100%"/><br>
  <b>2. ábra: CaffFile tábla.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/db/comments.PNG" width="70%"/><br>
  <b>3. ábra: Comment tábla részlet.</b>
</p>

## Standard User tesztesetek
### Regisztráció

A regisztráció a következő adatokkal történt:

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/registration.PNG" width="50%"/><br>
  <b>4. ábra: Regisztráció</b>
</p>

Ezt követően be is került az adatbázisba az új user **82-es id-val**:

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/reg_db.PNG" width="100%"/><br>
  <b>5. ábra: Regisztráció eredménye az adatbázisban</b>
</p>

### Bejelentkezés

A fent megadott adatokkal be is jelentkezhettünk a rendszerbe:

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/login.PNG" width="100%"/><br>
  <b>6. ábra: Bejelentkezés</b>
</p>

### CAFF fájl feltöltés

Feltöltéshez az egyik teszt .caff fájlt használtam _Ez egy teszt leírás!_ leírással. Ez meg is jelent a profilomon és az adatbázisban is **85-ös id-val és a hozzátartozó 82-es userId-val**.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/preview.PNG" width="100%"/><br>
  <b>7. ábra: Előnézet</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/upload.PNG" width="100%"/><br>
  <b>8. ábra: Feltöltés eredménye a felületen</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/upload_db.PNG" width="100%"/><br>
  <b>9. ábra: Feltöltés eredménye az adatbázisban</b>
</p>

### CAFF fájl letöltés

Letöltés esetén a letöltött fájl neve az aktuális időpont másodpercben és a fájl id-jának konkatenációja.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/download.PNG" width="100%"/><br>
  <b>10. ábra: Letöltés</b>
</p>

### Fájl keresés

Keresés történhet a felhasználó neve és a leírás alapján. Egyik esetben sem számít a kis -és nagybetű, tartalmazást vizsgálunk.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/search_by_name.PNG" width="100%"/><br>
  <b>11. ábra: Keresés név alapján</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/search_by_desc.PNG" width="100%"/><br>
  <b>12. ábra: Keresés leírás alapján</b>
</p>

### Megjegyzés hozzáadás

Az előbb feltöltött képemhez még nem érkeztek kommentek (13.ábra). Ehhez adtam hozzá egyet _Ez egy teszt komment!_ szöveggel. Az adatbázisba is bekerült **329-es id-val a 85-ös azonosítójú caff fájlra és a 82-es azonosítójú felhasználó által**.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/no_comments.PNG" width="50%"/><br>
  <b>13. ábra: Nincs hozzászólás</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/comment.PNG" width="50%"/><br>
  <b>14. ábra: Új hozzászólás</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/comment_db.PNG" width="100%"/><br>
  <b>15. ábra: Új hozzászólás az adatbázisban</b>
</p>

### Megjegyzés törlés

Az előbbiekben hozzáadott megjegyzésemet törlöm, a felületen el is tűnik, és az adatbáziban az **IsDeleted** flag True-ra változik.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/after_delete.PNG" width="50%"/><br>
  <b>16. ábra: Hozzászólás törlésének eredménye a felületen</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/after_delete_comment_db.PNG" width="100%"/><br>
  <b>17. ábra: Hozzászólás törlésének eredménye az adatbázisban</b>
</p>

### Felhasználói adat módosítás

A keresztnevemet **Józsefre**, a vezetéknevemet **Tesztre** módosítom, ami a felületen és az adatbázisban is látszódik.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/edit.PNG" width="50%"/><br>
  <b>18. ábra: Felhasználói név módosítás</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/edit_ui.PNG" width="60%"/><br>
  <b>19. ábra: Módosítás eredménye a felületen</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/edit_Db.PNG" width="100%"/><br>
  <b>20. ábra: Módosítás eredménye az adatbázisban</b>
</p>

### Jelszó módosítás

A jelszó módosítás szemléletesen nem dokumentálható, sikeres művelet esetén viszont egy ilyen _toast_ üzenetet kapunk:

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/pw_change.PNG" width="100%"/><br>
  <b>21. ábra: Sikeres jelszó módosítás</b>
</p>

### CAFF fájl törlés

A törlést követően a felületen eltűnik az előbb létrehozott CAFF fájlunk, az adatbázisban pedig átíródik az _IsDeleted_ flag True-ra.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/caff_delete.PNG" width="100%"/><br>
  <b>22. ábra: Törlés eredménye a felületen</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/caff_delete_db.PNG" width="100%"/><br>
  <b>22. ábra: Törlés eredménye az adatbázisban</b>
</p>

### User tesztek összegzése

A specifikációban leírtak szerinti eseteket vizsgáltam meg, az ott megemlített funkcionális követelmények mindegyike teljesül a standard userre vonatkozóan. Az alábbi táblázatban összegzem, hogy az egyes tesztesetek milyen eredménnyel jártak.

Követelmény | Eredmény |
------------|----------------|
Regisztráció | Adatok bekerülése db-be |
Belépés újonnan regisztrált felhasználóval | Sikeres bejelentkezés |
(Valid) CAFF fájl feltöltés | Felületen megjelenik az új fájl |
CAFF fájl letöltés | A böngésző letöltések mappájában megjelenik a fájl |
CAFF fájlok közötti keresés | Név vagy leírás részlet alapján jelennek meg a fájlok |
Megjegyzés hozzáadása | A kommentek dialógusban megjelenik az új hozzászólás |
Megjegyzés törlése | A kommentek dialógusban eltűnik a törölt hozzászólás |
Felhasználói adat módosítás | A felületen megjelenik a módosítás utáni adat |
CAFF törlés | A felületen eltűnik a törölt fájl |

## Admin tesztesetek
Az admin tesztesetek során főleg az admin specifikus feladatok tesztelésére fókuszáltunk, mivel az általános funkcionalitás tesztelését a User tesztesetekkel elég jól lefedtük.
### CAFF törlés
Az admin egyik lényeges funkciója, hogy bármilyen CAFF fájlt képes törölni az adatbázisból. Ezt úgy teszteltük, hogy a "Beatae eum consequatur..." leírású CAFF fájlt töröltük a webes felületen. Majd ennek eredményét összehasonlítottuk az adatbázisban lévő állapotokkal. A teszt sikeres volt.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/caff_delete_start1.PNG" width="100%"/><br>
  <b>23. ábra: Caff fájl a felületen</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/caff_delete_start2.PNG" width="100%"/><br>
  <b>24. ábra: Caff fájl az adatbázisban</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/caff_delete_after.PNG" width="100%"/><br>
  <b>25. ábra: Caff fájl törlésének eredménye</b>
</p>

### Komment törlés
Az admin bármilyen kommentet képes törölni. Ezt úgy teszteltük, hogy a "Bella Goyette" user által beküldött "Mollitia temporibus..." kommentet töröltük a webes felületről, majd majd ennek eredményét összehasonlítottuk az adatbázisban lévő állapotokkal. A teszt sikeres volt.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/comment_delete_start1.PNG" width="100%"/><br>
  <b>26. ábra: Comment a felületen</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/comment_delete_start2.PNG" width="100%"/><br>
  <b>27. ábra: Comment az adatbázisban</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/comment_delete_after1.png" width="100%"/><br>
  <b>28. ábra: Comment törlésének eredménye</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/comment_delete_after2.png" width="100%"/><br>
  <b>29. ábra: Comment törlésének eredménye az adatbázisban</b>
</p>

### Admin hozzáadás
Az admin felhasználók képesek új admin felhasználókat létrehozni. Ezt úgy teszteltük, hogy a felületen hozzáadtunk egy "Teszt Admin" nevű felhasználót, majd az adatbázisban megnéztük, hogy létrejött az adott nevű felhasználó, és megkapta az Admin (0) jogosultságot. A teszt sikeres volt.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/comment_delete_after2.png" width="100%"/><br>
  <b>30. ábra: Admin hozzáadása a felületen</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/comment_delete_after2.png" width="100%"/><br>
  <b>31. ábra: Admin hozzáadás előzménye az adatbázisban</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/comment_delete_after2.png" width="100%"/><br>
  <b>32. ábra: Admin hozzáadás eredménye az adatbázisban</b>
</p>
 
### User profil szerkesztés
Az adminok képesek a felhasználók profiljait szerkeszteni (keresztnév, vezetéknév). Ezt úgy teszteltük, hogy egy meglévő "Bella Goyette" nevű felhasználó nevét átírtuk "Bella GoyetteTeszt"-re, majd megnéztük, hogy az adatbázisban is létrejött-e a változás. A teszt sikeres volt.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/edit_profile_start1.png" width="100%"/><br>
  <b>33. ábra: Felhasználó szerkesztés a felületen</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/edit_profile_start2.png" width="100%"/><br>
  <b>34. ábra: Felhasználó szerkesztés előzménye az adatbázisban</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/edit_profile_after.png" width="100%"/><br>
  <b>35. ábra: Felhasználó szerkesztés eredménye az adatbázisban</b>
</p>


### User törlés
Az adminok képesek bármilyen felhasználót törölni. Ezt úgy teszteltük, hogy a "Reina Price" nevű felhasználót töröltük a webes felületen, majd megnéztük, hogy az adatbázisban is végbement-e a törlés, azaz az IsDeleted property átbillent-e egyes értékre. A teszt sikeres volt.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/delete_user_start1.png" width="100%"/><br>
  <b>36. ábra: Felhasználó törlése a felületen</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/delete_user_start2.png" width="100%"/><br>
  <b>37. ábra: Felhasználó törlés a előzménye az adatbázisban</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/teszt/delete_user_after.png" width="100%"/><br>
  <b>38. ábra: Felhasználó törlés a felületen eredménye az adatbázisban</b>
</p>
