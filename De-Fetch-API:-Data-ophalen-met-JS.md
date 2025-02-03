# De fetch API: Data ophalen met JS
- [Using the Fetch API (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)`

***

### Wat is de Fetch API?
`De Fetch API is een moderne methode in JS waarmee je data van een server kunt ophalen.` Het is `asynchroon`, wat betekent dat je `code blijft draaien` terwijl je wacht op de data. Hierdoor hoef je de pagina `niet te herladen`, wat zorgt voor een betere gebruikerservaring.

### HTTP request vs response
Wanneer je een webpagina bezoekt, of wanneer je data ophaalt via JS, gebeurt er een `uitwisseling tussen je browser en de server`. Dit noemen we het request response model.

- `Request:` Dit is wat de browser (of je code) verstuurt naar de server. Het bevat onder andere de URL, de HTTP methode (GET,POST,PUT,DELETE) en soms extra gegevens.
- `Response:` Nadat de server het verzoek heeft ontvangen, verwerkt deze het en stuurt een antwoord (response) terug. Dit antwoord bevat vaak een  statuscode en de gevraagde data.

### Hoe gebruik je de Fetch API?
Fetch gebruikt een `promise` gebaseerde aanpak. Dit houdt in dat zodra je een verzoek verstuurt, Fetch direct een promise teruggeeft. Deze promise wordt later vervuld (resolved) als de response is binnengekomen, of afgewezen (rejected) als er een fout is opgetreden.

Voorbeeld:

```Server.js
fetch('https://fdnd.directus.app/items/person/?filter={"id":101}')
  .then(response => response.json())  // Zet de ontvangen tekst (JSON) om in een JavaScript-object
  .then(data => {
    console.log(data);  // Verwerk of toon de data
  })
  .catch(error => {
    console.error('Er is iets misgegaan:', error);  // Foutafhandeling als er iets misgaat
  });
```

`STAP 1: Verzoek versturen`

Met `fetch('URL')` stuur je een HTTP GET-verzoek naar de opgegeven URL. Het verzoek wordt asynchroon uitgevoerd, zodat de rest van je code blijft werken terwijl je wacht op een antwoord.

`STAP 2: Response omzetten`

Zodra de server reageert, gebruik je `response.json()` om de ontvangen JSON tekst om te zetten naar een JS object. Dit maakt de data bruikbaar in je code.

`STAP 3: Gegevens gebruiken`

Met `.then(data => {...})` kun je vervolgens de verkregen data verwerken, bvb door deze op de pagina te tonen of in de console te loggen.

`STAP 4: Fouten afhandelen`
Met `.catch(error => {...})` vang je eventuele fouten op en kun je een foutmelding geven.

