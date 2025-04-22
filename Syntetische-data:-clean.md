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


Uit een visuele analyse van meer dan 50 reeksen cijfers afkomstig van meetapparatuur blijkt dat er een grote variatie bestaat in cijferstijl, dikte, contrast en vormgeving. Enkele cijfers zoals 1, 4, 7 en 0 vertonen vaak vormafwijkingen die bij automatische herkenning verwarring kunnen veroorzaken. Op basis van deze analyse is gekozen om de synthetische dataset op te bouwen met verschillende lettertypes die representatief zijn voor realistische meterweergaves, waaronder Eurostile, DIN Condensed, OCR-B, Arial Rounded en Seven Segment. Deze fonts dekken samen een breed scala aan stijlen zoals die in praktijk voorkomen. Ook contrast en verlichting worden gemoduleerd om robuustheid te trainen tegen variatie in beeldkwaliteit.

In dit onderzoek wordt een synthetische dataset van cijfers samengesteld op basis van verschillende digitale fonts die visueel overeenkomen met cijfers op digitale en mechanische meters. Deze werkwijze is gebaseerd op de aanpak van Jaderberg et al. (2014), die aantonen dat variatie in lettertype, vormgeving en visuele eigenschappen in synthetische data kan leiden tot effectieve training van tekstherkenningsmodellen. Door fonts te selecteren die typerend zijn voor praktijktoepassingen, kan een realistische trainingsset worden opgebouwd zonder afhankelijk te zijn van handmatig gelabelde meetbeelden. Deze aanpak maakt het mogelijk om gericht en schaalbaar te trainen onder gecontroleerde omstandigheden.




