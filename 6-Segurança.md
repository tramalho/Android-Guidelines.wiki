[**Conexão HTTPS e SSL**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/6-Seguran%C3%A7a#conex%C3%A3o-https-e-ssl)

[**SQLCipher**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/6-Seguran%C3%A7a#sqlcipher)  

# Conexão HTTPS e SSL

Se sua aplicação tem integração com backend que possui conexão segura, ou seja HTTPS, você precisa validar o certificado e o hostname.

A classe [BackendIntegrator](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/app/src/main/java/com/ciandt/sample/referenceapplication/repository/network/BackendIntegrator.java) já possuiu toda implementação necessária. Vamos aos passos para configurar uma conexão segura:

* Definir sua chave pública do certificado na classe [BackendIntegrator](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/app/src/main/java/com/ciandt/sample/referenceapplication/repository/network/BackendIntegrator.java#L44)

```java
 private static final List<String> certs = Collections.singletonList("my_backend_certificates");
```

* Habilitar a conexão segura no [ConnectionParameters](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/app/src/main/java/com/ciandt/sample/referenceapplication/repository/network/ConnectionParameters.java):

```java
final ConnectionParameters connectionParams = new ConnectionParameters.Builder()
                .scheme(ConnectionParameters.Scheme.HTTPS)
                .endpoint(NetworkConstants.Endpoints.LOGIN)
                .operationMethod(ConnectionParameters.OperationMethod.GET)
                .urlParameters(urlParameters)
                .build();

```

É importante observar, que se o certificado SSL expirar, é preciso atualizar na aplicação com nova chave pública.

# SQLCipher

SQLCipher é uma extensão do SQLite que fornece de forma transparente criptografia para banco de dados.

Benefícios:

* Criptografia AES de 256bits
* Open Source, e em constante evolução
* Suporta as mesmas funções do SQLite padrão do Android

Contras:
* Tamanho do APK pode aumentar substancialmente, exemplo: 2-3MB por arquitetura
* O desempenho das consultas pode diminuir um pouco
* É preciso gerenciar de forma segura a chave de criptografia.

Veja uma comparação de um teste simples entre o banco sem criptografia e com criptografia.

<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/mecanisms/database/encryption_off.png" width="300">

<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/mecanisms/database/encryption_on.png" width="300">

## Adicionando ao projeto:

Antes de configurar o SQLCipher, você precisa configurar o NDK em seu projeto:

* Clique com o botão direito em seu módulo e selecione **Open Module Settings**, em SDK Location verifique se o NDK está configurado conforme a imagem abaixo:

<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/mecanisms/database/ndk_config.png" width="600">

Caso ainda não tenha o NDK, o Android Studio te oferece a opção de download, veja abaixo:

<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/mecanisms/database/ndk_download.png" width="600">

Depois de configurado o NDK, acesse o **build.gradle** do seu módulo e adicione a seguinte dependência:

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
import android.database.sqlite.SQLiteOpenHelper;
```
pelas classes do SQLCipher

```java
import net.sqlcipher.Cursor; 
import net.sqlcipher.DatabaseUtils; 
import net.sqlcipher.SQLException; 
import net.sqlcipher.database.SQLiteDatabase;
import net.sqlcipher.database.SQLiteOpenHelper
```

Agora toda vez que você utilizar o método getWritableDatabase() é preciso passar a chave de criptografia:

```java
getWritableDatabase('my_secure_key')
```
E por último, é importante que você execute o carregamento das libs do SQLCipher antes da primeira chamada ao banco de dados.

```java
SQLiteDatabase.loadLibs(context);
```