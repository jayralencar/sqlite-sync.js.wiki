Para executar comandos UPDATE existem 4 caminhos que podem facilitar sua vida. Semelhante ao <a href="https://github.com/JayrAlencar/sqlite-sync.js/wiki/Insert">Insert</a>
## 1 - SQL comum e síncrono
Este primeira forma é a mais básica de todas, que acontece de forma síncrona retornando <code>true</code> se for executado sem erro, e <code>false</code> se der erro durante a execução do sql.
<pre>
<code>
var update= sqlite.run("UPDATE myTable SET name = 'Jayr'");
</code>
</pre>
Você também pode passar os valores a serem inseridos por parâmetro em forma de array, semelhante ao <strong>prepare</strong>, veja:
<pre>
<code>
var update = sqlite.run("UPDATE myTable SET name = ? ",['Jayr']);
</code>
</pre>

## 2 - SQL comum assíncrono
Como o título diz a única diferença é a forma assíncrona usando a função <strong>runAsync</strong> e passando a função de retorno nos parâmetros, e esta função trará uma variável boolean. Veja:
<pre>
<code>
sqlite.runAsync("UPDATE myTable SET name = 'Jayr'", function(ok){
   console.log(ok);
});
</code>
</pre>
Você também pode passar os valores a serem inseridos por parâmetro em forma de array, semelhante ao <strong>prepare</strong>, veja:
<pre>
<code>
sqlite.runAsync("UPDATE myTable SET name = ? ",['Jayr'],function(ok){
   console.log(ok)
});
</code>
</pre>
## 3 - Apenas entidade e dados (síncrono)
Você informa só a entidade e os dados em um objeto JSON, sendo que as chaves do objeto devem ser iguais aos títulos das colunas da sua tabela no banco de dados, como terceiro parâmetro você deve passar a clausula where. veja um exemplo:
<pre>
<code>
var sqlite = require('sqlite-sync');

sqlite.connect('myDatabase.db');

//Criando tabela
sqlite.run("CREATE TABLE COMPANYS(ID  INTEGER PRIMARY KEY AUTOINCREMENT, NAME TEXT NOT NULL);");

//Alterando dados onde ID for igual a 1
var res = sqlite.update('COMPANYS',{NAME: "My Company"},{ID: 1});
console.log(res) /true or false
</code>
</pre>
Simples.
## 4 - Apenas entidade e dados (assíncrono)
Semelhante a anterior, só que neste caso deverá ser passado uma função de retorno.
<pre>
<code>
sqlite.update('COMPANYS',{NAME: "My Company"},{ID: 1},function(res){
   console.log(res) //last insert id
});
</code>
</pre>