Om het CNN-model te trainen op invoer die representatief is voor realistische omstandigheden in industriële omgevingen, is gebruikgemaakt van gerichte data-augmentatie. In plaats van `ImageDataGenerator`, dat vaak gebruikt wordt voor standaardaugmentatie, is in dit onderzoek gekozen voor de krachtigere Albumentations-bibliotheek. Deze biedt meer controle over complexe transformaties zoals perspectiefvervorming en elastische rek, wat beter aansluit bij de visuele vervormingen die optreden in praktijksituaties.

Deze augmentaties zijn niet specifiek bedoeld als regularisatietechniek om overfitting tegen te gaan, maar worden bewust ingezet om natuurlijke variaties in de dataset op te nemen. Denk hierbij aan rotatie, shifting, zoom, shear en vervorming, allemaal variaties die voortkomen uit camerahoeken, verschillen in metertypen, of fysieke eigenschappen van het display. 

In tegenstelling tot de gebruikelijke inzet van augmentatie als methode om overfitting te verminderen, wordt het hier toegepast om het model te confronteren met realistische verstoringen. Het doel is om het model te trainen op invoer die overeenkomt met wat het daadwerkelijk zal tegenkomen in industriële omgevingen. Hierdoor ontwikkelt het CNN een grotere robuustheid en blijft het accuraat onder minder ideale omstandigheden.

## Visualisatie van individuele transformaties
Om het effect van de verschillende augmentatietechnieken inzichtelijk te maken, zijn vijf willekeurige cijfers geselecteerd uit de dataset. Op elk van deze cijfers is afzonderlijk één specifieke augmentatie toegepast. De transformatieparameters zijn daarbij telkens willekeurig gekozen binnen het ingestelde bereik, zodat zichtbaar wordt hoe elk type vervorming het cijfer beïnvloedt.

![image](https://github.com/user-attachments/assets/ce898f9d-d083-49c7-8d94-95592e2347a7)
![image](https://github.com/user-attachments/assets/74624b13-5558-4bb5-a80a-1e2b131099e5)


## Combinatie van transformaties
Daarnaast is een aanvullend experiment uitgevoerd met combinaties van augmentaties. Twintig willekeurige cijfers zijn hierbij meerdere keren geaugmenteerd met verschillende transformaties die gelijktijdig toegepast worden. Zo ontstaat een variatie die sterk lijkt op de onvoorspelbare omstandigheden waarin meters in de praktijk worden afgelezen, zoals variërende camerahoeken, scheve montage of displayvervorming.
![image](https://github.com/user-attachments/assets/d4a578ef-ff8c-4980-88d1-60b6146af43b)
![image](https://github.com/user-attachments/assets/7c1bd2c7-d214-4738-8d2e-bf6ec1306a35)
![image](https://github.com/user-attachments/assets/07be65f0-941e-4af4-bee4-ebf7089e9266)
![image](https://github.com/user-attachments/assets/98a843a2-25d9-469e-bc30-4d5e968a0554)



In de augmentatiepipeline worden A.Perspective en A.ElasticTransform gecombineerd via A.OneOf(..., p=0.5), zodat bij elke afbeelding met 50% kans slechts één van deze vervormingen wordt toegepast. Deze keuze voorkomt dat beide vervormingen tegelijk optreden, wat zou kunnen leiden tot onnatuurlijke of te extreme vervormingen van het cijfer. A.Perspective simuleert vervorming door projectie op een cilindrisch oppervlak (zoals bij een draaiende meterrol), terwijl A.ElasticTransform lokale onregelmatigheden nabootst die ontstaan door displaykromming of fouten in binaire segmentatie. Door deze technieken af te wisselen, blijft de augmentatie realistisch en sluit deze beter aan bij variatie in industriële omstandigheden.











