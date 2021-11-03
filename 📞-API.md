![](https://github.com/MelvinIdema/functional-programming/raw/main/logbook/punkapilogo.png)

Dit project gebruikt data van [PunkAPI](https://punkapi.com/). Een enorme speciaalbiercatalogus. Voor alle mogelijke manieren om met PunkAPI te communiceren verwijs ik door naar hun [eigen documentatie](https://punkapi.com/documentation/v2). 

Om het swappen van de API zo pijnloos mogelijk te maken gebruikt het project een laag tussen PunkAPI en de applicatie. Deze vind je terug onder `src/helpers/api.js/`

Dit exporteert een object met 3 configuratie properties en een methode:

1. De API URL
2. De API versie
3. De link voor een Random biertje
4. Een methode die een data object returned met een random biertje erin. Het dataobject ziet er zo uit:
```js
{
 name: "Bier naam",
 description: "Een beschrijving van het biertje",
 ph: 4.2 //De PH waarde als float
 firstBrewed: "Een datum, soms een jaartal, soms een amerikaans date format."
 image: "Een image url van het biertje"
}
```

Het is belangrijk bij aanpassingen dat dit data object altijd tenminste deze properties returned. Tenzij aangepast in de rest van de applicatie.