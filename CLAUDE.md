# Macka. – pokyny pre Claude Code

## Dohoda (najdôležitejšie)
- **Komunikuj vždy po slovensky, krátko a vecne.**
- **Pred každou zmenou kódu najprv krátko povedz, čo by si zmenil, a počkaj na potvrdenie („áno“).** Čítať a prezerať súbory môžeš bez pýtania.
- Pred prácou si stiahni najnovší stav (`git fetch` + `origin/main`), na appke pracuje viac relácií naraz.

## Bezpečnosť – repozitár je VEREJNÝ
- Do kódu **nikdy** nedávaj údaje zákazníkov, mená ani mzdy zamestnancov, e-maily, heslá ani kľúče.
- Objednávky, výplaty a ľudia sú len vo Firebase. Pole `SEED_ORDERS` musí ostať prázdne.
- `firestore.rules` obsahuje vymyslené e-maily, skutočné pravidlá sú vo Firebase konzole.

## O appke
- **Macka.** (vždy s bodkou) je názov cukrárne aj appky. Web cukrárne: https://www.mackinetorty.sk
- Appku používajú len dvaja ľudia (majitelia), zamestnanci k nej prístup nemajú.
- Beží na GitHub Pages: https://pipopd.github.io/macka/ (vetva `main`, koreň). Po pushi do `main` sa sama aktualizuje do 1–2 minút.
- Statická PWA bez build kroku: `index.html` (HTML + CSS + JS v jednom), `cennik-web.js`, `firebase-config.js`, `sw.js`, `manifest.webmanifest`, ikony.
- **Pri každej zmene kódu zvýš verziu cache v `sw.js`** (`mt-cache-vN`).
- Vzhľad: krémové pozadie, farebné zaoblené dlaždice, písma Fraunces (nadpisy) a Nunito (text), tmavý režim. Jednotný štýl podľa Vianoc: karty s bordovým pruhom vľavo a bordovým nadpisom, tučné čísla, záložky v mriežke s ikonami, súhrnné dlaždice `.v-sum`/`.v-st` (farba podľa sekcie cez `--sec`); hlavné menu má dátum a rýchly prehľad (Vianoce, SMS, tržby, záloha – `homeSum`).

## Firebase
- Projekt `mackine-torty` (plán Spark, bez automatických záloh), SDK 10.14.1 z gstatic, offline cache zapnutá.
- Prihlásenie e-mail + heslo, 2 účty. Firestore pravidlá povoľujú len tieto dva účty (cesta `apps/**`).
- Dokumenty:
  - `apps/vianoce2026`: `{cakes, boxes, pair, rez, dph, plan, done}`; koláč `{id, name, recId, batch, items}` – `recId` = recept, z ktorého sa berie norma (staré `batch`/`items` v koláči sú len záloha spred presunu noriem do receptov), `rez` = rezerva na straty v %, `dph` = sadzba DPH na predaj v % (marža krabičiek sa ráta bez DPH); `plan` = `{idKrabičky: ks}` koľko krabičiek piecť spolu aj do zásoby (Pečenie, Suroviny a Balenie rátajú s väčším z objednaných a plánu); `done` = akcia ukončená (presunie sa v Akciách medzi Ukončené, údaje ostávajú); objednávky v `apps/vianoce2026/orders/{id}`: `{no, name, contact, lines[{kind: box|mix|cake, id, qty, note}], price, p0, note, sms, odb}` (`p0` = cena výslovne 0 €, inak prázdna/0 cena = podľa krabičiek; `sms` = čas odoslania SMS potvrdenia, `"no"` = SMS sa neposiela (tlačidlo „Bez SMS“); `odb` = iný odber ako štandard, napr. „21. 12. o 15:30“ – SMS (bez zoznamu krabičiek, s cenou a adresou `ADR` M. R. Štefánika 32, Prievidza) potom napíše „Odber {odb} na adrese … Poprosíme o potvrdenie objednávky.“, inak „Odber 22. 12. od 16:00 do 19:00 alebo 23. 12. od 9:00 do 15:00 na adrese … Poprosíme o potvrdenie objednávky a ktorý deň odberu Vám vyhovuje.“; poznámka do SMS nejde; `odbMig` v `apps/vianoce2026` = dátumy odberu z poznámok už jednorazovo presunuté do `odb`; Objednávky majú tlačidlo „Poslať SMS ďalšiemu“)
  - `apps/vyplaty`: `{people:[{id, name, type: emp|brig, rate, meal, sun, wkd, satp, sunp, dov, par, dovN, active, sheet, email}], gs:{url, token}}`; mesiace v `apps/vyplaty/months/{RRRR-MM}`: `{entries:{osobaId:{days, hours, sundays, sat, sunh, wkd, hol, vac, par, rew, candy, extra, note, imported, sent, rt:{rate,meal,sun,wkd,satp,sunp}} alebo {fixed: suma}}}`
  - Dochádzka: Apps Script `google-apps-script/Dochadzka.gs` (priečinok „Mackine Torty“ na Drive, Sheet na osobu, hárky podľa mesiacov). `people.sheet` = názov Sheetu, `gs` = URL a kľúč skriptu (len vo Firebase). Vracia aj obsah tabuľky cien surovín (akcia `suroviny`). Načíta dni, hodiny, nedele, hodiny v sobotu a v nedeľu, sviatok (zoznam sviatkov posiela appka – `vSkHol`), dovolenku a paragraf (poznámka) a posiela výplatu e-mailom.
  - `apps/cennik`: `{src, napSeed, kolDel, torty:[…], kolace:[…], napoje:[…]}`; položka `{id, name, desc, valid, flav, note, vars:[{n, d, p, od, u, min}]}`
  - `apps/suroviny`: `{sheet, sync, items:[{id, name, unit: kg|l|ks, pack, price, sup, note}]}` – katalóg surovín, `price` = € **bez DPH** za balenie `pack` (firma je platiteľ DPH). Normy sa párujú podľa `ingId`, inak podľa názvu. Vajce/vajíčko/žĺtok/bielok (každý tvar) v norme sa vždy počíta ako jedna surovina Vajce (ks) z katalógu: 1 ks = 1 vajce, gramy cez vajce 50 g, žĺtok 20 g, bielok 30 g; v nákupnom zozname jeden riadok. Samostatné vaječné suroviny v katalógu majú značku „nepoužíva sa“. **Tabuľka je hlavná:** katalóg sa automaticky načíta z prepojenej Google tabuľky „Macka. – Suroviny a ceny“ (`sheet` = ID, Apps Script akcia `suroviny`, najviac raz za hodinu, `sync` = posledné načítanie) a je presne podľa nej (názvy, balenia, ceny; čo v tabuľke nie je, z appky zmizne; pri zhode názvu ostáva id, aby sa nerozbili väzby noriem; menej ako 5 riadkov = chyba, nič sa nemení). Pri prepojenej tabuľke sa suroviny v appke len zobrazujú; v Náklady → Suroviny je zoznam „Nesedí s tabuľkou“ (suroviny z noriem bez zhody v tabuľke). (CSV import, záložka Záloha vo Výplatách, „Obnoviť pôvodné ceny“ v Cenníku a návod na nastavenie skriptu v Zálohe boli z appky zámerne odstránené; nahrávanie objednávok zo súboru je vo Vianoce → Objednávky pod „Ďalšie možnosti“; nastavenie Google dochádzky a prepojenej tabuľky surovín je po prepojení zbalené do „Ďalšie možnosti“.)
  - `apps/recepty`: `{mig, items:[{id, name, cat, yield, alg, batch, items[{name, qty, unit: g|kg|ml|l|ks, ingId}], cakeId, parts:[{t, ingr, steps}], note}]}` – recepty a normy (texty len vo Firebase, nikdy v kóde). `alg` = alergény EÚ 1–14, `batch`/`items` = norma na 1 dávku (`batch` = ks z dávky, chýba = 1, `ingId` = surovina z katalógu), `cakeId` = pôvodný koláč (len pri importe), `mig` = normy z Vianoc už jednorazovo prenesené. Nahrávanie receptov zo súboru bolo z appky odstránené.
  - `apps/marze`: `{dph, rez, odpis, kart, popl, ciel, odv, hod, hodM, fix:[{id, name, sum, per: m|r, cat: c|f}]}` – nastavenie marží koláčov (percentá; `""` = nezadané, počíta sa ako 0 s upozornením „chýba“) a fixné náklady bez DPH (`cat` c = Cukráreň, f = Firma, `per` r = ročne ÷ 12). `hod`/`hodM` prázdne = z Výplat (výplaty ÷ hodiny, priemer posledných 12 mesiacov; k `hod` sa pripočítajú odvody `odv`). Recept má `min` = minúty aktívnej práce na dávku. Varianta v cenníku koláčov má `rec` (recept, inak podľa zhody názvu) a `q` (ks v cene za celok, inak číslo „N ks“ z popisu, inak celá dávka).
  - `apps/nastavenia`: staré, nepoužíva sa.
  - `apps/zaloha`: `{last, file, size, docs, err, errAt}` – stav zálohy, zapisuje ho len Apps Script.
- Záloha: `Dochadzka.gs` (+ manifest `google-apps-script/appsscript.json` so scope `datastore`) každú noc o 3:00 cez Firestore REST pod účtom vlastníka projektu uloží všetko z `apps/**` (bez `apps/zaloha` a bez `gs.token`) do priečinka „Macka. zálohy“ na Drive ako `macka-zaloha-RRRR-MM-DD.json`, drží 30 dní. Sekcia Záloha v appke: stav, zoznam, stiahnutie, obnova (najprv záloha aktuálneho stavu). Upozornenie v menu, ak je záloha staršia ako 7 dní.
- Zmeny v `cennik-web.js` sa do existujúcej databázy nepremietnu samé (treba jednorazovú úpravu s príznakom ako `napSeed`/`kolDel`, alebo úpravu v appke).

## Sekcie (hlavné menu)
Akcie (sezónne akcie, prebiehajúce hore, ukončené dole; zoznam `AKCIE` v kóde, ďalšie akcie podľa vzoru Vianoc) → Vianoce 2026 (hotové; tlačidlo Ukončiť akciu je na konci záložky Krabičky; Koláče: krabička → koláč → detail s normou z prepojeného receptu, koláče sa nepridávajú a normy sa nenahrávajú (normy sú v Receptoch); Objednávky: nová/úprava, zoznam, SMS; nákupný zoznam s cenami a marža krabičiek), Recepty a normy (jedna sekcia, dlaždica Normy zrušená; zoznam podľa abecedy, detail s alergénmi, normou s cenami a postupom po častiach, úprava normy aj textu, nahratie zo súboru; fotky zatiaľ nie), Cenník – Torty/Koláče/Nápoje (hotové), Výplaty (hotové), Záloha (hotová), Náklady – Suroviny (katalóg s cenami, hotový), Náklady – Marže koláčov (suroviny a obaly + straty + práca + réžia + neodpredané + poplatky za karty, DPH 23 %, cieľová marža a odporúčaná cena), Náklady – Cukráreň a Firma (fixné mesačné náklady pre réžiu).
Kalendár a Správy boli zámerne odstránené, nevracať ich.

## Výplaty – výpočet
hodiny × hodinovka + dni × strava − nedele × odpočet + sobota hod × hodinovka × príplatok sobota % (predvolene 50) + nedeľa hod × hodinovka × príplatok nedeľa % (predvolene 100) + (sviatok + dovolenka + paragraf) hod × hodinovka + odmeny + Candy Bar + Iné, zaokrúhlené na celé eurá. Mesiac si pri prvom zápise uloží sadzby (`rt`), aby zmena sadzieb neprepísala históriu. Brigádnici nemajú dovolenku ani paragraf. Staré pole `wkd` (víkend hod × `rt.wkd`) ostáva len pre staré mesiace. Sviatok na víkend = víkendový aj sviatkový príplatok (sčítavajú sa). Sviatky s príplatkom 100 % určuje appka (`vSkHol` v index.html): 1.1, 6.1, Veľký piatok, Veľkonočný pondelok, 1.5, 8.5, 5.7, 29.8, 15.9, 1.11, 24.–26.12; 1.9 a 17.11 len do 2024; 28.10 nie. Pracuje sa aj vo sviatky, voľný sviatok sa neprepláca. Dovolenka a paragraf: `dovN` = nárok dní/rok, čerpanie sa ráta z mesiacov roka (1 deň = 8 h), paragraf max 7 dní/rok (len upozornenie). Staré texty `dov`/`par` sa ukazujú, len kým nie je `dovN`.

## Marže koláčov – výpočet
Na 1 predajnú jednotku (1 ks pri €/ks, inak `q` ks): suroviny z normy (obaly sú riadky normy) × (1 + straty %) + práca (min/60 × cena hodiny ÷ dávka) + réžia (min/60 × fixné náklady za mesiac ÷ hodiny za mesiac ÷ dávka); k tomu neodpredané kusy (náklad × o/(100 − o)) a poplatky za karty (cena s DPH × podiel kartou % × poplatok %). Predaj bez DPH = cena ÷ 1,23. Marža = zisk ÷ predaj bez DPH. Odporúčaná cena = náklad ÷ (1 − cieľ − (1 + DPH) × poplatky), s DPH, zaokrúhlená nahor na 0,10 €.

## Plán (poradie)
1. Výplaty: údaje automaticky z jedného Google Sheetu s dochádzkou (pravdepodobne Google Apps Script), ručne len odmeny; e-maily zamestnancov (len vo Firebase) a odoslanie výplaty e-mailom.
2. Automatická denná záloha celej appky na Google Drive (30 dní), záloha v hlavnom menu, upozornenie ak chýba > 7 dní.
3. Normy surovín → nákupný zoznam.
4. Náklady a cena torty (prepojenie s cenníkom, marža).
5. Recepty s fotkami.
