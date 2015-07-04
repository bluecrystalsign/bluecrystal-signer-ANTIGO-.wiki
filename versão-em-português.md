bem vindo ao wiki blue crystal (BluC)!

# Arquitetura
Orientado ao Serviço (SOA) seguindo a filosofia de Microservices (http://martinfowler.com/articles/microservices.html).

Para utilizar o BluC você precisará implantar o serviço em seu ambiente (homologado para rodar no Tomcat 8). OP servidor é responsável por a maior parte do processo, incluindo a manipulação dos formatos de envelopes assinados e a validação de certificados via OCSP ou LCR.

Mas para acesso local aos componentes criptográficos através do navegador, você pode escolher entre diversos componentes criptográficos: ActiveX, Applet (MS-CAPI), Applet (PKCS#11), DLL MS-CAPI (32 e 64 bits).

# Componentes principais  

## Servidors

### Serviço de criação e validação de assinaturas
* Aqui você encontra o binário (war) do serviço https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/bin/server/bluc.war
* Aqui você encontra o fonte do serviço (https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/src/Java%20Server/bluecrystal.ws.tc_1)

Existem 2 componentes importantes para o sucesso desse deploy: [[arquivo de propriedades]] e o [[repositório de AC]]

## Clientes
### ActiveX
* Suporte a Internet Explorer no Windows
* Pode ser usado sem precisar instalar Java
* Não precisa baixar 'conteúdo ativo', pois deve ser pre instalado no computador do usuário
* A instalação pode ser feita centralizadamente pela TI em 'silent mode'
* Binario: https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/bin/client/CAPI/ActiveX
* Fontes: https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/src/Visual%20Studio%202013
* ****Exemplos
* Assinando no formato ADRB 2.1 https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/index.html
* Assinando no formato CMS/PKCS#7 (sem atributos assinados) https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/upload_activexNoSP.html

### Applet (MS-CAPI)
* Suporte a qualquer navegador no Windows
* Precisa que o Java esteja instalado no computador do usuário
* Exige permissão para baixar 'conteúdo ativo'
* Utiliza JNA para acesso ao MS-CAPI
* Binario: https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/bin/client/CAPI/Applet
* Fontes: https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/src/Java%20Applet/blucrystal.applet.capi_1
* ****Exemplos
* Assinando no formato ADRB 2.1 https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/upload_java_capi.html
* Assinando no formato CMS/PKCS#7 (sem atributos assinados) https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/upload_java_capiNoSP.html

### Applet (PKCS#11), 
* Suporte a qualquer navegador e sistema operacional
* Precisa que o Java esteja instalado no computador do usuário
* Exige permissão para baixar 'conteúdo ativo'
* Exige que o caminho e nome da biblioteca PKCS#11 do token/cartão seja configurada como parâmetros do Applet.
* Binario: https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/bin/client/PKCS11
* Fontes: https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/src/Java%20Applet/blucrystal.applet.pkcs11_1
* ****Exemplos
* Assinando no formato ADRB 2.1 https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/upload_java_pkcs11.html
* Assinando no formato CMS/PKCS#7 (sem atributos assinados) https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/upload_java_pkcs11NoSP.html

### DLL MS-CAPI (32 e 64 bits)
* Suporte a Internet Explorer no Windows
* Pode ser usado sem precisar instalar Java
* Não precisa baixar 'conteúdo ativo', pois deve ser pre instalado no computador do usuário
* A instalação pode ser feita centralizadamente pela TI em 'silent mode'
* Binario: https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/bin/client/CAPI/ActiveX
* Fontes: https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/src/Visual%20Studio%202013
* ****Exemplos
* Assinando no formato CAdES https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/index.html
* Assinando no formato CMS/PKCS#7 (sem atributos assinados) https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/src/Java%20Server/bluecrystal.example.web/WebContent/upload_activexNoSP.html
