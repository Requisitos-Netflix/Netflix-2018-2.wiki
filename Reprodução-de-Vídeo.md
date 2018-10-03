## Especificação de casos de uso
#### Sumário
- [UC01 - Assistir Vídeo Por *Streaming*](#UC01)
- [UC02 - Fazer *download* do vídeo](#UC02)
- [UC03 - Alterar legenda do *Streaming*](#UC03)
- [UC04 - Alterar dublagem do *Streaming*](#UC04)
- [UC05 - Assistir Trailer](#UC05)

### <a name="UC01">UC 01 - Assistir Vídeo Por [*Streaming*](./Léxicos#streaming)</a>
| | |  
-|-
**Descrição**| Este caso de uso descreve o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) que deseja assistir determinado [filme](./Léxicos#filme), [série](./Léxicos#série) ou [documentário](./Léxicos#documentario).
**Ator(es)**| [Usuário](./Léxicos#usuario).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuário](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido.
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja assistir um [filme](./Léxicos#filme):** <br>1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br>2. [Usuário](./Léxicos#usuario) escolhe um [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) da [conta](./Léxicos#conta);<br>3. [Usuário](./Léxicos#usuario) seleciona um [filme](./Léxicos#filme) a ser assistido;<br>4. O [filme](./Léxicos#filme) é reproduzido.   
**Fluxo Alternativo**| **[FA01]Este fluxo se inicia quando o usuário deseja assistir uma [série](./Léxicos#série):** <br>No terceiro passo do FP01, o [usuário](./Léxicos#usuario) pode escolher uma [série](./Léxicos#série) dentro do [catálogo](./Léxicos#catalogo) do [Netflix](./Léxicos#netflix);<br>[Usuário](./Léxicos#usuario) seleciona [episódio](./Léxicos#episodio) da [série](./Léxicos#série) que deseja assistir;<br>[Episódio](./Léxicos#episodio) é reproduzido.
**Fluxo de Exceção**| **[FE01]Rede utilizada restringir a reprodução do vídeo por [*streaming*](./Léxicos#streaming)**<br>No passo 4 do FP01 e FA01, o vídeo não é reproduzido e uma mensagem de erro é apresentada.<br/>**[FE02]Vídeo restrito por [controle parental](./Léxicos#controle_dos_pais) que só pode ser acessado via [PIN](./Léxicos#pin).**<br>No passo 4 do FP01 e FA01, o vídeo não é reproduzido enquanto o [PIN](./Léxicos#pin) não for digitado.
---

### <a name="UC02">UC 02 - [Fazer *download*](./Léxicos#download) do vídeo </a> 
| | |  
-|-
**Descrição**| Este caso de uso descreve o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) que deseja [fazer *download*](./Léxicos#download) de determinado [filme](./Léxicos#filme), [série](./Léxicos#série) ou [documentário](./Léxicos#documentario) para assistir quando desejar sem haver a necessidade de ter conexão com a internet.
**Ator(es)**| [Usuário](./Léxicos#usuario).
**Pré-condições**| Acesso à internet (no momento do [*download*](./Léxicos#download)), acesso ao [Netflix](./Léxicos#netflix), estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta) e possuir espaço suficiente de armazenamento no dispositivo para armazenamento do vídeo.
**Pós-condições**| [Usuário](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido para assistir o conteúdo armazenado.
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja [fazer download](./Léxicos#download) de um [filme](./Léxicos#filme):** <br>1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br>2. [Usuário](./Léxicos#usuario) escolhe um [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) da [conta](./Léxicos#conta);<br>3. Usuário seleciona um [filme](./Léxicos#filme) a ser [baixado](./Léxicos#download) para o dispositivo;<br>4. [*Download*](./Léxicos#download) do [filme](./Léxicos#filme) é iniciado.   
**Fluxo Alternativo**| **[FA01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja [fazer *download*](./Léxicos#download) de um [episódio](./Léxicos#episodio) de uma [série](./Léxicos#série):** <br>No terceiro passo do FP01, o [usuário](./Léxicos#usuario) pode escolher uma [série](./Léxicos#série) dentro do [catálogo](./Léxicos#catalogo) do [Netflix](./Léxicos#netflix);<br>[Usuário](./Léxicos#usuario) seleciona [episódio](./Léxicos#episodio) da [série](./Léxicos#série) que deseja [fazer *download*](./Léxicos#download);<br>[*Download*](./Léxicos#download) do [episódio](./Léxicos#episodio) é iniciado.
**Fluxo de Exceção**| **[FE01]Rede utilizada restringir [*downloads*](./Léxicos#download)**<br>No passo 4 do FP01 e FA01, o [*download*](./Léxicos#download) do vídeo não é efetuado e uma mensagem de erro é apresentada.<br/>**[FE02]Vídeo restrito por [controle parental](./Léxicos#controle_dos_pais) que so pode ser acessado via [PIN](./Léxicos#pin).**<br>No passo 4 do FP01 e FA01, o vídeo não é reproduzido enquanto o [PIN](./Léxicos#pin) não for digitado.
---

**Título**| <a name='UC03'>UC03 - Alterar legenda do [Streaming](./Léxicos#streaming)</a>|
-|-
**Descrição**| Alterar a língua da legenda do [conteúdo](./Léxicos#conteudo) que está sendo assistido.
**Ator(es)**| [Usuario](./Léxicos#usuario),[Netflix](./Léxicos#netflix).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta), estar assistindo a algum [Conteúdo](./Léxicos#conteudo).
**Pós-condições**| [Usuario](./Léxicos#usuario) verá a legenda com a língua selecionada.
**Fluxo Principal**| <b>[FP001]Este fluxo se inicia quando o usuário deseja alterar a legenda do [Streaming](./Léxicos#streaming):</b> <br />1. [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>2. [Usuario](./Léxicos#usuario) seleciona um [Título](./Léxicos#titulo).<br/>3. [Usuario](./Léxicos#usuario) clica em alterar linguagem da legenda. **[FE001]**<b>[FA01]</b><br/>4. O [streaming](./Léxicos#streaming) começa a ter legenda com a linguagem escolhida.
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso a linguagem a ser escolhida já esteja selecionada.
**Fluxo de Exceção**| **[FE001]**<br />Não existir a legenda desejada para o [conteúdo](./Léxicos#titulo) desejado
---
**Título**| <a name='UC04'>UC04 - Alterar dublagem do [Streaming](./Léxicos#streaming)</a>|
-|-
**Descrição**| Alterar a língua da dublagem do [conteúdo](./Léxicos#conteudo) que está sendo assistido.
**Ator(es)**| [Usuario](./Léxicos#usuario), Netflix.
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta), estar assistindo a algum [Conteúdo](./Léxicos#conteudo).
**Pós-condições**| [Usuario](./Léxicos#usuario) ouve a dublagem com a língua selecionada.
**Fluxo Principal**| <b>[FP001]Este fluxo se inicia quando o usuário deseja alterar a dublagem do [Streaming](./Léxicos#streaming):</b> <br />1. [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/>2. Usuário seleciona um [Título](./Léxicos#titulo).<br/>3. [Usuario](./Léxicos#usuario) clica em alterar linguagem. **[FE001]**<b>[FA01]</b><br/>4. O [streaming](./Léxicos#streaming) começa a ter aúdio com a linguagem escolhida.
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso a linguagem a ser escolhida já esteja selecionada.
**Fluxo de Exceção**| **[FE001]**<br />Não existir a dublagem desejada para o [conteúdo](./Léxicos#titulo) desejado.
---

### <a name='UC05'>UC05 - Assistir [Trailer](./Léxicos#trailer)</a>
| | |  
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o [usuário](./Léxicos#usuario) de assistir o [trailer](./Léxicos#trailer) antes de decidir ver o [título](./Léxicos#titulo)
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| [Usuário](./Léxicos#usuario) deve estar logado na aplicação <br/> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br/> [Usuário](./Léxicos#usuario) deve estar em seu [perfil](./Léxicos#perfil)<br/>
**Pós-condições**| [Usuário](./Léxicos#usuario) assitirá o [trailer](./Léxicos#trailer) do [filme](./Léxicos#filme), [série](./Léxicos#série) ou [documentário](./Léxicos#documentario) desejado |
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja assistir o [trailer](./Léxicos#trailer) do [título](./Léxicos#titulo) desejado:</b> <br/> 1. [Usuário](./Léxicos#usuario) deve escolher e selecionar o [título](./Léxicos#titulo) desejado <br/> 2. [Usuário](./Léxicos#usuario) deve selecionar a opção de descrição do [título](./Léxicos#titulo)<br/>3. O [usuário](./Léxicos#usuario) deve selecionar a opção de <i>"Trailer e Mais"</i> <b>[FE01]</b><br/>4. O [usuário](./Léxicos#usuario) seleciona o [trailer](./Léxicos#trailer) para assistir<b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Um [título](./Léxicos#titulo) pode possuir mais de uma opção de [trailer](./Léxicos#trailer) para ser assistido
**Fluxo de exceção**| <b>[FE01]</b> <br/> Caso não possua a opção <i>"Trailer e mais"</i> o [título](./Léxicos#titulo) não possui [trailers](./Léxicos#trailer) para serem assistidos.
---
