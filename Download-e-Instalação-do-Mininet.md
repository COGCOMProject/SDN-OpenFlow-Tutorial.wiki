Existem duas maneiras para a aquisição do ambiente de emulação Mininet, a mais simples é através do download da maquina virtual pronta, a outra forma é através da configuração do próprio ambiente virtual.  

### Opção 01 - Download do Ambiente pronto do Mininet (recomendada)
__________________________________________
A imagem da maquina virtual do Mininet está disponível através do link: [Mininet VM](https://github.com/mininet/mininet/releases).

Baixe a imagem, click na imagem .ofv (Virtual Box) e importe a imagem.

Crie um novo adaptador (configuração - rede): Adapter 2 - Host-Only Adapter.

Vá para a próxima página - [Próxima página](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Primeiros-passos-com-o-Mininet).


### Opção 02 - Instalar o Mininet a partir do código fonte.

Assumindo que já instalou uma maquina virtual Linux, siga os procedimentos abaixo.

* Faça o download do código fonte no repositório:
  
   `$ git clone git://github.com/mininet/mininet`

* Acesse o diretório mininet/:
  
    `$ cd mininet`

* Liste as versões:

    `$ git tag`

* Selecione a versão estável mais recente:

   `$ git checkout -b 2.2.2`

* Acesse o diretório util/:

   `$ cd util`

* Execute o arquivo install.sh:

   `$./install.sh -a`

* Após a instalação execute o mininet:

   `$ sudo mn`

Caso a instalação tenha ocorrido sem nenhum erro, a tela abaixo será apresentada.
![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/mininet.png)

______________________________________________________________________________
[Página inicial](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---Portuguese) - [Próxima página](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Primeiros-passos-com-o-Mininet)
