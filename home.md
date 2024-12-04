---
title: Tesztterv
---
















# Tesztterv

## Dokumentumra vonatkozó adatok

**Dokumentum száma:** TT-001-DUEL

**A tervet készítette:**

- Szabó Tímea, tesztelő
- Kardos Tamás, tesztelő
- Török Tamás, tesztelő

---

## Verziótörténet

| Verzió | Kiadás dátuma | Leírás                    |
|--------|----------------|---------------------------|
| 1.0    | 2024.10.10.    | A dokumentum kezdeti kiadása |
| 1.1    | 2024.10.12.    | A dokumentum javított kiadása |
| 1.2    | 2024.11.10.    | A dokumentum javított kiadása |
| 1.3    | 2024.11.30.    | A dokumentum javított kiadása |

---

## A tesztelési feladat kontextusa

Jelen dokumentum a 2024/2025 tanév Szoftvertesztelés alapjai kurzus **BRAVO** csapat által választott **Duelers** projektjének teszttervét tartalmazza.  
A **Duelers** egy körökre osztott stratégiai játék, amely Java és LibGDX technológiák felhasználásával készült, és Desktop platformokon érhető el.

A játékban két játékos küzd egymás ellen, különböző hősökkel, varázslatokkal, tárgyakkal, valamint különleges képességekkel próbálják legyőzni egymást.  
A projekt célja a **Duelers** játékmenetének és technikai működésének tesztelése, különös tekintettel a stabilitásra és a játékélményre.  
A tesztelési folyamat során lefedettségi tesztelést alkalmazunk, valamint performancia teszteléseket végzünk.  
A tesztelés célja a játék minőségének javítása, a hibák feltárása, valamint a felhasználói élmény fejlesztése.

---

## Feltételezések és korlátozások

A **Duelers** projekt letölthető csomagjai telepíthetők és működőképesek.
A forráskód és a fordításhoz szükséges információk elérhetők.
Csak a desktop verzió kerül tesztelésre.

---

## Érdekelt felek

- **Tesztelő csapat:** a teszt tervezését és lebonyolítását végzik  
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

- **Lefedettségi tesztelés:** modulszinten (a Client oldal kódját előtérbe helyezve)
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
- Performancia teszteléshez tartozó szcenáriók  (min. 3 darab)
- Lefedettségi elemzés szkópjaként választott feature set:  
  - Köztes riport: teljes rendszer szinten 10%-os lefedettség, amelyhez a Client oldalról 20%-os lefedettség tartozik.  
  - Végső riport: teljes rendszer szinten 20%-os lefedettség, amelyhez a Client oldalról 40%-os lefedettség tartozik.  
- Kiemelt, elemzett teljesítményproblémákról szóló riport

---

## Belépési és kilépési feltételek

### Lefedettségi tesztelés belépési feltételei:

- A tesztterv jóváhagyása
- Főbb tesztelendő területek meghatározása
- JUnit beüzemelése

### Lefedettségi tesztelés kilépési feltételei:

- Köztes fázis:  
  - A teljes rendszer szintjén 10% kódlefedettség elérése, amelyhez a Client oldal 20%-os lefedettsége szükséges.  
- Végső fázis:  
  - A teljes rendszer szintjén 20% kódlefedettség elérése, amelyhez a Client oldal kódjára vonatkozóan 40%-os lefedettség a cél.  

### Performancia tesztelés belépési feltételei:

- A tesztterv jóváhagyása  
- A játék sikeres futtatása  
- Szcenáriók elkészülése  
- JMeter konfigurálása

### Performancia tesztelés kilépési feltételei:

- Minimum 3 szcenárió teljesítése JMeter-rel  
- Az eredmények feldolgozása  

---

## Tesztkörnyezet

### Performancia teszteléshez szükséges eszközök:

- Átlagos desktop (Windows/MacOS/Linux)  
- Java környezet  
- JMeter

### Lefedettségi teszteléshez szükséges eszközök:

- Átlagos desktop (Windows/MacOS/Linux)  
- Java környezet  
- JUnit 5

---

## Ütemterv

### Feladatok meghatározása

#### 1. Mérföldkő
- **1.1** GitLab felállítása  
- **1.2** Tesztterv 1.0 verziójának elkészítése  
- **1.3** Tesztterv 1.1 verziójának elkészítése (javított verzió)  
- **1.4** [[Fő tesztterv|Home]] véglegesítése  

#### 2. Mérföldkő
- **2.1** Tesztelési toolok felkutatása és beüzemelése  
- **2.2** [[Teszt szcenáriók|Teszt-szcenáriók]] megalkotása  
- **2.3** [[Főbb tesztelendő területek|Főbb-tesztelendő-területek]] meghatározása  
- **2.4** [Lefedettségi tesztfutások](https://youtu.be/WFp4oRdav2w) logjainak kiértékelése  
- **2.5** [Performancia tesztfutások](https://youtu.be/WFp4oRdav2w) eredményeinek feldolgozása  
- **2.6** [[Köztes riport|Köztes-riport]] elkészítése  

#### 3. Mérföldkő
- **3.1** Lefedettségi tesztfutások újbóli elemzése  
- **3.2** Performancia tesztfutások újbóli elemzése  
- **3.3** [Lefedettségi és performancia tesztfutások](Lefedettségi-és-performancia-tesztfutások) eredményeinek végleges kiértékelése  
- **3.4** [[Végső riport|Végső-riport]] elkészítése  

![DuelystGG_Gantt_diagram](uploads/6845a2cbca6228589dbf879735436e2c/DuelystGG_Gantt_diagram.png)

## Felelősségek kiosztása

| **Név**         | **Felelősség**                                                                                               |
|-----------------|------------------------------------------------------------------------------------------------------------|
| **Szabó Tímea**  | Tesztvezető: A tesztelési folyamat irányítása, a tesztcsapat koordinálása és a tesztterv betartásának biztosítása. Felelős a teszteredmények összegyűjtéséért és bemutatásáért. |
| **Kardos Tamás** | Performancia Tesztelő: A rendszer teljesítményének tesztelésére összpontosít. Feladata a performancia tesztek tervezése és végrehajtása, az eredmények elemzése és jelentések készítése a teljesítményproblémák feltárásáról. |
| **Török Tamás**  | Lefedettségi Tesztelő: A forráskód lefedettségének tesztelése. Feladata lefedettségi tesztelési eszközök használata, a lefedettségi szint dokumentálása, és az eredmények elemzése. |