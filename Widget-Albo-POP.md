Questa pagina è In Costruzione.

Il _Widget Albo POP_ è un elemento da inserire all'interno di pagine web per mostrare avvisi provenienti da un albo pop o da un qualsiasi altro feed RSS. In particolare, ad ogni visualizzazione o refresh della pagina verrà mostrato un avviso selezionato casualmente dall'albo col quale è configurato il feed. 

Per inserire un widget Albo POP è possibile utilizzare la libreria [rss-tools](https://github.com/opendatahacklab/rss-tools) realizzata dall'[opendatahacklab](http://www.opendatahacklab.org). Per utilizzare questa libreria è necessario importarla dalla URL `http://www.opendatahacklab.org/rss-tools/js/rss-tools.js`. Solitamente questa operazione viene effettuata all'interno dell'elemento `head` inserendo la riga seguente:

    <script type="text/javascript" src="http://www.opendatahacklab.org/rss-tools/js/rss-tools.js"></script>

E` disponibile anche uno _stile css_ ufficiale per i widget albo pop all'indirizzo `http://opendatahacklab.org/commons/css/albopopwidget.css`, che è possibile comunque modificare senza restrizioni seguendo le istruzioni indicate nelle sezioni seguenti. L'importazione di stili esterni in pagine web deve essere posta necessariamente nell'elemento `head`come segue

    <link rel="stylesheet" type="text/css" href="http://opendatahacklab.org/commons/css/albopopwidget.css" />

