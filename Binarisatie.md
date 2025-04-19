Het binair maken van de afbeelding bestaat uit meerdere stappen. Die worden hieronder uitgelegd.
### **1. Flatten achtergrond**
- **Doel**: Ongelijkmatige verlichting verwijderen.
- **Werking**: 
  - Er wordt een Gaussische blur toegepast op het beeld om een schatting van de achtergrond te maken.
  - Deze achtergrond wordt afgetrokken van het originele beeld.
  - Het resultaat wordt genormaliseerd naar het bereik 0–255.

***

---

### **2. Bereken thresholds**
- **Methode**: Twee drempelbeelden met de Sauvola-methode:
  - `t_strict` (lage `k`-waarde): streng, detecteert sterke structuren.
  - `t_soft` (hoge `k`-waarde): soepeler, laat ook zwakke signalen toe.

---

### **3. Binariseer**
- `marker_raw = (flattened > t_strict)`
- `mask_raw = (flattened > t_soft)`
- **Doel**: Initieel onderscheid maken tussen betrouwbare objectdelen (marker) en een ruimer gebied dat het object mogelijk bevat (mask).

---

### **4. Filter marker**
- `remove_small_objects`: verwijdert kleine storende structuren.
- `binary_opening(disk(2))`: maakt vormen gladder, verwijdert smalle uitlopers.
- `binary_opening(disk(1))`: fijnafwerking van structuren.
- `binary_erosion(disk(1))` (tweemaal): krimpt het object, zodat alleen de kern overblijft.
- Tweede `remove_small_objects`: verwijdert kleine reststructuren na erosie.

---

### **5. Filter mask**
- Minder agressieve filtering dan bij marker:
  - `remove_small_objects(min_size=150)`: verwijdert kleine objecten.
  - `binary_opening(disk(1))`: zorgt voor gladdere mask-randen.

---

### **6. Reconstructie**
- `reconstruction(seed=marker, mask=mask, method='dilation')`
- **Doel**: Marker groeit uit binnen de grenzen van het mask.
- **Resultaat**: Volledig object zonder dat ruis buiten het mask wordt meegenomen.

---

### **7. Morfologische opening**
- `binary_opening(disk(1))`: maakt randen strakker, verwijdert fijne brugjes of ruis.

---

### **8. Laatste ruisfiltering**
- `remove_small_objects(min_size=min_final_size)`: definitieve verwijdering van overgebleven kleine, irrelevante structuren.

---

### **9. Final naar uint8**
- Binaire afbeelding wordt omgezet naar `uint8` (0 of 255) voor verdere verwerking en visualisatie.

---

### **10. Visualisatie**
- Alle tussenstappen worden getoond met `matplotlib` om het effect van filtering, reconstructie en binarisatie inzichtelijk te maken.

---


