# Mailteksten (Mail1, Mail2, Mail3)

> LET OP: dit bestand is een ONTWERP. De teksten die echt uitgaan staan in het mailscript (Apps Script gekoppeld aan de Sheet): functies body1, body2, body3 en CFG.SIGNATURE / CFG.OPTOUT. Daar is Mail 2 een demo-aanbod ('demo van minder dan 40 seconden') zonder korting, en staat onder elke mail sinds 2 dec 2026 de privacyverwijzing. Pas het script aan, niet alleen dit bestand.


Variabelen: `{Voornaam}` (leeg wordt "Hallo"), `{Kantoor}`, `{Opening}` (één persoonlijke zin over het kantoor, door Haiku geschreven in het Apps Script), `{LINK}` = `https://calendar.app.google/8F4dwmAKWa1SkGgB6` (Google Agenda afspraakschema, 30 minuten met Google Meet).

Planning in het Apps Script: Mail1 op dag 1, Mail2 op dag 4, Mail3 op dag 9. Werkdagen 08:30 tot 11:00 NL-tijd.
Afzender: Leroy, leroy@legalautopilot.nl. Platte tekst, geen bijlage, geen afbeeldingen, één link, afmeldregel (opt-out alleen naar rechtspersonen, een jurist controleert dit nog).
Verstuur pas als DKIM actief is. Tot dan krijgen Geschikte leads de status `Wacht`.

Niet gebruiken, ook niet in latere versies: de zin "Een advocaat keurt altijd goed voor er iets naar een cliënt gaat". Geen beloftes over EU-hosting, training op data of goedkeuringsstappen zolang die in het aanbod-doc niet op Klaar staan.

---

## Mail1 (dag 1)

**Onderwerp:** Aanvragen buiten kantooruren

{Hallo {Voornaam}},

{Opening}

Ik bouw een assistent die aanvragen per mail direct beantwoordt, de juiste vragen stelt en een kennismaking in jullie agenda zet. Zo blijft er geen aanvraag liggen en houden jullie meer uren over voor werk dat je wel kunt factureren.

Gebruik deze link om een tijd in te plannen: {LINK}

Groet,
Leroy
Legal Autopilot
leroy@legalautopilot.nl

Liever geen mail meer? Antwoord met "stop". Uw zakelijke gegevens komen van de website van uw kantoor. Privacyverklaring: https://legalautopilot.nl/privacy.html

---

## Mail2 (dag 4)

**Onderwerp:** Re: Aanvragen buiten kantooruren

{Hallo {Voornaam}},

Even terug op mijn vorige mail. Een aanvraag die 's avonds binnenkomt, krijgt nu pas de volgende dag antwoord. In 30 minuten laat ik zien hoe dat bij uw kantoor anders kan.

Gebruik deze link om een tijd in te plannen: {LINK}

Groet,
Leroy

Liever geen mail meer? Antwoord met "stop". Uw zakelijke gegevens komen van de website van uw kantoor. Privacyverklaring: https://legalautopilot.nl/privacy.html

---

## Mail3 (dag 9)

**Onderwerp:** Laatste bericht over {Kantoor}

{Hallo {Voornaam}},

Ik hoor niets, dus ik ga ervan uit dat dit nu geen prioriteit is. Geen probleem. De afspraaklink blijft werken als het later wel interessant wordt:

{LINK}

Succes met de zaken.

Groet,
Leroy

Liever geen mail meer? Antwoord met "stop". Uw zakelijke gegevens komen van de website van uw kantoor. Privacyverklaring: https://legalautopilot.nl/privacy.html
