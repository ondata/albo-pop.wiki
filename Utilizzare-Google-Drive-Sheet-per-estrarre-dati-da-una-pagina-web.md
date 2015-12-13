# Introduzione
**[Google Drive Sheet](https://www.google.com/intl/it_it/sheets/about/)** è il foglio elettronico presente tra i tool di Google Drive. Tra le funzioni che rende disponibili, ce ne sono alcune per estrarre dati da sorgenti esterne, anche da pagine web.

# La funzione IMPORTXML
La funzione [IMPORTXML](https://support.google.com/docs/answer/3093342?hl=it&rd=1) "importa dati dai vari tipi di dati strutturati, tra cui XML, HTML, CSV, TSV e feed XML RSS e ATOM".

## Esempio di utilizzo (da sito ufficiale)
IMPORTXML("https://en.wikipedia.org/wiki/Moon_landing"; "//a/@href")

## Sintassi (da sito ufficiale)
IMPORTXML(url; query_xpath)

* url - L'URL della pagina da esaminare, incluso il protocollo (ad es. http://).
  * Il valore per url deve essere racchiuso tra virgolette o essere un riferimento a una cella contenente il testo appropriato.
* query_xpath - La query XPath da eseguire sui dati strutturati.

Un riferimento didattico molto utile per approfondire l'XPATH è [http://www.w3schools.com/xpath/](http://www.w3schools.com/xpath/).

# L'esempio dell'albo pretorio di Altavilla Milicia
Nel righe seguenti verrà illustrato come utilizzare la funzione IMPORTXML per estrarre i dati dall'[Albo Pretorio di Altavilla Milicia](http://www.comune.altavillamilicia.pa.it/altavilla/mc/mc_p_ricerca.php). In particolare verranno estratti quegli elementi minimi che consentono di produrre un **feed RSS** da questa sorgente dati:
* **titolo**;
* **data** di pubblicazione;
* **URL** dell'elemento pubblicato in albo.

Sotto uno screenshot dell'albo: il titolo è quello della colonna DESCRIZIONE, la data di pubblicazione è quella di INIZIO e l'URL univoco dell'elemento in albo è all'interno del codice HTML della pagina.
![2015-12-13_19h52_17](https://cloud.githubusercontent.com/assets/30607/11768626/373b6300-a1d3-11e5-8f17-42849abefe23.png)