# 🌻 Sprint 4: Look and feel 

## 📅 Periode
10/11 t/m 28/11

---

## 🗂️ Hoofdthema’s
In de vierde sprint, Look and Feel leer je onderdelen van een website te ontwerpen en maken binnen een bestaande huisstijl.
De focus van deze sprint ligt op het toepassen van een huisstijl en het maken van formulieren.

---

## 🔍 Samenvatting van voortgang


---

## ❤️ We Love Web – Lezing Notities  
**🎤 Lezing:** Design System & Architectuur bij Decathlon  
**👤 Spreker:** Tristian Offerman – Staff Engineer bij Decathlon  
**📅 Datum:** 21/11 

🧠 Notities lezing – Tristian Offerman

De lezing van Tristian Offerman ging vooral over het design system van Decathlon. We hadden in de lessen al eerder gekeken naar hun openbare design system, waardoor we daar veel inspiratie uit konden halen voor onze eigen stylesheet en styleguide. Tristian vertelde echter dat dit systeem inmiddels verouderd is — Decathlon is bezig met een nieuw design system dat nog niet volledig openbaar is.

Tristian begon met een persoonlijk stukje: hij heeft zelf op onze school gestudeerd en zelfs les gehad van een van onze docenten. Daarna werkte hij bij Mediacore, vervolgens bij Bol.com en uiteindelijk bij Decathlon, waar hij nu Staff Engineer is.

Binnen Decathlon bestaan er twee grote technische domeinen:  
- **Upper funnel:** homepage, search, listing pages → voornamelijk gebouwd in **React**  
- **Lower funnel:** basket, checkout, login → gebouwd in **Svelte**

Decathlon werkt met één grote repository die **elke dag gedeployed wordt naar alle landen**. In de upper funnel bestaan veel gespecialiseerde teams, zoals: navigation, product page, CMS, SEO, catalog, product API, recommendations, search & ranking, price/promo en meer. Decathlon is enorm groot, waardoor veel teams tegelijk aan de website werken.

Daarom hebben ze een uitgebreid design system: een centrale plek waar alle shared sources of truth staan. Bij Decathlon heet dit systeem **VitamiPlay (web preview)**. Het bevat guidelines, reusable components, modules en templates.  

Een standaardteam bestaat uit:  
- 1 Engineering Manager  
- 1 Product Manager  
- 2 Designers  
- 1 Content Designer  
- 1 UX Designer  
- 6 Front-end Engineers  

Alles gebeurt volgens het design system, zodat iedereen dezelfde taal spreekt. Dat betekent: dezelfde kleuren, typografie en componentnamen in zowel Figma als code.

Design tokens = core values  
Design tokens vormen de basis (foundations) van het systeem: kleuren, assets, logo’s, iconen, typografie, borders, spacing, motion. Deze tokens vind je terug in:  
- de website  
- de app  
- e-mails  
- in-store displays  

Eén consistente look & feel zorgt voor:  
- betere schaalbaarheid  
- betere samenwerking  
- consistentie  
- hogere kwaliteit  
- efficiënter werken  
- een samenhangende ervaring  
- betere toegankelijkheid  
- eenvoudige onboarding  

Welke componenten horen in een design system?

**UI Primitives**
- Button  
- Link  
- Typography  

**Form Components**
- Input  
- Text area  
- Select  
- DatePicker  

**Layout & Structure**
- Grid  
- Divider  
- Tabs  

**Feedback & Overlays**
- Tooltip  
- Alert  
- Dialog  

**Navigation**
- Navbar  
- Breadcrumbs  

**Data Display**
- Accordion  
- Table  
- List  

Front-end library van Decathlon bevat:

**Foundations**
- Colors  
- Assets (logo’s)  
- Icons  
- Typography  
- Borders, spacing, motion  

**Components**
- Button  
- Accordion  

> Op de slide stond een lijst met componentnamen zoals:  
> `VpAccordionChip`, `VpBadge`, `VpButton`, `VpCard`, `VpCheckbox`, `VpDialog`,  
> `VpDivider`, `VpIcon`, `VpList`, `VpTable`, `VpAvatar`, `VpTabs`, etc.


✔️ Wat hoort **wel** in een design system?
- Foundations (kleur, spacing, typografie, logo's, motion, icons)  
- Componenten (buttons, accordions, inputs…)  
- Alles dat **across multiple channels** gebruikt wordt  

❌ Wat hoort **niet** in een design system?
- Pagina-specifieke UI  
- Complete pagina’s  
- Backend-afhankelijke elementen  
- One-offs  
- Experiments  
- Dingen die maar één product of team gebruikt  

✔️ Waar moet een goede component aan voldoen?
Een component moet:  
**composable**, **flexibel**, **toegankelijk**, **themed**, **consistent**, **stabiel**, **voorspelbaar** en **goed gedocumenteerd** zijn.

Tristian sloot af met een uitnodiging voor studenten:

**"Ready to play? Sounds appealing? We have room for an internship."**  
→ Contact: *trystian.offerman@decathlon.com*

> ✍️ **Kerninzichten**  

> Een design system is essentieel in grote organisaties om consistentie te borgen.  

> Design tokens vormen de fundering van een schaalbaar systeem.
  
> Figma en code moeten dezelfde taal spreken → één bron van waarheid.  

> Niet alles hoort in een design system — alleen herbruikbare, kanaal-overstijgende elementen.  

> Grote techbedrijven werken in veel teams tegelijk; een goed design system maakt dit mogelijk. 
 
> Decathlon gebruikt twee technologie-stacks voor verschillende funnel-delen (React & Svelte).  

**💭 Reflectie:**  
De lezing liet zien hoe belangrijk een sterk, goed gestructureerd design system is om consistentie en samenwerking te waarborgen binnen een groot en complex bedrijf als Decathlon.


---

## 📚 Overzicht van Bronnen
| Link | Categorie | Opmerking |
|------|-----------|-----------|
| [Zeroheight Styleguide](https://zeroheight.com/726f8c765/p/75e137-digital-overview) | styleguide inspiratie | handige link |
| [Dzosoft Border Radius Generator](https://www.dzosoft.com/how-do-you-make-a-border-radius-round-in-css) | border radius generator | handige link |
| [Artcrush – mobo-x](https://www.artcrush.com/works/mobo-x) | inspiratie | ter bekijken |
| [Nerdy.dev – Custom Prop Categories](https://nerdy.dev/custom-prop-categories) | css | later bekijken |
| [OA.mg](https://oa.mg/) | research | handige link |
| [Gestalt Principles](https://www.gestaltprinciples.com/) | inspiratie | handige link gestalt |
| [Joost – Form states (CodePen)](https://codepen.io/joostf/pen/VKyPxZ) | form states | bewaren |
| [MDN – :user-valid](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:user-valid) | css selector | bewaren |
| [MDN – @starting-style](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@starting-style) | css at-rule | handige link |
| [MDN – transition-behavior](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transition-behavior) | css property | handige link |
| [FDND – Carrousel workshop](https://github.com/fdnd-task/workshop-pe-carrousel-in-sveltekit) | inspiratie | bewaren |
| [Look & Feel Submodule Guide](https://github.com/Rox-Codelabs/look-and-feel-corporate-identity/issues/16) | guide | bewaarlink / submodule |


bronnen die ik heb gebruikt maar niet bewaren 

| Link | Categorie | Opmerking |
|------|-----------|-----------|
| [Brad Frost – Interface Inventory](https://bradfrost.com/blog/post/interface-inventory/) | interface inventory | gebruikt |
| [YouTube – CSS Loading Animation](https://www.youtube.com/watch?v=-d3duNFG45k&list=PLpwngcHZlPadm9QYehuQLqIgbyYtbA1OP) | css loading animation | gebruikt |
| [YouTube – Figma Component Tutorial](https://www.youtube.com/watch?v=KnmxD8LvHmA) | figma component | gebruikt |
| [CSS-Tricks – Link Hover Effects](https://css-tricks.com/having-fun-with-link-hover-effects/) | link hover | gebruikt |

---

## 🧩 Koppelingen naar Leertaak- en Deeltaak-repositories

| Type | Repo | Beschrijving |
|:-----|:-----|:--------------|
| **Leertaak 1** | [📁  ]() |
| **Deeltaak** | [📁 ]() |

---

## 🪞 Reflectie Sprint 4

Deze sprint was best pittig door de samenwerking. Ik heb geprobeerd rustig te blijven, hulp aan te bieden en dingen via issues duidelijk te maken, maar er werd weinig mee gedaan. Daardoor heb ik uiteindelijk veel taken zelf opgepakt, wat me veel tijd en energie kostte. Hierdoor had ik minder tijd voor mijn eigen project en kon ik niet iets laten zien waar ik echt trots op was.

Toch heb ik veel geleerd: vooral over formulieren bouwen, de gezamenlijke stylesheet, en hoe fijn het werkt om issues te gebruiken om mijn proces te documenteren. De feedback van Cyd was super waardevol — ik leerde veel over height vs padding, theme-variabelen en nettere code. Ook het gesprek met een tweedejaars gaf me motivatie en nieuwe ideeën.

Ik merk dat ik door stress sneller begin aan nieuwe taken (die nog “schoon” voelen), terwijl ik de dingen waar ik achterloop uitstel. Dat wil ik volgende sprint beter aanpakken.

🌿 Wat goed ging
* Veel geleerd over formulieren en de gezamenlijke stylesheet.
* Issues gebruikt als fijne manier van documenteren.
* Heel veel goede feedback gekregen van Cyd.
* Gesprek met een tweedejaars gaf motivatie.
* Bijna elke dag iets van reflectie geschreven.

⚡ Wat lastig was
* Samenwerking: weinig inzet, genegeerde feedback en extra werk.
* Moeite met grenzen aangeven en soms mezelf naar beneden praten.
* Weinig tijd voor mijn eigen project.
* Stress door achterlopen en daardoor moeilijk starten.
* Laat ontvangen GitHub-feedback van docenten.

✅ Doelen voor Sprint 4
*Duidelijker communiceren zonder mezelf neer te halen.
*Eerder beginnen aan de opdracht voor de opdrachtgever.
*Issue-template maken om overzicht te houden.
*CSS-challenges oefenen (bijv. 100 CSS Challenges).
*Beter omgaan met stress en sneller beginnen aan lastige taken.
*Meer leren over scroll-animaties.

--- 


# Vragenlijst inzicht eigen vermogen:
## Betekenis emoji's 

🫣 Ik ben hier nog niet aan toe gekomen.

😅 Ik heb hiermee gexperimenteerd maar ik weet nog niet goed wat dit is.

🤓 Ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen.

🍗 I got this.

## Vragen semester 1 
**Ik weet hoe ik met GitHub iteratief kan werken, gebruik issues en sub-issues, en ik kan uitleggen wat een fork, clone, commit, push, pull, merge en conflict inhouden.**
> 🤓🍗 
 
**Ik weet van HTML wat elementen, tags en attributen zijn, en hoe ik mijn HTML kan valideren, en van CSS wat selectors, properties, values, units en combinators zijn.**
> 🤓🍗
 
**Ik weet hoe ik Figma kan gebruiken om te variëren, hoe ik interactieve prototypes kan maken, en ik kan inschatten op welk moment ik verder ga in code.**
> 😅

**Ik weet alle Layout Modes in CSS en eigenschappen van elke te benoemen, kan van (onderdelen van) een ontwerp bepalen welke ik inzet, en ze toepassen en combineren.**
> 🤓🍗
 
**Ik weet wat de WCAG richtlijnen zijn, hoe ik een WCAG audit met automatische en handmatige tests doe, en hoe ik testresultaten kan verwerken.**
> 🤓🍗

**Ik weet hoe ik met alleen HTML een prototype van (een deel van) een ontwerp maak, en waarom een robuust fundament belangrijk is, voordat ik volgende lagen toevoeg.**
> 🤓🍗
 
**Ik weet hoe ik Mobile First ontwerp en ontwikkel, hoe ik dat kan herkennen in mijn CSS, hoe CSS nesting hierbij kan helpen, en wat het voordeel is van deze manier.**
> 🤓🍗
 
**Ik weet verschillende regels voor leesbaarheid van tekst, hoe ik de typografie kan aanpassen met CSS, en welke properties en units ik wanneer in kan zetten.**
> 🤓🍗
 
**Ik weet hoe kleurcontrast te maken heeft met visuele hiërarchie én met toegankelijkheid, en hoe ik dit kan testen en verbeteren.**
> 🤓🍗
 
**Ik weet hoe ik een duidelijke Readme en Wiki kan opleveren, hoe ik Markdown hierin toe kan passen, hoe ik mijn werk aan een opdrachtgever presenteer tijdens een Sprint Review en hoe ik inhoudelijke feedback kan krijgen.**
> 🤓🍗
 
**Ik weet wat in CSS specificity, cascade en inheritance betekenen, en kan deze onderwerpen via een schets uitleggen aan iemand anders.**
> 🤓🍗
 
**Ik weet verschillende Gestalt wetten te benoemen en kan ze inzetten om ontwerpen beter (of slechter) te maken.**
> 🤓🍗
 
**Ik weet hoe ik in HTML formulieren en formulierelementen maak, hoe ik validatieregels in HTML attributen meegeef, hoe ik verschillende states kan stylen met CSS en wat het verschil is tussen een placeholder en een label.**
> 🤓
 
**Ik weet wat Custom Properties in CSS zijn, waarom ze zo heten, hoe je ze gebruikt en dynamisch inzet, en hoe ze samenwerken met specificity, cascade en inheritance.**
> 🤓
 
**Ik weet de basis van programmeren, zoals variabelen, functies, loops en data types, en ik weet wat het verschil is tussen een imperatieve taal en een declaratieve taal.**
> 😅
 
**Ik weet wat keyframe animaties in CSS zijn, hoe je ze kunt gebruiken, hoe ze verschillen van transitions, en wanneer je wat inzet.**
> 😅
 
**Ik weet het verschil tussen feedback en feedforward in een User Interface, hoe die samenwerken, en hoe duidelijke labels de User Interface beter kunnen maken.**
> 😅
 
**Ik weet wat een gebruikerstest is, hoe je deze voorbereidt, en hoe je met een user story, testplan, scenario en observeren tot bruikbare testresultaten komt.**
> 🫣
 
**Ik weet hoe ik in JavaScript via het Document Object Model met querySelector, addEventListener en classList micro-interacties toe kan voegen aan mijn website.**
> 🫣
 
**Ik weet wat UI events en event properties zijn, hoe ik verschillende UI events in JavaScript kan gebruiken, en wat een callback functie is.**
> 🫣

---

⬅️ [Terug naar Dagelijks Logboek](Dagelijks-Logboek)  
⬆️ [Naar Wiki Home](Home)
