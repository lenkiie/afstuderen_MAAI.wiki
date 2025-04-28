Voor het trainen van het GNN-model is gekozen voor een andere augmentatiestrategie dan voor het CNN-model. Waar bij het CNN de augmentaties gericht zijn op het simuleren van realistische cijfers met af en toe lichte verstoringen, heeft de augmentatie voor het GNN een ander doel: het creëren van licht gevarieerde maar visueel nette en leesbare targets.

De targets voor het GNN zijn bedoeld als referentiebeelden die representatief zijn voor werkelijke omstandigheden, waarin cijfers door kleine afwijkingen zoals lichte rotatie, verschuiving of perspectiefvervorming niet perfect gecentreerd of recht kunnen staan. Echter, in tegenstelling tot de zwaar beschadigde inputbeelden voor het GNN, mogen de targets geen vervuilingen, ruis of structurele beschadigingen bevatten.

Door deze lichte variatie toe te staan in de targets, leert het GNN niet om cijfers te reconstrueren naar een onnatuurlijk laboratorium-perfect beeld, maar naar een realistische, herkenbare representatie zoals deze in de industrie wordt afgelezen. Er zijn daarom uitsluitend subtiele augmentaties gebruikt. De gekozen augmentaties zijn gericht op het nabootsen van natuurlijke variaties, zonder de structuur van het cijfer te beschadigen of te verstoren.

Om deze reconstructietaak te ondersteunen, zijn de augmentatieparameters strikter afgesteld:
- Shift beperkt tot 5% van de beeldgrootte: 
In industriële beelden zijn kleine verschuivingen normaal, bijvoorbeeld doordat de camera niet exact gecentreerd is. Echter, bij targets voor reconstructie is het belangrijk dat cijfers grotendeels gecentreerd blijven. Te grote shifts zouden ertoe leiden dat cijfers tegen de randen komen of deels buiten beeld vallen, wat de reconstructietaak lastiger kan maken.
- Schaalvariatie beperkt tot 95–105%:
In echte metingen ontstaan minimale schaalverschillen, bijvoorbeeld door wisselende afstanden tot de camera. Een smal schaalbereik zorgt ervoor dat de relatieve proporties van de cijfers behouden blijven, zonder onnatuurlijke verkleiningen of vergrotingen die reconstructie zouden compliceren.
- Shear beperkt tot ±5 graden:
Lichte shear-effecten kunnen realistische zijn, bijvoorbeeld bij scheve montage van meters. Echter, sterkere shear vervormt de cijfers zodanig dat de herkenbare structuur verloren kan gaan, waardoor reconstructie onnauwkeuriger wordt.
- Geen ElasticTransform toegepast:
Hoewel ElasticTransform geschikt is om realistische vervormingen te simuleren voor CNN-training, veroorzaakt het zeer lokale en grillige vervormingen. Targets voor reconstructie moeten een duidelijke en voorspelbare structuur behouden. Daarom is ElasticTransform volledig uitgesloten uit de augmentatiepipeline voor GNN-targets.
- Geen rafelruis langs randen toegepast:
het toevoegen van rafel ruis langs de randen is ook uitgesloten bij de targets voor het GNN. Hoewel deze methode realistische randonregelmatigheden kan nabootsen, zou het toevoegen van zulk rafelruis de scherpte van de cijfercontouren verminderen. Dit kan het reconstructiedoel verstoren en de training van het GNN moeilijker maken. Omdat een duidelijke en scherpe rand belangrijk is voor een consistente en betrouwbare reconstructietaak, is ervoor gekozen om deze vorm van augmentatie niet toe te passen op de targets.


Door deze bewuste beperking van augmentatiewaardes blijven de targets visueel betrouwbaar en goed interpreteerbaar. De targets zijn hiermee doelgericht iets ‘perfecter’ dan de inputbeelden van het CNN, zodat het GNN een duidelijk en consistent leerdoel heeft. 

![image](https://github.com/user-attachments/assets/ad233858-0aa2-4aad-a96e-9ef702b87b43)

20 willekeurige gegenereerde targets:
![image](https://github.com/user-attachments/assets/5831dc77-ef67-439f-8579-b39fbdfba5ee)
![image](https://github.com/user-attachments/assets/712b733b-1802-4fd8-b9d5-f17e24311cbc)
![image](https://github.com/user-attachments/assets/6d7a2d33-1ca5-490b-9bd4-324ac08be940)
![image](https://github.com/user-attachments/assets/5bb97a71-3962-49be-81c5-e66ed4c4cd26)



