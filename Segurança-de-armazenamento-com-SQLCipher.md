SQLCipher é uma extensão do SQLite que fornece de forma transparente criptografia para banco de dados.

Benefícios:

* Criptografia AES de 256bits
* Open Source, e em constante evolução
* Suporta as mesmas funções do SQLite padrão do Android

Contras:
* Tamanho do APK pode aumentar substancialmente, exemplo: 2-3MB por arquitetura
* O desempenho do banco pode diminuir um pouco
* É preciso gerenciar de forma segura a chave de criptografia.

Veja uma comparação de um test simples entre o banco criptografo e não criptografado.


<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/mecanisms/database/encryption_off.png" width="300">


<img src="https://raw.githubusercontent.com/CIT-SWAT/Android-Guidelines/master/wiki_images/mecanisms/database/encryption_on.png" width="300">
