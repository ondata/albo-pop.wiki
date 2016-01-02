# Albo _Pop_ dell'Università degli Studi di Catania

## Albo Ufficiale

L'albo ufficiale dell'Università degli Studi di Catania si trova al seguente indirizzo

[http://ws1.unict.it/albo/](http://ws1.unict.it/albo/)

La data di pubblicazione dell'intero feed (probabilmente assimilabile alla data di ultima modifica) si trova come testo libero all'interno di un elemento `div` con id `titolo`.

> `<div id="titolo">Pubblicazione del 01/01/2016 23:00:05</div>`

Gli elementi dell'albo si trovano invece in una tabella annidata ad un `div` con id `boge`. La prima riga della tabella rappresenta l'intestazione, le successive sono gli elementi veri e propri. Dall'intestazione si deduce che le righe hanno i seguenti campi: numero, data registrazione, richiedente, oggetto, inizio pubblicazione, fine pubblicazione. Solitamente i campi data registrazione e inizio pubblicazione coincidono. Le date hanno il formato

>    `dd/mm/yyyy` .
 
Tutti i valori all'interno delle righe sono all'interno di un tag `span`. Inoltre, nel campo oggetto la descrizione è all'interno di un elemento di tipo `span` che può essere seguito da una lista contenente dei link a dei documenti collegati. 

## Parser

L'idea di realizzare una trasformazione xsl per generare il feed RSS è stata abbandonata perchè la pagina
html contiene degli errori di sintassi.