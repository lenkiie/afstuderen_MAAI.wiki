
https://keras.io/examples/vision/mnist_convnet/

## Modelkeuze
Als startmodel is gekozen voor een eenvoudig convolutioneel neuraal netwerk (CNN), zoals beschreven in de Keras-documentatie. Dit model wordt als baseline gebruikt vanwege zijn eenvoud en bewezen effectiviteit bij herkenningstaken zoals handgeschreven cijfers uit de grootschalige MNIST-dataset.

In tegenstelling tot MNIST, die tienduizenden gelabelde voorbeelden bevat, is de dataset in voor dit onderzoek aanzienlijk kleiner. Dit betekent dat het model gevoeliger is voor overfitting en dat het leerproces minder generaliseerbaar is zonder aanvullende maatregelen. Daarom is ervoor gekozen om K-Fold cross-validation toe te passen, zodat het model in meerdere iteraties op verschillende delen van de data wordt getraind en gevalideerd. Op die manier wordt de beschikbare data efficiënter benut en wordt een betrouwbaardere prestatie-evaluatie verkregen.

Zoals eerder toegelicht in het hoofdstuk Synthetische data, wordt data-augmentatie in dit onderzoek niet alleen ingezet als regularisatietechniek, maar vooral om realistische beeldvervormingen te simuleren zoals die in industriële toepassingen voorkomen. Deze aanpak is direct geïntegreerd in de training van het CNN-model.

Tijdens het trainen wordt gebruikgemaakt van een hybride augmentatiestrategie waarbij real-time augmentaties worden toegepast op de trainingsdata. Deze augmentaties veranderen voortdurend, zodat het model bij elke epoch wordt blootgesteld aan nieuwe varianten van de inputbeelden.

Voor de validatieset wordt daarentegen een vaste set geaugmenteerde beelden gegenereerd voorafgaand aan het trainen. Gedurende de training verandert deze validatieset NIET. Hierdoor blijft de evaluatie gedurende het leerproces consistent, terwijl de beelden wel realistische vervormingen bevatten. Zo wordt het model niet alleen getraind maar ook geëvalueerd met data die representatief is voor de uiteindelijke toepassing. zonder dat dit leidt tot ‘data lekkage’ of vertekening van de validatiescore.

Om te voorkomen dat het model te lang doortraint of overfit, is early stopping toegepast. Hierbij wordt de validatieloss gemeten, als deze gedurende 10 epochs niet verbetert, wordt de training automatisch gestopt. De gewichten van het model worden vervolgens teruggezet naar het punt met de beste validatiescore.


early stopping 10 epoch 200.

model gaat niet overfitten en prestatie stagneerd, zowel in de acc als in de loss. model complexiteit verhogen.


![image](https://github.com/user-attachments/assets/172c6fd2-5f7a-46d0-b42f-c795b5bb1373)

met extra laag

![image](https://github.com/user-attachments/assets/33ac15e5-9c99-45a1-8533-4b942344b33b)


volledige train data
![image](https://github.com/user-attachments/assets/c969bb0c-74ac-48c1-b83f-9fc08ef279d9)


![image](https://github.com/user-attachments/assets/2d57a337-2519-4903-9835-8d64c71b642d)
![image](https://github.com/user-attachments/assets/95dd63e5-8df5-4a17-9b6e-aa3cb9ff9295)


***
langere early stopping 20
![image](https://github.com/user-attachments/assets/bbd62970-42ec-4828-8ff4-96433a378273)

## Meer data
![image](https://github.com/user-attachments/assets/32758de1-e214-4616-a96b-b269e6a83f3c)

