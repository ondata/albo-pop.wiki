Per prima cosa leggi [qui](http://aborruso.github.io/albo-pop/) che cos’è questo strumento e perché è stato creato. Non dimenticare le [note legali](https://github.com/aborruso/albo-pop/wiki/Note-legali)

I risultati che vogliamo ottenere rendendo “POP” l’Albo Pretorio sono un canale Telegram, un profilo Facebook o Twitter che pubblichi in automatico gli aggiornamenti.
Per ottenere questi strumenti, la chiave di volta è un [feed RSS](https://en.wikipedia.org/wiki/RSS). Un feed RSS è una sorta di lettore automatico di cambiamenti di una pagina web. Ad un cambiamento della pagina dell’Albo Pretorio corrisponde un cambiamento nel feed, che a sua volta fa da innesco per i servizi Telegram e sui social network.

Il problema è che le pagine degli albi non hanno quasi mai disponibile un feed RSS, che va dunque creato. La parte più complessa è proprio creare un Feed RSS che si validato (puoi verificare che un feed sia corretto [qui](https://validator.w3.org/feed/)).

##Gli Strumenti

Il progetto ha una [pagina github](https://github.com/aborruso/albo-pop/), e una [wiki](https://github.com/aborruso/albo-pop/wiki) che ti possono aiutare a costruire un Albo POP. 

Possiamo dividere il processo di creazione in due fasi:

1. Creazione del feed RSS
  * Scrivendo uno [scraper](https://en.wikipedia.org/wiki/Web_scraping) 
  * Con webapp che facciano scraping senza scrivere codice (ad esempio KimonoLabs)

2. Connessione del feed con i servizi di pubblicazione
  * Utilizzando [IFTTT](www.ifttt.com)
  * Utilizzando [Zapier](www.zapier.com) 

## Prima fase
###Pulire i dati

Il primo passo da fare è ottenere i dati tabulari in cui vengono pubblicati gli aggiornamenti dell’Albo Pretorio in un formato più pulito e schematico di quello del sito web originale. Come? [Utilizzando Google Sheets](https://github.com/aborruso/albo-pop/wiki/Utilizzare-Google-Drive-Sheet-per-estrarre-dati-da-una-pagina-web)
In questo modo possiamo predisporre i dati ad una procedura di scraping. 

### Creare un feed RSS partendo da un foglio di Google

Una volta che abbiamo importato ed elaborato i dati con Google Sheets dobbiamo pubblicarli come pagina HTML. Il processo è spiegato in [questo video](https://github.com/aborruso/albo-pop/wiki/Gdrive:-pubblicare-uno-sheet-come-HTML-e-predisporlo-allo-scraping-con-Kimono). Avere dati tabulari puliti rende lo scraping molto più semplice, se fatto tramite un’applicazione web come Kimono oppure via scraping. Infatti Google Sheets permette anche di esporre il foglio non solo come pagina web, ma anche come CSV, che può poi essere utilizzato come sorgente di dati per lo script.