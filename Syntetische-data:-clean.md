Het eerste deel zijn prefecte cijfers (clean). hieronder zijn de verschillende cijfers van de verschillende type meters te zien.
![image](https://github.com/user-attachments/assets/5323ba6e-4133-4f46-9da3-74381e075c38)

## Visuele analyse van meter-cijfers
- Sommige cijfers zijn heel dus en smal (bijvoorbeeld meter 2 en 21)
- Andere zijn dikgedrukt of vet, met brede bogen en afgeronde hoeken (bijvoorbeeld meter 4, 8 en 9)
- Enkele zijn heel strak geometrisch (bijvoorbeeld meter 7)

Hieruit kan geconcludeerd worden dat de syntetische dataset fots moet bevatten met zowel dunnen, dikke, rechte als ronde cijfers.

## Afwijkende vorm van sommige cijfers
- De 1 is soms een verticale streep zonder voet of kop (bijvoorbeeld meter 1, 7 en 8)
- De 4 is vaak dicht als een dakje, maar in sommige gevallen is hij ook open (bijvoorbeeld 1, 7 en 8).
- De 7 heeft in sommige gevallen gewoon een verticale streep bovenin, maar soms is het ook meer een dakje (bijvoorbeeld 1 en 7)
- De 0 lijkt soms ovaal maar ook rond met meer afgevlakte hoeken (bijboorbeeld meter 1, 6 en 7). 


In dit onderzoek wordt een synthetische dataset van cijfers samengesteld op basis van verschillende digitale fonts die visueel overeenkomen met cijfers op digitale en mechanische meters. Deze werkwijze is gebaseerd op de aanpak van Jaderberg et al. (2014), die aantonen dat variatie in lettertype, vormgeving en visuele eigenschappen in synthetische data kan leiden tot effectieve training van tekstherkenningsmodellen. Door fonts te selecteren die typerend zijn voor praktijktoepassingen, kan een realistische trainingsset worden opgebouwd. Deze aanpak maakt het mogelijk om gericht en schaalbaar te trainen onder gecontroleerde omstandigheden. Een aantal van de gebruikte fonts is geïnspireerd op typografische standaarden zoals vastgelegd in de Microsoft Typography-database [bron].

De gekozen fonts zijn overzichtelijk weergegeven in Tabel 1, samen met voorbeeldcijfers en een korte toelichting per stijl. Deze selectie vormt de basis voor het genereren van synthetische data voor training van zowel het classificatie- als reconstructiemodel.


![image](https://github.com/user-attachments/assets/e1e2d473-81e3-4630-a7be-ec06b469432f)

Om de dataset meer variatie te geven is er voor elke font 7 verschillende diktes toe gepast: very_thin, thin, slightly_thin, normal, slightly_thick, thick en very_thick. Dit sluit ook aan op de verwachte input die het CNN kan verwachten. Door de segmentatie van de cijfers, verschillende uitgevoerde operaties en verschillende omstandigheden, kunnen de cijfers in dikte verschillen. Om het CNN robuust te maken tegen deze variatie en de dataset uit te breiden zijn dus deze verschillende diktes toegevoegd in de clean dataset. Ook voor het GNN kan dit helpen zodat als hij een dun contour krijgt, ook weet hoe deze op de juiste manier gereconstrueerd kan worden.

Om deze diktevariaties te simuleren, worden morfologische operaties toegepast:
- Erosie (erode): maakt vormen dunner door randen weg te "slijten".
- Dilatatie (dilate): maakt vormen dikker door randen uit te breiden.
- Geen bewerking (none): laat de afbeelding ongewijzigd ("normal").
![image](https://github.com/user-attachments/assets/22cbb567-edec-43ea-a00c-407e4aae7745)

De keuze voor verschillende kernelvormen (vierkant, horizontaal, verticaal) zorgt ervoor dat zowel symmetrische als richtingafhankelijke vervormingen gesimuleerd worden. Dit versterkt de generaliseerbaarheid van de modellen door ze te trainen op variatie in zowel hoogte als breedte van de cijfers.

Hiermee wordt variatie binnen elk font en elk cijferbeeld verkregen, zonder de inhoud (de vorm van het cijfer) te veranderen.

![image](https://github.com/user-attachments/assets/be23f594-865e-41dd-a157-11b1aa4f5a3b)

