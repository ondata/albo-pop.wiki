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
  for(var key in data.results.collection1){
   
    var newtitle = {
    "href": data.results.collection1[key].href ,
    "text": data.results.collection1[key].title 
    }
    data.results.collection1[key].title = newtitle;
        
  }

  return data;
}
```