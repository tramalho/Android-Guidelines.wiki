Boas práticas de Code Style & Conventions para aplicativos Android desenvolvidos na Ci&T:

# **1 - Nomenclaturas de Arquivos**

## **1.1 - Class**
O padrão [UpperCamelCase](https://en.wikipedia.org/wiki/CamelCase) é recomendado para nomear arquivos de classes. E para as classes que herdam de um componente Android, o nome deve terminar com o nome do componente, exemplo: HomeActivity, LoginFragment, UploadService, etc.

## **1.2 - Resources**

### **1.2.1 - Drawables**
Convenções para Drawable:
```
TIPO         | PREFIXO     | EXEMPLO
Action bar   | ab_         | ab_logo.png  
Button       | btn_        | btn_send_email.png  
Dialog       | dialog_     | dialog_top.png  
Divider      | divider_    | divider_vertical.png  
Icon         | ic_         | ic_laucher.png  
Menu         | menu_       | menu_settings.png
Notification | notication_ | notification_bg.png  
Tab          | tab_        | tab_pressed.png  
```
Convenções para Ícones:
```
TIPO             | PREFIXO          | EXEMPLO
Icons            | ic_              | ic_send.png
Launcher Icons   | ic_launcher      | ic_laucher_calendar.png
Menu icons       | ic_menu          | ic_menu_play.png
Status bar icons | ic_status_notify | ic_status_notify_msg.png
Tab icons        | ic_tab           | ic_tab_all.png
Dialog icons     | ic_dialog        | ic_dialog_about.png
```
Convenções para selector states:
```
DRAWABLE STATE        | SUFIXO
default               | _normal
state_pressed         | _pressed
state_focused         | _focused
state_enabled (false) | _disabled
state_selected        | _selected
state_checked         | _checked
state_focused         | _selected
state_checkable       | _checkable
state_activated       | _activated
state_hovered         | _hovered
state_window_focused  | _windowfocused
```
[Plugin para gerar xml de state](https://github.com/inmite/android-selector-chapek)

### **1.2.2 - Layouts**
Os arquivos de layout devem corresponder aos componentes de Android, ou seja, devem iniciar com o nome do componente, exemplos:
```
COMPONENTE       | CLASSE        | LAYOUT
Activity         | LoginActivity | activity_login.xml
Fragment         | LoginFragment | fragment_login.xml
Dialog           | AboutDialog   | dialog_about.xml
AdapterView item | BeerAdapter   | item_beer.xml
```
Os layouts que forem inflados dentro de um Adapter, para preencher uma ListView ou RecyclerView devem iniciar com o prefixo **item_**.

### **1.2.3 - Menus**
Os arquivos de menus devem conter o prefixo menu_. Exemplo: para tela LoginActivity temos o menu_login.xml.

### **1.2.4 - Values**
Os arquivos de recursos devem ser no plural. Exemplo: strings.xml, styles.xml, colors.xml, dimens.xml, attrs.xml.

#### **1.2.4.1 - Colors**
O xml de cores deve representar a paleta de cores da aplicação e não as cores dos componentes, por isso evite utilizar nomes como button_foreground, radio_button_active. Veja o exemplo abaixo de boas práticas:
```xml
<color name="primary">#4CAF50</color>
<color name="primary_dark">#388E3C</color>
<color name="primary_light">#C8E6C9</color>
<color name="gray_light">#DBDBDB</color>
<color name="gray_dark">#5F5F5F</color>
```

# **2 - Java Style**

## **2.1 - Atributos**
Os atributos devem ser cadastrados no inicio da classe, com as seguintes regras:
* Private e não estático iniciar com m.
* Private e estático iniciar com s.
* Constantes, em caixa alta e separadas por underscores
* Os demais atributos devem iniciar com letra minúscula.

## **2.2 - Métodos**
É indicado que o nome do método inicie com um verbo e que execute pequenas funções. Caso ultrapasse 40 linhas, pense na possibilidade de separar em outro método sem prejudicar a estrutura.

## **2.3 - Ordens dos itens da classe**
Não existe uma forma correta de ordenar os itens de uma classe, mas usar uma ordem lógica e consistente facilita a leitura e entendimento do código. Nós recomendamos a seguinte ordem:  
1 - Constantes  
2 - Atributos  
3 - Construtores  
4 - Override de métodos e callbacks  
5 - Métodos públicos  
6 - Métodos privados  
7 - Inner Class e Interfaces  

Para os métodos que representam o ciclo de vida da Activity ou Fragment é importante agrupá-los e ordená-los conforme a sequência de execução. Mais detalhes em [Managing the Activity Lifecycle](http://developer.android.com/guide/components/activities.html#Lifecycle) e [Handling the Fragment Lifecycle](http://developer.android.com/guide/components/fragments.html#Lifecycle).

## **2.4 - Ordenação dos parâmetros de métodos**
Em Android é comum passar Context como parâmetro nos métodos. É sugerido que este seja o primeiro parâmetro. E as interfaces de callback, devem ser o último parâmetro.
```java
public void loginAsync(Context context, User user, UserCallback callback);
```

## **2.5 - Constantes de String, nomes e valores**
O Android SDK contém elementos como SharedPreferences, Bundle, Intent que são elementos chave-valor. Assim você acaba criando constantes para as chaves. E para criar as constantes, é recomendado usar static final e iniciar com os seguintes prefixos:
```
ELEMENTO           | PREFIXO
SharedPreferences  | PREF_
Bundle             | BUNDLE_
Fragment Arguments | ARGUMENT_
Intent Extra       | EXTRA_
Intent Action      | ACTION_
```

Exemplos:
```java
static final String PREF_LANGUAGE = "PREF_LANGUAGE";
static final String BUNDLE_AGE = "BUNDLE_AGE";
static final String ARGUMENT_PROFILE_ID = "ARGUMENT_PROFILE_ID";

static final String EXTRA_USER_NAME = "com.mypackage.EXTRA_USER_NAME";
static final String ACTION_PLAY_MUSIC = "com.mypackage.ACTION_PLAY_MUSIC";
```

# **3 - XML Style**

## **3.1 - ID**
Os IDs devem iniciar com o nome do elemento em letra minuscula e seguida de um underscore. Exemplos:
```
ELEMENTO  | PREFIXO
TextView  | textview_
ImageView | imageview_
Button    | button_
Menu      | menu_
```
```xml
<TextView
    android:id="@+id/textview_user_profile
    android:width="wrap_content"
    android:height="wrap_content" />
```

## **3.2 - Strings**
As strings devem iniciar com o prefixo que representa sua tela, etc. Exemplo se temos uma tela de cadastro poderiamos criar strings como registration_email_hint, registration_age_hint, etc. Caso a string não pertença à uma tela específica, você pode usar as regras abaixo:
```
PREFIXO  | DESCRIÇÃO
error_   | Mensagens de erro
msg_     | Mensagens informativas
title_   | Títulos
action_  | Ações, como Salvar ou Criar.
generic_ | Strings que serão reutilizadas em várias partes da aplicação.
```

## **3.3 - Ordem dos atributos**
Não existe uma regra especifica para ordenar os atributos, mas uma boa prática é agrupar os atributos semelhantes. Nós recomendamos:  
1 - Id  
2 - Style  
3 - Layout width e layout height  
4 - Os demais atributos de layout, em ordem alfabética  
5 - Os atributos restantes, em ordem alfabética

## **3.4 - Styles e Themes**
Estilos e temas devem seguir as regras citadas acima, a única regra aqui é nomear os estilos e temas com o padrão **UpperCamelCase**.

# **4 - Identação**
Outras padronizações de Code Style, como, onde adicionar espaços, quebras de linha, tabs, etc podem ser configuradas automaticamente, simplesmente importando o [arquivo de Code Style](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_files/code_style.jar) recomendado pela arquitetura de referência.
Para importá-lo, acesse (no Android Studio) o menu _File_ => _Import Settings..._

# **5 - Javadoc**
Os comentários (Javadoc) nos métodos e classes são muito importantes. Uma boa prática de programação é aquela onde o desenvolvedor escreve seu código legível e enxuto, de modo que outro desenvolvedor, ao lê-lo, consiga entender sem maiores problemas - Clean Code. E o Javadoc é importante para complementar e deixar claro qual utilidade tem esse método ou classe.

No Javadoc da classe, é importante ter a descrição do que a classe faz, qual sua utilidade.

No Javadoc do método, é importante ter a descrição do que o método faz, a descrição de cada parâmetro quando houver e a descrição do retorno quando houver.

Exemplo:
```java
/**
 * Descrição do método, qual é sua utilidade.
 *
 * @param userName - nome do usuário
 *
 * @return um String com o nome do usuário
 */
public String setUserName(String userName) {
    // código
    return <alguma coisa>;
}
```
```java
/**
 * Overrides the method {@link #onCreate(Bundle)} from {@link AppCompatActivity}.
 */
@Override
protected void onCreate(Bundle bundle) {
    //...
}
```

# **6 - Padronização de idiomas**
O idioma padrão utilizado na Ci&T para desenvolvimento de código é o inglês. Comentários e Javadocs é o português (dependendo do projeto, se for internacional, geralmente é em inglês). 

Para casos de comentários e Javadocs em português, é costume não utilizar acentuação, pois geralmente ocorrem problemas de encoding no versionamento (mac vs. windows).