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

