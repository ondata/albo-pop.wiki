Zapier.com è un altro sito, simile a IFTTT, che permette di creare sistemi automatici verso i social ect

Zapier gestisce anche il collegamento con Google Sheets per cui in alcuni casi in cui Kimonolabs non riesce a creare un feeds utile e formalmente corretto per inviarlo in webhooks verso un canale Telegram (piuttosto che twitter), Zapier è fondamentale.
Ha un altro vantaggio: gira ogni 15 minuti.

Lo schema che ho usato per l'AlboPoP di Brindisi è stato:

Kimonolabs che mi genera un RSS ma soprattutto un CSV da:
http://albo.parsec326.it/AlboPretorio/Default.aspx?cod=l011

Questo CSV, tramite ImportDATA l'ho inserito in foglio Google:
https://docs.google.com/spreadsheets/d/18dBzYzW5SHKM1QSzUlWjRqtCIeE-sTJoEAOTvkjLZg8/edit?usp=sharing

Nella colonna J mi sono ricavato il link del singolo provvedimento tramite un'espressione regolare:
=IF(A2 ="";"";CONCATENATE("http://egov.hseweb.it/brindisi/mc/mc_gridev_dettaglio.php?id_pubbl=";REGEXEXTRACT(C2; "[0-9]+");"&interno=0"))

Cioè prendo da C2 : visualizza_dettaglio(21717,1); il numeo 21717 e mi genero il link:
http://egov.hseweb.it/brindisi/mc/mc_gridev_dettaglio.php?id_pubbl=21717&interno=0

Inoltre, dato che mi serve anche per Twitter, nella colonna K prendo solo 80 caratteri.
In pratica la descrizione, cella D, che è il title.text di kimonolabs, la taglio per farla entrare in un tweet unendo altre parole. 

Zapier, gratuito per 5 azioni e per tot check mensili, va configurato:

![primo-passaggio-zapier](http://s22.postimg.org/eyvedss0x/Schermata_2016_01_26_alle_13_10_18.png)

![secondo-passaggio-zapier](http://s18.postimg.org/iex4h1cw9/Schermata_2016_01_26_alle_13_10_24.png)

![terzo-passaggio-zapier](http://s23.postimg.org/j2tsk35q3/Schermata_2016_01_26_alle_13_10_33.png)

![ultimo-passaggio](http://s27.postimg.org/8hq707nhf/Schermata_2016_01_26_alle_13_10_42.png)

Unico neo. Nel Trigger controllo se c'è una variazione nello sheet. Quindi capita che se varia solo una riga, vengono inviate N righe uguali a quelle inviate nel precedente trigger. Gli albi di solito cambiano massivamente per tutti gli inserimenti, per cui in pratica ho visto che al max 1-2 recors vengono ripetuti.
Si potrebbe scegliere di controllare solo un nuovo record (row) in coda, ma in questo caso non funzionerebbe. In altri casi (come EsciLaricetta) dove il google sheet viene aggiornato da inserimento in un google Form, invece va benissimo.