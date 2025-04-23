Voor het noisy gedeelte van de dataset wordt data-augmentatie toegepast op de foto's om de robuustheid van het CNN-model te vergroten en overfitting te voorkomen. Hierbij worden transformaties zoals rotatie, zoom, shifting en shear-vervorming toegepast. Deze aanpassingen komen overeen met realistische situaties. Door zulke natuurlijke situaties te simuleren in de trainingsdata leert het model om stabielere en betrouwbaardere voorspellingen te doen onder wisselende inputcondities. 

Om een beter beeld te krijgen van het effect van de verschillende augmentaties, zijn vijf willekeurige cijfers uit de dataset geselecteerd. Op deze cijfers zijn alle augmentaties afzonderlijk toegepast. Bij het gebruik van `ImageDataGenerator` worden de exacte instellingen, zoals de rotatiehoek of zoomfactor willekeurig gekozen binnen het opgegeven bereik. Hierdoor ontstaan er per afbeelding steeds andere variatie.

![image](https://github.com/user-attachments/assets/9f1a4728-7fba-4d43-b735-5a727604c024)


![image](https://github.com/user-attachments/assets/d3394db7-6f1f-446f-a509-61ee48ca693e)

Om te laten zien hoe de verschillende augmentaties gezamenlijk invloed hebben op de invoer van het model, is er een experiment uitgevoerd waarbij willekeurig twintig voorbeeldcijfers worden gebruikt. De augmentaties worden per afbeelding willekeurig toegepast binnen opgegeven grenzen, wat betekent dat bij elke nieuwe generatie een unieke combinatie van vervormingen ontstaat. Hierdoor wordt het model tijdens training voorgesteld aan een brede variatie van mogelijke verstoringen die realistisch zijn voor industriële omstandigheden, zoals lichte rotatieafwijkingen, schaalverschillen tussen meters, perspectiefvervorming en imperfecte binarisatie.

![image](https://github.com/user-attachments/assets/dc9682dc-eb85-480f-8d34-cd4d7272b487)
![image](https://github.com/user-attachments/assets/1da3411f-57ab-4b9c-80a4-08c4f65a73f2)
![image](https://github.com/user-attachments/assets/063c5098-f692-4f15-b4b9-541e0b9a62d4)
![image](https://github.com/user-attachments/assets/cda3b126-d7fe-407f-abcb-eee13b7c2858)
