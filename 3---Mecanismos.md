# Flavors

Flavors permite criar versões (ou sabores) diferentes para a aplicação, exemplos:

* Criar versões de teste, homologação e produção, e manter as 3 versões instaladas no device.
* Criar versões customizadas para cada cliente, mudando apenas os arquivos de recursos, como layout, imagens, cores, strings, etc.

O projeto por padrão vem com a seguinte estrutura:

* /app/src/main/res
* /app/src/main/java
* /app/src/main/AndroidManifest.xml

Quando se cria os flavors de homologação e produção são criados as duas estruturas abaixo:

Ex: Flavor **hmg**:

* /app/src/**hmg**/res
* /app/src/**hmg**/java
* /app/src/**hmg**/AndroidManifest.xml

Ex: Flavor **prod**

* /app/src/**prod**/res
* /app/src/**prod**/java
* /app/src/**prod**/AndroidManifest.xml

Exemplo de como configurar flavors no arquivo _build.gradle_ do módulo.

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/mecanisms/flavors/flavors01.png)

O flavor também permite a criação de atributos personalizados, que podem ser acessados através da classe BuildConfig, exemplo:

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/mecanisms/flavors/flavors02.png)

Resultado da classe BuildConfig:

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/mecanisms/flavors/flavors03.png)

Os flavors funcionam com herança: se uma certa propriedade não for declarada em um dos flavors, será considerada a propriedade declarada na seção **defaultConfig** do _build.gradle_. 

O mecanismo de flavors também realiza o merge do arquivo de Manifest do projeto. Com isso não é preciso duplicar as configurações do arquivo principal.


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

O mecanismo de Push Notification consiste em tratar de forma escalável diversos tipos de push notifications enviados pelo backend.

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
