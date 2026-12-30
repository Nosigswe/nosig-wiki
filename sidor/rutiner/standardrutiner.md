---
titel: "Standardrutiner"
ordning: 6
---

> Texten är från 2022 och behöver granskas. Säger en annan sida något annat gäller den sidan.

Här finns det som inte står på sidorna om [flygplatsrutiner](flygplatsrutiner.md), [kommunikation](kommunikation.md), [belysning](belysning.md), [formationer](formationer.md) och [hangarfartyg](../hangarfartyg/index.md).

## ATIS - Automatic Terminal Information Service

Många av de uppdrag vi flyger på NOSIGs server har ett ATIS-meddelande per aktiv flygbas som rullar på en radiokanal. I meddelandet berättas det bland annat om aktiv bana, temperatur, vind och lufttryck. Meddelandets uppbyggnad är:

- Information \[BOKSTAV\] – bokstaven används för att identifiera gällande meddelande. Löper A-Z.
- Active runway
- Wind
- Visibility
- Clouds/Cloud base
- Temperature
- Dew point
- Barometric pressure

## Visual operation chart (VOC)

Under ett uppdrag kan aktiva flygplatsers VOC ligga med i knäblocket, detta är i så fall kommunicerat i briefing. I VOC finns det bland annat information kring ut-/inflygningspunkter samt riktningar för trafikvarv.

![VOC över Ramat David](bilder/standardrutiner-voc-ramat-david.jpg)

## Fence in/out

När man närmar sig sitt operationsområde, och man förbereder sitt flygplan, gör man en FENCE IN. Punkterna man går igenom vid Fence in är:

1. Countermeasures – SET
2. RWR – SET
3. Radar – SET
4. Weapons – SET
5. Fuel – CHECK
6. External lights – OFF
7. Master Arm – ARM

När en pilot genomfört sin Fence in, meddelas detta till Lead genom att säga:

```
[CALLSIGNPOSITION], Fenced IN, state [bränslemängd kvar i tusental lbs]
```

På samma sätt när man flyger ut från området, görs detsamma baklänges vilket är en FENCE OUT.

## Kanalbyte

När en flight byter kanal meddelas detta på både den gamla och den nya kanalen.

```
Lead: [CALLSIGNNAMN], byt till kanal Y (alt. byt till frekvens Z).
(Flighten byter till ny radiokanal)
Lead: [CALLSIGNNAMN].
(Övriga i flighten kvitterar med nummer)
Lead: "Ny kanal", Flight-X anmäler sig.
```

Exempel på ett kanalbyte:

```
(På frekvens 251.00)
Lead: Enfield-5, Byt till kanal 3 (alt. Byt till frekvens 261)

(På frekvens 261.00, efter skälig tid för kanalbyte)
Lead: Enfield-5.
Tvåan: 2
Trean: 3
Fyran: 4
Lead: Anapa, Enfield-5-1, fyrgrupp Tomcats, 18 miles öst, 8 000 fot, för landning bana 22.
```

## Anmälan på ny kanal

En utförligare anmälan än den på sidan om [kommunikation](kommunikation.md#anmälan-på-ny-kanal):

```
Lead: [vad man checkar in till], [CALLSIGN], [Flightens storlek och typ], positionsangivelse (Bulls-call, kompassriktning), höjd, vart man är på väg/på väg att göra.
```

### AWACS/MC

```
Lead: [AWACS], [CALLSIGN], [Flightens storlek och typ], positionsangivelse (gärna ett Bulls-call), höjd, vart man är på väg/på väg att göra.
```

## Okontrollerad flygplats

Utförligare varianter av sändningarna på sidan om [kommunikation](kommunikation.md#kommunikation-vid-okontrollerad-flygplats).

### Start

```
[Flygbas], [CALLSIGN], Startar [aktiv bana], mot Exit Y/Riktning/gradtal
```

### Landning

```
[Flygbas], [CALLSIGN], anmäler sig för landningsvarv v, XX nm/km (till basen).
[Flygbas], [CALLSIGN], taxar till platta Y
```

## Kontrollerad flygplats

Vid vissa tillfällen finns det någon som sitter som flygledare och kontrollerar trafiken. Vid ett sådant tillfälle utökas kommunikationen något, då flygledaren dirigerar alla flighter i sina rörelser. Flighterna behöver dock inte längre hålla koll på varandra, utan bara följa flygledarens meddelanden. Nedan följer en rad sändningar som kan göras runt en kontrollerad flygplats.

### Incheckning ATC

```
Lead: [Flygbas], [CALLSIGN]
ATC: [CALLSIGN], [Flygbas]
Lead: [CALLSIGN], [Flightens storlek och typ], vid [Parkeringsplats], (med information [ATIS-bokstav])
ATC: [CALLSIGN], [Flygbas] aktiv bana NN, QNH ZZZZ, (vind XXX grader, YY knop, om ingen ATIS-bokstav anges)
Lead: Bana NN aktiv, QNH ZZZZ, [CALLSIGN]
```

### Taxi

```
Lead: [Flygbas], [CALLSIGN], begär taxi till bana NN.
ATC: [CALLSIGN], [Flygbas], taxa till hållpunkt bana NN, via Y, Z.
Lead: Taxar till hållpunkt bana NN, via Y, Z, [CALLSIGN]
(När man taxat till hållpunkten)
Lead: [Flygbas], [CALLSIGN], vid hållpunkt bana NN.
```

### Start

```
ATC: [CALLSIGN], [Flygbas], ställ upp bana NN
Lead: Ställer upp bana NN, [CALLSIGN]
(Flighten väntar tills ATC ger starttillstånd)
ATC: [CALLSIGN], [Flygbas], Vinden XXX grader, YY knop, höger/vänstersväng, klart starta bana NN
Lead: XXX grader, YY knop, höger/vänstersväng, klart starta bana NN, [CALLSIGN]
```

### Landning

```
Lead: [Flygbas], [CALLSIGN]
ATC: [CALLSIGN], [Flygbas]
Lead: [Flygbas], [CALLSIGN], [flightstorlek] [modul], X miles [kompassriktning] Y ft, för landning.
ATC: [CALLSIGN], kontakt, sväng [kompassriktning] för [entrypunkt].
Lead: [kompassriktning] för [entrypunkt], [CALLSIGN]
ATC: [CALLSIGN], sjunk till [höjd MSL]
Lead: Sjunk till [höjd MSL], [CALLSIGN]
Lead: [Flygbas], [CALLSIGN], vid [entrypunkt].
ATC: [CALLSIGN], rapportera banan i sikte.
Lead: Rapportera banan i sikte, [CALLSIGN].
Lead: [Flygbas], [CALLSIGN], Banan i sikte.
ATC: [CALLSIGN], vinden X knop, Y grader, klar för trafikvarv, [aktiv bana].
Lead: Klar för trafikvarv, [aktiv bana], [CALLSIGN]
Pilot: [CALLSIGN], svänger final.
ATC: [CALLSIGN], vinden X knop, Y grader, klart landa [aktiv bana].
Pilot: klart landa [aktiv bana], [CALLSIGN]
```
