# Ricette

## Pubblicare gli aggiornamenti di un feed RSS su un canale Telegram

Due i canali necessari:
* il [Feed Channel](https://ifttt.com/feed) che fa da innesto (da trigger);
* il [Maker Channel](https://ifttt.com/maker) che fa la chiamata per inviare il messaggio al canale Telegram.

Prima di creare la ricetta è necessario:

1. avere creato un **canale pubblico** Telegram (appuntarsi l'URL del canale);
2. avere creato un bot Telegram (vedi la guida [https://core.telegram.org/bots#botfather](https://core.telegram.org/bots#botfather), appuntarsi il token e il nome dell'utente del bot);
3. rendere **amministratore** del canale creato prima [1] l'**utente del bot** creato [2], che di solito ha un nome come @NomeBot_bot;
4. avere un feed RSS sorgente.

La ricetta IFTTT va preparata come sotto:

1. l'**URL** del feed **RSS** sorgente;
2. l'**URL** della "**chiamata**" web che verrà eseguita da Maker, che ha una struttura di questo tipo https://api.telegram.org/bot174001122:AAREGg7eLdt8VqIVFTdNhH3mpLCvPgnerDM/sendMessage, dove **174001122:AAREGg7eLdt8VqIVFTdNhH3mpLCvPgnerDM** e il token del bot che vorrete usare;
3. il **metodo** da usare è ` POST `;
4. il **Content Type** da scegliere è ` application/x-www-form-urlencoded `;
5. il **corpo del messaggio** ha questa struttura tipo chat_id=@IlMioCanale&text= {{EntryTitle}} {{EntryUrl}}, dove il IlMioCanale è la parte finale dell'URL pubblico del canale. In "https://telegram.me/comunepalermonews" sarebbe "comunepalermonews".

![](http://i.imgur.com/srx8bji.png)

## Note
IFTTT funziona bene con un feed RSS che fa da trigger alle seguenti due condizioni:

* supera la [validazione](https://validator.w3.org/feed/);
* contiene URL univoci nei tag `<link>`