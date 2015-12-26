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

Un riferimento didattico molto utile per approfondire l'XPATH è [http://www.w3schools.com/xsl/xpath_intro.asp](http://www.w3schools.com/xsl/xpath_intro.asp).
Esistono anche estensioni per browser che aiutano ad orientarsi con l'XPATH, ad esempio [questa](https://chrome.google.com/webstore/detail/xpath-helper/hgimnogjllphhhkhlmebbmlgjoejdpjl?hl=en).

# L'esempio dell'albo pretorio di Altavilla Milicia
Nel righe seguenti verrà illustrato come utilizzare la funzione IMPORTXML per estrarre i dati dall'[Albo Pretorio di Altavilla Milicia](http://www.comune.altavillamilicia.pa.it/altavilla/mc/mc_p_ricerca.php). In particolare verranno estratti quegli elementi minimi che consentono di produrre un **feed RSS** da questa sorgente dati:
* **titolo**;
* **data** di pubblicazione;
* **URL** dell'elemento pubblicato in albo.

Sotto uno screenshot dell'albo: il titolo è quello della colonna DESCRIZIONE, la data di pubblicazione è quella di INIZIO e l'URL univoco dell'elemento in albo è all'interno del codice HTML della pagina.

![screenshot_albo](http://i.imgur.com/tJBYzqi.png)

## XPATH che è possibile utilizzare
Analizzando il codice della pagina si vede come il **titolo** sia contenuto all'interno di un tag `<span>`, figlio di un tag `<a>`, che in XPATH è `//a/span`.

```html
<a style="cursor:pointer;" onclick="javascript:document.getElementById('id_pubbl').value ='11398';document.getElementById('form_dettaglio').submit();">
	<span class="ellipsis_text">
		CONTRIBUTO STRAORDINARIO - NOVI FAMILIA SOC. COOP. SOCIALE " MANIFESTAZIONE NATALIZIE 2015"
	</span>
</a>
```

La **data di pubblicazione** è invece nella V colonna della tabella, che in XPATH è `//tbody/tr/td[5]`

I dati utili invece per creare l'**URL** univoco di un singolo elemento sono "nascosti" sempre nel codice HTML di sopra, nella funzione `onclick` associata al tag `<a>` presente nella terza colonna, che in XPATH si traduce in `//tr/td[3]//a/@onclick. 

La stringa estratta avrà questa struttura: `javascript:document.getElementById('id_pubbl').value ='11398';document.getElementById('form_dettaglio').submit();`

Da questa basterà estrarre il valore numerico contenuto (si veda in seguito).

Quindi in sintesi:

Descrizione|Proprietà|XPATH
---|---|---
Per ricavare il titolo|title|//a/span
Per ricavare la data di pubblicazione|pubdate|//tbody/tr/td[5]
Per ricavare la porzione di testo in cui è contenuto l'ID del singolo elemento|link|//tr/td[3]//a/@onclick

# In azione
In [questo](https://docs.google.com/spreadsheets/d/1X7QzTEnTNKXBz16yZDEYK06oOORXZWn-lgmImcaljIc/edit?usp=sharing) foglio elettronico è stata utilizzata la funzione `IMPORTXML` e le query XPATH definite sopra, per estrarre i dati descritti sopra.

L'albo pretorio è diviso in più pagine e in questo foglio vengono estratti dati dalle ultime 5 (per data decrescente).
Una volta estratto l'ID del singolo documento documento, il testo dell'oggetto, e la data, possiamo generare l'ultima colonna che contenga il link al singolo documento.

Per fare questo dobbiamo generare i vari URL. Nel foglio pagine troviamo un URL senza il numero di pagina a cui dobbiamo unire l'ID del documento specifico.

lo possiamo fare con una funzione di questo tipo:

`=if(C2="","",pagine!$A$9&C3)`

Oppure con: 

`=CONCATENATE("pagine!$A$9", C3)`

Ottenute le quattro colonne con una query possiamo estrarre quelle che ci interessano in modo da avere un foglio pulito con i dati necessari: Testo, pubDate, ID e link (come puoi vedere nel foglio "output").

Ora possiamo pubblicare questo foglio elettronico come pagina web (File>Publish to the Web). Google Sheets genererà un URL pubblico alla pagina con i dati puliti (che si aggiornano automaticamente).
Su questa pagina è possibile lavorare in diversi modi per generare un feed RSS: via scripting, ovvero scrivendo uno scraper (come [questo](https://github.com/eccoilmoro/albopretoriobassa)), oppure utilizzando [Kimonolabs](www.kimonolabs.com).

... to be continued