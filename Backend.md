# Környezet
A backend ASP.NET Core web API, a legújabb .net 6 LTS verzióval. A fejlesztéshez Visual Studio 2022 szükséges. 

Az adatbázis MS SQL, fejlesztéshez MS SQL Server Express-t használtunk managment toolnak a Microsoft SQL Server Management Studio-t. A fejlesztés korai szakaszában in memory db-t használtunk.

# Backend tesztelése a parserral együtt
A teszteléshez készült egy XUnit CAFFAdapterClient.Test projekt, amely integration teszteket végez a rendszeren. A tesztelés folyamatán előre felvett felhasználókat töltünk be és ezeke alapján hívjuk meg a konkrét teszteseket. A tesztelés során figyelmet kellett fordítani, hogy az adott tesztesetek lefutásának sorrendje nem garantált.

![](https://raw.githubusercontent.com/Maxtr0n/team123-szamitogep-biztonsag/main/images/caff-be-test.JPG)

