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

![client_41Percent](https://github.com/user-attachments/assets/bb6adfe2-6345-4472-adc9-b9f3275a5183)

---

## 3. Performancia Tesztelés Eredményei  
- **Kliensek Kezelése:** A szerver stabil maradt több kliens egyidejű fel- és lecsatlakoztatása mellett, a válaszidők 30 ms alatt maradtak.  
- **Stabilitás Hosszabb Távú Terhelés Mellett:** A szerver stabilan működött 1 órás terhelés alatt, a válaszidő nem emelkedett, és nem futott ki erőforrásokból.  
- **Különböző Terhelés Mellett Válaszidők Mérése:** A válaszidő átlagosan 20 ms alatt maradt a különböző terhelési szinteken (500, 1000, 1500 kliens/sec), és a szórás arányos maradt a terhelés növekedésével.

![aggregate_graph](https://github.com/user-attachments/assets/9c31dbbe-f55d-4274-b2a9-a22a5283920d)
![graph_results](https://github.com/user-attachments/assets/b8e942a4-4967-4a95-a126-9e529b7bcd11)

---

## 4. Problémák és Kihívások
- A lefedettségi tesztelés nem tudta teljes mértékben lefedni a komplex funkciókat.
- A performancia tesztelés során nem tudtuk megfelelően kialakítani és szimulálni a szerver és a kliens közti kapcsolatot, így az apróbb funkciók tesztelését nem tudtuk kivitelezni.

---

## 5. Következtetés
A tesztelés során sikerült elérni a kitűzött célok jelentős részét. A tesztelési eredmények alapján a Duelers játék stabil, de szükséges további fejlesztések végrehajtása, mivel a kód elavult, és már öt éve nem történt frissítés. Ennek következtében számos verziókülönbség és inkompatibilitás lépett fel, különösen a használt könyvtárak és eszközök tekintetében.