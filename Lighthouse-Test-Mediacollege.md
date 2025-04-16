### Mobile 

resultaat: 40

<img width="740" alt="lighthouse test mobile" src="https://github.com/user-attachments/assets/983809d8-190f-455f-a4bb-09ce38395f29" />

### Diagnostics

**Problemen **
* Largest contentful paint element: 
   - grootste inhoud dat als eerste goed zichtbaar is. 
* Reduce JavaScript execution time: 
   - gebruikt te zware js en zo laad het langzamer. 
* Minimise main-thread work: 
   - doet te veel tegelijk. 
* Reduce the impact of third-party code: 
   - invloed van externe code (van bedrijven, advertenties). 
* Enable text compression: 
   - verstuurt onnodige grote tekstbestanden.
* Eliminate render-blocking resources: 
   - belangrijke bestanden blokkeren het tonen van de pagina.
* Reduce unused CSS: 
   - laadt onnodige css in.
* Use HTTP/2: 
   - gebruikt verouderd HTTP.
* Serve images in next-gen formats: 
   - gebruikt verouderde afbeeldingsformaten.
* Properly size images: 
   - afbeeldingen zijn niet de juiste grootte.
* Reduce unused JavaScript: 
   - wordt js ingeladen niet nodig is. 
* Image elements do not have explicit width and height:
   - afbeeldingen hebben geen height of width meegegeven. 
* Minify JavaScript:
   - js bestanden hebben onnodige tekens.
* Serve static assets with an efficient cache policy:
   - statische bestanden worden niet goed opgeslagen. 
* Ensure text remains visible during webfont load:
   - tekst is niet zichtbaar of springt naar een andere lettertype als het aan het laden is. 
* Defer off-screen images:
   - afbeeldingen die je niet meteen ziet (die beneden staan in de pagina) worden meteen geladen. 
* Avoid serving legacy JavaScript to modern browsers:
   - moderne browsers laden onnodige oude JavaScript-code.
* Avoid enormous network payloads:
   - website verzend te veel data naar de gebruiker.
* Avoid long main-thread tasks:
   - js doet te veel op de hoofdinhoud (20)
* Avoids an excessive DOM size:
   - is te veel 

**geslaagd**
* Minify CSS:
   - css is klein.
* Efficiently encode images:
   - afbeeldingen goed klein voor de website.
* Avoid multiple page redirects:
   - pagina laad meteen goed.
* Use video formats for animated content:
   - video wordt goed gebruik gemaakt op de goede manier.
* Remove duplicate modules in JavaScript bundles:
   - js bevat geen dubbele code. 
* Preload largest contentful paint image:
   - belangrijkste afbeelding wordt klaargezet om te laden.
* Largest contentful paint image was not lazily loaded:
   - is niet langzaam geladen de belangrijkste afbeelding. 
* Uses passive listeners to improve scrolling performance:
   - pagina scrollt goed.
* Avoids document.write():
   - geen document.write() gebruikt.
* Has a <meta name="viewport"> tag with width or initial-scale:
   - website is goed gemaakt voor mobile. 
* Page didn't prevent back-forward cache restoration:
   - pagina laad snel als je terug of vooruit je browser wil. 


### Desktop 

resultaat: 70

<img width="740" alt="lighthouse test desktop" src="https://github.com/user-attachments/assets/6eb98fa6-4200-40d0-af22-2db4b8d7378b" />


###  verschillen

Het verschil in de score is best wel veel voor mobile 40 en voor desktop 70. 
De grooste verschillen zijn:
* op desktop gebruikt die minder verouderde afbeeldingsformaten. 
* de afbeeldingen zijn op desktop betere grootte dan op mobile. 
* op mobile blokkeert die veel meer dan op desktop. 







