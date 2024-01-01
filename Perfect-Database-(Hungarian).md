Sure, here is the Hungarian translation of the provided text:

---

# Hogyan Tölthető le és Használható a Tökéletes Adatbázis

[![Angol](https://img.shields.io/badge/English-blue.svg)](Perfect-Database)
[![Német](https://img.shields.io/badge/Deutsch-deepgreen.svg)](https://github.com/calcitem/Sanmill/wiki/Perfect-Database-(German))
[![Magyar](https://img.shields.io/badge/Magyar-red.svg)](https://github.com/calcitem/Sanmill/wiki/Perfect-Database-(Hungarian))
[![Spanyol](https://img.shields.io/badge/Español-red.svg)](https://github.com/calcitem/Sanmill/wiki/Perfect-Database-(Spanish))
[![Portugál](https://img.shields.io/badge/Português-deepgreen.svg)](https://github.com/calcitem/Sanmill/wiki/Perfect-Database-(Portuguese))
[![Orosz](https://img.shields.io/badge/Русский-blue.svg)](https://github.com/calcitem/Sanmill/wiki/Perfect-Database-(Russian))
[![Kínai](https://img.shields.io/badge/简体中文-red.svg)](https://github.com/calcitem/Sanmill/wiki/Perfect-Database-(Chinese))
[![Kínai](https://img.shields.io/badge/繁體中文-blue.svg)](https://github.com/calcitem/Sanmill/wiki/Perfect-Database-(Traditional-Chinese))

## Bevezetés

Ez a Wiki arra hivatott, hogy útmutatót nyújtson a felhasználóknak a [tökéletes adatbázis](http://compalg.inf.elte.hu/~ggevay/mills/index.php) letöltéséhez és használatához a Kilenc Malom és a Tizenkét Malom játékhoz, támogatást nyújtva az Android, iOS, Windows és Linux verziókhoz. Meg kell jegyezni, hogy az adatbázis az alapvető szabályokhoz van optimalizálva; a nem szabványos szabálykészletek alkalmazása csökkentheti a játékerőt.

## Az Adatbázis Letöltése

Adatbázis Letöltési Link: Kattintson az alábbi linkre a tökéletes adatbázis letöltéséhez szükséges torrent fájlhoz.

- [Standard Ultra-erős Adatbázis](http://compalg.inf.elte.hu/~ggevay/mills/dl.php?file=Malom_Standard_Ultra-strong_1.1.0.torrent) (12 GB tömörítve, 78 GB tömörítetlen) - Ez a teljes adatbázis fájl meglehetősen nagy. Kezdeti tapasztalatokhoz kezdhet ezzel a kisebb verzióval: [strong.zip](https://github.com/calcitem/Sanmill/files/13765262/strong.zip) (egy kis verzió).
- [Morabaraba (FBD) Ultra-erős Adatbázis](http://compalg.inf.elte.hu/~ggevay/mills/dl.php?file=Malom_Morabaraba_Ultra-strong_1.1.0.torrent) (41 GB tömörítve, 324 GB tömörítetlen) (FBD azt jelenti, hogy Teljes Tábla döntetlent eredményez)

Fájl Letöltése: Használja a letöltött torrent fájlt az adatbázis fájlokhoz való hozzáférés és a letöltés befejezéséhez.

## Konfigurációs Lépések

### Androidra

**Átvitel az Eszközre**: Másolja az letöltött `.secval`, `.statistics` és `.sec2` fájlokat az Android eszköz tárhelyén található `Android\data\com.calcitem.sanmill\files\strong` könyvtárba. Győződjön meg arról, hogy a másolt fájlok közvetlenül a

 `strong` könyvtárban vannak elhelyezve, amely pontosan `strong`-nak kell lennie (**NEM** `Strong`), ha még nem létezik. Továbbá győződjön meg arról, hogy nincsenek alkönyvtárak a `strong` könyvtáron belül.

**Figyelmeztetés:** Az `Android\data\com.calcitem.sanmill` könyvtár törlődik, ha eltávolítja az alkalmazást. Fontolja meg a `strong` könyvtár biztonsági mentését az eltávolítás előtt. Azonban ez a könyvtár nem törlődik, ha csak frissíti az alkalmazás verzióját.

### iOS-re

**Átvitel az Eszközre**: Kövesse ezeket a lépéseket a `.secval`, `.statistics` és `.sec2` fájlok iOS eszközre történő átviteléhez:

1. **Kicsomagolás és Átnevezés**: A letöltés után csomagolja ki a fájlokat. Nevezze át a tartalmazó könyvtárat `strong`-ra. Győződjön meg arról, hogy a név pontosan `strong` (kisbetűs, **NEM** `Strong`).

2. **Áthelyezés iOS Eszközre**:
   - Nyissa meg a Finder-t a Mac-en.
   - Csatlakoztassa az iPhone-ját vagy iPad-jét a Mac-hez.
   - Az eszköz megjelenik a Finder oldalsávjában a "Helyek" alatt.
   - Kattintson az eszközre annak megnyitásához.
   - A Finder ablak felső menüjében válassza a `Fájlok` lehetőséget.
   - Görgessen le a `Mill` alkalmazás megtalálásáig a listán.
   - Húzza át és ejtse a `strong` könyvtárat a `Mill` mappába.

3. **Könyvtár Szintjének Ellenőrzése**: Győződjön meg arról, hogy a `strong` könyvtár közvetlenül a `Mill` mappa alatt helyezkedik el. Ugyanazon a könyvtárszinten kell lennie, mint a `Sanmill` mappának, ha ilyen mappa létezik.

**Emlékeztető**: Győződjön meg arról, hogy az eszköze feloldva van, és hogy engedélyezte a Mac számára az eszköz elérését, ha arra kéri. Ha nem látja az eszközét a Finderben, kapcsolja le és csatlakoztassa újra, és győződjön meg arról, hogy megbízik a számítógépben az iOS eszközén.

### Windowsra

**Fájl Átvitel**: Másolja az letöltött `.secval`, `.statistics` és `.sec2` fájlokat a "Dokumentumok" könyvtárban található `strong` mappába. Ha a `strong` mappa nem létezik, hozzon létre egyet, biztosítva, hogy a név pontosan `strong` (**NEM** `Strong`), és győződjön meg arról, hogy nincsenek alkönyvtárak a `strong` mappán belül.

**Kezelés Elégtelen Hely Esetén Szimbolikus Linkekkel**: Ha a "Dokumentumok" mappája helyén lévő lemezterület elégtelen, létrehozhatja a tényleges `strong` mappát egy másik lemezen, és létrehozhat egy szimbolikus linket hozzá a "Dokumentumok" könyvtárban.

Például:
1. Hozzon létre egy mappát egy másik meghajtón (például az `E:` meghajtón), az `E:\Std_DD_89adjusted` útvonalon.
2. Helyezze a `.secval`, `.statistics` és `.sec2` fájlokat az `E:\Std_DD_89adjusted` mappába.
3. Nyissa meg a Parancssort (adminisztrátorként).
4. Feltételezve, hogy a "Dokumentumok" mappájának valós útvonala `D:\users\user\Documents`, hajtsa végre a következő parancsot:

   ```cmd
   mklink /D "D:\users\user\Documents\strong" "E:\Std_DD_89adjusted"
   ```

   Ez a parancs egy `strong` nevű szimbolikus linket hoz létre `D:\users\user\Documents`-ben, amely az `E:` meghajtón található `E:\Std_DD_89adjusted` `strong` mappára mutat.

### Linuxra

**Fájl Átvitel**: A `.secval`, `.statistics` és `.sec2` fájlok Linux rendszeren történő átviteléhez kövesse ezeket a lépéseket:

1. **Keresse meg vagy Hozza létre a `strong` Mappát**: A `strong` mappának a felhasználó otthoni könyvtárában kell lennie, általában a `~/Documents` alatt. Ha ez a mappa nem létezik, hozza létre a következő parancs segítségével a terminálban:
   
   ```bash
   mkdir -p ~/Documents/strong
   ```

   Biztosítsa, hogy a mappa neve pontosan `strong` (**NEM** `Strong`). A kis- és nagybetűk fontosak a Linux fájlrendszerekben.

2. **Másolja a Fájlokat**: Másolja a letöltött fájlokat a `strong` mappába. Ezt megteheti a parancssorban vagy egy fájlkezelővel. Parancssor használata esetén:

   ```bash
   cp Std_DD_89adjusted/*.secval Std_DD_89adjusted/*.statistics Std_DD_89adjusted/*.sec2 ~/Documents/strong/
   ```

   Cserélje le a `Std_DD_89adjusted`-et az Ön fájljainak tényleges útvonalára.

3. **Ne Legyenek Alkönyvtárak**: Győződjön meg arról, hogy nincsenek alkönyvtárak a `strong` mappán belül. Az összes fájlnak közvetlenül ebben a mappában kell lennie.

**Kezelés Elégtelen Hely Esetén Szimbolikus Linkekkel**: Ha korlátozott hely áll rendelkezésre az otthoni könyvtárában, létrehozhat egy szimbolikus linket a `strong` mappához, amely egy másik partíción vagy meghajtón található. Így teheti:

1. Hozzon létre egy mappát egy másik helyen (például egy másik csatlakoztatott meghajtón vagy partíción). Például:
   
   ```bash
   mkdir /mnt/other_partition/Std_DD_89adjusted
   ```

2. Mozgassa vagy másolja át a `.secval`, `.statistics` és `.sec2` fájlokat erre az új helyre.

3. Hozzon létre egy szimbolikus linket a `~/Documents` könyvtárában, amely erre az új `strong` mappára mutat:

   ```bash
   ln -s /mnt/other_partition/Std_DD_89adjusted ~/Documents/strong
   ```

   Ez a parancs összeköti a `/mnt/other_partition/Std_DD_89adjusted` `strong` mappát egy szimbolikus linkkel a `~/Documents` könyvtárában. A rendszer ú

gy kezeli a szimbolikus linket, mintha az a tényleges mappa lenne.

**Megjegyzés**: Győződjön meg arról, hogy rendelkezik a szükséges engedélyekkel a mappák és szimbolikus linkek létrehozásához a választott helyeken. Szükség esetén használja a `sudo`-t adminisztratív jogosultságokhoz. Emlékezzen arra is, hogy cserélje le a példautakat a rendszerére vonatkozó tényleges utakkal.

## Részleges Fájlhasználat Korlátozott Tárhely Esetén

Ha korlátozott a lemez vagy tárhely kapacitása, választhatja csak a `.sec2` fájlok egy részének másolását a könyvtárba. A játék az `.sec2` fájlok adatait fogja használni, ha azok megtalálhatóak. Ha az `.sec2` fájlok nem állnak rendelkezésre, a játék visszatér a hagyományos mesterséges intelligenciához.

## A Tökéletes Adatbázis Használata

Miután elvégezte a fent említett lépéseket, a Malom játék automatikusan betölti a tökéletes adatbázist, javítva a játékélményt nagyobb pontossággal.

Amikor a `General Settings -> AI's playstyle -> Algorithm` opció **nem** van `Random`-ra állítva, a program először az adott Algoritmust használja a lépés kiszámításához. Ez a számítás gyakran időbe telik, attól függően, hogy milyen a `Difficulty level` és az `AI thinking time` beállítások. Miután megkapta az eredményt, azt összeveti a Tökéletes Adatbázissal. Ha ez egy olyan lépés, amit a Tökéletes Adatbázis tökéletesnek tekint, akkor azt a lépést hajtja végre, és egy `+` jelet ad hozzá a robot ikon jobb alsó sarkához. Ha a Tökéletes Adatbázis nem tekinti tökéletes lépésnek, akkor a tökéletes lépést hajtja végre az AI által kiszámított lépés helyett. Ebben az esetben egy vödör ikon váltja fel a robot ikont. Ha az hiányzó fájlok miatt a Tökéletes Adatbázist nem lehet használni a lépés tökéletességének ellenőrzésére, akkor az eredeti robot ikon jelenik meg változatlanul.

Ha az Algoritmus opciót `Random`-ra állítják, a program nem használja a hagyományos algoritmust a számításhoz, hanem közvetlenül a Tökéletes Adatbázist kérdezi meg. Amikor a `General Settings -> AI's playstyle -> Passive` opció nincs engedélyezve, a program megpróbálja biztosítani, hogy a játék végén annyi darabja legyen, amennyi csak lehetséges az ellenfél darabjaihoz képest, miközben biztosítja a veszteség nélküli helyzetet. Ha a `Passive` opció engedélyezve van, akkor a program, miközben biztosítja a veszteség nélküli helyzetet, nem próbálja aktívan maximalizálni a darabjainak számát az ellenfél darabjaihoz képest.

## Megjegyzések

- Győződjön meg arról, hogy az adatbázisfájlok a helyes könyvtárban vannak.
- Ha a játék nem tölti be az adatbázist, kérjük, ellenőrizze a fájlútvonalat.

## Fejlesztői Elismerés

A tökéletes adatbázist harmadik felek fejlesztették, különösen [Gábor Gévay](https://github.com/ggevay) és [Gábor Danner](http://www.inf.u-szeged.hu/~danner/).

## Összefoglalás

Ezeket az utasításokat követve hatékonyan használhatja a tökéletes adatbázist, jelentősen javítva a játékélményét.

Bármilyen kérdés vagy további segítség esetén, kérjük, ne habozzon kapcsolatba lépni velünk.