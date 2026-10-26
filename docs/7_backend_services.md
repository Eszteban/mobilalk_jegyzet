# Backend integráció és szolgáltatások

Ez az összefoglaló a modern mobilalkalmazások „motorházteteje” alá kalauzol el. Megismerheted, hogyan kommunikálnak az appok a felhővel, hogyan kezelik az adatokat, és mi történik a telefonodon, amikor épp a zsebedben van.

## Az Alapok: Mi az a BaaS és a Serverless?

Képzeld el, hogy éttermet nyitsz. Ahelyett, hogy magad építenéd a konyhát és vennéd meg a sütőket, egy külsős cég biztosítja a kész infrastruktúrát. Neked csak a receptekkel (az appoddal) kell foglalkoznod. Ez a **BaaS (Backend-as-a-Service)**.

A legnépszerűbb ilyen szolgáltatás a Firebase (Google). Itt készen kapsz mindent: felhasználók beléptetését (Auth), adatbázist és tárhelyet, esetleg futtathatsz kisebb kódokat is.

### Serverless és a „Cold Start”

A **Serverless** nem azt jelenti, hogy nincs szerver, hanem azt, hogy te nem látsz bele. A kódod csak akkor fut le, ha esemény történik (pl. valaki feltölt egy képet).

- **Cold Start** (Hidegindítás): Ha egy funkciót régen használtak, a rendszer „elaltatja”. Az első híváskor időbe telik, amíg a szerver „felébred”, így az első kérés lassabb lehet.

## Adatkezelés NoSQL környezetben

A modern appok többsége NoSQL (dokumentum alapú) adatbázist használ. Itt nincsenek bonyolult táblázatok, csak mappák (Collections) és papírok (Documents). A NoSQL-ben a Query Patterns (lekérdezési minták) diktálnak. Előbb tudnod kell, mit akarsz látni a képernyőn, és ahhoz tervezed az adatot.

### Hogyan strukturáljuk az adatot?

- Embedding (Beágyazás): Minden adat egy helyen van. (Pl. egy „Poszt” dokumentumon belül ott az összes hozzászólás). Gyors, de a dokumentum mérete korlátos.
- Referencing (Hivatkozás): Csak egy azonosítót tárolunk. (Pl. a posztnál csak a szerző ID-ja van ott). Rugalmas, de több lekérdezést igényel.
- Denormalizáció: Tudatosan másoljuk az adatokat. Beírjuk a szerző nevét a poszt mellé is, hogy ne kelljen külön lekérni. Gyorsítja a megjelenítést, de nehezebb frissíteni.

### Real-time Sync és Optimistic UI

- **Real-time Sync**: Az appod „feliratkozik” az adatokra. Ha a szerveren változik valami, az azonnal megjelenik a kijelződön frissítés nélkül.
- **Optimistic UI**: Az app úgy tesz, mintha már sikerült volna a mentés (pl. azonnal megjelenik az üzeneted), és csak akkor jelez hibát, ha a szerver később elutasította azt.

## Háttérmunka: Mit enged az operációs rendszer?

A telefonod (Android/iOS) elsődleges célja az akkumulátor kímélése. Ha egy app túl sokat dolgozik a háttérben, a rendszer egyszerűen leállítja.

### Android specifikumok

- **Foreground Service**: Ha valami fontos történik (pl. zenelejátszás), kötelező egy értesítést (Notification) mutatni. Ekkor az app nem lőhető ki.
- **WorkManager**: Ez a legokosabb eszköz. Megadhatod neki: "Csak akkor szinkronizálj, ha van Wi-Fi és a telefon töltőn van."
- **AlarmManager**: Ha valaminek pontosan egy adott időben kell történnie (pl. ébresztő).
- **Doze Mode**: Ha a telefon sokáig mozdulatlan az asztalon, mély álomba merül, és csak ritka idősávokban engedi az appoknak a hálózati kommunikációt.

### iOS specifikumok

Az Apple még szigorúbb. Itt a **BGTaskScheduler** kezeli a háttérfeladatokat. Az appod csak "kéri", hogy fusson, de az iOS dönti el (a használati szokásaid alapján), hogy mikor ad rá lehetőséget.

- **Background Modes**: Az Apple csak bizonyos appoknak (zene, GPS, VoIP) enged folyamatos futást.
- **Silent Push**: Olyan értesítés, amit a felhasználó nem lát, de az appot „felébreszti” 30 másodpercre, hogy töltsön le friss adatokat az APNs (Apple Push Notification service) szerveren keresztül.

### Flutter: A közös nyelv

Flutterben a **workmanager** vagy **background_fetch** csomagokat használjuk. Ezek „lefordítják” a Dart kódodat a megfelelő natív (Android/iOS) parancsokra, így nem kell két külön nyelven megírnod a háttérlogikát.

## A legfontosabb: Biztonság (Security Rules)

Ez a #1 hibaforrás. Amikor AI-val generáltatsz kódot, gyakran ezt kapod:
```allow read, write: if true;``` – Ez azt jelenti, hogy bárki törölheti az összes adatodat!

A helyes megközelítés (Auth-condition):
Mindig ellenőrizd, hogy ki akar hozzáférni az adathoz. Legalább ennyit írj elő:
```allow read, write: if request.auth != null;``` (Csak bejelentkezett felhasználóknak).

## Prompt példák

Audit:
> "Itt vannak a Firebase Security Rule-jaim: [KÓD]. Keress benne biztonsági hibákat!"

Tervezés:
> "Egy futó appot készítek Flutterben. Hogyan oldjam meg, hogy a GPS koordináták akkor is frissüljenek, ha a júzer lezárja a képernyőt?"

Adatmodell:
> "Egy chat apphoz tervezek Firestore-t. Hogyan tároljam az üzeneteket, hogy a lekérdezés gyors maradjon, ha egy szobában több ezer üzenet van?"?

## Irodalomjegyzék

- [Firebase Documentation](https://firebase.google.com/docs)
- [FlutterFire (Firebase + Flutter)](https://firebase.google.com/docs/flutter/setup)
- [Android Developers - WorkManager Guide](https://developer.android.com/topic/libraries/architecture/workmanager)
- [Apple Developer - Background Tasks](https://developer.android.com/topic/libraries/architecture/workmanager)
