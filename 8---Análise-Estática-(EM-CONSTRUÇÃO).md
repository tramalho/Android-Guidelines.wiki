[**BuildTypes + Flavors**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/3---Mecanismos#buildtypes--flavors)  
[**Logging**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/3---Mecanismos#logging)  
[**Push Notification**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/3---Mecanismos#push-notification)  
[**Assincronismo**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/3---Mecanismos#assincronismo)  
[**Armazenamento**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/3---Mecanismos#armazenamento)  
[**Integração com Backend**](https://github.com/CIT-SWAT/Android-Guidelines/wiki/3---Mecanismos#integra%C3%A7%C3%A3o-com-backend)

# Findbugs

O [Findbugs](http://findbugs.sourceforge.net/) é uma ferramenta de análise estática open source destinada a encontrar problemas em Java byte code. Portanto, esta ferramenta não encontrará potenciais problemas envolvendo o framework do Android, como problemas de xml's de layout, por exemplo. Sua análise é feita exclusivamente nos arquivos _.java_ do projeto e identificará problemas relacionado a código JAVA em geral.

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