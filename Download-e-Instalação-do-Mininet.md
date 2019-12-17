Embora seja possível instalar o Mininet de forma direta, nós recomendamos fortemente que ele seja instalado em um ambiente controlado, neste caso uma maquina virtual.

Existem duas maneiras para a aquisição do ambiente de emulação Mininet, a mais simples é através do download da maquina virtual pronta, a outra forma é configurar o seu próprio ambiente virtual e posteriormente instalar o Mininet.  

### Download do Ambiente pronto do Mininet
__________________________________________
A imagem da maquina virtual do Mininet está disponível através do link: [Mininet VM](https://github.com/mininet/mininet/releases) 


### Instalar o Mininet a partir do código fonte.
____________________________________________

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



