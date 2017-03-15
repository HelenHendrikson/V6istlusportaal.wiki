# 2.10 Prototüüp

Kuna meil eelmine kord oli protüübi leht lihtsalt kaustas, mitte wikis, siis seekord panen prototüübi lingi siia: https://www.figma.com/file/DpZv3GMkz76HyGUdkTt3mxGl/Untitled?node-id=126%3A3

# 1.2 Andmete salvestamine andmebaasi

Andmed lähevad andmebaasi kui minna ajutisele registreerimislingile, täita ankeet, ja esitada see. Ankeedi läbimise tingumised leiab https://github.com/HelenHendrikson/V6istlusportaal/blob/master/app/application/controllers/Ajutine.php#L39.
Kui ankeet on läbitud, siis lähevad andmed automaatselt andmebaasi. Seda on võimalik ka kontrollida otsingu kaudu. Otsing otsib ainult eesnimesid.

Sql päringute fail: https://github.com/HelenHendrikson/V6istlusportaal/blob/master/app/application/models/Sportlaste_model.php

# 1.2, 1.3 Andmebaasi andmete esitamine (sh. JOIN lause), Agregeeritud andmete esitamine

Võistluste all näeb andmebaasis olevaid võistluseid. Kui sealt valida võistlus, siis näeb ära, millised sportlased on kuhu registreerunud (seal on kasutatud join lauset) ja agregeeritud andmetena näiadtakse, mitu võistlejat on hetkel võistlusele registreerunud. Hetkel kahjuks veel võistluseid ei saa lisada nagu ka sportlaseid võistlustele.

Sql päringute fail: https://github.com/HelenHendrikson/V6istlusportaal/blob/master/app/application/models/Sportlaste_model.php

# 1.4 Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele

Otsingu all on google mapsi kaart, kus saab zoomida.

# 2.3 Autentimine(Google Account)

Menüü ribal on Googlega sisselogimiskoht. Hetkel aint sisselogimine ei anna midagi juurde.

# 2.5 Veebilehel sisu esitamine kaardil

Otsingu all asub google maps, mis hetkel ei näita reaalselt veebilehe jaoks kasulikku/vajalikku kohta, aga on olemas ja toimib.

# 2. 8 Mitmekeelne kasutajaliides

Menüü riba peal on Eesti ja Suurbritannia lipud. Nendega saab keelt vahetada.