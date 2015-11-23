Outros comandos SQL podem ser rodados com <strong>run(sql,[options])</strong> ou <strong>runAsync(sql,[options], callback)</strong>, exemplo:
<pre>
<code>
var sqlite = require('sqlite-sync');
sqlite.connect('myDatabase.db');

//Criando tabela
sqlite.run("CREATE TABLE COMPANYS(ID  INTEGER PRIMARY KEY AUTOINCREMENT, NAME TEXT NOT NULL);");
</code>
</pre>