### Sumário
- [UC28 - Buscar por Gênero](#UC28)
- [UC10 - Pesquisar Título por Nome](#UC10)
- [UC31 - Ver a Descrição do Título](#UC31)
- [UC16 - Classificar Título](#UC16)
- [UC19 - Compartilhar Título](#UC19)
- [UC09 - Criar 'Minha Lista'](#UC09)
- [UC25 - Solicitar Filmes e Séries](#UC25)
- [UC38 - Acessar Central de Ajuda](#UC38)

### <a name="UC28">UC28 - Buscar [Títulos](./Léxicos#titulo) por [Gênero](./Léxicos#generos) </a>
| | |  
-|-
**Descrição**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) para buscar [títulos](./Léxicos#titulo) de um [gênero](./Léxicos#generos) específico no [catalogo](./Léxicos#catalogo).
**Ator(es)**| [Usuário](./Léxicos#usuario).
**Pré-condições**| Acesso à internet, acesso a [Netflix](./Léxicos#netflix), estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuário](./Léxicos#usuario) acessando a seção de [títulos](./Léxicos#titulo) do [gênero](./Léxicos#generos) escolhido.
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja visualizar os [títulos](./Léxicos#titulo) de um [gênero](./Léxicos#generos) específico do [catálogo](./Léxicos#catalogo) da [Netflix](./Léxicos#netflix):** <br>1. [Usuário](./Léxicos#usuario) acessa a [Netflix](./Léxicos#netflix);<br>2. [Usuário](./Léxicos#usuario) escolhe o seu [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta) da [Netflix](./Léxicos#netflix);<br>3. [Usuário](./Léxicos#usuario) clica na lupa no canto superior esquerdo e escreve o nome do [gênero](./Léxicos#generos) a ser pesquisado;<b>[FA01]</b><br>4. [Títulos](./Léxicos#titulo) do [gênero](./Léxicos#generos) pesquisado encontrados são exibidos na tela.   
**Fluxo Alternativo**|**[FA01]**<br>O [usuário](./Léxicos#usuario) também pode ir até o [gênero](./Léxicos#generos) de sua preferência mostrado na página inicial do [catálogo](./Léxicos#catalogo) e passar o mouse em cima do nome da categoria e clicar em <i>"Ver Tudo"</i> <b>[FE01]</b>
**Fluxo de Exceção**| **[FE01]**<br>A opção <i>"Ver Tudo"</i> só é encontrada na [plataforma web](./Léxicos#web)
---

#### Registro da Inspeção - UC28
[![image](https://i.imgur.com/Y9BzB20.png)](https://i.imgur.com/Y9BzB20.png)
[![image](https://i.imgur.com/k88Qf1F.png)](https://i.imgur.com/k88Qf1F.png)

#### Medição da Inspeção - UC28
[![image](https://i.imgur.com/yLfSsge.png)](https://i.imgur.com/yLfSsge.png)

### <a name="UC10">UC10 - Pesquisar [Título](./Léxicos#titulo) por Nome </a>
| | |  
-|-
**Descrição**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) para pesquisar um [título](./Léxicos#titulo) no [catálogo](./Léxicos#catalogo) digitando o nome do [conteúdo](./Léxicos#conteudo) desejado.
**Ator(es)**| [Usuário](./Léxicos#usuario).
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido ver os resultados da pesquisa referente ao que foi digitado.
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja pesquisar [títulos](./Léxicos#titulo) no [catálogo](./Léxicos#catalogo) do [Netflix](./Léxicos#netflix):** <br>1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br>2. [Usuário](./Léxicos#usuario) escolhe um [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) da [conta](./Léxicos#conta);<br>3. [Usuário](./Léxicos#usuario) pesquisa um [título](./Léxicos#titulo) desejado;<br>4. [Títulos](./Léxicos#titulo) encontrados são exibidos na tela.   
**Fluxo de Exceção**| **[FE01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) pesquisa [títulos](./Léxicos#titulo) inexistentes no [catálogo](./Léxicos#catalogo) do [Netflix](./Léxicos#netflix):**<br> No passo 4 do FP01, o [usuário](./Léxicos#usuario) obtém como retorno uma página com [títulos](./Léxicos#titulo) semelhantes ao pesquisado, mas não é exatamente o desejado.
---

#### Registro da Inspeção - UC10
[![image](https://i.imgur.com/nLJUWIi.png)](https://i.imgur.com/nLJUWIi.png)
[![image](https://i.imgur.com/znxvge3.png)](https://i.imgur.com/znxvge3.png)

#### Medição da Inspeção - UC10
[![image](https://i.imgur.com/1I5BB3k.png)](https://i.imgur.com/1I5BB3k.png)

### <a name="UC31">UC31 - Ver a descrição de um [Título](./Léxicos#titulo) </a>
| | |  
-|-
**Descrição**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) da [Netflix](./Léxicos#netflix) para ver a descrição de um [filme](./Léxicos#filme), [série](./Léxicos#série) ou [documentario](./Léxicos#documentario).
**Ator(es)**| [Usuário](./Léxicos#usuario).
**Pré-condições**| Acesso à internet, acesso a [Netflix](./Léxicos#netflix), estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuário](./Léxicos#usuario) acessando a descrição do [título](./Léxicos#titulo) desejado.
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja visualizar a descrição de um [título](./Léxicos#titulo) da [Netflix](./Léxicos#netflix):** <br>1. [Usuário](./Léxicos#usuario) acessa a [Netflix](./Léxicos#netflix);<br>2. [Usuário](./Léxicos#usuario) escolhe o seu [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta) da [Netflix](./Léxicos#netflix);<br>3. [Usuário](./Léxicos#usuario) escolhe o [título](./Léxicos#titulo) [pesquisando pelo nome](#UC10);<b>[FA01]</b><br>4. [Usuário](./Léxicos#usuario) clica na seta para baixo que fica visivel ao passar o mouse na imagem do [título](./Léxicos#titulo);<br>5. O [usuário](./Léxicos#usuario) vê a descrição do [filme](./Léxicos#filme), [série](./Léxicos#série) ou [documentário](./Léxicos#documentario).   
**Fluxo Alternativo**|**[FA01]**<br>O [usuário](./Léxicos#usuario) encontra o [título](./Léxicos#titulo) na página inicial do [catálogo](./Léxicos#catalogo).
---

#### Registro da Inspeção - UC31
[![image](https://i.imgur.com/xIL38tV.png)](https://i.imgur.com/xIL38tV.png)
[![image](https://i.imgur.com/oJJchOS.png)](https://i.imgur.com/oJJchOS.png)

#### Medição da Inspeção - UC31
[![image](https://i.imgur.com/5cGJzn4.png)](https://i.imgur.com/5cGJzn4.png)

### <a name= "UC16">UC16 - Classificar Título</a>
|||
|--|--|
|**Descrição**| Esta funcionalidade é responsável pela avaliação de um [título](./Léxicos#titulo) na aplicação|
|**Ator(es)**|[Usuário](./Léxicos#usuario)|
|**Pré-condições**|[Usuário](./Léxicos#usuario) deve estar logado na aplicação <br> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br>|
|**Pós-condições**|[Título](./Léxicos#titulo) é avaliado|
|**Fluxo principal**|  Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja avaliar um [título](./Léxicos#titulo):<br> 1 .[Usuário](./Léxicos#usuario) deve pesquisar o título que quer avaliar. **[FE01]** <br> 2. [Usuário](./Léxicos#usuario) deve clicar em Classificar<br> 3.[Usuário](./Léxicos#usuario) deve clicar na avaliação que deseja dar ao [título](./Léxicos#titulo) pesquisado<br> 4.[Título](./Léxicos#titulo) é avaliado|
|**Fluxo de exceção**|**[FE01]** Verificação do [Título](./Léxicos#titulo)<br>No passo 1 do fluxo principal a aplicação verificará se o [título](./Léxicos#titulo) existe no [catálogo](./Léxicos#catalogo), caso não exista, a avaliação não poderá ser feita.|
---

#### Registro da Inspeção - UC16
[![image](https://i.imgur.com/AHwa97O.png)](https://i.imgur.com/AHwa97O.png)
[![image](https://i.imgur.com/Qh4O4QF.png)](https://i.imgur.com/Qh4O4QF.png)

#### Medição da Inspeção - UC16
[![image](https://i.imgur.com/3bXGA2C.png)](https://i.imgur.com/3bXGA2C.png)

### <a name= "UC19">UC19 - Compartilhar Título</a>
|||
|--|--|
|**Descrição**| Esta funcionalidade é responsável pelo compartilhamento de um [título](./Léxicos#titulo) na aplicação|
|**Ator(es)**|[Usuário](./Léxicos#usuario)|
|**Pré-condições**|[Usuário](./Léxicos#usuario) deve estar logado na aplicação mobile <br> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br>|
|**Pós-condições**|[Título](./Léxicos#titulo) é compartilhado|
|**Fluxo principal**|  Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja avaliar um [título](./Léxicos#titulo): <br> 1.[Usuário](./Léxicos#usuario) deve pesquisar o título que quer avaliar. **[FE01]** <br> 2. [Usuário](./Léxicos#usuario) deve clicar em Compartilhar<br> 3.[Usuário](./Léxicos#usuario) deve escolher a forma que deseja compartilhar o [título](./Léxicos#titulo) pesquisado<br> 4.[Título](./Léxicos#titulo) é compartilhado|
|**Fluxo de exceção**|**[FE01]** Verificação do nome do [Título](./Léxicos#titulo)<br>No passo 1 do fluxo principal a aplicação verificará se o [título](./Léxicos#titulo) existe no [catálogo](./Léxicos#catalogo), caso não exista, o [título](./Léxicos#titulo) não poderá ser compartilhado.|
---

#### Registro da Inspeção - UC19
[![image](https://i.imgur.com/bXy8D2y.png)](https://i.imgur.com/bXy8D2y.png)
[![image](https://i.imgur.com/EBk61hK.png)](https://i.imgur.com/EBk61hK.png)

#### Medição da Inspeção - UC19
[![image](https://i.imgur.com/ZtEbipd.png)](https://i.imgur.com/ZtEbipd.png)

### <a name="UC09">UC09 - Criar ['Minha Lista'](./Léxicos#minha_lista)</a>
| | |  
-|-
**Descrição**| Este caso de uso descreve o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) para criar uma lista de [filmes](./Léxicos#filme), [séries](./Léxicos#serie) ou [documentário](./Léxicos#documentario)s que deseja assistir posteriormente.
**Ator(es)**| [Usuário](./Léxicos#usuario).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido ver a [sua lista](./Léxicos#minha_lista).
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja adicionar [títulos](./Léxicos#titulo) à ['Minha Lista'](./Léxicos#minha_lista)**: <br>1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br>2. [Usuário](./Léxicos#usuario) escolhe um [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) da [conta](./Léxicos#conta);<br>3. [Usuário](./Léxicos#usuario)seleciona um [título](./Léxicos#titulo) a ser adicionado à ['Minha Lista'](./Léxicos#minha_lista);<br>4. [Título](./Léxicos#titulo) é adicionado à ['Minha Lista'](./Léxicos#minha_lista).   
**Fluxo de Exceção**| **[FE01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja adicionar [títulos](./Léxicos#titulo) à ['Minha Lista'](./Léxicos#minha_lista) e esse [título](./Léxicos#titulo) já existe na lista:**<br> No passo 3 do FP01, o [usuário](./Léxicos#usuario) vê na tela que o [título](./Léxicos#titulo) já está em '[Minha Lista](./Léxicos#minha_lista)', não sendo possível adicioná-lo novamente.
---

#### Registro da Inspeção - UC09
[![image](https://i.imgur.com/AkdoomQ.png)](https://i.imgur.com/AkdoomQ.png)
[![image](https://i.imgur.com/GxJmm0y.png)](https://i.imgur.com/GxJmm0y.png)

#### Medição da Inspeção - UC09
[![image](https://i.imgur.com/4xck3pp.png)](https://i.imgur.com/4xck3pp.png)

### <a name="UC25">UC25 - Solicitar séries e filmes </a>
| | |  
-|-
**Descrição**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) para solicitar filmes e séries.
**Ator(es)**| [Usuário](./Léxicos#usuario).
**Pré-condições**| Acesso à internet, acesso a [Netflix](./Léxicos#netflix).
**Pós-condições**| [Usuário](./Léxicos#usuario) acessando a página de [Centro de Ajuda](./Léxicos#centro_ajuda) da [Netflix](./Léxicos#netflix).
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja visualizar solicitar adição de séries e filmes no catálogo da [Netflix](./Léxicos#netflix):** <br>1. [Usuário](./Léxicos#usuario) acessa a [Netflix](./Léxicos#netflix) <b>[FA01]</b>;<br>2. [Usuário](./Léxicos#usuario) escolhe o seu [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta);<br>3. [Usuário](./Léxicos#usuario) passa o mouse sobre o icone do seu [perfil](./Léxicos#perfil);<br>4. [Usuário](./Léxicos#usuario) seleciona a opção <i>"Centro de Ajuda"</i>;<br>5. O [usuário](./Léxicos#usuario) é redirecionado para a página de [Centro de Ajuda](./Léxicos#centro_ajuda) da [Netflix](./Léxicos#netflix)<br/>6. O [Usuário](./Léxicos#usuario) clica em "Solicitação de [séries](./Léxicos#série) de TV ou [filmes](./Léxico#filme)" .<br/>7. O [Usuario](./Léxicos#usuario) insere o título da série ou filme.<br/>8. O [Usuario](./Léxicos#usuario) clica em "Enviar sugestão".
**Fluxo Alternativo**|**[FA01]**<br>O [usuário](./Léxicos#usuario) também pode acessar o [Centro de Ajuda](./Léxicos#centro_ajuda) simplesmente ao acessar o site help.netflix.com pelo seu navegador, sem ter que acessar a [plataforma de _streaming_](./Léxicos#streaming)
---

#### Registro da Inspeção - UC25
[![image](https://i.imgur.com/prI1wZc.png)](https://i.imgur.com/prI1wZc.png)
[![image](https://i.imgur.com/dexbxha.png)](https://i.imgur.com/dexbxha.png)

#### Medição da Inspeção - UC25
[![image](https://i.imgur.com/7cLZFSL.png)](https://i.imgur.com/7cLZFSL.png)

### <a name="UC38">UC38 - Acessar o [Centro de Ajuda](./Léxicos#centro_ajuda) </a>
| | |  
-|-
**Descrição**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) para acessar o [Centro de Ajuda](./Léxicos#centro_ajuda).
**Ator(es)**| [Usuário](./Léxicos#usuario).
**Pré-condições**| Acesso à internet, acesso a [Netflix](./Léxicos#netflix).
**Pós-condições**| [Usuário](./Léxicos#usuario) acessando a página de [Centro de Ajuda](./Léxicos#centro_ajuda) da [Netflix](./Léxicos#netflix).
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja visualizar o [Centro de Ajuda](./Léxicos#centro_ajuda) da [Netflix](./Léxicos#netflix):** <br>1. [Usuário](./Léxicos#usuario) acessa a [Netflix](./Léxicos#netflix) <b>[FA01]</b>;<br>2. [Usuário](./Léxicos#usuario) escolhe o seu [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta);<br>3. [Usuário](./Léxicos#usuario) passa o mouse sobre o icone do seu [perfil](./Léxicos#perfil);<br>4. [Usuário](./Léxicos#usuario) seleciona a opção <i>"Centro de Ajuda"</i>;<br>5. O [usuário](./Léxicos#usuario) é redirecionado para a página de [Centro de Ajuda](./Léxicos#centro_ajuda) da [Netflix](./Léxicos#netflix)
**Fluxo Alternativo**|**[FA01]**<br>O [usuário](./Léxicos#usuario) também pode acessar o [Centro de Ajuda](./Léxicos#centro_ajuda) simplesmente ao acessar o site help.netflix.com pelo seu navegador, sem ter que acessar a [plataforma de _streaming_](./Léxicos#streaming)
---

#### Registro da Inspeção - UC38
[![image](https://i.imgur.com/w0WkiYc.png)](https://i.imgur.com/w0WkiYc.png)
[![image](https://i.imgur.com/WSLdkBW.png)](https://i.imgur.com/WSLdkBW.png)

#### Medição da Inspeção - UC38
[![image](https://i.imgur.com/mxh4oxo.png)](https://i.imgur.com/mxh4oxo.png)
