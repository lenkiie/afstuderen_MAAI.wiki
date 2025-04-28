
https://keras.io/examples/vision/mnist_convnet/

## Modelkeuze
Als startmodel is gekozen voor een eenvoudig convolutioneel neuraal netwerk (CNN), zoals beschreven in de Keras-documentatie. Dit model wordt als baseline gebruikt vanwege zijn eenvoud en bewezen effectiviteit bij herkenningstaken zoals handgeschreven cijfers uit de grootschalige MNIST-dataset.

In tegenstelling tot MNIST, die tienduizenden gelabelde voorbeelden bevat, is de dataset in voor dit onderzoek aanzienlijk kleiner. Dit betekent dat het model gevoeliger is voor overfitting en dat het leerproces minder generaliseerbaar is zonder aanvullende maatregelen. Daarom is ervoor gekozen om K-Fold cross-validation toe te passen, zodat het model in meerdere iteraties op verschillende delen van de data wordt getraind en gevalideerd. Op die manier wordt de beschikbare data efficiënter benut en wordt een betrouwbaardere prestatie-evaluatie verkregen.

Zoals eerder toegelicht in het hoofdstuk Synthetische data, wordt data-augmentatie in dit onderzoek niet alleen ingezet als regularisatietechniek, maar vooral om realistische beeldvervormingen te simuleren zoals die in industriële toepassingen voorkomen. Deze aanpak is direct geïntegreerd in de training van het CNN-model.

Tijdens het trainen wordt gebruikgemaakt van een hybride augmentatiestrategie waarbij real-time augmentaties worden toegepast op de trainingsdata. Deze augmentaties veranderen voortdurend, zodat het model bij elke epoch wordt blootgesteld aan nieuwe varianten van de inputbeelden.

Voor de validatieset wordt daarentegen een vaste set geaugmenteerde beelden gegenereerd voorafgaand aan het trainen. Gedurende de training verandert deze validatieset NIET. Hierdoor blijft de evaluatie gedurende het leerproces consistent, terwijl de beelden wel realistische vervormingen bevatten. Zo wordt het model niet alleen getraind maar ook geëvalueerd met data die representatief is voor de uiteindelijke toepassing. zonder dat dit leidt tot ‘data lekkage’ of vertekening van de validatiescore.

Om te voorkomen dat het model te lang doortraint of overfit, is early stopping toegepast. Hierbij wordt de validatieloss gemeten, als deze gedurende 10 epochs niet verbetert, wordt de training automatisch gestopt. De gewichten van het model worden vervolgens teruggezet naar het punt met de beste validatiescore.


***

Train resultaten:
![image](https://github.com/user-attachments/assets/32758de1-e214-4616-a96b-b269e6a83f3c)

Uit de plots van het trainen is duidlijk te zien dat het model niet gaat overfitten. de validatie resultaten zijn beter dan die van de trainset. Ook zijn de scores gestagneerd en wordt het model niet beter na meer epoch. Echter, dit is niet het gewenste resultaat. De performance kan hoger alleen heeft het model niet voldoende capiciteit. Om deze deze rede is er een extra laag van 128 toegevoegd, zodat de model complexiteit wordt verhoogd en het model meer capaciteit heeft om complexe patronen te leren.


***
Toevoegen laag 128.
![image](https://github.com/user-attachments/assets/f2ccd69a-d21c-4481-900f-99e7270f783c)
Als er nu gekeken wordt naar de train resultaten is goed te zien dat het model is uitgetraind. De accuracy stagneert weer maar nu bij 100% en dit geld ook voor de train. De validatie loss is ook gelijk aan die van de train en stagneert ook. Het model lijkt volledig uitgetraind te zijn en zijn maximale performance te hebben gehaald. 

als er per fold gekeken wordt wat de prestaties zijn op de gebruikte validatieset, is de accuracy overal 100%. De maximale score. 

![confusion_matrix](https://github.com/user-attachments/assets/3073b2d9-a830-4e8e-a5f7-ae3d71076969) 
![confusion_matrix](https://github.com/user-attachments/assets/876b3f8f-f845-45a3-8b82-d1ee7ce82064)
![confusion_matrix](https://github.com/user-attachments/assets/e8126721-fc52-41b4-9d08-82c1f9855b16) 
![confusion_matrix](https://github.com/user-attachments/assets/27fe0825-0994-461f-8962-f463ca5a7775)
![confusion_matrix](https://github.com/user-attachments/assets/eb3315d4-e8cd-4ecd-96e3-ed80d45caddb)


***
De resultaten zijn nu zoals gewenst. Er hoeft niet verder geoptimaliseerd te worden. Om maximaal gebruik te maken van de beschikbare data, wordt er nu op de hele trainset getraind. Dit houdt in dat er geen k-fold cross validatie meer wordt toegepast. Enkel de volledige trainset. Er wordt getraind gedurende 80 epochs. Zo lang werd er ook gemiddeld getraind bij de k-fold cross validatie. Er wordt geen early stopping gedaan, aangezien er geen validatie set is om dit aan te linken.

![image](https://github.com/user-attachments/assets/c1ad5bc3-e748-4206-9a12-f312be6d99b0)

Uit de trainingsresultaten is duidelijk te zien dat de performance is gestagneerd.


***
### Testen op testset
Het model dat getraind is op de volledige trainset  wordt nu getest op de testset. Er is op de testset data augmentatie toegepast om dus 'realistische' beelden te creëren. Deze zijn lokaal opgeslagen, zodat het een vaste testset is en deze niet meer verander bij eventueel het opnieuw runnen van het script. Het model haalt 99% accuracy op de testset. Er zijn in totaal 3 misclassificaties gemaakt. De confidence van deze misclassificaties zijn ook laag. Deze misclassificaties zouden door de lage confidence hoe dan ook door het GNN model worden gereconstrueerd, wat mogelijk de foute classificatie zou corrigeren. 

![image](https://github.com/user-attachments/assets/42b810a4-713f-4657-9517-351f19e0f44b)

![image](https://github.com/user-attachments/assets/b50a53ef-a70a-4bb1-995c-82c1315d1e9f)


 


