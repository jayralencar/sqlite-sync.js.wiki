Para usar o comando SELECT no sqlite-sync existem dois caminhos diferentes, o síncrono e o assíncrono.
## 1 - Síncrono 
Desta forma será retornado um array de objetos json com os registros retornados do banco de dados:
<pre>
<code>
var sqlite = require('sqlite-sync');
sqlite.connect('myDatabase.db');
var rows = sqlite.run("SELECT * FROM myTable");
conosole.log(rows);
</code>
</pre>
Você também pode passar as clausulas where por parâmetro em um array, sendo que as referencias <strong>?</strong> no SQL serão substituídas na sequencia dos índices do array, da seguinte maneira:
<pre>
<code>
var rows = sqlite.run("SELECT * FROM myTable WHERE id = ? AND name = '?' ",[3, 'name']);
//SELECT * FROM myTable WHERE id = 1 AND name = 'name'
conosole.log(rows);
</code>
</pre>

***

## 2 - Assíncrono
A diferença do método assíncrono é que você deve passar uma função de retorno (callback) como último parâmetro e deve usar a função <strong>runAsync(sql,[options], callback)</strong>. Veja:
<pre>
<code>
var sqlite = require('sqlite-sync');
sqlite.connect('myDatabase.db');
sqlite.runAsync("SELECT * FROM myTable", function(rows){
    conosole.log(rows);
});
</code>
</pre>
Você também pode passar as clausulas where por parâmetro em um array, sendo que as referencias <strong>?</strong> no SQL serão substituídas na sequencia dos índices do array, da seguinte maneira:
<pre>
<code>
var sqlite = require('sqlite-sync');
sqlite.connect('myDatabase.db');
sqlite.runAsync("SELECT * FROM myTable WHERE id = ? AND name = '?' ",[1,'name'] ,function(rows){
    conosole.log(rows);
});
</code>
</pre>