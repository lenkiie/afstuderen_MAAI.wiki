Het binair maken van de afbeelding bestaat uit meerdere stappen. Die worden hieronder uitgelegd.
### 1. Flatten achtergrond
- **Doel**: Ongelijkmatige verlichting verwijderen.
- **Werking**: 
  - Er wordt een Gaussische blur toegepast op het beeld om een schatting van de achtergrond te maken. Er is gekozen voor een grote kernel van (35, 35), omdat deze vooral variaties in belichting en achtergrondruis vervaagt, zonder de kleine, scherpe structuren van cijfers aan te tasten. Zo blijven de cijfers intact en wordt de ruis verminderd.
  - Deze achtergrond wordt afgetrokken van het originele beeld.
  - Het resultaat wordt genormaliseerd naar het bereik 0–255 (standaard).
---

### 2. Bereken thresholds
- **Methode**: Twee drempelbeelden met de Sauvola-methode:
  - `t_strict` (lage `k`-waarde): streng, detecteert sterke structuren. (-0.1)
  - `t_soft` (hoge `k`-waarde): soepeler, laat ook zwakke signalen toe. (0.5)

---

### 3. Binariseer
- `marker_raw = (flattened > t_strict)`
- `mask_raw = (flattened > t_soft)`
- **Doel**: Onderscheid maken tussen betrouwbare objectdelen (marker) en een ruimer gebied dat het object mogelijk bevat (mask).

---

### 4. Filter marker
- **Doel**: Bij de marker willen we alleen pixels die ook 'zeker' bij een getal horen. 
- **Methode**: De marker wordt sterk gefilterd om alleen zekere pixels over te houden. Het is niet erg als cijfers incompleet worden, want die kunnen worden opgevuld met het complete masker. Er worden verschillende operaties uitgevoerd: 
1. `remove_small_objects(min_size=150)`
- **Functie**: Verwijdert kleine gebieden (ruis of losse vlekjes) die niet tot een cijfer behoren.
- **Waarom 150?** Deze waarde is gebaseerd op de minimale grootte van een cijferstructuur in pixels. Alles wat kleiner is, wordt als ruis beschouwd.
- **Effect**: Sterke afname van achtergrondruis zonder verlies van grote objecten.

![image](https://github.com/user-attachments/assets/aacf3d11-8efd-42b9-982b-066aaad99143)
![image](https://github.com/user-attachments/assets/a70dbab7-7e8c-4b32-ad83-4f116de297c3)

2. `binary_opening(disk(2))`
- **Functie**: Morfologische opening (erosie gevolgd door dilatie).
- **Waarom `disk(2)`?**
  - Een relatief groot structuurelement verwijdert smalle verbindingen en uitlopers.
  - Verwijdert fijne structuren die typisch zijn voor ruis.
- **Effect**: Verbeteren van de randen van cijfers, verwijderen van ongewenste aanhangende ruis.

![image](https://github.com/user-attachments/assets/4a3fa13b-6b4b-49d8-ad44-7b14088da296)
![image](https://github.com/user-attachments/assets/76da50ff-bcc1-48a2-a957-123f84baa729)

3. `binary_opening(disk(1))`
- **Functie**: Nog een morfologische opening, nu met een kleiner structuurelement.
- **Waarom `disk(1)`?**
  - Zorgt voor fijne correctie na de eerdere, grovere opening.
  - Vermindert kleine onregelmatigheden zonder nog meer van de cijfers aan te tasten.
- **Effect**: Verbeter het resultaat, zonder agressieve extra filtering.

![image](https://github.com/user-attachments/assets/4b99f392-fdd8-4fb6-adc9-a936cdc848b2)
![image](https://github.com/user-attachments/assets/61dd59b5-e441-47da-85b5-c9776ff58e08)

4. `binary_erosion(disk(1))` (twee keer)
- **Functie**: Krimpt objecten, waardoor alleen de kern van het cijfers overblijft.
- **Waarom erosie?**
  - Zorgt ervoor dat de marker strikt blijft.
  - Verwijdert buitenste lagen die mogelijk onbetrouwbaar of ruisgevoelig zijn.
- **Waarom twee keer?**
  - Eén erosie pakt kleine uitlopers aan.
  - Twee erosies zorgen voor een compacter en strakker kerngebied van het cijfer.
- **Waarom geen `disk(2)`?**
  - `disk(2)` zou in één keer een veel grotere krimp veroorzaken.
  - Dit kan leiden tot verlies van belangrijke onderdelen van cijfers, vooral bij dunne vormen zoals '1', '7' of de streepjes in een '4'.
  - Met `disk(1)` wordt de krimp geleidelijk uitgevoerd, zodat de cijfers herkenbaar blijven maar de marker wel streng blijft.
- Cijfers worden dunner of deels onvolledig, maar blijven herkenbaar voor de reconstructie. Deze kunnen later worden aangevuld.

![image](https://github.com/user-attachments/assets/ea53317a-e766-4eda-973a-130694f771be)
![image](https://github.com/user-attachments/assets/519bffc1-8d42-466a-bade-4a847b125102)


5. `remove_small_objects(min_size=50)`
- **Functie**: Verwijdert kleine resten die ontstaan zijn na erosie.
- **Waarom 50?**: Kleiner dan de eerste drempel (150), omdat de resterende fragmenten mogelijk bij een kern horen, maar ruis nog steeds moet worden uitgesloten. Cijfers zijn nu ook kleiner geworden door filtering.
- **Effect**: Laatste opschoning van irrelevante, kleine objecten.

![image](https://github.com/user-attachments/assets/a05637bb-78bf-4bc1-aeb8-b8c659d49237)
![image](https://github.com/user-attachments/assets/63455f0b-5818-4b99-a5c7-384c44d91937)

---

### 5. Filter mask
- Minder agressieve filtering dan bij marker:
  - `remove_small_objects(min_size=150)`: verwijdert kleine objecten.
  - `binary_opening(disk(1))`: zorgt voor gladdere mask-randen en verbreekt smalle verbindingen tussen cijfers en ruis. Zo blijft ruis niet per ongeluk aan het object kleven, en wordt het niet meegenomen tijdens reconstructie.

---

### 6. Reconstructie
- `reconstruction(seed=marker, mask=mask, method='dilation')`
- **Doel**: Marker groeit uit binnen de grenzen van het mask.
- **Resultaat**: Volledig object zonder dat ruis buiten het mask wordt meegenomen.

---

### 7. Morfologische opening
- `binary_opening(disk(1))`: maakt randen strakker, verwijdert fijne brugjes of ruis. Dit is belangrijk als de contouren uit eindelijk worden geselecteerd en aanhangende ruis daarbij niet 'vast plakt'.

---

### 8. Laatste ruisfiltering
- `remove_small_objects(min_size=min_final_size)`: definitieve verwijdering van overgebleven kleine, irrelevante pixels.

---

Deze 8 stappen vormen samen de volledige binairisatie. 


