# Topologia Simples

Nesta seção construiremos de maneira diferente a topologia simples que foi utilizada nos exemplos anteriores, ela contem toda a informação necessária para a compreensão de como qualquer topologia pode ser implementada.

A API do Mininet usa por padrão a linguagem Python. Assim, todos os exemplos fornecidos neste tutorial estão escritos em Python. A linguagem Python é simples de aprender e programar e é esperado que quem for utilizar o ambiente de emulação tenha também uma compreensão minima de programação e POO.  

## Criando a Topologia Simples

Lance o XMing em background (necessário para o editor Geany utilizado adiante)


Crie um novo terminal com o Putty.

Instale o editor geany, caso ainda não o tenha instalado.

* `sudo app-get install geany`.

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


Após este comando, a mesma topologia simples da página anterior foi criada. Verifique.

____________________________________________________________________

## Descrição do código fonte

Segue uma breve descrição de cada parte o código fonte simples acima de forma que você possa alterá-lo visando a criação de novas topologias de forma bastante intuitiva.

1. ### Importando recursos que serão utilizados

```python


from mininet.net import Mininet
from mininet.node import Controller, OVSKernelSwitch
from mininet.link import TCLink
from mininet.cli import CLI

```
As primeiras linhas do código fonte apresentam a importação de uma lista de recursos que serão necessários para a criação da topologia.

2. ### Criando um instância da classe Mininet

```python
net = Mininet(link=TCLink, switch=OVSKernelSwitch)
```
A linha apresentada acima mostra a criação de um objeto pertencente a classe Mininet, observe que passamos como argumento o tipo de link utilizado e também especificamos o tipo de switch.

3. ### Criando a instância do controlador

```python
c1 = net.addController('c1', controller=Controller)
```
Neste linha, criamos uma instância do controlador e informamos que tipo de controlador utilizaremos. Por enquanto o controlador utilizado será o automático, em uma seção futura, você criará seu próprio controlador.

4. ### Criando as instâncias dos hosts e do switch

```python
h1 = net.addHost('h1', ip='10.0.0.1/8')
h2 = net.addHost('h2', ip='10.0.0.2/8')
s1 = net.addSwitch('s1')

```

As três linhas apresentadas acima mostra a criação da instância dos hosts **h1** e **h2** e também do swtich **s1**.

5. ### Criando os links entre os hots e o switch.

```python
net.addLink(h1, s1)
net.addLink(h2, s1)
```

6. ### Iniciando o experimento

```python
net.build()
net.start()
```

7. ### Inicializado a interface de linha de comando do Mininet

```python
CLI(net)
```
Esta linha é responsável por criar e manter a interface de linha de comando do Mininet.


8. ### Finalizando o experimento

```python
net.stop()
```
Está linha garante que ao digitar o comando exit no Mininet, todas as instâncias de processos sejam finalizadas.


Para **encerrar a emulação MiniNet** da topologia:

* `exit`

Tente o desafio proposto abaixo em seguida.

___________________________________________________________________________________________

## Desafio

No final da ultima seção, nós mostramos como executar através do comando **mn**, as topologias simples com 4 hosts, linear e arvore. Com base do código acima crie as 3 topologias apresentadas na seção anterior.

______________________________________________________________________________________

### Informações adicionais

Nesta seção nós aprendemos como criar topologias para a customização dos experimentos, porém, a topologia simples apresentada acima não se conecta a controladores remotos. Por esta razão nós deixaremos um exemplo de como criar uma topologia para a utilização com controladores remotos.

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

Se fizermos uma comparação entre as duas topologias apresentadas, vermos que houve apenas duas mudanças.

**Cabeçalho**

De ´from mininet.node import Controller, OVSKernelSwitch´ para `from mininet.node import RemoteController, OVSKernelSwitch`

**Definição do controlador**

De `c1 = net.addController( 'c1', controller=Controller)` para `c1 = net.addController( 'c1', controller=RemoteController, ip='127.0.0.1', port=6633)`

Nós vermos como criar controladores remotos na seção [Controladores](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Controladores).

_______________________________________________________________________________________________

[Página anterior](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Primeiros-passos-com-o-Mininet) - [Página inicial](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---Portuguese) - [Próxima pagina](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/Controle-Manual-dos-Switches)
