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
