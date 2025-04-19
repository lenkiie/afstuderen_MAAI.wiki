Het uiteindelijke gedetecteerde display moet door een pre-proces pipeline, zodat de cijfers er uit gesegmenteerd kunnen worden. Het is belangrijk dat dit zo goed mogelijk gebeurd, zodat de contouren van de cijfers er uit gehaald kunnen worden voor een eventuele reconstructie met een GNN. De volgende stappen worden hieronder besproken met de bijbehorende beargumentatie. Om de resultaten visueel te maken wordt er gebruik gemaakt van vier voorbeeld afbeeldingen. Twee foto's zijn van een meter van Tata Steel. De andere foto's komen uit de aanvullende datasets. De foto's zijn geselecteerd op diverse omstandigheden. 

1. Donkere belichting.

![image](https://github.com/user-attachments/assets/255beb92-380d-4931-8c1d-8222200cdf11)

2. '100x' boven de meter staan.

![image](https://github.com/user-attachments/assets/da0d477b-2aae-43cf-b464-a3e1b23204de)

3. Grote rotatie en schaduw.

![image](https://github.com/user-attachments/assets/e18a60ed-8cff-4d50-996a-64bfa6e62152)

4. Veel witte vlekken en zelf een zwarte plek op een cijfer te plakken om donkere vlek te simuleren.

![image](https://github.com/user-attachments/assets/057fd905-6d80-4840-acec-d1f4ccc05ba6)


## 1) Detectie display croppen
Het Yolo model geeft alleen een bounding box om het display op de volledig foto. Om verder te werken moet het display hieruit gecropt worden. 

### Resultaten 
1. ![image](https://github.com/user-attachments/assets/532fcc05-9af1-4399-a34a-91fef2b3c3d4)
2. ![image](https://github.com/user-attachments/assets/4e45fdc3-1952-4797-ad9f-d98dae79cf19)
3. ![image](https://github.com/user-attachments/assets/5e4d16cd-cc31-4e5b-9379-8f124951a02d)
4. ![image](https://github.com/user-attachments/assets/a2dc002a-eed5-4fa6-b0f6-f0ac07c71388)

## 2) Rotatie
Zoals te zien in afbeelding 1 en 3 zijn de displays erg gedraaid. dit wordt gecorrigeerd. Eerst worden met Canny edge detection de randen in het beeld gedetecteerd. Daarna wordt met de Hough Line Transform gezocht naar rechte lijnen. Van de gevonden lijnen worden alleen de bijna horizontale lijnen (rond 90 graden) gebruikt om de rotatiehoek te schatten. De gemiddelde afwijking van de 'bijna' horizontale lijnen ten opzichte van 90 graden wordt gebruikt als rotatiehoek. Met deze hoek wordt het beeld vervolgens gedraaid met een affine transformatie, zodat het display wordt rechtgezet.

### Resultaten
1. ![image](https://github.com/user-attachments/assets/8413a37a-c549-4827-9d4a-225c3ba30848)
2. ![image](https://github.com/user-attachments/assets/36383ce1-c699-4a47-91d5-2eb5ba358dd7)
3. ![image](https://github.com/user-attachments/assets/05373e32-bfe2-481d-9e46-adaa78700ff3)
4. ![image](https://github.com/user-attachments/assets/54238989-95c0-4ecc-9e63-28332048e003)


## 3) Grijswaarde
Voor het toepassen van CLAHE (Contrast Limited Adaptive Histogram Equalization) in de volgende stap, wordt de afbeelding eerst omgezet naar grijswaarden. CLAHE werkt namelijk alleen op één kanaal en is bedoeld om lokaal contrast in zwart-witbeelden te verbeteren. 

### Resultaten
1. ![image](https://github.com/user-attachments/assets/07f1dda6-d1dd-4007-8512-28ff8d837fc2)
2. ![image](https://github.com/user-attachments/assets/9c62de72-f20d-4628-b419-2b318251f1d0)
3. ![image](https://github.com/user-attachments/assets/e90315b7-25d3-4ddd-8e19-6ca802ef0204)
4. ![image](https://github.com/user-attachments/assets/2caec25d-4d83-49f1-8aba-935178faf242)


## 4) CLAHE 
In deze stap wordt CLAHE toegepast om het contrast van de grijswaardenafbeelding te verbeteren. clipLimit=3.0 de maximale versterking van het contrast beperkt om oververzadiging van lichte of donkere gebieden te voorkomen. tileGridSize=(8,8) betekent dat de afbeelding wordt opgedeeld in een raster van 8 bij 8 blokken. In elk blok wordt afzonderlijk histogram equalization toegepast, waardoor het contrast lokaal wordt aangepast.

### Resultaten
1. ![image](https://github.com/user-attachments/assets/6cd25fe7-cdcb-4447-a0ae-da76cbd7096c)
2. ![image](https://github.com/user-attachments/assets/3d1f576b-e08a-457d-b622-a761671ff128)
3. ![image](https://github.com/user-attachments/assets/bedf2cf5-d8c3-4989-bba7-48c1b63c4686)
4. ![image](https://github.com/user-attachments/assets/a68bb7f2-e3b7-4389-80c0-5ea3cee500ea)


## 5) Bijsnijden
De functie smart_trim wordt toegepast vóór de binarisatie om storende witte randen rond de afbeelding te verwijderen. Zulke randen kunnen bij het binariseren als belangrijke structuren worden geselecteerd, wat leidt tot fouten of extra ruis in de uiteindelijke verwerking. De functie smart_trim verwijdert deze witte randen:
1. Met de threshold-waarde (bijv. 100) worden pixels als "wit" beschouwd als hun intensiteit daarboven ligt.
2. De buitenste rijen en kolommen worden geanalyseerd tot een maximumafstand (max_trim).
3. Als het aantal witte pixels in een rand groter is dan de ingestelde white_ratio, wordt die rand als wit gezien en dus verwijderd.
4. Met een lookahead-controle wordt gekeken of de witheid doorloop. Dit is gedaan vanuit afbeelding 4. De zwarte pijl zorgde er voor dat de trim stopte, terwijl een paar pixel rijen verder de 'witheid' weer door ging. Daarom kijkt de functie vooruit om dit soort situaties te voorkomen.

### Resultaten
1. ![image](https://github.com/user-attachments/assets/c2ad0166-0e17-4ab7-8adf-39c3d7281120)
2. ![image](https://github.com/user-attachments/assets/5dac2e0b-5123-43e3-a5f1-558929c12f15)
3. ![image](https://github.com/user-attachments/assets/e81ef82a-0276-46d9-8174-6f2475cd4df6)
4. ![image](https://github.com/user-attachments/assets/e48059b4-5504-4148-921d-360b22175c23)


## 6) Normaliseren
Door de hoogte te normaliseren, krijgen alle afbeeldingen consistente afmetingen. Dit maakt de verdere verwerking uniform en voorkomt dat schaalverschillen invloed hebben op drempelwaardes bij de binarisatie.

### Resultaten
1. ![image](https://github.com/user-attachments/assets/1e02bfe3-fb52-4cab-be10-6a215d20be1f)
2. ![image](https://github.com/user-attachments/assets/b5cd95e7-3508-4000-88de-796a7930f6d7)
3. ![image](https://github.com/user-attachments/assets/5c704c82-142e-4cbb-ac31-ed14e03d999d)
4. ![image](https://github.com/user-attachments/assets/7963f100-8eee-4e3b-8ef6-d90d5ebceac7)








