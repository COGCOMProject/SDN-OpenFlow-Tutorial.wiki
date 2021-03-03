# OpenFlow Switch Management

Make a new SSH connection, so that emulation is performed on one of the connections and switch management is performed on another.

Every process of using the switch whether for collecting information or for insertion of some control rule, will be carried out through the **ovs-ofctl** command (Open Virtual Switch OpenFlow Control).

To have access to the switch, to capture information or make changes, you must be as a super user. So type the 'sudo su' command before executing any other command.

* **To learn more information from the ovs-ofctl command**

`ovs-ofctl --help`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/ovs-ofctl%20help.png)



NOTE: For the commands presented here, we will assume that we are emulating the simple topology. So the only switch present is the **s1** and we also have the hosts **h1** and **h2**

### Collecting switch information


* **To display basic switch information**

`ovs-ofctl show s1`

* **To display switch ports statistics**

`ovs-ofctl dump-ports s1`

* **To display the inputs of the flow table**

`ovs-ofctl dump-flows s1`

### Adding and removing entries on the switch:

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/ping_entry.png)

* **To add a new flow from h1 to h2**

`ovs-ofctl add-flow s1 in_port=1,actions=output:2`

* **To add a new flow from h1 to h2 with timeout**

`ovs-ofctl add-flow s1 hard_timeout=30,in_port=1,actions=output:2`

* **to drop a packet coming from switch port 1 with 30 seconds of timeout**

`ovs-ofctl add-flow s1 hard_timeout=30,in_port=1,actions=drop`

* **To remove the flow input through the match**

`ovs-ofctl del-flows s1 in_port=1`

* **to remove all flow entries from the flow table**

`ovs-ofctl del-flows s1`


____________________________________________________________________

## Putting into practice the commands presented above

Initially, let's run the simple topology without the controller.

`sudo mn --controller=none`

Make a new ssh connection to the emulation environment and run the 'sudo su' command to become super user.

Run the 'ovs-ofctl dump-flows s1' command to view the switch flow table.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/flows_no_entry.png)

Note that the flow table is empty.

Run the command 'h1 ping -c3 h2' on the **MiniNet CLI terminal** to test the connection.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/ping_no_connection.png)

Because there are no entries in the flow table, **h1** cannot communicate with **h2**

Let's add the entries to the **h1 flow table** to reach **h2** and **h2 flow table** flow table to reach **h1**, so we need to know which switch ports the hots are connected to.

In the **Mininet CLI** enter the 'links' commands and then 'ports'.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/links_ports.png)

* With the **links** command you can see on which switch interface the hots are connected.
* With the **ports** command you can associate the switch ports with the interfaces.

Now we know that **h1** is connected to port 1 and **h2** to port 2, so we can add the entries to the switch flow table.

`ovs-ofctl add-flow s1 in_port=1,actions=output:2`

`ovs-ofctl add-flow s1 in_port=2,actions=output:1`

Checking the entries in the 'ovs-ofctl dump-flows s1' flow table

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/flows_entry.png)

* The flow table displays the rules we added earlier.

Let's test connectivity again with the command 'h1 ping -c 3 h2'

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/ping_entry.png)


_________________________________________________________________________________________________

## Challenge

1. Install the linear topology and add flow rules between **h1** and **h3** and also between **h2** and **h5**

Note that for each path switch you need to add an entry for the rule.

2. Run the tree topology and add flow rules between **h1** and **h16**

______________________________________________________________________________________

[Previous page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Creating-Your-Own-Topology) - [Home](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---English) - [Next page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/OpenFlow-Controller)






