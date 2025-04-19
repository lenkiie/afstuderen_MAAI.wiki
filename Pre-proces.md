Het uiteindelijke gedetecteerde display moet door een pre-proces pipeline, zodat de cijfers er uit gesegmenteerd kunnen worden. Het is belangrijk dat dit zo goed mogelijk gebeurd, zodat de contouren van de cijfers er uit gehaald kunnen worden voor een eventuele reconstructie met een GNN. De volgende stappen worden hieronder besproken met de bijbehorende beargumentatie. Om de resultaten visueel te maken wordt er gebruik gemaakt van drie voorbeeld afbeeldingen. Twee foto's zijn van een meter van Tata Steel. De andere foto komt uit de UFPR-AMR dataset. Dit is een meter met veel witte vlekken op het display. Ook is er schaduw toegevoegd en een zwarte vlek. Met deze foto is er duidlijk te zien hoe de pre-processing omgaat met drie belangrijke complexe situaties.

![image](https://github.com/user-attachments/assets/0ce203f5-439a-4d52-8e7b-ba86f84dcf10)
![image](https://github.com/user-attachments/assets/b1f4e82b-18af-4a20-987d-e84e2e35bd8a)
![image](https://github.com/user-attachments/assets/e681943c-085d-4086-bd69-75c9402ed678)

1. Detectie display croppen
Het Yolo model geeft alleen een bounding box om het display op de volledig foto. Om verder te werken moet het display hieruit gecropt worden. 

## Resultaten 
1. ![image](https://github.com/user-attachments/assets/e0c2011c-d528-455f-a792-2d77b396f94b)
2. ![image](https://github.com/user-attachments/assets/bd6e0150-ff5b-4617-9b20-72cf8c771059)
