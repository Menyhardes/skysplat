# Sky Splat – webes változat GitHub Pages-re és PWABuilderre

Ebben a mappában a Sky Splat telepíthető webalkalmazásként (PWA) van. A GitHub Pages ingyen, nyilvános webcímen futtatja. Ebből a címből a **PWABuilder** elkészíti a Google Playnek kellő **AAB** fájlt.

| Fájl | Mire való |
|---|---|
| `index.html` | Maga a játék. Frissítéskor csak ezt kell lecserélni. |
| `manifest.json` | Az app neve, ikonjai, teljes képernyő, álló tájolás. |
| `sw.js` | Ettől települhető a játék, és az első indítás után internet nélkül is fut. |
| `icons/` | Ikonok (192, 512, „maskable” a kerekített ikonokhoz). |
| `privacy.html` | Adatvédelmi tájékoztató angolul és magyarul. A Play Console kéri a linkjét. |
| `.nojekyll` | Kell, hogy a GitHub kiszolgálja a `.well-known` mappát. Ne töröld. |
| `.well-known/` | Ide kerül majd a PWABuilder által adott `assetlinks.json`. |

## 1. GitHub-tároló

1. A GitHubon hozz létre egy **nyilvános** tárolót, és a neve legyen pontosan: **`felhasznalonev.github.io`** (a saját GitHub-felhasználóneveddel).
   - Ez azért fontos, mert az `assetlinks.json` fájlnak a webcím gyökerében kell lennie. Ha más nevet adsz a tárolónak, az appban látszani fog a böngésző címsora.
2. Töltsd fel a mappa **tartalmát** a tároló gyökerébe (*Add file → Upload files*).
   - A `.nojekyll` és a `.well-known` rejtett nevűek, egyes gépeken a behúzás kihagyja őket. Ha nem kerültek fel, hozd létre kézzel: *Add file → Create new file*, név: `.nojekyll`, üres tartalommal.
3. **Settings → Pages**: *Deploy from a branch*, ág: `main`, mappa: `/ (root)` → *Save*.
4. Pár perc múlva a játék itt fut: **`https://felhasznalonev.github.io/`**. Próbáld ki telefonon is.

## 2. PWABuilder

1. Nyisd meg a [pwabuilder.com](https://www.pwabuilder.com) oldalt, írd be a fenti címet, és nyomd meg a *Start* gombot.
2. *Package for stores* → **Android** → *Generate Package*. Az *All settings* résznél:
   - **Package ID**: pl. `io.github.felhasznalonev.skysplat`. Ezt az első Play-feltöltés után már nem lehet megváltoztatni.
   - **App name**: `Sky Splat`
   - **Display mode**: `Fullscreen`
   - **Signing key**: *Create new* (első alkalommal).
3. Letöltesz egy ZIP-et. Benne lesz:
   - a `.aab` fájl, ezt töltöd fel a Google Playre;
   - a `signing.keystore` és a `signing-key-info.txt`: **mentsd el őket biztonságos helyre**, minden későbbi csomaghoz ugyanez a kulcs kell;
   - az `assetlinks.json`.

## 3. assetlinks.json (hogy ne látszódjon a böngésző címsora)

1. Töltsd fel az `assetlinks.json`-t a tároló **`.well-known`** mappájába (*Add file → Create new file*, név: `.well-known/assetlinks.json`, és másold bele a tartalmát).
2. Ellenőrzés: a `https://felhasznalonev.github.io/.well-known/assetlinks.json` cím megnyílik a böngészőben.
3. **Fontos:** a Google Play a saját kulcsával is aláírja az appot (*Play App Signing*). A Play Console-ban: *Tesztelés és kiadás → App integrity → App signing*. Ott az „SHA-256 certificate fingerprint” értéket is be kell írni az `assetlinks.json`-ba, a meglévő ujjlenyomat mellé, vesszővel elválasztva:
   ```json
   "sha256_cert_fingerprints": ["PWABuilder-től kapott", "Play Console-ból másolt"]
   ```
   Ha ez kimarad, a Playből letöltött appban megjelenik a címsor.

## 4. Google Play

1. [Play Console](https://play.google.com/console) → *Alkalmazás létrehozása* (játék, ingyenes).
2. Kötelező részek:
   - adatvédelmi link: `https://felhasznalonev.github.io/privacy.html`;
   - adatbiztonsági űrlap: nem gyűjt adatot;
   - korhatár-besorolás;
   - célközönség: 13+ javasolt;
   - hirdetések: nincs.
3. *Zárt tesztelés* → új kiadás → töltsd fel az `.aab` fájlt.
4. Új személyes fejlesztői fióknál a nyilvános megjelenés előtt **legalább 12 tesztelőnek 14 napig** fel kell iratkoznia a zárt tesztre.

## 5. Frissítés

- **A játék frissítése:** cseréld le az `index.html`-t a GitHubon. Pár perc múlva a weben és a telefonokra telepített appban is az új változat fut. **Nem kell új AAB-t feltölteni a Playbe.**
- Ha az ikonokat vagy a `manifest.json`-t cseréled, a `sw.js` első soraiban írd át a verziót (`skysplat-v1` → `skysplat-v2`).
- Új AAB csak akkor kell, ha az app nevét, ikonját vagy beállításait változtatod a Playben. Ilyenkor a PWABuilderben a **meglévő** `signing.keystore`-t add meg, és növeld a verziószámot (*Version code*).
