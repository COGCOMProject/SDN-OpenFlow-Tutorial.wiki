# Creating your own controllers

This is possibly the most important section of this tutorial, in it you will learn how to build and run your own OpenFlow controller.

Although you can manually manage all OpenFlow swithes, this is not a productive activity. Think about the work of inserting and removing rules in a topology with more than 3 switches. Thus, the best alternative is to use a driver.

OpenFlow Controller

An OpenFlow controller is the logically centralized intelligent mechanism used to configure network devices (routers, switches, etc.) through a secure channel, with the aim of updating the flow table to determine all the logic of from an application.

Communication between controller and network devices occurthrough **OF (OpenFlow)**messages, which are treated as events.

## POX Controller

There are a large number of drivers, however, we will use **POX**, as it uses the Python language and has been installed on mininet by default.

### API do POX

* Creating a message between the controller and the switch

`msg = of.ofp_flow_mod()`

! [](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/pox%20message.png)

**Matches**

* Match by entrance door

`match.in_port`

* Original MAC Match

`match.dl_src`

* Target Match MAC

`match.dl_dst`

**Actions**

* Action with output on switch port 2

`actions.append(of.ofp_action_output(port = 2))`

* HUB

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



 

 






