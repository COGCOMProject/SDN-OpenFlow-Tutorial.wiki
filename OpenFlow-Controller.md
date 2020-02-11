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

* Event Sparing

```pyhon
packet = event.parsed
# MAC address of origin
packet.src
• Destination MAC address
packet.dst 
```

## Creating Your Own Controller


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



 

 






