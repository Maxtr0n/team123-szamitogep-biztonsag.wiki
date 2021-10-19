
***
Az online áruház elkészítésének első lépéseként meg kell határoznunk egyes követelményeket, amelyeket a rendszerrel szemben szeretnénk támasztani. Ide tartoznak a funkcionális és a biztonsági követelmények is. Előbbit leírással és szemléltetésképpen UML use case diagramokkal szeretnénk bemutatni. A biztonsági követelmények ismertetéséhez és meghatározásához a Threat, Risk, Vulnerability Analysis módszert használjuk.

## Funkcionális követelmények

A rendszernek többféle felhasználóját különböztetjük meg: az átlagos usert („Felhasználó”) és az admint („Adminisztrátor”). A felhasználási opciókat az 1. ábra és a 2. ábra mutatja. Lehetőségeik a következők:
- Felhasználó tud:  
    - regisztrálni a rendszerbe
    - regisztrációt követően belépni a rendszerbe
    - belépést követően CAFF fájlokat
        - feltölteni
        - letölteni
        - mások által feltöltött fájlok között keresni
        - mások által feltöltött fájlokhoz megjegyzést fűzni
    - a saját adataihoz kapcsolódó módosításokat végezni
        - felhasználói adatok
        - saját CAFF fájlok
- Adminisztrátor tud:
    - adatokat módosítani
    - adatokat törölni a rendszerből
<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/fig1.png" />
</p>
<p align="center">
  <b>A figure: Adminisztrátorokhoz köthető use-case-ek</b>
</p>
<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/fig2.png" />
</p>
<p align="center">
  <b>2. ábra: Felhasználókhoz köthető use-case-ek</b>
</p>  
  
## Biztonsági követelmények és célok

A funkcionális követelmények ismeretében nagy vonalakban fel tudjuk vázolni a rendszert és annak környezetét, ahogy azt a 3. ábra mutatja. Az online áruházzal interakcióba lépő feleket két csoportba oszthatjuk, a felhasználókra és az adminisztrátorokra. Mivel a tőlük érkező kéréseket és viselkedésüket nem tudjuk befolyásolni, ezért az ő interakcióik bizalmi kérdéseket vetnek fel, ezt a bizalmi határt a piros szaggatott vonal jelzi az ábrán. A rendszer megvalósításához szükség van arra, hogy az áruház tárolja a regisztrált felhasználók adatait, valamint a rendszerbe feltöltött CAFF fájlokat. Ezen adatok között pedig kapcsolat áll fent. A rendszernek számon kell tartania, hogy melyik fájlt melyik felhasználó töltötte fel, valamint az egyes CAFF fájlokhoz fűzött megjegyzések tárolásáról is gondoskodni kell.

Az online áruház alkalmazás biztonsági követelményeit hat nagy kategóriába sorolhatjuk: CIA és AAA. Az egyes kategóriákhoz az alábbi követelményeket határozhatjuk meg:
- Bizalmasság (confidentiality)
    - A felhasználók személyes adatait csak ők maguk és az adminisztrátorok ismerhetik meg. Az adminisztrátoroknak biztosítani kell a megismerhetőséget, hogy szükséges beavatkozás esetén azonosítani tudjanak felhasználókat.
- Integritás (integrity)  
    - A felhasználók csak saját adataikat módosíthatják.  
    - A felhasználók csak a saját feltöltéseiket módosíthatják, törölhetik.  
    - A felhasználók csak a saját megjegyzéseiket törölhetik.  
    - Az adminisztrátorok bármelyik felhasználó feltöltéseit és adatait módosíthatják vagy törölhetik.

<p align="center">
  <img src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/fig3.png" />
</p>
<p align="center">
  <b>3. ábra: Az online áruház és környezete</b>
</p>
 
- Elérhetőség (availability)
    - A felhasználók bármikor hozzáférhetnek a rendszerhez.
    - A felhasználók bármely másik felhasználó (beleértve saját magát is) feltöltéséhez fűzhetnek megjegyzést.
    - A felhasználók böngészhetnek az összes feltöltött CAFF fájl között és le is tölthetik őket.
- Autentikáció (authentication)
    - A felhasználók csak regisztráció után tudnak bejelentkezni.
    - A felhasználók csak bejelentkezés után tudják használni a rendszert.
    - Az adminisztrátorok csak bejelentkezés után férnek hozzá a rendszerhez.
- Autorizáció (authorization)
    - A feltöltés, megjegyzés írása a felhasználók szerepköre, míg az adatok és felhasználói fiókok kezelése az adminisztrátoroké, kivéve a felhasználók saját adatait, feltöltéseit és megjegyzéseit, melyeket ők maguk is módosíthatnak.
- Auditing
    - Felhasználók és adminisztrátorok tevékenységeinek naplózása.

## Threat assessment

A threat assessment két nagyobb részből áll össze: assetek azonosítása és az assetekre leselkedő veszélyek azonosítása. Az assetek megállapításához a use case-ek és a biztonsági követelmények elemzése szükséges, a veszélyek azonosításában pedig a STRIDE keretrendszer fog segíteni.

### Assetek megállapítása

A Threat, Risk, Vulnerability Analysis során háromfajta assetet különítünk el:

- fizikai asset (pl. hardver elemek)
- emberi asset (felhasználók, adminisztrátorok)
- logikai asset (adatok és információk tárolása, feldolgozása)

A felhasználók a 2. ábra alapján tudnak regisztrálni, bejelentkezni, adataikat módosítani, CAFF fájlok között böngészni, azokat fel-és letölteni, valamint megjegyzéseket írni. Ezen funkciók megvalósításához biztosan szükség lesz fizikai assetekre, szerver számítógépre, ahol az alkalmazás fut és ahol a fájlokat és az adatokat tároljuk. Emellett a távoli elérést biztosító hálózati eszközökre is szükségünk lesz.

A logikai assetek meghatározásához végig kell gondolni a use case-ek megvalósításához szükséges adatfolyamot. Mivel a rendszert távolról szeretné elérni több felhasználó, ezért úgy döntöttünk, hogy webes klienssel, böngészőben fogjuk megjeleníteni a felhasználói felületet, ehhez pedig szükséges egy webszerver komponens a kérések kiszolgálására. Mivel minden interakciót a bejelentkezés előzi meg, ezért szükségünk lesz egy autentikációs komponensre. Ennek a komponensnek pedig szüksége van a felhasználói adatokra, melyek tárolása a szerver gépen fog történni, a felhasználói fiókokat kezelő komponens álltal. Ahhoz, hogy a felhasználók CAFF fájlokat tudjanak fel-és letölteni, valamint hozzászólásokat írni és módosítani szükségünk van egy CAFF fájlokat kezelő komponensre. Funkcionális és biztonsági követelmény is, hogy a felhasználók csak a saját adataikat és CAFF fájlokat tudják módosítani, ezért szükség van a két információ összekötésére. Az adminisztrátorok hatáskörével együtt a felhasználók hatáskörét is kezelni kell, ehhez egy hozzáférésvédelmi komponenst fogunk készíteni.

Kétféle emberi assetet tudunk azonosítani, a felhasználókat és az adminisztrátorokat.
<p align="center">
  <img width="1000" src="https://github.com/Maxtr0n/team123-szamitogep-biztonsag/blob/main/images/fig4.png" />
</p>
<p align="center">
  <b>4. ábra: A rendszer adatfolyam ábrája</b>
</p>

### Támadó modell kidolgozása

A támadó modell kidolgozásához számba kell vennünk az egyes assetek potenciális gyengeségeit és az azokra leselkedő veszélyeket. A veszélyforrások rendszerezéséhez segítséget nyújt a STRIDE keretrendszer, melynek elemei a következők:

- Megszemélyesítés (spoofing)
- Hamisítás (tampering)
- Tevékenység letagadása (repudation)
- Információ szivárgás (information disclosure)
- Szolgáltatás-megtagadás (denial of service)
- Jogosultsági szint emelése (elevation of privilege)

Az egyes veszélyforrás kategóriákat összerendelhetjük az adatforrás diagram (4. ábra) egyes elemeivel. A támadó modell összeállításához különböző támadási szcenáriókat, ún. abuse case-eket sorolunk fel.

Megszemélyesítéssel kapcsolatos veszélyek forrása lehet bármilyen külső szereplő – például elképzelhető, hogy egy külső támadó adminisztrátornak vagy regisztrált felhasználónak adja ki magát, az ő neveikben próbálnak meg kéréseket intézni a rendszer felé. Például egy felhasználó megpróbál CAFF fájlokat törölni (ezt csak az adminisztrátor tud) vagy egy teljesen külső felhasználó megpróbál CAFF fájlt feltölteni egy már regisztrált felhasználó nevében.

Hamisítás akkor következhet be, ha valamely belső folyamat sérülékenységét használják ki a támadók, ezzel megváltoztatva egyes komponensek viselkedését. Így hamis adatokat helyezhetnek el az adatbázisban, manipulálhatják az egyes kéréseket, például egy sikertelen bejelentkezési kísérletet sikeresnek jeleznek vissza.

Tevékenység letagadásáról akkor beszélhetünk, ha egy felhasználó képes úgy módosításokat végbe vinni a rendszeren, hogy azokat később nem tudja a rendszer az adott felhasználóhoz kötni.

Információ szivárgással kapcsolatos veszélyek forrása lehet egy rosszul konfigurált adatbázis-komponens, vagy egy-egy könnyen feltörhető felhasználói/adminisztrátori jelszó léte. Érdemes a regisztrációkor kellően bonyolult jelszót elvárni a felhasználóktól, így biztosítva, hogy illetéktelenek ne férhessenek könnyen hozzá a fiókokhoz, és azokon keresztül a rendszer egyes elemeihez.

Szolgáltatás-megtagadás esetén egy vagy több komponens megtagadja a válaszadást, ezáltal megbénítva az egész rendszert. Mivel a rendszerünk szempontjából minden komponens kritikus (egyik nélkül sem működhet a rendszer egésze), így nem engedhetjük meg egyik részegység kimaradását sem.

Mivel rendszerünk megkülönböztet ismeretlen, regisztrált és adminisztrátori felhasználókat, így figyelni kell arra, hogy az egyes szintek között ne lehessen átjárás: egy felhasználó ne tudjon magának adminisztrátori privilégiumokat adni és így egyes, számára addig rejtett funkcionalitáshoz hozzáférni. Ez kicsit visszacsatol a megszemélyesítéssel kapcsolatos veszélyekre, ugyanakkor a felhasználói szint emelése során nem egy-egy kérés idejére emelkedik egy felhasználó jogköre, hanem „véglegesen&quot;.

## Szükséges biztonsági funkcionalitások

A biztonsági követelmények kiegészítéséhez többféle biztonsági funkcionalitás megtervezése, implementálása és tesztelése szükséges. A szükséges funkcionalitások listáját a biztonsági követelmények és az abuse case-ek elemzésével kaphatjuk meg.

A rendszer használatához autentikációt kell megvalósítanunk. Mivel a rendszerünk webes hozzáférésen alapul, így célszerű jelszó alapú autentikációt választani.

A felhasználókhoz két szerepkör tartozhat: „normál&quot; felhasználó vagy adminisztrátor. Az egyes tevékenységek csak bizonyos szerepkörbe tartozó felhasználók számára elérhetőek, ezért a tevékenységek elvégzése előtt ellenőrizni szükséges, hogy az adott felhasználó jogosult-e az adott művelet elvégzésére (pl. egy CAFF fájl törlésére). Ehhez szerepkör alapú autorizációs mechanizmus implemetálása szükséges. Érdemes lehet minden kérésbe egy egyedi autorizációs kódot építeni (melyet a bejelentkezéskor generálunk és adunk vissza a kliens felé), mely a szerver oldalon ellenőrizhető, ezzel elkerülve a megszemélyesítés lehetőségét.

Mivel egy adminisztrátor mindenhez hozzáférhet a rendszerben, így az ő tevékenységük naplózása kiemelt fontosságú. Amennyiben minden felhasználó minden tevékenységét naplózzuk, azzal a tevékenység megtagadás lehetőségét minimalizálhatjuk.

A felhasználók személyes adatait, jelszavait védenünk kell a szivárgás és illetéktelen hozzáférés ellen. Az adatátvitel során ezeket az adatokat titkosítani szükséges, a jelszavakat pedig a tárolás során is titkosítva kell tárolni. A fiókokhoz tartozó jelszavaknál érdemes szabályokat megadni a kellő bonyolultság elérése érdekében (pl. minimum 8 karakter, kis- és nagybetűt is tartalmazó jelszavakat fogadjunk csak el).
***
