# Removendo Entradas da Tabela de Fluxo

**Action**

* Ação de remoção de uma entrada na tabela de fluxo

```python
msg.command = of.OFPFC_DELETE
```

Para remover uma entrada na tabela fluxo é necessário que as condições de **match** na mensagem de remoção, sejam idênticas a entrada na tabela de fluxo.

Tomemos como exemplo a seguinte entrada

```python
msg.connection = event.connection
msg.match.in_port = event.port
msg.match.dl_src = packet.src
msg.match.dl_dst = packet.dst
msg.actions.append(of.ofp_action_output(port = 4))
event.connection.send(msg)
```

Para remover a entrada acima basta colocar a seguinte linha de código

```python
msg.connection = event.connection
msg.match.in_port = event.port
msg.match.dl_src = packet.src
msg.match.dl_dst = packet.dst
msg.command = of.OFPFC_DELETE
event.connection.send(msg)
```

______________________________________________________________________________________

[Página anterior](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Controladores) - [Página inicial](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---Portuguese) - [Próxima pagina](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Ap%C3%AAndice-A-(Removendo-entradas-da-tabela-de-fluxo))
