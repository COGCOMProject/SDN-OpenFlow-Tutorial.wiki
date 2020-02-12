### Para usuários Windows:

Inicie a máquina virtual (start).

Login: _mininet_

Password: _mininet_

$ ifconfig --> lista endereços (eth0 e loopback)


$ sudo dhclient ---> define o IP  de todas as interfaces criadas na máquina virtual

Verifique e anote os endereços IP das interfaces para SSH (terminal Virtual) e outros usos.

Para maior comodidade, abra um novo console (SSH) com eth0 ou eth1 usando o Putty (instale o Putty se necessário).

**Parâmetros de configuração do Putty**:

Host name (or IP Address): IP do eth0 ou eth1

Option: SSH/X11 - Enable X11 forwarding

login/ password: mininet

Vá para seção **Iniciando o ambiente de emulação do Mininet**, inicie o programa, teste seus diversos comandos e crie algumas topologias.


**Inicialização do Wireshark (visualização do tráfego e comandos OpenFlow)**

Instale o Xming. Execute o Xming que ficara rodando em background.


Abra um novo console (SSH) para executar o Wireshark.

Execute o Wireshark. 

### Para usuários Linux:

Para uma maior flexibilidade na utilização do Mininet, nós recomendamos acessar o ambiente através de uma conexão SSH.

`ssh -Y login@ip-maquina-virtual`

O parâmetro -Y permite abrir recursos gráficos disponíveis na maquina virtual, como por exemplo o Wireshark.
________________________________________________________________________________________
## Iniciando o ambiente de emulação do Mininet

Por padrão o Mininet carrega uma topologia simples com um switch OpenFlow conectado ao controlador e dois hosts, conforme é apresentado na figura abaixo.

![teste](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/simple_topo2.png)  

É possível carregar outras topologias passando parâmetros no momento da execução da emulação, porém, possivelmente você terá que construir uma topologia que melhor se encaixe ao seu experimento. Na seção [Criando sua própria topologia](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Criando-sua-pr%C3%B3pria-topologia), você aprenderá isso. 
_________________________________________________________________________________________
### Tornando-se familiar com o Mininet

Existem várias maneiras de executar o Mininet, nesta seção usaremos o comando **mn**. Na próxima seção, executaremos a partir do código fonte.

Como o comando **mn** faz alterações no Kernel do Linux, sempre que ele for executado, será necessário executar como super usuário (root). 

Para iniciar a emulação digite: `sudo mn`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/mininet.png)

Os componentes da topologia simples apresentada na figura acima serão inicializados e ficará disponível uma interface de linha de comandos.

Digite o comando `help`, para visualizar a lista de comandos disponíveis.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/help.png) 

A maioria dos comandos listados com o help serão utilizados para depuração da topologia ou testar a conectividade entre os nós.

Abaixo segue a lista principal dos comandos utilizados:

* `nodes`: Informa todos os nós pertencentes a topologia.


![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/nodes.png)

* `ports`: Exibe a relação das portas dos switches com as interfaces de rede.
* `links`: Exibe a conectividade entre os nós através das interfaces de rede.
* `pingall`: Testa a conectividade entre todos os nós.
* `switch`: Este comando permite ligar ou desligar um switch especifico.
* `net` : Comando muito parecido com o links, porém, mais detalhado.
* `exit`: O comando exit sai da emulação.



![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/net.png)

* `dump`: Apresenta informações detalhadas de quais processos estão executando cada nó.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/dump.png)


Para executar comandos específicos para um dos hosts, informando o nome do host seguido do comando a ser executado. Por exemplo:

* `h1 ifconfig`: Permite verificar o IP do host h1.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/if%20config.png)

* `h1 ping h2`: O host h1 realiza um ping para h2.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/ping.png)

O comando **xterm** é utilizado para abrir um terminal individual para cada host.

* `xterm h1 h2`: Abre um terminal para o host h1 e outro para o host h2.

Com terminais individuais, você terá maquinas individuais para fazer o que quiser. Assim, é possível colocar uma maquina com servidor web e abrir um browser com a outra para acessar, é possível compilar seus próprios sockets cliente e servidor para geração de trafego, é possível também usar a ferramenta **iperf** que já vem disponível para gerar trafego.

Abaixo segue o exemplo da utilização individual dos terminais de h1 e h2:

* Verificando o endereço de IP com o comando `if config`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/xterm_ifconfig.png)

* Testando a conectividade através do `ping`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/xterm_ping.png)

* Testando o conectividade com o gerador de trafego **iperf**

Primeiramente será necessário colocar h1 como servidor através do comando `iper -s`.
Em seguida conecte ao servidor através do comando `iperf -c 10.0.0.1`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/iperf.png)




O comando **mn -C**, limpa as informações de processos da emulação anterior. Muitas vezes ao sair do CLI do Mininet com o comando **exit**, alguns processos ficam ativos, o que impede executar uma nova emulação. Caso isto ocorra, basta executar o comando mencionado.

Exit MiniNet and execute the cleanup:

* `exit`: exits MiniNet

* `sudo mn -C`: MiniNet cleanup


___________________________________________________________
## Executando outras topologias

* **Topologia simples com 4 hosts**

`sudo mn --topo=single,4`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/simple_topo4.png)

* **Topologia linear**

`sudo mn --topo=linear,5`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/linear.png)

* **Topologia em arvore**

`sudo mn --topo=tree,4`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/arvore.png)


_________________________________________________________________________________________________________________

[Página anterior](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Download-e-Instala%C3%A7%C3%A3o-do-Mininet) - [Página inicial](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---Portuguese) - [Próxima pagina](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Criando-sua-pr%C3%B3pria-topologia)
