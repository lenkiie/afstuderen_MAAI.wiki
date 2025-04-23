model = models.Sequential([
            keras.Input(shape=input_shape),
            layers.Conv2D(32, kernel_size=(3, 3), activation="relu"),
            layers.MaxPooling2D(pool_size=(2, 2)),
            layers.Conv2D(64, kernel_size=(3, 3), activation="relu"),
            layers.MaxPooling2D(pool_size=(2, 2)),
            layers.Flatten(),
            layers.Dropout(0.5),
            layers.Dense(num_classes, activation="softmax"),
        ])

https://keras.io/examples/vision/mnist_convnet/

model = models.Sequential([
            keras.Input(shape=input_shape),
            layers.Conv2D(32, kernel_size=(3, 3), activation="relu"),
            layers.MaxPooling2D(pool_size=(2, 2)),
            layers.Conv2D(64, kernel_size=(3, 3), activation="relu"),
            layers.MaxPooling2D(pool_size=(2, 2)),
            layers.Flatten(),
            layers.Dropout(0.5),
            layers.Dense(num_classes, activation="softmax"),
        ])

https://keras.io/examples/vision/mnist_convnet/

Als startmodel is gekozen voor een 'simpel' convolutioneel neuraal netwerk (CNN) dat ook wordt aangehaald in de [Keras documentatie](https://keras.io/examples/vision/mnist_convnet/). Dit model is bewust gekozen als baseline, vanwege de eenvoud en bewezen effectiviteit bij het herkennen van handgeschreven cijfers.

Voor de training is gebruikgemaakt van K-Fold cross-validation (met 5 folds), waarbij de trainset in vijf gelijke delen is opgesplitst. In iedere iteratie worden vier delen gebruikt voor training en één deel voor validatie. Deze aanpak is gekozen omdat de dataset relatief klein is en het belangrijk is om maximaal gebruik te maken van alle beschikbare data én tegelijk een betrouwbare schatting te krijgen van de generaliseerbaarheid van het model.

Door elke fold afzonderlijk te trainen en te valideren, wordt het risico op overfitting beperkt en ontstaat er een robuuster beeld van de prestaties van het model over verschillende verdelingen van de data.


***

Het basismodel is getraind met behulp van 5-fold cross-validation en early stopping, zonder toepassing van data-augmentatie. De resultaten tonen aan dat het model in staat is om de trainingsdata effectief te leren, met in alle folds een hoge trainingsnauwkeurigheid die oploopt tot boven de 98%. Ook de validatienauwkeurigheid is relatief hoog en consistent, met waarden tussen de 85% en 95%, afhankelijk van de fold.

De gemiddelde leercurves laten een toenamen in nauwkeurigheid zien gedurende de eerste 5 tot 10 epochs, gevolgd door een stabilisatie. De loss curve dalen in de eerste epochs snel, maar laten in tegenstelling daarop bij sommige folds een lichte toenamen in de validatie loss zien als de training vordert. Dit is een teken van overfitting: het model presteert goed op de traindata, maar verliest gedeeltelijk zijn generalisatievermogen naar ongeziene data.
![image](https://github.com/user-attachments/assets/d1fee8c7-4072-470d-a81d-f1daa7f2e3d3)
![image](https://github.com/user-attachments/assets/3963c409-cc7a-426d-ac92-8684c20f014d)

Gezien de eerder benoemde signalen van overfitting en het feit dat de dataset een beperkte omvang heeft, ligt het voor de hand om in de volgende itatie data augmentatie toe te passen. Door variaties zoals rotaties, vervuiling en zoom toe te voegen tijdens het trainen, wordt het model robuuster.

Met behulpt van een `ImageDataGenerator` zal het model getraind worden op real-time gegenereerde inputbeelden. De verwachting is dat dit leidt tot een betere generalisatie en een daling van de validation loss, vooral in de latere epochs.

 


