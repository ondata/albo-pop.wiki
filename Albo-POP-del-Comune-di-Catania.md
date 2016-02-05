# Albo POP del Comune di Catania

## L'Albo Pretorio del Comune di Catania

Il comune di Catania fornisce un albo pretorio _atipico_: è accessibile tramite una form che permette di impostare alcuni criteri di ricerca; permette di visualizzare gli elementi dell'albo anche risalenti a svariati anni fa; i dati sensibili che compaiono degli avvisi sull'albo (nomi e cognomi) sono oscurati nella versione online.

L'albo pretorio del comune di Catania è accessibile alla pagina web [http://www.comune.catania.gov.it/EtnaInWeb/AlboPretorio.nsf/HomePage?Open&buffer=A20110301121017437GH](http://www.comune.catania.gov.it/EtnaInWeb/AlboPretorio.nsf/HomePage?Open&buffer=A20110301121017437GH) . Questa pagina contiene un frameset che mostra la form di selezione sopra menzionata. In questa sede analizziamo la selezione per l'ottenimento di avvisi che utilizzi solo l'anno come criterio. Per ottenere l'elenco degli avvisi di un determinato anno è sufficiente inviare una chiamata POST al seguente indirizzo

`http://www.comune.catania.gov.it/EtnaInWeb/AlboPretorio.nsf/Web%20Ricerca?OpenForm&AutoFramed`

specificando il campo `__Click` con valore 0 e il campo `Anno` con valore l'anno di interesse.

