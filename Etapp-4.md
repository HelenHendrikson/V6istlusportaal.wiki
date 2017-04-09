## 1.8 Meldimine
Siin pole midagi täpsustada.

## 1.9 CDN-failide test
https://github.com/HelenHendrikson/V6istlusportaal/blob/master/app/application/views/menu.php  (read 28-33)

## 2.1 Andmete surumine
Kui võistluste vaates, mingit võistlust vaadata ja sellel ajal keegi teine peaks võikseljaid samal ajal lisama, siis ilmuvad uued osalejad midagi vajutamata. Hetkel saab osalejaid lisada ainult otse andmebaasist.
https://github.com/HelenHendrikson/V6istlusportaal/blob/master/app/js/infoAboutCompetition.js#L34

## 2.2 Pangalink
https://github.com/HelenHendrikson/V6istlusportaal/blob/master/app/application/views/annetused.php
https://github.com/HelenHendrikson/V6istlusportaal/blob/master/app/application/views/receive.php
https://github.com/HelenHendrikson/V6istlusportaal/blob/master/app/application/views/makseKatkestatud.php


## 2.6 Võrguühendusete kasutatav vähemalt osa funktsionaalsusest

Olla võib ükskõik mis lehel enne interneti ära võtmist. Seejärel vajutad sisselogimisnuppu, sinna sisestada sisselogimisandmed. Pärast logi sisse vajutamist võib selle kinni panna ja proovida mõnele muule lehele minna. Interneti tagasi naastest uuesti lehe laadimisel peaksite olema sisse logitud.
https://github.com/HelenHendrikson/V6istlusportaal/blob/master/app/js/logging_in.js SessionStoragega seotud osa.

## 2.9 Autoriseerimine
Võimalus sisse logida. Registreerimisel sa saad endale sportlase konto, mis hetkel ei anna mitte mingit boonust. Teistsugune funktsionaalsus on natuke treeneri kontol ja treeneriks saab määrata kasutajat andmebaasis eraldi. Hetkel on üks näidistreeneri konto kasutajanimega: "vibutreener" ja parooliga: "parool". Kui treenerina sisse logides, siis tekib menüüsse juurde otsingu võimalus. Sealt saab hetkel otsida andmebaasi olevaid inimesi eesnime pidi. Edaspidi peaks sealt saama otsida kasutajanime järgi ja sealt peaks hakkama saama treeneri kontot siduda sportlaste omadega.


