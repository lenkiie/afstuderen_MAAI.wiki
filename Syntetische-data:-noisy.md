Om het CNN-model te trainen op invoer die representatief is voor realistische omstandigheden in industriële omgevingen, is er gebruikgemaakt van gerichte data-augmentatie. Deze vorm van augmentatie is niet specifiek bedoeld als regularisatietechniek, maar om de dataset uit te breiden met natuurlijke variaties zoals die in de praktijk voorkomen. Voorbeelden hiervan zijn rotatie, verschuiving, zoom en shear-vervorming, dit zijn allemaal veelvoorkomende afwijkingen veroorzaakt door variërende camerahoeken, verschil in meters.

In tegenstelling tot gebruikelijke toepassingen van augmentatie die vaak gericht zijn op het tegengaan van overfitting, wordt augmentatie in dit onderzoek ingezet als methode om realistische verstoringen te simuleren. Het doel is om het model te trainen op input die sterk lijkt op de variatie die het in de praktijk zal tegenkomen. Hierdoor ontwikkelt het CNN een grotere robuustheid en blijft het accuraat functioneren, ook onder minder ideale omstandigheden.

## Visualisatie van individuele transformaties

Om inzicht te krijgen in het effect van de afzonderlijke augmentatietechnieken, zijn vijf willekeurige cijfers geselecteerd uit de dataset. Op elk van deze cijfers is één specifieke augmentatie toegepast, waarbij de exacte parameters willekeurig binnen het opgegeven bereik zijn gekozen. Dit toont hoe elke augmentatie het cijfer beïnvloedt.



![image](https://github.com/user-attachments/assets/9f1a4728-7fba-4d43-b735-5a727604c024)
![image](https://github.com/user-attachments/assets/45161919-bdd0-4593-b4b9-5b714eafe258)

## Combinatie van transformaties
Daarnaast is er een aanvullend experiment uitgevoerd waarin twintig willekeurige cijfers uit de dataset herhaaldelijk zijn geaugmenteerd met een combinatie van verschillende transformaties. Omdat `ImageDataGenerator` bij iedere oproep nieuwe parameters kiest binnen vooraf ingestelde bereik, ontstaat er per afbeelding steeds een unieke combinatie van verstoringen. Dit simuleert realistische variatie zoals die voorkomt in industriële toepassingen.

![image](https://github.com/user-attachments/assets/dc9682dc-eb85-480f-8d34-cd4d7272b487)
![image](https://github.com/user-attachments/assets/1da3411f-57ab-4b9c-80a4-08c4f65a73f2)
![image](https://github.com/user-attachments/assets/063c5098-f692-4f15-b4b9-541e0b9a62d4)
![image](https://github.com/user-attachments/assets/cda3b126-d7fe-407f-abcb-eee13b7c2858)
