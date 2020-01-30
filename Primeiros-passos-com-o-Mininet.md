Para uma maior flexibilidade na utilização do Mininet, nós recomendamos acessar o ambiente através de uma conexão SSH.

`ssh -Y login@ip-maquina-virtual`

O parâmetro -Y permite abrir recursos gráficos disponíveis na maquina virtual, como por exemplo o Wireshark.

## Iniciando o ambiente de emulação do Mininet

Por padrão o Mininet carrega uma topologia simples com um switch OpenFlow conectado ao controlador e dois hosts, conforme é apresentado na figura abaixo.

![teste](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/simple_topo.png)  

É possível carregar outras topologias passando parâmetros no momento da execução da emulação, porém, em sua pesquisa, você possivelmente utilizará uma topologia própria. Assim, é importante aprender a criar as topologias (No capitulo tópico você aprenderá isso). 

### Tornando-se familiar com o Mininet

`sudo mn`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/mininet.png)


Digite o comando help, para visualizar a lista de comandos disponíveis.

`<mininet> help`

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/help.png) 

Use o comando nodes
