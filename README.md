# HegKezelés & FasciaHarmónia – weboldal

Statikus, magyar nyelvű weboldal jógaoktatónak (HTML + CSS + JS, nincs build lépés, nincs külső függőség).

## Fájlok

| Fájl | Mire való |
| --- | --- |
| `index.html` | Főoldal (hero, bemutatkozás, kezelések, testtérkép, árlista, GYIK, kapcsolat) |
| `adatvedelem.html` | Adatvédelmi tájékoztató és impresszum (sablon, ki kell tölteni) |
| `js/regions.js` | **A testtérkép tartalma**: testrészek, panaszok, jógagyakorlatok, masszázs, figyelmeztetés |
| `js/services.js` | **A kezelések leírásai** (felugró ablakok): bevezető, javallatok, ellenjavallatok |
| `js/main.js` | Menü, animációk, testtérkép működése |
| `css/style.css` | Színek (`:root` változók), elrendezés |
| `assets/img/` | Webre optimalizált képek (az eredeti PNG-k az `img/` mappában vannak) |
| `vercel.json` | Vercel beállítások (tiszta URL-ek, biztonsági fejlécek, gyorsítótár) |

## Interaktív testtérkép (jelenleg kikapcsolva)

A testtérkép szakasz (`#testterkep`) egyelőre nem látszik, mert nem releváns a jelenlegi kezelésekhez, de a kód és a tartalom (`js/regions.js`) megmaradt. Visszakapcsolás az `index.html`-ben:

1. a `<section ... id="testterkep" ... hidden>` elemről töröld a `hidden` attribútumot;
2. a "Testtérkép egyelőre kikapcsolva" megjegyzésekbe tett három elemet (menü, hero gomb, lábléc link) vedd ki a megjegyzésből.

## Mit kell átírni élesítés előtt?

A kitalált minta-adatokat érdemes lecserélni. Keresd a `TODO` megjegyzéseket, illetve ezeket:

- név (a bemutatkozásban, az impresszumban) és kapcsolati adatok
- telefon: `+36 30 000 0000`, `tel:+36300000000`, `wa.me/36300000000`
- e-mail: `info@example.com`
- cím: `1111 Budapest, Minta utca 1.`
- árak: az `index.html` Árlista szakaszában (a megadott árlista alapján)
- a nyitókép (`assets/img/hero-v2.jpg` (mobilon `hero-mobile-v2.jpg`; a `/assets/` mappa egy évig gyorsítótárazott, ezért kép cseréjekor új fájlnevet adj)) és a kapcsolat-szekció háttere (`banner.jpg`) még stock fotó, érdemes saját képre cserélni
- `adatvedelem.html`: a sárgával jelölt mezők

## Helyi előnézet

```bash
python -m http.server 5500
```

Majd: http://localhost:5500

## Vercelre telepítés (GitHubon keresztül)

1. Tedd fel a mappát egy GitHub repóba.
2. Vercel → **Add New → Project** → válaszd ki a repót.
3. Framework Preset: **Other**, Build Command és Output Directory üresen hagyható → **Deploy**.

Minden későbbi `git push` automatikusan frissíti az oldalt.

## Adatvédelem

Az oldal nem használ sütiket, analitikát vagy külső betűtípusokat. A Kapcsolat rész Google térképe csak a látogató kattintására töltődik be, ezért sütibanner nem szükséges (a térkép címe: `index.html` `#map-box` és a `js/main.js`). Ha ezek közül bármelyiket később hozzáadod, frissítsd az `adatvedelem.html` oldalt is.
