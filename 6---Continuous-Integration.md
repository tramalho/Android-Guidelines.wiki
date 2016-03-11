#C.I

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
O setup inicial da configuração do Job você também pode conferir no site da Academia Great Coders.


### Configurações de Compilação

Aqui incluimos as configurações gerais do plugin do Gradle. 
