Een frisse blik op je code is altijd fijn, zeker van je mede studenten. Goed dan ook dat er op dag 8 een peer review moment was. Tom van den Zandbergen heeft aandachtig m'n code bestudeert en het volgende te zeggen gehad:

## Gebruik ES6 Arrow Functies
```js
function transformBeer(dirtyBeer) {
    return {
        name: dirtyBeer.name ?? dirtyBeer.title ?? "Unknown",
        description: dirtyBeer.description ?? dirtyBeer.tagline ?? "Unknown",
        isSour: dirtyBeer.ph !== undefined ? phToName(dirtyBeer.ph) : "Unknown",
        brewedHowLongAgo: dirtyBeer.first_brewed !== undefined ? yearToText(dirtyBeer.first_brewed) : "Unknown",
        image: dirtyBeer.image_url !== undefined ? `${dirtyBeer.image_url}` : "Unknown"
    }
}
```
Aangezien dit alleen iets returned en verder weinig doet. Is dit de perfecte case om een arrow functie te gebruiken. Uiteindelijk heeft dit mij geïnspireerd om de hele functie om te gooien en helemaal te laten voldoen aan de Functional Programming principles:
```js
const transformBeer = ({describePh, transformFirstBrewed}, dirtyBeer) => ({
    ...dirtyBeer,
    ph: describePh(dirtyBeer.ph),
    firstBrewed: transformFirstBrewed(dirtyBeer.firstBrewed),
});
Een stuk mooier 😁

```

## Deel je code op in herbruikbare modules
Een ander groot deel van Functional Programming is dat alles re-usable moet. En dankzij de modules van het moderne ECMAscript kun je je code ook makkelijk opdelen in herbruikbare modules. Dit heb ik dan ook toegepast. Met als resultaat een overzichtelijkere `main.js`.

## Logboek in de Wiki in plaats van los in het project.
Spreekt aardig voor zichzelf!