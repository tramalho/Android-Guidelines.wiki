[**Findbugs**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/8---An%C3%A1lise-Est%C3%A1tica-(EM-CONSTRU%C3%87%C3%83O)#findbugs)

[**lint**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/8---An%C3%A1lise-Est%C3%A1tica-(EM-CONSTRU%C3%87%C3%83O)#lint)

# Findbugs

O [Findbugs](http://findbugs.sourceforge.net/) é uma ferramenta de análise estática open source destinada a encontrar problemas em Java byte code. Portanto, esta ferramenta não encontrará potenciais problemas envolvendo o framework do Android, como problemas de xml's de layout, APIs depreciadas, etc. Sua análise é feita exclusivamente nos arquivos _.java_ do projeto e identificará problemas relacionado a código JAVA em geral.

O Findbugs precisa de JRE 1.7 ou superior para rodar mas pode analisar código escrito em versões do Java que vai da 1.0 a versão 1.8.

## Findbugs no Android Studio

Para facilitar a integração com seu ambiente de desenvolvimento (Android Studio), o Findbugs disponibiliza um plugin para o IntelliJ (base do Android Studio).  
Para instalá-lo, acesse as Preferências do Android Studio, vá até a opção Plugins e selecione a opção _Browse Repositories_:

![](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/wiki_images/static_analysis/findbugs_plugin_01.png)

Procure pelo plugin do Findbugs (FindBugs-IDEA) e instale-o (será necessário reiniciar o Android Studio):

![](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/wiki_images/static_analysis/findbugs_plugin_02.png)

Após a instalação finalizar, você perceberá que algumas novas opções apareceram nas ferramentas do Android Studio:

![](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/wiki_images/static_analysis/findbugs_plugin_03.png)

Compile o seu código através da opção _Build -> Build APK_ e realize uma análise do Findbugs através da opção _Analyze -> Findbugs -> Analyze Module Files_.  
Quando a análise terminar, o Findbugs irá acusar vários erros do tipo: **_The class name R$bool doesn't start with an upper case letter_**. Isto acontece porque, por padrão, ele analisa TODAS as classes Java do projeto, inclusive aquelas geradas pelo sistema de build. Para excluir estas classes da análise, precisamos criar filtros.

## Criando Filtros

Os filtros do Findbugs são implementados utilizando arquivos XMLs. Como exemplo, vamos criar um filtro que exclui da análise as classes **R** (geradas pelo sistema de build), os arquivos de Manifest e os arquivos de Unit Tests.

Crie uma pasta chamada **"findbugs"** na raiz do projeto e, dentro dela, um arquivo **"findbugs-exclude.xml"**. Adicione as seguintes linhas:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<FindBugsFilter>
    <Match>
        <!-- ignore all issues in resource generation -->
        <Class name="~.*\.R\$.*"/>
    </Match>
    <Match>
        <Class name="~.*\.Manifest\$.*"/>
    </Match>

    <!-- ignore all bugs in test classes, except for those bugs specifically relating to JUnit tests -->
    <Match>
        <Class name="~.*\.*Test" />
        <!-- test classes are suffixed by 'Test' -->
        <Not>
            <Bug code="IJU" /> <!-- 'IJU' is the code for bugs related to JUnit test code -->
        </Not>
    </Match>
</FindBugsFilter>
```

Para utilizar este filtro nas análises realizadas pelo Android Studio, adicione-o na lista de filtros através do menu _Preferences -> Other Settings -> FindBugs-IDEA -> Filters -> Exclude Filters_  
Compile o projeto e rode o Findbugs novamente. Perceba que todos aqueles problemas não foram mais reportados.

A perspectiva do Findbugs nos fornece informações valiosas sobre os problemas encontrados como a linha do código problemática (clicando duas vezes no issue no painel da esquerda levará diretamente à linha do código correspondente), a classificação do problema (prioridade e severidade) e uma explicação detalhada do que significa o problema e como evitá-lo:

![](https://github.com/CIT-SWAT/Android-Guidelines/blob/master/wiki_images/static_analysis/findbugs_plugin_04.png)

## Automatização da Análise Findbugs

#Lint


O **lint**  é uma ferramenta para análise de código que pode ajudar a identificar facilmente e corrgir problemas com a qualidade do seu código. Os problemas encontrados pelo **lint** é relatado com uma mensagem e um nível de gravidade, assim é fácil priorizar as melhorias a serem feitas.

<img src="http://developer.android.com/images/tools/lint.png"/>

**App Source Files**
	
São os aquivos que compõem o projeto, Java, XML, ícones e aquivos de cofiguração do ProGuard.


**lint.xml**

É o arquivo de configurações que você pode usar para especificar quais checks do lint deseja excluir e personalizar os níveis de gravidade.


**lint Tool**

É a ferramenta de verificação estática de código, que pode ser executada através da linha de comando ou Android Studio.


**lint Outuput**

O resultado pode ser visualisado no console ou no log de eventos no Android Studio.

## Lint no Android Studio

Como foi falado anteriormente, através do **Android Studio** é possível executar o **lint**, e também a cada build gerado o Android Studio executa o **lint**. Veja como executar abaixo:

* No menu acesse **Analyze > Inspect Code...**, e aguarde a execução.

<img src="lint/1-lint.png"/>

* Resutlado

<img src="lint/2-lint.png"/>

Conforme mostrado anteriormente os erros são categorizados e exibidos no log de eventos na parte inferior do Android Studio.

<img src="lint/3-lint.png"/>

No lado direito é possível visualizar o resultado, com a descrição do problema e solução sugerida pelo **lint**.

### Configurando lint no Android Studio

O Android Studio permite você ativar e desativar configurações do lint através de uma interface, acessando **Android Studio > Preferences > Inspections**.

<img src="lint/4-lint.png"/>

### lint.xml

O **lint.xml** deve ser criado no diretório raiz do seu projeto, caso você tenha alterado as configurações padrões do lint pelo Android Studio, o mesmo o cria para você.

Veja abaixo um exemplo:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<lint>
    <!-- Disable the given check in this project -->
    <issue id="IconMissingDensityFolder" severity="ignore" />

    <!-- Ignore the ObsoleteLayoutParam issue in the specified files -->
    <issue id="ObsoleteLayoutParam">
        <ignore path="res/layout/activation.xml" />
        <ignore path="res/layout-xlarge/activation.xml" />
    </issue>

    <!-- Ignore the UselessLeaf issue in the specified file -->
    <issue id="UselessLeaf">
        <ignore path="res/layout/main.xml" />
    </issue>

    <!-- Change the severity of hardcoded strings to "error" -->
    <issue id="HardcodedText" severity="error" />
</lint>
```

### Lint no Console

Também é possível executar o lint no console através do comando abaixo:

```command
./gradlew lint
```

ou

```command
lint [flags] <project directory>
```

O primeiro comando utiliza o **Gradle** para executar o lint, e output é um arquivo HTML e XML que se encontra na pasta **build > outputs** do seu módulo.

<img src="lint/5-lint.png"/>

Já o segundo comando gera um output no proprio console.

```console
$ lint Earthquake

Scanning Earthquake: ...............................................................................................................................
Scanning Earthquake (Phase 2): .......
AndroidManifest.xml:23: Warning: <uses-sdk> tag appears after <application> tag [ManifestOrder]
  <uses-sdk android:minSdkVersion="7" />
  ^
AndroidManifest.xml:23: Warning: <uses-sdk> tag should specify a target API level (the highest verified version; when running on later versions, compatibility behaviors may be enabled) with android:targetSdkVersion="?" [UsesMinSdkAttributes]
  <uses-sdk android:minSdkVersion="7" />
  ^
res/layout/preferences.xml: Warning: The resource R.layout.preferences appears to be unused [UnusedResources]
res: Warning: Missing density variation folders in res: drawable-xhdpi [IconMissingDensityFolder]
0 errors, 4 warnings
```
