# Plan projekta


1. **Formiranje baze**

Jedan deo baze je iskoriscen iz vec postojeceg dataset-a (Rock Paper Scissors Dataset), zatim je baza dopunjena nedostajucim oblicima (lizard, spock), a postojeci oblici su dopunjeni odgovarajucim slikama. Za formiranje novih podataka koriscen je [Python skript](https://github.com/SouravJohar/rock-paper-scissors/blob/master/gather_images.py?fbclid=IwAR2b7Anq5vXhFP_A-YYDegejXPx6B8IkiH-tDFeYZIqVKFd3D9SjOxGvfjU) koji implementira image capture. Dataset sadrzi 3000 slika, gde svaka klasa ima po 300 slika. Radi uskladjenosti dimenzija vec postojeceg dataset-a i novoformiranih slika napisan je kod u Python-u. Nakon toga su promesane slike(kako bismo izbegli da na primer u skupu za testiranje zavrse podaci koji se odnose samo na lizard). Zatim je izdvojen skup slika i skup ciljne promenljive. Sledeci korak je bio podela podataka na skup za obucavanje, validaciju i testiranje, normalizacija podataka i na kraju one-hot kodiranje ciljne promenljive. 

2. **Izbor modela**
Razmatrana su 4 modela:
 1. Inicijalni model: 

    **1 sloj:** Konvolucioni sloj sa 64 filtera, kernelom veličine 3x3 i **ReLu** aktivacionom funkcijom

    **2 sloj:** Konvolucioni sloj sa 32 filtera, kernelom veličine 3x3 i **ReLu** aktivacionom funkcijom

    **3 sloj:** Agregacioni sloj koji vrši redukciju slojeva svodjenjem blokova zadatih večina na njihove maksimalne vrednosti i velicinom bloka 2x2

    **4 sloj:** Dropout sloj je tehnika regularizacije kojom iskljucujemo nasumicno odabrane neurone i omogucavamo drugaciji protok podataka kroz mrezu
 
    **5 sloj:** Flatten funkcija koja se koristi za transformisanje matrica u vektore

    **6 sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 128 i **ReLu** aktivacionom funkcijom

    **7 sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 6 i **softmax** aktivacionom funkcijom
   
  2. Drugi model: 

    **1 sloj:** Konvolucioni sloj sa 32 filtera, kernelom veličine 3x3 i **ReLu** aktivacionom funkcijom

    **2 sloj:** Agregacioni sloj koji vrši redukciju slojeva svodjenjem blokova zadatih večina na njihove maksimalne vrednosti i velicinom bloka 2x2

    **3 sloj:** Konvolucioni sloj sa 64 filtera, kernelom veličine 3x3 i **ReLu** aktivacionom funkcijom

    **4 sloj:** Agregacioni sloj koji vrši redukciju slojeva svodjenjem blokova zadatih večina na njihove srednje vrednosti i velicinom bloka 2x2

    **5 sloj:** Konvolucioni sloj sa 128 filtera, kernelom veličine 3x3 i **ReLu** aktivacionom funkcijom

    **6 sloj:** Agregacioni sloj koji vrši redukciju slojeva svodjenjem blokova zadatih večina na njihove maksimalne vrednosti i velicinom bloka 2x2

    **7 sloj:** Dropout sloj je tehnika regularizacije kojom iskljucujemo nasumicno odabrane neurone i omogucavamo drugaciji protok podataka kroz mrezu 

    **8 sloj:** Flatten funkcija koja se koristi za transformisanje matrica u vektore

    **9 sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 128 i **ReLu** aktivacionom funkcijom

    **10 sloj:** Dropout sloj je tehnika regularizacije kojom iskljucujemo nasumicno odabrane neurone i omogucavamo drugaciji protok podataka kroz mrezu

    **11 sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 6 i **softmax** aktivacionom funkcijom
 

3. **Obucavanje**
4. **Testiranje**
5. **Implementacija logike za igru**

