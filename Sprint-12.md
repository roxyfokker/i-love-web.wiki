# 🌻 Sprint 12: 

## 📅 Periode
01/06 -> 26/06

---

## 🗂️ Hoofdthema’s
In de sprint Proof of Concept ga je een opdrachtgever helpen met een data-driven online concept.
Je gebruikt API's en databases voor het ontwerpen en ontwikkelen van gebruiksvriendelijke interactieve toepassingen voor het web.

---
## ❤️ We Love Web – Lezing Notities

**🎤 Lezing:** User Research met AI
**👤 Sprekers:** Laura van Olst & Marcel Zagwijn ([Bikkelhart](https://www.bikkelhart.com/))
**📅 Datum:** 12 juni

🧠 Notities lezing – Laura & Marcel (Bikkelhart)

Bikkelhart is sinds 2009 een internetbureau, maar noemt zichzelf bewust geen development-bureau — anders ga je vanuit techniek denken in oplossingen, terwijl ze juist geen grenzen willen stellen.

UX design is eigenlijk ook frontend: animaties, hoe een pagina laadt, gedrag en visie de hele user experience is frontend. Het ontwerpen en optimaliseren van content en techniek staan centraal. De kern van Bikkelhart is dat rationeel en emotioneel samenkomen: overtuigingsprincipes en gedragspatronen opzoeken, verleiden en overtuigen, ontwerpen en optimaliseren.

**Over user research:**
De eindgebruiker bepaalt of iets een succes is. User research kan via interviews, enquêtes en usability tests, maar het meest waardevol is de user case test: bouw wat werkt, niet wat je hoopt dat werkt.

Waarom is user research belangrijk? Omdat jij niet de klant/gebruiker bent. Zonder onderzoek doe je aannames die fout kunnen zijn, en dat kost later tijd en geld.

Het probleem: respondenten vinden is moeilijk. 5 gebruikers kost al snel €7.000–8.000 en is tijdrovend. Vaak wordt user research daardoor geskipt — en betaal je daar later de prijs voor.

**Synthetic user research:**
Kunnen we gebruikers nabouwen met AI? Je maakt een nep-gebruiker (persona) die je website test.

- AI is sneller (zonder AI duurt het lang)
- In het echt zijn reacties en gezichtsuitdrukkingen authentieker
- AI "spreekt" een andere taal dan echte mensen
- Output van AI is ruwer/messy 
- synthetische insights zijn vaak gestructureerder
- Betrouwbaarheid is hoog bij een goede opzet echte user, AI maakt sneller verkeerde aannames

Bij hoge stakes is AI aanvullend, maar de kern blijft mensen. Tools zoals SyntheticUsers en UXia zijn gespecialiseerd, maar het kan ook met ChatGPT/Claude door zelf een persona-agent te maken en daarmee te testen.

**Stappen voor een persona:**
1. Geef context: wie wil je bereiken → maak een persona
2. Stel vragen, vraag om feedback → ga met je ontwerp de discussie aan
3. (Optioneel) extra eigen data/cijfers die al bestaan binnen het bedrijf

**Praktijkvoorbeeld – Nationaal Warmtefonds:**
Doelgroep: vrouw met jong gezin, eenoudergezin etc. — heel specifiek, moeilijk te vinden als respondent. Via Gemini een testscript gegenereerd → leverde waardevolle inzichten op.

Nieuwe uitdaging: jongeren haken af bij swipen/chatten, Lexa wordt minder gebruikt door jongere doelgroep. Conclusie: "wij zijn de doelgroep" — dus eigen user research proberen.

**Opdracht aan de zaal:**
Iedereen maakte zelf een persona en testte daarmee de Lexa-website (zie prompts onderaan).

**Resultaten/observaties uit de opdracht:**
- AI kan alleen vertellen wat hij al kent / op internet kan vinden (bv. een vol glas wijn genereren is moeilijk, want bijna alle afbeeldingen tonen halfvolle glazen)
- Tip: voer de prompts één voor één uit, en lees de antwoorden goed door — werkt beter
- Discussie: AI genereert vaak "default" persona's — alleen Nederlandse witte namen, niemand met een LGBTQ+ voorkeur of polyamoreuze relatie, niemand met een beperking
- Conclusie over Lexa: doelgroep haalt de gewenste 19-25 jaar niet — foto's tonen alleen oudere/witte koppels, leeftijden staan standaard al ingesteld op 35-45, het is onduidelijk welke onderdelen betaald zijn, en de site mist een frisse/jonge uitstraling
- Je kunt AI wel sturen: bv. vragen om een slechtziende persona, kleurenblindheid, of andere WCAG-achtige tests te genereren

**Reflectie na de AI-test:**
Wat verraste je? Wat geloof je niet? Wat kan AI je niet vertellen? Een echte user test met een echt persoon moet altijd centraal staan — dat zijn unieke mensen met echte ervaringen. AI kan wel helpen om verbeterpunten te vinden.

**Tips voor een echte user test:**
- Leg uit: de website wordt getest, niet de gebruiker — wij willen de fouten van de website vinden
- Jij als gebruiker kan niks fout doen, dat is alleen waardevolle informatie
- Heb je de website zelf gemaakt? Benadruk: "ik wil weten wat er fout is, ik heb een dikke huid, je beledigt me nergens mee"

> ✍️ **Kerninzichten**
> AI kan helpen om persona's en synthetische user research op te zetten, maar mist authenticiteit, nuance en diversiteit en kent vooral wat al online bestaat.
> Echte user research met echte mensen blijft onmisbaar voor unieke, betrouwbare inzichten; AI is een aanvulling, geen vervanging.
> Bij het afnemen van een user test: leg de focus op het testen van de website, niet op de gebruiker dat verlaagt drempels en levert eerlijkere feedback op.

---

## 📋 Prompts voor Synthetic User Research (om later te gebruiken)

**Stap 1 – Persona maken:**
> Ik werk aan [beschrijf het product in 1-2 zinnen]. De doelgroep is [leeftijd en context].
> Maak een realistisch gebruikersprofiel met:
> - Een naam en leeftijd
> - Beroep of dagelijkse bezigheid
> - Thuissituatie (woont alleen, met studiegenoten, thuis, etc.)
> - Digitale vaardigheid op een schaal van 1-5, met een korte toelichting
>
> Houd het concreet en herkenbaar – geen cliches.

**Stap 2 – Doelen en frustraties:**
> Beschrijf nu de doelen en frustraties van [naam persona]:
> Doelen:
> - Wat wil ze/hij bereiken met dit product?
> - Wat maakt haar/hem enthousiast of nieuwsgierig?
>
> Frustraties:
> - Welke drempels of twijfels heeft ze/hij?
> - Wat ging mis bij vergelijkbare apps of websites eerder?
>
> Geef bij elk punt een concreet voorbeeld uit haar/zijn dagelijks leven.

**Stap 3 – Introductie in eerste persoon:**
> Schrijf nu een korte introductie van [naam persona] in de eerste persoon. Ze/hij beschrijft zichzelf in 4-6 zinnen: wie ze/hij is, wat ze/hij verwacht van dit soort producten, en wat haar/hem zou overtuigen om het echt te gaan gebruiken.
> Gebruik taalgebruik dat past bij haar/zijn profiel.

**Stap 4 – Website testen:**
> Jij bent [naam persona]. Bezoek deze website: [plak de URL]. Je wilt [beschrijf de taak die de gebruiker wil uitvoeren].
>
> Vertel vanuit jouw perspectief:
> 1. Wat valt je als eerste op als je de pagina ziet?
> 2. Wat begrijp je meteen - en wat niet?
> 3. Wat doe je als eerste? Waar klik je op?
> 4. Wat vertrouw je nog niet, of waar twijfel je over?
> 5. Wat zou er moeten veranderen om jou over de streep te trekken?

---

## 📚 Overzicht van Bronnen
| Link | Categorie | Opmerking |
|------|-----------|-----------|

---

## 🧩 Koppelingen naar Leertaak- en Deeltaak-repositories

| Type | Repo | Beschrijving |
|:-----|:-----|:--------------|
| **Leertaak 1** | [📁 preludefonds](https://github.com/roxyfokker/server-side-rendering-server-side-website) |
| **Deeltaak ** | [📁 progressive enhancement](https://github.com/roxyfokker/progressive-enhancement) |

---

##🪞 Reflectie Sprint 9

###🌿 Wat goed ging

###⚡ Wat lastig was

###✅ Doelen voor volgend jaar


---
## vragenlijst 
🫣 - 0 punten - ik ben hier nog niet aan toegekomen 
😅 - 1 punt - ik heb hiermee geexperimenteerd, maar ik weet nog niet goed wat het is 
🤓 - 2 punten - ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen 
🥞 - 3 punten - i got this
 
 
1.Ik kan uitleggen wat NodeJS, Express en Liquid zijn, hoe die samenwerken, en hoe ik daarmee lokaal een server kan maken 
 
2.Ik weet wat het doel van package.json is, heb met npm packages geïnstalleerd en weet hoe ik die gebruik in mijn server code
 
3.Ik kan met commando’s in de terminal een NodeJS project starten en stoppen, en kan uitleggen wanneer herstarten nodig is
 
4.Ik heb een strategie voor debuggen in NodeJS, en weet hoe ik console.log() in kan zetten en uit kan lezen op de server
 
5.Ik weet wat URLs zijn, en kan de verschillende onderdelen van een URL benoemen en gebruiken
 
6.Ik weet wat in Express routes en route parameters zijn, en ik kan zelf een nieuwe route aanmaken volgens mijn eigen URL ontwerp
 
7.Ik weet wat de request en response argumenten zijn binnen een route callback functie in Express, en welke ik waarvoor kan gebruiken

8.Ik weet wat een query parameter is, hoe ik die kan gebruiken in server-side code, en hoe ik die via links en formulieren kan veranderen
 
9.Ik snap wat HTTP is, kan het verschil tussen GET en POST methods uitleggen, en snap dat mijn NodeJS code zowel server als client is
 
10.Ik weet wat een REST API is, wat valide JSON data is en kan JSON data fetchen van verschillende API endpoints
 
11.Ik kan data uit een REST API filteren, sorteren of doorzoeken door query parameters aan te passen
 
12.Ik kan uitleggen wat Liquid doet, wat een view is, wat server-side rendering inhoudt en hoe ik data aan een view meegeef om dynamische HTML te renderen

13.Ik weet hoe ik in Liquid partials kan maken en gebruiken, en data mee kan geven aan partials
 
14.Ik weet hoe ik verschillende Liquid filters toe kan passen en waar ik kan vinden hoe ze werken
 
15.Ik heb een strategie voor het debuggen van dynamische data in Liquid views met het json filter
 
16.Ik weet wat control flow in Liquid is, en hoe ik if en for loops kan gebruiken in een Liquid view
 
17.Ik weet wat variabelen, objects, functions, keywords, arrays, strings, statements en expressions zijn in JavaScript
 
18.Ik snap wat de async en await keywords doen in JavaScript code, en wat die te maken hebben met promises

19.Ik begrijp het verschil tussen client-side JS en server-side JS en kan uitleggen waarom JS in browsers onbetrouwbaarder is dan NodeJS
 
20.Ik kan gebruikers via een formulier data met een POST naar mijn server laten sturen, dit bewaren in een variabele en gebruiken in views
 
21.Ik kan naar de server gePOSTe formulier data bewaren in een REST API en weet die weer terug te vinden via een filter
 
22.Ik weet hoe ik Content First en mock data in kan zetten om snel een HTML prototype te maken met server-side code
 
23.Ik weet hoe ik verschillende UI states uit de UI stack kan verwerken in mijn views, en hoe ik daarin feedforward en feedback mix

24.Ik weet dat ik niet weet hoeveel verschillende devices, operating systems, browsers, versies en varianten daarvan er in gebruik zijn en wat dat betekent voor testen
 
 
25.Ik weet wat Progressive Enhancement betekent, en ken minimaal vijf strategieën om dat toe te passen in mijn HTML, CSS en JS, waaronder feature detection


---

⬅️ [Terug naar Dagelijks Logboek](Dagelijks-Logboek)  
⬆️ [Naar Wiki Home](Home)
