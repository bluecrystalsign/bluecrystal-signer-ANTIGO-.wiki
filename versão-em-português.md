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
### Applet (MS-CAPI)
### Applet (PKCS#11), 
### DLL MS-CAPI (32 e 64 bits)