# Az állapotkezelés művészete

Képzeld el azt a bosszantó helyzetet, amikor egy applikációban megnyomsz egy "Lájk" gombot, az kékre vált, de a mellette lévő számláló nem mozdul. Vagy éppen frissíted a hírfolyamot, és a régi posztok keverednek az újakkal. Ezek a hibák szinte sosem a dizájnban gyökereznek, hanem ott, ahol az adat és a látvány találkozik: az állapotkezelésben (State Management).

## Mi is az az állapot?

Mielőtt belemerülnénk a kódba, érdemes tisztázni, hogy az appunk "emlékezete" nem egyetlen nagy zsák. Különböző típusú állapotokkal dolgozunk.

- Van a **UI State**, ami olyan mulandó dolgokat tárol, mint hogy éppen pörög-e a betöltésjelző.
- Ezzel szemben a **Server State** a távoli adatbázisunk tükörképe, amit gyorsítótárazunk a telefonon.
- Amikor a felhasználó gépel egy regisztrációs íven, **Form State** jön létre.
- Végül ott a **Navigation State**, ami azt figyeli, éppen melyik képernyőn vagyunk és honnan érkeztünk.

## A modern fejlesztés három alappillére

Ahhoz, hogy ne vesszünk el a káoszban, három szigorú, de hálás elvet kell követnünk.

- Az első a **Single Source of Truth (SSOT)**, azaz az igazság egyetlen forrása. Ez azt jelenti, hogy minden adatnak pontosan egy gazdája van; ha a felhasználó nevét megváltoztatjuk a profilunkban, azt egyetlen helyen frissítjük, és minden más komponens csak referenciaként hivatkozik rá. Így elkerülhető, hogy az app különböző pontjain más-más adat jelenjen meg ugyanarról a dologról.
- A második elv az **Immutability**, vagyis a megváltozhatatlanság. A modern rendszerekben nem "beleírunk" egy meglévő változóba, hanem ha módosul az adat, egy teljesen új példányt hozunk létre belőle. Ez azért zseniális, mert a telefonnak nem kell végigellenőriznie az objektum összes mezőjét, elég csak a referenciát összehasonlítania: ha az új objektum nem ugyanaz, mint a régi, akkor változás történt.
- Végül itt az **Unidirectional Data Flow (UDF)**, azaz az egyirányú adatfolyam. Ez egy tiszta körforgás: az állapot (State) fentről lefelé csorog a UI felé, a felhasználói interakciók (események) pedig alulról felfelé vándorolnak a logikai réteg felé. Nincs keresztbe-kasul kommunikáció, ami kiszámíthatóvá teszi az app működését.

## Architektúrák és csapdák

Hogyan öntjük ezt formába?

- A legnépszerűbb az **MVVM (Model-View-ViewModel)** minta, ahol a ViewModel a "közlekedési rendőr": ő tartja az állapotot és védi az adatokat a UI-tól.
- Ha ennél is szigorúbbak akarunk lenni, ott az **MVI (Model-View-Intent**), ahol egyetlen hatalmas állapot-objektumunk van, amit matematikai tisztaságú függvények, úgynevezett reducerek módosítanak. Ez a folyamat leírható egy egyszerű képlettel is:

$$State_{new} = f(State_{old}, Intent)$$

Fontos azonban figyelnünk az **Observer (megfigyelő)** mintára. Itt a UI feliratkozik az adatokra, de vigyáznunk kell a "szivárgó csapokkal": ha egy képernyő bezárásakor elfelejtünk leiratkozni (unsubscribe), az adatfolyam továbbra is keresni fogja a már nem létező felületet, ami memóriaszivárgáshoz (Memory Leak) vezet.

## 4. Platformok és eszközök

Bár az elvek ugyanazok, minden rendszernek megvannak a saját "szerszámai".

- Androidon a **ViewModel** és a **StateFlow** párosa a király, kiegészítve a **SavedStateHandle**-lel, ami megmenti az adatainkat, ha a rendszer hirtelen leállítja az appot.
- iOS-en a SwiftUI és a Combine framework hozza el ugyanezt a reaktivitást a **@State** és **@Published** dekorátorokkal.
- Flutterben pedig olyan megoldások közül választhatunk, mint a **Riverpod** vagy a **BLoC**, amik segítenek távol tartani az üzleti logikát a látványvilágtól.

## AI promptok ezen anyag elveinek ellnőrzéséhez

Ha otthon gyakorolsz, használd az alábbi  promptokat (utasításokat), hogy az AI segítsen betartani a tanult elveket. Másold be a kódodat, és fűzd hozzá az alábbiak egyikét:

1. Az Unidirectional Data Flow (UDF) ellenőrzése
"Nézd meg ezt a [Platform: Android/iOS/Flutter] komponenst! Megfelel az UDF elvnek? Keresd meg, hogy a state kizárólag lefelé áramlik-e, az események pedig felfelé. Ha találsz közvetlen state-módosítást a UI-ban, javasolj State Hoisting megoldást!"

2. Memóriaszivárgás és Lifecycle detektálása
"Ebben a kódrészletben használok egy reaktív streamet (pl. Flow, Combine, Stream). Ellenőrizd, hogy megfelelően kezelve van-e a feliratkozás életciklusa! Fennáll a memóriaszivárgás veszélye, ha a komponens megsemmisül? Ha igen, javítsd ki a megfelelő lifecycle-aware operátorral."

3. Redundáns adatok (Derived State) kiszűrése
"Ebben a ViewModel-ben több változót is tárolok. Van köztük olyan, ami valójában egy másik state-ből is kiszámolható (derived state)? Ha igen, mutasd meg, hogyan tudnám transzformációval (pl. map, derivedStateOf, computed property) előállítani ahelyett, hogy külön változóként frissíteném!"

4. Single Source of Truth audit
"Vizsgáld meg az adatkezelésemet! Van olyan pont, ahol ugyanaz az információ két különböző helyen van tárolva (pl. lokális változóban és a globális state-ben is)? Segíts egységesíteni a forrást (SSOT), hogy ne tudjanak szinkronizációs hibák fellépni."

5. "Anti-pattern" vadászat
"Viselkedj úgy, mint egy szigorú Senior Mobile Developer! Keresd meg a kódomban azokat a részeket, amik 'over-engineered' megoldások (pl. globális state-be kényszerített tisztán lokális UI logika). Javasolj egyszerűbb, tisztább megközelítést!"

## Összegzés és jótanács

A leggyakoribb hiba, amit elkövethetünk, az "over-engineering". Ne tegyünk mindent globális állapotba, ami maradhatna lokális is! Ha egy gomb színe csak az adott képernyőn fontos, ne rángassuk át az egész alkalmazás állapotkezelőjén. Használjunk Derived State-et (származtatott állapotot), azaz ahelyett, hogy duplikálnánk az adatokat (például egy szűrt listát és az eredeti listát), inkább számoljuk ki a szűrt változatot az eredetiből "röptében", memoizációval.

## Irodalomjegyzék

Itt találod a legjobb kiindulópontokat, ahol képekkel és példákkal mutatják be a fentieket:

- Android: [Állapotkezelés alapjai (Hivatalos)](https://developer.android.com/develop/ui/compose/state): Nagyon jó ábrákkal mutatja be, hogyan "emlékszik" az app a dolgokra.
- iOS: [SwiftUI adatok kezelése](https://developer.apple.com/documentation/swiftui/managing-user-interface-state): Az Apple hivatalos, egyszerű útmutatója kezdőknek.
- Flutter: [Melyik állapotkezelőt válasszam?](https://docs.flutter.dev/data-and-backend/state-mgmt/options): Egy átlátható lista a lehetőségekről, ha Fluttert használsz.
- [Vizuális magyarázat az UDF-ről](https://www.google.com/search?q=https://medium.com/swlh/unidirectional-data-flow-architecutre-on-android-71f304f51d64): Ha látni akarod a "vízesés" működését rajzokon.
