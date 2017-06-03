# Introduzione

Questo documento è stato realizzato nell'ambito dell'evento [Open Data Fest 2017](http://opendatafest.it/) da un lavoro di Alessio Cimarelli, Francesca Glera e Cristiano Longo. Illustra come descrivere un albo pop usando la specializzazione [dcat_ap_it](http://linee-guida-cataloghi-dati-profilo-dcat-ap-it.readthedocs.io/it/latest/index.html) dello standard [DCAT](https://www.w3.org/TR/vocab-dcat/). **Data Catalog Vocabulary** (in breve DCAT) è una specifica per la pubblicazione di metadati relativi a dataset disponibili in rete. **DCAT_ap_it** è il profilo DCAT specializzato per la rappresentazione di dataset di pubbliche amministrazioni italiane.

Si ricorda che DCAT e DCAT_ap_it sono vocabolari [RDF](https://www.w3.org/RDF/). Gli esempi presentati in questo documento saranno riportati solo con la _serializzazione_ RDF/XML.

Inoltre molte scelte di disegno sono state mutuate dalle [specifiche dei feed RSS di Albo POP](http://albopop.it/specs/).

# Elementi Caratterizzanti di un Albo POP

Una descrizione DCAT contiene informazioni relative alle modalità di accesso ad un dataset, ma anche metainformazioni sul dataset stesso quali, ad esempio, l'autore e la data di ultima modifica. Nel caso di una rappresentazione di Albi POP abbiamo ritenuto importante segnalare le seguenti informazioni: la pubblica amministrazione cui l'albo pop fa riferimento, in termini di [codice IPA](http://indicepa.gov.it), e chi ha sviluppato, messo a disposizione e attualmente gestisce l'albo pop. Viene ovviamente riportato anche l'indirizzo del feed [RSS](https://cyber.harvard.edu/rss/) attraverso il quale accedere all'albo pop. Altre modalità di accesso agli albi (ad esempio bot Telegram) non sono state analizzate.

# Metadati di un Albo POP
Ogni albo pop viene visto come un dataset, derivato dall'albo pretorio ufficiale della pubblica amministrazione di riferimento, e distribuito (dopo essere stato opportunamente tradotto) in [formato RSS](https://cyber.harvard.edu/rss/). Ricordiamo che in RDF/XML ogni istanza è univocamente identificata da una URI. Nel caso di dataset in DCAT_ap_it è opportuno anche specificare un identificativo univoco testuale del dataset. In questa proposta si la URI che identifica l'albo pop, che l'idenitificativo vengono ricavati in maniera univoca dal codice IPA della pubblica amministrazione cui l'albo si riferisce. Il frammento che segue si riferisce all'albo pretorio del  
[Comune di Bagheria](http://comune.bagheria.pa.it/), il cui codice IPA è `c_a546`.

    <dcat:Dataset rdf:about="http://albopop.it/pa/c_a546/dataset">
      <dct:identifier>albopop:c_a546</dct:identifier>
    ...

Titolo e descrizione riportano il nome della pubblica amministrazione, ma esplicitano anche che non si tratta di un dataset fornito dalla pubblica amministrazione stessa bensì di un albo pop.

    ...
      <dct:title>AlboPOP - Comune - Bagheria</dct:title>
      <dct:description>*non ufficiale* RSS feed dell'Albo Pretorio del Comune di Bagheria</dct:description>
    ...
