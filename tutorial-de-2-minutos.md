# Tutorial de 2 minutos

## Instalação do Servidor

### JDK 8
Instale o <a href="http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html"  target="_blank">JDK 8 (Java)</a>
### Tomcat 8
* Faça o download do <a href="https://tomcat.apache.org/download-80.cgi "target="_blank">Tomcat 8</a>
* Descompacte o pacote do tomcat

### Serviço BluC e aplicação exemplo
* Faça o download do <a href="https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/bin/server" target="_blank">serviço BluC e do exemplo</a>
* Copie os 2 arquivos para o diretório 'webapps' dentro da distribuição tomcat
* Copie o [[arquivo de propriedades]] a pasta 'lib' (ou outra pasta disponivel no classpath) 
* Descompacte o arquivo do [[repositório de AC]]
* No diretório bin execute o script 'startup'
* acesse a URL ... e siga as instruções 

``

## Instalação do cliente

### JDK 8
Instale o <a href="http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html"  target="_blank">JDK 8 (Java)</a>

### Instale as bibliotecas de criptografia forte
<a target="_blank" href="http://www.oracle.com/technetwork/java/javase/downloads/jce-6-download-429243.html">Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files 6</a>

<a target="_blank" href="http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html">Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files 7</a>

<a target="_blank" href="http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html">Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files 8</a>

### ActiveX
No Windows em lugar do Java você pode optar pelo ActiveX

* Baixe o <a href="https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/bin/client/CAPI/ActiveX" target="_blank">binário</a>
