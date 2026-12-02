# CryptoTracker

Egyoldalas webalkalmazás (SPA), amely lehetővé teszi élő piaci adatok lekérdezését (a 20 legnépszerűbb cryptovaluta aktuális adataival) és elmentését, kedvencként való eltárolását. React (vite) alapú alkalmazás.

**Készítette:** Horváth Roland (XBFMYJ)

## Funkciók

* **Valós piaci adatok:** A 20 legnépszerűbb kriptovaluta élő árfolyamának és 24 órán belüli árváltozásának lekérdezése a [Coingecko API](https://coingecko.com)-ról.
* **Kedvencek kezelése:** Kriptovaluták hozzáadása a kedvencekhez a **Piacok** oldalon, kedvencek megjelenítése és törlésének opciója a **Kedvencek** oldalon.
* **Állapotmegőrzés:** A kiválasztott kedvencek, az aktív nézet és a beállított téma tárolásra kerül a böngésző `localStorage`-ában, így frissítéskor nem vesznek el.
* **SPA navigáció:** Újratöltés nélküli navigáció a **Piacok** és **Kedvencek** nézetek között.
* **Globális téma:** Váltás világos és sötét téma között, az egész alkalmazásra kihat.

## Technikai megvalósítás

Az alkalmazás egymástól elkülönített komponensekre (`Navbar`, `Markets`, `Favorites`) épül, és a következő react hookokat használja:

* **`useState`**: Az API-tól érkező adatok, a betöltési állapot (`loading`), az aktuális nézet és a téma tárolása.
* **`useEffect`**: Az adatok lekérése az alkalmazás indulásakor, állapotok szinkronizálása a 'localStorage'-ba.
* **`useContext`**: A világos/sötét téma, témaváltó függvény megosztása a komponensek között.
* **`useReducer`**: A kedvencek listájának állapotkezelése ('ADD_FAVORITE', 'REMOVE_FAVORITE' műveletek).

## Telepítés és futtatás helyben

1. Repó klónozása:
    ```bash
    git clone https://github.com/horvathro13/web1_hf_CryptoTracker
    cd web1_hf_CryptoTracker
    ```
2. Függőségek telepítése:
    ```bash
    npm install
    ```
3. Fejlesztői szerver indítása:
    ```bash
    npm run dev
    ```