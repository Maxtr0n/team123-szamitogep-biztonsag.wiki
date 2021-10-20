A rendszer architektúráját komponens diagramon, a CAFF fájlok feltöltését/ letöltéstét komponensek között együttműködést szekvencia diagramon keresztül mutatjuk be.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p1.png" />
</p>
<p align="center">
  <b>5. ábra: Fájlkezelő rendszer komponens diagramja</b>
</p>

## 3.1 A rendszer struktúrája

A rendszer több komponensből áll, amiket a 5. ábra jelenít meg. A felhasználók illetve adminisztrátorok számára az alábbi interfészek elérhetőek:

- _Felhasználói fiók létrehozása:_ Ezen az interfészen keresztül tudnak a felhasználók regisztrálni a rendszerbe.
- _Bejelentkezés:_ Ezen az interfészen keresztül tudnak a felhasználók és az adminisztrátorok is bejelentkezni a rendszerbe.
- _Felhasználói adat módosítása:_ Ezen az interfészen keresztül tudják a felhasználók a saját adataikat, illetve az adminisztrátorok mások adatait módosítani.
- _Felhasználói adat lekérdezése:_ Ezen az interfészen keresztül tudják a felhasználók a saját illetve az adminisztrátorok mások adatait lekérni.
- _Felhasználó törlése:_ Ezen az interfészen keresztül tudnak az adminisztrátorok felhasználót törölni a rendszerből.
- _CAFF fájlok lekérdezése:_ Ezen az interfészen keresztül kérdezhetők le a rendszerben lévő CAFF formátumú fájlok.
- _CAFF fájl feltöltése:_ Ezen az interfészen keresztül tudják a felhasználók a CAFF típusú fájljaikat feltölteni a rendszerbe.
- _CAFF fájl letöltése:_ Ezen az interfészen keresztül tudják a felhasználók a CAFF típusú fájlokat letölteni.
- _CAFF fájl törlése:_ Ezen az interfészen keresztül tudják a felhasználók a saját, az adminisztrátorok pedig bárki fájljait törölni.
- _CAFF fájl adatainak módosítása:_ Ezen az interfészen keresztül tudják a felhasználók a saját, az adminisztrátorok pedig bárki CAFF típusú fájljainak adatait módosítani.
- _CAFF fájlhoz megjegyzés fűzése:_ Ezen az interfészen keresztül tud egy felhasználó egy CAFF fájlhoz megjegyzést fűzni.

## 3.2 A rendszer viselkedése

A rendszer viselkedésének tervezéséhez minden use-case-hez külön-külön szekvencia diagramot készítettünk el. Az egyes eseteket az alábbi fejezetben részletezzük.

A hibás regisztrációhoz tartozó viselkedést a 6. ábra mutatja. A felhasználó a felületen megadja a szükséges adatokat, elsősorban az e-mail címet és a jelszót, amelyet továbbítunk a szerver felé. A szerver ellenőrzi, hogy van-e már a megadott adatokkal felhasználó a rendszerben, és ha igen, akkor hibaüzenetet küldd vissza a felületre.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p2.png" />
</p>
<p align="center">
  <b>6. ábra: Hibás regisztráció</b>
</p>

Ha nem talált a szerver a felhasználó által megadott e-mail címet a rendszerben, akkor mentés után a felületen ezt jelezzük a user-nek, és a belépés is sikeresen megtörténhet. Ezt a 7. ábra szemlélteti.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p3.png" />
</p>
<p align="center">
  <b>7. ábra: Sikeres regisztráció </b>
</p>

Belépésnél ellenőriznünk kell, hogy a megadott e-mail címhez a beírt jelszó tartozik-e, és amennyiben igen, akkor a felhasználót beléptetjük a rendszerbe. Máskülönben hibaüzenetet kap a felhasználói felületen. Ezt a két folyamatot a 8. ábra és a 9. ábra mutatja meg.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p4.png" />
</p>
<p align="center">
  <b>8. ábra: Sikertelen belépés</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p5.png" />
</p>
<p align="center">
  <b>9. ábra: Felhasználói adatok lekérdezése</b>
</p>

Adminisztrátori bejelentkezést követően elérhetőek számára mind a rendszerbe regisztrált felhasználók és adataik, mind a felhasználók által feltöltött CAFF típusú fájlok, és a hozzá kapcsolódó adatok (pl: a képekhez fűzött megjegyzések). A bejelentkezést követően minden https kérést autentikáció előz meg, tehát minden elérhető endpoint csak adott jogok mellett adja vissza a kívánt eredményt. A felhasználói adatokat megjelenítő folyamat a 10. ábra szemlélteti.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p6.png" />
</p>
<p align="center">
  <b>10. ábra: Adminisztrátor felhasználói adatokat kérdez le</b>
</p>

Az adminisztrátornak törölni is joga van mind felhasználót, mind CAFF típusú fájlt. Ezen folyamatot a 11. ábra mutatja be.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p7.png" />
</p>
<p align="center">
  <b>11. ábra: Adminisztrátor felhasználót töröl a rendszerből</b>
</p>


Az egyszerű felhasználók számára külön oldalon elérhetőek a regisztrációkor megadott adatok. Ezeket szerkeszteni is tudja, többek között a jelszót is módosíthatja. Adminisztrátorok esetében is lehetőség van erre, egyetlen kivétel van ez alól, mégpedig a felhasználó jelszava. Ezen folyamatokhoz tartozó szekvencia diagramokat a 12. ábra és a 13. ábra dokumentálja.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p8.png" />
</p>
<p align="center">
  <b>12. ábra: Felhasználói adatok módosítása</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p9.png" />
</p>
<p align="center">
  <b>13. ábra: [Adminisztrátor felhasználói adatokat módosít</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p10.png" />
</p>
<p align="center">
  <b>14. ábra: CAFF fájl feltöltése</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p11.png" />
</p>
<p align="center">
  <b>15. ábra: CAFF fájl feltöltése hibával</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p12.png" />
</p>
<p align="center">
  <b>16. ábra: CAFF fájlok lekérése</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p13.png" />
</p>
<p align="center">
  <b>17. ábra: CAFF letöltése</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p14.png" />
</p>
<p align="center">
  <b>18. ábra: CAFF törlése</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p15.png" />
</p>
<p align="center">
  <b>19. ábra: CAFF fájl adatainak módosítása</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p16.png" />
</p>
<p align="center">
  <b>20. ábra: CAFF fájlhoz megjegyzés fűzése</b>
</p>
