# Creating your own controllers

This is one of the most important sections of this tutorial, and you will learn how to build and run your own OpenFlow controller.

Although you can manually manage all OpenFlow switches, this is not a productive activity. Think about the work of inserting and removing flow rules in a topology with more than 3 switches. Thus, the best alternative is to use a kind of driver to program the network effectively.

# OpenFlow Controller

An **OpenFlow Controller** is a logically centralized program used to configure OpenFlow network devices (switches, access points, other) to update the flow table to determine all the communication logic from a user application program. In summary, the controller defines by program all aspects of networking operation (control and data planes) on behalf of a user application.

Communication between the controller and OpenFlow network devices occurs through **OF (OpenFlow)** messages of the OpenFlow protocol and are treated as events.


In some specific cases (like in this tutorial), the Network Operating System (NOS) used is the controller, and any program may control the OpenFlow equipment (switch) by using the NOS programming interface (API).



## POX NOS Controller

There are many network operating systems supporting OpenFlow. We will use **POX**, as it uses the Python language with its API (Application Programming Interface) and has been pre-installed on Mininet by default.

### POX API

* Creating a message between the controller and the switch

`msg = of.ofp_flow_mod()`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/pox%20message.png)


**Matches**

* Match by the input port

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
#Destination MAC address
packet.dst 
```

________________________________________________________________________________________

## Creating Your Own Controller

Make a new SSH connection (console) on the mininet for controller utilization.

The controller code must be placed in the directory **/pox/ext**. The absolute path is **/home/mininet/pox/ext**.

We will access the directory to create our first controller.

`cd pox/ext`

### Example 1 (discarding streams)

Create the controller file

This directory requires superuser permission to perform any action.

`sudo touch controller1.py`

Open the file with **geany**

`sudo  geany  controller1.py`

Enter the code below.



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


To run the example above, return to the root directory of the pox  and execute the instruction:

`sudo ./pox.py controller1`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/Start_controller.png)

Create the MiniNet topology on another SSH connection (console) using the command (remember to eventually execute MiniNet exit and cleanup--> `mininet: exit`; `$ sudo mn -c`):

`sudo  mn  --topo=single,4 --controller=remote`

Run the command below in the emulation environment (**MiniNet CLI**):

`h2 ping  -c 3 h3`

The controller will discard the packets.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/controller_drop.png)

The example above will discard any incoming flow.

### Example 2 (Transmitting all HUB streams)

Shutdown the previous controller (`controller1`) with `ctrl C` to keep using the same console or open a new console.

Let's create a new  controller in the **pox/ext** folder:

`sudo  touch controller2.py`

Open the file with **geany**

`sudo  geany  controller2.py`

Enter the code below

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
	msg.match.dl_src = packet.src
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

To run the controller, do the same as previously, go to the pox's root directory and run:

`sudo ./pox.py controller2`

Open another SSH connection to execute the MiniNet emulation

`sudo  mn  --topo=single,4 --controller=remote`

Test the connection between hosts **h2** and **h3**

`h2 ping  -c 3 h3`

This controller will forward any flow.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/controller_hub.png)

### Example 3 (Sending selected port streams only)

Shutdown the previous controller (`controller2`) with `ctrl C` to keep using the same console or open a new console.

Let's create a new  controller in the **pox/ext** folder:

`sudo touch controller3.py`

Open the file with **geany**

`sudo  geany  controller3.py`

Enter the code below:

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


To run the controller, follow the previous steps, navigate to the pox's root directory, and run.

`sudo ./pox.py controller3`

Open another SSH connection (console) to execute the Mininet emulation.

`sudo  mn --topo=single,4 --controller=remote`

Test the connection between hosts **h2** and **h4**

`h2 ping  -c 3 h4`

Test also the connection to the other hosts.


______________________________________________________________________________________

[Previous page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Managing-OpenFlow-Switches) - [Home](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---English) - [Next page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Appendix-A-(Removing-Flow-Table-Entries))



