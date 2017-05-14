Questa pagina è In Costruzione.

Il _Widget Albo POP_ è un elemento da inserire all'interno di pagine web per mostrare avvisi provenienti da un albo pop o da un qualsiasi altro feed RSS. In particolare, ad ogni visualizzazione o refresh della pagina verrà mostrato un avviso selezionato casualmente dall'albo col quale è configurato il feed. 

Per inserire un widget Albo POP è possibile utilizzare la libreria [rss-tools](https://github.com/opendatahacklab/rss-tools) realizzata dall'[opendatahacklab](http://www.opendatahacklab.org). Per utilizzare questa libreria è necessario importarla dalla URL `http://www.opendatahacklab.org/rss-tools/js/rss-tools.js`. Solitamente questa operazione viene effettuata all'interno dell'elemento `head` della pagina. Di seguito riportiamo un esempio:

    <html>
      <head>
        <title>Albo POP Widget Example</title>
        *<script type="text/javascript" src="http://www.opendatahacklab.org/rss-tools/js/rss-tools.js"></script>*
      </head>
    ...