# Sky Splat – webes változat GitHub Pages-re és PWABuilderre

Ebben a mappában a Sky Splat telepíthető webalkalmazásként (PWA) van. A GitHub Pages ingyen, nyilvános webcímen futtatja. Ebből a címből a **PWABuilder** elkészíti a Google Playnek kellő **AAB** fájlt.

| Fájl | Mire való |
|---|---|
| `index.html` | Maga a játék. Frissítéskor csak ezt kell lecserélni. |
| `manifest.json` | Az app neve, ikonjai, teljes képernyő, álló tájolás. |
| `sw.js` | Ettől települhető a játék, és az első indítás után internet nélkül is fut. |
| `icon-*.png`, `maskable-512.png` stb. | Ikonok (192, 512, „maskable” a kerekített ikonokhoz). |
| `privacy.html` | Adatvédelmi tájékoztató angolul és magyarul. A Play Console kéri a linkjét. |

## 1. GitHub-tároló (külön tároló, a bérkalkulátor mellé)

A `menyhardes.github.io` tárolóban már a bérkalkulátor fut, ezért a játék **külön tárolóba** kerül. Így a két app fájljai nem írják felül egymást.

1. A GitHubon hozz létre egy új, **nyilvános** tárolót **`skysplat`** néven.
2. Töltsd fel a mappa **összes fájlját** (*Add file → Upload files*). Minden fájl egy szinten van, nincs almappa, így telefonról is egyszerre kijelölhetők.
3. **Settings → Pages**: *Deploy from a branch*, ág: `main`, mappa: `/ (root)` → *Save*.
4. Pár perc múlva a játék itt fut: **`https://menyhardes.github.io/skysplat/`**. A bérkalkulátor a régi címén marad.

## 2. PWABuilder

1. A [pwabuilder.com](https://www.pwabuilder.com) oldalon add meg a `https://menyhardes.github.io/skysplat/` címet → *Start*.
2. *Package for stores* → **Android** → *Generate Package*. Az *All settings* résznél:
   - **Package ID**: `io.github.menyhardes.skysplat`. Ez legyen más, mint a bérkalkulátoré, és az első Play-feltöltés után már nem változtatható.
   - **App name**: `Sky Splat`
   - **Display mode**: `Fullscreen`
   - **Signing key**: *Create new*.
3. A letöltött ZIP-ben lesz az `.aab` (ezt töltöd fel a Playre), a `signing.keystore` és a `signing-key-info.txt` (**mentsd el őket**, minden későbbi csomaghoz ugyanez a kulcs kell), és egy `assetlinks.json`.

## 3. assetlinks.json – a meglévő fájlt kell bővíteni

A domainhez (`menyhardes.github.io`) csak **egy** `assetlinks.json` tartozhat. Ez a **bérkalkulátor tárolójában** van: `menyhardes.github.io/.well-known/assetlinks.json`. **Ne írd felül**, mert akkor a bérkalkulátorban megjelenik a címsor. A meglévő listába tedd bele a Sky Splat bejegyzését is, vesszővel elválasztva:

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": { "namespace": "android_app", "package_name": "A BÉRKALKULÁTOR MEGLÉVŐ BEJEGYZÉSE, VÁLTOZATLANUL", "sha256_cert_fingerprints": ["..."] }
  },
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "io.github.menyhardes.skysplat",
      "sha256_cert_fingerprints": ["A PWABUILDER-TŐL KAPOTT UJJLENYOMAT", "A PLAY CONSOLE-BÓL MÁSOLT UJJLENYOMAT"]
    }
  }
]
```

- A második ujjlenyomat a Play Console-ban van: *App integrity → App signing → SHA-256 certificate fingerprint*. Ha kimarad, a Playből letöltött appban megjelenik a címsor.
- A szögletes zárójelek és vesszők pontosan kellenek. Mentés után nyisd meg a `https://menyhardes.github.io/.well-known/assetlinks.json` címet: ha a böngésző hiba nélkül mutatja, jó.

## 4. Google Play

1. [Play Console](https://play.google.com/console) → *Alkalmazás létrehozása* (játék, ingyenes).
2. Kötelező részek:
   - adatvédelmi link: `https://menyhardes.github.io/skysplat/privacy.html`;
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
