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
  <b>2. ábra: Comment tábla részlet.</b>
</p>

## Standard User tesztesetek
### Regisztráció

A regisztráció a következő adatokkal történt:

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/registration.PNG" width="50%"/><br>
  <b>3. ábra: Regisztráció</b>
</p>

Ezt követően be is került az adatbázisba az új user:

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user_test/reg_db.PNG" width="100%"/><br>
  <b>4. ábra: User tábla regisztráció után</b>
</p>

### Bejelentkezés
### CAFF fájl feltöltés
### CAFF fájl letöltés
### Fájl keresés
### Megjegyzés hozzáadás
### Megjegyzés törlés
### Felhasználói adat módosítás
### Jelszó módosítás
### 