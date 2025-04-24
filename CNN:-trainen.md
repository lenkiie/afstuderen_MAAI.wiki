
https://keras.io/examples/vision/mnist_convnet/

## Modelkeuze
Als startmodel is gekozen voor een eenvoudig convolutioneel neuraal netwerk (CNN), zoals beschreven in de Keras-documentatie. Dit model wordt als baseline gebruikt vanwege zijn eenvoud en bewezen effectiviteit bij herkenningstaken zoals handgeschreven cijfers uit de grootschalige MNIST-dataset.

In tegenstelling tot MNIST, die tienduizenden gelabelde voorbeelden bevat, is de dataset in voor dit onderzoek aanzienlijk kleiner. Dit betekent dat het model gevoeliger is voor overfitting en dat het leerproces minder generaliseerbaar is zonder aanvullende maatregelen. Daarom is ervoor gekozen om K-Fold cross-validation toe te passen, zodat het model in meerdere iteraties op verschillende delen van de data wordt getraind en gevalideerd. Op die manier wordt de beschikbare data efficiënter benut en wordt een betrouwbaardere prestatie-evaluatie verkregen.

Zoals eerder toegelicht in het hoofdstuk Synthetische data, wordt data-augmentatie in dit onderzoek niet alleen ingezet als regularisatietechniek, maar vooral om realistische beeldvervormingen te simuleren zoals die in industriële toepassingen voorkomen. Deze aanpak is direct geïntegreerd in de training van het CNN-model.

Tijdens het trainen wordt gebruikgemaakt van een hybride augmentatiestrategie waarbij real-time augmentaties worden toegepast op de trainingsdata. Deze augmentaties veranderen voortdurend, zodat het model bij elke epoch wordt blootgesteld aan nieuwe varianten van de inputbeelden.

Voor de validatieset wordt daarentegen een vaste set geaugmenteerde beelden gegenereerd voorafgaand aan het trainen. Gedurende de training verandert deze validatieset NIET. Hierdoor blijft de evaluatie gedurende het leerproces consistent, terwijl de beelden wel realistische vervormingen bevatten. Zo wordt het model niet alleen getraind maar ook geëvalueerd met data die representatief is voor de uiteindelijke toepassing. zonder dat dit leidt tot ‘data lekkage’ of vertekening van de validatiescore.

Om te voorkomen dat het model te lang doortraint of overfit, is early stopping toegepast. Hierbij wordt de validatieloss gemeten, als deze gedurende 10 epochs niet verbetert, wordt de training automatisch gestopt. De gewichten van het model worden vervolgens teruggezet naar het punt met de beste validatiescore.

![image](https://github.com/user-attachments/assets/09208a63-07b6-4856-92a2-b8dd1de46768)



![image](https://github.com/user-attachments/assets/b25a9eb3-2f4f-4ef4-9e50-3dbde4f7c17c)
epoch  200 earaly stopping 20.....
zeker nog niet uitgetraind.

![image](https://github.com/user-attachments/assets/2edb234d-8927-47f3-ba06-3cd889869f51)

![image](https://github.com/user-attachments/assets/8cf6fe1c-9282-4781-920d-7fcf199d11da)

