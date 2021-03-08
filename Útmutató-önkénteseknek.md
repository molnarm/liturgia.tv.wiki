Köszönjük, hogy te is segíted a szolgálatunkat azzal is, hogy pontosítod újra és újra az oldalon található közvetítések adatait. Ez a leírás ebben szeretne segíteni.

## Önkéntesség kulcs linkjei
Ha még nem vagy önkéntes, de szeretnél csatlakozni, akkor keress meg minket valamelyik fórumon. Jóváhagyott jelentkezésedkor fokozatosan megadjuk a hozzáférést az alábbi elengedhetetlen forrásokhoz:
* Az email lista, ahol egymással kommunikálunk: [? liturgia-tv@googlegroups.com ?]
* Teszt adatbázis, ahol szabadon lehet ismerkedni a felülettel: https://zsolozsma-staging.herokuapp.com/admin/
* A visszajelzések egy Google Táblázatba érkeznek. Ebben jelöljük, hogy éppen melyik visszajelzéssel foglakozunk éppen.
* Élő honlap adminisztrációs felülete: https://liturgia.tv/admin

## Helyesbítés menete
Minta példánkban az Országúti ferencesekhez érkezett a hír, hogy a szerdai misék mostantól hétkor vannak, kedden elmaradnak, és szombaton reggeli zsolozsma közvetítés is van. Ennél összetettebb esetek is lesznek, de kezdetnek pont elég ez a rendszer megismeréséhez.

### 1. Értesülünk a beküldött észrevételről.

Mivel Google Űrlapon keresztül érkeznek az észrevételek, ezért lehetőségünk van beállítani, hogy új válasz esetén kapjunk értesítést. A Google Űrlapon a "Válaszok" fülre kattintva a válaszokat összefoglaló rész jobb felső sarkában a három pöttyre kell kattintani és ott van az "E-mailes értesítések beállítása az új válaszokról" rész. 
Vagy megtehetjük, hogy időről időre ellenőrizzük a táblázatot, hogy érkezett-e új sor.

### 2. Adatok ellenőrzése
* A táblázat [] oszlopába írjuk be a nevünket, ha megkezdjük annak az ellenőrzését, így mások addig nem foglalkoznak azzal.
* Nézzünk utána a templom facebook oldalán vagy saját honlapján, hogy az új adatok tényleg stimmelnek-e. Ha szükséges, írjunk nekik emailt vagy akár hívjuk fel a plébániát.

### 3. Helyes adatok felvitele a rendszerbe
* Lépjünk be az adminisztrációs felületre: https://liturgia.tv/admin
* A **helyszínt** ellenőrizzük először. Ehhez a bal oldalon kattintsunk a `Helyszínek`-re. A megjelenő listából keressük a nekünk szükséges helyszínt, az `Országúti Ferencesek`-et. (Jobb oldalon segítségünkre lehet a szűrő.) Kattintsunk a helyszín nevére és kijön a helyszín adatlapja. Ezen megtaláljuk a honalpjuk címét is, ami az adatellenőrzésben segíthet.
* A helyszín adatlapjának alján az `Események` részben szerepel, hogy az adott templomban milyen típusú liturgiák és szertartások vannak. Jelen esetben látjuk, hogy vannak szentmisék, amiket változtatni fogunk majd. De még nincsen reggeli zsolozsma.
* Egy üres sorban az eseményeknél hozzuk létre a reggeli zsolozsmát. 
  * Neve legyen "Reggeli dicséret" (ez fog megjelenni a látogatóknál)
  * Szertartás: "Egyházmegyés laudes" (ferencesek ezt imádkozzák, nem a bencés változatot)
  * Időtartamnak elég erre 20 perc.
  * Minden más maradhat üresen.
* `MENTÉS `jobb alul és ezzel a résszel elkészültünk.
> Tipp: Ha valamiben bizonytalanok vagyunk, akkor hagyjuk azt üresen. A legtöbb esetben elég ennyi.
* Az **`Események`** között van a további állítani való. Kattintsunk is bal oldalt az `Események`-re.
* A hosszú listából keressük ki először azt a sort, ahol második oszlopban a helyszínünk neve (Budapest, Országúti Ferencesek) szerepel, a harmadik oszlopban pedig az Egyházmegyés laudes, amit állítani akarunk. Kattintsunk az első oszlopban látható számra (ez egy belső azonosító) és megjelenik a Budapesti Országúti Ferencesek helyszínnek az összes Egyházmegyés laudese. A fenti sok üres sorral ne is törődjünk. 
* Az `Esemény időpontok` rész a fontos számunkra, ami éppen csak üres sorokat tartalmaz. Itt töltjük ki az egyik új sort:
  * Hét napja: "szombat"
  * Kezdés ideje: "6:30:00", legalábbis ha a helyszínről ezt tudtuk meg.
  * A többivel itt sem kell törődni.
* Mehet a `Mentés `és ezzel is megvagyunk.
* Még a **misék** adatait kell módosítanunk. Újra az `Események` listájára megyünk és kikeressük azt ahol a helyszín (második oszlop) a Budapest, Országúti Ferencesek és a szertartás (harmadik oszlop) a Szentmise. Megint a számra, az első oszlopra kattintunk, hogy előjöjjön a szentmisék listája. No, itt jó sok minden van már a listában. Tegyük rendbe.
  * "A szerdai misék mostantól hétkor vannak" -> Az `Esemény időpontok` között keressük ki a szerdát és az este hatos misénél a kezdés idejét `18:00:00`-ról írjuk át `19:00:00`-ra. 
 * "Kedden elmaradnak a misék" -> A keddi két misénél a táblázat jobb szélső oszlopában (`Törli?`) a jelölő négyzetet pipáljuk ki, ezzel törlésre előkészítve.
  * Alul `Mentés` és készen is vagyunk.

### 4. Az elvégzett munka öröme
Térjünk vissza a Google Táblázatunkhoz és jelöljük meg az oszlopban, hogy ez a visszajelzés is fel van már dolgozva. Köszönjük a munkádat.


Elsőre talán hosszúnak és bonyolultnak tűnhet a hadművelet, de ripsz-ropsz bele fogsz jönni. Hajrá!