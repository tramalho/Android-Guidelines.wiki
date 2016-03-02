[**BuildTypes + Flavors**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/3---Mecanismos#buildtypes--flavors)  
[**Logging**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/3---Mecanismos#logging)  
[**Push Notification**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/3---Mecanismos#push-notification)  
[**Assincronismo**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/3---Mecanismos#assincronismo)  
[**Armazenamento**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/3---Mecanismos#armazenamento)  
[**Integração com Backend**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/3---Mecanismos#integra%C3%A7%C3%A3o-com-backend)

# BuildTypes + Flavors

BuildType é a versão da build (apk) que é gerada do aplicativo, geralmente debug (desenvolvimento) e release (produção / publicação). É possível criar quantos BuidTypes forem necessários.

Através dos Flavors, é possível criar versões (ou sabores) diferentes para a aplicação.

Com a combinação dos dois, é possível:

* Criar versões customizadas para cada cliente, mudando apenas os arquivos de recursos, como layout, imagens, cores, strings, etc. Exemplo: uma versão "free" e outra versão "pro" do mesmo aplicativo.
* Criar versões de teste, homologação, produção e manter as 3 versões instaladas no device.

O projeto por padrão vem com a seguinte estrutura:

* /app/src/main/java
* /app/src/main/res
* /app/src/main/AndroidManifest.xml

Nesse exemplo, vamos considerar duas versões do aplicativo. Nesse caso, são criados as duas estruturas abaixo:

Ex: Flavor **free**:

* /app/src/**free**/java
* /app/src/**free**/res
* /app/src/**free**/AndroidManifest.xml

Ex: Flavor **pro**

* /app/src/**pro**/java
* /app/src/**pro**/res
* /app/src/**pro**/AndroidManifest.xml

Exemplo de como configurar BuildTypes e Flavors no arquivo _build.gradle_ do módulo (app/build.gradle):

```groovy
android {
   defaultConfig{
      applicationId 'com.ciandt.sample.referenceapplication'
   }

   buildTypes {
      debug {
         applicationIdSuffix ".debug"
      }
      release {
         ... //configuração do ProGuard, por exemplo
      }
   }

   produtFlavors {
      free {
         'com.ciandt.sample.referenceapplication.free'
      }
      pro {
         'com.ciandt.sample.referenceapplication.pro'
      }
   }
}
```

Tanto o BuildType quanto o Flavor, permitem a criação de atributos personalizados, através da utilização do método do Gradle _buildConfigField_:

```groovy
buildTypes {
   debug {
      ...
      buildConfigField("int", "LOG_LEVEL", "1")
      buildConfigField("String", "DEFAULT_HOST", "\"api.parse.com/1\"")
   }
   release {
      ...
      buildConfigField("int", "LOG_LEVEL", "0")
      buildConfigField("String", "DEFAULT_HOST", "\"api.parse.com/prod/1\"")
   }
}

produtFlavors {
   free {
      ...
      buildConfigField("String", "ANALYTICS_TRACK_ID", "\"UA-000000-01\"")
   }
   pro {
      ...
      buildConfigField("String", "ANALYTICS_TRACK_ID", "\"UA-000000-02\"")
   }
}
```

Esses atributos podem ser acessados através da classe _BuildConfig_, gerada automaticamente (não deve ser alterada):

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/mecanisms/flavors/build_config.png)

A combinação do BuildType + Flavor resulta no Build Variant. Basta selecionar para gerar a versão desejada do aplicativo:

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/mecanisms/flavors/build_variants.png)

Ao alterar o Build Variant, automaticamente a classe _BuildConfig_ é gerada novamente com as respectivas configurações selecionadas.

Os Flavors funcionam com herança, ou seja, se uma certa propriedade não for declarada em um dos Flavors, será considerada a propriedade declarada na seção **defaultConfig** do _build.gradle_. As propriedades definidas no defaultConfig, são pertinentes à todos os Build Variants.

A codificação comum à todos os Flavors, deve ficar na pasta "main", de modo que possa ser reutilizado por todos os Flavors. Caso haja customização de telas e fluxos, essa codificação deverá ser feita individualmente em cada Flavor e armazenada dentro das respectivas pastas (Flavors).

No Android, só é possível sobrescrever resources (xml's, imagens). Codificação Java, não é possível duplicar ou sobrescrever, ou seja, uma classe com um determinado package deve existir unicamente dentro da pasta "main" (código reutilizável do aplicativo) ou dentro das pastas (Flavors) que se aplique (codificação específica de cada Flavor). Nos casos onde a classe (tela, fluxo) se aplicar em mais de um Flavor e cada Flavor possuir sua implementação, o nome dessa classe + package, por boa prática, poderão / deverão ser os mesmos. Veja abaixo:

```
android-guidelines
- app > src
  - main <- pasta default (codificação reutilizável)
    - java
      - com.ciandt.sample.referenceapplication
        - MainActivity.java <- tela comum (codificação reutilizável)
        - DetailActivity.java <- tela comum (codificação reutilizável)
    - res
      - layout
        - activity_main.xml <- tela comum (codificação reutilizável)
        - activity_detail.xml <- tela comum (codificação reutilizável)
    - AndroidManifest.xml <- MainActivity e DetailActivity
  - free
    - java
      - com.ciandt.sample.referenceapplication
        - SecondActivity.java <- tela customizada free
        - ThirdActivity.java <- tela específica free
    - res
      - layout
        - activity_second.xml <- tela customizada free
        - activity_third.xml <- tela específica free
      - values
        - styles.xml <- styles (paleta cores) free
    - AndroidManifest.xml <- SecondActivity e ThirdActivity
  - pro
    - java
      - com.ciandt.sample.referenceapplication
        - SecondActivity.java <- tela customizada pro
    - res
      - layout
        - activity_second.xml <- tela customizada pro
      - values
        - styles.xml <- styles (paleta cores) pro
    - AndroidManifest.xml <- SecondActivity
```

# Logging

O mecanismo de Log consiste em encapsular a classe nativa de Log Android para que seja possível a implementação de regras para habilitar / desabilitar logs e controlar sua persistência.
A classe de Log expõe métodos para expor mensagens de Log em 5 diferentes níveis:

* DEBUG
* INFO
* WARN
* ERROR
* NONE

O nível de log da aplicação é controlado pela variável de ambiente **LOG_LEVEL** que é gerada em tempo de compilação no arquivo _**BuildConfig.java**_ baseada nas variáveis de build definidas no arquivo _**build.gradle**_ através do mecanismo de Flavors.

A persistência das mensagens de log também pode ser configurada alterando o valor da variável de configuração **LOG_OUTPUT** (também nas variáveis de build de cada flavor no arquivo _**build.gradle**_). Esta variável pode receber dois valores:

* _STANDARD_OUTPUT_ (valor default): as mensagens de log serão direcionadas para a saída padrão de logs do framework e sua persistência depende do tamanho do buffer de log do dispositivo. Quando o buffer estourar, as mensagens mais antigas serão sobrescritas. O tamanho do buffer varia entre os dispositivos.

* _FILE_: As mensagens de logs serão enviadas para um arquivo dentro do armazenamento externo do dispositivo. Este arquivo permanece no device até ser removido manualmente. Esta opção deve ser usada com cautela, uma vez que ela pode prejudicar o armazenamento do dispositivo do usuário. Recomenda-se que ela seja usada apenas em fase de desenvolvimento em situações em que o desenvolvedor não tem acesso imediato ao log do dispositivo ou em situações em que a mensagem de log sozinha estoura o limite de caracteres para  mensagens individuais (este limite varia entre os dispositivos)

A classe de Log implementando o mecanismo acima pode ser encontrada no pacote [infrastructure](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/tree/master/app/src/main/java/com/ciandt/sample/referenceapplication/infrastructure) da aplicação de referência. Perceba que esta classe já está integrada com o mecanismo de Flavors descrito anteriormente. Portanto, fique atento ao arquivo [build.gradle](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/app/build.gradle), que contém a configuração correta dos níveis de logs para cada flavor.

# Push Notification

## Setup

Push notifications são mensagens enviadas para o dispositivo do usuário e tratadas por algum aplicativo registrado para trata-las. Também é possível enviar _upstream_ pushes, isto é, pushes originados do dispositivo com destino ao backend. No entanto, esta é uma forma incomum de se utilizar push notifications e, portanto, não será tratada nesta arquitetura de referência.

A comunicação entre dispositivo, backend e GCM (Google Cloud Messaging) é demonstrada na figura abaixo:

![](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/wiki_images/mecanisms/push_notification/push_notification_architecture.png)

Portanto, o servidor de push notification (pode ser o próprio backend do aplicativo) envia o push notification para o GCM e, este sim, redireciona-o para o dispositivo do usuário.

Antes de começar, você precisa criar um projeto no Google Developers Console e habilitar o GCM para este projeto. Para isto, basta seguir o [wizard](https://developers.google.com/mobile/add) de criação de projetos.

Com o projeto criado no Google Developers Console, é hora de voltar os olhos para o _client side_. 
Para que seu aplicativo esteja apto a receber _pushes_, é necessário um setup inicial. Este setup consiste em registrar o dispositivo no GCM e no backend para que estes identifiquem os dispositivos alvos do push.

Normalmente, este registro é feito no primeiro momento a partir do qual se deseja receber push notifications (primeiro launch da app, após login, etc).

O processo de registro para push notifications está implementado na arquitetura de referência e está localizado no package [notification.setup](https://github.com/CIT-SWAT/Android-Guidelines/tree/master/app/src/main/java/com/ciandt/sample/referenceapplication/notification/setup). As entidades envolvidas neste processo são:

* [GcmRegistrationService.java](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/app/src/main/java/com/ciandt/sample/referenceapplication/notification/setup/GcmRegistrationService.java): Responsável por obter o token de registro do GCM e enviá-lo ao backend. Também se certifica de salvar o token localmente para que não seja mais necessário acessar o GCM para obtê-lo novamente.

* [GcmInstanceIDListenerService.java](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/app/src/main/java/com/ciandt/sample/referenceapplication/notification/setup/GcmInstanceIDListenerService.java): Responsável por tratar renovação de token do GCM. Quando isso acontece, este serviço é invocado automaticamente pelo framework e, então, o [GcmRegistrationService.java](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/app/src/main/java/com/ciandt/sample/referenceapplication/notification/setup/GcmRegistrationService.java) deve ser invocado para obter um novo token do GCM.

O guia completo para setup de push notification pode ser encontrado na [documentação](https://developers.google.com/cloud-messaging/android/start) oficial da Google.

## Tratamento de Push Notification

O mecanismo de Push Notification consiste em tratar de forma escalável diversos tipos de push notifications enviados pelo backend. Inicialmente, o mecanismo está preparado para tratar push notifications do tipo _**sync**_ e do tipo _**alert**_. 
Pushes do tipo _**sync**_ devem ser tratados executando uma ação em background de forma silenciosa, ou seja, o usuário não saberá que um push chegou naquele momento. Um exemplo de push do tipo sync pode ser um sincronização que a app precisa fazer devido a uma alteração de dados no backend originada de outra fonte (usuário alterou dados cadastrais pelo site, por exemplo) 
Pushes do tipo _**alert**_ podem ou não executar uma ação em background mas devem, obrigatoriamente, notificar o usuário de sua execução. Exemplo: trial expirando, alguma promoção de interesse do usuário, etc.

Este é um dos mecanismos que podem acessar diretamente a camada **Business** para obter os dados. Isto porque ele utiliza [IntentService](http://developer.android.com/reference/android/app/IntentService.html) para processar os pushes e este já contém o processamento em background assíncrono fornecido pela camada **Manager**.

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/mecanisms/push_notification/mecanism_push_notification.png)

# Assincronismo

O mecanismo de assincronismo é implementado na camada **Manager**. Este mecanismo é responsável por receber uma requisição da **UI**, criar uma thread separada para a execução da mesma, delegar a execução para a camada **Business** e devolver o resultado para a **UI** na forma de callback. O design deste mecanismo está ilustrado abaixo:

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/mecanisms/asynchronism/mecanism_asynchronism.png)

# Armazenamento

No Android temos 3 opções de armazenamento:

* File system
* Shared Preferences
* SQLite

Saber quando utilizar cada um deles é crucial para uma boa manutenibilidade do código:
* **SharedPreferences**: utilize quando precisar gravar dados simples do tipo chave/valor. Possui limitação de 100KB.  
Ex. Preferências do aplicativo, timestamp de obtenção de token de API, flags indicando que o usuário já visualizou um determinado tutorial ou passou por certo fluxo, etc.

* **SQLite**: utilize o SQLite para armazenar dados inerentes às entidades de seu modelo de negócio.  
Ex. Para um aplicativo de força de vendas, os dados dos clientes como nome, endereço, telefone, etc devem ser armazenados em uma tabela do SQLite e mapeados em uma entidade do seu modelo de negócio, como por exemplo uma classe **_Customer_**.  
Idealmente, cada entidade tem uma tabela no SQLite para armazenar seus dados.

    A implementação do acesso ao SQLite pode ocorrer de duas maneiras:
    * **Acesso direto** (através da classe [SQLiteDatabase](http://developer.android.com/reference/android/database/sqlite/SQLiteDatabase.html)):  
    Esta forma deve ser escolhida se:
        1. Você tem certeza de que o banco de dados da aplicação não será compartilhado entre outras aplicações do telefone.
        2. Você não pretende utilizar [SyncAdapter](https://developer.android.com/training/sync-adapters/index.html) para sincronização de dados no projeto.
        3. Você não pretende usar [CursorLoader](http://developer.android.com/reference/android/content/CursorLoader.html) para carregamento de dados do SQLite em background.

    * **Através de [ContentProvider](http://developer.android.com/reference/android/content/ContentProvider.html)**:  
    Utilize esta opção se as condições para se usar o acesso direto não foram totalmente satisfeitas.  
    As práticas, design e organização de código recomendadas para a implementação do ContentProvider podem ser encontradas na Aplicação de Referência.

    **Versionamento do banco**:

    Versionar o banco de dados é uma prática importante para impedir que problemas graves como perda de dados do aplicativo ou mesmo um crash aconteçam em produção ao subir para a loja um update em que houve alteração na estrutura do banco de dados do aplicativo (adição/remoção de colunas ou tabelas, alteração de nomes de colunas, etc).

    Sempre que alguma alteração na estrutura do banco de dados ocorrer, o desenvolvedor deve se certificar de incrementar a versão do banco. Dessa forma, ao tentar acessar um banco de dados cuja versão atual difere da já existente no dispositivo do usuário (que acontece após um update do aplicativo), o sistema chama a callback **[onUpgrade](http://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper.html#onUpgrade(android.database.sqlite.SQLiteDatabase,%20int,%20int))** da classe que representa o banco de dados (classe que extende de [SQLiteOpenHelper](http://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper.html)). Esta callback receberá em seus parâmetros a versão atual do banco (contido no dispositivo do usuário) e a versão atual do banco (versão que aplicativo espera acessar). Baseado nestes dados, o desenvolvedor deve executar os comandos SQL apropriados para alterar a estrutura do banco de dados (sem prejudicar os dados já contidos no banco, a não ser que estes não façam mais sentido).

* **File System**: o sistema de arquivos do dispositivo pode ser utilizado para armazenar arquivos criados pela aplicação ou dados serializados. Arquivos nesta área são criados utilizando a classe [File](http://docs.oracle.com/javase/7/docs/api/java/io/File.html) nativa do Java.  
    O armazenamento usando o File System se divide em duas categorias:
    * **Armazenamento Interno**: área privada à aplicação. Deve ser utilizada para armazenar dados privados ou que interessam somente à aplicação como imagens adicionais baixadas para serem mostradas dentro do aplicativo, arquivos JSON que contém alguma configuração inicial do aplicativo, etc . Esta área também é utilizada como área de cache padrão do framework. Ao desinstalar o aplicativo, todos os dados salvos nesta área são removidos.

    * **Armazenamento externo**: pode ser uma mídia de armazenamento removível (como um cartão SD por exemplo) ou a própria memória FLASH do telefone (muitos dispositivos dividem a memória permanente do telefone - quando não suportam mídia externa - em memória Interna e Externa) . Esta área é acessível por qualquer aplicativo do telefone e pode ser visualizada/modificada pelos usuários se eles habilitarem o "_Armazenamento em Massa USB_" ao conectar o dispositivo a um computador por um cabo USB.  
    _**ATENÇÃO**: Se o usuário habilita esta configuração, o armazenamento externo pode ficar indisponível para os aplicativos em alguns dispositivos (enquanto o telefone estiver conectado)._  
    Nesta área, é possível salvar arquivos para serem mantidos no dispositivo do usuário mesmo depois do aplicativo ser desinstalado.
    Esta área deve ser utilizada para armazenar arquivos que não impedem o funcionamento normal da aplicação ou arquivos criados pelo próprio usuário usando o aplicativo: Ex.: vídeos ou imagens baixados durante o uso da aplicação e que podem ser baixados novamente, se necessário; fotos/vídeos/notas criados pelo usuário durante o uso do aplicativo.

Para saber mais sobre os tipos de armazenamento e suas características, visite a documentaçãp oficial [aqui](http://developer.android.com/guide/topics/data/data-storage.html) e [aqui](http://developer.android.com/training/basics/data-storage/files.html).

# Integração com Backend

O mecanismo de Integração com Backend é responsável por efetuar um conexão com um servidor e devolver a resposta para o cliente na forma de um _**OperationResult**_. Este objeto poderá conter um erro (na forma de inteiro) ou um _**JSON**_ resultante do retorno do backend. 

A classe responsável por efetuar a conexão e devolver o retorno é a _**BackendIntegrator**_. Instâncias desta classe são construídas passando um objeto **_Context_** para seu construtor. O método responsável por efetuar a operação solicitada é o **_execute_**. Este método recebe um objeto **_ConnectionParameters_** contendo todas as configurações da conexão como _endpoint, connection timeout, parâmetros da requisição_, etc. Objetos desta classe (**_ConnectionParameters_**), por sua vez, são construídas através de sua fábrica **_ConnectionParameters.Builder_**. Após configurar todos os parâmetros desejados através de seus **_setters_**, basta chamar o método **_build()_** para construir uma instância da **_ConnectionParameters_** pronta para ser passada ao **_BackendIntegrator.execute_**.

Este mecanismo é implementado na camada repository e fica dentro do pacote [network](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/tree/master/app/src/main/java/com/ciandt/sample/referenceapplication/repository/network) da Aplicação de Referência. Customize-o para as necessidades do seu projeto.

Design:

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/mecanisms/backend_access/mecanism_backend_access.png)