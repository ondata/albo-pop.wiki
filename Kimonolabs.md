# Ricette
## Come modificare la data di pubblicazione per renderla standard RSS

[![Imgur](http://i.imgur.com/Exv4oIS.png)](https://www.youtube.com/watch?v=WZPXcJNbScQ)

```javascript
// questa funzione converte il formato data da "11/12/2015" a "Fri, 11 Dec 2015 00:00:00 GMT", che è quello standard per gli RSS
for(var key in data.results.collection1){
    var oldData = data.results.collection1[key].pubDate;
    var arr = oldData.split('/');
    var newData = arr[2]+'-'+arr[1]+'-'+arr[0];
    var nuovadata = ((new Date(newData)).toUTCString());
    data.results.collection1[key].pubDate = nuovadata;
  }
  
```

## Modificare l'output di kimono in modo che title e link del feed RSS siano correttamente mappati

```javascript
function transform(data) {
  // filter functions are passed the whole API response object
  // you may manipulate or add to this data as you want

  // query parameters exist in the global scope, for example:
  // http://www.kimonolabs.com/apis/<API_ID>/?apikey=<API_KEY>&myparam=test
  // query.myparam == 'test'; // true
  
 
  for(var key in data.results.collection1){
   
    var newtitle = {
    "href": "http://pubblicazioni.saga.it/publishing/AP/docDetail.do?docId%3D"+resid[1]+"%26org%3Dpedara",
    "text": data.results.collection1[key].title 
    }
    data.results.collection1[key].title = newtitle;
        
  }

  return data;
}
```