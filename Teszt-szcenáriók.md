## 1. Kliensek kezelése
- **Cél**: A szerverre több kliens egyidejű fel- és lecsatlakoztatása
- **Feltétel**: A szerver fut, és JMeter segítségével nagy mennyiségű kliens mozgást végzünk el rövid ideig
- **Kritérium**: A szerver nem omolhat össze, és a válaszidők stabilan 30 ms alatt maradjanak

---

## 2. Stabilitás hosszabb távú terhelés mellett
- **Cél**: Annak megállapítása, hogy a szerver hogyan kezeli a hosszan tartó terhelést (pl. 1 órán át tartó folyamatos kérések)
- **Feltétel**: A szerver elérhető és stabil
- **Kritérium**: A válaszidő ne emelkedjen folyamatosan a teszt során, és a rendszer ne fusson ki erőforrásokból

---

## 3. Különböző terhelés mellett válaszidők mérése
- **Cél**: A szerver válaszidejének mérése különböző terhelési szinteken (pl. 500, 1000 és 1500 kliens/sec)
- **Feltétel**: A szerver stabilan működik, és képes különböző terheléseket fogadni
- **Kritérium**: A válaszidő átlaga minden terhelési szintnél belül maradjon a megadott határon (pl. 20 ms átlag), szórás mértéke a terhelési szint növekedésével arányos maradjon

