# Gerenciamento dos switches

Faça uma nova conexão SSH, para que a emulação seja executada em uma das conexões e o gerenciamento do swtich seja realizado em outra.

Todo processo de utilização do switch seja para coleta de informações ou para inserção de alguma regra de controle, será realizado através do comando **ovs-ofctl**.  

### Coletando informações do switch

* **Para exibir informações básicas do switche**

`ovs-ofctl show s1`

* **Para exibir estatistas das portas do switch**

`ovs-ofctl dump-ports s1`

* **Para exibir as entradas na tebela de fluxo**

`ovs-ofctl dump-flows s1`