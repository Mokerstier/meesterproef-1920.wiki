### buildscripts voor de server gemaakt:
```
//Javascript ->
const gulp = require('gulp')
const concat = require('gulp-concat')

return gulp.src([
        './src/js/*.js',
    ])
    .pipe(concat('index.js'))
    .pipe(gulp.dest('./static/js'))
```

```
//CSS ->
const gulp = require('gulp')
const concat = require('gulp-concat')
const autoprefixer = require('gulp-autoprefixer')
const cleanCSS = require('gulp-clean-css')

return gulp.src([
    './src/css/*.css',
  ])
    .pipe(concat('index.css'))
    .pipe(cleanCSS())
    .pipe(autoprefixer({
      cascade: false
    }))
    .pipe(gulp.dest('./static/css'))
```

### .csv -> .json
In de eerste week van het project hebben we ervoor gekozen om de `.csv` bestanden om te schrijven naar `.json`. De tool die we hiervoor hebben gebruikt is [Convert CSV to JSON](https://www.convertcsv.com/csv-to-json.htm). We hebben de bestanden uiteindelijk zelf op de server opgeslagen als `.json`.
De reden dat we voor deze aanpak hebben gekozen was omdat we hebben geprobeerd om de `.csv` bestanden op de server te parsen, maar dit resulteerde in een rare uitkomst. Er is is geprobeerd om het met een npm-package te doen: [csv-parser](https://www.npmjs.com/package/csv-parser) helaas dus zonder succes. 

Later nog dingen aan de dataset toegevoegd die handig uitkwamen voor ons om bepaalde formulier waarden te gebruiken en beschrijvingen toe te voegen.
```
        "paragraphContentTitle":"Starttijd reserveren",
        "paragraphContent": "Voor het Rijksmuseum is het noodzakelijk om een starttijd te reserveren. Eenmaal binnen mag je zo lang blijven 
                             als je wilt.",
        "paragraphContentListItems": ["Vriend van het Rijksmuseum? Dan hoef je geen starttijd te boeken en mag je onbeperkt naar het 
                                     museum.", "Heb je een Museumkaart, BankGiro Loterij VIP-KAART, Lidmaatschapskaart KOG, VVAK, 
                                     Vereniging Rembrandt, I Amsterdam City Card of ICOM card? Dan hoef je geen starttijd te boeken"]
```

### Alle data beschikbaar
Nu we alle data beschikbaar hebben als `.json` kunnen we deze gebruiken in onze template engine (ejs) en in onze server logica. We vonden het belangrijk om met de data van het Rijksmuseum te werken omdat dit een realistisch beeld zou scheppen van ons prototype (zo zou het in het echt kunnen zijn).

### De huidige flow
In de huidige flow hebben we wat problemen gevonden:
- De call to action (knop naar de volgende stap) is niet altijd zichtbaar in beeld.
- Focus states zijn niet duidelijk
- Bij de meest ingewikkelde stap in de huidige flow, datum selectie, wordt de gebruiker "verstoord" met extra opties: doneren en multimedia.

### Toegankelijkheid
Heel veel getest met ARIA en verschillende aria-labels:
> hier kan je alles vinden over aria: https://www.w3.org/TR/html-aria/#:~:text=ARIA%20in%20HTML%20is%20a,subject%20to%20change%20without%20notice.

Dingen die we kunnen toevoegen: 
### aria-current="page"
##### Voor de huidige pagina
zo kan je weten wat de huidige pagina is waar je nu op bent. Er word voorgelezen welke pagina diegene nu op staat.
Handig voor onze pagina's/stappen. 

Met aria-current heb je og meer keuzes zoals locatie, tijd, dag zodat het bijvoorbeeld in een kalender daar gelijk de focus is: http://design-patterns.tink.uk/aria-current/#:~:text=The%20aria%2Dcurrent%20attribute%20indicates,be%20set%20to%20%22true%22.

### aria-controls 
##### Voor totaal en aantal prijzen & misschien date picker
Zo kan iemand horen of iets in verbinding staat met iets anders, zoals wat wij hebben met de prijzen en totaal prijzen. Dit werkt met id's en het kan zijn dat hierdoor de focus verplaatst. Ook is dit misschien handig in onze date picker omdat elke keuze weer invloed heeft op het volgende en ze elkaar hierin triggeren. 

https://tink.uk/using-the-aria-controls-attribute/

### aria-describedby 
##### handig voor algemeen
Dit beschrijft een element of meerdere elementen. Ook dit werkt met ID's. MDN had een goed voorbeeld. Hier zie je dat de buitenste div word beschreven door de p met gelinkte ID's
```html
<div role="application" aria-labelledby="calendar" aria-describedby="info">
    <h1 id="calendar">Calendar</h1>
    <p id="info">
        This calendar shows the game schedule for the Boston Red Sox.
    </p>
    <div role="grid">
        ...
    </div>
</div>
```
https://www.w3.org/TR/wai-aria-1.1/#aria-describedby
https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques/Using_the_aria-describedby_attribute

### aria-disabled 
##### navigatie & "ga verder" knop
Hiermee kan de screenreader aan geven dat er een knop of link is, alleen dat deze (nog) niet beschikbaar is. Dit kunnen wij goed gebruiken in de navigatie maar ook in de "ga verder" knoppen als nog niet alles is in gevuld. In dit (https://a11y-101.com/development/aria-disabled) artikel staat hoe we ervoor kunnen zorgen dat als iets in een form veranderd dat de aria veranderd en dat de gebruiker hie rop de hoogde word gesteld. Zij gebruiken hiervoor aria-live="assertive" maar je kan beter aria-live="polite" gebruiken. Deze leest pas de knop voor zodra iemand klaar is met typen of klikken. Het eerste word gelijk geactiveerd wat misschien rommelig kan klinken. 

https://www.w3.org/TR/wai-aria-1.1/#aria-disabled
### aria-live
This attribute will tell the screen reader how important this change really is.

#### polite
By giving it the polite value you tell the screen reader: This is important but you can inform the user while he is not busy navigating or consuming other information. So when the user is idle the change event will still trigger the update of the shopping list. Keep the user in control and do not overthrow them with information from continuously updates.

#### off
This is the default setting which is great because you don't have to worry everything starts screaming to the user.

#### assertive
You should never use this on a shopping cart especially when a user can select a number of items. The screen reader will then annoy the user with endless bloat on information changes. This is a real bad experience imagine someone speaking in your ear every time you add one item of the same product in your order.

### aria-invalid
##### Voor formulieren die niet goed zijn ingevuld 
Dit geeft aan wanneer een input niet goed is ingevuld. Deze melding heeft verschillende feedbacks punten zoals false, true, grammer en spelling. Alles wat daarbuiten valt moet onder true vallen. MDN geeft een aantal voorbeelden hoe je dit kan gaan toepassen: [MDN](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques/Using_the_aria-invalid_attribute)

#### aria-label
##### Voor de plus/min knoppen, (totaal)prijzen, donaties
Dit zorgt ervoor dat je meer content kan geven zonder dat het zichtbaar word op de pagina. Als de teksten wel zichtbaar moeten worden, moeten we labelledby gebruiken. Dit is voor ons heel handig voor de prijzen en plus/min knoppen. 

### aria-labelledby
##### Om de relatie tussen labels en inputs aan te geven
Dit verschilt niet veel van de descripedby. Het legt de relatie tussen verschillende elementen die met elkaar te maken hebben. Dit kan ook handig zijn voor formulieren, inputs en labels zodat gebruikers altijd weten welke bij elkaar horen. Hier staan een aantal voorbeelden van hoe je het kan gebruiken: https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques/Using_the_aria-labelledby_attribute Voor ons is het misschien handig om deze te gebruiken om de relatie tussen inputs en labels te leggen. 

### Error messages
##### voor required inputs in onze formulieren
In dit artikel word er uitgelegd hoe we met error messages en screenreader om kunnen gaan. Er worden 2 manier uitgelicht die voor ons wellicht handig zijn
https://hiddedevries.nl/en/blog/2017-04-04-how-to-make-inline-error-messages-accessible

### aria-hidden
##### Gebruikt om sommige onderdelen onzichtbaar te maken voor de screenreader
We kunnen deze misschien gebruiken om onze buttons onzichtbaar te maken voor de screenreader.
> UPDATE: We hebben aria-hidden niet gebruikt, in plaats daarvan hebben we de buttons omgeschreven naar div.
> aria-hidden op buttons geeft verschillende uitkomsten cross-browser
 
### Buttons omzetten naar div’s
Zodra je een ticket wilt bestellen kom je al snel de plus en min buttons tegen waarmee je tickets kan selecteren. Ook heb je de mogelijkheid om dit te doen in de dropdown, die tussen de twee buttons staat.

Deze buttons leverde bij het testen met mensen die blind zijn al snel verwarring op. Ook heel begrijpelijk als je er niks aan hebt. Om een button weg te stoppen voor de screen reader moet je nog best veel moeite voor doen. Daarnaast is dat eigenlijk ook helemaal niet gewenst. Onze oplossing hiervoor was om div’s te gebruiken in plaats van buttons. Deze div’s zijn met de screen reader niet te bereiken maar lijken en doen nog wel alsof ze buttons zijn. Bij de tweede test bleek dit een succes. De gebruiker had een veel beter (en “schoner”) overzicht van de pagina en kon veel makkelijker zonder afleiding tickets selecteren. Omdat er gebruik werd gemaakt van een dropdown werden deze twee buttons niet gemist.

Voorbeeld: inclusief fallback voor als javascript uit staat.
```
<% if (javascript == 1) {%>
          <div aria-hidden="true" class="add-ticket">+</div>
<% } %>
```
[Video van flow zonder javascript](https://drive.google.com/file/d/1dV3IDxs-gg50V2rfQWg4o9a91VITOYM-/view?usp=sharing)
Meer informatie over de aanpak voor zonder javascript vind je [hier](https://github.com/Mokerstier/Rijksmuseum-Ticketflow/wiki/Design-rationale#tickets-bestellen-zonder-javascript)

# Datepicker tonen van beschikbaarheid:
## Unieke beschikbare dagen terug geven aan de gebruiker
```
    function getUnique(data) {
      const uniqueArray = [];

      for (let value of data) {
        if (uniqueArray.indexOf(value) === -1) {
          uniqueArray.push(value);
        }
      }
      return uniqueArray;
    }
```
Deze functie word meerdere malen in de date-picker ingezet en is extreem handig. Deze heeft ons erg geholpen met het minimaliseren van de overflow aan informatie aan de gebruiker.
Functie geschreven om de lijst met opties weer op te schonen als de gebruiker terug gaat
```
    function removeChilds(className) {
      submit.disabled = true;
      const container = document.querySelector(className);
      Array.from(container.children).map((child) => {
        child.remove();
      });
    }
```
## Dynamische aria-labels
Dynamische aria-labels gemaakt om UX te verbeteren:
- Variant 1:
```
            const legend = document.querySelector(".legend-date");
            if (daysArray.length == 1) {
              legend.setAttribute(
                "aria-label",
                `Op welke datum wil je komen? Kies uit ${daysArray.length} beschikbare optie`
              );
            } else {
              legend.setAttribute(
                "aria-label",
                `Op welke datum wil je komen? Kies uit ${daysArray.length} beschikbare opties met de pijltjes toetsen. `
              );
            } 
```
- Variant 2:
```
                if (startMorning.length == 0 || startMidday.length == 0) {
                  const legend = document.querySelector(".legend-day-period");
                  legend.setAttribute(
                    "aria-label",
                    `Wanneer op de dag wil je komen? Kies uit 1 beschikbare optie`
                  );
                } else {
                  legend.setAttribute(
                    "aria-label",
                    `Wanneer op de dag wil je komen? Kies uit 2 beschikbare opties.`
                  );
                }
```
## Error handler
De gebruiker informeren over zijn status
```
    function expoError() {
      validationError.classList.remove("hidden");
      validationError.textContent =
        "Er is geen rondleiding beschikbaar voor uw groepsgrootte";
      validationError.scrollIntoView();
    }
```

## Feedback geven
Dynamisch de prijs updaten om de gebruiker te informeren over zijn bestelling
```
 totalPriceContainer.value = `Totale prijs: €${parseFloat(totalPrice / 100).toFixed(2)}`
```