Om het CNN-model te trainen op invoer die representatief is voor realistische omstandigheden in industriële omgevingen, is gebruikgemaakt van gerichte data-augmentatie. In plaats van `ImageDataGenerator`, dat vaak gebruikt wordt voor standaardaugmentatie, is in dit onderzoek gekozen voor de krachtigere Albumentations-bibliotheek. Deze biedt meer controle over complexe transformaties zoals perspectiefvervorming en elastische rek, wat beter aansluit bij de visuele vervormingen die optreden in praktijksituaties.

Deze augmentaties zijn niet specifiek bedoeld als regularisatietechniek om overfitting tegen te gaan, maar worden bewust ingezet om natuurlijke variaties in de dataset op te nemen. Denk hierbij aan rotatie, shifting, zoom, shear en vervorming, allemaal variaties die voortkomen uit camerahoeken, verschillen in metertypen, of fysieke eigenschappen van het display. 

In tegenstelling tot de gebruikelijke inzet van augmentatie als methode om overfitting te verminderen, wordt het hier toegepast om het model te confronteren met realistische verstoringen. Het doel is om het model te trainen op invoer die overeenkomt met wat het daadwerkelijk zal tegenkomen in industriële omgevingen. Hierdoor ontwikkelt het CNN een grotere robuustheid en blijft het accuraat onder minder ideale omstandigheden.

## Visualisatie van individuele transformaties
Om het effect van de verschillende augmentatietechnieken inzichtelijk te maken, zijn vijf willekeurige cijfers geselecteerd uit de dataset. Op elk van deze cijfers is afzonderlijk één specifieke augmentatie toegepast. De transformatieparameters zijn daarbij telkens willekeurig gekozen binnen het ingestelde bereik, zodat zichtbaar wordt hoe elk type vervorming het cijfer beïnvloedt.

![image](https://github.com/user-attachments/assets/b1aab829-30bc-4560-b78c-df4bcc671dcd)
![image](https://github.com/user-attachments/assets/3010fdd9-08ec-4b80-9817-c0d8fb5c120a)


## Combinatie van transformaties
Daarnaast is een aanvullend experiment uitgevoerd met combinaties van augmentaties. Twintig willekeurige cijfers zijn hierbij meerdere keren geaugmenteerd met verschillende transformaties die gelijktijdig toegepast worden. Zo ontstaat een variatie die sterk lijkt op de onvoorspelbare omstandigheden waarin meters in de praktijk worden afgelezen, zoals variërende camerahoeken, scheve montage of displayvervorming.
![image](https://github.com/user-attachments/assets/72751018-a22c-4e1d-87b7-615e06543cda)
![image](https://github.com/user-attachments/assets/8a20de9e-6665-4e1e-90af-3e804bb5aff2)
![image](https://github.com/user-attachments/assets/86f5733f-e36b-4a8d-a671-64ab52c75401)
![image](https://github.com/user-attachments/assets/34f0d451-8de7-41e6-bdce-d49bab888c5c)


In de augmentatiepipeline worden A.Perspective en A.ElasticTransform gecombineerd via A.OneOf(..., p=0.5), zodat bij elke afbeelding met 50% kans slechts één van deze vervormingen wordt toegepast. Deze keuze voorkomt dat beide vervormingen tegelijk optreden, wat zou kunnen leiden tot onnatuurlijke of te extreme vervormingen van het cijfer. A.Perspective simuleert vervorming door projectie op een cilindrisch oppervlak (zoals bij een draaiende meterrol), terwijl A.ElasticTransform lokale onregelmatigheden nabootst die ontstaan door displaykromming of fouten in binaire segmentatie. Door deze technieken af te wisselen, blijft de augmentatie realistisch en sluit deze beter aan bij variatie in industriële omstandigheden.











