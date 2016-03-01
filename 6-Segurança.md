# SQLCipher

SQLCipher é uma extensão do SQLite que fornece de forma transparente criptografia para banco de dados.

Benefícios:

* Criptografia AES de 256bits
* Open Source, e em constante evolução
* Suporta as mesmas funções do SQLite padrão do Android

Contras:
* Tamanho do APK pode aumentar substancialmente, exemplo: 2-3MB por arquitetura
* O desempenho do banco pode diminuir um pouco
* É preciso gerenciar de forma segura a chave de criptografia.

Veja uma comparação de um teste simples entre o banco com criptografado e não criptografado.

<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/mecanisms/database/encryption_off.png" width="300">

<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/mecanisms/database/encryption_on.png" width="300">

## Adicionando ao projeto:

No **build.gradle** do seu módulo adicione a seguinte dependência:

```groovy
dependencies {
    compile 'net.zetetic:android-database-sqlcipher:3.3.1-2'
}
```
## Substituindo seu banco SQLite para SQLCipher

Substitua seu imports do SQLite padrão do Android

```java
import android.database.Cursor; 
import android.database.DatabaseUtils; 
import android.database.SQLException; 
import android.database.sqlite.SQLiteDatabase;
```
pelas classes do SQLCipher

```java
import net.sqlcipher.Cursor; 
import net.sqlcipher.DatabaseUtils; 
import net.sqlcipher.SQLException; 
import net.sqlcipher.database.SQLiteDatabase;
```

Agora toda vez que você utilizar o método getWritableDatabase() é preciso passar a chave de criptografia:

```java
getWritableDatabase('my_secure_key')
```
E por último é importante que você execute a inicialização do SQLCipher e somente uma vez, antes de qualquer chamada ao banco de dados.

```java
SQLiteDatabase.loadLibs(context);
```