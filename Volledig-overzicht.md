Hieronder is per week een overzicht gegeven wat er exact gedaan is. Het is een globale samenvatting. Over het trainen van modellen en uitgevoerde iteraties, zijn er hyperlinks die hiernaar verwijzen.

# week 1 (10)
Opstart van het project. Vooral bezig met het scope en algemeen inlezen in de literatuur.

# week 2 (11)
* Gericht literatuuronderzoek naar AMR.
* Wat is relevante literatuur en wat is er al gedaan aan AMR?
* Zoeken naar een gat. Er is al zo veel gedaan in AMR, wat mist er nou eigenlijk?

# week 3 (12)
* Het gat. Het reconstrueren van cijfers.
* Literatuuronderzoek is verder uitgevoerd.
* Methode opstellen.

# week 4 (13) 
* Volledige plan van aanpak afronden en verfijnen.
### * PvA inleveren


# week 5 (14)
Starten met het detectie model:
* UFPR-AMR dataset inladen, met bounding boxes. Probleem: de bounding boxes zijn heel strak en staan meer om de countouren van de cijfers. bij detectie vallen soms randen weg. dus data opnieuw annoteren.
* UFPR-AMR dataset 400 afbeeldingen handmatig geannoteerd. -> niet voldoende data.
* Nieuwe dataset toegevoegd vanuit roboflow. Probleem: heel veel digitale meters. Deze worden er uit gefilterd handmatig. Alle foto's worden bekeken en bounding boxes zijn indien nodig aangepast.
* Nog een extra dataset toegevoegd. Deze bestond alleen uit analoog meters. Probleem: Bounding boxes waren soms heel breed. Alle foto's zijn één voor één gecontroleerd en bounding boxes zijn indien nodig verkleind of aangepast.
* Ultralitics gaf aan dat backgroundimages helpen om FP te verminderen. er zijn 22 afbeeldingen zonder annotatie toegevoegd van een meterkast, waar dus geen display op gedetecteerd moet worden.
* YOLO modellen trainen. nano en experimenten met image_size, TFlight en pruning.

# week 6 (15)
* YOLO model verder trainen en omzetten naar TFlight.
* In VSC zetten en inladen.

# week 7 (16)
* Preprocessing pipeline maken.
* Veel problemen die zich gingen opstapelen. 

# week 8 (17)
* Analyse verschillende cijfers van verschillende type meters. Waar moet mijn synthetische data aan voldoen? zijn er verschillen in cijfers?
* synthetischedata gemaakt: clean en noisy voor CNN.
* wat is goed start punt voor CNN? Simpel CNN voor mnist dataset
* CNN trainen. 

# week 9 (18)
* Verkennen GNN. Hoe werkt het en wat zijn de vereiste.
* Graafstructuur opstellen. 

# week 9 (19)
* Veel problemen met GNN. 
* Blijven proberen, meerdere keren opnieuw begonnen.


# week 10 (20)
* Trainen GNN. 

# week 11 (21)
* Hyperparameter tuning afmaken
* Schrijven van scriptie.......
* Code opschonen
* Logbook bijwerken.




