[**Conexão HTTPS e SSL**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/6-Seguran%C3%A7a#conex%C3%A3o-https-e-ssl)

[**SQLCipher**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/6-Seguran%C3%A7a#sqlcipher) 

[**SharedPreferences**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/6-Seguran%C3%A7a#security-sharedpreferences) 
 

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
                .enableSecurity(true)
                .operationMethod(ConnectionParameters.OperationMethod.GET)
                .urlParameters(urlParameters)
                .build();

```

É importante observar, que se o certificado SSL expirar, é preciso atualizar na aplicação com nova chave pública.

# SQLCipher

SQLCipher é uma extensão do SQLite que fornece de forma transparente criptografia para banco de dados.

**Motivações:**

* Salvar dados pessoais do usuário na aplicação.
* Salvar dados sensíveis para o cliente.
* Aplicações que não possuem token, e é preciso salvar os dados de acesso na aplicação. 

**Benefícios:**

* Criptografia AES de 256bits
* Open Source, e em constante evolução
* Suporta as mesmas funções do SQLite padrão do Android

**Contras:**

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
public static SQLiteDatabase getDatabase(final Context context) {
        DatabaseSQLCipher sqlCipher = new DatabaseSQLCipher(context);
        SQLiteDatabase database = sqlCipher.getWritableDatabase(getKeyDataBase(context));
        return database;
}
```

Confira a implementação completa da classe [DatabaseSQLCipher](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/app/src/main/java/com/ciandt/sample/referenceapplication/repository/database/DatabaseSQLCipher.java).

E por último, é importante que você execute o carregamento das libs do SQLCipher antes da primeira chamada ao banco de dados.

```java
SQLiteDatabase.loadLibs(context);
```

# Security SharedPreferences

## Introdução
Para armazenar dados simples do tipo chave/valor utilizamos o [SharedPreferences](http://developer.android.com/reference/android/content/SharedPreferences.html). E alguns dados à serem armazenados são sensíveis, ou seja, devem ser protegidos. Para isso criptografamos nosso [SharedPreferences](http://developer.android.com/reference/android/content/SharedPreferences.html).

A partir da API 18 foi incorporado ao Android o mecanismo [KeyStore](http://developer.android.com/training/articles/keystore.html). Nele podemos guardar nossas **chaves de criptografia** de uma forma segura. Para API's menores que 18 não temos esse mecanismo, devemos utilizar outras formas tais como: Salvar hardcoded ou ter algum serviço para retorná-lo, etc.

A classe [SecurityPreferences](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/app/src/main/java/com/ciandt/sample/referenceapplication/infrastructure/SecurityPreferences.java) é onde implementamos o mecanismo de criptografia do [SharedPreferences](http://developer.android.com/reference/android/content/SharedPreferences.html).

## Funcionamento

A key precisa ser criptografada usando uma criptografia simétrica, ou seja, o resultado deve ser o mesmo após passado pelo algorítimo de criptografia para que possamos busca-lá, já nosso valor, que é o dado mais sensível é utilizado uma criptografia assímetrica, ou seja, seu resultado muda cada vez que passamos ele pelo algoritimo.

#### Salvar dados

<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/seguranca/save_shared_preference.png"/>

#### Recuperar dados

<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-
Guidelines/master/wiki_images/seguranca/get_shared_preference.png"/>

### Resultado
Sem criptografia:

```
<string name="user">androiduser@ciandt.com</string>
```

Com criptogria:

```
<string name="S5VcIwx80kCs3quWfhy9mg==">hXVzk4+cv0c+a49LRj9aoQ7IIYGolHhW7rbp7RUA01X0FmDz5n50KLxhVr2gatSencl1viDhWlSz
JDm430AhvGSp0eIyM+zcVIZXe7nMg/7CysmWwuDMqrr9I5iLfHgjcIarwmpXjLy5DWdfiyALjPZD
z8oqU77iOg+9DO+jpETlpNVnAodq1JQ1qVJvpAGDN2dQ8fln5QmAirrMRH6DWbXOYshJg7bT2Elk
i4BEhjIXZSPutCSe0t6c4X1BMOr70Tcnscrh6GztAIZspkW9hzzcIeOpPi19wEG9Ou8CB5wOwR6I
ISnWjRHg1kAJ06hleoGkVopKLhUN5Ax1m6VqNA==
    </string>
```

## Utilização

Na classe de [Constantes](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/app/src/main/java/com/ciandt/sample/referenceapplication/infrastructure/Constants.java) dentro de SecurityKeys alterar o valor das seguintes constantes:

```java
String ALIAS; // Nome do alias para o KeyStore

String PREFERENCE_NAME; // Nome do SharedPreference

String GENERIC_KEY; // Chave de criptografia utilizada em Api's < 18

```
Feito isso basta instanciar a classe e utilizar os métodos, como por exemplo:

```java
// Salvar uma string
storeString("key", "value");

// Recuperar o valor de uma key
getStoredString("key");
```