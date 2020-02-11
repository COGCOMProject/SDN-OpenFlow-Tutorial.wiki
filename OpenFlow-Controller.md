# Creating your own controllers

This is one of the most important sections of this tutorial and in it you will learn how to build and run your own OpenFlow controller.

Although you can manually manage all OpenFlow switches, this is not a productive activity. Think about the work of inserting and removing flow rules in a topology with more than 3 switches. Thus, the best alternative is to use a kind of driver to program the network effectively.

# OpenFlow Controller

An **OpenFlow Controller** is a logically centralized program used to configure OpenFlow network devices (switches, access points, other), with the aim of updating the flow table to determine all the communication logic from an user application program. In summary, the controller defines by program all aspects of networking operation (control and data planes) on behalf of a user application.

Communication between the controller and OpenFlow network devices occur through **OF (OpenFlow)** messages of the OpenFlow protocol and are treated as events.


In some specific cases (like in this tutorial), the Network Operating System (NOS) used is the controller and any program may control the OpenFlow equipment (switch) by using the NOS programming interface (API).



## POX NOS Controller

There is a large number of network operating systems supporting OpenFlow and we will use **POX**, as it uses the Python language with its API (Application Programming Interface) and has been pre-installed on Mininet by default.

### POX API

* Creating a message between the controller and the switch

`msg = of.ofp_flow_mod()`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/pox%20message.png)


**Matches**

* Match by input port

`match.in_port`

* Source MAC Address Match

`match.dl_src`

* Destination MAC Address Match

`match.dl_dst`

**Actions**

* Action with output on switch port 2

`actions.append(of.ofp_action_output(port = 2))`

* HUB-like Operation

`actions.append(of.ofp_action_output(port = of. OFPP_ALL))`


**Sending OpenFlow** message

`connection.send(msg)`

**Event Treatment**

* Switch address

`event.connection`

* Switch port that generated the event

`event.port`

* Event Parsing

```python
packet = event.parsed
# MAC address of origin
packet.src
• Destination MAC address
packet.dst 
```

________________________________________________________________________________________

## Creating Your Own Controller

Make a new SSH connection on mininet  for controller utilization.

The controller code must be placed in the directory **/pox/ext**the absolute path is **/home/mininet/pox/ext**.

We will access the directory reported above to create our first controller.

'smallpox/branch  cd'
### Example 1 (discarding streams)

Create the controller file

'sweat  touch controller1.py'

This directory requires super user permission to perform any action.

Open the file with geany

'sudo  geany  controller1.py'

Enter the code below.



```python

of the import core pox.core
import pox.openflow.libopenflow_01 from

of pox.lib.util import dpidToStr
log = core.getLogger()



_handle_PacketIn def (event):
	package = event.parsed
	
	msg - de.ofp_flow_mod()
	msg.connection = event.connection
	print "switch address = ", event.connection
	msg.match.in_port = event.port
msg.hard_timout = 30
	msg.match.dl_src = package.src
	msg.match.dl_dst = package.dst
	event.connection.send(msg)
	
	print "Dropping massage in port = ", event.port

release def ():
	print ""
	print "------------------------------------------"
	print "|         SDN / Openflow Tutorial |"
	imprimir "------------------------------------------"
	print ""
	core.openflow.addListenerByName ("PacketIn", _handle_PacketIn)

```


To run the example above, return to the root directory of the pox  and perform the summing

'sudo ./pox.py controlador1'

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/Start_controller.png)

Perform the topology on another SSH connection through the command

'sudo  mn  --topo=single,4 -controller=remote'

Run the command below in the emulation environment

'h2 ping  -c 3 h3'

The controller will discard the packets

! [(https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/controller_drop.png)

The example above will discard any incoming flow.

### Example 2 (Transmitting all HUB streams)

Let's re-create a new  controller in the **pox/ext** folder

'sweat  touch controller2.py'

Open the file with geany

'sudo  geany  controller2.py'

Enter the code below

''python

of the import core pox.core
import pox.openflow.libopenflow_01 from

of pox.lib.util import dpidToStr
log = core.getLogger()



_handle_PacketIn def (event):
	package = event.parsed
	
	
	msg - de.ofp_flow_mod()
	msg.connection = event.connection
	msg.match.in_port = event.port
	msg.hard_timeout = 30
	msg.match.dl_src = package.___________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________________ _______________________________________________________________________________

[Previous page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Criando-sua-pr%C3%B3pria-topologia) - [Home](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---Portuguese) - [Next page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Controllers)
Src
	msg.match.dl_dst = packet.dst
	msg.actions.append(of.ofp_action_output(port = of.OFPP_ALL))
	event.connection.send(msg)
	
	print "Sending massage at the door = ", event.port

release def ():
	print ""
	print "------------------------------------------"
	print "|        SDN / Openflow Tutorial |"
	imprimir "------------------------------------------"
	print ""
	core.openflow.addListenerByName ("PacketIn", _handle_PacketIn)
```

To run the controller do the same previous process, navigate to the rais directory of the  pox  and run.

Sudo.   /pox.py controlador2'

I another SSH connection load the Mininet emulation

'sudo  mn  --topo=single,4 -controller=remote'

Test the connection between hosts **h2** and **h3**

'h2 ping  -c 3 h3'

This controller will forward any flow

! [(https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/controller_hub.png)

### Example 3 (Sending selected port streams only)

Let's re-create a new  controller in the **pox/ext** folder

'sweat  touch controller3.py'

Open the file with geany

'sudo  geany  controller3.py'

Enter the code below

''python

of the import core pox.core
import pox.openflow.libopenflow_01 from

of pox.lib.util import dpidToStr
log = core.getLogger()



_handle_PacketIn def (event):
	package = event.parsed
	
	se event.port == 2:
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
	But:
		msg = of.ofp_flow_mod()
		msg.connection = event.connection
		msg.match.in_port = event.port
		msg.hard_timeout = 15
		msg.match.dl_src = packet.src
		msg.match.dl_dst = packet.dst
		event.connection.send(msg)	
		print "Dropping massage in port = ", event.port	
	
	

release def ():
	print ""
	print "------------------------------------------"
	print "|        SDN / Open Stream Tutorial |"
	imprimir "------------------------------------------"
	print ""
	core.openflow.addListenerByName ("PacketIn", _handle_PacketIn)
```


To run the controller do the same previous process, navigate to the rais directory of the  pox  and run.

Sudo.   /pox.py controlador3'

I another SSH connection load the Mininet emulation

'sudo  mn  --topo=single,4 -controller=remote'

Test the connection between hosts **h2** and **h4**

'h2 ping  -c 3 h4'

Also test the connection to the other hosts


______________________________________________________________________________________

[Previous page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Controle-Manual-dos-Switches) - [Home](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---Portuguese) - [Next page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Controllers)




