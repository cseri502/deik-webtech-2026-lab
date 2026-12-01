# Feladat

Készíts egy HTML-dokumentumot, egy CSS-stíluslapot és egy JavaScript-programot egy labirintusos üldözős játékhoz! Egy egér a labirintusban morzsákat gyűjt, miközben macskák üldözik. Ha az egér sajtot eszik, egy ideig a macskák félnek tőle, és az egér elkaphatja őket.

![](maze-chase.png)

## Felület

Felül a pontszám (_Score_), a hátralévő életek száma (_Lives_) és egy _New Game_ gomb, alatta a labirintust ábrázoló táblázat, legalul pedig egy üzenetsor. Az elrendezéshez Flexboxot kell használni.

A labirintust a JavaScript-kódban szöveges térképként kell megadni:

```js
const MAZE = [
    "###################",
    "#o.......#.......o#",
    "#.##.###.#.###.##.#",
    ...
];
```

| Karakter | Jelentés                    | Osztály(ok)          |
|----------|-----------------------------|----------------------|
| `#`      | fal                         | `wall`               |
| `.`      | morzsa                      | `dot`                |
| `o`      | sajt (erősítő)              | `power`              |
| ` `      | üres folyosó                |                      |
| `P`      | az egér kezdőhelye          | `player`             |
| `G`      | egy macska kezdőhelye       | `ghost` és a macska neve, például `ghost cat` |

A cellák megjelenését **kizárólag osztályokkal** szabad beállítani. A morzsát CSS-sel kell megrajzolni (egy `::before` pszeudo-elem, kerek, kis méretű, színes háttérrel), az egér, a macskák és a sajt emoji szimbólumait a stíluslap adja meg a `content` tulajdonsággal. Az ijedt macskák a `scared` osztályt kapják, ilyenkor más szimbólummal és háttérszínnel jelennek meg.

## Játékszabályok

* A játék egyenletes ütemben (például 200 ezredmásodpercenként) lép, ehhez a `setInterval()` függvényt kell használni.
* Az egér az aktuális irányba halad, amíg falba nem ütközik. A nyíl billentyűvel megadott irányba akkor fordul, amikor arra már nincs fal (tehát a billentyűt kanyar előtt is meg lehet nyomni).
* Morzsa megevése: +10 pont, sajt megevése: +50 pont, és a macskák **30** lépésig félnek.
* A macskák minden lépésben egy szomszédos szabad cellába lépnek. Nem fordulnak vissza, kivéve, ha zsákutcába értek. Elágazásnál az esetek felében az egérhez legközelebb vivő irányt választják, egyébként véletlenszerűen. Ijedten mindig véletlenszerűen választanak, és csak minden második lépésben mozognak.
* Ha egy macska és az egér ugyanarra a cellára kerül:
  * ha a macska fél, akkor az egér elkapja: +200 pont, a macska visszakerül a kezdőhelyére,
  * egyébként az egér elveszít egy életet, és mindenki visszakerül a kezdőhelyére.
* Az egérnek **3** élete van, ha elfogynak: _Game over!_
* Ha az egér minden morzsát és sajtot megevett: _You win!_

## Tippek

* Az előző két feladathoz hasonlóan tárold az állapotot változókban, és egy `render()` függvény frissítse a táblázatot! Először a térkép alapján állítsd be a cellák osztályát, utána rajzold rá az egeret és a macskákat.
* Az egér és a macskák helyét és irányát objektumokban érdemes tárolni, például `{ row: 10, col: 9, direction: { row: 0, col: -1 } }`.
* Két szereplő ütközését a játékos és a macskák lépése után is ellenőrizni kell, különben „átmehetnek” egymáson.
* A két cella közötti távolság a [Manhattan-távolsággal](https://en.wikipedia.org/wiki/Taxicab_geometry) is becsülhető: `Math.abs(r1 - r2) + Math.abs(c1 - c2)`.

## Továbbfejlesztési lehetőségek

* Alagút: a labirintus bal és jobb szélén kilépve a szereplő a túloldalon jelenik meg.
* Minden macskának más legyen a stratégiája (az egyik üldöz, a másik az egér elé vág, a harmadik véletlenszerűen mozog).
* Több pálya, egyre gyorsabb macskákkal.
* A félelmi idő vége előtt villogjanak a macskák (CSS animáció).
