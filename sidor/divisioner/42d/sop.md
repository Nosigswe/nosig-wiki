---
titel: "42d SOP"
ordning: 5
---

![Before Take Off Read This](bilder/sop-before-take-off-read-this.jpg)

[Video: 42d Fighter SOP](https://www.youtube.com/watch?v=AuvOsyEzm2k)

## Snabb uppstart

![F-16 Cockpit overview](bilder/sop-f-16-cockpit-overview.jpg)

Denna ordning behöver inte följas slaviskt och alla hittar sina varianter på vad man gör och när man gör det. Se den mer som en guide för att inte glömma någonting. Den är gjord för att följa ett flöde där man gör flera saker åt gången i samma område av cockpit.

|  |  |  |
| --- | --- | --- |
| **1** | THROTTLE | OFF |
| **2** | MAIN POWER SW | MAIN PWR |
| **3** | JET FUEL | START 1 (2 om det är väldigt varmt eller på hög höjd) |
| **4** | PARKING BRAKE | PARKING BRAKE |
|  | *Låt motorn spola upp till 20% RPM* *Flytta sedan throttle till IDLE* |  |
| **5** | LEFT HDPT | ON |
| **6** | RIGHT HDPT | ON |
| **7** | FCR | FCR |
| **8** | RDR ALT | RDR ALT |
| **9** | INTERNAL LIGHTING | Enligt önskemål |
| **10** | MMC | MMC |
| **11** | ST STA | ST STA |
| **12** | MFD | MFD |
| **13** | UFC | UFC |
| **14** | INS | ALIGN STORE HDG |
|  | *Rör **INTE** flygplanet, dess kontrollytor* *eller ändra dess last under alignment* |  |
| **15** | GPS | GPS |
| **16** | IFF MASTER SW | NORM |
| **17** | ANTI-COLL | FLIGHT POSITION |
| **18** | POSITION | STEADY |
| **19** | WING/TAIL | BRT eller briefat |
| **20** | FUSELAGE | BRT eller briefat |
| **21** | CANOPY | CLOSED AND GUARDED |
| **22** | RWR POWER | ON |
| **23** | RWR SEARCH | ON |
| **24** | CMDS RWR | ON |
| **25** | CMDS JMR | ON |
| **26** | CMDS CH (CHAFF) | ON |
| **27** | CMDS FL (FLARES) | ON |
| **28** | CMDS PRGM | Enligt önskemål |
| **29** | CMDS MODE | SEMI eller enligt önskemål |
| **30** | STORES CONFIG | CAT I/CAT III beroende på last |
| **31** | HUD SYM | Enligt önskemål |
| **32** | ALTIMETER | ELEC (Håll tills gula PNEU-flaggan försvinner) |
| **33** | SAI | UNCAGE och justera |
| **34** | XMT | TNDL |
| **35** | INS | NAV (När 'RDY' på DED) |
| **36** | MIDS LVT | ON när GPS-signal finns (Tryck på TIME på ICP och titta efter 'GPS SYSTEM', står det bara 'SYSTEM' har du inte GPS-signal. Om du är parkerad i en hangar, rulla ut för att få GPS-signal) |
| **37** | SEAT | ARMED |
| **38** | BULLSEYE | SET BULL DED Page |
| **39** | JHMCS | ALIGN HMCS DED Page |

### Detaljer kring yttre belysning

![F-16 Extern belysning](bilder/sop-f-16-extern-belysning.jpg)

**ANTI-COLL - Lägen: OFF/1/2/3/4/A/B/C**

Styr hur många gånger den vita antikollisionslampan på toppen av fenan blinkar varje cykel, vilket gör det lätt att identifiera flygplansindivider när det är mörkt. Ställ in till din position i flighten.

T.ex. är du Venom 3-2 så har du position 2 i flight Venom 3, du vrider då reglaget till 2. A, B och C brukar vi normalt sett inte använda.

**POSITION FLASH/STEADY - Lägen: FLASH/STEADY**

Styr om positionsljusen ska blinka eller lysa fast. I 42d använder vi fast ljus (STEADY), även vid taxi.

**POSITION WING/TAIL - Lägen: BRT/OFF/DIM**

Styr vitt positionsljus bak, samt positionsljus fram vid luftintaget. Om denna är i läge OFF styrs ljusstyrkan på positionsljusen på vingarna av ratten *FORM*. I 42d använder vi normalt sett läge BRT.

**FUSELAGE - Lägen: BRT/OFF/DIM**

Lyser upp fenan på flygplanet. I 42d använder vi normalt sett läge BRT.

**FORM - Lägen: 0-100 BRT**

Styr ljusstyrkan på de vita formationsljusen på över- och undersidan av flygkroppen, se även WING/TAIL. Vi har vi denna inställd på max.

**AERIAL REFUELING - Lägen: 0-100 BRT**

Styr hur stark belysningen mot lufttankningsluckan ska vara. Tänds och släcks när luckan öppnas/stängs. I 42d har vi denna på max.

**MASTER - Lägen: OFF/COVERT ALL/ COVERT A-C/COVERT FORM/NORM**

Master mode för extern belysning. Normalt sett har vi denna i läge NORM. Tabellen nedan visar hur olika lägen påverkar belysningen.

|  | OFF | COVERT ALL | COVERT A-C | COVERT FORM | ALL |
| --- | --- | --- | --- | --- | --- |
| ANTI-COLL | Av | Av | Av | Switch | Switch |
| WING/TAIL | Av | Av | Switch | Av | Switch |
| FUSELAGE | Av | Av | Switch | Av | Switch |
| FORM | Av | Av | Ratt\* | Av | Ratt\* |
| AERIAL REFUELING | Av | Ratt\*\* | Ratt\*\* | Ratt\*\* | Ratt\*\* |

\*Kräver att WING/TAIL är i läge OFF för att kunna justera ljusstyrkan på positionsljusen på vingarna

\*\*Kräver att AR REFUEL switch är i läge OPEN

## Transponder

I DCS är Mode 4 IFF det som används och normalt sett ingenting vi behöver justera. Det finns dock en panel för att ändra Mode 1 och Mode 3, vilket är en transponderkod som även kan läsas av [LotAtc](https://www.lotatc.com/) som ofta används när vi har flygledning. Detta innebär att man också kan använda [riktiga transponderkoder](https://en.wikipedia.org/wiki/List_of_transponder_codes) för t.ex. radiobortfall (7600) och nödläge (7700) vilket i LotAtc då kommer att markeras med blinkande rött på det flygplan som har knappat in detta.

![IFF-panelen med reglaget för Mode 1 och 3 inringat](bilder/sop-iff-panelen-med-reglaget-for-mode-1-och-3-inringat.jpg)

*IFF-panelen med reglaget för Mode 1 och 3 inringat*

Scenarion för 7600 skulle t.ex. kunna vara strul med SRS (OBS! SRS används för transpondern till LotAtc, så om SRS inte alls fungerar kommer inte detta heller att synas i LotAtc) eller att flygplanet har blivit skadat så radion har slutat fungera. Flygledaren kan då se att det flygplanet har problem med sin radio och agera utifrån det.

7700 kan man t.ex. använda om man har ännu större problem och har svårt att kontrollera flygplanet eller att bränslet läcker ut eller liknande. Detta gör då att flygledaren enklare kan prioritera det flygplanet. Man kan också vrida MASTER-reglaget till EMER istället för att knappa in 7700.

Om vi inte har någon flygledning som tilldelar en transponderkod ställer vi in 42+sista siffrorna i fennumret som standard. För Venom 1-1 med fennummer 611 blir det alltså 4211.

Har vi flygledning kan man i kontakten med denne få en squawk code, vilket är den transponderkoden du istället ska mata in.

*Ex.*

**ATC:** Venom 1-1, ATC, squawk 1234

**Venom 1-1:** ATC, squawk 1234, Venom 1-1

## Radio

F-16 har två radioapparater, **COM1** (UHF 225.000 - 399.975 MHz) och **COM2** (VHF 108.000 - 151.975 MHz).

I 42d använder vi COM1 till kommunikation med omvärlden och COM2 för intern kommunikation inom flighten.

COM1 ska också alltid ha [guard](https://en.wikipedia.org/wiki/Aircraft_emergency_frequency) (243 MHz) aktiverad. Läget ändras mellan MAIN och BOTH genom att trycka Dobber right (SEQ) där BOTH lyssnar både på vald frekvens samt guard och MAIN endast på vald frekvens.

![F-16 UHF Guard](bilder/sop-f-16-uhf-guard.jpg)

I 42d pratar vi oftast engelska över radion men det är inget krav. Prata svenska om du är obekväm med engelskan.

Flightlead bestämmer vilken kanal/frekvens som flighten ska vara på och endast i undantagsfall ska flighten vara på olika frekvenser vid samma skede av flygningen. Det är också flightlead som sköter den mesta kommunikationen med omvärlden. Om någon t.ex. avfyrar ett vapen ska dock den piloten själv meddela detta över radio, t.ex. *"Rattler 3-2, Fox three, Fishbed, bullseye 310 for 18, 20 000 feet".*

Ett kanalbyte från en flygplatsfrekvens (kanal 3 - 261.00 MHz) till gemensam frekvens (kanal 1 - 251.00 MHz) för en fyrgrupp kan gå till enligt följande i okontrollerad luft och utan mänsklig AWACS/GCI:

**Viper 2-1 på kanal 3:** *"Viper 2-1, flight of four F-16s at Landego West leaving the frequency for channel 1. Viper 2 - channel 1 push"*

(Alla byter till kanal 1 - 251.00 MHz och flight lead väntar några sekunder)

**Viper 2-1 på kanal 1:** *"Viper 2 - check in"*

**Viper 2-2 på kanal 1:** *"Two"*

**Viper 2-3 på kanal 1:** *"Three"*

**Viper 2-4 på kanal 1:** *"Four"*

**Viper 2-1 på kanal 1:** *"Viper 2-1, flight of four F-16s east of Landego West, angels two, checking in for strike mission in sector X"*

## Taxi

Begär tillstånd att taxa om vi har bemannat torn, annars ska du ändå annonsera över radio att du börjar taxa. Berätta vem du är, vart du är och vart du ska via vilka taxivägar.

Taxiljus ska vara på när flygplanet förflyttas på marken. Vid längre stopp ska taxiljuset släckas.

När du ingår i en grupp i 42d ska du inte taxa med noshjulet på linjen, utan ha huvudställets ena hjul på linjen istället där höger/vänster hjul alterneras i flighten och ettan börjar normalt sett till höger (tänk högertrafik för att komma ihåg detta). Detta möjliggör högre taxihastighet och bättre koll framåt när sväng påbörjas eller hastighet förändras. Det tar en stund att få stopp på F-16 så om du leder en flight, kom ihåg att i god tid annonsera att du avser att bromsa.

![42dtaxi](bilder/sop-42dtaxi.jpg)

Hur vet man då om man har huvudstället på linjen? Om du placerar femman i HUD på linjen så kommer huvudstället på samma sida att vara på rätt plats.

![42dtaxihud](bilder/sop-42dtaxihud.jpg)

## Start

När du står i position på rullbanan växlar du från taxiljus till landningsljus.

FL eller rotechef bestämmer hur starten ska gå till.

Exempel vid fyrgruppstart med kommunikation på COM2:

FL: "Report ready for departure"

2: "Two"

3: "Three"

4: "Four"

FL: "On brakes, spool up" (alla håller full hjulbroms och varvar upp motorn till 90% RPM)

FL: "Burner and release brakes in three, two, one" (första roten - full EBK och släpp på hjulbromsarna vid "one". Står du i andra ledet väntar du tills du ser EBK tändas på flygplanet framför)

Justera hastigheten så du inte kör in i någon. Rotera vid rätt hastighet och håll din position, ta upp ställ ASAP vid positive rate.

FL: "Burner off" (FL släcker EBK och justerar hastigheten t.ex. till att hålla under 300kts inom kontrollzonen, eller exempelvis till strax under mil-power. Som FL är det bra att aldrig ligga på full mil-power eller full idle, detta för att övriga ska kunna justera sin hastighet utan att behöva använda EBK eller luftbroms. Var uppmärksam på FL:s kommandon för att hålla din position.)

## Landning

Huvudregeln är att vi i 42d alltid utför overhead break när vi landar om inga begränsningar råder. Detta gäller både på övningsonsdagar och på uppdrag.

### Overhead break

Syftet med overhead break är följande:

- **Separera trafik -** Utför man manövern på rätt sätt får man en bra separation och även bra koll på vad som eventuellt sker på marken.
- **Spara tid -** Det är möjligt att landa flera flygplan på ett säkert sätt inom en liten tidsram.
- **Konfigurering -** Att flyga ett varv gör att man kan konfigurera sitt flygplan på ett kontrollerat, effektivt och säkert sätt. Två svängar genomförs där man effektivt kan få ner hastigheten och konfigurera för landning.

#### Begränsningar

Vi utför **inte** overhead break om något av följande råder:

- Nödsituation för eget- eller annat flygplan på väg in för landning
- IFR-förhållanden
- Annat flygplan är på väg in för att göra en instrumentlandning
- Terrängen inte tillåter overhead break på ett säkert sätt
- Flygledning har gett annan klarering

![Procedur för hur overhead break går till i 42d Fighter Squadron](bilder/sop-procedur-for-hur-overhead-break-gar-till-i-42d-fighter.jpg)

*Procedur för hur overhead break går till i 42d Fighter Squadron*

![Procedur för hur overhead break går till i F-16](bilder/sop-procedur-for-hur-overhead-break-gar-till-i-f-16.jpg)

*Procedur för hur overhead break går till i F-16*

![AoA-indikatorer i F-16](bilder/sop-aoa-indikatorer-i-f-16.jpg)

*AoA-indikatorer i F-16*

## FENCE

En fence check är en standardiserad procedur som vi genomför när vi går in i eller ut ur ett hotområde. Begreppen Fence In och Fence Out är de som används.

Det finns ingen officiell, universellt accepterad förkortning för FENCE men en vanlig tolkning är att kontrollera följade:

- **F** – *Fuel* (Bränsle – Kontrollera nivåer och förbrukning)
- **E** – *Emitters* (Sändare – Se över radar, IFF, datalänk och störsändare)
- **N** – *Navigation* (Navigationssystem – Kontrollera steerpoints, INS, kartor etc.)
- **C** – *Countermeasures* (Motmedel – Se till att chaff/flares är programmerade och redo)
- **E** – *Electronics* (Elektronik – Se till att alla system är aktiverade, t.ex. targeting pod, belysning, vapen etc.)

### Genomförande

Flight lead är den som initierar en fence check genom att sända på COM2 och säga t.ex. "Venom 1 - Fence In".

Nu ska alla i flighten i turordning utifrån sin position på samma kanal **efter** att gjort sin fence check svara t.ex.:

"2 - Fenced In, fuel 8.8 (om man har 8800 lbs bränsle kvar)",

"3 - Fenced In, fuel 9.0".

"4 - Fenced In, fuel 8.6".

"1 - Fenced In, fuel 9.1". (Flight lead avslutar)

**Det vi i 42d som minimum gör vid en Fence In är att kontrollera/ställa in följande:**

- **Master Arm – ON**
- **Master mode – SET** (A/A eller A/G beroende på uppgift)
- **Countermeasures – SET** (Kontrollera att motmedel är inställda enligt plan)
- **Radar – OPERATIONAL** (Säkerställ att radar och andra sensorer, t.ex. HTS/TGP är aktiva)
- **IFF – SET** (Kontrollera att IFF är i läge NORM)
- **Lights – SET** (Ställ in yttre belysning enligt order från flight lead - i verkligheten släcker man oftast belysningen för att minska synligheten, men i DCS när man spelar PvE kan det finnas fördelar att ha belysningen tänd för att lättare se varandra)
- **Fuel – CHECK AND REPORT**

*Vid Fence Out gäller det omvända och även då rapporterar vi bränslestatus.*
