Köszönjük, hogy te is segíted a szolgálatunkat azzal is, hogy pontosítod újra és újra az oldalon található közvetítések adatait. Ez a leírás ebben szeretne segíteni.

## Tartalom
- [Önkéntesség kulcs linkjei](#-nk-ntess-g-kulcs-linkjei)
- [Alapfogalmak](#alapfogalmak)
- [Helyesbítés menete](#helyesb-t-s-menete)
  * [1. Értesülünk a beküldött észrevételről.](#1-értesülünk-a-beküldött-észrevételről)
  * [2. Adatok ellenőrzése](#2-adatok-ellenőrzése)
  * [3. Helyes adatok felvitele a rendszerbe](#3-helyes-adatok-felvitele-a-rendszerbe)
  * [4. Az elvégzett munka öröme](#4-az-elvégzett-munka-öröme)
- [Azok a bizonyos összetettebb esetek](#azok-a-bizonyos-összetettebb-esetek)
  * [Hol állítsam be a videót?](#hol-állítsam-be-a-videót-)
  * [Hol állítsam be a szöveget?](#hol-állítsam-be-a-szöveget-)
  * [Különleges események](#különleges-események)
    + [Érvényesség](#érvényesség)
    + [Rendkívüli események](#rendkívüli-események)
    + [Példák](#példák)
- [Mi van, ha valamit elrontottam?](#mi-van--ha-valamit-elrontottam-)

## Önkéntesség kulcs linkjei
Ha még nem vagy önkéntes, de szeretnél csatlakozni, akkor keress meg minket valamelyik fórumon. Jóváhagyott jelentkezésedkor fokozatosan megadjuk a hozzáférést az alábbi elengedhetetlen forrásokhoz:
* Az email lista, ahol egymással kommunikálunk: [? liturgia-tv@googlegroups.com ?]
* Teszt adatbázis, ahol szabadon lehet ismerkedni a felülettel: https://zsolozsma-staging.herokuapp.com/admin/
* A visszajelzések egy Google Táblázatba érkeznek. Ebben jelöljük, hogy éppen melyik visszajelzéssel foglakozunk éppen.
* Élő honlap adminisztrációs felülete: https://liturgia.tv/admin

## Alapfogalmak

Az oldalon és az útmutatóban a következő elnevezéseket használjuk:

**Helyszín**: egy templom, kápolna, iskola stb., ahonnan közvetítések vannak. Mindig egy településhez tartozik, van neki rövid (listákban megjelenő) és teljes (az adatlapján látható) neve és esetleg honlapja. _pl. Mátyás-templom_

**Település**: város, falu, stb., segít a helyszínek csoportosításában. _pl. Debrecen_

**Szertartás**: szentmise, imaóra, más liturgia, amit közvetíteni lehet. _pl. Napközi imaóra_

**Felekezet/rítus**: segít a szertartások csoportosításában. _pl. Római katolikus_

**Esemény**: egy szertartás egy adott helyszínen és időpontban. _pl. szentmise a Mátyás-templomban vasárnap 10 órakor_

**Közvetítés**: egy esemény adott dátumon, ezek vannak felsorolva az oldalon. Ezeket nem kell kézzel szerkeszteni, automatikusan jönnek létre a megadott adatok alapján. _pl. szentmise a Mátyás-templomban március 14-én 10 órakor_

## Helyesbítés menete
Mintapéldánkban a pasaréti ferencesektől érkezett a hír, hogy a misék mostantól szerdán hétkor vannak, kedden elmaradnak, és szombaton reggeli zsolozsma közvetítés is van. Ennél összetettebb esetek is lesznek, de kezdetnek pont elég ez a rendszer megismeréséhez.

### 1. Értesülünk a beküldött észrevételről.

Mivel Google Űrlapon keresztül érkeznek az észrevételek, ezért lehetőségünk van beállítani, hogy új válasz esetén kapjunk értesítést. A Google Űrlapon a "Válaszok" fülre kattintva a válaszokat összefoglaló rész jobb felső sarkában a három pöttyre kell kattintani és ott van az "E-mailes értesítések beállítása az új válaszokról" rész. 
Vagy megtehetjük, hogy időről időre ellenőrizzük a táblázatot, hogy érkezett-e új sor.

### 2. Adatok ellenőrzése
* A táblázat **Foglalkozik vele** oszlopába írjuk be a nevünket, ha megkezdjük annak az ellenőrzését, így mások addig nem foglalkoznak azzal.
* Nézzünk utána a templom facebook oldalán vagy saját honlapján, hogy az új adatok tényleg stimmelnek-e. Ha szükséges, írjunk nekik emailt vagy akár hívjuk fel a plébániát.
* Ha átnéztük a helyszín adatait, ezt állítsuk is be a helyszín adatlapján az `Utoljára ellenőrizve` mezőben, így egy darabig nem kell újra keresni őket.

### 3. Helyes adatok felvitele a rendszerbe
* Lépjünk be az adminisztrációs felületre: https://liturgia.tv/admin
* A **helyszínt** ellenőrizzük először. Ehhez a bal oldalon kattintsunk a `Helyszínek`-re. A megjelenő listából keressük a nekünk szükséges helyszínt, a `Pasarét`-et. (Jobb oldalon segítségünkre lehet a szűrő.) Kattintsunk a helyszín nevére és kijön a helyszín adatlapja. Ezen megtaláljuk a honlapjuk címét is, ami az adatellenőrzésben segíthet.
  > Tipp: ha az egyszerűbb, a közvetítéslistában is megkereshetjük a helyszínt, majd a neve melletti ceruza ikonra kattintva megnyithatjuk a szerkesztési felületet.

  <kbd>![Helyszín adatlapja](https://user-images.githubusercontent.com/517812/112037562-22083e00-8b42-11eb-83b4-b5e69c1561e5.png)</kbd>
* A helyszín adatlapjának alján az `Események` részben szerepel, hogy az adott templomban mikor milyen típusú szertartások vannak. 
  <kbd>![Események](https://user-images.githubusercontent.com/517812/112037837-71e70500-8b42-11eb-84c3-f1883e2c8f44.png)</kbd>
* Egy üres sorban az eseményeknél hozzuk létre a reggeli zsolozsmát. 
  * Időpontnak válasszuk ki a megadott szombat reggeli időpontot, pl. 6:30.
  * Szertartás: "Egyházmegyés laudes" (ferencesek ezt imádkozzák, nem a bencés változatot)
  * Neve legyen "Reggeli dicséret" (ez fog megjelenni a látogatóknál)
  * Időtartamnak elég erre 20 perc.
  * Minden más maradhat üresen.
* `MENTÉS `jobb alul és ezzel a résszel elkészültünk.
> Tipp: Ha valamiben bizonytalanok vagyunk, akkor hagyjuk azt üresen. A legtöbb esetben elég ennyi.
* Még a **misék** adatait kell módosítanunk. 
  * "A szerdai misék mostantól hétkor vannak" -> Keressük ki a szerdát és az este hatos misénél a kezdés idejét `18:00:00`-ról írjuk át `19:00`-ra. 
  * "Kedden elmaradnak a misék" -> A keddi két misénél a táblázat jobb szélső oszlopában (`Törli?`) a jelölő négyzetet pipáljuk ki, ezzel törlésre előkészítve.
  * Alul `Mentés` és készen is vagyunk.
> Tipp: Az események részletes adatlapját meg lehet nyitni innen a táblázatból vagy az adminisztrációs menüből, ott több adat is megadható (lásd lejjebb az összetettebb esetek leírásánál.)\
> <kbd>![Esemény részletei](https://user-images.githubusercontent.com/517812/112109046-57984000-8bb1-11eb-9a16-452f1146e6ae.png)</kbd>

### 4. Az elvégzett munka öröme
Térjünk vissza a Google Táblázatunkhoz és jelöljük meg az oszlopban, hogy ez a visszajelzés is fel van már dolgozva. Köszönjük a munkádat.

Elsőre talán hosszúnak és bonyolultnak tűnhet a hadművelet, de ripsz-ropsz bele fogsz jönni. Hajrá!

## Azok a bizonyos összetettebb esetek

### Hol állítsam be a videót?

A példában is láttuk, hogy egy csomó helyen lehet "közvetítés URL"-t meg YouTube csatornát megadni. A következők szerint érdemes kitölteni az adatlapokat:
* Ha YouTube-os a közvetítés, akkor mindig elég a csatorna azonosítóját megadni, a "közvetítés URL"-t hagyd üresen.
> **Csatorna azonosító???** \
> Nyisd meg a helyszín YouTube csatornájának oldalát, és nézd meg a böngésző címsorát.\
> Másold ki a `https://www.youtube.com/channel` utáni, UC-vel kezdődő karaktereket, az a csatorna azonosítója.\
> _Például a bakonybéli Szent Mauríciusz Monostor csatornája: `https://www.youtube.com/channel/UCLi9OBmrFhlKJOn0ktt4o3A`_\
> _Az azonosító tehát `UCLi9OBmrFhlKJOn0ktt4o3A`._

* Ha a helyszínről minden közvetítés ugyanazon a csatornán/oldalon történik, akkor a **helyszín** adatlapján állítsd be.
  _Ez a legtöbb helyszínnél elég._
* Ha van olyan esemény a helyszínen, amit egy másik csatornán/oldalon közvetítenek, akkor az **esemény**nél állítsd be. 
  _Ilyen például Pannonhalmán az esti ima, amit nem a Főapátság, hanem a Gimnázium csatornáján közvetítenek, de nálunk egy helyszínnek számít._

### Hol állítsam be a szöveget?

A logika hasonló a videókéhoz, de kicsit bonyolultabb, mivel a szövegek/énekek akár minden helyszínen és időpontban mások.
* Ha a szertartás szövege állandó, akkor a **szertartás**nál add meg. Ennek két módja van: vagy bemásolhatod közvetlenül az adatlapra (_így van beállítva például a szentmisék és a nagyheti szertartások szövege_), vagy megadhatsz honlapcímet is (_ilyen például a déli "járványügyi" imádság_).
* Ha nem állandó a szöveg, de mindig ugyanott elérhető, szintén a **szertartás**nál állítsd be a címét. _Ilyen most talán nincs, mondjuk egy napi elmélkedés lehetne ilyen._
> Ennek egy speciális esete, amikor majdnem ugyanazon a címen érhető el minden napra a szöveg, de a dátumot is meg kell adni benne, ehhez kérj segítséget. 
> _Így vannak beállítva az egyházmegyés zsolozsma szövegei._
* Ha a szövegek minden nap más címen érhetők el, a **szertartás** adatlapjának alján lehet minden napra kitölteni. _Ilyenek a bencés imaórák._
* Ha a helyszín saját éneklapokat/szövegeket biztosít az események közvetítéseihez, akkor az **esemény**nél kell beállítani.

### Különleges események

Előfordulhat, hogy egy szertartást csak egy bizonyos időszakban közvetítenek, vagy maga az esemény is csak időszakos. Ennek speciális esete, amikor egy egyszeri, különleges eseményről van szó. Ezeket is be lehet vinni a felületen, a következő módon.

#### Érvényesség

Az események **Érvényesség kezdete** és **Érvényesség vége** mezője segítségével lehet a közvetítés megjelenését egy adott időszakra korlátozni, ezen kívül az esemény mintha nem is létezne. Lehet csak az egyiket is megadni, ha pl. tudjuk, hogy milyen jövőbeli időpontban lesznek meg egy helyszínen a közvetítés technikai feltételei, vagy mikor térnek vissza a személyes szertartásokhoz.

#### Rendkívüli események

Azok az események, amiknél a **Rendkívüli esemény** mező be van jelölve, felülírják a helyszín aznapi programját, csak ezek jelennek meg (egyébként az időszakos események "hozzáadódnak" a többihez). Ha bizonyos események elmaradnak, mások nem, akkor sajnos mindent fel kell venni rendkívüliként, ami marad.

#### Példák

- **roráték** (hajnali szentmisék): ez egy tipikus időszakos esemény, hacsak nincs az adott helyszínen egyébként is hétköznap hajnalban szentmise, fel kell venni egy új eseményt, érvényességi időszaknak pedig beállítani Adventet.
- **nagycsütörtök**: egyszeri esemény, így az érvényesség kezdete és vége ugyanaz a nap lesz. Ha a többi aznapi szertartás nem változik, ennyi elég is.
- **nagypéntek**: ez egy tipikus rendkívüli esemény - az érvényessége szintén egyetlen nap, és minden más el is marad, így ezt is be kell jelölni.
- **húsvéti vigília**: jellemzően plusz esemény, így elég az egynapos érvényességet beállítani.

## Mi van, ha valamit elrontottam?

Ne ess pánikba! :-)

Ha valamit rosszul állítottál be, egyszerűen menj vissza és javítsd ki.
Törölni semmit nincs jogosultságod, így nagy bajt nem tudsz okozni, de ha mégis sikerülne, minden nap készül automatikus mentés az adatbázisról, amiből vissza tudjuk állítani a korábbi állapotot.

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Tartalomjegyzék generátor</a></i></small>