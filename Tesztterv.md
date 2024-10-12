# Tesztterv

## Dokumentumra vonatkozó adatok

**Dokumentum száma:** TT-001-DUEL

**A tervet készítette:**

- Szabó Tímea, tesztelő
- Kardos Tamás, tesztelő
- Török Tamás, tesztelő
- Kovács Norbert, tesztelő

---

## Verziótörténet

| Verzió | Kiadás dátuma | Leírás                    |
|--------|----------------|---------------------------|
| 1.0    | 2024.10.10.    | A dokumentum kezdeti kiadása |
| 1.1    | 2024.10.12.    | A dokumentum javított kiadása |

---

## A tesztelési feladat kontextusa

Jelen dokumentum a 2024/2025 tanév Szoftvertesztelés alapjai kurzus **BRAVO** csapat által választott **Duelers** projektjének teszttervét tartalmazza.  
A **Duelers** egy körökre osztott stratégiai játék, amely Java és LibGDX technológiák felhasználásával készült, és Desktop platformokon érhető el.

A játékban két játékos küzd egymás ellen, különböző hősökkel, varázslatokkal, tárgyakkal, valamint különleges képességekkel próbálják legyőzni egymást.  
A projekt célja a **Duelers** játékmenetének és technikai működésének tesztelése, különös tekintettel a stabilitásra és a játékélményre.  
A tesztelési folyamat során lefedettségi tesztelést és funkcionális tesztelést alkalmazunk, valamint performancia teszteléseket végzünk.  
A tesztelés célja a játék minőségének javítása, a hibák feltárása, valamint a felhasználói élmény fejlesztése.

---

## Feltételezések és korlátozások

Azzal a feltételezéssel élünk, hogy az **Duelers** projekt release oldalán közzétett csomagok telepíthetők, működnek. A fejlesztő a működő kód mellett annak forráskódját is közzétette, valamint a README fájlban olvashatók a fordításhoz szükséges feltételek.  
A tesztelés során csak a desktop verziót teszteljük, az Androidos és iOS felület nem kerül tesztelésre.

---

## Érdekelt felek

- **Tesztelő csapat:** a teszt tervezését és lebonyolítását végzik  
- **Tesztelésbe bevont önkéntesek:** a játékélmény tesztelésében vesznek részt, véleményük kérdőívek segítségével kerül kiértékelésre  
- **Gyakorlatvezető:** meghatározza a követelményeket és értékeli a teljesítéseket  
- **Fejlesztő:** lehetőséget kap a játékélmény fejlesztését szolgáló ötletek kidolgozására

---

## Kommunikáció

A tesztelési projekt megvalósítása során a hivatalos kommunikációhoz az informatikai intézet által biztosított e-mail címeket használjuk.  
A projektkommunikáció történhet személyesen, vagy online meetingeken keresztül, amelyhez a Discord "Bravo Team - Szoftvertesztelés alapjai" csatornát használjuk.  
A meetingekről minden esetben memo készül, amelyet issue-ként teszünk elérhetővé.

---

## Kockázatmenedzsment

### Kockázatok azonosítása

![kockázatmenedszment](uploads/bc21a15d1b26ac75fad14a1632f49905/kockázatmenedszment.png)

### Kockázatcsökkentési lehetőségek:

- A projekt különböző szakaszaiban folyamatosan figyelemmel kísérjük a felmerülő problémákat
- Előre tervezünk, a kritikus feladatokat a kevésbé terhelt időszakokra ütemezzük
- Backup eszközt használunk meghibásodás esetére
- Gyakori mentéseket készítünk
- Gyakori meetingeket tartunk a félreértések elkerülése érdekében
- Feladatmegosztás és tartalékos személyek kijelölése, hogy bárki át tudja venni a feladatokat

---

## Tesztmegközelítés

### Tesztszintek

- **Lefedettségi tesztelés:** modulszinten
- **Performancia tesztelés:** rendszerteszt szinten

### Teszt típusok

- **Lefedettségi tesztelés** (kódlefedettség elemzése)
- **Feketedoboz tesztelés** (performancia tesztelés)

### Teszttechnikák

- **Lefedettségi tesztelés:** a forráskód lefedettségének vizsgálata alkalmas toolok segítségével
- **Performancia tesztelés:** teljesítmény alapú tesztelés különböző szcenáriókkal

---

## Teszttermékek

- A tesztterv
- Performancia teszteléshez tartozó szcenáriók  (min. 5 darab)
- Kérdőívek és válaszaik (min. 20 darab)
- Lefedettségi elemzés szkópjaként választott feature set (legalább 50%-os lefedettség)
- Kiemelt, elemzett teljesítményproblémákról szóló riport

---

## Belépési és kilépési feltételek

### Lefedettségi tesztelés belépési feltételei:

- A tesztterv jóváhagyása  
- A szükséges fejlesztői eszközök telepítése  
- Valamely text editor rendelkezésre állása  

### Lefedettségi tesztelés kilépési feltételei:

- Elérendő legalább 50% lefedettség összeségében (legalább 15 teszt)

Főbb tesztek (30-40%):
- Játékmenet alaplogikája (körök kezelése, harcrendszer)
- Hős képességek és tárgyak (működésük, hatásaik)
- Győzelmi feltételek (nyerés és vesztés egyaránt)
- AI viselkedés (ha van, döntéshozatal teszt)
- Kritikus hibák (korábbi hibajelentések alapján, ha van)

További tesztek (10-20%):
- Felhasználói felület (UI, használhatósági szempontból fontos lehet)
- Adatbázis-kezelés (ha elég kevés adat tárolása)
- Hálózati funkciók (ha online fut)

### Performancia tesztelés belépési feltételei:

- A tesztterv jóváhagyása  
- A játék sikeres futtatása  
- Szcenáriók és kérdőívek elkészülése  
- Önkétesei csoportok felállása  

### Performancia tesztelés kilépési feltételei:

- Minimum 5 szcenárió és kérdőív kitöltése  
- Minimum 20 felhasználó kitöltötte a kérdőíveket  
- Az eredmények feldolgozása  

---

## Tesztkörnyezet

### Performancia teszteléshez szükséges eszközök:

- Átlagos desktop (Windows/MacOS/Linux)  
- Java környezet  
- Google Forms

### Lefedettségi teszteléshez szükséges eszközök:

- Átlagos desktop (Windows/MacOS/Linux)  
- Java környezet  
- Eclipse vagy Jetbrains IDE vagy Visual Studio Code

---

## Ütemterv (PÉLDA kép)

### Feladatok meghatározása

#### 1. Mérföldkő
- **1.1** GitLab felállítása  
- **1.2** Tesztterv 1.0 verziójának elkészítése  
- **1.3** Tesztterv 1.1 verziójának elkészítése (javított verzió)  
- **1.4** Fő tesztterv véglegesítése  

#### 2. Mérföldkő
- **2.1** Tesztelési toolok felkutatása és beüzemelése  
- **2.2** Teszt szcenáriók megalkotása  
- **2.3** Teszt kérdések megírása  
- **2.4** Lefedettségi tesztfutások logjainak kiértékelése  
- **2.5** Performancia tesztfutások eredményeinek feldolgozása  
- **2.6** Köztes riport elkészítése  

#### 3. Mérföldkő
- **3.1** Lefedettségi tesztfutások újbóli elemzése (ha szükséges)  
- **3.2** Performancia tesztfutások újbóli elemzése (ha szükséges)  
- **3.3** Lefedettségi és performancia tesztfutások eredményeinek végleges kiértékelése  
- **3.4** Végső riport elkészítése  

![Gantt-példa_statikus_használhatósági_](uploads/bcb02787a077eb8ad7ea6b812227e80d/Gantt-példa_statikus_használhatósági_.png)

## Felelősségek kiosztása

| **Név**         | **Felelősség**                                                                                               |
|-----------------|------------------------------------------------------------------------------------------------------------|
| **Szabó Tímea**  | Tesztvezető: A tesztelési folyamat irányítása, a tesztcsapat koordinálása és a tesztterv betartásának biztosítása. Felelős a teszteredmények összegyűjtéséért és bemutatásáért. |
| **Kardos Tamás** | Integrációs Tesztelő: Az integrációs tesztek végrehajtása a különböző rendszerkomponensek közötti együttműködés ellenőrzésére. Feladata a tesztkörnyezet előkészítése, tesztelési forgatókönyvek kidolgozása, a tesztelési eredmények dokumentálása, valamint részletes jelentés készítése az észlelt problémákról és javaslatokról. |
| **Török Tamás**  | Lefedettségi Tesztelő: A forráskód lefedettségének tesztelése. Feladata lefedettségi tesztelési eszközök használata, a lefedettségi szint dokumentálása, és az eredmények elemzése. |
| **Kovács Norbert**| Performancia Tesztelő: A rendszer teljesítményének tesztelésére összpontosít. Feladata a performancia tesztek tervezése és végrehajtása, az eredmények elemzése és jelentések készítése a teljesítményproblémák feltárásáról. |
