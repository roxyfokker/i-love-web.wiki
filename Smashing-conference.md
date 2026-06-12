# Smashing Conference Amsterdam 2026 — Notities
---
 
## Dag 1
 
### Christine Vallaure — The Invisible Divide: Understanding Layout Between UI Design and Code
 
**Beschrijving:**
Designers en developers benaderen layout vaak met verschillende mentale modellen, vooral als het gaat om grids, spacing en responsiveness. Dat verschil zorgt voor frictie en kapotte verwachtingen. In deze talk wordt layout van beide kanten bekeken: CSS Grid, Flexbox en Container Queries vanuit de code, en Figma en Penpot vanuit het design. Het gaat niet om "perfecte handover", maar om gedeeld begrip en betere samenwerking.
 
**Key takeaways / Notities / Quotes:**
- Christine is zowel engineer als designer en gebruikt een eigen "moonlearning"-model om een ander mentaal model voor layout te schetsen.
- Vergelijking tussen auto layout in Figma en CSS Grid / bento-box-achtige layouts (met verwijzing naar Christoph Niemann als inspiratie voor dit soort layoutdenken).
- Er zit een gat (the invisible divide) in de overdracht tussen designer en developer.
- Advies: designers zouden een beetje moeten leren coderen om de vertaling tussen design en code makkelijker te maken.
- Ze liet veel voorbeelden zien van veelvoorkomende (vaak frustrerende) berichten tussen designers en developers, en hoe de ideale communicatie eruit zou kunnen zien.
- **Wat me het meest bijbleef:** hoe goed haar presentatie liep — met een doorlopende slide, grappig en op gevoel inwerkend. Heel duidelijk waar het probleem zit en hoe ze denkt dat we dit kunnen oplossen. Echt een fantastische presentatiestijl, erg raak in wat ze zei.
**Slides & Resources:**
- moonlearning.io/layout
- moonblocks.io
**Later opzoeken:**
- jensimmons.com (door haar genoemd)
---
 
### TJ Pitre — AI Without the Chaos: Context-Based Design Systems in Practice
 
**Beschrijving:**
AI is krachtig, snel en uitzonderlijk goed in het blootleggen van scheuren in hoe teams producten ontwerpen en bouwen. Zonder structuur versterkt het verwarring in plaats van duidelijkheid. TJ deelt praktijkervaringen met AI en design systems in productieomgevingen, laat zien hoe teams context gebruiken om AI effectiever te sturen, waarom bepaalde aanpakken mislukken, en hoe gestructureerde design systems coherentie brengen tussen design en development. De talk introduceert een Context-Based Design Systems model om van prompt-experimenten naar herhaalbare, schaalbare patronen te gaan.
 
**Key takeaways / Notities / Quotes:**
- **Quote:** "AI doesn't need better prompts, it needs better context — your design system is that context."
- Hij liet zien hoe buttons worden gedesigned in Figma met een grid van alle states: primary, secondary, tertiary, danger, etc. — gecombineerd met varianten met icoon ervoor, erna, geen icoon, of beide kanten. Dit wil ik zelf gaan proberen.
- Hetzelfde gridmatige principe toegepast op meldingen/notifications: error/success states, met/zonder rand, met/zonder achtergrondkleur, met/zonder icon, title/action/text-combinaties.
- Uitleg over wat design tokens precies zijn.
- **Quote/idee:** mention purposes and intent to AI is important — het benoemen van doel en intentie aan AI is essentieel voor goede output.
- **Wat me het meest bijbleef:** de manier waarop hij verschillende component-states in een grid in Figma liet zien — dit wil ik zelf gaan toepassen op mijn eigen componenten (bijv. buttons met states als danger, bare, etc.).
**Slides & Resources:**
- Slides: https://www.figma.com/slides/EQVaHnf8TztLVabeTpYFZN (in Figma)
- FigmaLint plugin: https://www.figma.com/community/plugin/1521241390290871981
- https://github.com/southleft/figmalint
**Later opzoeken:**
- southleft (TJ's bedrijf — verder verkennen)
---
 
### Unplugged Session Dag 1 — Debugging the Dev Life (vragenbord-sessie)
 
> Toelichting: dit was de unplugged sessie die ik koos (1x per dag, kiezen uit 3 opties). Het ging om vragen die eerder op een bord in de hal waren opgeschreven en tijdens de sessie besproken werden.
 
**Beschrijving (oorspronkelijke aankondiging):**
Laten we eerlijk zijn: zelfs de beste developers zitten veel vast. Manuel en Kevin laten de slides achterwege en praten over hoe ze omgaan met "ik heb geen idee waarom dit niet werkt"-momenten — wanneer en waarom je vastloopt, en vooral hoe je er weer uitkomt.
 
**Key takeaways / Notities / Quotes (per vraag op het bord):**
 
*Vraag: "What is your biggest front-end fight?"*
- Browser support kwam als antwoord naar voren, met BrowserStack als genoemde tool.
- Progressive enhancement & accessibility scope: "we are okay with different user experience as long as functional" — dit is de kern van progressive enhancement.
- Div vs. table voor accessibility: divs zijn fantastisch, vooral voor accessibility. Tables op narrow viewports zijn vaak slecht en moeilijk responsive te maken. Mogelijke oplossing: een andere manier van data tonen op kleine schermen (bijv. dual axes, sticky columns).
- Mobile-first werken kwam terug als aanbevolen aanpak.
- Opnieuw de relatie tussen designer en developer: aanbeveling dat designers CSS/HTML leren om developers beter te begrijpen, en vice versa.
- **Advies (3 punten):**
  - "What we are trying to solve" — begin daar.
  - "Don't need it, don't ship it."
  - "Think ahead."
- View transitions als micro-interaction: niet iedereen is hier even enthousiast over — het wordt gezien als een leuke micro-interaction, maar geen groot feature.
*Vraag: "Politics"*
- "You can't solve [accessibility] with CSS" — mensen vinden het moeilijk om dingen accessible te maken; managers zeggen vaak "kan niet, doen we niet". Advies: ga er met mensen over in gesprek — de meeste mensen kennen accessibility simpelweg niet.
*Vraag: "Mobile-last approach"*
- 95% van de tijd is mobile-first beter, bijvoorbeeld voor navigatie.
- Bij zeer complexe layouts doen designers vaak desktop-eerst, maar mobile-first vraagt uiteindelijk veel minder code.
*Vraag: "Designer/developer mismatch"*
- Communicatie is belangrijk: developers leren een beetje Figma, designers leren een beetje code.
- Als developer aandacht hebben voor details verbetert ook de communicatie — je toont aandacht voor het design, volgt de details, en waardeert daarmee iemands werk.
- "jem" voor font-size werd hier genoemd (zie "later opzoeken").
**Eigen reflectie tijdens de sessie:**
Het viel me op hoe goed onze opleiding (FDND) eigenlijk aansluit op het werkveld: alles wat wij in de klas bespreken en als studenten als normaal beschouwen (accessibility, progressive enhancement) is hier op de conferentie nog iets waar mensen/teams naartoe moeten werken. Bij ons zit het al meer in het systeem — ook al is het nog niet altijd op niveau, we zijn er bewust van en mee bezig.
 
**Tips genoemd tijdens deze sessie:**
- Best place to look into ARIA: MDN + accessibility-mensen volgen online, om te weten wat er speelt in het veld en goede voorbeelden te hebben.
- Verschillende screenreaders gedragen zich verschillend in verschillende browsers — test met meerdere combinaties.
**Slides & Resources:**
- Geen slides (unplugged sessie zonder slides).
**Later opzoeken:**
- benmyers.dev/blog/semantic-selectors/ — artikel over active class vs. aria-attribute selector (bijv. `[aria-current]`, `[aria-pressed]`)
- "jem" voor font-size — wat is dit precies?
- Dual axes / sticky columns als oplossing voor tables op narrow viewports
---
 
### Manuel Matuzović — 19½ Things You Didn't Know about Accessibility in HTML and CSS
 
**Beschrijving:**
Denk je dat je accessibility kent? Denk nog eens goed na. Geen "alt text"-lezingen, maar een duik in de diepte: de verborgen mechanica van de Popover API, complexe CSS-layouts, en de architecturale eigenaardigheden die het moderne web maken of breken.
 
**Key takeaways / Notities / Quotes:**
- Belang van begrijpen wat de browser daadwerkelijk doet (niet alleen wat de spec zegt).
- De Popover API is super krachtig: als je het eenmaal goed gebruikt, krijg je automatisch `role="group"`, en bij `role="dialog"` springt de focus direct het element in.
- SVG en accessibility:
  - In de debugger wordt de role standaard als "image" gedefinieerd, maar dit communiceert niets nuttigs.
  - Oplossing 1: gebruik `aria-hidden="true"` voor decoratieve SVG's.
  - Oplossing 2: gebruik `role="image"` met `aria-label` voor een uitleg.
  - In een `<button>`-tag werkt dit niet automatisch — daar moet extra code voor toegevoegd worden.
  - `<h2 role="presentation">` zorgt ervoor dat de tekst wel wordt uitgesproken, maar de heading-rol niet wordt aangekondigd.
- Voorbeelden van testen: een geautomatiseerde LLM-test gaf 7 fouten, maar een handmatige WCAG-test gaf 38 fouten — groot verschil tussen geautomatiseerd en handmatig testen.
- `role="tab"` moet je zelf in JavaScript implementeren (incl. focusgroep) om een toegankelijke tab te bouwen — dit is nog relatief nieuw terrein.
- `document.activeElement` in Chrome DevTools is een handige manier om focus/tab-gedrag makkelijk te testen en debuggen.
- Hamburgermenu: als het puur een hamburger-icoon is, leest een screenreader dit voor als "trigram" (drie horizontale lijnen) — onbegrijpelijk. Alternatief: voeg content toe zoals "hamburger icoon" of "menu" — beter, maar nog niet ideaal.
- **Wat me het meest bijbleef:** de praktische voorbeelden van hoe screenreaders/browsers daadwerkelijk omgaan met SVG's, Popover en custom componenten, en het grote verschil tussen geautomatiseerde en handmatige accessibility-tests (7 vs. 38 fouten).
**Slides & Resources:**
- Slides: https://noti.st/matuzo/LO9vPZ/19-things-you-didnt-know-about-accessibility-in-html-and-css
**Later opzoeken:**
- `meta name="text scale"` voor tabbladen — wat doet dit precies?
---
 
### Nick DiLallo — UX Writing for AI Interfaces
 
**Beschrijving:**
AI heeft veranderd hoe we denken over digitaal productdesign. En nu iedereen "tekst kan genereren", is de rol van de writer belangrijker dan ooit. Nick verkent hoe heldere, doordachte taal je interface gebruiksvriendelijker maakt — en hoe AI een kracht voor het goede kan zijn.
 
**Key takeaways / Notities / Quotes:**
- **Quote:** "Use AI for stuff you understand."
- AI is goed in exploreren, niet in beslissen.
- Writing en designen = kiezen.
- "Welk framework gebruik je?" — de vraag begint bij: welk probleem probeer je op te lossen? Je maakt producten voor mensen.
- AI mist common sense.
- Tegenstelling: **Simple, Clear, Concise (AI)** vs. **Honest, Kind, True (Human)**.
- Digitale vs. echte wereld: real-world activiteiten beïnvloeden digitale beslissingen — "AI acting human, designer being human."
- **Wat me het meest bijbleef:** het contrast tussen de AI-principes (Simple, Clear, Concise) en de menselijke principes (Honest, Kind, True), en hoe writing/design uiteindelijk draait om kiezen — iets waar AI niet goed in is.
**Slides & Resources:**
- Slides: https://www.dropbox.com/scl/fi/1zioe7rtx4073v8wcgxoe/UX-Writing-Presentation-Amsterdam.pdf?rlkey=frltqew016w5d9m5hlpsqy6ce&dl=0
**Later opzoeken:**
- D66 "sharp type" — wat hiermee bedoeld werd
---
 
### Chris Kolb — Complex Design for Stupid People
 
**Beschrijving:**
Complexiteit is onvermijdelijk. In elk gedurfd initiatief en elk moeilijk probleem is het aanwezig. Het is zowel onze grootste hindernis als onze beste kans. Hoe master je complexiteit? Voor Chris Kolb ligt het antwoord in 25 jaar designervaring, een scherp gevoel voor intuïtie, en een vorm van forensische archeologie.
 
**Key takeaways / Notities / Quotes:**
- We zijn altijd bezig met dingen toevoegen → het proces wordt complexer → mensen nemen shortcuts.
- Als je een probleem oplost door te documenteren wat je doet, begin dan met de vraag "Why?"
- **Quote:** "I don't know — embrace stupidity in the face of complexity."
- Het eerste antwoord op "why" is vaak oppervlakkig — je moet door verschillende "complexity walls" heen breken voor echte antwoorden.
- Lagen/muren van complexiteit die "why" doorbreekt: hubris, artifacts, opinions, documentation, legal, inertia, silos, history, politics, language.
- Als je vaak genoeg "why" vraagt, breek je de complexiteit af. Na de why's volgt: "what if?"
- Vraag in de zaal: wie is developer en wie is designer? → conclusie: "iedereen in de zaal is eigenlijk designer."
- **Quote:** "Be bold in how simple, be kind, be wrong" — naar opdrachtgevers toe: probeer iets bold en begin met "this might be wrong."
- **Quote:** "Fast first, good later" — itereren, user testen.
- **Quote:** "The goal is not to be right, but to become right."
- **Wat me het meest bijbleef:** de quote "I don't know — embrace stupidity in the face of complexity" en het idee dat je door herhaaldelijk "why" te vragen door de lagen van complexiteit (hubris, politiek, geschiedenis, silo's, etc.) heen kunt breken naar het echte probleem.
**Open vragen uit deze sessie (nog niet beantwoord):**
- How do we design B2B software that doesn't look like an Excel spreadsheet from 1995?
- How do you start designing or redesigning a complex product? What's the process to follow to understand what you have in front of you?
**Slides & Resources:**
- Slides: https://canva.link/j7jo3ky7mal1tes
**Later opzoeken:**
- Podcast "Besser mit Design" — beluisteren
---
 
## Dag 2
 
### Mystery Speaker: Dina Amin — Nothing Wasted: Making by Breaking
 
**Beschrijving:**
Dina Amin was onze Mystery Speaker. Ze vertelt over haar creatieve proces, waarin "maken door te breken" centraal staat.
 
**Key takeaways / Notities / Quotes:**
- Having fun + experimenteren — er is altijd een idee.
- Tools maken je niet creatiever.
- 30 kleine projecten > 1 groot massief project.
- Projecten bundelen onder een gezamenlijk thema is krachtiger.
- **Quote:** "Limitations are essential."
- Liet een leuk project voor Adult Swim zien.
- **Wat me het meest bijbleef:** het idee dat limitaties essentieel zijn voor creativiteit, en dat 30 kleine projecten onder een thema krachtiger zijn dan één groot project.
**Slides & Resources:**
- Website: https://dinaamin.com/
**Later opzoeken:**
- Instagram: dina.a.amin — meer werk bekijken
---
 
### Nathan Curtis — Components as Data for Humans & Machines
 
**Beschrijving:**
AI heeft design systems gedwongen om de structuur, precisie en duurzaamheid van hun belangrijkste asset te verbeteren: de UI-componentencatalogus. Nathan reflecteert op zijn werk om component-specificaties te architecten als platform-onafhankelijke source-of-truth, los van een specifieke implementatie (inclusief Figma). Componenten zijn niet gedefinieerd in één tool of visual, maar zijn een "intent" vastgelegd als data en beheerd via een lifecycle.
 
**Key takeaways / Notities / Quotes:**
- Verschrikkelijk weinig opgeslagen — geen echte notities van deze talk.
- Globale strekking: het ging vooral over hoeveel extra werk je als designer/developer moet doen om beter voorbereid te zijn op AI — hoe schrijf je al deze extra structuur en data op, zodat je straks je design in AI kunt "plopt" en de AI de rest kan laten doen.
**Slides & Resources:**
- Geen link genoteerd.
**Later opzoeken:**
- Workshop: "Design Systems: Architecting Component Anatomy, Props and Slots" (Nathan Curtis) — eventueel materiaal hierover opzoeken
---
 
### Unplugged Session Dag 2 — Nadieh Bremer & Mystery Speaker (Dina Amin): Finding the Signal in the Scrap
 
**Beschrijving (oorspronkelijke aankondiging):**
Eén bouwt met complexe digitale data, de andere met fysieke, alledaagse objecten. Op het eerste gezicht lijken hun werelden totaal verschillend, maar hun creatieve proces is verrassend gelijk. Ze praten over de kunst van "maken" — van dingen afbreken tot schoonheid vinden in stukjes en beetjes.
 
**Key takeaways / Notities / Quotes:**
- Beiden lieten schetsen e.d. zien om hun proces te illustreren, en beantwoordden veel vragen uit het publiek.
- Dina liet opnieuw haar Adult Swim-project zien.
- Nadieh liet een stukje van "Searching for Birds" zien (haar D3.js-project) en haar eigen website visualcinnamon.com.
- Nadieh werkt met een soort "throw-up sheet" — een plek waar ze alle ruwe ideeën op zet, en van daaruit gaat verfijnen en experimenteren.
- **Wat me het meest bijbleef:** het concept van de "throw-up sheet" als startpunt voor verfijning en experimenteren — en hoe twee heel verschillende makers (digitaal vs. fysiek) toch een vergelijkbaar creatief proces hebben.
**Slides & Resources:**
- visualcinnamon.com (Nadieh)
- searchingforbirds.visualcinnamon.com (Nadieh)
**Later opzoeken:**
- Extensie voor kleuren in VS Code (genoemd door Nadieh — naam nog opzoeken)
---
 
### Nadieh Bremer — Effective & Beautiful Data Visualization
 
**Beschrijving:**
De hoeveelheid verzamelde data blijft groeien. En omdat mensen visuele wezens zijn, moeten we data zien om patronen, trends en uitschieters te begrijpen. Daarom zijn datavisualisaties overal op het web te vinden. In deze talk laat Nadieh zien hoe je een unieke, effectieve (en mooie) chart maakt met D3.js — vanaf een leeg browserscherm, live gecodeerd, met de bouwstenen van een visualisatie: data, SVG, vormgeving, schaling en verfijning.
 
**Key takeaways / Notities / Quotes:**
- Live coden van een D3.js-visualisatie vanaf nul — heel inspirerend om te zien.
- Praktische tips, valkuilen en handige trucs voor het gebruik van SVG op onverwachte manieren.
- **Wat me het meest bijbleef:** heel inspirerend — datavisualisatie met D3.js lijkt me echt heel gaaf, en ik wil kijken of ik haar boek ga aanschaffen.
**Slides & Resources:**
- visualcinnamon.com
- searchingforbirds.visualcinnamon.com
**Later opzoeken:**
- Boek van Nadieh Bremer over datavisualisatie — overwegen te kopen
---
 
### Kevin Powell — Smart Layout Patterns with Modern CSS
 
**Beschrijving:**
Moderne CSS heeft nieuwe mogelijkheden geopend in hoe we stylesheets kunnen schrijven, maar veel mensen zijn zo gewend aan oude patronen (vanuit de beperkingen van vroeger) dat ze geen volledig gebruik maken van wat nieuwe features te bieden hebben. Kevin duikt in de nieuwe patronen die hij heeft verkend, laat zien wat nu mogelijk is dankzij moderne CSS, en hoopt mensen te inspireren om los te breken van oude beperkingen.
 
**Key takeaways / Notities / Quotes:**
- Container queries voorbeeld: `@container (width > calc(200px * 3 + 2rem))`.
- `@media` kan ook gewoon `width > 770px` of `width < 770px` gebruiken (zonder `min-width`/`max-width`-syntax) — wist ik nog niet!
- `grid-template-columns: repeat(auto-fill, ...)` — kende ik ook nog niet.
- **Quote/idee:** "the numbers don't have to be so magical" — pleidooi voor content-first breakpoints in plaats van device-gebaseerde (magische) pixelwaarden.
- Andere (voor mij onbekende) CSS-units werden genoemd: `ch`, `cqi`, `vi` — later opzoeken.
- Veel live coding met praktische, toffe voorbeelden.
- **Wat me het meest bijbleef:** de `@media (width > 770px)`-syntax en `grid-template-columns: repeat(auto-fill, ...)` — twee dingen die ik niet kende en snel wil gaan gebruiken. Daarnaast het idee van content-first breakpoints met container queries i.p.v. magische pixelwaarden.
**Slides & Resources:**
- Geen link genoteerd.
**Later opzoeken:**
- Piccalilli artikel over "reality check" / building out — opzoeken en lezen
- CSS units `ch`, `cqi`, `vi` — wat doen deze precies?
---
 
### Laatste talk van Dag 2
 
**Beschrijving:**
Geen notities — de talk was helaas verschrikkelijk oninteressant, dus ik heb hier niks van opgeschreven.
 
---
 
## Verzamellijst "later opzoeken" (alle talks samen)
 
- jensimmons.com (Christine Vallaure)
- southleft — TJ Pitre's bedrijf, verder verkennen
- benmyers.dev/blog/semantic-selectors/ — artikel over active class vs. aria-attribute selectors
- "jem" voor font-size — wat is dit precies?
- `meta name="text scale"` voor tabbladen
- D66 "sharp type" (Nick DiLallo)
- Podcast "Besser mit Design" (Chris Kolb)
- Instagram: dina.a.amin
- Extensie voor kleuren in VS Code (Nadieh Bremer)
- Boek van Nadieh Bremer over datavisualisatie
- Piccalilli artikel over "reality check" / building out (Kevin Powell)
- CSS units `ch`, `cqi`, `vi`
- Dual axes / sticky columns als oplossing voor tables op narrow viewports