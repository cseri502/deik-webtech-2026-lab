# Webtechnológiák labor – 2026/27 őszi félév

Ez a repó a Debreceni Egyetem Informatikai Karán (DE-IK) a 2026/27-es tanév őszi félévében tartott **Webtechnológiák** laborok anyagait tartalmazza: a laborokon megoldott feladatokat, azok leírásait, mintamegoldásait és a kapcsolódó segédanyagokat.

## Tartalom

| Könyvtár | Leírás |
| --- | --- |
| [`xml/`](xml) | XML dokumentumok, DTD-k és XML formázása CSS-sel (1–3. labor, próba ZH) |
| [`markdown/`](markdown) | Markdown gyakorlás |
| [`html/`](html) | HTML és CSS: táblázatok, űrlapok, alap JavaScript, Flexbox, Grid |
| [`sass/`](sass) | Sass (SCSS) feladatok |
| [`presentations/`](presentations) | Rövid diák egy-egy témához (pl. `box-sizing`, CSS specificitás) |

## Felépítés

Minden feladat a saját könyvtárában található. Egy feladatkönyvtár jellemzően ezeket tartalmazza:

- `feladat.html` / `feladat.md` – a feladat leírása,
- `.png` képek – a várt eredmény képe,
- a megoldás fájljai (`.xml`, `.html`, `.css`, `.scss`, `.js` stb.).

## Használat

A legtöbb feladathoz elég egy böngésző: nyisd meg a megfelelő `.html` vagy `.xml` fájlt. A Sass feladatoknál a `.scss` fájlokat CSS-re kell fordítani, például:

```sh
sass colors.scss colors.css
```
