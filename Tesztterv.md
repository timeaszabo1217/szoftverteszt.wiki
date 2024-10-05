https://okt.inf.szte.hu/tesztalap/gyakorlat/gyak02/#teszttervezes
# Átnézendő, átírandó néhol, rátok bízom, felelőségekhez random írtam valamit

# Tesztterv

## Dokumentumra vonatkozó adatok
- **Dokumentum száma**: TT-001-DUEL
- **A tervet készítette**:
  - Szabó Tímea, tesztelő
  - Kardos Tamás, tesztelő
  - Török Tamás, tesztelő
  - Kovács Norbert, tesztelő

## Verziótörténet
| Verzió | Kiadás dátuma   | Leírás |
|--------|-----------------|--------|
| 1.0    | 2024.10.10.     | A dokumentum kezdeti kiadása |

## A tesztelési feladat kontextusa
Jelen dokumentum a 2024/2025 tanév Szoftvertesztelés alapjai kurzus BRAVO csapat által választott **Duelers** projektjének teszttervét tartalmazza. 

A **Duelers** egy körökre osztott stratégiai játék, amely Java és LibGDX technológiák felhasználásával készült, és Android, illetve Desktop platformokon érhető el.

A játékban két játékos küzd egymás ellen, és különböző hősök, varázslatok, tárgyak, valamint különleges képességek segítségével próbálják legyőzni egymást. A játék fontos eleme a stratégia, mivel a játékosoknak döntéseket kell hozniuk, mely lépéseik előnyösek az ellenféllel szemben.

A projekt célja a Duelers játékmenetének és technikai működésének tesztelése, különös tekintettel a stabilitásra és a játékélményre. A tesztelési folyamat során statikus forráskódelemzést és funkcionális tesztelést alkalmazunk, valamint használhatósági teszteléseket végzünk.

A tesztelés célja a játék minőségének javítása, a hibák feltárása, valamint a felhasználói élmény fejlesztése.

## Feltételezések és korlátozások
Azzal a feltételezéssel élünk, hogy az Duelers projekt release oldalán közzétett csomagok telepíthetők, működnek. A fejlesztő a működő kód mellett annak forráskódját is közzétette, valamint a README fájlban olvashatók a fordításhoz szükséges feltételek. 

A tesztelés során csak a desktop verziót teszteljük, az Androidos felület nem kerül tesztelésre.

## Érdekelt felek
- **Tesztelő csapat**: a teszt tervezését és lebonyolítását végzik
- **Tesztelésbe bevont önkéntesek**: a játékélmény tesztelésében vesznek részt, véleményük kérdőívek segítségével kerül kiértékelésre
- **Gyakorlatvezető**: meghatározza a követelményeket és értékeli a teljesítéseket
- **Fejlesztő**: lehetőséget kap a játékélmény fejlesztését szolgáló ötletek kidolgozására

## Kommunikáció
A tesztelési projekt megvalósítása során a hivatalos kommunikációhoz az informatikai intézet által biztosított e-mail címeket használjuk. A projektkommunikáció történhet személyesen, vagy online meetingeken keresztül, amelyhez a Discord "Bravo Team - Szoftvertesztelés alapjai" csatornát használjuk. A meetingekről minden esetben memo készül, amelyet itt Wiki oldalon és a Discord csatornán teszünk elérhetővé.

## Kockázatmenedzsment
### Kockázatcsökkentési lehetőségek:
- A projekt különböző szakaszaiban folyamatosan figyelemmel kísérjük a felmerülő problémákat.
- Backup eszközt használunk meghibásodás esetére.
- Gyakori mentéseket készítünk.
- Gyakori meetingeket tartunk a félreértések elkerülése érdekében.

**Megjegyzés**: A kockázatokat érintő események alacsony számossága miatt a projektkockázatok és a termékkockázatok ugyanazon kockázati mátrixban kerültek feltüntetésre.

## Tesztmegközelítés
### Tesztszintek
- **Statikus tesztelés**: modulszinten
- **Használhatósági teszt**: rendszerteszt szinten

### Teszt típusok
- **Statikus tesztelés** (statikus kódelemzés)
- **Feketedoboz tesztelés** (használhatósági tesztelés)

### Teszttechnikák
- **Statikus tesztelés**: a forráskód vizsgálata alkalmas toolok segítségével.
- **Használhatósági tesztelés**: használati eset alapú tesztelés különböző szcenáriókkal.

## Teszttermékek
- A tesztterv
- Használhatósági teszteléshez tartozó szcenáriók
- Kérdőívek és válaszaik
- Statikus kódelemzés szkópjaként választott feature set
- Kiemelt, elemzett szabálysértésekről szóló riport

## Belépési és kilépési feltételek
### Statikus tesztelés belépési feltételei:
- A tesztterv jóváhagyása
- A szükséges fejlesztői eszközök telepítése
- Valamely text editor rendelkezésre állása
- A teszteléshez szükséges platformok (Android/iOS) beüzemelése

### Statikus tesztelés kilépési feltételei:
- Legalább 10, de lehetőleg több kielemzett szabálysértés vizsgálata.

### Használhatósági tesztelés belépési feltételei:
- A tesztterv jóváhagyása
- A játék sikeres futtatása
- Szcenáriók és kérdőívek elkészülése
- Önkétesei csoportok felállása

### Használhatósági tesztelés kilépési feltételei:
- Minimum 5 szcenárió és kérdőív kitöltése
- Minimum 20 felhasználó kitöltötte a kérdőíveket
- Az eredmények feldolgozása

## Tesztkörnyezet
### Használhatósági teszteléshez szükséges eszközök:
- Átlagos mobil eszköz (Android/iOS)
- Java környezet
- Google Forms

### Statikus teszteléshez szükséges eszközök:
- Átlagos desktop (Windows/MacOS/Linux)
- Java környezet
- Eclipse vagy Jetbrains IDE
- SpotBugs, CheckStyle

## Ütemterv
A projekt ütemezését az alábbi Gantt-diagram tartalmazza.

![Gantt-diagram](link_a_diagramhoz_még_nincs)

## Felelősségek kiosztása
| Név                  | Felelősség  |
|----------------------|-------------|
| Szabó Tímea          | Tesztvezető: A tesztelési folyamat irányítása, a tesztcsapat koordinálása és a tesztterv betartásának biztosítása. Felelős a teszteredmények összegyűjtéséért és bemutatásáért.     |
| Kardos Tamás         | Funkcionális Tesztelő: Funkcionális tesztelés elvégzése annak biztosítása érdekében, hogy minden funkció a tervek szerint működjön. Felelős a tesztesetek létrehozásáért és végrehajtásáért, valamint a hibák bejelentéséért.     |
| Török Tamás          | Használhatósági Tesztelő: A felhasználói élmény tesztelésére összpontosít. Visszajelzéseket gyűjt a tesztelési résztvevőktől és elemzi az eredményeket a javítási javaslatok megfogalmazása érdekében.     |
| Kovács Norbert       | Integrációs Tesztelő: Az integrációs tesztek végrehajtása a különböző rendszerkomponensek közötti együttműködés ellenőrzésére. Feladata a tesztkörnyezet előkészítése, tesztelési forgatókönyvek kidolgozása, a tesztelési eredmények dokumentálása, valamint részletes jelentés készítése az észlelt problémákról és javaslatokról.     |