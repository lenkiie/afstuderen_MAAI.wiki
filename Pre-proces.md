Het uiteindelijke gedetecteerde display moet door een pre-proces pipeline, zodat de cijfers er uit gesegmenteerd kunnen worden. Het is belangrijk dat dit zo goed mogelijk gebeurd, zodat de contouren van de cijfers er uit gehaald kunnen worden voor een eventuele reconstructie met een GNN. De volgende stappen worden hieronder besproken met de bijbehorende beargumentatie. Om de resultaten visueel te maken wordt er gebruik gemaakt van vier voorbeeld afbeeldingen. Twee foto's zijn van een meter van Tata Steel. De andere foto's komen uit de aanvullende datasets. De foto's zijn geselecteerd op diverse omstandigheden. 

1. ![image](https://github.com/user-attachments/assets/255beb92-380d-4931-8c1d-8222200cdf11)\n
Donkere belichting
2. ![image](https://github.com/user-attachments/assets/da0d477b-2aae-43cf-b464-a3e1b23204de)\n
'100x' boven de meter staan.
3. ![image](https://github.com/user-attachments/assets/e18a60ed-8cff-4d50-996a-64bfa6e62152)\n
Grote rotatie en schaduw.
4. ![image](https://github.com/user-attachments/assets/057fd905-6d80-4840-acec-d1f4ccc05ba6)\n
Veel witte vlekken en zelf een zwarte plek op een cijfer te plakken om donkere vlek te simuleren.

## 1) Detectie display croppen
Het Yolo model geeft alleen een bounding box om het display op de volledig foto. Om verder te werken moet het display hieruit gecropt worden. 

### Resultaten 
1. ![image](https://github.com/user-attachments/assets/532fcc05-9af1-4399-a34a-91fef2b3c3d4)
2. ![image](https://github.com/user-attachments/assets/4e45fdc3-1952-4797-ad9f-d98dae79cf19)
3. ![image](https://github.com/user-attachments/assets/5e4d16cd-cc31-4e5b-9379-8f124951a02d)
4. ![image](https://github.com/user-attachments/assets/a2dc002a-eed5-4fa6-b0f6-f0ac07c71388)





## 2) 


