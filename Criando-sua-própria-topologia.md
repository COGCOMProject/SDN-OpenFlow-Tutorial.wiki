## Topologia Simples

Nesta seção construiremos a topologia simples que foi utilizada nos exemplos anteriores, ela contem toda a estrutura necessária para a compreensão de como uma topologia pode ser implementada.

A API do Mininet usa por padrão a linguagem Python. Assim, todos os exemplos fornecidos neste tutorial será escrito em Python. Embora a linguagem Python seja simples de aprender e programar, é esperado que quem for utilizar o ambiente de emulação tenha uma compreensão minima de programação e POO.  

### Criando a Topologia Simples

Para criar uma nova topologia.

* `touch simple_topo.py`.

Após digitar o comando o arquivo texto da topologia será criado.

Para abrir o arquivo com o editor de texto geany.

`geany simple_topo.py &`

 insira o código fonte abaixo no editor de texto e salve.
    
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

Para executar a topologia no Mininet.

* `sudo python simple_topo.py`

____________________________________________________________________

