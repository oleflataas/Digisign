# Digisign

Egen skjermstyring for TV-en i butikkens glassvegg. Fra en nettside på PC-en lages kampanjer (POS, bilder, video), med periode og visningsplan. En spiller-app på en HDMI-stikk (Strong Leap Air / Google TV) viser dem på TV-en. Når ingen kampanje er aktiv, går skjermen over til logoen.

**Status:** plan og klikkbar skisse. Ingenting er bygget ennå.

- Live skisse (artefakt): https://claude.ai/artifact/U2DyEGL1De2vcCph5No98P
- Kilde for skissen: [`plan/index.html`](plan/index.html). Åpne filen i en nettleser for å se den lokalt.

## Hva løsningen gjør

- Kampanjeveiviser: last opp POS (PDF), bilder eller video, velg landskap eller portrett, og filene smartskaleres til skjermens format.
- Månedskalender med ukenummer for perioden; dager, klokkeslett og visningstid kan settes per fil.
- Tekst på annonsen med maler (stripe, merkelapp, bare tekst, klistremerke) og smart plassering der bildet er roligst.
- Kampanjer kan legges i kø lenge før de starter; utløpte kampanjer erstattes av logo.
- Valgfri fast tekst (f.eks. åpningstider) under Innstillinger, av som standard.

## Arkitektur

PC (nettleser, adminside) → skytjeneste (database for kampanjer + lagring av ferdig skalerte filer) → spiller-app på stikken henter planen hvert minutt, lagrer filene lokalt og velger hva som vises ut fra klokka → TV via HDMI. Uten nett fortsetter stikken fra lokal kopi.

## Hva som kreves

- Strong Leap Air (eller tilsvarende Google TV-stikk) med egen strømadapter, eller proffskjerm med innebygd nettleser.
- Skjerm: 43" på høykant ved 2–3 m avstand; 400–700 nits innendørs, 2 500+ nits ved dagslys på glasset.
- Skytjeneste (f.eks. Supabase) for database, lagring og innlogging.
- Godkjenning fra IT for nettverk (eget gjeste-/IoT-nett).

## Roadmap

| Fase | Innhold |
|---|---|
| 0 · Avklaring | IT og nettverk, hvem bruker adminsiden, valg av skytjeneste, skjermvalg |
| 1 · Prototype | Adminside med veiviser, kalender, smartskalering og tekstmaler; spillerside i kiosk-nettleser; én skjerm i en uke |
| 2 · Egen app | Android TV-app med lokal cache og autostart, «pålogget»-status, sammenkobling med kode, videokonvertering på server |
| 3 · Utvidelser | Flere skjermer og grupper, prismaler, åpningstider, varsler når en skjerm er offline |

## Må avklares

IT-godkjenning, riktige priser (prisopplysningsregler), kommunale skiltregler for lysreklame mot gate, skjermtype i vindu, merkevare og skrift (Elkjøps egen skrift krever lisens; skissen bruker Barlow Condensed), og hvem som får driftsvarsler.

## Mappestruktur

```
plan/index.html           Klikkbar skisse og plan (samme som artefakten)
skills/blueprint/SKILL.md Skillen /blueprint som ble laget ut fra dette prosjektet
```
