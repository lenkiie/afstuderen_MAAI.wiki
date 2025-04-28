In plaats van te starten met echte meetbeelden, is ervoor gekozen om een synthetische dataset van cijfers te genereren. Dit is gedaan omdat:
- Controle: Door de data zelf te genereren, kan de volledige visuele presentatie van een cijfer worden gecontroleerd: lettertype, grootte, positie, achtergrond en ruis kunnen afzonderlijk aangepast worden. Dit maakt het mogelijk om modellen eerst te trainen in een gecontroleerde omgeving met voorspelbare input, voordat ze worden blootgesteld aan complexe, echte data.
- Efficiëntie: Het handmatig uitzoeken en van honderden meterbeelden en opdelen in schoon en vies is zeer tijdrovend. Met synthetische data is dit eenvoudig te doen, waardoor een grootschalige trainingsset kan worden opgebouwd.
- Gerichte simulatie van storingen: In realistische meetomgevingen komt vervuiling voor in de vorm van vlekken, reflecties, slijtage, occlusies en ruis. Door synthetisch specifieke verstoringen toe te voegen, kan het model gericht getraind worden op deze scenario’s, zonder dat er daadwerkelijk zulke beelden verzameld hoeven te worden. Ook kunnen deze per 'storing' eenvoudig worden opgedeeld en hoeft dit niet handmatig uitgezocht te worden.


## Categorieën in de dataset
### Schone variant (clean) als startpunt:
De dataset begint met synthetisch gegenereerde, perfect schone cijfers. Deze cijfers zijn volledig zichtbaar, scherp en gecentreerd, en zijn opgebouwd uit verschillende fonts die lijken op cijfers van verschillende meters. Deze beelden zelf worden echter niet direct als trainingsdata gebruikt, maar dienen als basis voor verdere augmentatie.

### Licht vervuilde variant (noisy) via data augmentatie:
Op basis van de schone cijfers worden lichte, realistische vervormingen toegevoegd. Denk hierbij aan kleine rotaties, beperkte verschuivingen, lichte perspectiefvervormingen en subtiele contrastvariaties.
Gebruik:
- CNN: De schone cijfers krijgen augmentaties ( om realistische variatie na te bootsen tijdens training. Dit gebeurt live tijdens het trainen.
- GNN: Targets zijn gebaseerd op lichte augmentaties (lichte rotaties, lichte perspectief, kleine shifts),
maar geen zware vervormingen zoals elastic transform of zware ruis, om er voor te zorgen dat het target wel compleet en realistisch is en niet te veel vervormd is. 

In praktijksituaties komt het zelden voor dat cijfers perfect zijn. Reflectie, vuil, beweging of compressie kunnen voor kleine afwijkingen zorgen. Door augmentaties toe te passen tijdens training, leert het CNN invariantie ontwikkelen voor dit soort visuele verstoringen, zonder dat daarvoor aparte datasets hoeven te worden aangemaakt. De targets moeten ook realistisch blijven en niet als doel hebben laboratorium perfecte cijfers te genereren.

### Zwaar vervuilde variant (damaged):
Hierbij zijn delen van het cijfer verwijderd, bedekt of aangevuld met clusters witte pixels, waardoor het cijfer deels onherkenbaar is geworden. Denk aan afgebroken lijnen, overstraling of vervaging door vuil of schade.
Gebruik:
- GNN: Deze beelden worden gebruikt als input voor het reconstructiemodel. Het doel is om op basis van het patroon dat nog over is, het oorspronkelijke cijferbeeld terug te reconstrueren.

Deze cijfers zijn expres te zwaar vervuild voor het CNN, zodat ze het classificatiemodel niet verwarren. In plaats daarvan worden ze uitsluitend gebruikt om het GNN-model te trainen op reconstructies: het reconstrueren van contouren, het aanvullen van ontbrekende delen en het onderdrukken van ruis. Hierdoor leert het GNN om twijfelgevallen op te lossen die buiten het bereik vallen van het CNN.


***

Hoewel het technisch mogelijk is om het CNN ook te trainen op zwaar vervuilde beelden (dezelfde input als voor het GNN-model), is hier bewust niet voor gekozen. Zwaar vervuilde cijfers zijn vaak dermate incompleet of misvormd dat ze visueel onbegrijpelijk/dubbelzinnig worden, bijvoorbeeld doordat alleen een deel van een "3" zichtbaar is, wat ook lijkt op een "5" of "8". Het trainen van het CNN op zulke beelden zou kunnen leiden tot verwarring en onnauwkeurige classificatie, doordat het model leert op basis van onvolledige of misleidende patronen.

Bovendien is het CNN ontworpen als een snelle en efficiënte classifier die onder normale of licht verstoorde omstandigheden direct een betrouwbare voorspelling moet kunnen doen. Wanneer de verstoring te ernstig is, zakt de zekerheid van de classificatie, en komt het GNN-model in aan bod als  reconstructiemodel. Door het CNN te trainen op herkenbare input en het GNN op onherkenbare input, ontstaat een duidelijke scheiding tussen beide modellen. Hierdoor blijft het systeem enerzijds snel en licht (via het CNN), en anderzijds robuust bij fouten of twijfelgevallen (via het GNN).