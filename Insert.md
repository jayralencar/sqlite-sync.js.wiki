Para executar um INSERT no sqlite-sync existem quatro caminhos diferentes, dois síncronos e dois assíncronos. Em dois deles você só precisa informar a entidade e os dados que serão inseridos em forma de objeto JSON.
## 1 - SQL comum e síncrono
Este primeira forma é a mais básica de todas, que acontece de forma síncrona retornando a chave primaria do item inserido <strong>last_insert_rowid()</strong>. Veja:
<pre>
<code>
var sqlite = require('sqlite-sync');
sqlite.connect('myDatabase.db');
var id = sqlite.run("INSERT INTO myTable (name) VALUES ('Jayr')");
</code>
</pre>
Você também pode passar os valores a serem inseridos por parâmetro em forma de array, semelhante ao <strong>prepare</strong>, veja:
<pre>
<code>
var sqlite = require('sqlite-sync');
sqlite.connect('myDatabase.db');
var id = sqlite.run("INSERT INTO myTable (name) VALUES (?)",['Jayr']);
</code>
</pre>

## 2 - SQL comum assíncrono
Como o título diz a única diferença é a forma assíncrona usando a função <strong>runAsync</strong> e passando a função de retorno nos parâmetros, e esta função trará o id do último insert. Veja:
<pre>
<code>
var sqlite = require('sqlite-sync');
sqlite.connect('myDatabase.db');
sqlite.runAsync("INSERT INTO myTable (name) VALUES ('Jayr')", function(id){
   console.log(id);
});
</code>
</pre>
Você também pode passar os valores a serem inseridos por parâmetro em forma de array, semelhante ao <strong>prepare</strong>, veja:
<pre>
<code>
var sqlite = require('sqlite-sync');
sqlite.connect('myDatabase.db');
sqlite.runAsync("INSERT INTO myTable (name) VALUES (?)",['Jayr'],function(id){
   console.log(id)
});
</code>
</pre>
## 3 - Apenas entidade e dados (síncrono)
Você informa só a entidade e os dados em um objeto JSON, sendo que as chaves do objeto devem ser iguais aos títulos das colunas da sua tabela no banco de dados veja um exemplo:
<pre>
<code>
var sqlite = require('sqlite-sync');

sqlite.connect('myDatabase.db');

//Criando tabela
sqlite.run("CREATE TABLE COMPANYS(ID  INTEGER PRIMARY KEY AUTOINCREMENT, NAME TEXT NOT NULL);");

//Inserindo dados
var id = sqlite.insert('COMPANYS',{ID: 1, NAME: "My Company"});
console.log(id)//Last insert id
</code>
</pre>
Simples.
## 4 - Apenas entidade e dados (assíncrono)
Semelhante a anterior, só que neste caso deverá ser passado uma função de retorno.
<pre>
<code>
sqlite.insert('COMPANYS',{ID: 1, NAME: "My Company"},function(id){
   console.log(id) //last insert id
});
</code>
</pre>