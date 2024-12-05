---
title: Lefedettségi és Performancia Tesztfutások Eredményeinek Végleges Kiértékelése
---

## 1. Bevezetés
A tesztelés célja a **Duelers** játék funkcionalitásának és teljesítményének tesztelése. Az alábbiakban bemutatjuk a tesztelés eredményeit, az elért lefedettséget és a teljesítménybeli eredményeket.

---

## 2. Lefedettségi Tesztelés Eredményei
- **Teljes rendszer kódlefedettség célja:** 20%
- **Fókuszált tesztelési terület:** Client oldal
- **Kitűzött cél a Client oldalra:** 40% modulszinten
- **Elért eredmény a Client oldalon:** 41% osztályokra (modulszint), 36% metódusokra, 21% kódsorokra, 17% ágakra
- **Összesen:** 287 teszt készült, melyből 269 sikeresen lefutott (✔) és 18 bukott (✖)
- **A tesztelt funkciók közé tartozott:** [Főbb tesztelendő területekben](Főbb-tesztelendő-területek) meghatározottak

![client_41Percent](uploads/17ad34ee1bf827cec99bbbc62976e8d8/client_41Percent.png)

---

## 3. Performancia Tesztelés Eredményei  
- **Kliensek Kezelése:** A szerver stabil maradt több kliens egyidejű fel- és lecsatlakoztatása mellett, a válaszidők 30 ms alatt maradtak.  
- **Stabilitás Hosszabb Távú Terhelés Mellett:** A szerver stabilan működött 1 órás terhelés alatt, a válaszidő nem emelkedett, és nem futott ki erőforrásokból.  
- **Különböző Terhelés Mellett Válaszidők Mérése:** A válaszidő átlagosan 20 ms alatt maradt a különböző terhelési szinteken (500, 1000, 1500 kliens/sec), és a szórás arányos maradt a terhelés növekedésével.

![aggregate_graph](uploads/da2f52d565066c7d1b43e08060a1eb36/aggregate_graph.png)
![graph_results](uploads/484123598e3e7f298bb0ca457f4ac0d6/graph_results.png)

---

## 4. Problémák és Kihívások
- A lefedettségi tesztelés nem tudta teljes mértékben lefedni a komplex funkciókat.
- A performancia tesztelés során nem tudtuk megfelelően kialakítani és szimulálni a szerver és a kliens közti kapcsolatot, így az apróbb funkciók tesztelését nem tudtuk kivitelezni.

---

## 5. Következtetés
A tesztelés során sikerült elérni a kitűzött célok jelentős részét. A tesztelési eredmények alapján a Duelers játék stabil, de szükséges további fejlesztések végrehajtása, mivel a kód elavult, és már öt éve nem történt frissítés. Ennek következtében számos verziókülönbség és inkompatibilitás lépett fel, különösen a használt könyvtárak és eszközök tekintetében.