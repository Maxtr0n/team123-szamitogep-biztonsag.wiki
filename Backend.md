### Környezet
A backend ASP.NET Core web API-val, a legújabb .NET 6 LTS verzióval készült. A fejlesztéshez Visual Studio 2022 használtunk. 

Az adatbázis MS SQL, fejlesztéshez MS SQL Server Express-t használtunk, managment toolnak a Microsoft SQL Server Management Studio-t. A fejlesztés korai szakaszában in memory db-t használtunk.

### Adatbázis kezelés
Az adatbázist C# kódból Entity Framework Core 6 segítségével érjük el. Nem használunk direkct SQL query-ket csak LINQ to Entities lekérdezéseket, melyek a hagyományos SQL lekérdezésekhez képest nem string manipulációkkal dolgoznak, így az SQL injection támadások elkerülhetők. 

### Hibakezelés
Egy központi hibakezelő middleware gondoskodik róla, hogy bármilyen, az alkalmazásban keletkezett hiba ne kerüljön vissza a felhasználó számára API híváson keresztül, erről a felhasználó ilyenkor egy általános hibaüzenetet kap, de semmilyen esetben sem a teljes részletes leírást. 

### Felhasználókezelés, autentikáció, autorizáció

A felhasználókezelésre a Microsoft.AspNetCore.Identity csomagot használjuk, a felhasználó tárolása a beépített osztálykönyvtárak segítségével történik. A frontend a backend felé JWT tokenek segítségével autentintikál és az autorizáció is ez alapján történik, a benne szereplő role alapján.

### Backend tesztelése a parserral együtt
A teszteléshez készült egy XUnit CAFFAdapterClient.Test projekt, amely integration teszteket végez a rendszeren. A tesztelés folyamatán előre felvett felhasználókat töltünk be és ezekre hívjuk meg a konkrét teszteseteket. A tesztelés során figyelmet kellett fordítani arra, hogy az adott tesztesetek lefutásának sorrendje nem garantált.

![](https://raw.githubusercontent.com/Maxtr0n/team123-szamitogep-biztonsag/main/images/caff-be-test.JPG)

