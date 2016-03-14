Fabric é o framework do Twitter para o desenvolvimento de aplicações móveis. Ele fornece um conjunto de ferramentas para tornar o desenvolvimento móvel. O Fabric inclui ferramentas de crash report, distribuição de builds, analytics, etc. Faça seu cadastro [aqui](https://get.fabric.io/).

## Instalação

O primeiro passo é instalar o Plugin do Fabric no Android Studio. No menu acesse **Android Studio -> Preferences**.

<img src="fabric/menu_plugin.png"/>

Agora clique em **Browser Repositores** e pesquise por **Fabric**:

<img src="fabric/search_fabric.png" />

Após a instalação reinicie o Android Studio. E o próximo passo é configurar o Fabric no seu projeto.

## Adicionar Fabric ao projeto.

Nesse exemplo vamos configurar a ferramenta de crash report o [Crashlytics](https://try.crashlytics.com/)

No lado direito acesse a aba do **Fabric** e faça o login:

<img src="fabric/open_fabric.png" />

<img src="fabric/login_fabric.png" />

Depois de efetuado o login, o próximo passo é adicionar o Crashlytics ao projeto:

<img src="fabric/crashlytics.png" />

<img src="fabric/install.png" />

O Fabric ele faz toda a configuração para você, e te informa a onde ira adicionar os códigos e incializações do Fabric/Crashlytics.

<img src="fabric/add_code.png" />

Depois de configurado, é preciso executar sua aplicação no Device ou Emulador. E o resultado será como a imagem abaixo:

<img src="fabric/finish.png" />
 
Se você entrar em Crashlytics, ira visulalizar uma painel como esse:

<img src="fabric/panel.png" />

## Distribuição

Como mencionando inicilamente o Fabric possibilita distribuir o build para testes através do Crashlytics. Clicando na 3º aba do painel acima, você ira visualizar a tela abaixo:

<img src="fabric/distribution.png" />

Agora você só precisa arrastar seu **apk** e adicionar o **e-mail** para quem deseja enviar o build para teste.