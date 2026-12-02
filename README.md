[Nederlands](README.md)

![Version](https://img.shields.io/badge/Version-1.0.0-red)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2026%2B-blue.svg)](https://www.home-assistant.io/)
[![Automation](https://img.shields.io/badge/Home%20Assistant-Automation-success.svg)](Automations.yaml)
![Script](https://img.shields.io/badge/Home%20Assistant-Script-success.svg)
[![Dashboard](https://img.shields.io/badge/Home%20Assistant-Dashboard-success.svg)](Dashboard.yaml)

# Slimme Handdoekenwarmer

<p align="center">
  <img src="Afbeelding1.png" width="500">
</p>

<p align="center">
  <img src="Afbeelding2.png" width="500">
</p>

## Inleiding

Met dit Home Assistant-project kun je een elektrische handdoekenwarmer automatisch laten werken op twee vaste momenten per dag.
In plaats van de handdoekenwarmer gedurende de volledige ochtend- of avondperiode continu ingeschakeld te laten, maakt dit project gebruik van een herhalende verwarmingscyclus.

Deze cyclus bestaat uit twee fasen:

- **Verwarmen:** de handdoekenwarmer wordt gedurende een ingestelde tijd ingeschakeld.
- **Pauzeren:** de handdoekenwarmer wordt gedurende een ingestelde tijd uitgeschakeld.

Na iedere pauze begint de verwarmingscyclus opnieuw, zolang de ingestelde verwarmingsperiode actief is.
Het systeem werkt met vier instelbare tijdstippen en twee instelbare tijdsduurwaarden. Daarnaast is er een afzonderlijke hoofdschakelaar waarmee je de automatische werking kunt in- en uitschakelen.
Alle instellingen zijn via het Home Assistant-dashboard aan te passen. Hiervoor hoef je de YAML-configuratie niet te wijzigen.
Het project is modulair opgebouwd en kan daardoor eenvoudig worden aangepast aan persoonlijke wensen.

## Hoe werkt het systeem?

De handdoekenwarmer heeft twee dagelijkse verwarmingsperioden.<br>
(na wens instelbaar)

| Periode | Starttijd | Eindtijd |
|---|---|---|
| Ochtend | 06:00 | 09:00 |
| Avond | 19:00 | 23:00 |

Binnen deze perioden voert Home Assistant automatisch de verwarmingscyclus uit.

### Verwarmingscyclus

De standaardinstellingen zijn:

| Fase | Duur | Schakelstatus |
|---|---:|---|
| Verwarmen | 15 minuten | AAN |
| Pauzeren | 10 minuten | UIT |

De cyclus verloopt als volgt:

1. Home Assistant schakelt de handdoekenwarmer in.
2. Na 15 minuten wordt de handdoekenwarmer uitgeschakeld.
3. Vervolgens wacht Home Assistant 10 minuten.
4. Daarna begint de cyclus opnieuw.
5. Dit blijft doorgaan totdat de ingestelde eindtijd wordt bereikt.

Zodra de verwarmingsperiode eindigt, wordt de handdoekenwarmer uitgeschakeld.

## Wat heb je nodig?

Voor dit project heb je het volgende nodig:

- Een elektrische handdoekenwarmer.
- Een geschikte slimme stekker of schakelaar die de elektrische belasting van de handdoekenwarmer veilig aankan.

Controleer altijd het maximale schakelvermogen en de geschiktheid van de slimme stekker voor het aangesloten verwarmingsapparaat. Houd ook rekening met de door de fabrikant toegestane schakelfrequentie.

## Benodigde helpers

De werking van het systeem wordt geregeld met zeven helpers.
Vier helpers bepalen wanneer de handdoekenwarmer mag werken. Twee helpers bepalen hoelang de verwarmings- en pauzefase duren. De laatste helper schakelt het automatische programma in of uit.

### Tijdhelpers

| Entity ID | Functie | Beginwaarde |
|---|---|---|
| `input_datetime.handdoeken_ochtend_start` | Start ochtendperiode | 06:00 |
| `input_datetime.handdoeken_ochtend_einde` | Einde ochtendperiode | 09:00 |
| `input_datetime.handdoeken_avond_start` | Start avondperiode | 19:00 |
| `input_datetime.handdoeken_avond_einde` | Einde avondperiode | 23:00 |

Maak deze helpers aan als datum- en tijdhelpers waarbij uitsluitend de tijd wordt gebruikt.

### Numerieke helpers

| Entity ID | Minimum | Maximum | Beginwaarde | Eenheid |
|---|---:|---:|---:|---|
| `input_number.handdoeken_verwarmingsduur` | 1 | 60 | 15 | min |
| `input_number.handdoeken_pauzeduur` | 1 | 60 | 10 | min |

Gebruik bij beide helpers een stapgrootte van 1 en kies als weergave een invoerveld (`mode: box`).

**Beginwaarden instellen**

Voor de numerieke helpers worden de beginwaarden niet via de helperinstellingen ingesteld. Hiervoor gebruiken we een afzonderlijke Home Assistant-automatisering.
Deze automatisering heeft als doel om bij het starten van Home Assistant de standaardwaarden opnieuw in te stellen.
De automatisering luistert naar het Home Assistant-startgebeurtenis en gebruikt vervolgens de actie `input_number.set_value` om beide waarden in te stellen.
Bij iedere herstart van Home Assistant worden de waarden opnieuw ingesteld op 15 en 10 minuten. Eventuele afwijkende waarden die je via het dashboard hebt ingesteld, worden dan vervangen door deze standaardwaarden.

### Hoofdschakelaar

| Instelling | Waarde |
|---|---|
| Naam | Handdoekenwarmer automatisch |
| Entity ID | `input_boolean.handdoeken_automatisch` |

Met deze helper bepaal je of het automatische programma actief mag zijn.

- AAN: Home Assistant mag de verwarmingscyclus uitvoeren tijdens de ingestelde perioden.
- UIT: de verwarmingscyclus wordt gestopt en de handdoekenwarmer wordt uitgeschakeld.

## Het script

Het script `script.handdoeken_verwarmingscyclus` vormt het hart van de verwarmingsregeling.
Het script is verantwoordelijk voor de herhalende verwarmings- en pauzecyclus.

De belangrijkste taken zijn:

1. De handdoekenwarmer inschakelen.
2. De ingestelde verwarmingsduur afwachten.
3. De handdoekenwarmer uitschakelen.
4. De ingestelde pauzeduur afwachten.
5. Controleren of de automatische werking nog toegestaan is.
6. De cyclus herhalen zolang de verwarmingsperiode actief is.

De tijdcontrole houdt rekening met de avondperiode die over middernacht loopt. Hierdoor kan de avondperiode correct eindigen om 00:00 uur.

### Beginwaarden instellen

De automatisering `automation.handdoekenwarmer_beginwaarden` wordt uitgevoerd zodra Home Assistant start.

Deze automatisering stelt alvast de standaardwaarden in:

- Starttijd ochtendperiode
- Eindtijd ochtendperiode
- Starttijd avondperiode
- Eindtijd avondperiode
- Verwarmingsduur: 15 minuten.
- Pauzeduur: 10 minuten.

Hiervoor wordt de actie `input_number.set_value` gebruikt.
Door deze initialisatieautomatisering hoeven de beginwaarden niet handmatig te worden ingesteld.

### Start van een verwarmingsperiode

Wanneer de ochtend- of avondperiode begint, controleert Home Assistant of de automatische hoofdschakelaar is ingeschakeld.
Als dit het geval is, wordt het verwarmingsscript gestart.

### Einde van een verwarmingsperiode

Wanneer de ingestelde eindtijd wordt bereikt, stopt Home Assistant het script en schakelt de handdoekenwarmer uit.
Hierdoor hoeft een lopende verwarmingsfase niet eerst volledig te worden afgemaakt.

### Wijzigen van instellingen

Wanneer een tijdstip, verwarmingsduur, pauzeduur of de hoofdschakelaar verandert, wordt de automatisering opnieuw uitgevoerd.
De nieuwe instellingen worden daardoor gecontroleerd en waar nodig toegepast.
Bij een wijziging van de verwarmings- of pauzeduur wordt de lopende cyclus opnieuw gestart.

### Home Assistant opnieuw opstarten

Bij het starten van Home Assistant wordt de handdoekenwarmer uitgeschakeld.
Ook wordt de automatische hoofdschakelaar uitgeschakeld.
Daarnaast worden de beginwaarden van de verwarmingsduur en pauzeduur opnieuw ingesteld.
Dit is een aanvullende veiligheidsmaatregel. Een eventueel actieve verwarmingsperiode wordt na een herstart niet automatisch hervat.

## Het dashboard

Het dashboard vormt het bedieningspaneel van de handdoekenwarmer.
De dashboardkaart is opgebouwd uit vier onderdelen.

### Status en bediening

Hier kun je de actuele status van de handdoekenwarmer bekijken.
Daarnaast kun je het automatische programma inschakelen of uitschakelen.

### Ochtendperiode

Hier kun je de start- en eindtijd van de ochtendperiode aanpassen.

Standaardinstelling:

- Start: 06:00 uur.
- Einde: 09:00 uur.

### Avondperiode

Hier kun je de start- en eindtijd van de avondperiode aanpassen.

Standaardinstelling:

- Start: 19:00 uur.
- Einde: 23:00 uur.

### Verwarmingscyclus

Hier kun je de verwarmingsduur en pauzeduur aanpassen.

Standaardinstelling:

- Verwarmingsduur: 15 minuten.
- Pauzeduur: 10 minuten.

Alle wijzigingen kunnen rechtstreeks via het dashboard worden uitgevoerd.
Je kunt deze waarden aanpassen aan de gewenste werking.

Voorbeeld:
| Situatie | Verwarmen | Pauzeren |
|---|---:|---:|
| Standaard | 15 minuten | 10 minuten |
| Extra verwarmen | 20 minuten | 5 minuten |
| Minder intensief | 10 minuten | 20 minuten |
| Langere pauzes | 10 minuten | 30 minuten |

Houd er rekening mee dat de ingestelde standaardwaarden bij een herstart van Home Assistant opnieuw worden toegepast.

## Belangrijke aandachtspunten

### Handmatige bediening

De automatisering beheert de handdoekenwarmer tijdens de ingestelde perioden.
Wanneer je de fysieke slimme schakelaar handmatig bedient, kan de volgende actie van de automatisering deze instelling weer overschrijven.
De automatische hoofdschakelaar is bedoeld om de automatische werking in of uit te schakelen. Deze is niet hetzelfde als de fysieke schakelaar van de handdoekenwarmer.

### Wijzigen van tijdinstellingen

Wanneer je de start- of eindtijd wijzigt, wordt de nieuwe instelling door de automatisering gecontroleerd.
Het is belangrijk dat de ingestelde tijdvensters elkaar niet ongewenst overlappen.

### Herstart van Home Assistant

Na een herstart wordt de handdoekenwarmer uitgeschakeld en het automatische programma uitgeschakeld.
Ook worden de verwarmingsduur en pauzeduur teruggezet naar hun standaardwaarden van respectievelijk 15 en 10 minuten.
Je moet de automatische hoofdschakelaar daarna opnieuw inschakelen als je het programma wilt gebruiken.

### Veiligheid

Een handdoekenwarmer is een elektrisch verwarmingsapparaat.
Gebruik uitsluitend schakelmateriaal dat geschikt is voor het vermogen en de belasting van het apparaat.
Controleer de specificaties van zowel de handdoekenwarmer als de slimme schakelaar.
Gebruik deze automatisering niet als vervanging voor de ingebouwde temperatuurbeveiliging van het apparaat.

## Entity-ID's aanpassen

De entity-ID's in dit project zijn voorbeelden uit mijn eigen Home Assistant-installatie.
Vervang deze door de overeenkomstige entity-ID's uit jouw eigen installatie.

Controleer daarbij alle YAML-bestanden, waaronder:

- Templates.
- Automatiseringen.
- Helpers.
- Dashboard.
- Notificatieservices.

Meer informatie over het aanpassen van entity-ID's vind je in mijn aparte handleiding:

[Entities – Entity-ID's aanpassen](https://github.com/henkhoekema/Entities).

## Licentie en gebruiksvoorwaarden

Deze automatisering mag vrij worden gebruikt en aangepast voor eigen gebruik.

Bij het publiceren, verspreiden of delen van deze automatisering, of van geheel of gedeeltelijk daarop gebaseerde aangepaste versies, is bronvermelding verplicht. Daarbij moet de oorspronkelijke auteur worden vermeld en moet, waar redelijkerwijs mogelijk, een verwijzing naar de oorspronkelijke repository worden opgenomen.

Het is niet toegestaan deze automatisering of afgeleide versies als volledig eigen oorspronkelijk werk te presenteren zonder de oorspronkelijke auteur te erkennen.

Deze automatisering wordt aangeboden zonder enige garantie. Gebruik en aanpassing geschieden op eigen risico.







