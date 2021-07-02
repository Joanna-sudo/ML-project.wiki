# Plan projekta


1. **Formiranje baze**

   Jedan deo baze je iskoriscen iz vec postojeceg dataset-a ([Rock Paper Scissors Dataset] 
   (https://www.tensorflow.org/datasets/catalog/rock_paper_scissors?fbclid=IwAR0gI5kANSViaBfreT38cBEuQQSSdKXYVVCsWlpkrIfzMIs0NJK1sMBK5y4) ), zatim je 
   baza dopunjena nedostajucim oblicima (lizard, spock) neophodnih za igru Rock, Paper, Scissors, Lizard, Spock. Formiranje novih slika je vrseno na 
   sledeci nacin: dodato je po 536 slika za rock, paper i scissors i po 1500 slika za lizard i spock(posebna paznja je data rotaciji i boji koze). Za 
   formiranje novih podataka koriscen je [Python skript](https://github.com/SouravJohar/rock-paper-scissors/blob/master/gather_images.py? 
   fbclid=IwAR2b7Anq5vXhFP_A-YYDegejXPx6B8IkiH-tDFeYZIqVKFd3D9SjOxGvfjU) koji implementira image capture . Radi uskladjenosti dimenzija vec postojeceg 
   dataset-a i novoformiranih slika napisan je kod u Python-u.



2. **Izbor modela**
3. **Obucavanje**
4. **Testiranje**
5. **Implementacija logike za igru**

