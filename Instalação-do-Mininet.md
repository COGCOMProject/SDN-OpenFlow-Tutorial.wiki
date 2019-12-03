Instalar o Mininet a partir do código fonte.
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



