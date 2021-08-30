# **Plan projekta**

## 1. **Formiranje i sredjivanje baze**

Prvobitna ideja bila je da se jedan deo baze preuzme iz vec postojeceg dataset-a (Rock Paper Scissors Dataset - RPS), zatim da se baza dopuni nedostajucim oblicima (lizard, spock), a postojeci oblici da se dopune odgovarajucim slikama. Medjutim, ova baza se pokazala kao neadekvatna. Slike koje se nalaze u RPS bazi slikane su iz pticije perspektive, sto nije u skladu sa nasom igrom, te je i nepotrebno zbunjivalo modele, stoga smo te slike izbacile. Na kraju smo formirale skroz novu bazu. Za formiranje novih podataka koriscen je [Python skript](https://github.com/SouravJohar/rock-paper-scissors/blob/master/gather_images.py?fbclid=IwAR2b7Anq5vXhFP_A-YYDegejXPx6B8IkiH-tDFeYZIqVKFd3D9SjOxGvfjU) koji implementira image capture. Dataset sadrzi 3600 slika, gde svaka klasa ima po 600 slika. Dimenzije i tipovi prikupljenih slika, izmenjeni su po ugledu na RPS dataset. Nakon toga su promesane slike(kako bismo izbegli da na primer u skupu za testiranje zavrse podaci koji se odnose samo na lizard). Zatim je izdvojen skup slika i skup ciljne promenljive. Sledeci korak je bio podela podataka na skup za obucavanje, validaciju i testiranje, normalizacija podataka i na kraju one-hot kodiranje ciljne promenljive. 

## 2. **Izbor modela**

Razmatrana su 4 modela:
1. Inicijalni model:\
 **1 sloj:** Konvolutivni sloj sa 64 filtera, kernelom veličine 3x3 i **ReLu** aktivacionom funkcijom\ 
 **2 sloj:** Konvolutivni sloj sa 32 filtera, kernelom veličine 3x3 i **ReLu** aktivacionom funkcijom\
 **3 sloj:** Agregacioni sloj koji vrši redukciju slojeva svodjenjem blokova zadatih večina na njihove maksimalne vrednosti i velicinom bloka 2x2\
 **4 sloj:** Dropout sloj je tehnika regularizacije kojom iskljucujemo nasumicno odabrane neurone i omogucavamo drugaciji protok podataka kroz mrezu\
 **5 sloj:** Flatten funkcija koja se koristi za transformisanje matrica u vektore\
 **6 sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 128 i **ReLu** aktivacionom funkcijom\
 **7 sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 6 i **softmax** aktivacionom funkcijom\
    
2. Drugi model:\
 **1 sloj:** Konvolutivni sloj sa 32 filtera, kernelom veličine 3x3 i **ReLu** aktivacionom funkcijom\
 **2 sloj:** Agregacioni sloj koji vrši redukciju slojeva svodjenjem blokova zadatih večina na njihove maksimalne vrednosti i velicinom bloka 2x2\
 **3 sloj:** Konvolutivni sloj sa 64 filtera, kernelom veličine 3x3 i **ReLu** aktivacionom funkcijom\
 **4 sloj:** Agregacioni sloj koji vrši redukciju slojeva svodjenjem blokova zadatih večina na njihove srednje vrednosti i velicinom bloka 2x2\
 **5 sloj:** Konvolutivni sloj sa 128 filtera, kernelom veličine 3x3 i **ReLu** aktivacionom funkcijom\
 **6 sloj:** Agregacioni sloj koji vrši redukciju slojeva svodjenjem blokova zadatih večina na njihove maksimalne vrednosti i velicinom bloka 2x2\
 **7 sloj:** Dropout sloj je tehnika regularizacije kojom iskljucujemo nasumicno odabrane neurone i omogucavamo drugaciji protok podataka kroz mrezu\ 
 **8 sloj:** Flatten funkcija koja se koristi za transformisanje matrica u vektore\
 **9 sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 128 i **ReLu** aktivacionom funkcijom\
 **10 sloj:** Dropout sloj je tehnika regularizacije kojom iskljucujemo nasumicno odabrane neurone i omogucavamo drugaciji protok podataka kroz mrezu\
 **11 sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 6 i **softmax** aktivacionom funkcijom\

3. Izbor najbolje konfiguracije\
 **1 sloj:** Agregacioni sloj koji vrši redukciju slojeva svodjenjem blokova zadatih večina na njihove maksimalne vrednosti, velicinom bloka 6x6 i sa 
 horizontalnim i vertikalnim pomerajem velicine 3\
 **Naredni sloj:** Bira se broj konvolucionih slojeva, od 0 do 3, sa [16,32,64] filtera\
 **Naredni sloj:** Agregacioni sloj koji vrši redukciju slojeva svodjenjem blokova zadatih večina na njihove maksimalne vrednosti, velicinom bloka 2x2\
 **Naredni sloj:** Dropout sloj je tehnika regularizacije kojom iskljucujemo nasumicno odabrane neurone i omogucavamo drugaciji protok podataka kroz 
 mrezu\
 **Naredni sloj:** Flatten funkcija koja se koristi za transformisanje matrica u vektore\
 **Naredni sloj:** Potpuno povezan sloj sa brojem izlaznih neurona [64, 128, 256, 512, 1024] i *ReLu* aktivacionom funkcijom\
 **Naredni sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 6 i *softmax* aktivacionom funkcijom\
4. AlexNet model\
 **1 sloj:** Konvolutivni sloj sa 96 filtera, kernelom veličine 11x11, sa horizontalnim i vertikalnim pomerajem velicine 4 i uokvirenjem tipa "same"\
 **2 sloj:** Sloj Batch normalizacije\
 **3 sloj:** Agregacioni sloj koji vrši redukciju slojeva svođenjem blokova zadatih večina na njihove maksimalne vrednosti, veličinom bloka 2x2,  sa horizontalnim i vertikalnim pomerajem velicine 2 i uokvirenjem tipa "same"\
 **4 sloj:** Konvolutivni sloj sa 256 filtera, kernelom veličine 5x5, sa horizontalnim i vertikalnim pomerajem velicine 1\
 **5 sloj:** Sloj Batch normalizacije\
 **6 sloj:** Kao i treći sloj\
 **7 sloj:** Konvolutivni sloj sa 384 filtera, kernelom veličine 3x3, sa horizontalnim i vertikalnim pomerajem velicine 1 i uokvirenjem tipa "same"\
 **8 sloj:** Sloj Batch normalizacije\
 **9 sloj:** Kao i sedmi sloj\
 **10 sloj:** Kao i osmi sloj\
 **11 sloj:** Konvolutivni sloj sa 256 filtera, kernelom veličine 3x3, sa horizontalnim i vertikalnim pomerajem velicine 1 i uokvirenjem tipa "same"\
 **12 sloj:** Sloj Batch normalizacije\
 **13 sloj:** Kao i treći sloj\
 **14 sloj:** Flatten sloj koji se koristi za transformisanje matrica u vektore\
 **15 sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 4096\
 **16 sloj:** Sloj Batch normalizacije\
 **17 sloj:** Dropout sloj je tehnika regularizacije kojom iskljucujemo nasumicno odabrane neurone i omogucavamo drugaciji protok podataka kroz mrezu\ 
 **18 sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 4096\
 **19 sloj:** Sloj Batch normalizacije\
 **20 sloj:** Dropout sloj je tehnika regularizacije kojom iskljucujemo nasumicno odabrane neurone i omogucavamo drugaciji protok podataka kroz mrezu\
 **21 sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 1000\
 **22 sloj:** Sloj Batch normalizacije\
 **23 sloj:** Dropout sloj je tehnika regularizacije kojom iskljucujemo nasumicno odabrane neurone i omogucavamo drugaciji protok podataka kroz mrezu\
 **24 sloj:** Potpuno povezan sloj sa brojem izlaznih neurona 6 i softmax aktivacionom funkcijom\
 **25 sloj:** Sloj Batch normalizacije\

Takodje, prikazan je grafik spornih klasifikacija za prva 3 modela i dat bar plot koji uporedjuje sva 4 modela na osnovu F1 score-a. Na kraju je prikazano kako drugi model radi u slucaju da imamo slike u boji.
## 3. **Obucavanje**
## 4. **Testiranje**
## 5. **Implementacija logike za igru**

