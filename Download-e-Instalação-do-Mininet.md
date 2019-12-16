### Instalar o Mininet a partir do código fonte.
____________________________________________

Embora seja possível instalar o Mininet de forma direta, nós recomendamos fortemente que ele seja instalado em um ambiente controlado, neste caso uma maquina virtual.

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


### Download do Ambiente pronto do Mininet
__________________________________________
Também é possível baixar a imagem da maquina virtual do Mininet através do link: [Mininet VM](https://github.com/mininet/mininet/releases) 

