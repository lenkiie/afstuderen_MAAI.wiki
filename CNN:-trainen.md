
https://keras.io/examples/vision/mnist_convnet/

Als startmodel is gekozen voor een 'simpel' convolutioneel neuraal netwerk (CNN) dat ook wordt aangehaald in de [Keras documentatie](https://keras.io/examples/vision/mnist_convnet/). Dit model is bewust gekozen als baseline, vanwege de eenvoud en bewezen effectiviteit bij het herkennen van handgeschreven cijfers uit de MNIST dataset.

Het CNN wordt getraind met behulp van de eerder beschreven noisy dataset, waarbij de augmentaties in real-time worden toegepast via `ImageDataGenerator`. Deze augmentaties zorgen ervoor dat het model continu wordt geïntroduceerd aan nieuwe varianten van de cijfers, waardoor het leert omgaan met natuurlijke beeldverstoringen zoals die in industriële toepassingen voorkomen.

## Trainingsopzet
Voor het trainen is gebruikgemaakt van 5-fold cross-validation, waarbij de dataset in vijf delen wordt gesplitst. In elke iteratie wordt één deel als validatieset gebruikt en de overige vier als trainingsdata. Dit verhoogt de betrouwbaarheid van de evaluatie, omdat het model telkens op een andere verdeling van de data wordt getest.

De augmentaties worden toegepast op zowel de trainingsset als de validatieset, met als doel om de prestaties van het model te evalueren onder realistische omstandigheden. Dit wijkt af van klassieke methodes waarin de validatieset niet veranderd wordt. In deze context wordt augmentatie echter gezien als een representatie van het werkelijke gebruik en daarom is het ook relevant om tijdens de validatie vervormingen toe te passen.

Om te voorkomen dat het model te lang doortraint of overfit, is early stopping toegepast. Hierbij wordt de validatieloss gemeten, als deze gedurende 10 epochs niet verbetert, wordt de training automatisch gestopt. De gewichten van het model worden vervolgens teruggezet naar het punt met de beste validatiescore.

![image](https://github.com/user-attachments/assets/09208a63-07b6-4856-92a2-b8dd1de46768)


![image](https://github.com/user-attachments/assets/14c6ef4e-2b2e-41c2-999b-27f559501815)

