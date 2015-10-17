# repositório de AC

<a href="https://github.com/bluecrystalsign/bluecrystal-signer/blob/master/v1/bin/AcRepo/AcRepo.zip">Faça o download </a>

O sistema precisa que sejam copiadas as AC raiz e intermediarias que sua aplicação deseje considerar como confiáveis.

As AC ICP-Brasil podem ser <a herf="https://github.com/bluecrystalsign/bluecrystal-signer/tree/master/v1/bin/AcRepo" target="_blank">obtidas no repositorio.</a>

ACs intermediarias que não estejam presentes no repositóro serão obtidas através da extensões no certificado.

O caminho onde as AC estão deve ser configurada no [[arquivo de propriedades]]. Ainda assim existem 2 opções:
* Criar pastas 'root' e 'interm' e deixar as copiar as AC dentro delas
* Criar arquivos 'root' e 'interm' (ou com extensão .crt) e colocar todas as AC concatenadas dentro dele.
 