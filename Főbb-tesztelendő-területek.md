---
title: Főbb tesztelendő területek a lefedettségi tesztelés során
---
## 1. Játékmenet logika
A játékmenet logikája irányítja a körökre osztott játék alapvető működését, a harcrendszert, valamint a győzelem feltételeit. A játékmenet központi osztályai és metódusai:

### Osztályok:
- **Game**: Az alapvető játékosztály, amely a játék állapotát és a játékosok közötti kölcsönhatásokat kezeli.
- **TurnManager**: A körök kezeléséért felelős osztály, amely meghatározza, hogy mikor és hogyan történnek a váltások a játékosok között.
- **Battle**: A harcrendszert implementáló osztály, amely a játékosok közötti összecsapások logikáját kezeli.
- **VictoryCondition**: A győzelem feltételeit ellenőrzi, például hogy egy játékos elérte-e a győzelmet vagy vesztett.

### Metódusok:
- **Game.startGame()**: A játék indításáért felelős metódus, amely beállítja a játék állapotát.
- **TurnManager.nextTurn()**: A körökre osztott logikát kezeli, váltja a játékosokat.
- **Battle.resolveBattle()**: Kezeli a harcok kimenetelét, a támadásokat és védelmet.
- **VictoryCondition.checkVictory()**: Ellenőrzi, hogy a játékos nyert-e vagy vesztett.

### Tesztelés:
- Tesztelni kell, hogy a körök váltása megfelelően történik-e, a harcrendszer helyesen működik-e, és a győzelem feltételei megfelelően aktiválódnak.

## 2. Hősök képességei
A hősök képességei a játék egyik legfontosabb része. Tesztelni kell, hogy minden képesség megfelelően működik, és hogy azok hatása helyesen kerül integrálásra a játékmenetbe.

### Osztályok:
- **Hero**: A hősök alap osztálya, amely tartalmazza az alapvető információkat, mint az életerő, támadás, védekezés és más statisztikák.
- **Ability**: A hősök képességeinek osztálya, amely kezeli az egyes képességeket és azok hatásait.
- **HeroManager**: Az osztály, amely a hősöket kezeli, beleértve azok képességeit, tárgyait, valamint az aktuális állapotukat.

### Metódusok:
- **Hero.attack()**: A támadás végrehajtása, beleértve a támadás mértékét és hatását.
- **Ability.activate()**: Aktiválja az egyes képességeket és meghatározza azok hatását.
- **HeroManager.updateHeroStats()**: Frissíti a hős statisztikáit a képességek hatásainak megfelelően.

### Tesztelés:
- Tesztelni kell, hogy minden képesség működése helyes-e, a statisztikák megfelelően frissülnek, és a támadások és védekezések a megfelelő módon zajlanak.

## 3. Tárgyak működése
A játékban található tárgyak és azok használata kulcsfontosságú a játékmenet során. Tesztelni kell a tárgyak működését, felhasználásukat és azok hatásait.

### Osztályok:
- **Item**: Az alapvető tárgyosztály, amely a tárgyak tulajdonságait és azok hatásait tartalmazza.
- **ItemEffect**: A tárgyak által kiváltott hatások kezelése, mint például az életerő visszanyerése vagy a statisztikák módosítása.
- **Inventory**: A hősök tárgyainak tárolására szolgáló osztály, amely kezeli a tárgyak kezelését és használatát.

### Metódusok:
- **Item.use()**: A tárgy használatát végző metódus, amely a tárgy hatásait alkalmazza.
- **ItemEffect.apply()**: A tárgy hatásának alkalmazása a játékos statisztikáira.
- **Inventory.addItem()**: Új tárgy hozzáadása a hős készletéhez.

### Tesztelés:
- Tesztelni kell, hogy a tárgyak használata megfelelően hat a hősökre, az inventory megfelelően kezeli a tárgyak hozzáadását, eltávolítását és felhasználását.

## 4. Döntéshozatal
A döntéshozatal a játék egyik fontos aspektusa, mivel befolyásolja a játékosok és az NPC-k választásait. Tesztelni kell, hogy a döntéshozatali mechanizmusok megfelelően működnek, és helyesen befolyásolják a játékmenetet.

### Osztályok:
- **DecisionMaker**: Az osztály, amely felelős a döntéshozatali logikáért, beleértve a játékosok és az AI döntéseit.
- **Decision**: A döntés osztálya, amely tartalmazza a különböző döntéseket, mint például támadás vagy védekezés, illetve azok hatásait.

### Metódusok:
- **DecisionMaker.makeDecision()**: A döntéshozatali logika, amely kiválasztja a legmegfelelőbb döntést a játékos vagy AI számára.
- **Decision.applyDecision()**: Alkalmazza a meghozott döntést a játékmenet során.

### Tesztelés:
- Tesztelni kell, hogy a döntéshozatali mechanizmusok megfelelően működnek-e, és a döntések valóban hatással vannak-e a játékmenetre, például megfelelő támadási vagy védelmi döntéseket hoznak-e.
