---
titel: "Kommunikation, steg 1"
ordning: 3
---

Nedan kapitel beskriver en mängd radiomeddelanden, vad de används till, och hur de bör vara uppbyggda. Vårt mål är att detta ska efterlevas så långt det går, men vet också att just radiokommunikation kan vara ett stort steg att bli bekväm med och det är mycket att hålla reda på. Det viktigaste är att göra sig förstådd, och inte på vilket sätt det görs. Under flygning inom NOSIG använder vi oss av [SRS](../program/srs.md) som kommunikationsmedel.

## Standardkanaler och frekvenser

Det mönster för frekvenser som används på de flesta uppdrag ser ut som följer.

Sambandskanal: 251.00 AM

AWACS/GCI/DIVERSE: 252.00-259.00 AM

ATC: 261.00-265.00 AM

Carriers: 266.00-269.00 AM

ATIS: .50 över motsvarande ATC

Diverse: 271.00-279.00 AM

Tankers: 281.00-289.00 AM (Arco= Boom, Shell= Basket, Texaco= Recovery tanker)

### Förinställda kanaler

På de flesta uppdrag på NOSIGs server, är kanalerna i alla moduler (det är möjligt på) inställda efter kanallistan.

#### UHF Radio 1

| Kanal | Benämning | Frekvens |
| --- | --- | --- |
| Channel 1 | Samband | 251.00 |
| Channel 2 | AWACS Focus-2 | 252.00 |
| Channel 3 | ATC Main | 261.00 |
| Channel 4 | CVN-72 Union | 266.00 |
| Channel 5 | LHA-1 Proud Eagle | 267.00 |
| Channel 6 | Arco-1(Boom) | 281.00 |
| Channel 7 | Shell-2 (Basket) | 282.00 |
| Channel 8 | Texaco-3 (Basket) | 283.00 |
| Channel 9 | ATC 2 | 262.00 |
| Channel 10 | CVN-74 Courage | 268.00 |
| Channel 11 | AWACS Wizard-3 | 253.00 |
| Channel 12 | Arco-4 (Boom) | 284.00 |
| Channel 13 | Shell-5 (Basket) | 285.00 |
| Channel 14 | HMS Invincible | 269.00 |
| Channel 15 | Carrier Tower | 266.20 |

*Standardlista över UHF-kanaler. För AJS37 används grupp 101 som kanal 1, osv.*

## Generella kommunikationsrutiner

Huvuddelen av vår radiokommunikation görs på vår sambandskanal (normalt 251.00 AM), där meddelas det mesta som sker under ett flygpass, men även statusuppdateringar och frågor mellan flighter görs där vilket gör det en väldigt viktig kanal att lyssna på medan man flyger även om man inte själv kommunicerar där aktivt.

Kommunikation sköts generellt av Flightlead. Undantagen är listan medan, vilket meddelas av samtliga flygare.

- Avfyrat vapen
- Man blir beskjuten
- Ser någon skjuta ut sig/skjuter ut sig själv
- Blir låst av eget/fientligt/okänt flyg
- Bekräfta kanalbyten
- Radiomeddelanden är uppbyggda i en viss ordning, för att göra dem tydliga och lätta att höra.

De byggs upp enligt:

1. Vem du vill prata med
2. Vem du är
3. Var du är
4. Det du vill meddela

Exempel: Anapa Tornet, Colt 1-4, Östra plattan, Taxar till hållpunkt bana 04.

### Anmälan på ny kanal

En anmälan på en radiokanal görs för att meddela övriga på den kanalen att flighten anslutit. För att göra detta meddelas exempelvis:

```
Lead: [vad man checkar in till], [CALLSIGN]
```

### Kommunikation vid okontrollerad flygplats

Normalt sett har vi okontrollerade flygplatser, så vi behöver meddela övriga som finns på samma radiokanal vilka rörelser vi gör, och vad vi tänker göra. Denna kommunikation sker på någon av våra ATC-kanaler, där kanal 3, 261.00 AM används primärt. Nedan följer exempel på en rad sändningar som görs runt en okontrollerad flygplats.

#### Taxi

```
[Flygbas], [CALLSIGN], Taxar till väntplats [aktiv bana].
```

#### Start

```
[Flygbas], [CALLSIGN], Ställer upp [aktiv bana].
[Flygbas], [CALLSIGN], Startar [aktiv bana].
[Flygbas], [CALLSIGN], [aktiv bana] fri.
```

[Video: Videoexempel Taxi + Start](https://www.youtube.com/watch?v=MlA-94Ff7H4)

#### Landning

```
[Flygbas], [CALLSIGN], anmäler sig för landningsvarv.
[Flygbas], [CALLSIGN], Ansluter på motvind, (1600 fot/ 500 meter)
[Flygbas], [CALLSIGN], Svänger bas/final [aktiv bana]
[Flygbas], [CALLSIGN], Lämnar [aktiv bana]
```

[Video: Videoexempel Landning](https://www.youtube.com/watch?v=4v1ObHCvUvI)

## Bokstaveringsalfabet

### Bokstäver

| Bokstav | Svenska | Engelska |
| --- | --- | --- |
| A | Adam | Alpha |
| B | Bertil | Bravo |
| C | Cesar | Charlie |
| D | David | Delta |
| E | Erik | Echo |
| F | Filip | Foxtrot |
| G | Gustav | Golf |
| H | Helge | Hotel |
| I | Ivar | India |
| J | Johan | Juliett |
| K | Kalle | Kilo |
| L | Ludvig | Lima |
| M | Martin | Mike |
| N | Niklas | November |
| O | Olle/Olof | Oscar |
| P | Petter | Papa |
| Q | Qvintus | Quebec |
| R | Rudolf | Romeo |
| S | Sigurd | Sierra |
| T | Tore | Tango |
| U | Urban | Uniform |
| V | Viktor | Victor |
| W | Wilhelm | Whiskey |
| X | Xerxes | X-ray |
| Y | Yngve | Yankee |
| Z | Zäta | Zulu |
| Å | Åke | Alpha Alpha |
| Ä | Ärlig | Alpha Echo |
| Ö | Östen | Oscar Echo |

### Siffror

| № | Svenska | NATO |
| --- | --- | --- |
| 0 | Nolla | Zero |
| 1 | Ett | One |
| 2 | Tvåa | Two |
| 3 | Trea | Three |
| 4 | Fyra | Four |
| 5 | Femma | Five |
| 6 | Sexa | Six |
| 7 | Sju | Seven |
| 8 | Åtta | Eight |
| 9 | Nia | Niner |
