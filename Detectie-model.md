# Dataset

Om het detectie model te trainen is er gebruik gemaakt van meerdere datasets. De oorspronkelijke dataset UFPR-AMR was uiteindelijke niet voldoende. De labels van de UFPR-AMR dataset waren niet bruikbaar voor het uit eindelijke doel. De bouding boxes die oorspronkelijk bij deze dataset zijn geleverd zijn niet goed voor het uit eindelijke onderzoek. Drie voorbeelden wat er mis gaan zijn in onderstaande afbeeldingen te zien. Soms is de bounding box juist te groot en de andere keer juist te krap. Bij foto’s die vanuit een andere hoek genomen zijn zijn de bounding boxes ook te krap en staan de hoekpunten van de display er niet op. Dit komt doordat de labels van de dataset alleen de bouding box van de losse cijfers bevat en niet van het display zelf. Er is wel een model getraind met enkel deze labels, maar dit resulteerde in te krappe bounding boxes, waardoor soms delen van cijfers weg vallen. In het kader van dit onderzoek is dit niet handig, aangezien de contouren van cijfers het belangrijkste zijn en alle details belangrijk zijn voor een eventuele voorspelling voor recontructie.
   
![image](https://github.com/user-attachments/assets/b0672ac4-f979-44f9-aa3f-dfac9eb56b5b)
![image](https://github.com/user-attachments/assets/a85b42a5-ebf6-487b-a6d8-5ad7bcb48243)

![image](https://github.com/user-attachments/assets/00e9ccce-89ba-4fa0-bd2b-76609756f20d)
![image](https://github.com/user-attachments/assets/001dff62-72c3-47f1-9ad8-4d9be22e5c6b)



In totaal zijn er 400 foto’s handmatig geannoteerd vanuit de UFPR-AMR dataset. Aangezien het veel werk is om zelf al deze foto’s te annoteren is er op Roboflow gezocht naar aanvullende datasets, waarbij de bounding boxes beter waren. 
De eerste dataset is de ‘MeterRead Computer Vision Project’ [1], die bestaat uit 2561 foto’s. Echter, deze dataset heeft ook digitale meters. Aangezien dit onderzoek zich richt op enkel analoog meter zijn deze er allemaal één voor één uit gefilterd, wat resulteerde in 474 foto’s. Daarnaast is er toch een extra check gedaan op deze overgebleven foto’s, om er zeker van te zijn dat de bouding boxes goed genoeg waren. Daarbij zijn een paar foto’s nog aangepast. 
Bij het handmatig annoteren van de UFPR-AMR dataset viel op dat de foto’s allemaal dezelfde type meter waren. Wel vanuit verschillende hoeken en onder verschillende omstandigheden, maar wel allemaal één type meter. Om meer variatie toe te voegen aan de dataset is er nog een dataset toegevoegd: ‘AMR-RAD-DATA Computer Vision Project’ [2]. Deze dataset heeft meer type meters onder veel verschillende omstandigheden. De dataset had in totaal 545 bruikbare foto’s. Alle bounding boxes zijn gecontroleerd en indien nodig gecorrigeerd. 

In een guide van Roboflow wordt aanbevolen om backgroud images toe te voegen om het aantal False Positives te verminderen. Er wordt aanbevolen 0-10% toe te voegen [3]. Het is belangrijk dat de background images wel enigszins aansluiten bij het project. Dus niet foto’s van stranden of dieren. Er is gekozen om foto’s van meter kasten toe te voegen vanuit de Roboflow dataset: ‘Wired 3-Pole MCB Computer Vision Project’ [4]. Er zijn in totaal 22 foto’s geselecteerd die gebruikt worden als achetrgrond images en dus geen annotatie hebben. De afbeeldingen zijn zorgvuldig geselecteerd om er zeker van te zijn dat er echt geen meterstanden op te zien zijn. 
De uiteindelijke dataset omvat 1442 foto’s. Alle bounding boxes zijn één voor één gecontroleerd om de nauwkeurigheid te waarborgen.

# Trainingsproces
Het detectie model is het Yolo11nano model. Het model is getraind via Ultralitics. Er zijn verschillende input sizes geprobeerd om de prestaties en efficiëntie te evalueren.  Dit wordt nog verder uitgewerkt. Prestatie kan beter en tijd (ms) word getest op de Raspberry pi zelf.

![image](https://github.com/user-attachments/assets/2780c4db-3a42-4810-a2f4-73d4f5c73ebd)

# Bronnen

[1] @misc{
                            meterread_dataset,
                            title = { MeterRead Dataset },
                            type = { Open Source Dataset },
                            author = { EMR },
                            howpublished = { \url{ https://universe.roboflow.com/emr-2fz0i/meterread } },
                            url = { https://universe.roboflow.com/emr-2fz0i/meterread },
                            journal = { Roboflow Universe },
                            publisher = { Roboflow },
                            year = { 2023 },
                            month = { mar },
                            note = { visited on 2025-04-02 },
                            }\n

[2] @misc{
                            amr-rad-data_dataset,
                            title = { AMR-RAD-DATA Dataset },
                            type = { Open Source Dataset },
                            author = { EGH400AMRSOLUTION },
                            howpublished = { \url{ https://universe.roboflow.com/egh400amrsolution/amr-rad-data } },
                            url = { https://universe.roboflow.com/egh400amrsolution/amr-rad-data },
                            journal = { Roboflow Universe },
                            publisher = { Roboflow },
                            year = { 2024 },
                            month = { oct },
                            note = { visited on 2025-04-03 },
                            }\n

[3] https://docs.ultralytics.com/yolov5/tutorials/tips_for_best_training_results/?utm_source=chatgpt.com\n

[4] @misc{
                            wired-3-pole-mcb_dataset,
                            title = { Wired 3-Pole MCB Dataset },
                            type = { Open Source Dataset },
                            author = { Juanna },
                            howpublished = { \url{ https://universe.roboflow.com/juanna/wired-3-pole-mcb } },
                            url = { https://universe.roboflow.com/juanna/wired-3-pole-mcb },
                            journal = { Roboflow Universe },
                            publisher = { Roboflow },
                            year = { 2025 },
                            month = { feb },
                            note = { visited on 2025-04-03 },
                            }

