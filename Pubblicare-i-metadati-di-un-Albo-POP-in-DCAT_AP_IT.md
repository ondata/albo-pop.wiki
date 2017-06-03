# Introduzione

Questo documento è stato realizzato nell'ambito dell'evento [Open Data Fest 2017](http://opendatafest.it/) da un lavoro di Alessio Cimarelli, Francesca Glera e Cristiano Longo. Illustra come descrivere un albo pop usando la specializzazione [dcat_ap_it](http://linee-guida-cataloghi-dati-profilo-dcat-ap-it.readthedocs.io/it/latest/index.html) dello standard [DCAT](https://www.w3.org/TR/vocab-dcat/). **Data Catalog Vocabulary** (in breve DCAT) è una specifica per la pubblicazione di metadati relativi a dataset disponibili in rete. **DCAT_ap_it** è il profilo DCAT specializzato per la rappresentazione di dataset di pubbliche amministrazioni italiane.

Si ricorda che DCAT e DCAT_ap_it sono vocabolari [RDF](https://www.w3.org/RDF/). Gli esempi presentati in questo documento saranno riportati solo con la _serializzazione_ RDF/XML.

Inoltre molte scelte di disegno sono state mutuate dalle [specifiche dei feed RSS di Albo POP](http://albopop.it/specs/).

# Elementi Caratterizzanti di un Albo POP

Una descrizione DCAT contiene informazioni relative alle modalità di accesso ad un dataset, ma anche metainformazioni sul dataset stesso quali, ad esempio, l'autore e la data di ultima modifica. Nel caso di una rappresentazione di Albi POP abbiamo ritenuto importante segnalare le seguenti informazioni: la pubblica amministrazione cui l'albo pop fa riferimento, in termini di [codice IPA](http://indicepa.gov.it), e chi ha sviluppato, messo a disposizione e attualmente gestisce l'albo pop. Viene ovviamente riportato anche l'indirizzo del feed RSS attraverso il quale accedere all'albo pop. Altre modalità di accesso agli albi (ad esempio bot Telegram) non sono state analizzate.


