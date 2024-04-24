hier houd ik mijn proces bij tijdens de sprint :)


## week 1 - refactoren

Ik heb tijdens week 1 mijn code gerefactored. Ik heb de html meer opgedeeld in partials. Bij de server.js heb ik de post route herschreven. Ik heb bij de css de custom properties die ik niet gebruik verwijderd, en de namen aangepast, en eigenlijk ben ik helemaal opnieuw begonnen met het schrijven van de CSS. 

Ook is het nu mogelijk om een playlist te unliken nadat je hem geliked heb.

## week 2 - optimization

### maandag - smashing mag checklist

#### [asset optimization](https://www.smashingmagazine.com/2021/01/front-end-performance-2021-free-pdf-checklist/#assets-optimizations)

- [x] 21. do we use adaptive media loading and client hints? [srcset](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images), sizes, [picture](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture)
- [x] 23. do we use [webp](https://developers.google.com/speed/webp)?
- [x] 24. do we use [AVIF](https://web.dev/learn/images/avif)?

#### [delivery optimizations](https://www.smashingmagazine.com/2021/01/front-end-performance-2021-free-pdf-checklist/#delivery-optimizations)

- [x] 46. lady load expensive components?
--  lazy load all expensive components, such as heavy JS, videos, iframes, widgets, images
- [ ] 60. do you prevent layout shifts and repaints?


### woensdag - [performance audit](https://github.com/lisagjh/user-experience-enhanced-website/wiki/5.-Testen-%F0%9F%A7%AA#2404---performance-audit)


vandaag een performance audit gedaan, en de ```<img>``` tags vervangen door ```<picture>``` tags met srcsets.