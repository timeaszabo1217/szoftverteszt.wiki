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

### Kockázatok azonosítása, megoldása

| Kockázat                                    | Leírás                                                                                                                                                                                     | Valószínűség | Hatás  |
|---------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|--------|
| Betegség                                  | Súlyosságtól függően hátráltatja vagy bizonyos esetekben teljes mértékben korlátozza a munkavégzőt, így az egész projektre kihatással van. Megoldás: a feladatok átcsoportosítása                         | nagy       | erős |
| Kommunikációs fennakadás a csapattagokkal | A csapattagok között nem elégséges az információ áramlás, nem pontosan, esetleg késve vagy nem egyértelműen tájékoztatjuk egymást. Megoldás: még gyakoribb megbeszélések és ellenőrzések                 | kis        | erős |
| ZH időszak                                | A csapattagok közül egy vagy több embernek is húzos hete van, amikor nem tud olyan szinten részt venni a projektben, mint egyébként. Megoldás: ha pár órát is, de igyekszünk foglalkozni a feladattal | nagy        | közepes |
| Internet kimaradás                        | A csapaton belül lehetnek olyanok, akiknél gyakoribb az internet kimaradása. Megoldás: nagyobb kimaradás esetén publikus internettel rendelkező helyen dolgozunk                                          | kis        | elhanyagolható |
| Egymás munkájának felülírása                        | A csapaton belül ha egyeztetés nélkül commitol egyszerre két ember például a projekttervbe, valamelyikőjük munkája elveszhet. Megoldás: kommunikációs felületen egyeztetés.                                         | nagy        | közepes |
| Eltérés a terv és az elvégzett munka között                       | Ha valaki előre dolgozik, és időközben megváltozik a projektterv valamely részlete, a végzett munkája fölöslegessé válhat. Megoldás: Folyamatos kommunikáció, illetve a projektterv folyamatos követése, az előredolgozás. elkerülése                                      | kicsi        | közepes |
| Utazás/Távollét                     | Ha valaki elutazik és nem tartózkodik a számítógépe közelében, elképzelhető, hogy egy mérföldkő határidejéig nem ér vissza, hogy elvégezze a munkáját. Megoldás: Előre tisztázni a tervezett távollétek időpontját, hogy a csapattagok ideiglenesen átvehessék az illető.feladatait.                                      | kicsi        | kicsi |
| Hardvercsere                  | Abban az esetben, ha valaki a projektmunka ideje alatt cserél készüléket, lelassulhat a fejlesztés. Megoldás: Csere előtt ismertetni a szándékot, hogy a csapattagok ennek tudatában oszthassák be idejüket.                                      | kicsi        | kicsi |
| Fejlesztői környezet problémái                  | A fejlesztői eszközök vagy környezet hibái miatt a fejlesztés leállhat. Megoldás: Alternatív fejlesztői környezetek kialakítása.                                 | kicsi        | kicsi |
| Licencproblémák                 | Egyes használt szoftverek vagy kódok licencelési problémákat okozhatnak. Megoldás: Alapos áttekintés és az összeférhetetlen licencű szoftverek kizárása.                                 | kicsi        | kicsi |
| Időegyeztetési problémák| Egyes tagoknak összeegyeztethetelen a naptára a többi csoporttag időbeosztásával. Megoldás: Szöveges formájú vagy online kommunikáció, jegyzetek készítése.   | közepes | kicsi |
| Csapattagok kiesése| Egyes csapattagok esetleg kiesnek a projektből az egyetemi kötelezettségeik vagy más okok miatt. Megoldás: Rugalmas tervezés, az elfoglalt diákok beosztásának figyelembevétele.   | kicsi | erős |

### Kockázatcsökkentési lehetőségek:

- A projekt különböző szakaszaiban folyamatosan figyelemmel kísérjük a felmerülő problémákat
- Backup eszközt használunk meghibásodás esetére
- Gyakori mentéseket készítünk
- Gyakori meetingeket tartunk a félreértések elkerülése érdekében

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
- Performancia teszteléshez tartozó szcenáriók  (min. 5)
- Kérdőívek és válaszaik (min. 20)
- Lefedettségi elemzés szkópjaként választott feature set (legalább 50%)
- Kiemelt, elemzett teljesítményproblémákról szóló riport

---

## Belépési és kilépési feltételek

### Lefedettségi tesztelés belépési feltételei:

- A tesztterv jóváhagyása  
- A szükséges fejlesztői eszközök telepítése  
- Valamely text editor rendelkezésre állása  

### Lefedettségi tesztelés kilépési feltételei:

- Elérendő legalább 50% lefedettség összeségében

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

## Ütemterv (PÉLDA)

![Gantt-példa_statikus_használhatósági_](uploads/bcb02787a077eb8ad7ea6b812227e80d/Gantt-példa_statikus_használhatósági_.png)

## Felelősségek kiosztása

| **Név**         | **Felelősség**                                                                                               |
|-----------------|------------------------------------------------------------------------------------------------------------|
| **Szabó Tímea**  | Tesztvezető: A tesztelési folyamat irányítása, a tesztcsapat koordinálása és a tesztterv betartásának biztosítása. Felelős a teszteredmények összegyűjtéséért és bemutatásáért. |
| **Kardos Tamás** | Integrációs Tesztelő: Az integrációs tesztek végrehajtása a különböző rendszerkomponensek közötti együttműködés ellenőrzésére. Feladata a tesztkörnyezet előkészítése, tesztelési forgatókönyvek kidolgozása, a tesztelési eredmények dokumentálása, valamint részletes jelentés készítése az észlelt problémákról és javaslatokról. |
| **Török Tamás**  | Lefedettségi Tesztelő: A forráskód lefedettségének tesztelése. Feladata lefedettségi tesztelési eszközök használata, a lefedettségi szint dokumentálása, és az eredmények elemzése. |
| **Kovács Norbert**| Performancia Tesztelő: A rendszer teljesítményének tesztelésére összpontosít. Feladata a performancia tesztek tervezése és végrehajtása, az eredmények elemzése és jelentések készítése a teljesítményproblémák feltárásáról. |
