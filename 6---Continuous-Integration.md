Essa documentação não iremos a bordar sobre os conceitos de CI, que você pode consultar nosso site da [Academia de Great Coders](https://sites.google.com/a/ciandt.com/academia-de-great-coders/03-devops-expert/02-continuous-integration).

##Jenkins

Para a configuração do ambiente de C.I. para projeto Android, indicamos a utilização do [Jenkins](https://jenkins-ci.org/), robusta e reconhecida ferramenta de continuous integration e continuous delivery, tendo como as principais benefícios:

* Fácil instalação e configuração
* Acessibilidade
* Rico ecossistema de plugins
* Extensibilidade
* Multiplataforma

### Plugins
Para sua utilização em projetos Android, precisamos fazer a instalação de alguns plugins para possibilitar a geração de builds.

* **Obrigatórios**
	* Gradle
	* GIT ou SVN
	* Android Emulator Plugin

* **Opcionais**
	* HockeyApp
	* Fabric


## Criação de Jobs
O setup inicial da configuração do Job você também pode conferir no site da [Academia Great Coders](https://sites.google.com/a/ciandt.com/academia-de-great-coders/03-devops-expert/02-continuous-integration/b-ci-na-plataforma-java).

### Android

O primeiro passo é configurar o SDK para Android:

<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/ci/sdk.png"/>

Para faciliar a configuração do Job, vamos deixar que o plugin execute a tarefa por nós, selecionando: **Automatically install Android components when required**

### Configurações de Compilação

Aqui incluimos as configurações gerais do plugin do Gradle. 

<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/ci/gradle.png"/>

Adicionar uma etapa de build: **Invoke Gradle Script**

Legenda:

1. **Use Gradle Wrapper**, marque essa opção para o Jenkins utilizar o Wrapper que está embarcado no seu projeto.
2. **From Root Build Script Dir**, marque essa opção para o gradle ser executado no diretório raiz do projeto.
3. **Tasks**, informar ao Gradle quais task que ele ira executar. No exemplo acima é feito um clean e depois é gerado um build para QA em Debug. Caso deseja gerar todas as variantes do seu projeto você pode executar o comando build.


### Configiurações de Artefato

<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/ci/archive.png"/>

Adicionar uma etapa de post-build: **Archive the artifacts**

Legenda:

1. **Files to archive**, se o projeto segue as configurações padrões do Gradle, o mesmo irá criar o build no seguinte diretório: <modulo>/build/outputs/apk/.

### Distribuição

Através do Jenkis você pode distribuir o build de forma automática, e o exemplo que vamos utlizar é o Fabric.

#### Fabric

Quando você configura o [Crashlytics](https://try.crashlytics.com/), o mesmo cria uma nova task chamada **crashlyticsUploadDistribution**.

Agora você pode configurar nas tasks do Gradle o comando **crashlyticsUploadDistribution**, conforme a figura abaixo:

<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/ci/fabric_ci.png"/>


