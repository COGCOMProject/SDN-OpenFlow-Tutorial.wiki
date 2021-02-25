# Simple Topology

In this section we will build differently the simple topology that was used in previous examples, it contains all the information needed to understand how a general topology can be implemented.

The Mininet API uses the Python language by default. Thus, all the examples provided in this tutorial are written in Python. The Python language is simple to learn and program and anyone who is going to use the emulation environment is also expected to have a minimal understanding of programming and object-oriented programming (OOP).

## Creating Simple Topology

Launch **XMing** in the background (required for the **Geany** editor used later on).


Create a new terminal with **Putty**.

Install the **Geany** editor if you haven't already installed it.

* 'sudo apt-get install geany'.

To create a new file hosting a topology script in Python.

* `touch simple_topo.py`.

After entering the command the text file **simple_topo** of the topology will be created.

To open the file with the text editor **Geany** (& puts it on background).

'geany simple_topo.py &'

Enter the source code below in the text editor and save.
    
```python
#! /usr/bin/python

from mininet.net import Mininet
from mininet.node import Controller, OVSKernelSwitch
from mininet.link import TCLink
from mininet.cli import CLI


print "*** Create a network"
net = Mininet(link=TCLink, switch=OVSKernelSwitch)

print "*** Adding controller"
c1 = net.addController('c1', controller=Controller)

print "Adding hosts"
print "h1 h2"
h1 = net.addHost('h1', ip='10.0.0.1/8')
h2 = net.addHost('h2', ip='10.0.0.2/8')

print "Adding switch"
print "s1"
s1 = net.addSwitch('s1')

print "Adding links"
net.addLink(h1, s1)
net.addLink(h2, s1)

print "Starting network"
net.build()
net.start()

print "Running CLI"
CLI(net)

print "Stopping network"
net.stop()
```

_____________________________________________________________________

To create the topology on the Mininet.

* `sudo python simple_topo.py`


After this command, the same simple topology as the previous page was created. Check it.

____________________________________________________________________

## Description of the source code

Here is a brief description of each part of the source code above so that you can change it aiming at creating new topologies quite intuitively.

1. ### Importing resources that will be used

```python


from mininet.net import Mininet
from mininet.node import Controller, OVSKernelSwitch
from mininet.link import TCLink
from mininet.cli import CLI

```
The first lines of the source code display the import of a list of resources that will be required for the creation of the topology.

2. ### Creating an instance of the Mininet class

```python
net = Mininet(link=TCLink, switch=OVSKernelSwitch)
```
The line above shows the creation of an object belonging to the Mininet class, note that we pass as an argument the type of link used, and we also specify the type of switch.

3. ### Creating the controller instance

```python
c1 = net.addController('c1', controller=Controller)
```
In this line, we create an instance of the controller and inform what type of controller we will use. For now the controller used will be automatic, in a future section, you will create your own controller.

4. ### Creating hosts and switch instances

```python
h1 = net.addHost('h1', ip='10.0.0.1/8')
h2 = net.addHost('h2', ip='10.0.0.2/8')
s1 = net.addSwitch('s1')

```

The three lines presented above shows the creation of the hosts instance **h1** and **h2** and also switch **s1**.

5. ### Creating links between hots and switch.

```python
net.addLink(h1, s1)
net.addLink(h2, s1)
```

6. ### Starting the experiment

```python
net.build()
net.start()
```

7. ### Initialized Mininet command-line interface

```python
CLI(net)
```
This line is responsible for creating and maintaining the Mininet command line interface (CLI).


8. ### Finishing the experiment

```python
net.stop()
```
This line ensures that when you type the exit command into Mininet, all instances of processes are terminated.


To **terminate the MiniNet** emulation of the topology:

* `exit`

Try the proposed challenge below next.

___________________________________________________________________________________________

## Challenge

At the end of the last section, we show how to run through the **mn** command, the simple topology with 4 hosts, linear and tree. Based on the code above create the 3 topologies presented in the previous section.

_______________________________________________________________________________________________

### Additional Information

In this section we learn how to create topologies for the customization of experiments, however, the simple topology presented above does not connect to remote controllers. For this reason we will leave an example of how to create a topology for use with remote controllers.

```python
#! /usr/bin/python

from mininet.net import Mininet
from mininet.node import RemoteController, OVSKernelSwitch
from mininet.link import TCLink
from mininet.cli import CLI


print "*** Create a network"
net = Mininet(link=TCLink, switch=OVSKernelSwitch)

print "*** Adding controller"
c1 = net.addController( 'c1', controller=RemoteController, ip='127.0.0.1', port=6633)

print "Adding hosts"
print "h1 h2"
h1 = net.addHost('h1', ip='10.0.0.1/8')
h2 = net.addHost('h2', ip='10.0.0.2/8')

print "Adding switch"
print "s1"
s1 = net.addSwitch('s1')

print "Adding links"
net.addLink(h1, s1)
net.addLink(h2, s1)

print "Starting network"
net.build()
net.start()

print "Running CLI"
CLI(net)

print "Stopping network"
net.stop()
```

If we make a comparison between the two presented topologies, we see that there were only two changes.

**Header**

from ´from mininet.node import Controller, OVSKernelSwitch´ to `from mininet.node import RemoteController, OVSKernelSwitch`

**Controller definition**

from `c1 = net.addController( 'c1', controller=Controller)` to `c1 = net.addController( 'c1', controller=RemoteController, ip='127.0.0.1', port=6633)`

We will see how to create remote controllers in the section [OpenFlow Controller](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/OpenFlow-Controller)

_______________________________________________________________________________________________

[Previous page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/First-Steps-with-Mininet) - [Home](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---English) - [Next page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Managing-OpenFlow-Switches)
