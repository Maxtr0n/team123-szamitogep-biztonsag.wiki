A rendszer tesztelését két nagyobb csoportra oszthatjuk: a funkcionális tesztekre, amelyek segítségével a rendszer helyes működését és hibamentességét fogjuk tesztelni, illetve a biztonsági tesztekre, amelyek segítségével meggyőződhetünk arról, hogy a rendszer kielégíti a biztonsági követelményeket.
# Funkcionális tesztelés
Funkcionális teszteléshez elsősorban End-to-End (E2E) teszteket használunk, amelyek segítségével a teljes rendszer működésének helyességét tesztelni tudjuk.
# Biztonsági tesztelés
## Coding standard
A backend-et C# nyelven .NET platformon készítjük el, így ott a Microsoft által ajánlott _Secure coding guidelines_-t fogjuk követni.
A C/C++ nyelven készített parserünk elkészítéséhez a _SEI CERT Coding Standards_-ot választottuk.
## Statikus elemző
A manuális code review alkalmazása mellett statikus elemzőt is tervezünk használni, a rendszer hibáinak és biztonság kritikus pontjainak megtalálására. Statikus elemzőnek a **SonarQube** és a hozzá tartozó **SonarLint** IDE kiegészítőt választottuk, mivel a legnépszerűbb nyelveket és IDE-ket is támogatja. A SonarQube statikus elemző segít fenntartani a kód minőségét és biztonsági problémákra is felhívja a figyelmet. A SonarQube figyelembe veszi az **OWASP Top 10**, a **CWE Top 25 2019** és a **CWE Top 25 2020** sérülékenységi listákat is.
Mivel a C/C++ statikus elemzéshez a SonarQube fizetett licenszére van szükség, ezért ehhez az ingyenes és nyílt forráskódú **Cppcheck** szoftvert tervezzük használni.
## Natív CAFF parser dinamikus tesztelése
A natív komponensünket memóriaszivárgás ellen a [_valgrind_](https://www.valgrind.org/) nevű eszközzel tervezzük tesztelni. A komponens a CAFF bemeneten invalid formátumú fájlt is kaphat, ezért tesztelni szükséges rossz formátumú (esetlegesen rosszindulatú) CAFF fájlok ellen. Ehhez az [_American Fuzzy Lop_](https://github.com/google/AFL) nevű fuzzing eszközt fogjuk használni.