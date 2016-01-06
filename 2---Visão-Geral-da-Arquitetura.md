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

## **2.1 - Comunicação entre camadas**

Uma operação disparada a partir da UI que tem por objetivo a busca de um dado a ser apresentado na tela deve passar por todas as camadas seguindo os seguintes passos:

1 - UI constrói uma instância do manager e chama a função desejada fornecendo uma callback na lista de parâmetros (para o caso de chamadas assíncronas):

    mUserManager = new UserManager(this);
    mUserManager.login(email, password, loginListener());

    private OperationListener<User> loginListener() {

        return new OperationListener<User>() {

            @Override
            public void onSuccess(User result) {
               // TODO: handle errors
            }

            @Override
            public void onError(int error) {
               // TODO: handle errors
            }

            @Override
            public void onCancel() {
               // TODO: handle cancellation
            }
        }
    }

2 - Manager cria AsyncTask para tratar o assincronismo e redireciona a chamada para a camada business em uma thread separada. Nas callbacks de retorno da AsyncTask (sucesso, erro ou cancelamento) o manager redireciona o resultado para a callback passada como parâmetro pela UI:

    public void login(final String userName, final String password, final OperationListener<User> listener) {

        AsyncTask<Void, Integer, OperationResult<User>> task = new AsyncTask<Void, Integer, OperationResult<User>>() {

            @Override
            protected OperationResult<User> doInBackground(Void... params){
                return mUserBusiness.login(userName, password);
            }

            @Override
            protected void onPostExecute(OperationResult<User> operationResult) {
                if (listener != null) {
                    int error = operationResult.getError();
                    if (error != OperationResult.NO_ERROR) {
                        listener.onError(error);
                    } else {
                        listener.onSuccess(operationResult.getResult());
                    }
                }
            }

            @Override
            protected void onCancelled() {
                if (listener != null) {
                    listener.onCancel();
                }
            }
        };

        task.executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR);
    }

3 - A camada business recebe os parâmetros passados pelo manager e constrói uma requisição à camada repository, seja ela buscando dados do banco ou da rede. Quando a requisição termina, esta camada constrói as entidades ou o erro pertinentes à operação executada, encapsula-os em um OperationResult e retorna ao manager:

    public OperationResult<User> login(String username, String password) {

        AbstractMap<String, String> urlParameters = new HashMap<>();
        urlParameters.put(User.URL_PARAMETER_KEY_USERNAME, username);
        urlParameters.put(User.URL_PARAMETER_KEY_PASSWORD, password);

        final ConnectionParameters connectionParams = new ConnectionParameters.Builder()
            .scheme(ConnectionParameters.Scheme.HTTPS)
            .endpoint(NetworkConstants.Endpoints.LOGIN)
            .operationMethod(ConnectionParameters.OperationMethod.GET)
            .urlParameters(urlParameters)
            .build();

        OperationResult<JSONObject> rawResult = mBackendIntegrator.execute(connectionParams);
        OperationResult<User> result = new OperationResult<>();

        int error = rawResult.getError();
        if(error != OperationResult.NO_ERROR) {
            result.setError(error);
        } else {
            User user = new User(rawResult.getResult());
            result.setResult(user);
        }

        return result;
    }

4 - A camada repository efetua a busca do dado solicitado e retorna-o para a camada business com um mínimo de tratamento / encapsulamento - para dados retornados do backend, os dados são encapsulados em um OperationResult que irá conter um JSONObject em caso de sucesso ou um erro; e para dados retornados do banco, os dados estarão encapsulados em um Cursor.

**Nota:**
A comunicação vertical passando pelas 4 camadas da arquitetura deve ser respeitada apenas para operações que partem da UI. Mecanismos que rodam independente da UI ou sem interação com o usuário podem acessar diretamente a camada business. 
IMPORTANTE: Neste caso, se o mecanismo rodar enquanto o usuário estiver usando o aplicativo, o próprio mecanismo deve prover o assincronismo para que a main thread não seja bloqueada.