Az online áruház elkészítésének első lépéseként meg kell határoznunk egyes követelményeket, amelyeket a rendszerrel szemben szeretnénk támasztani. Ide tartoznak a funkcionális és a biztonsági követelmények is. Előbbit leírással és szemléltetésképpen UML use case diagramokkal szeretnénk bemutatni. A biztonsági követelmények ismertetéséhez és meghatározásához a Threat, Risk, Vulnerability Analysis módszert használjuk.

## FUNKCIONÁLIS KÖVETELMÉNYEK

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

 
1. ÁBRA: ADMINISZTRÁTOROKHOZ KÖTHETŐ USE CASE-EK

 
2. ÁBRA: FELHASZNÁLÓKHOZ KÖTHETŐ USE CASE-EK

2.2. BIZTONSÁGI KÖVETELMÉNYEK ÉS CÉLOK
