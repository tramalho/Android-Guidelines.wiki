# Introdução
	
Este é um guia passo-a-passo para montagem e configuração do ambiente para o desenvolvimento Android baseado na IDE Android Studio e também algumas dicas de boas práticas para desenvolvimento.

# Java Development Kit (JDK)

Para o desenvolvimento Android, antes da instalação do Android Studio, é necessário a instalação do Java Development Kit (JDK).
Obs: para uso do Android Studio, é necessário Java 7 ou mais recente

## 1. Verifique se você já tem o Java instalado em sua máquina
* Mac: abra o "Terminal" (Applications > Utilities) e digite "java -version"
* Windows: abra o "Terminal" (Start > Run > digite "cmd") e digite "java -version"

O exemplo abaixo exibe a versão do Java instalado - versão 8 (1.8):

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/development_environment/dev_env_06.png)

Se uma mensagem como esta é exibida, vá para o próximo tópico "Android Studio". Caso contrário, continue com a instalação.

## 2. Download do Java Development Kit (JDK)
Entre no [site](http://www.oracle.com/technetwork/java/javase/downloads/index.html) da Oracle, para fazer o download do JDK:

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/development_environment/dev_env_11.png)

Após o clique no botão acima, você verá a lista de opções para download. Selecione conforme o sistema operacional da sua máquina:

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/development_environment/dev_env_05.png)

## 3. Instalação do Java Development Kit (JDK)
Após o download, double-click no arquivo para instalar. Siga o passo-a-passo.

## 4. Verifique novamente a instalação do Java
Execute o passo 1 novamente.

# Android Studio
	
Android Studio é a IDE oficial para desenvolvimento de aplicativos Android, baseado no [IntelliJ IDEA](https://www.jetbrains.com/idea/).

## 1. Download do Android Studio
Entre no [site](https://developer.android.com/intl/pt-br/sdk/index.html) Android Developers, para fazer o download. O site identifica automaticamente o sistema operacional da sua máquina. Clique no botão verde "Download Android Studio".

## 2. Instalação do Android Studio
Após o download, double-click no arquivo para instalar. Siga o passo-a-passo, o Wizard irá ajudar:

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/development_environment/dev_env_08.png)

Clique em "Next". Você pode optar pelo tipo de instalação "Standard", que é mais simples e prático. Clique em "Next novamente".

Após selecionar o local de instalação do Java Development Kit (JDK), clique em "Next". O Wizard pede para selecionar a versão da API do SDK do Android à ser instalada. Por padrão, o Wizard sugere a última versão da API do SDK assim como a última versão das tools. Apenas clique em "Next" e então o Wizard inicia o processo de instalação da IDE assim como o download do SDK e tools do Android:

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/development_environment/dev_env_00.png)

## 3. Instalação finalizada
Após tudo instalado, você verá essa tela:

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/development_environment/dev_env_04.png)

## 4. Criando um projeto:
Para criar um projeto, abra o Android Studio e acesse File => New Project... .Escolha um nome para seu projeto, um domain (que será o package da sua aplicação invertido) e siga os passos do wizard. 

Na tela que se segue, escolha "Add No Activity" e clique em "Finish"

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/development_environment/dev_env_12.png)

Utilizando a perspectiva "Project", perceba que foi criado um pacote principal abaixo da pasta **java**:

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/development_environment/dev_env_02.png)

Clique com o botão direito neste pacote e crie os pacotes correspondentes às camadas da aplicação, conforme sugerido na seção "Visão Geral da Arquitetura":

![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/development_environment/dev_env_07.png)

## 5. Executando seu App

Após toda instalação (JDK + Android Studio) e após criar seu primeiro projeto ("Hello World" por exemplo), você está pronto para executar e testar seu App.
Isso é possível de duas formas: através de um emulador ou de um device (aparelho) com SO Android.

### Emulador:

_Criando um AVD:_

O Android Virtual Device (AVD) é uma configuração de um device no emulador do Android, que permite você modelar um device específico.

a - Acesse o AVD Manager: **Tools > Android > AVD Manager** ou através do ícone na barra de ferramentas ![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/development_environment/dev_env_09.png).

b - Clique em "Create Virtual Device", siga o wizard e no final clique em "Finish".

### Device (aparelho):

_Configurando o device:_

a - Conecte o device ao computador com o cabo USB. Mac e Linux, geralmente não tem problemas para reconhecimento do device. Para instalação em Windows, é necessário instalação do driver do device. Essa documentação ([OEM USB Drivers](http://developer.android.com/tools/extras/oem-usb.html)) pode ajudar. Uma outra sugestão é o [PdaNet](http://pdanet.co/), que instala um pacote de drivers dos devices mais comuns disponíveis.

b - É necessário habilitar o debug USB.
Em devices com Android 3.2 ou mais antigo, o caminho é: **Configurações > Aplicações > Opções de desenvolvimento**.
Em devices com Android 4.0 ou mais novo, as Opções de desenvolvimento é oculta por padrão. Para habilitar, **Configurações > Sobre o telefone > Número da build (pressione 7 vezes)**. Volte na tela anterior e selecione Opções de desenvolvimento.

### Executando seu App a partir do Android Studio

Selecione o módulo que deseja executar ![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/development_environment/dev_env_03.png) e depois pressione o ícone ao lado ![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/development_environment/dev_env_10.png). Ambos estão na barra de ferramentas do Android Studio.

Na janela "Choose Device", caso for executar o App no emulador, selecione o radio button **"Launch emulator"**, selecione o AVD que você criou e clique em "Ok".

Se for executar no device, selecione o radio button **"Choose a running device"**, selecione o device e clique em **"Ok"**.

O Android Studio instala o App no emulador ou device e o inicia.

# Referências
Java Development Kit (JDK) - http://www.oracle.com/technetwork/java/javase/downloads/index.html

Android Studio - https://developer.android.com/sdk/index.html

Curso Udacity "Android Development for Beginners" - instruções de instalação:

Mac - https://www.udacity.com/course/viewer#!/c-ud837/l-4034888704/m-4272984313

Windows - https://www.udacity.com/course/viewer#!/c-ud837/l-4034888704/m-4300158589
