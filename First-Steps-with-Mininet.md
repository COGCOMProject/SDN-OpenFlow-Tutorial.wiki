### For Windows users:

Start the virtual machine.

Login: _mininet_

Password: _mininet_

Check and configure IP addresses on the _ethx interfaces_.


$ ifconfig  --> address list (eth0 and  loopback)


$ sudo  dhclient  ---> sets the IP of all interfaces created on the virtual machine

Check and write down the IP addresses of interfaces for creating **SSH (Virtual Terminal)** and other uses.

For convenience, create a new console (SSH) with eth0 using  Putty  (install  **Putty**  if necessary).

**Putty configuration parameters**:

Host name (or IP Address): IP of eth0

Use option: **SSH/X11 - Enable X11 forwarding**

login/ password: mininet



Go to section **Starting the Mininet emulation environment**, start the program, test your various commands, and create some topologies.



**Wireshark installation (traffic viewing and  OpenFlow commands - used later on)**


Install Xming. Run the  Xming in background and leave it.


Open a new console (SSH) to run Wireshark.


Execute o Wireshark.


### For Linux users:

For greater flexibility in using Mininet, we recommend accessing the environment via an SSH connection.

`ssh -Y login@ip-maquina-virtual`

The -Y parameter allows you to open graphics resources available on the virtual machine, such as  Wireshark.
________________________________________________________________________________________
## Starting the Mininet Emulation Environment

By default, Mininet  loads a simple topology with an  OpenFlow switch connected to the controller and two hosts, as shown in the figure below.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/simple_topo.png)

You can load other topologies by passing parameters at the time of emulation execution, however, you may have to build a topology that best fits your experiment. In the [Creating your own topology](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Creating-Your-Own-Topology) section, you will learn this.
_________________________________________________________________________________________
### Becoming familiar with Mininet

There are several ways to run Mininet, in this section we will use the **mn** command. In the next section, we will run from the source code.

Because the **mn** command makes changes to the Linux Kernel whenever it runs, you will need to run as a super user (root).

To start emulation type: 'sudo  mn'

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/mininet.png)

The components of the simple topology presented in the figure above will be initialized and a command line interface will be available.

Enter the 'help' command to view the list of available commands.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/help.png) 

Most commands listed with the help will be used to debug the topology or test connectivity between nodes.

Below is the main list of commands used:

* 'nodes': Informs all nodes belonging to topology.


![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/nodes.png)

* 'ports': Displays the interface of switches ports with network interfaces.
* 'Links': Displays connectivity between nodes through network interfaces.
* 'pingall': Tests connectivity between all nodes.
* 'switch': This command allows you to turn a specific switch on or off.
* 'net':  Command much like the links, however, more detailed.
* 'exit': The  exit command comes out of the emulation. 



![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/net.png)

* 'dump': Presents detailed information about which processes are running each node. 

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/dump.png)


To execute specific commands for one of the hosts, informing the host name followed by the command to run. For example:

* 'h1 ifconfig': Allows to verify or IP do host h1.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/if%20config.png)

* 'h1 ping  h2': The host h1 pings h2.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/ping.png)

The **xterm** command is used to open an individual terminal for each host.

* From MiniNet console
* 'xterm  h1 h2': Opens one terminal for the host h1 and another to the host h2.

With individual terminals, you'll have individual machines to do whatever you want. Thus, you can place a  machine with web server and open a browser with the other to access it,  you can compile your own client and server sockets for traffic generation, you can also use the **iperf** tool that already comes available to generate traffic.

Below is the example of individual use of h1 and h2 terminals:

* Checking the IP address with the 'if  config' command

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/xterm_ifconfig.png)

* Testing connectivity through 'ping'

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/xterm_ping.png)

* Measuring throughput between hosts (h1 and h2) with the **iperf** traffic generator**

Iperf is a tool for performing network throughput measurements.
It can test either TCP or UDP throughput.  To perform an Iperf test the user must establish both a server (to discard traffic) and a client (to generate traffic).


First, you will need to place h1 as a server through the 'iper-s'  command.

Then connect to the server with the command 'iperf  -c 10.0.0.1'

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/iperf.png)

Verify the effective throughput of your setup.

The **mn  -C** command cleans the process information from the previous emulation. Often when you exit the  Mininet CLI (Command Line Interface) with the **exit** command, some processes become active, which prevents you from performing a new emulation. If this occurs, simply run the mentioned command.

Exit Mininet and execute the cleanup:

* `exit`: exits Mininet

* `sudo mn -c`: Mininet cleanup


___________________________________________________________
## Performing other topologies

* **Simple topology with 4 hosts**

`sudo mn --topo=single,4`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/simple_topo4.png)

* **Linear topology**

`sudo mn --topo=linear,5`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/linear.png)

* **Tree topology**

`sudo mn --topo=tree,4`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/arvore.png)


_________________________________________________________________________________________________________________

[Previous page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Mininet-Download-and-Instalation) - [Home](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---English) - [Next page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Creating-Your-Own-Topology)
