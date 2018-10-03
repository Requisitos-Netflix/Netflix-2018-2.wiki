**Título**| <a name='fazer_pagamento'>Fazer pagamento</a> |
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o usuário a fazer o pagamento da sua assinatura.
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| Usuário deve ter criado uma conta no [Netflix](./Léxicos#netflix).<br/> Usuário deve estar conectado à internet<br/> Usuário deve possuir meio de pagamento válido
**Pós-condições**| Usuário efetuará o pagamento |
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o usuário realiza o cadastro e deseja fazer o pagamento do serviço:</b> <br/>1. Usuário deve escolher a opção de pagamanto que preferir<br/>2. Usuário deve informar os seus dados de pagamento<b>[FE01]</b><br/>3. A forma de pagamento será salva<b>[FA01]</b><br/>4. O pagamento é realizada automaticamente em um tempo definido  <b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso o método de pagamento não seja salvo, os passos 1 e 2 do fluxo principal deverão ser feitos periodicamente<br/>
**Fluxo de exceção**| <b>[FE01]</b> <br/> Caso o método de pagamento seja inválido, o pagamento não poderá ser efetuado
---

**Título**| <a name='pagamento_cartao_credito'>Fazer pagamento com cartão de crédito</a> |
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o usuário a fazer o pagamento da sua assinatura usando cartão de crédito.
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| Usuário deve ter criado uma conta no [Netflix](./Léxicos#netflix).<br/> Usuário deve estar conectado à internet<br/> Usuário deve possuir uma cartão de crédito válido
**Pós-condições**| Usuário efetuará o pagamento usando o cartão de crédito|
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o usuário realiza o cadastro e deseja fazer o pagamento do serviço usando cartão de crédito:</b> <br/>1. Usuário deve escolher a opção de pagamanto por cartão de crédito<br/>2. Usuário deve informar os dados do seu cartão<b>[FE01]</b><br/>3. Os dados de pagamento serão salvos<b>[FA01]</b><br/>4. O pagamento é realizada automaticamente em um tempo definido  <b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso o método de pagamento não seja salvo, os passos 1 e 2 do fluxo principal deverão ser feitos periodicamente<br/>
**Fluxo de exceção**| <b>[FE01]</b> <br/> Caso o catão de crédito seja inválido, o pagamento não poderá ser efetuado
---

**Título**| <a name='pagamento_cartao_debito'>Fazer pagamento com cartão de débito</a> |
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o usuário a fazer o pagamento da sua assinatura usando cartão de débito.
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| Usuário deve ter criado uma conta no [Netflix](./Léxicos#netflix).<br/> Usuário deve estar conectado à internet<br/> Usuário deve possuir uma cartão de débito válido
**Pós-condições**| Usuário efetuará o pagamento usando o cartão de débito|
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o usuário realiza o cadastro e deseja fazer o pagamento do serviço usando cartão de débito:</b> <br/>1. Usuário deve escolher a opção de pagamanto por cartão de débito<br/>2. Usuário deve informar os dados do seu cartão<b>[FE01]</b><br/>3. Os dados de pagamento serão salvos<b>[FA01]</b><br/>4. O pagamento é realizada automaticamente em um tempo definido  <b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso o método de pagamento não seja salvo, os passos 1 e 2 do fluxo principal deverão ser feitos periodicamente<br/>
**Fluxo de exceção**| <b>[FE01]</b> <br/> Caso o catão de débito seja inválido, o pagamento não poderá ser efetuado
---

**Título**| <a name='renovaras'>Renovar assinatura</a> |
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o usuário renovar sua assinatura
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| Usuário deve estar logado na aplicação<br/> Usuário deve estar conectado à internet<br/> Usuário deve estar em seu perfil<br/> Usuário deve possuir meio de pagamento válido
**Pós-condições**| Usuário poderá continuar utilizando o serviço |
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o usuário deseja renovar a assinatura do serviço:</b> <br/>1. Usuário deve acessar a sessão de pagamento<br/>2. Usuário deve informar um método de pagamento válido<b>[FE01]</b><br/>3. O método de pagamento será salvo<b>[FA01]</b><br/>4. A Assinatura é realizada automaticamente em um tempo definido  <b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso o método de pagamento não seja salvo, os passos 1 e 2 do fluxo principal deverão ser feitos periodicamente
**Fluxo de exceção**| <b>[FE01]</b> <br/> Caso o método de pagamento seja inválido, a renovação não poderá ser efetuada
---


**Título**| <a name='assinatura'>Alterar [pacote](./Léxicos#pacotes) da [Assinatura](./Léxicos#assinatura)</a>|
-|-
**Descrição**| Alterar o [pacote](./Léxicos#pacote) da [assinatura](./Léxicos#assinatura) do [usuário](./Léxicos#usuario).
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar [logado](./Léxicos#login) e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) terá novos privilégios na plataforma ou perderá alguns privilégios.
**Fluxo Principal**| <b>[FP001]Este fluxo se inicia quando o usuário deseja alterar o [pacote](./Léxicos#pacotes) da [Assinatura](./Léxicos#assinatura):</b> <br />1. [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/>2. [Usuario](./Léxicos#usuario) entra nas configurações da [Conta](./Léxicos#conta).<br/>3. O [Usuario](./Léxicos#usuario) seleciona um novo [pacote](./Léxicos#pacote). **[FE001]**<br/>4. O [Usuario](./Léxicos#usuario) confirma o novo [pacote](./Léxicos#pacote).
**Fluxo de Exceção**| **[FE001]**<br />[Pacote](./Léxicos#pacote) pode estar associado a alguma promoção restrita a uma certa condição, por exemplo, promoção disponível apenas para novos [usuários](./Léxicos#usuario).
---
