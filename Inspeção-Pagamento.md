![imagem](https://i.imgur.com/PySOegw.png)
## Especificação de casos de uso
#### Sumário
- [UC039 - Fazer Pagamento](#UC039)
- [UC040 - Pagar com Cartão de Crédito](#UC040)
- [UC041 - Pagar com Cartão de Débito](#UC041)
- [UC042 - Pagar por Débito em Conta](#UC042)
- [UC043 - Pagar com Cartão Pré-pago](#UC043)
- [UC026 - Renovar Assinatura](#UC026)
- [UC013 - Alterar Pacote de Assinatura](#UC013)

### <a name="UC039">UC039 - Fazer Pagamento </a>

**Título**| <a name='fazer_pagamento'>Fazer pagamento</a> |
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o [usuário](./Léxicos#usuario) a fazer o pagamento da sua assinatura.
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| [Usuário](./Léxicos#usuario) deve ter criado uma conta no [Netflix](./Léxicos#netflix).<br/> [Usuário](./Léxicos#usuario) deve estar conectado à internet<br/> [Usuário](./Léxicos#usuario) deve possuir meio de pagamento válido
**Pós-condições**| [Usuário](./Léxicos#usuario) efetuará o pagamento |
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) realiza o cadastro e deseja fazer o pagamento do serviço:</b> <br/>1. [Usuário](./Léxicos#usuario) deve escolher a opção de pagamanto que preferir<br/>2. [Usuário](./Léxicos#usuario) deve informar os seus dados de pagamento<b>[FE01]</b><br/>3. A forma de pagamento será salva<b>[FA01]</b><br/>4. O pagamento é realizada automaticamente em um tempo definido  <b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso o método de pagamento não seja salvo, os passos 1 e 2 do fluxo principal deverão ser feitos periodicamente<br/>
**Fluxo de exceção**| <b>[FE01]</b> <br/> Caso o método de pagamento seja inválido, o pagamento não poderá ser efetuado
---

![](https://i.imgur.com/fKxv5dK.png)
![](https://i.imgur.com/yY5IkKL.png)

### <a name="UC040">UC040 - Pagar com Cartão de Crédito</a>

**Título**| <a name='pagamento_cartao_credito'>Pagar com cartão de crédito</a> |
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o usuário a fazer o pagamento da sua assinatura usando cartão de crédito.
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| [Usuário](./Léxicos#usuario) deve ter criado uma conta no [Netflix](./Léxicos#netflix).<br/> [Usuário](./Léxicos#usuario) deve estar conectado à internet<br/> [Usuário](./Léxicos#usuario) deve possuir uma cartão de crédito válido
**Pós-condições**| [Usuário](./Léxicos#usuario) efetuará o pagamento usando o cartão de crédito|
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) realiza o cadastro e deseja fazer o pagamento do serviço usando cartão de crédito:</b> <br/>1. [Usuário](./Léxicos#usuario) deve escolher a opção de pagamanto por cartão de crédito<br/>2. [Usuário](./Léxicos#usuario) deve informar os dados do seu cartão<b>[FE01]</b><br/>3. Os dados de pagamento serão salvos<b>[FA01]</b><br/>4. O pagamento é realizada automaticamente em um tempo definido  <b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso o método de pagamento não seja salvo, os passos 1 e 2 do fluxo principal deverão ser feitos periodicamente<br/>
**Fluxo de exceção**| <b>[FE01]</b> <br/> Caso o catão de crédito seja inválido, o pagamento não poderá ser efetuado
---

![](https://i.imgur.com/U8inAp6.png)
![](https://i.imgur.com/NcjzaUd.png)

### <a name="UC041">UC041 - Pagar com Cartão de Débito</a>
**Título**| <a name='pagamento_cartao_debito'>Pagar com cartão de débito</a> |
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o usuário a fazer o pagamento da sua assinatura usando cartão de débito.
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| [Usuário](./Léxicos#usuario) deve ter criado uma conta no [Netflix](./Léxicos#netflix).<br/> [Usuário](./Léxicos#usuario) deve estar conectado à internet<br/> [Usuário](./Léxicos#usuario) deve possuir uma cartão de débito válido
**Pós-condições**| [Usuário](./Léxicos#usuario) efetuará o pagamento usando o cartão de débito|
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) realiza o cadastro e deseja fazer o pagamento do serviço usando cartão de débito:</b> <br/>1. [Usuário](./Léxicos#usuario) deve escolher a opção de pagamanto por cartão de débito<br/>2. [Usuário](./Léxicos#usuario) deve informar os dados do seu cartão<b>[FE01]</b><br/>3. Os dados de pagamento serão salvos<b>[FA01]</b><br/>4. O pagamento é realizada automaticamente em um tempo definido  <b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso o método de pagamento não seja salvo, os passos 1 e 2 do fluxo principal deverão ser feitos periodicamente<br/>
**Fluxo de exceção**| <b>[FE01]</b> <br/> Caso o catão de débito seja inválido, o pagamento não poderá ser efetuado
---

![](https://i.imgur.com/lP9g9UX.png)
![](https://i.imgur.com/CASoi8r.png)

### <a name="UC042">UC042 - Pagar por Débito em conta</a>
**Título**| <a name='pagamento_conta'>Pagar por débito em conta</a> |
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o usuário a fazer o pagamento da sua assinatura usando débito em conta.
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| [Usuário](./Léxicos#usuario) deve ter criado uma conta no [Netflix](./Léxicos#netflix).<br/> [Usuário](./Léxicos#usuario) deve estar conectado à internet<br/> [Usuário](./Léxicos#usuario) deve possuir uma conta bancária
**Pós-condições**| [Usuário](./Léxicos#usuario) efetuará o pagamento usando o débito automatico em conta bancária|
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) realiza o cadastro e deseja fazer o pagamento do serviço usando débito em conta:</b> <br/>1. [Usuário](./Léxicos#usuario) deve escolher a opção de pagamanto por débito em conta <br/>2. [Usuário](./Léxicos#usuario) deve informar os dados da sua conta bancária<b>[FE01]</b><br/>3. Os dados da conta bancária serão salvos<b>[FA01]</b><br/>4. O pagamento é realizada automaticamente em um tempo definido <b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso o método de pagamento não seja salvo, os passos 1 e 2 do fluxo principal deverão ser feitos periodicamente<br/>
**Fluxo de exceção**| <b>[FE01]</b> <br/> Caso a conta bancária seja inválida ou não tenha saldo suficiente, o pagamento não poderá ser efetuado
---

![](https://i.imgur.com/DS9awOC.png)
![](https://i.imgur.com/Pfy3jN9.png)

### <a name="UC043">UC043 - Pagar com Cartão pré-pago</a>
**Título**| <a name='pagamento_pre-pago'>Pagar com cartão pré-pago</a> |
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o [usuário](./Léxicos#usuario) a fazer o pagamento da sua assinatura cartão pré-pago
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| [Usuário](./Léxicos#usuario) deve ter criado uma conta no [Netflix](./Léxicos#netflix).<br/> [Usuário](./Léxicos#usuario) deve estar conectado à internet<br/> [Usuário](./Léxicos#usuario) deve possuir uma conta bancária <br/>Possuir um cartão pré-pago [Netflix](./Léxicos#netflix)
**Pós-condições**| [Usuário](./Léxicos#usuario) efetuará o pagamento usando cartão pré-pago [Netflix](./Léxicos#netflix)|
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) realiza o cadastro e deseja fazer o pagamento do serviço usando cartão pré-pago</b> <br/>1. [Usuário](./Léxicos#usuario) deve escolher a opção de pagamanto por cartão pré-pago [Netflix](./Léxicos#netflix) <br/>2. [Usuário](./Léxicos#usuario) deve inserir o código do cartão<b>[FA01]</b><br/>3. O pagamento é efetuado<b>[FE01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso o [usuário](./Léxicos#usuario) tenha digitado o código errado, deverá digitar novamente<br/>
**Fluxo de exceção**| <b>[FE01]</b> <br/> Caso o cartão já tenha sido utilizado anteriormente, o pagamento não será realizado
---

![](https://i.imgur.com/KSE7fFK.png)
![](https://i.imgur.com/WASxVH7.png)

### <a name="UC026">UC026 - Renovar Assinatura</a>

**Título**| <a name='renovaras'>Renovar [assinatura](./Léxicos#assinatura) </a> |
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o [usuário](./Léxicos#usuario) renovar sua [assinatura](./Léxicos#assinatura) 
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| [Usuário](./Léxicos#usuario) deve estar logado na aplicação<br/> [Usuário](./Léxicos#usuario) deve estar conectado à internet<br/> [Usuário](./Léxicos#usuario) deve estar em seu perfil<br/> [Usuário](./Léxicos#usuario) deve possuir meio de pagamento válido
**Pós-condições**| [Usuário](./Léxicos#usuario) poderá continuar utilizando o serviço |
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o usuário deseja renovar a [assinatura](./Léxicos#assinatura) do serviço:</b> <br/>1. [Usuário](./Léxicos#usuario) deve acessar a sessão de pagamento<br/>2. [Usuário](./Léxicos#usuario) deve informar um método de pagamento válido<b>[FE01]</b><br/>3. O método de pagamento será salvo<b>[FA01]</b><br/>4. A [Assinatura](./Léxicos#assinatura) é realizada automaticamente em um tempo definido  <b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso o método de pagamento não seja salvo, os passos 1 e 2 do fluxo principal deverão ser feitos periodicamente
**Fluxo de exceção**| <b>[FE01]</b> <br/> Caso o método de pagamento seja inválido, a renovação não poderá ser efetuada
---

![](https://i.imgur.com/KXWrR7R.png)
![](https://i.imgur.com/j9PlY7P.png)

### <a name="UC013"> UC013 - Alterar Pacote da Assinatura</a>

**Título**| <a name='assinatura'>Alterar [pacote](./Léxicos#pacotes) da [Assinatura](./Léxicos#assinatura)</a>|
-|-
**Descrição**| Alterar o [pacote](./Léxicos#pacote) da [assinatura](./Léxicos#assinatura) do [usuário](./Léxicos#usuario).
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar [logado](./Léxicos#login) e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) terá novos privilégios na plataforma ou perderá alguns privilégios.
**Fluxo Principal**| <b>[FP001]Este fluxo se inicia quando o usuário deseja alterar o [pacote](./Léxicos#pacotes) da [Assinatura](./Léxicos#assinatura):</b> <br />1. [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/>2. [Usuario](./Léxicos#usuario) entra nas configurações da [Conta](./Léxicos#conta).<br/>3. O [Usuario](./Léxicos#usuario) seleciona um novo [pacote](./Léxicos#pacote). **[FE001]**<br/>4. O [Usuario](./Léxicos#usuario) confirma o novo [pacote](./Léxicos#pacote).
**Fluxo de Exceção**| **[FE001]**<br />[Pacote](./Léxicos#pacote) pode estar associado a alguma promoção restrita a uma certa condição, por exemplo, promoção disponível apenas para novos [usuários](./Léxicos#usuario).
---

![](https://i.imgur.com/oqM41sR.png)
![](https://i.imgur.com/OXo7ME9.png)