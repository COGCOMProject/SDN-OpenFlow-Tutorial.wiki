# Criando seus próprios controladores 

Esta, possivelmente é a seção mais importante deste tutorial, nela você aprenderá a construir e executar seu próprio controlador OpenFlow.

Embora seja possível gerenciar manualmente todos os swithes OpenFlow, essa não é uma atividade produtiva. Pense no trabalho de inserir e remover regras em uma topologia com mais de 3 switches. Assim, a melhor alternativa é utilizar um controlador.

## Controlador OpenFlow

Um controlador OpenFlow é o mecanismo inteligente logicamente centralizado, utilizado para configurar dispositivos de rede (roteadores, switches, etc.) através de um canal seguro, com o objetivo de atualizar a tabela de fluxo para determinar toda a lógica de trafego de uma aplicação.

A comunicação entre controlador e dispositivos de rede ocorrem por meio de mensagens **OF (OpenFlow)**, que são tratadas como eventos.

## POX Controller

Existe um grande número de controladores, porém, utilizaremos o **POX**, já que ele utiliza a linguagem Python e vem instalado no Mininet por padrão.

### API do POX

* Criando uma mensagem entre o controlador e o switch

`msg = of.ofp_flow_mod()`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/pox%20message.png)

**Matches**

* Match por porta de entrada

`match.in_port`

* Match MAC de origem

`match.dl_src`

* Match MAC de destino

`match.dl_dst`

**Actions**

* Ação com saída na porta 2 do switch

`actions.append(of.ofp_action_output(port = 2))`

* HUB

`actions.append(of.ofp_action_output(port = of.OFPP_ALL))`


**Enviando mensagem OpenFlow**

`connection.send(msg)`

**Tratamento de Eventos**

* Endereço do switch

`event.connection`

* Porta do switch que gerou o evento

`event.port`

* Parse de Eventos

```pyhon
packet = event.parsed
# MAC address de origem
packet.src 
# MAC address de destino
packet.dst 
```
________________________________________________________________________________________

## Criando seu próprio controlador

Faça uma nova conexão SSH no Mininet para a utilização do controlador.

O código do controlador deve ser colocado no diretório **/pox/ext** o caminho absoluto é **/home/mininet/pox/ext**.

Vamos acessar o diretório informado acima para criar nosso primeiro controlador.

`cd pox/ext`
### Exemplo 1 (descartando fluxos)

Crie o arquivo do controlador

`sudo touch controller1.py`

Este diretório requer permissão de super usuário para realizar qualquer ação.

Abra o arquivo com o geany

`sudo geany controller1.py`

Insira o código abaixo.



```python

from pox.core import core
import pox.openflow.libopenflow_01 as of

from pox.lib.util import dpidToStr
log = core.getLogger()



def _handle_PacketIn (event):
	packet = event.parsed
	
	msg = of.ofp_flow_mod()
	msg.connection = event.connection
	print "switch's address = ", event.connection
	msg.match.in_port = event.port
        msg.hard_timout = 30
	msg.match.dl_src = packet.src
	msg.match.dl_dst = packet.dst
	event.connection.send(msg)
	
	print "Dropping massage in port = ", event.port

def launch ():
	print ""
	print "------------------------------------------"
	print "|         SDN / Openflow Tutorial        |"
	print "------------------------------------------"
	print ""
	core.openflow.addListenerByName("PacketIn", _handle_PacketIn)

```


Para executar o exemplo acima, retorne para o diretório raiz do pox e execute o somando

`sudo ./pox.py controller1`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/Start_controller.png)

Execute a topologia em uma outra conexão SSH através do comando

`sudo mn --topo=single,4 --controller=remote`

Execute o comando abaixo no ambiente de emulação

`h2 ping -c 3 h3`

O controlador descartará os pacotes

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/controller_drop.png)

O exemplo acima descartará qualquer fluxo entrante.

### Exemplo 2 (Transmitindo todos os fluxos HUB)

Vamos criar novamente um novo controlador na pasta **pox/ext**

`sudo touch controller2.py`

Abra o arquivo com o geany

`sudo geany controller2.py`

Insira o código abaixo

```python

from pox.core import core
import pox.openflow.libopenflow_01 as of

from pox.lib.util import dpidToStr
log = core.getLogger()



def _handle_PacketIn (event):
	packet = event.parsed
	
	
	msg = of.ofp_flow_mod()
	msg.connection = event.connection
	msg.match.in_port = event.port
	msg.hard_timeout = 30
	msg.match.dl_src = packet.______________________________________________________________________________________

[Página anterior](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Criando-sua-pr%C3%B3pria-topologia) - [Página inicial](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---Portuguese) - [Próxima pagina](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Controladores)
src
	msg.match.dl_dst = packet.dst
	msg.actions.append(of.ofp_action_output(port = of.OFPP_ALL))
	event.connection.send(msg)
	
	print "Sending massage in port = ", event.port

def launch ():
	print ""
	print "------------------------------------------"
	print "|        SDN / Openflow Tutorial         |"
	print "------------------------------------------"
	print ""
	core.openflow.addListenerByName("PacketIn", _handle_PacketIn)
```

Para executar o controlador faça o mesmo processo anterior, navegue até o diretório rais do pox e execute.

`sudo ./pox.py controller2`

Eu outra conexão SSH carregue a emulação do Mininet

`sudo mn --topo=single,4 --controller=remote`

Teste a conexão entre os hosts **h2** e **h3**

`h2 ping -c 3 h3`

Este controlador encaminhará qualquer fluxo

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/controller_hub.png)

### Exemplo 3 (Enviando fluxos apenas de portas selecionadas)

Vamos criar novamente um novo controlador na pasta **pox/ext**

`sudo touch controller3.py`

Abra o arquivo com o geany

`sudo geany controller3.py`

Insira o código abaixo

```python

from pox.core import core
import pox.openflow.libopenflow_01 as of

from pox.lib.util import dpidToStr
log = core.getLogger()



def _handle_PacketIn (event):
	packet = event.parsed
	
	if event.port == 2:
		msg = of.ofp_flow_mod()
		msg.connection = event.connection
		msg.match.in_port = event.port
		msg.hard_timeout = 30
		msg.match.dl_src = packet.src
		msg.match.dl_dst = packet.dst
		msg.actions.append(of.ofp_action_output(port = 4))
		event.connection.send(msg)
		print "Sending massage in port = ", event.port
	elif event.port == 4:
		msg = of.ofp_flow_mod()
		msg.connection = event.connection
		msg.match.in_port = event.port
		msg.hard_timeout = 30
		msg.match.dl_src = packet.src
		msg.match.dl_dst = packet.dst
		msg.actions.append(of.ofp_action_output(port = 2))
		event.connection.send(msg)	
		print "Sending massage in port = ", event.port
	else:
		msg = of.ofp_flow_mod()
		msg.connection = event.connection
		msg.match.in_port = event.port
		msg.hard_timeout = 15
		msg.match.dl_src = packet.src
		msg.match.dl_dst = packet.dst
		event.connection.send(msg)	
		print "Dropping massage in port = ", event.port	
	
	

def launch ():
	print ""
	print "------------------------------------------"
	print "|        SDN / Openflows Tutorial        |"
	print "------------------------------------------"
	print ""
	core.openflow.addListenerByName("PacketIn", _handle_PacketIn)
```


Para executar o controlador faça o mesmo processo anterior, navegue até o diretório rais do pox e execute.

`sudo ./pox.py controller3`

Eu outra conexão SSH carregue a emulação do Mininet

`sudo mn --topo=single,4 --controller=remote`

Teste a conexão entre os hosts **h2** e **h4**

`h2 ping -c 3 h4`

Teste também a conexão com os outros hosts


______________________________________________________________________________________

[Página anterior](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Controle-Manual-dos-Switches) - [Página inicial](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---Portuguese) - [Próxima pagina](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Controladores)
