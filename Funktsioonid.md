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

* Kaardivaade, kus on markerite abil näha, mida piirkonnas pakutakse
  * Sorteerimine?
  * Valikuline?
  
* Listi vaade
  * Sorteerimine

* Võimalus vaadata ühe pakkumise vaadet
  * Võimalus suhelda pakkujaga
    * Tšätt
    * Helistamine

* Võimalus pakkuda ja küsida oma ülejäävaid/puuduolevaid tooteid ja teenuseid
  * Võimalus pakkumist muuta
  * Võimalus pakkumist muuta aktiivne pakkumine mitteaktiivseks ja vastupidi
  * Võimalus pakkumist kustutada

* Otsing
  * Kategooria
  * Vaba tekst

* Teavitused
  * Saan teavituse, kui mind huvitav toode/teenus ilmub keskkonda

* Kogukonda panustamise tunnustamine
  * Saab osta erinevaid tunnustusmedaleid
  * Saab kinkida kasutajatele ostetud medaleid

* Südamekese kinkimine