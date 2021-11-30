## Struktúra  
### Technológia

Az alkalamzás kliens részét Angular keretrendszer segítségével készítettük el. A design elemekhez ezenfelül Angular Material-t használtunk. Magát a webalkalmazást C# nyelven, Visual Studio segítségével hoztuk létre, azon belül az **ASP.NET Core with Angular** beépített template-et használtuk, így maga a klienshez tartozó forrás is a backend solution mellé került be. A teljes kliens megtalálható az [Angular kliens](https://github.com/Maxtr0n/team123-szamitogep-biztonsag/tree/main/CAFFAdapterClient/CAFFAdapterClient/ClientApp) mappában, és az angularhoz tartozó **ng serve** command line paranccsal külön is indítható, számunkra ezt a Visual Studio a szerver indítása után automatikusan megoldja.

### Felépítés
Minden, a felületen megtalálható oldalhoz külön Angular komponenst használtunk, továbbá elkülönítettük egymástól az Admin illetve a Standard User-hez tartozó felületeket is. Az áttekinthetőség érdekében az egyes, funkcionalitásban eltérő egységeket külön mappába vettük fel, a mappa nevében utalva arra, hogy milyen feladatot látnak el. A felépítést az alábbi ábra szemlélteti:
<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/common/file_system.PNG" width="20%"/><br>
  <b>1. ábra: Fájl rendszer.</b>
</p>  

### Regisztráció
Regisztrálni csak Standrad User tud, ahhoz, hogy új admint vehessünk fel, Adminként kell belépnünk, és ott manuálisan felvenni az új személy adatait. Meg kell adnunk a vezeték- és keresztnevünket, az email címünket és egy jelszót. A jelszóra az alábbi követelmények vonatkoznak:
- minimum 6 karakter hosszúság
- minimum egy nagybetű
- minimum egy kisbetű
- minimum egy szám
- minimum egy speciális karakter

Ez a validáció a backenden is megtörténik. Fontos, hogy az email címnek egyedinek kell lennie.

### Autentikáció
A felhasználók, legyen szó standard userről vagy adminról, a **Sign In** pagen jelentkezhetnek be. Fontos megjegyezni, hogy az előbbi csak a "User", utóbbi csak az "Admin" tabhoz tartozó formon keresztül léphet be. Belépést követően kapunk a szervertől egy JWT tokent, ami a felhasználót azonosítja, ennek segítségével érhetőek el a további kérések. Ezt a tokent a **sessionStorage-ben** tároljuk el, emelett nyilvántartjuk még a felhasználó id-ját és a szerepét (standard/admin) is. A **sessionStorage-ról** azt érdemes tudni, hogy tartalma 30 perc vagy böngésző bezárás után törlődik. A felhasználóhoz kapcsolódóan semmilyen szenzitív adatot nem tárolunk el, gondolunk itt a névre, az emailre vagy a jelszóra. A **Sign In** page az alábbi ábrákon látható:

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/common/user_login.PNG" width="100%"/>
  <b>2. ábra: User login.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/common/admin_login.PNG" width="100%"/>
  <b>3. ábra: Admin login.</b>
</p>

### Guards
Az úgynevezett guard-ok angular service-ként viselkednek. Feladatuk, hogy a felhasználót megakadályozzák abban, hogy az alkalmazás bizonyos felületeit elérhessék. Esetünkben például **ne férhessen hozzá a Standard User az Admin felületekhez**, akkor sem, ha esetleg tudomást szerez az oldalhoz tartozó URL-ről. De hasonlóan járunk el minden esetben, ha nem történt előzetes autentikáció, illetve nem a megfelelő szerepű user használná az oldalt. Eltérő guard-ot használunk mind az admin, mind a standard user felületekhez.

### HttpInterceptor
A szerver felé történő kérések esetén a legtöbb esetben szükség van arra, hogy a Header-ben feltüntessük a belépéskor válaszként visszakapott JWT tokent. Ezt egy, a HttpInterceptor interfészt implementáló objektum segítségével könnyen megtehetjük, így nem kell minden egyes hívásnál expilict megadni az autorizáció típusát a request headerben.  
A kérésekre kapott választ is ellenőrizhetjük. Esetükben 401 (Unauthorized) státuszkódú válasz esetén automatikusan visszairányítjuk a user-t a bejelentkező oldalra, és a sessionStorage tartalmát is töröljük.

## User pages
### Caff Images page
A Standard felhasználó számára két oldalt jelenítünk meg: a **Caff Images** és a **Profile** page-et. Az elsőnél az összes felhasználó összes feldolgozás utáni CAFF fájlját tekinthetjük meg, a másodiknál csak a saját fáljainkat. A _Caff Images_ pagen felül a kereső segítségével szűrhetünk a felhasználó nevére vagy leírásra kis- és nagybetűtől függetlenül. Egy caff fájlhoz hozzátartozik a létrehozó felhasználó neve (4.ábrán: **Bianka Cassin**), a CAFF-hoz tartozó rövidebb leírás (**"Quia quos soluta a."**), az _i_ gombra kattintva a **metadata** információk (), a feldolgozás utáni gif, a kártya alsó felén pedig bal oldalon egy **Comments** gomb, ami a kommenteket tartalmazó dialógusablakot hozza fel (5.ábra), jobb oldalon pedig a letöltés gomb. A saját kommentünknél található egy kis szemetes ikon, amivel törölhetjük az adott kommentet megerősítést követően (6.ábra).

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user/caff_images.PNG" width="100%"/>
  <b>4. ábra: Caff Images page.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user/metadata.PNG" width="100%"/>
  <b>5. ábra: Metadata.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user/comments_dialog.PNG" width="100%"/>
  <b>6. ábra: Kommentek dialógus.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user/delete_comment.PNG" width="100%"/>
  <b>7. ábra: Komment törlése.</b>
</p>

### Profile page
A profil részleteit tartalmazó oldalon felül található egy kis rész, ami a felhasználó regisztrációkor megadott adatait tünteti fel. Ezen kártya jobb oldalán találhatók az **Edit** illetve a **Change password** gombok, első segítségével módosítható a vezeték- és/vagy a keresztnév (8.ábra), másodikkal a jelszó (9.ábra). Ezek alatt az **Upload CAFF file** gomb, ami egy dialógust dob fel. Láthatunk példát sikeres (10.ábra) és sikertelen (11.ábra) fájl előnézetre is.  
Alatta találhatóak a saját caff fájljaink egy apróbb felbontásban, ezen szerkeszthetjük a leírást (12.ábra), valamint törölhetjük is azt (13.ábra).

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user/user_profile.PNG" width="100%"/>
  <b>8. ábra: Profile page.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user/edit_profile_dialog.PNG" width="100%"/>
  <b>9. ábra: Adatok módosítása.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user/ch_pw_dialog.PNG" width="100%"/>
  <b>10. ábra: Jelszó módosítása.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user/valid_caff_preview.PNG" width="100%"/>
  <b>11. ábra: Sikeres előnézet.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user/bad_caff_error.PNG" width="100%"/>
  <b>12. ábra: Sikertelen előnézet.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user/edit_description.PNG" width="100%"/>
  <b>13. ábra: Caff leírás szerkesztése.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/user/delete_gif.PNG" width="100%"/>
  <b>14. ábra: Caff törlése.</b>
</p>

## Admin pages
### Caff Images page
Az Admin felhasználó számára két oldalt jelenítünk meg: a **Caff Images** és a **Users** page-et. Az elsőnél az összes felhasználó összes feldolgozás utáni CAFF fájlját tekinthetjük meg, a másodiknál az összes felhasználót, és azok adatait. A _Caff Images_ pagen felül a kereső segítségével szűrhetünk a felhasználó nevére vagy leírásra kis- és nagybetűtől függetlenül. Egy caff fájlhoz hozzátartozik a létrehozó felhasználó neve (15. ábrán: **Mina Emard**), a CAFF-hoz tartozó rövidebb leírás (**"Provident ut occaecati..."**), az _i_ gombra kattintva a **metadata** információk (), a feldolgozás utáni gif, a kártya alsó felén pedig bal oldalon egy **Comments** gomb, ami a kommenteket tartalmazó dialógusablakot hozza fel (16. ábra), jobb oldalon pedig a letöltés és törlés gomb. A törlés gombbal az admin bármelyik Caff képet törölheti az adatbázisból. Emellett az admin a kommenteknél található kis szemetes ikonnal törölheti az adott kommentet megerősítést követően (17. ábra).

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/admin_caff_images.PNG" width="100%"/>
  <b>14. ábra: Caff Images page.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/admin_metadata.PNG" width="100%"/>
  <b>15. ábra: Metadata.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/admin_comments.PNG" width="100%"/>
  <b>16. ábra: Kommentek dialógus.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/admin_delete_comment.PNG" width="100%"/>
  <b>17. ábra: Komment törlése.</b>
</p>

### Users page
A Users oldalon az admin az összes felhasználót megtekintheti. (18. ábra) Egy felhasználóhoz hozzátartozik a keresztneve, vezetékneve, email címe, és szerepe. Egy felhasználó szerepe az alkalmazásunkban a következők lehetnek: Standard - ez a sima felhasználó, vagy Admin - ez az adminisztrátor szerepű felhasználó.  A felül található Add Admin gomb segítségével új adminisztrátort is hozzá lehet adni.(19. ábra) A felhasználó kártyák jobb oldalán az Edit profile gombbal az admin a felhasználó profilját tudja szerkeszteni. (20. ábra) A Delete profile gombbal pedig a felhaszálót tudja törölni az adatbázisból. (21. ábra)

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/admin_users.PNG" width="100%"/>
  <b>18. ábra: Users page.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/admin_add_admin.PNG" width="100%"/>
  <b>19. ábra: Admin hozzáadása.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/admin_edit_profile.PNG" width="100%"/>
  <b>20. ábra: Felhasználói profil szerkesztése.</b>
</p>

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/frontend/admin/admin_delete_profile.PNG" width="100%"/>
  <b>21. ábra: Felhasználó törlése.</b>
</p>