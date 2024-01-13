### Tobias en Lieselot:
* Maak iets heftigs niet iets dat iedereen maakt, speel rond
* Het is leuk als je een gradient gebruikt voor de header enzo.
* provocatieve design gebruiken, zorg ervoor dat je de aandacht trekt
* Siteinspire en pinterest card UI opzoeken
* idee is goed, maak het ruimtelijker en probeer het speelser te krijgen qua design.
* Leg uit wat caelor zelf is voordat je de product carousel laat zien
***
### Justus:
**S6 Mobile First aanpak:** 

Je HTML is nog niet netjes, zo gebruik je een `<div>` op regel 18, die div is overbodig want je gebruikt al een section. 
Binnen de `<div>` staan een h1 en losse tekst, die tekst hoort in een `<p>`! 

Voor je carroussel gebruik je een structuur van geneste `<div>`'s, je kunt beter een `<figure>` gebruiken met daarin een <figcaption> voor het opschrift. 
Ik vermoed dat je door de carousel en fade classes op de `<figure>` te zetten je carousel hetzelfde werkt maar wel met nette elementen. 
Probeer op regel 40 en verder `"onclick"` te voorkomen en een nette koppeling in javascript te maken. 
Voorbij regel 53 gebruik je ook geen `<p>` tags maar staat tekst los in een `<div>` en verderop een `<div>` om een `<ol>` heen. 

Kies voor meer semantische HTML elementen en besteed aandacht aan de inhoud voor je naar layout schiet.

Je CSS is netjes opgesplits en wort geimporteerd via `@import`, dit is voor jou als developer prettig maar kost 5x inladen in de browser, beter werk je in 1 bestand. Je hebt dubbele imports, fonts.css wordt zowel in style.css als in header.css ingeladen, de browser lost dat op maar al dit soort dingen kost een beetje extra tijd. Je CSS is verder best wel netjes.
***
### Krijn:
**Schetsen Sprint 6:** 

goed hoe je je (denk)proces laat zien, maar vergeet niet ook je breakdownschetsen te voorzien van code annotaties (voor HTML en CSS hints). 
Dan heb je een begin, en kun je het ook met iemand hebben over je (code) plan.
