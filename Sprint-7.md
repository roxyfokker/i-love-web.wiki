# 🌻 Sprint 7: 

## 📅 Periode
02-02 / 27/02

---

## 🗂️ Hoofdthema’s
In de sprint Connect Your Tribe bouw je een website waarmee je ook na de opleiding in contact kunt blijven met je squad. Je hebt al een website van je squad met alle digitale visitekaartjes. Maak van deze website een social network. Misschien kunnen mensen een reactie plaatsen bij een visitekaartje, of een status-update invoeren. 

De focus in deze sprint ligt op teambuilding, samenwerken en hoe je een dynamische website kan maken waar bezoekers ook iets achter kunnen laten.

---

## ❤️ We Love Web – Lezing Notities  
**🎤 Lezing:** Campspace over server-side rendering
**👤 Spreker:** Susan Lau - Campspace
**📅 Datum:** 13/-2

🧠 Notities lezing – Susan Lau 
Susan Lau werkt nu bij Campspace, een platform zoals Airbnb maar voor mensen die een kampeerplekje aanbieden of zoeken (tent, camper, andere opties).
Ze werkte vroeger bij National Geographic.
Over data: je haalt data uit arrays, databases of JSON API’s.
Ze gebruikt Twig, wat qua concept gelijk is aan Liquid; syntax kan verschillen, maar manier van denken blijft hetzelfde.
Advies: begin bij de data die je nodig hebt en werk terug naar de implementatie.
Test altijd met verschillende soorten data: korte en lange teksten, vreemde tekens, andere formaten.
Structuur: ze gebruikt geen head en foot.liquid, maar een layout.base waarin alles in een {% block content %} zit.
Soms is het oké om code te herhalen als het anders te complex wordt om te begrijpen of te onderhouden.
Conceptueel: zelfs als de tool verandert (Twig ↔ Liquid), blijft de manier van nadenken over dynamische data hetzelfde.

> ✍️ **Kerninzichten**  
> - Begin bij de data die je nodig hebt en werk terug; de tooling kan veranderen, maar het conceptueel denken over dynamische data blijft hetzelfde.
> - Structuur en testbaarheid zijn belangrijk: gebruik een duidelijke layout (zoals layout.base) en test altijd met verschillende soorten data.

---

## 📚 Overzicht van Bronnen
| Link | Categorie | Opmerking |
|------|-----------|-----------|
| [YouTube: Shopify Liquid](https://www.youtube.com/watch?v=O-fCDaGeJ1g&t=142s) | bekeken | shopify liquid |
| [What's HTTP?](https://wizardzines.com/comics/whats-http/) | handig link | uitleg |
| [Render Docs: Skipping an Auto Deploy](https://render.com/docs/deploys#skipping-an-auto-deploy) | handige link | render deploying |
| [Render Docs: Deploys](https://render.com/docs/deploys) | later bekijken | automatic deploys render |

---

## 🧩 Koppelingen naar Leertaak- en Deeltaak-repositories

| Type | Repo | Beschrijving |
|:-----|:-----|:--------------|
| **Leertaak 1** | [📁 visitekaartje](https://github.com/roxyfokker/connect-your-tribe-profile-card) |
| **Leertaak 1** | [📁 squad page](https://github.com/roxyfokker/connect-your-tribe-squad-page) |
| **Leertaak 1** | [📁 squad page samenwerken](https://github.com/roxyfokker/team-bliss-squad-page) |



---
🪞 Reflectie Sprint 7

🌿 Wat goed ging

Samenwerking ging veel beter dan eerdere sprints; in de eerste lessen waren groepsgenoten erg actief en hadden we veel discussies.
We maakten gebruik van schetsen en code om ideeën duidelijker te communiceren.
Voor de momenten dat groepsgenoten niet aanwezig waren, had ik templates klaargezet zodat opdrachten en gesprekken online via issues konden doorgaan.
Ik kreeg een goed beeld van werken met dynamische data en begin te begrijpen hoe ik dit moet toepassen.

⚡ Wat lastig was

Persoonlijk vond ik deze periode zwaar door nieuwe, lastige stof.
Het moderne lesgeven zonder uitgebreid college werkte voor mij moeilijk; ik had behoefte aan uitgebreide uitleg voordat ik nieuwe onderwerpen oppakte.
Vragen werden soms niet in de les beantwoord, waardoor ik het gevoel had achter te lopen en dat ik de enige was die het niet snapte.
Het was lastig dat sommige groepsgenoten later niet meer naar school kwamen of niet meer in calls verschenen.

✅ Doelen voor Sprint 8

Blijven oefenen met dynamische data en het toepassen van nieuwe concepten in opdrachten.
Betere balans vinden tussen zelfstandig werken en hulp vragen om sneller inzicht te krijgen.

---
🫣 - 0 punten - ik ben hier nog niet aan toegekomen 
😅 - 1 punt - ik heb hiermee geexperimenteerd, maar ik weet nog niet goed wat het is 
🤓 - 2 punten - ik begrijp dit, maar ik kan het nog niet (helemaal) zelfstandig toepassen 
🥞 - 3 punten - i got this
 
 
1.Ik kan uitleggen wat NodeJS, Express en Liquid zijn, hoe die samenwerken, en hoe ik daarmee lokaal een server kan maken 🤓
 😅
 
2.Ik weet wat het doel van package.json is, heb met npm packages geïnstalleerd en weet hoe ik die gebruik in mijn server code
 😅
 
3.Ik kan met commando’s in de terminal een NodeJS project starten en stoppen, en kan uitleggen wanneer herstarten nodig is
 🤓
 
4.Ik heb een strategie voor debuggen in NodeJS, en weet hoe ik console.log() in kan zetten en uit kan lezen op de server🤓
 🫣
 
5.Ik weet wat URLs zijn, en kan de verschillende onderdelen van een URL benoemen en gebruiken🤓
 😅
 
6.Ik weet wat in Express routes en route parameters zijn, en ik kan zelf een nieuwe route aanmaken volgens mijn eigen URL ontwerp
 😅
 
7.Ik weet wat de request en response argumenten zijn binnen een route callback functie in Express, en welke ik waarvoor kan gebruiken🤓
 😅

8.Ik weet wat een query parameter is, hoe ik die kan gebruiken in server-side code, en hoe ik die via links en formulieren kan veranderen🤓
 😅
 
9.Ik snap wat HTTP is, kan het verschil tussen GET en POST methods uitleggen, en snap dat mijn NodeJS code zowel server als client is🤓
 😅
 
10.Ik weet wat een REST API is, wat valide JSON data is en kan JSON data fetchen van verschillende API endpoints
 😅
 
11.Ik kan data uit een REST API filteren, sorteren of doorzoeken door query parameters aan te passen
 😅
 
12.Ik kan uitleggen wat Liquid doet, wat een view is, wat server-side rendering inhoudt en hoe ik data aan een view meegeef om dynamische HTML te renderen🤓
 😅
 
13.Ik weet hoe ik in Liquid partials kan maken en gebruiken, en data mee kan geven aan partials
 😅
 
14.Ik weet hoe ik verschillende Liquid filters toe kan passen en waar ik kan vinden hoe ze werken
 🤓
 
15.Ik heb een strategie voor het debuggen van dynamische data in Liquid views met het json filter
 🫣
 
16.Ik weet wat control flow in Liquid is, en hoe ik if en for loops kan gebruiken in een Liquid view
 🫣
 
17.Ik weet wat variabelen, objects, functions, keywords, arrays, strings, statements en expressions zijn in JavaScript
😅
 
18.Ik snap wat de async en await keywords doen in JavaScript code, en wat die te maken hebben met promises🤓
 🫣
 
19.Ik begrijp het verschil tussen client-side JS en server-side JS en kan uitleggen waarom JS in browsers onbetrouwbaarder is dan NodeJS🤓
 🫣
 
20.Ik kan gebruikers via een formulier data met een POST naar mijn server laten sturen, dit bewaren in een variabele en gebruiken in views
😅
 
21.Ik kan naar de server gePOSTe formulier data bewaren in een REST API en weet die weer terug te vinden via een filter
🫣
 
22.Ik weet hoe ik Content First en mock data in kan zetten om snel een HTML prototype te maken met server-side code🤓
 🤓
 
23.Ik weet hoe ik verschillende UI states uit de UI stack kan verwerken in mijn views, en hoe ik daarin feedforward en feedback mix
 🫣
 
24.Ik weet dat ik niet weet hoeveel verschillende devices, operating systems, browsers, versies en varianten daarvan er in gebruik zijn en wat dat betekent voor testen
 😅
 
25.Ik weet wat Progressive Enhancement betekent, en ken minimaal vijf strategieën om dat toe te passen in mijn HTML, CSS en JS, waaronder feature detection
 🫣

---

⬅️ [Terug naar Dagelijks Logboek](Dagelijks-Logboek)  
⬆️ [Naar Wiki Home](Home)
