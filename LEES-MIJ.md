# Website La Main

> ## Deze tak `nieuw` is de werkversie (30-12-2026)
>
> Hier staat de site zoals hij **1 januari 2027 om 00:00 live gaat**. Dat
> gebeurt vanzelf: een taak op de pc van Robbie zet deze tak dan op `main`, en
> daarmee op la-main.nl. Tot dat moment staat op `main` nog de "binnenkort
> online"-pagina.
>
> **Wijzig dus hier, op `nieuw`, en niet op `main`.** Komt er tussentijds iets
> op `main` terecht, dan loopt de livegang om middernacht vast.
>
> Robbie bouwt deze tak uit een eigen kopie
> (`la-main-opzetjes\pagina-h\index.html`). Zijn script stopt uit zichzelf als
> het werk van een ander overschreven zou worden, maar laat het hem even weten
> als je `index.html` verandert, dan houdt hij zijn kopie gelijk.
>
> Gaat er iets mis met deze tak, dan gaat de markering `veilig-1-januari` live:
> de versie van 30 december. De site staat er dan in elk geval.

De site van La Main, massage in Eindhoven en Nuenen. Eén pagina met een
afspraakplanner. Geen framework en geen bouwstap: `index.html` openen en het
werkt.

Online: **https://la-main.nl** (www stuurt door naar het hoofdadres, HTTPS staat
aan, zoekmachines mogen erin sinds 09-10-2026).

| Bestand | Wat het is |
|---|---|
| `index.html` | De hele pagina: opmaak, teksten en de planner. |
| `foto/` | Vijftien beelden uit de eigen fotoshoot van 15-10-2026. |
| `video/` | `la-main.mp4`: de film van 40 seconden met geluid (720x1280, 6,9 MB) plus het stilstaande beeld ervoor. `kop-telefoon.mp4`: de eerste 10 seconden zonder geluid (0,9 MB) voor de kop op de telefoon. |
| `Shoot/` | De onbewerkte bestanden van de shoot: 111 foto's en twee films, samen 2,7 GB. Staat in `.gitignore` en gaat dus **niet** mee naar GitHub. |
| `lettertypes/` + `lettertypes.css` | Prata, Cormorant Garamond en Montserrat, in de site zelf. Er wordt niets bij Google opgehaald. |
| `CNAME` | `la-main.nl`, zodat GitHub Pages het eigen adres gebruikt. |

## Wijzigen en publiceren

De pagina wordt gebouwd uit de werkversie in
`C:\Users\Robbi\Projects\la-main-opzetjes\pagina-h\index.html`. Eén commando
bouwt, telt na en zet het op deze tak:

```powershell
C:\Users\Robbi\Projects\la-main-opzetjes\bron\naar-de-tak.ps1
```

Dat haalt eerst op wat anderen aan de tak hebben gedaan en stopt als hun werk
overschreven zou worden. Met `-droog` bouwt hij alleen.

Live zetten doet `bron\live-1-januari.ps1`: die zet deze tak op `main`. Op
1 januari om 00:00 draait dat vanzelf (geplande taak "La Main live 1 januari",
logboek in `la-main-opzetjes\live-1-januari.log`). Daarna is `main` de site en
is deze tak niet meer nodig.

Pushen gaat met een eigen sleutel (`~/.ssh/la-main`), die als
implementatiesleutel met schrijfrechten in de repository staat. Daardoor is er
geen wachtwoord of token nodig.

## Mail

`info@la-main.nl` loopt via **iCloud+ met een eigen domein**, op het Apple-ID van
Danny. MX, SPF, DKIM en de controlecode staan bij Mijndomein in de DNS. DMARC
staat op `p=none`: meekijken, nog niets weigeren.

## Boeken: de planner en Cal.com

**Werkt sinds 26-10-2026.** De pagina rekent zelf niets vast. Hij bepaalt de
massage, de duur en, bij op locatie, de reistijd en reiskosten op postcode, en
stuurt de klant daarna door naar Cal.com. Daar kiest de klant dag en tijd, en de
afspraak komt in de agenda **Werk** van Danny (iCloud). Zij beheert haar agenda
dus zelf.

| Afspraaktype | URL | Dagen en tijden | Pauze erna | Tijdslot-interval |
|---|---|---|---|---|
| Salon Eindhoven | `salon-eindhoven` | ma, wo 09:00 – 17:00 | 15 min | 15 min |
| Salon Nuenen | `salon-nuenen` | di 09:00 – 17:00 | 15 min | 15 min |
| Op locatie | `op-locatie` | ma, di, wo 19:00 – 22:00 · do 09:00 – 17:00 én 19:00 – 22:00 · vr 09:00 – 17:00 | 60 min | 60 min |
| Op locatie · duo | `op-locatie-duo` | hetzelfde, maar de avonden tot **23:00** | 60 min | 60 min |

Het **tijdslot-interval** is de belangrijkste instelling. Zonder die instelling
zet Cal.com de starttijden op een raster ter grootte van de gekozen duur: bij
twee uur op locatie was dan alleen 19:00 boekbaar en 20:00 niet. Met een
interval van 60 minuten kan er elk heel uur begonnen worden.

Weekenden dicht. Minimaal 12 uur van tevoren boeken. Alle drie vragen om naam,
e-mail, **telefoonnummer (verplicht)** en **welke massage**. Op locatie vraagt
daarnaast **voor wie** en moet Danny elke aanvraag zelf goedkeuren
(*Vereist bevestiging* staat aan).

- Eén afspraaktype per plek. De site geeft de gekozen duur mee als
  `?duration=`, de berekening als `?notes=` en bij op locatie het adres van de
  klant als `?location=`.
- Een **stel** gaat naar het eigen afspraaktype `op-locatie-duo`: twee
  behandelingen direct na elkaar, door Danny alleen. Dat type kan 120 tot 240
  minuten en heeft 's avonds een uur langer de tijd (tot 23:00). Het gewone
  `op-locatie` doet 60, 90 of 120 minuten voor één persoon.
- Een duo kan **niet in de salon**: er is één behandelkamer, dus de ander zou een
  uur moeten wachten. De planner biedt het daar ook niet aan.
- Gratis abonnement volstaat. Het logo van Cal.com blijft onderaan staan.
- Cal.com rekent **niets** met reisafstand. De marges hierboven zijn vast.
- **Geen vragen over gezondheid, blessures of zwangerschap in Cal.com**: dat
  zijn gezondheidsgegevens en die horen bij de intake, niet in een
  boekingssysteem. De zwangerschapsmassage is alleen een keuze, geen vragenlijst.

### Wat de planner op de site doet

Zes stappen: waar → welke massage → hoe lang → (op locatie) voor wie → (op
locatie) adres → overzicht.

- **Vier massages**, alle vier dezelfde prijs: ontspanningsmassage, ontspanning
  met cuppen, alleen cuppen, zwangerschapsmassage. De prijs hangt alleen af van
  de duur: 60 min € 90 · 90 min € 130 · 120 min € 170. Door Danny bevestigd
  op 29-12-2026.
- Een **strippenkaart**: vijf behandelingen vooraf en de zesde erbij, of acht
  vooraf en tien krijgen. Een jaar geldig, voorrijkosten komen er los bij. Kan
  ook voor duomassages gebruikt worden. Betalen gaat ter plaatse, net als bij
  een gewone behandeling.
- **Een stel** betaalt twee keer de behandeling en één keer reiskosten, en krijgt
  de dubbele tijd mee naar Cal.com (2 × 90 min = `duration=180`).
- **Op locatie werkt La Main alleen bij vrouwen en bij stellen.** Kiest iemand
  "een man", dan blokkeert de planner met een uitleg en een verwijzing naar de
  salon. Besluit van Robbie en Danny, 26-10-2026.
- Buiten het werkgebied of boven 35 minuten reistijd kan er nooit direct geboekt
  worden; daar staat dat de klant contact opneemt.

De voorrijkosten zijn **€ 20 vast**, ongeacht de afstand, binnen een werkgebied
van twaalf gemeenten rond Brandevoort. Een stel betaalt dat één keer samen,
want ze rijdt maar één keer. Verder weg is maatwerk: daar staat op de pagina
een telefoonnummer en een mailknop in plaats van een boekknop.

Alles wat je wilt wijzigen staat in `CONFIG` bovenin het laatste script van
`la-main-opzetjes\pagina-h\index.html`. Het inrichtblad van Cal.com staat in
`la-main-opzetjes\CAL-COM-INRICHTEN.md`.

## Beeld

Sinds 15-10-2026 staat er eigen werk op de site. De bron ligt in `Shoot/`;
het uitsnijden gaat met `la-main-opzetjes` (zie het geheugen voor de scripts).
De film komt uit `Tezza-7745.MOV`; er is ook een zwart-witte versie van
dezelfde montage (`Tezza-5116.MOV`) die nu niet gebruikt wordt.

De film staat met `preload="none"` op de pagina: er wordt niets geladen tot
iemand op afspelen drukt. Alleen het stilstaande beeld (64 kB) komt mee.

**De kop.** De film is staand geschoten en past alleen beeldvullend op een
telefoon. Daarom draait op een smal scherm (tot 900 px) de korte lus in de kop,
en blijft op een breed scherm de foto staan. Een breed scherm haalt die film
**niet** op: hij staat op `preload="none"` en wordt pas door een klein stukje
JavaScript geladen als het scherm smal genoeg is. Wie "minder beweging" heeft
ingesteld, krijgt de foto. Nagemeten: op 1440 px wordt er geen enkele mp4
opgehaald, op 390 px 901 kB.

Het scrolleffect gebruikt bewust alleen close-ups; de opnames van veraf staan
bij "In de salon" en "Op locatie".

## Wat nog ontbreekt

- **De productfoto van de olie.** Zolang die er niet is, staat de olietekst in
  één kolom in het midden; met foto wordt het weer twee kolommen.
- **Haar verhaal.** Naam en portret staan er sinds 15-10, maar opleiding,
  ervaring en waarom ze dit doet nog niet. De vragen staan in
  `C:\Users\Robbi\Projects\la-main-opzetjes\VRAGEN-VOOR-LA-MAIN.md`.
- Een privacyverklaring. Het KvK-nummer (93906803) staat sinds 29-12 onderaan.
  Annuleringsvoorwaarden komen er bewust niet: besluit van Danny, 29-12-2026.
- In het menu bovenaan staat nog geen verwijzing naar de strippenkaart.
