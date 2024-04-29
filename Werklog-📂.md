hier houd ik mijn proces bij tijdens de sprint :)


## week 1 - refactoren

Ik heb tijdens week 1 mijn code gerefactored. Ik heb de html meer opgedeeld in partials. Bij de server.js heb ik de post route herschreven. Ik heb bij de css de custom properties die ik niet gebruik verwijderd, en de namen aangepast, en eigenlijk ben ik helemaal opnieuw begonnen met het schrijven van de CSS. 

Ook is het nu mogelijk om een playlist te unliken nadat je hem geliked heb.

## week 2 - optimization

### 22.04 - smashing mag checklist

#### [asset optimization](https://www.smashingmagazine.com/2021/01/front-end-performance-2021-free-pdf-checklist/#assets-optimizations)

- [x] 21. do we use adaptive media loading and client hints? [srcset](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images), sizes, [picture](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture)
- [x] 23. do we use [webp](https://developers.google.com/speed/webp)?
- [x] 24. do we use [AVIF](https://web.dev/learn/images/avif)?

#### [delivery optimizations](https://www.smashingmagazine.com/2021/01/front-end-performance-2021-free-pdf-checklist/#delivery-optimizations)

- [x] 46. lady load expensive components?
--  lazy load all expensive components, such as heavy JS, videos, iframes, widgets, images
- [ ] 60. do you prevent layout shifts and repaints?


### 24.04 - [performance audit](https://github.com/lisagjh/user-experience-enhanced-website/wiki/5.-Testen-%F0%9F%A7%AA#2404---performance-audit)


vandaag een performance audit gedaan, en de ```<img>``` tags vervangen door ```<picture>``` tags met srcsets.

## week 2.5 

### 29.04 - fetch B)

ik heb [Krijns voorbeeldcode](https://github.com/krijnhoetmer/server-side-rendering-server-side-website/blob/main/public/pizzaria.js) gebruikt om de fetch werkend te krijgen. Ik heb hier een paar kleine aanpassingen gemaakt zodat het werkt. Ik snap nog niet helemaal hoe dit nou werkt en waarom het werkt, maar de comments die erbij staan helpen wel.



* `let forms = document.querySelectorAll('form.like-fav')` - alle forms met deze class worden nu geselecteerd

* `forms.forEach(function(form) { ... })` - deze loop zorgt ervoor dat dit op elke form met die class word toegepast.

* `form.addEventListener('submit', function(event)` - luistert voor een submit event, zorgt dat wanneer dit gebeurt de function word uitgevoerd.

de functie: 

  * `let data = new FormData(this)` - maakt een nieuwe FormData-object van het formulier (this verwijst naar het huidige formulierelement). FormData is een ingebouwd JavaScript-object waarmee je eenvoudig een set sleutel/waarde-paren kunt construeren die de formuliervelden en hun waarden voorstellen
   
  * `data.append('enhanced', true)` - geeft een eigenschap met de waarde true mee aan de form data.
   
  * `fetch(this.action` - hierdoor word een client-side fetch request gedaan naar de server mbv `action` attribuut van het formulier als URL 
   
     * `method: this.method` - Dit specificeert de HTTP-methode die moet worden gebruikt voor het verzoek
     * `body: new URLSearchParams(data)` - specificeert de gegevens die met het verzoek moeten worden verzonden. De formuliergegevens (inclusief de toegevoegde extra eigenschap) worden omgezet naar URL-gecodeerde formuliergegevens met behulp van de constructor URLSearchParams.
     
  * `.then(function(responseHTML) { ... })` - dit ontvangt de html inhoud van de respons en gebruikt dit om de DOM bij te werken, nu vervangt het de inhoud van het element .favs-list met wat het ontvangt
   
  * `event.preventDefault()` - dit voorkomt het het standaardgedrag van een form, dus het refreshen of herleiden naar een andere pagina word tegen gehouden. In plaats daarvan wordt de formuliergegevens asynchroon via JavaScript verzonden, waardoor meer dynamische interacties mogelijk zijn zonder paginaverversingen.

    * "Asynchroon via JavaScript verzenden" betekent dat het formulier wordt verwerkt en verzonden naar de server zonder dat de hele webpagina opnieuw geladen hoeft te worden. In plaats daarvan gebeurt dit op de achtergrond, zonder onderbreking van wat de gebruiker op dat moment op de pagina aan het doen is


Enige issue waar ik nu tegen aan loop is dat het soort van 2x over elkaar heen gerenderd word ofzo? 

<img width="550" alt="Scherm­afbeelding 2024-04-29 om 16 40 45" src="https://github.com/lisagjh/user-experience-enhanced-website/assets/131701505/281e5fd3-4180-4206-a6f0-531ed1dc48de">


#### geeeen idee

geeen enkel idee waar het door komt, heb verschillende dingen geprobeerd maar het werkt niet :(