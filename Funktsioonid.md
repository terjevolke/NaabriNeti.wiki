**KASUTAJA PROFIILIGA SEOTUD TEGEVUSED**
 * **REGISTREERIMINE**
    * Kasutajalt palutakse sisestada oma emaili aadress, kasutajanimi, parool, asukoht (maakond, asula kohustuslik, tänav, maja nr valikuline) ja valikuliselt telefoni number.
      * Emaili aadress võrreldakse SQL andmebaasis olevate objektidega, kui ükski ei kattu siis on email korrektne.
        * Kui emaili aadress on korrektne, sisestatakse see SQL andmebaasi.
      * Kasutajanimi võrreldakse SQL andmebaasis olevate objektidega, kui ükski ei kattu siis on kasutajanimi korrektne.
        * Kui kasutajanimi on korrektne, sisestatakse see SQL andmebaasi.
      * Parool peab vähemalt 8 karakterit pikk olema ja peab sisaldama numbreid.
        * Kui parool on korrektne, enkrüpteeritakse see ja sisestatakse SQL andmebaasi. 
    * Peale registreerimist antakse kasutajale ankeet, kus saab valida asju millest ta huvitatud on. Seda saab skippida.
  * **SISSE LOGIMINE**
      * Sisse logitakse emaili või kasutaja nimega ja parooliga.
      * Sisestatud email ja kasutajanimi võrreldakse SQL andmebaasis olevate objektidega. Kui ükski ei kattu saab kasutaja errori. 
      * Sisestatud parool enkrüpteeritakse SHA-1 meetodiga ja võrreldakse SQL andmebaasis olevate enkrüpteeritud paroolidega. Kui parool ei kattu ühegi 
        objektiga, siis saab kasutaja errori.
      * Sisse logimiseks peab email ja/või kasutajanimi kattuma parooliga läbi sama ID.
  * **KONTO KUSTUTAMINE**
    * Konto kustutamisel tuleb kasutajal emaili kaudu kinnitada tegevus. 
  * **KASUTAJAPROFIILI MUUTMINE**
    * Kasutaja saab muuta kõike oma profiili kohta, nagu näiteks kasutajanime, emaili ja parooli.
  * **KASUTAJATE BLOKEERIMINE**
    * Kasutaja saab blokeerida teisi kasutajaid. Peale blokeerimist ei tule blokeeritud kasutajad esile kaardil ega ka otsingus.

* **KAARDIVAADE**
  * Heatmap
    * Heatmap näitab seda, kui tihedalt ja kui palju pakkumisi ning soove on teatud ala peal.
  * Markerid
    * Markerid näitavad mis soovid ja pakkumised on. Markerid on erinevate värvide ja piltidega, et kiirelt ära näidata mida pakutakse/soovitakse.
  
* **LISTI VAADE**
  * Sorteerimine
    * Sorteeritakse kategooriate järgi. Näiteks: Toiduained, puuviljad, aiatööriistad, jne...

* **PAKKUMISE VAADE/SOOVI VAADE**
  * Võimalus suhelda pakkujaga/soovijaga.
    * Tekstimine üksteise vahel.
    * Helistamine.

* **VÕIMALUS PAKKUDA TOOTEID/TEENUSEID**
  * Võimalus pakkumist muuta.
  * Võimalus pakkumist muuta aktiivne pakkumine mitteaktiivseks ja vastupidi.
  * Võimalus pakkumist kustutada.

* **OTSING**
  * Kategooriad
    * Näiteks: Puuviljad, toit, autod, arvutid, jne...
  * Vaba tekst
    * Otsides teksti järgi otsib arvuti SQL serverist samu/sarnaseid keyworde.

* **TEAVITUSED**
  * Saan teavituse, kui mind huvitav toode/teenus ilmub keskkonda
    * Teavitused tulevad selle järgi mis sulle huvi pakub.

* **MEDALID**
  * Saab osta erinevaid tunnustusmedaleid
    * Neid saab kinkida teistele.
  * Saab kinkida kasutajatele ostetud medaleid
    * Medalitel oma tasemed.

* **SÜDAMEKESE KINKIMINE**
  * Südameid saab anda tasuta teistele kasutajatele.