A rendszer architektúráját komponens diagramon, a CAFF fájlok feltöltését/ letöltéstét komponensek között együttműködést szekvencia diagramon keresztül mutatjuk be.

![Fájlkezelő rendszer komponens diagramja](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p1.png)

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

![Hibás regisztráció](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p2.png)

Ha nem talált a szerver a felhasználó által megadott e-mail címet a rendszerben, akkor mentés után a felületen ezt jelezzük a user-nek, és a belépés is sikeresen megtörténhet. Ezt a 7. ábra szemlélteti.

![Sikeres regisztráció](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p3.png)

Belépésnél ellenőriznünk kell, hogy a megadott e-mail címhez a beírt jelszó tartozik-e, és amennyiben igen, akkor a felhasználót beléptetjük a rendszerbe. Máskülönben hibaüzenetet kap a felhasználói felületen. Ezt a két folyamatot a 8. ábra és a 9. ábra mutatja meg.

![Sikertelen belépés](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p4.png)

![Felhasználói adatok lekérdezése](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p5.png)

Adminisztrátori bejelentkezést követően elérhetőek számára mind a rendszerbe regisztrált felhasználók és adataik, mind a felhasználók által feltöltött CAFF típusú fájlok, és a hozzá kapcsolódó adatok (pl: a képekhez fűzött megjegyzések). A bejelentkezést követően minden https kérést autentikáció előz meg, tehát minden elérhető endpoint csak adott jogok mellett adja vissza a kívánt eredményt. A felhasználói adatokat megjelenítő folyamat a 10. ábra szemlélteti.

![Adminisztrátor felhasználói adatokat kérdez le](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p6.png)

Az adminisztrátornak törölni is joga van mind felhasználót, mind CAFF típusú fájlt. Ezen folyamatot a 11. ábra mutatja be.

![Adminisztrátor felhasználót töröl a rendszerből](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p7.png)


Az egyszerű felhasználók számára külön oldalon elérhetőek a regisztrációkor megadott adatok. Ezeket szerkeszteni is tudja, többek között a jelszót is módosíthatja. Adminisztrátorok esetében is lehetőség van erre, egyetlen kivétel van ez alól, mégpedig a felhasználó jelszava. Ezen folyamatokhoz tartozó szekvencia diagramokat a 12. ábra és a 13. ábra dokumentálja.

![Felhasználói adatok módosítása](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p8.png)

![Adminisztrátor felhasználói adatokat módosít](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p9.png)

![CAFF fájl feltöltése](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p10.png)

![CAFF fájl feltöltése hibával](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p11.png)

![CAFF fájlok lekérése](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p12.png)

![CAFF letöltése](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p13.png)

![CAFF törlése](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p14.png)

![CAFF fájl adatainak módosítása](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p15.png)

![CAFF fájlhoz megjegyzés fűzése](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/architecture/K%C3%A9p16.png)
