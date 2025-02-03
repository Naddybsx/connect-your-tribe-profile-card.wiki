# Basis principes: Data...

- [Introducing JSON (MDN)](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)
- [Working with JSON (MDN)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON)
- [Directus query parameters](https://directus.io/docs/guides/connect/query-parameters)

***
## `JSON: Het dataformaat`
### Wat is JSON?
`JSON (Javascript Object Notation) is een manier om gegevens op te slaan en uit te wisselen.` Het is ontworpen om makkelijk te lezen en te schrijven te zijn zowel voor mensen als voor computers. Je kunt het zien als een `gestructureerd` tekstbestand waarin je informatie op een duidelijke manier noteert.

## `Hoe ziet JSON eruit?`
### Objecten: Wat is het?
`Een object is en verzameling van gegevens die bij elkaar horen.` Je kunt het zien als een container waarin je verschillende stukjes informatie opslaat, elk met een specifieke `naam` waar een `waarde` (gegevens) aan gekoppeld is. Deze namen helpen later om snel de juiste gegevens terug te vinden.

- `Basisstructuur:`
In `JSON` wordt een `object` omgegeven door accolades; `{`}. Binnen de accolades definieer je de gegevens als `"naam:waarde`".

Voorbeeld:
```JSON
{
  "name": "Nadira",
  "id": 80,
  "squad": "1G"
}
```
- `"name":"Nadira"` betekent dat het object een eigenschap heeft genaamd _name_ met de waarde _Nadira_.

***

### Hoe werkt een object?
- `Naam en waarde:` Elk onderdeel in een object heeft een naam(key) en een bijbehorende waarde. Dit zorgt ervoor dat je later gemakkelijk toegang hebt tot de informatie.
- `Samen groeperen:` Objecten worden gebruikt om gerelateerde data samen te brengen. Als je bvb informatie over een persoon wilt opslaan, zet je alle eigenschappen zoals naam, id squad in één object.

### Waarom zijn objecten nou belangrijk?
- `Objecten` helpen je om je data op een logische en georganiseerde manier te `structureren`.
- Je kunt snel en direct de `gegevens opvragen` door de naam van de eigenschap te gebruiken.

***



## `Arrays: wat is het?`
`Een array is een geordende lijst van items.` Je kunt het zien als een rij waarin meerdere gegevens achter elkaar staan. Elke positie in de array kan een waarde bevatten, zoals een nummer, tekst of een object.

- `Basisstructuur:` In `JSON `wordt een `array` omgeven door vierkante haken; `[]`.

voorbeeld:
```JSON
[
  { "name": "Nadira",
 "id": 80 },
  { "name": "Sacha", 
"id": 185 }
]
```
`Deze array is een lijst waarin elk item een object is met informatie over een persoon.`

### Hoe werkt een array?
- `Geordende lijst`:` De items in een array staan in een `vaste volgorde`, en je kunt elk item ophalen met behulp van zijn positie(index). In JS begint de telling bij 0.
- `Toegang tot items:` Je kunt een `specifiek item` opvragen door zijn positie in de array aan te geven.

```JavaScript
const names = ["Nadira", "Sascha", "Akiko"];
console.log(names[1]);  // Geeft "Sascha" weer, omdat het op index 1 staat.

```

- `Dynamisch en flexibel:` Arrays zijn ideaal als je een lijst met `vergelijkbare gegevens` hebt, zoals een lijst met namen, nummers of objecten. Je kunt er gemakkelijk items aan toevoegen, verwijderen of bewerken.

`_Samen vormen objecten en arrays de basis van hoe data wordt georganiseerd in JSON. Door objecten te gebruiken, kun je gedetailleerde informatie over één item opslaan. Door arrays te gebruiken, kun je een verzameling van deze items opslaan en beheren._`


***

## `Parameters: gericht data ophalen`
### Wat is een parameter?
`Een parameter is in het algemeen een variabele of een stuk informatie dat wordt gebruikt om iets te specificeren of aan te passen.` Een parameter informeert in principe een functie over `specifieke waarden`, ze bepalen hoe het eindresultaat eruit komt te zien.

### Wat zijn query parameters?
`Query parameters zijn extra stukjes informatie die je aan het einde van een URL toevoegt.` Ze geven de server instructies over welke` specifieke gegevens` je wilt ontvangen.

- `Query parameters` worden toegevoegd aan een URL na een vraagteken `(?)`.
- `Meerdere parameters` worden gescheiden door een ampersand `(&)`.
- Elke parameter bestaat uit een` naam en waarde`, vb: `id=80` of `filter={"id":80}`.

### Hoe werken query parameters stap voor stap?

### `1. Basis URL`
Dit is het hoofdadres van de server of API

```JSON
https://fdnd.directus.app/items/person/
```
### `2. Toevoegen van een vraagteken`
Na het basisadres voeg je een vraagteken toe om aan te geven dat er extra informatie volgt.

```JSON
https://fdnd.directus.app/items/person/?
```
### `3. Definieren van de parameter`
Je specificeert welke informatie je wilt opvragen door een parameter toe te voegen. Bvb, als je data wilt van het item met id 80, kun je het volgende toevoegen:

```JSON
filter={"id":80}
```
Dit vertelt de server, geef me alleen de gegevens waar het id gelijk is aan 80.

### `4. Samenvoegen`
Tot slot kan je de basis URL combineren met de query parameter:

```JSON
https://fdnd.directus.app/items/person/?filter={"id":80}
```
Wanneer je deze URL bezoekt, leest de server de query parameter en stuurt alleen de relevante data terug.





