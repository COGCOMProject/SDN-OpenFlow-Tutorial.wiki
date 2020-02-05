# Gerenciamento dos switches

Todo processo de utilização do switch seja para coleta de informações ou para inserção de alguma regra de controle, será realizado através do comando **ovs-ofctl**.  

### Coletando informações do switch

* **Para exibir informações básicas do switche**

`ovs-ofctl show s1`

* **Para exibir estatistas das portas do switch**

`ovs-ofctl dump-ports s1`