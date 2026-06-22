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

Ondanks de tijdsdruk ben ik blij met wat ik heb neergezet. Het namaken van de huidige website kostte meer tijd dan verwacht maar het resultaat is goed. Uiteindelijk ben ik ook tevreden over de tijdlijn, ook al heb ik die drie keer opnieuw moeten starten. Feedback vragen aan een docent hielp me echt verder en ik heb hard gewerkt en veel opgeleverd in drie weken.

###⚡ Wat lastig was

Dit voelde als een lastige sprint ik had het idee dat er steeds nieuwe dingen op mijn pad kwamen terwijl ik juist alles wilde gaan toepassen wat ik al had geleerd. De eerste dag was frustrerend: een hele dag op school om uiteindelijk tien minuten bij de opdrachtgever te zitten, terwijl alle informatie ook in een document had gekund. Ik had gehoopt dat er al een design klaar zou liggen zodat ik me volledig op de code kon focussen, maar dat was niet het geval. De tijdsindeling ging ook niet goed de deeltaak heb ik te lang laten liggen waardoor ik die op het laatste moment nog moest maken. Drie weken is gewoon erg weinig tijd voor wat er verwacht wordt.

###✅ Doelen voor volgend jaar

Deeltaken eerder oppakken en niet naar het einde schuiven
Eerder feedback vragen aan een docent in plaats van te wachten tot het bijna te laat is
Meer tijd inplannen voor het uitdenken en designen voordat ik begin met bouwen
Beter inschatten / minder onderschatten hoeveel tijd iets kost zodat ik niet in tijdnood kom

---
## vragenlijst 
😅 - 1 punt - ik heb hiermee geexperimenteerd, maar ik weet nog niet goed wat het is 
🤓 - 2 punten - ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen 
🥞 - 3 punten - i got this

1. Ik begrijp het verschil tussen client-side en server-side JavaScript en wanneer ik welke het handigst inzet 🍦
2. Ik heb een strategie voor server-side JS, client-side JS en Liquid code debuggen 🤓
3. Ik kan GET en POST routes aanmaken en request parameters gebruiken 🍦
4. Ik kan server-side JSON data fetchen uit een REST API 🍦
5. Ik kan data uit een REST API filteren, sorteren en zoeken via query parameters 🍦
6. Ik snap wat de async en await keywords doen in JavaScript code 🤓
7. Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON 🤓
8. Ik kan met een client-side fetch een werkend formulier verrijken 🤓
9. Ik kan multi-page en single-page view transitions inzetten en aanpassen 😅
10. Ik kan verschillende manieren van responsive images uitleggen en toepassen 🍦
11. Ik weet hoe ik de resultaten van een performance audit moet interpreteren en hoe ik performance problemen kan oplossen 🤓
12. Ik weet hoe ik met client-side JS de UX kan verbeteren, rekening houdend met progressive enhancement 🍦
13. Ik weet hoe ik binnen HTML, CSS en client-side JS nieuwe technieken toe kan passen, rekening houdend met oudere browsers 🍦
14. Ik weet wat objecten, arrays, strings, loops, variabelen, functies en parameters zijn, en kan die in JavaScript inzetten 🤓
15. Ik weet wat geavanceerdere JS-concepten zijn, zoals closures, promises, callbacks, scope en de event loop 😅
16. Ik kan via GitHub met feature branches werken, pull requests aanmaken, reviewen en mergen 🍦
17. Ik weet hoe ik formulieren pro-actief kan valideren met client-side code 😅
18. Ik weet de eerste regel van ARIA en wat dat betekent voor hoe ik HTML schrijf 🍦
19. Ik weet wat layout shifts zijn, door wat ze veroorzaakt worden, hoe ik ze kan meten en hoe ik ze kan oplossen 🍦
20. Ik weet wat de Core Web Vitals zijn, hoe ik die kan meten, en hoe ik de cijfers moet interpreteren 🤓
21. Ik weet hoe perceived performance invloed heeft op de beleving van een gebruiker, en ik heb de ontwerp- en code vaardigheden om die toe te passen🍦
22. Ik kan UI states in meerdere lagen van progressive enhancement inzetten om de UX te verbeteren 🍦
23. Ik kan een UI leuker en prettiger maken, zonder de core functionaliteit uit het oog te verliezen 🍦
24. Ik kan scroll-driven animations inzetten om de UI beter te maken 😅
25. Ik weet hoe ik verschillende vormen van feature detection in kan zetten in HTML, CSS en client-side JS 🍦


ik had eerder 42/75 punten en nu 57/72

---

⬅️ [Terug naar Dagelijks Logboek](Dagelijks-Logboek)  
⬆️ [Naar Wiki Home](Home)
