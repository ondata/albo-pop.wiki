[Questa](https://github.com/aborruso/albo-pop/tree/gh-pages/_comune) è la cartella che contiene i file dei singoli comuni.

I files sono scritti in [Markdown](https://daringfireball.net/projects/markdown/). 

Per aggiungere un nuovo comune è sufficiente creare una nuovo file il cui nome sarà "comune.md". L'header da inserire prima del file contiene il layout del e il titolo della pagina, ad esempio: 

    ---
    layout: comune
    title: nome_del_comune (nome_della_regione)
    ---

Per ogni comune la struttura seguita è:

    La pagina dell'albo pretorio del **Comune di ...** è questa: (linkare pagina originale)

    Adesso puoi seguire le nuove pubblicazioni in albo in N modi dedicati:

    * su un account **Twitter** ___;
    * su un canale **Telegram** ___;
    * su una **pagina Facebook** ___;
    * iscrivendoti a un **feed RSS**: ___.
     
    **Autore**: (nome che linka all'account Twitter o sito personale)

Scrivendo l'elenco puntato in markdown (quello di sopra) fare attenzione ai punto e virgola e punto finale per una corretta impaginazione.

Un **esempio** è questo file del Comune di Bondeno: [https://raw.githubusercontent.com/aborruso/albo-pop/gh-pages/_comune/bondeno.md](https://raw.githubusercontent.com/aborruso/albo-pop/gh-pages/_comune/bondeno.md)