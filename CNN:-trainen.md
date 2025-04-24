
https://keras.io/examples/vision/mnist_convnet/

## Modelkeuze
Als startmodel is gekozen voor een eenvoudig convolutioneel neuraal netwerk (CNN), zoals beschreven in de Keras-documentatie. Dit model wordt als baseline gebruikt vanwege zijn eenvoud en bewezen effectiviteit bij herkenningstaken zoals handgeschreven cijfers uit de grootschalige MNIST-dataset.

In tegenstelling tot MNIST, die tienduizenden gelabelde voorbeelden bevat, is de dataset in voor dit onderzoek aanzienlijk kleiner. Dit betekent dat het model gevoeliger is voor overfitting en dat het leerproces minder generaliseerbaar is zonder aanvullende maatregelen. Daarom is ervoor gekozen om K-Fold cross-validation toe te passen, zodat het model in meerdere iteraties op verschillende delen van de data wordt getraind en gevalideerd. Op die manier wordt de beschikbare data efficiënter benut en wordt een betrouwbaardere prestatie-evaluatie verkregen.

Zoals eerder toegelicht in het hoofdstuk Synthetische data, wordt data-augmentatie in dit onderzoek niet alleen ingezet als regularisatietechniek, maar vooral om realistische beeldvervormingen te simuleren zoals die in industriële toepassingen voorkomen. Deze aanpak is direct geïntegreerd in de training van het CNN-model.

Tijdens het trainen wordt gebruikgemaakt van een hybride augmentatiestrategie waarbij real-time augmentaties worden toegepast op de trainingsdata. Deze augmentaties veranderen voortdurend, zodat het model bij elke epoch wordt blootgesteld aan nieuwe varianten van de inputbeelden.

Voor de validatieset wordt daarentegen een vaste set geaugmenteerde beelden gegenereerd voorafgaand aan het trainen. Gedurende de training verandert deze validatieset NIET. Hierdoor blijft de evaluatie gedurende het leerproces consistent, terwijl de beelden wel realistische vervormingen bevatten. Zo wordt het model niet alleen getraind maar ook geëvalueerd met data die representatief is voor de uiteindelijke toepassing. zonder dat dit leidt tot ‘data lekkage’ of vertekening van de validatiescore.

Om te voorkomen dat het model te lang doortraint of overfit, is early stopping toegepast. Hierbij wordt de validatieloss gemeten, als deze gedurende 10 epochs niet verbetert, wordt de training automatisch gestopt. De gewichten van het model worden vervolgens teruggezet naar het punt met de beste validatiescore.

![image](https://github.com/user-attachments/assets/52deb625-12cc-4eb5-9f9c-fdd68e42aee2)
early stopping 10 epoch 200.

model gaat niet overfitten en prestatie stagneerd, zowel in de acc als in de loss. model complexiteit verhogen.




