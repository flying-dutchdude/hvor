# OR Enquête – demo

Demo-webapp voor anonieme enquêtes van de OR (NL/EN), in OR-huisstijl.

Open `index.html` in een browser (of via GitHub Pages). Geen build-stap, geen afhankelijkheden behalve Google Fonts.

## Functies
- Meerdere enquêtes met overzicht van open, concept en gesloten; kopiëren en verwijderen
- Per enquête anoniem of niet-anoniem (vast zodra er reacties zijn), plus doelgroep per afdeling
- Deelnemers importeren uit CSV (naam, e-mail, afdeling; `,` `;` of tab)
- Enquête opstellen: één/meerdere antwoorden, schaal 1–5, open vraag; verplicht, sluitingsdatum, status
- Uitnodiging en herinnering in OR-huisstijl (NL, EN of tweetalig), herinneringen alleen naar niet-respondenten
- Invullen via eenmalige persoonlijke link; bij niet-anoniem staan antwoorden op naam en ziet de deelnemer dat vooraf
- Rapport met uitsplitsing (groepen < 5 verborgen), kopiëren als samenvatting of CSV

## Wat is gesimuleerd
- Er worden geen e-mails verstuurd.
- Alle data staat in `localStorage` van de browser; er is geen server.
- Alle namen en adressen zijn fictief (`@demo.example`).

## Anonimiteit in de demo
Deelnameregister (wie heeft gereageerd) en antwoorden worden apart bewaard, zonder koppelsleutel. Antwoorden krijgen alleen een datum en worden in willekeurige volgorde opgeslagen.

## Niet productierijp
Voor echt gebruik zijn minimaal nodig: backend en opslag in de EU, SSO met MFA voor beheerders, technisch gescheiden opslag van deelname en antwoorden, een mailservice met SPF/DKIM/DMARC op een OR-domein, een DPIA en afspraken met de FG/IT, en vast beheer. Voor officiële raadplegingen en OR-verkiezingen is het advies een bestaande tool (LimeSurvey, OnlineORverkiezingen.nl).
