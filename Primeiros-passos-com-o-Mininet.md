Para uma maior flexibilidade na utilização do Mininet, nós recomendamos acessar o ambiente através de uma conexão SSH.

`ssh -Y login@ip-maquina-virtual`

O parâmetro -Y permite abrir recursos gráficos disponíveis na maquina virtual, como por exemplo o Wireshark.

### Iniciando o ambiente CLI do Mininet

`sudo mn`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/mininet.png)

Por padrão o Mininet carrega uma topologia simples com um switch OpenFlow conectado ao controlador e dois hosts.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/simple_topo.png | width=48)  

Digite o comando help, para visualizar a lista de comandos disponíveis.

`<mininet> help`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/help.png) 

Use o comando nodes
