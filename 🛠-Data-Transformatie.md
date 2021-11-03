Aan de hand van Functional Programming wordt de data van de API getransformeerd. Zo heeft de gebruiker vrij weinig aan de exacte PH waarde van een biertje. Veel interessanter is: wat heeft dit voor invloed op de smaak van het biertje? Voordat ik dieper in ga op de specifieke data transformaties, eerst maar eens de vraag:

# Wat is Functional Programming nou eigenlijk?
Javascript, zoals de naam wel doet vermoeden, heeft totaal niks te maken met de Object Georiënteerde programmeertaal Java. Maar veel meer met de Functionele programmeertaal [Scheme](https://en.wikipedia.org/wiki/Scheme_(programming_language)). En dat betekent dan ook dat Javascript zich, tot op zekere hoogte, uitstekend leent voor de Functional Programming Paradigm. 

## Pure Functies
Puurheid, dat is heel belangrijk in Functional Programming. Met dezelfde input hoor je altijd dezelfde output te krijgen. Ongeacht waar je de code uitvoert. Dit maakt het makkelijk om je code te debuggen en her te gebruiken. Perfect voor het modulaire javascript van de toekomst!

### Dat betekent...
* Geen variabelen buiten de functie gebruiken
* Niet de objecten aanpassen die worden meegegeven in de functie
* Geen HTTP calls uitvoeren
* Geen gebruikersinput gebruiken
* En ook geen DOM manipulaties / queries maken.

Zoals je leest, is puurheid in z'n meest strikte vorm geen bal aan. Tenzij je frameworks als (p)React en RxJS gaat gebruiken. 

## En verder...
* Horen functies klein, simpel en herbruikbaar te zijn.
* Geen mutaties te maken
* En zijn loops, if statements en andere imperatieve sequences uit den boze. 

# Hoe dit is toegepast in dit project

## Spread Operator
Nadat de API call gemaakt gaat de gekregen data in een `transformBeer` functie. Omdat het object niet gemuteerd mag worden; wordt er de spread operator gebruikt. Dit maakt een nieuw object met alle oude properties van het gespreade object:
```js
const oldObject = {
 name: "Functional Programming"
 grade: 5.5
}

const newObject = {
 ...oldObject,
 grade: 10.0
}

console.log(oldObject) // { name: "Functional Programming", grade: 5.5 }
console.log(newObject) // { name: "Functional Programming", grade: 10.0 }
```
Zoals je ziet is het object onveranderd, maar is bij het nieuwe object wel wat aangepast. Perfect! En dit wordt dan ook toegepast in de transformBeer functie:
```js
const transformBeer = ({describePh, transformFirstBrewed}, dirtyBeer) => ({
    ...dirtyBeer,
    ph: describePh(dirtyBeer.ph),
    firstBrewed: transformFirstBrewed(dirtyBeer.firstBrewed),
});
```
## Dependency Injection
Wat nog meer opvalt, zijn de twee functies die meegegeven worden als argumenten in deze functie. `describePh` en `transformFirstBrewed`. Omdat een pure functie niet mag vertrouwen op functies buiten zichzelf; moet je deze als argumenten meegeven. Zo blijft de output ook altijd hetzelfde bij dezelfde input. Ze worden meegegeven bij het aanroepen van de functie:
```js
transformBeer({describePh: describeThePh, transformFirstBrewed: yearToText}, randomBeer)
```
De `describePh` functie wordt ingeladen als module en is van zichzelf ook een pure functie:
```js
/**
 *
 * If the PH of a beer is lower, a more sour taste is
 * experienced. If the PH is higher, a less sour taste
 * is experienced.
 *
 * This function turns the given PH into a description:
 * Not so sour, and Sour.
 *
 * @param ph
 * @returns {string}
 */
export default ph => ph > 4.2 ? "Not so sour" : "Sour";
```

Wat trickier is, is de functie meegegeven als `transformFirstBrewed`: `yearToText`.
```js
/**
 * Not a functional Function. Has side effects:
 * - Uses outside functions
 * This will turn a given year (in the past) into a "x years ago" string.
 */
const yearToText = year => `First brewed ${new Date().getFullYear() - parseInt(grabYear(year))} years ago`;
```

Deze maakt namelijk gebruik van 3 buitenstaanders: een Date object, parseInt en grabYear. grabYear is daar en tegen wel weer een pure functie ingeladen als module:
```js
/**
 *
 * If the given date is a string, there's a high chance
 * it might be a formatted date instead of just a year.
 * Thus, regex match the year and return just the year.
 * If it's not a string, then it probably is a year,
 * so return the given date parameter.
 *
 * Definitely not fool proof. Years before 1600 and
 * after 2099 are not "valid" according to this REGEX.
 *
 * @param date
 * @returns {RegExpMatchArray|*}
 */
export default date => typeof date === "string" ? date.match(/\b(16|17|18|19|20)\d{2}\b/) : date;
```

Dit zou dus niet gelden als een valide functie als je de regels van het Functional Programming paradigma precies gaat volgen. En eigenlijk werd dit nog duidelijker bij het manipuleren van de DOM. Want manipulaties zijn ook verboden. Waar een eventListener ook onder valt.

En zo komen we uit bij de 
# Conclusie
De Functional Programming principles en het paradigma zijn ontzettend mooi en een verfrissende verandering van het decennia-oude Object Oriented Programming. Met de komst van lambda naar Javascript is het aantrekkelijker dan ooit om je te wagen aan Functional Programming en het succes van de React library laat wel zien wat voor prachtige code je kunt schrijven ermee. Maar uiteindelijk ontkom je er niet aan en moet je als developer niet bang zijn om inpure functies te schrijven. Zo ook in dit project.