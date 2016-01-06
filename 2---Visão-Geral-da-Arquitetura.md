![](https://github.com/CIT-SWAT/Android-ReferenceArchitecture/blob/master/wiki_images/diagram_layer_division.png)

Cada camada terá um pacote com seu nome:

**Camada UI**  
Terá um pacote para cada tela e este pacote conterá todos os elementos de UI específicos àquela tela (Activity, Fragment, Adapters, etc).

**Camada Managers**  
Terá uma classe por área de negócio. Ex.: CustomerManager.java, UserManager.java, etc.

Manager terá duas responsabilidades:  
- Decidir se a chamada é assíncrona ou síncrona  
- Prover transparência para a UI à respeito da fonte dos dados (se o dado vem do banco ou do backend)  
- O mecanismo de sincronização (que será discutido na v2 da arquitetura de referência) é importante para que o manager consiga prover esta transparência citada no item anterior

Para as chamadas assíncronas, os métodos desta camada recebem o parâmetro **OperationListener**: uma classe abstrata que deve ser implementada pela camada UI.

_É muito importante que o **Manager** forneça um mecanismo de cancelamento das operações. Este mecanismo pode (e deve) ser utilizado pela UI quando a tela for destruída e houver alguma operação assíncrona em progresso, por exemplo. Assim, garantimos que o resultado de uma operação não seja entregue para uma tela (Activity / Fragment) que já tenha sido destruída._

Este mecanismo está ilustrado no diagrama da seção **Assincronismo**.

**Camada Business**  
Conterá as regras de negócio, como por exemplo mecanismo de renovação de token (verificação se o token de sessão é válido antes de uma chamada ao backend).

Responsável por fazer o parse do dado "cru", seja ela originado do banco (Cursors) ou do Backend (JSONs) em entidades de negócio (User, List<Customer>, etc).

Métodos SEMPRE retornam um OperationResult<T>, contendo uma entidade de negócio (do tipo 'T'), ou um erro (apenas o código).

Responsável por atualizar o banco com dados retornados do backend.

Caso exista mecanismo de sync, esta camada também é responsável por decidir se os dados contidos no banco estão atualizados ou não (para o caso dos métodos que retornam dados do banco). Se os dados estiverem atualizados, retorna o dado. Caso contrário, retorna cursor vazio.

**Camada Repository**  
Será responsável por disponibilizar os dados para a camada business. Os dados podem vir do banco SQLite local ou do Backend.

Os dados retornados devem conter o mínimo de tratamento possível. No caso de dados originados do banco local, esta camada retorna Cursor. Para o caso de dados originados do Backend, esta camada retorna um JsonObject (biblioteca Gson).