Het uiteindelijke gedetecteerde display moet door een pre-proces pipeline, zodat de cijfers er uit gesegmenteerd kunnen worden. Het is belangrijk dat dit zo goed mogelijk gebeurd, zodat de contouren van de cijfers er uit gehaald kunnen worden voor een eventuele reconstructie met een GNN. De volgende stappen worden hieronder besproken met de bijbehorende beargumentatie. Om de resultaten visueel te maken wordt er gebruik gemaakt van vier voorbeeld afbeeldingen. Twee foto's zijn van een meter van Tata Steel. De andere foto's komen uit de aanvullende datasets. De foto's zijn geselecteerd op diverse omstandigheden. 

1. Donkere belichting.

![image](https://github.com/user-attachments/assets/255beb92-380d-4931-8c1d-8222200cdf11)

2. '10x' boven de meter staan en vaag beeld.

![image](https://github.com/user-attachments/assets/13982287-82c5-42c6-abab-d6e5c5a355dc)

3. Grote rotatie en schaduw.

![image](https://github.com/user-attachments/assets/e18a60ed-8cff-4d50-996a-64bfa6e62152)

4. Veel witte vlekken en zelf een zwarte plek op een cijfer te plakken om donkere vlek te simuleren.

![image](https://github.com/user-attachments/assets/057fd905-6d80-4840-acec-d1f4ccc05ba6)


---

### 1. Detectie display croppen
Het Yolo model geeft alleen een bounding box om het display op de volledig foto. Om verder te werken moet het display hieruit gecropt worden. 

### Resultaten 
1. ![image](https://github.com/user-attachments/assets/532fcc05-9af1-4399-a34a-91fef2b3c3d4)
2. ![image](https://github.com/user-attachments/assets/f9e4a5d8-aa49-4ef7-889d-d24f336afcaf)
3. ![image](https://github.com/user-attachments/assets/5e4d16cd-cc31-4e5b-9379-8f124951a02d)
4. ![image](https://github.com/user-attachments/assets/a2dc002a-eed5-4fa6-b0f6-f0ac07c71388)

---

### 2. Rotatie
Zoals te zien in afbeelding 1 en 3 zijn de displays erg gedraaid. dit wordt gecorrigeerd. Eerst worden met Canny edge detection de randen in het beeld gedetecteerd. Daarna wordt met de Hough Line Transform gezocht naar rechte lijnen. Van de gevonden lijnen worden alleen de bijna horizontale lijnen (rond 90 graden) gebruikt om de rotatiehoek te schatten. De gemiddelde afwijking van de 'bijna' horizontale lijnen ten opzichte van 90 graden wordt gebruikt als rotatiehoek. Met deze hoek wordt het beeld vervolgens gedraaid met een affine transformatie, zodat het display wordt rechtgezet.

### Resultaten
1. ![image](https://github.com/user-attachments/assets/8413a37a-c549-4827-9d4a-225c3ba30848)
2. ![image](https://github.com/user-attachments/assets/5edbf07e-febc-4f5a-be68-16e5f82c4038)
3. ![image](https://github.com/user-attachments/assets/05373e32-bfe2-481d-9e46-adaa78700ff3)
4. ![image](https://github.com/user-attachments/assets/54238989-95c0-4ecc-9e63-28332048e003)

---

### 3. Grijswaarde
Voor het toepassen van CLAHE (Contrast Limited Adaptive Histogram Equalization) in de volgende stap, wordt de afbeelding eerst omgezet naar grijswaarden. CLAHE werkt namelijk alleen op één kanaal en is bedoeld om lokaal contrast in zwart-witbeelden te verbeteren. 

### Resultaten
1. ![image](https://github.com/user-attachments/assets/07f1dda6-d1dd-4007-8512-28ff8d837fc2)
2. ![image](https://github.com/user-attachments/assets/3701b1b2-ea82-4b76-af2f-9f2561d67f20)
3. ![image](https://github.com/user-attachments/assets/e90315b7-25d3-4ddd-8e19-6ca802ef0204)
4. ![image](https://github.com/user-attachments/assets/2caec25d-4d83-49f1-8aba-935178faf242)

---

### 4. CLAHE 
In deze stap wordt CLAHE toegepast om het contrast van de grijswaardenafbeelding te verbeteren. clipLimit=3.0 de maximale versterking van het contrast beperkt om oververzadiging van lichte of donkere gebieden te voorkomen. tileGridSize=(8,8) betekent dat de afbeelding wordt opgedeeld in een raster van 8 bij 8 blokken. In elk blok wordt afzonderlijk histogram equalization toegepast, waardoor het contrast lokaal wordt aangepast.

### Resultaten
1. ![image](https://github.com/user-attachments/assets/6cd25fe7-cdcb-4447-a0ae-da76cbd7096c)
2. ![image](https://github.com/user-attachments/assets/74ab6ff6-9418-4cbe-aec6-eefad4c13bc4)
3. ![image](https://github.com/user-attachments/assets/bedf2cf5-d8c3-4989-bba7-48c1b63c4686)
4. ![image](https://github.com/user-attachments/assets/a68bb7f2-e3b7-4389-80c0-5ea3cee500ea)

---

### 5. Bijsnijden
De functie smart_trim wordt toegepast vóór de binarisatie om storende witte randen rond de afbeelding te verwijderen. Zulke randen kunnen bij het binariseren als belangrijke structuren worden geselecteerd, wat leidt tot fouten of extra ruis in de uiteindelijke verwerking. De functie smart_trim verwijdert deze witte randen:
1. Met de threshold-waarde (bijv. 100) worden pixels als "wit" beschouwd als hun intensiteit daarboven ligt.
2. De buitenste rijen en kolommen worden geanalyseerd tot een maximumafstand (max_trim).
3. Als het aantal witte pixels in een rand groter is dan de ingestelde white_ratio, wordt die rand als wit gezien en dus verwijderd.
4. Met een lookahead-controle wordt gekeken of de witheid doorloop. Dit is gedaan vanuit afbeelding 4. De zwarte pijl zorgde er voor dat de trim stopte, terwijl een paar pixel rijen verder de 'witheid' weer door ging. Daarom kijkt de functie vooruit om dit soort situaties te voorkomen.

### Resultaten
1. ![image](https://github.com/user-attachments/assets/c2ad0166-0e17-4ab7-8adf-39c3d7281120)
2. ![image](https://github.com/user-attachments/assets/d2cd1121-8216-4f54-bdfa-fe55d37890fb)
3. ![image](https://github.com/user-attachments/assets/e81ef82a-0276-46d9-8174-6f2475cd4df6)
4. ![image](https://github.com/user-attachments/assets/e48059b4-5504-4148-921d-360b22175c23)

---

### 6. Normaliseren
Door de hoogte te normaliseren, krijgen alle afbeeldingen consistente afmetingen. Dit maakt de verdere verwerking uniform en voorkomt dat schaalverschillen invloed hebben op drempelwaardes bij de binarisatie.

### Resultaten
1. ![image](https://github.com/user-attachments/assets/1e02bfe3-fb52-4cab-be10-6a215d20be1f)
2. ![image](https://github.com/user-attachments/assets/cb317532-b350-45f8-a214-3ac99a392fa9)
3. ![image](https://github.com/user-attachments/assets/5c704c82-142e-4cbb-ac31-ed14e03d999d)
4. ![image](https://github.com/user-attachments/assets/7963f100-8eee-4e3b-8ef6-d90d5ebceac7)

---

### 7. Binarisatie 
Binarisatie wordt toegepast om de afbeelding te vereenvoudigen tot zwart-wit, waardoor de structuren duidelijker worden. Dit is belangrijk voor het segmenteren van contouren van cijfers. Er is gebruik gemaakt van een 2-staps binarisatiemethode gebaseerd op Sauvola's algoritme omdat deze robuust is voor beelden met veel ruis en laag contrast. Deze methode is besproken door Song et all. Deze aanpak vermindert over-segmentatie en behoudt de structuur en volledigheid van objecten, wat belangrijk is voor een correcte contourdetectie en verdere analyses. Daarnaast is de methode effectiever dan andere technieken zoals Otsu, Canny en standaard Sauvola​. Het werkt als volgt:
* Marker selecteert de sterke, duidelijk herkenbare delen van het object. 'dit zijn zeker cijfers'
* Mask heeft ook de zwakkere structuren met lagere intensiteit. Dit neemt ook meer ruis met zich mee.
* Via morfologische reconstructie wordt het marker-gebied binnen de grenzen van het mask uitgebreid, zodat het object volledig maar zonder extra ruis worden terug gevuld.

Er zijn veel verschillende operaties uitgevoerd op de marker en masker. Alle tussenstappen binnen het binarisatie proces zijn [hier](https://github.com/lenkiie/afstuderen_MAAI/wiki/Binarisatie) te vinden.

### Resultaten
1.![image](https://github.com/user-attachments/assets/1bb80798-5e08-480b-a86c-576b677e60aa)
2.![image](https://github.com/user-attachments/assets/d7089597-c46c-4126-9b74-8a325a1e3c06)
3.![image](https://github.com/user-attachments/assets/f17069fd-da17-46d6-9dc7-48f5ebf3867f)
4.![image](https://github.com/user-attachments/assets/0a7c86e1-d1c3-4a24-96a6-8119c9666796)

---
### 8. Uniforme segmentatie 
Het binaire displaybeeld wordt horizontaal opgedeeld in gelijke delen, waarbij elk deel één cijfer bevat. Dus het display wordt opgedeeld in x aantal gelijke stukken, waarbij x het aantal cijfers op het display is. De reden voor uniforme segmentatie is dat bij goed gepositioneerde en genormaliseerde displays, de cijfers netjes op vaste posities staan. Hierdoor is complexe objectdetectie per cijfer overbodig.

### Resultaten
1.![image](https://github.com/user-attachments/assets/61e1edd7-8232-4b2e-8c22-80bd1c3b7f53)
2.![image](https://github.com/user-attachments/assets/b105dadd-e261-4736-8975-a6f73bb88792)
3.![image](https://github.com/user-attachments/assets/62cf1ed1-ee6b-4cd9-9798-150b103f0cce)
4.![image](https://github.com/user-attachments/assets/571784ed-ee90-4111-b550-5f57da936e99)

---

### 9. Schoonmaken van elk segment
Elk van de zes segmenten wordt vervolgens schoongemaakt om ruis en irrelevante structuren te verwijderen. Hiervoor wordt een morfologische opening toegepast. Deze operatie bestaat uit een erosie gevolgd door een dilatie, en verwijdert kleine ruis, terwijl de vorm van het cijfer behouden blijft.

Daarna worden alle contouren gedetecteerd en gefilterd. Alleen contouren groter dan een minimale oppervlakte worden behouden (bijv. 50 pixels). Kleine contouren worden als ruis beschouwd en genegeerd. Het is belangrijk om op te merken dat de morfologische opening details binnen de cijfers kan dichten (zoals het gat in een 8 of 6). Dit wordt later gecorrigeerd. 

### Resultaten
1.![image](https://github.com/user-attachments/assets/9f9a92f0-780c-45a5-9814-20e11a67d404)
2.![image](https://github.com/user-attachments/assets/65e5dad7-1a6f-4f46-b04f-9578a4f6fdb0)
3.![image](https://github.com/user-attachments/assets/899e5df7-365f-46a2-b76a-9b358023ee46)
4.![image](https://github.com/user-attachments/assets/23d3b910-2fba-455b-a091-0525f82711e7)


---

### 10. Hoofdcomponentfiltering
In deze stap wordt het hoofdcomponent bepaald: dit is de belangrijkste witte structuur binnen een segment, die 'waarschijnlijk' het cijfer is.
Allereerst worden alle contouren in het binaire segment gedetecteerd. Contouren die te hoog in het segment liggen (boven min_y, bijvoorbeeld randruis bovenin) worden weggefilterd. Van de overgebleven contouren wordt de grootste (op basis van oppervlakte) geselecteerd als hoofdcomponent.

Vervolgens wordt een verticale marge rond dit hoofdcomponent genomen (bijvoorbeeld 20 pixels naar boven en beneden). Alle andere contouren die binnen deze marge vallen, worden ook toegevoegd, zolang ze niet boven min_y liggen en groot genoeg zijn.

Het resultaat is een afbeelding met alleen de contouren rond het hoofdcomponent — bijvoorbeeld beide delen van een "8" of het streepje bij een "7". Het doel is om een cluster van relevante vormen te isoleren, zonder al te streng te filteren. De exacte selectie van het cijfer gebeurt pas in de volgende stap.

### Resultaten
1.![image](https://github.com/user-attachments/assets/14bdd5c5-39b1-4ca1-b040-254760693654)
2.![image](https://github.com/user-attachments/assets/8653c21c-8fd6-40e8-92ed-dbea8cc9682c)
3.![image](https://github.com/user-attachments/assets/d56c0d0a-d300-486a-a7c0-b7e87df46560)
4.![image](https://github.com/user-attachments/assets/7665dfcd-43d4-40cc-97a4-aae6097ff2da)


---

### 11. Extractie van het daadwerkelijke cijfer
Deze stap is bedoeld om uit het gesegmenteerde deel exact één cijfer te isoleren. De focus ligt op betrouwbaarheid en precisie, zodat alleen het juiste cijfer wordt behouden en ruis, randen of overlappende structuren worden uitgesloten. In eerdere stappen worden soms meerdere contouren behouden (delen van cijfers, randen, vlekken). Voor verdere analyse (zoals contourstructuur of GNN-invoer) is het essentieel dat één enkel, volledig cijfer wordt geïsoleerd. Daarom wordt hier strenger gefilterd, op basis van positie en vorm.

### Resultaten
1. ![image](https://github.com/user-attachments/assets/86aded15-63aa-423b-b2fc-73c0f5bfe6f7)
2. ![image](https://github.com/user-attachments/assets/2e89b8a2-1dfd-48e6-9db6-8d6001be14f1)
3. ![image](https://github.com/user-attachments/assets/06e51e7a-42cf-4e2a-8145-5e64976fa0ad)
4. ![image](https://github.com/user-attachments/assets/f407626e-6fda-4cf2-9d18-47bec6684f09)
---

### 12. Contourdetectie en visualisatie
In deze laatste stap worden de contouren van het geïsoleerde cijfer gedetecteerd en gevisualiseerd. Deze contouren vormen de basis voor het GNN waarbij cijferstructuren als graaf kunnen worden gemodelleerd.


### Resultaten
1.![image](https://github.com/user-attachments/assets/e6177d7c-54e8-4d43-9ba9-8d16cd86979c)
2.![image](https://github.com/user-attachments/assets/4a28f82f-49f1-4d09-ba0d-afac2b976aea)
3.![image](https://github.com/user-attachments/assets/edeb02c7-1b02-435c-909d-e691e60b0d0b)
4.![image](https://github.com/user-attachments/assets/3ec1c58c-2581-4b0d-8751-80b2d566d9f8)

## Samengevat
Het uit eindelijke resultaat is een binair beeld, waarbij de cijfers zijn gesegmenteerd en de contouren zijn omlijnd. 

### Meter 1
![image](https://github.com/user-attachments/assets/532fcc05-9af1-4399-a34a-91fef2b3c3d4)
![image](https://github.com/user-attachments/assets/e6177d7c-54e8-4d43-9ba9-8d16cd86979c)
### Meter 2
![image](https://github.com/user-attachments/assets/f9e4a5d8-aa49-4ef7-889d-d24f336afcaf)
![image](https://github.com/user-attachments/assets/4a28f82f-49f1-4d09-ba0d-afac2b976aea)
### Meter 3
![image](https://github.com/user-attachments/assets/5e4d16cd-cc31-4e5b-9379-8f124951a02d)
![image](https://github.com/user-attachments/assets/edeb02c7-1b02-435c-909d-e691e60b0d0b)
### Meter 3
![image](https://github.com/user-attachments/assets/a2dc002a-eed5-4fa6-b0f6-f0ac07c71388)
![image](https://github.com/user-attachments/assets/3ec1c58c-2581-4b0d-8751-80b2d566d9f8)
