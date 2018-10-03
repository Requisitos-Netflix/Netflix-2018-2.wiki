### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|02/10/2018|   0.1    |  Criação do documento |  Vitor Leal|
|02/10/2018|   0.1    |  Adição do caso de uso Renovar Assinatura | Bruno Rodrigues |
|02/10/2018|   0.2    |  Adição de casos de uso | Djorkaeff Pereira |
|02/10/2018|   0.2    |  Refatoração de casos de uso | Djorkaeff Pereira |

# Sumário
----------------
1. [Introdução](#1)
 - 1.1 [Finalidade](#1_1)
 - 1.2 [Escopo](#1_2)
2. [Casos de Uso](#2)
- UC01 - [Renovar assinatura](#cancelar)
- UC02 - [Cancelar conta](#cancelar)
- UC03 - [Alterar dublagem do Streaming](#dub)
- UC04 - [Alterar legenda do Streaming](#leg)
- UC05 - [Alterar o pacote da assinatura do usuário](#assinatura)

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

**Título**| <a name='cancelar'>Cancelar [conta](./Léxicos#conta)</a>|  
-|-
**Descrição**| [Usuario](./Léxicos#usuario) deseja cancelar sua [Conta](./Léxicos#conta) no netflix.
**Ator(es)**| [Usuario](./Léxicos#usuario), Netflix.
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| A [conta](./Léxicos#conta) do [Usuario](./Léxicos#usuario) será cancelada.
**Fluxo Principal**| <b>[FP001]Este fluxo se inicia quando o usuário deseja cancelar a [conta](./Léxicos#conta):</b> <br />1. [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>2. [Usuario](./Léxicos#usuario) acessa as configurações da [Conta](./Léxicos#conta).<br/>3. [Usuario](./Léxicos#usuario) seleciona a opção de 'Cancelar [Conta](./Léxicos#conta)'. **[FE002]**<br/>4. [Usuario](./Léxicos#usuario) confirma o cancelamento.**[FE001]**<b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Cancelar o cancelamento de conta.
**Fluxo de Exceção**| **[FE001]**<br />[Usuário](./Léxicos#usuario) não ter acesso à internet, o sistema dirá que não pode completar a solicitação.<br/>**[FE002]**<br/>[Usuário](./Léxicos#usuario) ter esquecido a senha da [Conta](./Léxicos#conta).
---
**Título**| <a name='dub'>Alterar dublagem do [Streaming](./Léxicos#streaming)</a>|  
-|-
**Descrição**| Alterar a língua da dublagem do [conteúdo](./Léxicos#conteudo) que está sendo assistido.
**Ator(es)**| [Usuario](./Léxicos#usuario), Netflix.
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta), estar assistindo a algum [Conteúdo](./Léxicos#conteudo).
**Pós-condições**| [Usuario](./Léxicos#usuario) ouve a dublagem com a língua selecionada.
**Fluxo Principal**| <b>[FP001]Este fluxo se inicia quando o usuário deseja alterar a dublagem do [Streaming](./Léxicos#streaming):</b> <br />1. [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/>2. Usuário seleciona um [Título](./Léxicos#titulo).<br/>3. [Usuario](./Léxicos#usuario) clica em alterar linguagem. **[FE001]**<b>[FA01]</b><br/>4. O [streaming](./Léxicos#streaming) começa a ter aúdio com a linguagem escolhida.
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso a linguagem a ser escolhida já esteja selecionada.
**Fluxo de Exceção**| **[FE001]**<br />Não existir a dublagem desejada para o [conteúdo](./Léxicos#titulo) desejado.
---

**Título**| <a name='leg'>Alterar legenda do [Streaming](./Léxicos#streaming)</a>|  
-|-
**Descrição**| Alterar a língua da legenda do [conteúdo](./Léxicos#conteudo) que está sendo assistido.
**Ator(es)**| [Usuario](./Léxicos#usuario),[Netflix](./Léxicos#netflix).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta), estar assistindo a algum [Conteúdo](./Léxicos#conteudo).
**Pós-condições**| [Usuario](./Léxicos#usuario) verá a legenda com a língua selecionada.
**Fluxo Principal**| <b>[FP001]Este fluxo se inicia quando o usuário deseja alterar a legenda do [Streaming](./Léxicos#streaming):</b> <br />1. [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>2. [Usuario](./Léxicos#usuario) seleciona um [Título](./Léxicos#titulo).<br/>3. [Usuario](./Léxicos#usuario) clica em alterar linguagem da legenda. **[FE001]**<b>[FA01]</b><br/>4. O [streaming](./Léxicos#streaming) começa a ter legenda com a linguagem escolhida.
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso a linguagem a ser escolhida já esteja selecionada.
**Fluxo de Exceção**| **[FE001]**<br />Não existir a legenda desejada para o [conteúdo](./Léxicos#titulo) desejado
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