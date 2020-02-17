# Removing Flow Table Entries

**Action**

* Action to remove an entry in flow table

```python
msg.command = of.OFPFC_DELETE
```

To remove an entry in the flow table it is necessary that the conditions of **match** in the removal message are identical to the entry in the flow table.

Take for example the following entry

```python
msg.connection = event.connection
msg.match.in_port = event.port
msg.match.dl_src = packet.src
msg.match.dl_dst = packet.dst
msg.actions.append(of.ofp_action_output(port = 4))
event.connection.send(msg)
```

To remove the above entry just place the following line of code

```python
msg.connection = event.connection
msg.match.in_port = event.port
msg.match.dl_src = packet.src
msg.match.dl_dst = packet.dst
msg.command = of.OFPFC_DELETE
event.connection.send(msg)
```
______________________________________________________________________________________

[Previous page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/OpenFlow-Controller) - [Home](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---English)

