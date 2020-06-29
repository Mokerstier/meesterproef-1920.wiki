### .csv -> .json
In de eerste week van het project hebben we ervoor gekozen om de `.csv` bestanden om te schrijven naar `.json`. De tool die we hiervoor hebben gebruikt is [Convert CSV to JSON](https://www.convertcsv.com/csv-to-json.htm). We hebben de bestanden uiteindelijk zelf op de server opgeslagen als `.json`.
De reden dat we voor deze aanpak hebben gekozen was omdat we hebben geprobeerd om de `.csv` bestanden op de server te parsen, maar dit resulteerde in een rare uitkomst. Er is is geprobeerd om het met een npm-package te doen: [csv-parser](https://www.npmjs.com/package/csv-parser) helaas dus zonder succes. 

### Alle data beschikbaar
Nu we alle data beschikbaar hebben als `.json` kunnen we deze gebruiken in onze template engine (ejs) en in onze server logica. We vonden het belangrijk om met de data van het Rijksmuseum te werken omdat dit een realistisch beeld zou scheppen van ons prototype (zo zou het in het echt kunnen zijn).

### De huidige flow
In de huidige flow hebben we wat problemen gevonden:
- De call to action (knop naar de volgende stap) is niet altijd zichtbaar in beeld.
- Focus states zijn niet duidelijk
- Bij de meest ingewikkelde stap in de huidige flow, datum selectie, wordt de gebruiker "verstoord" met extra opties: doneren en multimedia.

