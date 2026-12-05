# Runlikehell.io
Lommespiller – enkel musikkspiller: shuffle fra en mappe på telefonen, styres med headset og låseskjerm, bruker ingen datatrafikk.

**Versjon:** 1.10.1 · Side: https://kilemann.github.io/Runlikehell.io/

## Oppbygging
- `index.html` – forside med installasjonsinstruksjoner (nedlasting som fil er alternativ)
- `sw.js` – opprydder for gamle installasjoner (ikke slett)
- `app/index.html` – selve spilleren. Lastes ned som `Lommespiller.html` og virker som enkeltfil, eller brukes som installerbar app (PWA) med `sw.js` og `manifest.webmanifest`

## Versjoner
- **1.10.1** – Loggen 05.12 viste at Android stoppet neste sang (0–1 s inn) hver gang en sang spilte ferdig av seg selv med låst skjerm, mens Neste alltid virket. Nå byttes det til neste sang 0,4 s før slutten, mens lyden fortsatt spiller, så det ikke blir et opphold. En sang som ikke er lest inn i minnet ennå, spilles rett fra fila i stedet for å vente.
- **1.10.0** – Loggen viste at Android stoppet lyden ved sangstart (0 s) eller rundt 10 s ut i sangen med låst skjerm, ofte fulgt av «Lyden venter på data», og at nye forsøk på samme fil stoppet igjen mens Neste virket. Trolig leverer telefonen ikke resten av fila i tide. Nå leses sangen som spiller og den neste inn i minnet mens appen er våken (maks 3 sanger, filer over 60 MB spilles rett fra fila). Ingenting lagres. Treg eller mislykket lesing logges.
- **1.9.7** – Etter kodegjennomgang. Stemmen: er et klipp ikke klargjort, droppes stemmen og kommandoen utføres, i stedet for å bruke det ekstra lydelementet som tok over headset-kontrollene i 1.9.0. Loggen: «Appen ble lukket av telefonen mens musikken spilte» vises bare når musikken faktisk spilte, ikke etter vanlig lukking. Levetegnet lagres bare mens musikken spiller. Levetegn og vakthund deler én klokke.
- **1.9.6** – Installasjon ble bare en snarvei: forsiden (som samlesida lenker til) har ikke manifest, så «Legg til på startskjermen» derfra gir alltid snarvei. Instruksjonene sier nå: installer fra spilleren med «Installer app», ikke snarvei. Størrelse oppdatert til ca. 80 kB.
- **1.9.5** – «📋 Kopier logg»-knapp i hendelsesloggen: kopierer hele loggen som tekst (eldste først, med dato og appversjon) til utklippstavla, så den kan limes rett inn i en melding. Nye logglinjer får dato.
- **1.9.4** – Stopp som ikke sto i loggen: musikken sto stille, men Neste virket (appen levde). Trolige årsaker: sangstart avbrutt av Android med låst skjerm (play() avvist med AbortError, som før ble ignorert), eller en pause som ble skjult av en gammel pauseårsak. Nå: AbortError ved sangstart logges, en startvakt starter sangen på nytt hvis den står stille 2,5 s etter start uten at du har pauset, en vakt oppdager uventet pause midt i en sang og bruker automatisk fortsett, og pauseårsaker eldre enn 3 s brukes ikke lenger.
- **1.9.3** – Diagnose av stopp som ikke kommer fra lydelementet (og derfor ikke sto i loggen): appen lagrer et levetegn hvert 5. s. Loggen viser nå «Appen startet på nytt uten å ha blitt lukket» (med når den sist var i live og om musikken spilte), «Appen sto stille i N s mens musikken spilte» og Chromes freeze/resume. Ingen endring i selve avspillingen.
- **1.9.2** – Retter at appen ga opp etter 6 sekunder da Android stoppet lyden fire ganger rett etter et sangbytte med låst skjerm (alle stopp 0–1 s inn i sangen). Tette stopp regnes nå som én runde, og appen prøver videre med økende pauser (1,5 – 3 – 6 – 12 – 20 s). Maks 3 runder på 5 min. «Lyden venter på data» logges bare midt i en sang.
- **1.9.1** – Retter at «Resume» fra headsettet ikke gjorde noe etter at stemmen hadde sagt «Pause»: stemmeklippet var et eget lydelement som tok over Android-kontrollene. Klippene spilles nå via Web Audio, som ikke berører mediakontrollene. Loggen viser «Headset: spill-kommando mottatt» når Resume når appen.
- **1.9.0** – Stemmen virket bare første gang: loggen viste «synthesis-failed» hver gang telefonens talesyntese ble brukt med låst skjerm. Nå er «Pause», «Resume», «Next» og «Play» ferdige lydklipp (kvinnestemme) innebygd i appen, spilt som vanlig lyd, uten nett. Valg av stemme er fjernet. Automatisk fortsett starter etter 1,5 s, prøver opptil 3 ganger per stopp, og avbrytes av ny sang. Loggen rommer 300 linjer, og et stopp fra Android logger skjermstatus og posisjon i sangen.
- **1.8.0** – Navn, versjon og info-knapp (i) øverst til venstre, med bruksanvisning og versjonsliste.
- **1.7.2** – Feilrettinger etter kodegjennomgang: pause rett etter «neste» eller «spill» ble tolket som ødelagt fil, så sangen ble hoppet over og musikken startet igjen. En oppdatering kunne laste appen på nytt mens du hadde pause og fjerne mappevalget; nå vises «Oppdater nå» i stedet når en mappe er valgt. Ny versjon henter ferske filer forbi nettleserbufferen, så den ikke kan lagre forrige versjons filer. Shuffle spiller ikke samme sang to ganger på rad ved ny runde. Telefon som nekter å starte musikken logges. Spoling framover før sangens lengde er kjent gjør ingenting.
- **1.7.1** – Retter at appen viste forrige versjon første gang etter en oppdatering. Når ny versjon er lastet ned, lastes siden på nytt med en gang hvis musikken ikke spiller; spiller den, vises «Oppdater nå» i stedet, så sangen ikke avbrytes. Installert app ser etter ny versjon når den hentes fram, maks én gang i timen.
- **1.7.0** – Talestemme: en myk engelsk damestemme sier «Pause», «Resume» og «Next» (og «Play» ved første start) når du trykker på headsettet. Bruker telefonens egen talesyntese, uten nett. Musikk og stemme overlapper aldri, og kommandoen utføres alltid, senest etter 1,5 s, selv om stemmen ikke svarer. Stemmen kan slås av og velges selv under «Stemme». Knappene i appen gir ingen stemme.
- **1.6.0** – Retter at musikken stoppet for lett med låst skjerm. Stopper Android musikken (Bluetooth-brudd, annen app eller varsel), fortsetter den automatisk etter 2 s, maks 3 ganger på 5 min (kan slås av). En sang som henger i 10 s hoppes over. Fortsett etter pause på en fil som ikke lenger kan leses går videre til neste sang i stedet for å stå stille. Ny hendelseslogg viser hva som stoppet musikken: app-knapp, headset/låseskjerm eller Android.
- **1.5.0** – Retter to feil funnet av nye automatiske tester: en sang som ikke kunne spilles fikk også neste, gode sang hoppet over, og en ventende hopp-over kunne starte en sang etter at du hadde valgt ny mappe. Ellers uendret.
- **1.4.0** – Installasjon som app er hovedvalget: stor installer-knapp på forsiden og «Installer på hjemskjermen»-knapp i spilleren. Nedlasting som fil er flyttet til alternativ.
- **1.3.0** – Standardmappe-funksjonen er fjernet: ingenting kopieres lenger, sangene spilles rett fra valgt mappe. Tidligere kopierte sanger slettes automatisk fra appens lagring.
- **1.2.0** – Nytt navn: Lommespiller (tidligere Løpespiller). Lagringsnavn beholdt, så lagret standardmappe følger med.
- **1.1.1** – `sw.js` i rotmappa er en opprydder: fjerner den gamle service workeren fra v1.0.x som fortsatt viste den gamle spilleren på enheter som hadde åpnet den før.
- **1.1.0** – Forsiden er nedlastingsside med instruksjoner. Spilleren virker som nedlastet enkeltfil (innebygd ikon, faller tilbake til «velg mappe hver gang» når lagring ikke er tilgjengelig). PWA flyttet til `app/`.
- **1.0.1** – Nytt kassettikon på appen/snarveien.
- **1.0.0** – Første versjon: standardmappe lagret i appen, midlertidig mappe, shuffle, headset-/låseskjermkontroll (Media Session), offline (service worker).

## Tester
Testene kjører spillerens eget skript i en simulert nettleser (lydelement, mappevalg, headset/låseskjerm, installasjon) og service workerne i en simulert worker.

```
npm test
```

Krever Node 22 eller nyere. Ingen avhengigheter.

| Fil | Hva den tester |
|---|---|
| `test/helpers.test.js` | Filfiltrering, navn, tidsformat, lagring, status |
| `test/pause.test.js` | Pausekilde, automatisk fortsett, heng, fortsett på ulesbar fil, hendelseslogg |
| `test/voice.test.js` | Stemmeklipp: hvilke kommandoer som får stemme, rekkefølge musikk/stemme, reserveløsning, virker hver gang |
| `test/update.test.js` | Ny versjon tar over: ny innlasting, «Oppdater nå» under avspilling, sjekk når appen hentes fram |
| `test/player.test.js` | Mappevalg, shuffle, spill/pause/neste/forrige, spoling, feil og hopp over, Media Session |
| `test/install.test.js` | Installer-knapp, service worker-registrering, oppstart |
| `test/sw.test.js` | Service workerne, manifest og forsiden |
| `test/release.test.js` | Versjonsnummer og endringslogg er like overalt |

Ved ny versjon: sett `version` i `package.json`, og oppdater så `VERSION` i `app/index.html` og `app/sw.js`, kommentaren og bunnteksten i `index.html`, og README (`**Versjon:**` og lista over).
