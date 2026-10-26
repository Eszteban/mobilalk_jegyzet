# Design filozófia és alapelvek

Ezen az órán arról fogunk beszélni, hogy mire ügyeljünk mobilos kezelőfelület készítésekor, összehasonlítjuk a robotot az almával, illetve megnézzük, hogyan tudunk nyomogatható prototípusokat készíteni.

## Mekkora a hüvelykujjad?

Telefont általában egy kézzel nyomkodunk, a hüvelykujjunkkal babráljuk a készüléket. Erre világított rá Steven Hoober kutatása is, amely alapján a felhasználók többsége (kb. 75%-a) kizárólag a hüvelykujját használja a telefon kezeléséhez, és gyakran csak egy kézzel tartják az eszközt. Ha érdekel a munkássága, akkor [innen](https://www.uxmatters.com/authors/archives/2012/04/steven_hoober.php) tájékozódhatsz, sok érdekes cikket írt.

A képernyőt a következő zónákra bonthatjuk:

- Természetes zóna: A kijelző alsó és középső része, amit könnyedén elérünk. Ide kerülnek a legfontosabb interakciós gombok (pl. navigáció, "Kosárba" gomb).
- Nyújtózó zóna: Itt már erőfeszítésbe telik az elérés.
- "Ow" (Fájdalmas) zóna: A kijelző legteteje (különösen a sarkok), ahol fogást kell váltani az eléréshez. Ide kerülnek a ritkán használt funkciók (pl. Beállítások, Kilépés)

![Thumb zone illusztráció](https://cdn.prod.website-files.com/6687edbbcf794bea4a39f9d3/6710e3b924d024fb13adae1b_thumb_zones.png)

## A hely fontossága

A telefonképernyőt kezelhetjük egy céltáblaként: El kell találni ujjal a gombokat. A gombok között célszerű helyet hagyni, így csökken annak a valószínűsége, hogy véletlenül rossz gombot talál el.

| Platform | Minimum méret | Ajánlott spacing (távolság) |
| ------ | ------------ | ---------------------- |
| Android (Material) | 48x48 dp | min. 8 dp |
| iOS (HIG) | 44x44 pt | min. 8 pt |

## 3. MOBIL UX: Gesture Vocabulary

A mobilozás nem csak kattintgatásból áll, a mozdulatok (gesztusok) teszik intuitívvá az élményt A következő gesztusokat szoktuk használni:

- Tap (Koppintás): Az egérkattintás megfelelője. Kijelölés, aktiválás.
- Double-tap (Dupla koppintás): Gyakran zoomolásra (térkép, fotó) vagy kedvelésre (Instagram) használjuk.
- Long-press (Hosszú nyomás): Kontextusfüggő menük előhívása vagy elemek átrendezése.
- Swipe (Legyintés): Görgetés, elemek törlése (pl. Gmail), vagy kártyák közötti váltás (pl. Tinder).
- Pinch (Csippentés): Két ujjal történő kicsinyítés vagy nagyítás.
- Rotate (Forgatás): Két ujjal elforgatni egy objektumot (pl. térképek tájolása).

## 4. PLATFORM: Material Design 3 vs. Human Interface Guidelines (HIG)

A két nagy operációs rendszer alapjaiban más filozófiát követ:

- Material Design 3 (Android / Google)
  - Filozófia: "Material You". Erős hangsúly az egyénre szabhatóságon (színpaletta adaptáció a háttérképhez).
  - Megjelenés: Rétegekben gondolkodik, árnyékokat és mélységet használ ("digitális papír").
  - Interakció: Játékos animációk, hangsúlyos gombok (Floating Action Button - FAB).
- Human Interface Guidelines (iOS / Apple)
  - Filozófia: "Clarity, Deference, Depth" (Világosság, tisztelet a tartalomnak, mélység).
  - Megjelenítés: Minimalizmus, elmosott hátterek (translucency), vékony vonalak.
  - Interakció: A UI sosem vonhatja el a figyelmet a tartalomról; a navigáció következetesen a képernyő alján vagy a bal felső sarokban található ("Back" gomb).

Ezen órai anyag végén találhatsz linkeket mindkettő design-filozófiáról. [Gyorslink a végére](#hasznos-linkek)

## TOOL: Prototípus készítő eszközök

A tervezési folyamat végén a statikus képernyőket "életre kell kelteni", amelyre a következő alkalmazások léteznek:

- Figma mobile prototyping: Ma az iparági sztenderd. Lehetővé teszi a "Smart Animate" használatát, amivel komplex átvezetéseket és mikrointerakciókat modellezhetünk közvetlenül a tervezőprogramban. A szoftver fizetős, de ingyenesen összerakhatod az alkalmazást ehhez a kurzushoz is.
- Marvel: Rendkívül egyszerű, gyors eszköz. Akár papírra rajzolt vázlatokat is befotózhatunk, és "hotspotok" segítségével interaktívvá tehetjük őket.
- InVision: Klasszikus prototípus-eszköz, amely főleg a stakeholderekkel való visszajelzési körökben és a fejlesztői átadásban (Inspect mód) erős.

Pro tipp: Mindig teszteld a prototípust valódi készüléken (pl. Figma Mirror appal), mert monitoron minden gomb nagyobbnak tűnik, mint kézben tartva.

## Hasznos linkek

[Material 3 weboldala](https://m3.material.io/)

[Material 3 Design kit a Figmán](https://www.figma.com/community/file/1035203688168086460)

[Bővebben a HIG-ről az Apple oldalán](https://developer.apple.com/design/human-interface-guidelines)

[iOS és iPadOS 26 Design kit Figmán](https://www.figma.com/community/file/1527721578857867021)
