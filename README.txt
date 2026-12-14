GYM BUDDY v1.3

INHOUD
- index.html: de app (schema, trainingsmodus, coach, progressie)
- manifest.webmanifest: installatiegegevens
- sw.js: offline cache (cacheversie: gym-buddy-v1-3)
- icon.svg, icon-192.png, icon-512.png, apple-touch-icon.png: app-icoon

TESTEN OP JE LAPTOP (Windows)
1. Pak de ZIP uit in een map.
2. Dubbelklik op index.html (opent in Edge) en test.
   Offline-werking en installeren als app werken pas als de app via https is gepubliceerd.
3. Je trainingsgegevens staan in de browser. Heb je v1.1 al gebruikt en wil je die gegevens houden?
   Maak dan in v1.1 eerst via Progressie > Export JSON een back-up en importeer die in v1.2.

NIEUW IN v1.3
- Stevigere coachzinnen.
- De coach pept je af en toe op tijdens een set (niet elke set, meestal na 20-30 seconden; uit te zetten op Home).
- Automatische voorkeur voor "Natural"-stemmen (zoals Microsoft Fenna in Edge), daarna Verbeterd/Premium-stemmen.

WAT IS NIEUW IN v1.2
- Sets registreer je nu per set met de knop "Klaar". De coach reageert direct op die set.
- De velden zijn vooringevuld met je vorige training. Je ziet ook bij elke oefening wat je vorige keer deed.
- De coach vergelijkt met vorige keer: meer of minder herhalingen, zwaarder of lichter, persoonlijk record.
  Er zijn per situatie meerdere zinnen, die elkaar niet direct herhalen.
- Een zetje als meerdere sets op rij tegenvallen. Een afsluiting die past bij hoe de training ging.
- Rusttimer start automatisch na een set (uit te zetten), is aan te passen met -15 s / +15 s
  en loopt correct door als het scherm even uit staat.
- Coach kan uitgezet worden (alleen tekst), zonder dat de rest verandert.
- Oefeningen zonder gewicht (bird dog, plank, lunges) kun je zonder kg registreren.
- Gesproken oefeningnamen zonder "(oorspronkelijke naam ...)".
- Beste set per oefening onder Progressie.
- PNG-icoon voor de iPhone.

OPGELOST
- "Stoten" (leg press en incline chest press) werden in de geschiedenis door elkaar gehaald. Nu per dag en oefening gescheiden. Bestaande gegevens worden automatisch goed gezet.
- "Drukken" heet nu Decline bench press (oorspronkelijke naam blijft zichtbaar).
- Opnieuw op opslaan drukken maakt geen dubbele regels meer.
- Bij een nieuwe versie wordt de oude cache opgeruimd.

OP IPHONE INSTALLEREN (zodra gepubliceerd op een https-adres)
1. Open het adres in Safari op de iPhone.
2. Tik op Deel > Zet op beginscherm.
3. Open Gym Buddy vanaf het nieuwe icoon.

LET OP
- Trainingsdata staat lokaal op dit apparaat/browser. Maak regelmatig een JSON-back-up.
- De stemkwaliteit hangt af van de stemmen op je apparaat. Op de iPhone kun je betere Nederlandse stemmen downloaden
  (Instellingen > Toegankelijkheid > Gesproken content > Stemmen).
- Bij elke nieuwe versie: verhoog de cachenaam in sw.js.
- Nog niet aanwezig: alternatieve oefeningen, voorstellen voor een volgende training, echte AI-coach, cloudsync.
