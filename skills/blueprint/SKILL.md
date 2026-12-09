---
name: blueprint
description: Starter et nytt prosjekt som en «blueprint» før noe bygges. Stiller gode spørsmål om hva som skal lages, og leverer et første utkast som en artefakt med kort oppsummering, klikkbart skjermutkast, plantegning (arkitekturdiagram), hva som kreves og en roadmap i faser. Bruk når brukeren skriver /blueprint, eller ber om en plan, skisse eller blueprint for en app, et program, et system eller en fysisk løsning før den bygges.
---

# Blueprint

Målet er et førsteutkast brukeren kan jobbe videre med *før* noe bygges: hva løsningen gjør, hvordan den ser ut, hvordan delene henger sammen, hva som kreves, og en roadmap. Ikke skriv produksjonskode i denne fasen. Bygg først når brukeren sier det.

Svar på brukerens språk (normalt norsk bokmål).

## 1. Start: forstå idéen

Brukeren kan gi idéen etter kommandoen (`/blueprint skjerm i glassveggen …`), med bilder/skjermbilder, eller ingenting. Les alt som følger med, også bilder (produkter, eksisterende systemer, skisser), og trekk ut det du kan før du spør.

Spør så med AskUserQuestion, i høyst to runder med opptil 4 spørsmål hver. Hvert spørsmål skal kunne leses alene, ha 2–4 konkrete alternativer, og et anbefalt alternativ først der du har en klar anbefaling. Ikke spør om noe som allerede er sagt eller som har en åpenbar standard: velg standarden og skriv den som en antakelse i utkastet.

Runde 1 – kjernen (hopp over det som er kjent):
- Hva skal det gjøre, i én setning? (hvis ikke gitt)
- Hvem bruker det, og hvem ser resultatet? (f.eks. ansatte som styrer, kunder som ser)
- Hvor skal det kjøre? (nettside, PC-program, mobilapp, fysisk enhet/hardware, kombinasjon)
- Hva er viktigst i første versjon? (fart, lav kostnad, driftssikkerhet, enkel bruk)

Runde 2 – detaljer som endrer arkitekturen (velg de som er relevante):
- Nøkkelfunksjoner (multiSelect, foreslå 4 ut fra idéen)
- Data og integrasjoner (egne filer, eksisterende systemer, innlogging, flere brukere/steder)
- Krav til drift (må virke uten nett, tidsstyring, varsler, flere enheter)
- Rammer (budsjett, IT-godkjenning, lover/regler, merkevare, maskinvare som allerede finnes)

Er svarene nok til et godt utkast, gå videre. Resten blir antakelser og «Må avklares».

## 2. Sjekk det som avgjør om det går

Finn ut av fakta som avgjør gjennomførbarheten (hva en enhet faktisk kjører, om en API finnes, lisenser, regler) med søk eller verktøy hvis det er tilgjengelig. Ikke dikt opp fakta, priser eller modellnavn: si hva som er sjekket og hva som er usikkert. Pek ut den enkleste veien som virker (f.eks. «installer en app i stedet for å flashe enheten»).

## 3. Lag artefakten

Les artefakt-guiden først (guide med intent, deretter pages, design og diagrams) og følg den. Én side, skrevet til en fil i arbeidsmappen og publisert. Seksjonene, i denne rekkefølgen:

1. **Toppstripe:** prosjektnavn + konklusjonen som tittel (er det gjennomførbart, og hovedgrepet), 2–3 setninger, og «Dette er en plan og en skisse. Ingenting er bygget ennå.»
2. **Kort oppsummering:** hva løsningen gjør, 3–5 punkter.
3. **Klikkbart utkast av hovedskjermen** (det brukeren jobber i): ser ut som et ferdig produkt, med troverdige eksempeldata merket som eksempel, og hovedflyten virker (legg til, rediger, forhåndsvis, filtrer – det som er kjernen). Kompakt layout uten dødplass.
4. **Det sluttbrukeren ser** (hvis noen andre ser resultatet, f.eks. kunder): de viktigste tilstandene side om side.
5. **Plantegning:** inline SVG-diagram av hvordan delene henger sammen, med merkede piler («laster opp», «henter hvert 60. s»), og en bildetekst som sier det viktigste arkitekturvalget. Eventuelt et lite eksempel på dataene som flyter.
6. **Hva som kreves:** maskinvare, programvare/tjenester, kontoer og tilganger, kompetanse, og kostnadsnivå der det er kjent.
7. **Valg og alternativer:** tabell med arbeid, robusthet og kommentar; marker anbefalingen.
8. **Regler/logikk** som løsningen følger (tidsstyring, prioritet, hva som skjer når noe feiler).
9. **Roadmap i faser:** 0 Avklaring, 1 Prototype, 2 Driftssikker versjon, 3 Utvidelser – hver med konkrete leveranser.
10. **Må avklares:** risiko og beslutninger (IT, lover, merkevare, drift, maskinvare), med antakelsene du gjorde.

Sjekk siden i nettleser (Playwright hvis tilgjengelig) for skriptfeil og at hovedflyten virker, før du publiserer.

## 4. Lever og iterer

Gi lenken og en kort oppsummering i chatten: hva utkastet viser, hvilke antakelser som ble gjort, og 1–3 spørsmål som ville gjort neste versjon bedre. Endringer brukeren ber om (i chat eller i kommentarer på artefakten) gjøres i samme artefakt, testes og publiseres på nytt. Hold UI-et kompakt, og la forhåndsvisninger følge det brukeren velger.

Når brukeren sier at planen er klar, foreslå å starte fase 1 og hva den første leveransen blir.
