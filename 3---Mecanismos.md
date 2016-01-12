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
