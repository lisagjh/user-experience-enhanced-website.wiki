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

## 29.04 - no refresh !!

ik heb [Krijns voorbeeldcode](https://github.com/krijnhoetmer/server-side-rendering-server-side-website/blob/main/public/pizzaria.js) gebruikt om de fetch werkend te krijgen. Ik heb hier een paar kleine aanpassingen gemaakt zodat het werkt. Ik snap nog niet helemaal hoe dit nou werkt en waarom het werkt, maar de comments die erbij staan helpen wel.



* `let forms = document.querySelectorAll('form.like-fav')` - alle forms met deze class worden nu geselecteerd

* `forms.forEach(function(form) { ... })` - deze loop zorgt ervoor dat dit op elke form met die class word toegepast.

* `form.addEventListener('submit', function(event)` - luistert voor een submit event, zorgt dat wanneer dit gebeurt de function word uitgevoerd.

de functie: 

  * `let data = new FormData(this)` - maakt een nieuwe FormData-object van het formulier (this verwijst naar het huidige formulierelement). FormData is een ingebouwd JavaScript-object waarmee je eenvoudig een set sleutel/waarde-paren kunt construeren die de formuliervelden en hun waarden voorstellen
   
  * `data.append('enhanced', true)` - geeft een eigenschap met de waarde true mee aan de form data.
   
  * `fetch(this.action` - hierdoor word een client-side fetch request gedaan naar de server mbv `action` attribuut van het formulier als URL 
   
     * `method: this.method`: This specifies the HTTP method to be used for the request (e.g., POST, GET).
     * `body: new URLSearchParams(data)`: This specifies the data to be sent with the request. The form data (including the additional property added earlier) is converted to URL-encoded form data using the `URLSearchParams` constructor.
     
  * `.then(function(response) { ... })`: This handles the response from the server. It receives a response object and returns a Promise that resolves to the response's text content.
   
  * `.then(function(responseHTML) { ... })`: This receives the HTML content of the response and updates the DOM with it. In this case, it replaces the content of the element with the ID `winkelmandje-samenvatting` with the received HTML.
   
  * Finally, `event.preventDefault()`: This prevents the default form submission behavior, which would cause the browser to navigate to a new page or reload the current one. Instead, the form data is submitted asynchronously via JavaScript, allowing for more dynamic interactions without page refreshes.

Overall, this code listens for form submissions, enhances the form data by adding an extra property, sends the form data asynchronously to the server using the fetch API, and updates the DOM with the response from the server, all without causing a page refresh.