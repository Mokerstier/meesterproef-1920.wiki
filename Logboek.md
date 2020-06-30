# Toegankelijke Ticket-flow Rijksmuseum
[TicketFlow Rijksmuseum](https://user-images.githubusercontent.com/33430655/84995585-79f5bc80-b14c-11ea-849b-a1d1b169dc70.gif)

## Inleiding
## Inhoudsopgave:
 1. Week 1
  1.1 Code review - Laurens
  1.2 Design review - Vasilis
 2. Week 2
  2.1 Code review - Joost
  2.2 Design review - Koop
 3. Week 3
  3.1 Code review - Laurens
  3.2 Design review -  Koop
  3.3 Testen Hannes 
  3.4 Testen Roger
 4. Week 4
  4.1 Testen Jesse
 5. Week 5

## Week 1
Schetsen, brainstormen over flows en bouwen bouwen bouwen. Data parsen, beschikbaarheden tonen.

#### 1.1 Code review - Laurens
Eerste review met Laurens ging meer over de aanpak van het project. Ik legde hem uit hoe ik dit project wou gaan managen met github etc. we hebben hierover een beetje gespard.

#### 1.2 Design review - Vasilis
Optimaliseren van de user experience, (animaties, page transitions onder water fetch)?
Ik legde uit dat we bezig waren om het oorspronkelijke idee na te maken en dan proberen het stukje voor stukje probeerde te verbeteren. We wilde eerst een basis hebben met een goede structuur op de server. Vasilis inspireerde ons om wat te gaan schetsen en tijdens het bouwen die ideen te verwerken.

## Week 2
Nog meer bouwen want we willen zo snel mogelijk testen.
Begonnen aan de local storage de eerste 2 stappen worden nu al opgeslagen.

Eerste demo voor Q42 ging goed ze waren onder de indruk hoever we al waren ook wat betreft de data.

#### 2.1 Code review - Joost
Spaghetti code bij de ticketsamenstelling (data filteren) op de client?
Joost adviseerde me om te gaan kijken naar functional programming. En Mohamad hierbij te betrekken.

#### 2.2 Design review - Koop
Hoe kunnen we de date-picker optimaliseren als de client JS niet beschikbaar is (er zijn al wat ideen maar nog geen concrete oplossing)?
Ik legde hem uit dat ik we hadden nagedacht over de date-picker en dat alles met javascript gebeurt. We hebben het over de ideen gehad en besloten om dan maar iets meer opties te presenteren.

#### 2.3 Demo voor Q42
Voor de tweede demo van Q42 hadden we alweer behoorlijk wat om te laten zien. Er waren geen tables meer ingezet in de order straat we hadden een duidelijk beeld van hoe de flow eruit kwam te zien. En waren ook een behoorlijk eind met de datum-picker. We kregen goede feedback op onze buttons, lay-out en een kritische noot bij het presenteren van de beschikbare tijden.

## Week 3
- Local-storage functionaliteit afgeschreven.
- Prioriteiten aan issue's geven
#### 3.1 Code review - Laurens
Hoe kunnen we buttons "onzichtbaar" maken voor screen-readers?
Laurens zei dat hij het heel interessant vond dat we dingen wouden verbergen om de visueel beperkte gebruiker te ontlasten, maar hij had er zelf helemaal geen ervaring mee. Hijzelf kwam niet verder dan aria-hidden maar dat was niet wat we wilden. Ik legde hem uit dat ik misschien wel gewoon een div wou gaan inzetten en een beetje anti semantiek te doen. Die visueel beperkte had die button toch niet nodig?

#### 3.2 Design review -  Koop
Hoe kunnen we door micro interacties de user delight verbeteren?
Het gesprekje dat we hadden resulteerde in het creëren van deze [schets](https://user-images.githubusercontent.com/33430655/86132312-0017e880-bae7-11ea-9fc8-ce5a74ef4150.jpeg). Het idee was duidelijk, het zou een meer horizontale lay-out moeten worden met wat subtiele animaties als overgang.

#### 3.3 Testen Hannes 
[Resultaten van de test met Hannes](https://github.com/Mokerstier/meesterproef-1920/wiki/Test-resultaten#notities-test-1-hannes-walraven-10-06-20)
#### 3.4 Testen Roger
[Resultaten van testen met Roger](https://github.com/Mokerstier/meesterproef-1920/wiki/Test-resultaten#notities-test-1-roger-ravelli-11-06-20)

##### 3.5 Demo voor Q42
We hadden onze test resultaten van onze eerste twee test alweer verwerkt in ons design en konden met trots ons nieuwe prototype laten zien. Q42 reageerde enthousiast op onze bevindingen.
## Week 4
- Vooral gewerkt aan het optimaliseren van aria-labels en wanneer wat voorgelezen moet worden met aria-live etc.
- De flow zoveel mogelijk klaar maken voor de laatste test met Jesse.
- Issues op lossen.
- :bug: Kleine bugfixjes
- Prioriteiten aan issue's geven
## Week 5
- Laatste issue's oplossen 
- Samen werken aan de presentaties
