## Pubblicare su un canale Telegram

La sintassi tipo è questa
```
curl -X POST "https://api.telegram.org/bot[TOKEN_DEL_BOT]/sendMessage" -d "chat_id=@[Nome_del_canale]&text= Testo da inviare seguito, se volete da URL http://www.miosito.it/Pratica_1453710103829/"
```

## Ricevere uno short URL da bit.ly

    curl https://api-ssl.bit.ly/v3/shorten?access_token=YOUR_OAUTH_TOKEN&longUrl=http://156.54.128.62/sgjato/mc/mc_p_dettaglio.php?id_pubbl=1765&format=txt

Restituirà l'URL breve http://bit.ly/1UQC149

Il **token** si può generare da qui https://bitly.com/a/oauth_apps

