# arquivo de propriedades

Pode ser encontrado em <a href="https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/doc/bluc.properties" target="_blank">bluc.properties</a>

Ele deve ser colocado na raiz do CLASSPATH da aplicação. O conteúdo deve ser:
* FSRepoLoader.certFolder=_caminho onde as AC podem ser encontradas_
* RepoLoader.loaderType=bluecrystal.service.loader.FSRepoLoader
* CryptoService.validateCert=true (true -> para produção e false -> em ambiente de testes para não validar a cadeia de certificados) 