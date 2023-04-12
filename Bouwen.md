# Bouwen

Hier hou ik mijn bouwfase bij. Ik heb hier gedocumenteerd hoe mijn nieuwe versie van visual thinking heb gemaakt ! 🌷

Ik heb een paar dingen nog kunnen overnemen van mijn oude Visual Thinking project van de vorige sprints, maar een groot deel daarvan heb ik ook nog moeten aanpassen, omdat ik er nu achter ben gekomen dat sommige dingen op een andere manier konden. 

## Partials: Head & Custom Properties 

Ik heb als eerste mijn head partial gemaakt. Hierin heb ik (naast de link naar CSS, fonts en JS files) de navigatie van mijn website staan, zodat ik dit niet steeds opnieuw hoef te maken. Ook heb ik meteen voor de belangrijke kleuren en fonts van Visual Thinking custom properties gemaakt. 

Dit is vooral handig om te gebruiken, omdat het makkelijk is om dingen aan te passen die ik vaak heb gebruikt. 

![wiki-bouwen-3](https://user-images.githubusercontent.com/106411511/229349643-2ab2dcbd-e914-4fb0-808e-838fde7cad3c.jpg)

## Media Queries: Mobile first

Na de workshop in sprint 6 over Mobile First beginnen ben ik erachter gekomen dat ik het makkelijker vind om mobile first te beginnen dus heb ik het vanaf dat moment ook zo gelaten. 

Ik gebruik hiervoor (bijna) altijd dezelfde media queries en zet ze ook alvast klaar in mijn CSS. het gaat hier om de volgende: 

`@media (min-width: 31em) `

`@media (min-width: 45em) `

`@media (min-width: 68em)`

Hierdoor is mijn website te gebruiken op telefoons, tablets en laptops. Ik test dit tijdens het bouwen met [Polypane](https://polypane.app/) (we love web van 18 januari) maar ook om het even op verschillende apparaten die ik thuis heb te openen. 

Voor mijn mobile design zijn de methodes te zien in 1 column, daarna is het voor de iPad/tablet in 2 columns of 3 (ligt eraan welke je hebt en hoe je scherm gebruikt: horizontaal of verticaal). Voor laptop/ desktop is het 3 columns, maar ik denk erover na om het voor nog grotere schermen te veranderen naar 4, maar voor nu heb ik dat nog niet gedaan. 


## Toevoegen Detail Pagina

Om een pagina toe te voegen voor elke tekenmethode heb ik als eerste een route gemaakt in mijn app.js file. Als ik heel eerlijk ben heb ik hiervoor hulp gekregen van mijn teamgenoot, omdat ik er zelf niet uitkwam. Ik heb deze stap uiteindelijk herhaald voor het toevoegen van andre pagina's

![1111](https://user-images.githubusercontent.com/106411511/231472033-6be4bd99-3a9d-4ccf-93a6-e7351ca04e5b.jpg)
![2121](https://user-images.githubusercontent.com/106411511/231472768-a7381dde-266c-4198-bedc-2ee692fb0c81.jpg)