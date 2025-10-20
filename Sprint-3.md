Sprint 3 PLANNING:

DEELTAAK:
Je hebt een Lighthouse Accessibility test gedaan op een bestaande website en de test is gedocumenteerd in de Wiki
Je hebt een keyboard navigatie test gedaan op een bestaande website en gedocumenteerd in de Wiki
Je hebt een screen reader test gedaan op een bestaande website en gedocumenteerd in de Wiki + README MAKEN !!!
Je hebt een interactive elements test gedaan op een bestaande website en gedocumenteerd in de Wiki
Je hebt een headings and landmarks test gedaan op een bestaande website en gedocumenteerd in de Wiki

LEERTAAK:
Je hebt de feedback van de opdrachtgever tijdens de Sprint Review van Sprint 2 verwerkt
Je hebt een WCAG audit gedaan op de opdracht van de opdrachtgever, de gevonden problemen gedocumenteerd en verholpen
Je hebt een color contrast test gedaan en de testresultaten gedocumenteerd in issues
Je hebt feedback gekregen van de opdrachtgever tijdens de Sprint Review en de feedback gedocumenteerd in een issue

OVERIG:
Feedback punten verwerken opdrachtgever
Nieuw hifi ontwerp maken
Project board + issues gestruktureerd leren werken
nette :root variabelen maken
UX i love web opdracht
code/design review 2 geven 2 ontvangen van mentor
issue transfer opnieuw in dlo portflow

FUN:
Hamburger menu zonder css
Krijn polypane uitproberen
Overstappen op figma


MA-
sprint planning + lighthouse accessibility test
marthias martin css elke dag nieuwe
css day
viewtransitions on scroll transitions
NIUEUWWWWEEE OPPPDDRAAACCCHHTTT !!!!

DI-
WO-

Veranderingen in de opdracht

Taal - De website wordt volledig in het Nederlands opgeleverd. Alleen de titel blijft in het Engels.
Websitecontext - De site wordt onderdeel van Human Values for Smarter Cities. Het design moet volledig aansluiten bij deze website qua kleuren, lettertypes en vormgeving. Eventueel mogen kleuren van Civic Interaction Design worden gebruikt als extra aanvulling.
Media & content - De afbeeldingen voor de website zijn inmiddels beschikbaar. Over drie weken worden de eerste twee à drie uitgewerkte methodes verwacht.

Feedback Roxy: 
Stijl - het huidige ontwerp oogt te academisch; het mag visueel aantrekkelijker worden voor ontwerpers.
Huisstijl & logo - het nieuw gemaakte logo hoort niet meer bij de opdracht; alles moet aansluiten bij de bestaande huisstijl van Human Values for Smarter Cities.
Kleur - er mag meer kleur worden toegevoegd aan het ontwerp.
Navigatie - het hamburger-menu moet worden verwijderd, omdat dit niet voorkomt op de huidige website.

DO-




# WCAG-audit:

Je leert hoe je een toegankelijkheidstest kan uitvoeren en je presenteert je bevindingen.

    Lighthouse Accessibility test
    Handmatige tests
    Readme aanpassen

ContrastContrast

Links rely on color to be distinguishable. -> Low-contrast text is difficult or impossible for many users to read. Link text that is discernible improves the experience for users with low vision. Learn how to make links distinguishable. FAIL
Names and labels

Links do not have a discernible name -> Link text (and alternate text for images, when used as links) that is discernible, unique, and focusable improves the navigation experience for screen reader users. Learn how to make links accessible. FAIL
image
Interactive controls are keyboard focusable

PASS --> tabben volgt de DOM en alle clickable items zijn keyboard focusable
Interactive elements indicate their purpose and state

PASS --> linkjes zijn blauw PASS --> als je over de link hovert word de muis anders
The page has a logical tab order

PASS --> als je tab gebruikt dan volgt hij de logische leesvolgorde van de tekst

Visual order on the page follows DOM order PASS --> de DOM loopt in de volgorde hoe je de elementen ziet
User focus is not accidentally trapped in a region

PASS --> je kan overall doorheen tabben heen en weer zonder vast te komen zitten
The user's focus is directed to new content added to the page

PASS -->
HTML5 landmark elements are used to improve navigation

FAIL --> voor een aside element word gewoon een div gebruikt er is bijvoorbeeld ook geen main
Offscreen content is hidden from assistive technology
Custom controls have associated labels

PASS --> alles is tab focusable
Custom controls have ARIA roles
-geen elementen hebben een aria role nodig




keyboard navigatie

    Als je door de website heen tabbed dan worden op de juiste volgorde alle interactieve elemente gehighlight
    Als je het scherm kleiner maakt werkt het nog steeds en ga je niet per ongeluk naar een andere off screen dingen


screen reader

    alt texten niet top bij daily pictures krijg je gewoon random picture te hoen
    recent games section is niet duidelijk als hij achter elkaar door blijft lezen wel bij hover
    geen popup om te testen of focus automatisch daar naar toe gaat
    in web elemnts nvda + f7 logische volgorde behalve recent games bijna geen landmarks









VRY-