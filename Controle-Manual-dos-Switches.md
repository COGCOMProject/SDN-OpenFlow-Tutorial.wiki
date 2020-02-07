# Gerenciamento dos switches

Faça uma nova conexão SSH, para que a emulação seja executada em uma das conexões e o gerenciamento do swtich seja realizado em outra.

Todo processo de utilização do switch seja para coleta de informações ou para inserção de alguma regra de controle, será realizado através do comando **ovs-ofctl**.

Para ter acesso ao switch para ter informações ou fazer alterações é necessário estar como super usuário. Assim digite o comando `sudo su` antes de executar qualquer outro comando.

* **Para saber mais informações do comando ovs-ofctl**

`ovs-ofctl --help`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/ovs-ofctl%20help.png)

https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/ping_entry.png

OBS: Para os comandos apresentados aqui, assumiremos que estamos emulando a topologia simples. Assim o único switch presente é o **s1** e também temos os hots **h1** e **h2**

### Coletando informações do switch


* **Para exibir informações básicas do switche**

`ovs-ofctl show s1`

* **Para exibir estatistas das portas do switch**

`ovs-ofctl dump-ports s1`

* **Para exibir as entradas na tabela de fluxo**

`ovs-ofctl dump-flows s1`

### Adicionando e removendo entradahttps://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/ping_entry.pngs no switch

* **Para adicionar uma entrada de fluxo de h1 para h2**

`ovs-ofctl add-flow s1 in_port=1,actions=output:2`

* **Para adicionar uma entrada de fluxo de h1 para h2 com timeout**

`ovs-ofctl add-flow s1 hard_timeout=30,in_port=1,actions=output:2`

* **para dropar um pacote vindo da porta 1 do switch com 30 segundos de timeout**

`ovs-ofctl add-flow s1 hard_timeout=30,in_port=1,actions=drop`

* **Para remover a entrada de fluxo através do match**

`ovs-ofctl del-flows s1 in_port=1`

* **para remover todas as entradas de fluxo da tabela de fluxo**

`ovs-ofctl del-flows s1`


____________________________________________________________________

## Colocando em pratica os comandos apresentados acima

Inicialmente, vamos executar a topologia simples sem o controlador.

`sudo mn --controller=none`

Faça uma nova conexão ssh ao ambiente de emulação e execute o comando `sudo su` para se tornar super usuário.

Execute o comando `ovs-ofctl dump-flows s1` para visualizar a tabela de fluxo do switch.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/flows_no_entry.png)

Observe que a tabela de fluxo esta vazia.

Execute o comando `h1 ping -c3 h2` na emulação para testar a conexão.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/ping_no_connection.png)

Como não existem entradas na tabela de fluxo, **h1** não consegue se comunicar com **h2**

Vamos adicionar as entradas na tabela de fluxo de **h1** para **h2** e **h2** para **h1**, para isso precisamos saber em quais portas do switch os hots estão conectados. 
No CLI do Mininet digite os comandos `links` e depois `ports`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/links_ports.png)

* Com o comando **links** é possível visualizar em que interface do switch os hots estão conectados.
* Com o comando **ports** é possível associar as portas do switch com as interfaces.

Agora sabemos que **h1** está conectado à porta 1 e **h2** à porta 2. assim, podemos adicionar as entradas na tabela de fluxo.

`ovs-ofctl add-flow s1 in_port=1,actions=output:2`

`ovs-ofctl add-flow s1 in_port=2,actions=output:1`

Verificando novamente as entradas na tabela de fluxo `ovs-ofctl dump-flows s1`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/flows_entry.png)

* A tabela de fluxo apresenta as regras que adicionamos anteriormente.

Vamos testar a conectividade novamente com o comando `h1 ping -c 3 h2`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/ping_entry.png)


_________________________________________________________________________________________________

## Desafio

1. Execute a topologia linear e adicione regras de comunicação entre **h1** e **h3** e também entre **h2** e **h5**

Observe que para cada switch do caminho é necessário adicionar uma entrada referente a regra.

2. Execute a topologia em arvore e adicione regras de comunicação entre **h1** e **h16**  

______________________________________________________________________________________

[Página anterior](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Criando-sua-pr%C3%B3pria-topologia) - [Página inicial](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki) - [Próxima pagina](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Controladores)





