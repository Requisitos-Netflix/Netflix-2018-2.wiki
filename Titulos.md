![imagem](https://i.imgur.com/Dh5oMAV.png)

## Especificação de casos de uso
#### Sumário
- [UC01 - Buscar por Gênero](#UC01)
- [UC02 - Pesquisar Título por Nome](#UC02)
- [UC03 - Ver a Descrição do Título](#UC03)
- [UC16 - Classificar Título](#UC16)
- [UC19 - Compartilhar Título](#UC19)
- [UC06 - Criar 'Minha Lista'](#UC06)
- [UC07 - Solicitar Filmes e Séries](#UC07)
- [UC08 - Acessar Central de Ajuda](#UC08)

### <a name="UC01">UC01 - Buscar [Títulos](./Léxicos#titulo) por [Gênero](./Léxicos#generos) </a>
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

### <a name="UC02">UC02 - Pesquisar [Título](./Léxicos#titulo) por Nome </a>
| | |  
-|-
**Descrição**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) para pesquisar um [título](./Léxicos#titulo) no [catálogo](./Léxicos#catalogo) digitando o nome do [conteúdo](./Léxicos#conteudo) desejado.
**Ator(es)**| [Usuário](./Léxicos#usuario).
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido ver os resultados da pesquisa referente ao que foi digitado.
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja pesquisar [títulos](./Léxicos#titulo) no [catálogo](./Léxicos#catalogo) do [Netflix](./Léxicos#netflix):** <br>1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br>2. [Usuário](./Léxicos#usuario) escolhe um [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) da [conta](./Léxicos#conta);<br>3. [Usuário](./Léxicos#usuario) pesquisa um [título](./Léxicos#titulo) desejado;<br>4. [Títulos](./Léxicos#titulo) encontrados são exibidos na tela.   
**Fluxo de Exceção**| **[FE01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) pesquisa [títulos](./Léxicos#titulo) inexistentes no [catálogo](./Léxicos#catalogo) do [Netflix](./Léxicos#netflix):**<br> No passo 4 do FP01, o [usuário](./Léxicos#usuario) obtém como retorno uma página com [títulos](./Léxicos#titulo) semelhantes ao pesquisado, mas não é exatamente o desejado.
---

### <a name= "UC16" -'UC16'>UC16 - Classificar Título</a>
|||
|--|--|
|**Descrição**| Esta funcionalidade é responsável pela avaliação de um [título](./Léxicos#titulo) na aplicação|
|**Ator(es)**|[Usuário](./Léxicos#usuario)|
|**Pré-condições**|[Usuário](./Léxicos#usuario) deve estar logado na aplicação <br> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br>|
|**Pós-condições**|[Título](./Léxicos#titulo) é avaliado|
|**Fluxo principal**|  Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja avaliar um [título](./Léxicos#titulo):<br>[Usuário](./Léxicos#usuario) deve pesquisar o título que quer avaliar. **[FE01]** <br>[Usuário](./Léxicos#usuario) deve clicar em Classificar<br>[Usuário](./Léxicos#usuario) deve clicar na avaliação que deseja dar ao [título](./Léxicos#titulo) pesquisado<br>[Título](./Léxicos#titulo) é avaliado|
|**Fluxo de exceção**|**[FE01] Verificação do [Título](./Léxicos#titulo) **<br>No passo 1 do fluxo principal a aplicação verificará se o [título](./Léxicos#titulo) existe no [catálogo](./Léxicos#catalogo), caso não exista, a avaliação não poderá ser feita.|

### <a name= "UC19" -'UC19'>UC19 - Compartilhar Título</a>
|||
|--|--|
|**Descrição**| Esta funcionalidade é responsável pelo compartilhamento de um [título](./Léxicos#titulo) na aplicação|
|**Ator(es)**|[Usuário](./Léxicos#usuario)|
|**Pré-condições**|[Usuário](./Léxicos#usuario) deve estar logado na aplicação mobile <br> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br>|
|**Pós-condições**|[Título](./Léxicos#titulo) é compartilhado|
|**Fluxo principal**|  Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja avaliar um [título](./Léxicos#titulo):<br>[Usuário](./Léxicos#usuario) deve pesquisar o título que quer avaliar. **[FE01]** <br>[Usuário](./Léxicos#usuario) deve clicar em Compartilhar<br>[Usuário](./Léxicos#usuario) deve escolher a forma que deseja compartilhar o [título](./Léxicos#titulo) pesquisado<br>[Título](./Léxicos#titulo) é compartilhado|
|**Fluxo de exceção**|**[FE01] Verificação do nome do [Título](./Léxicos#titulo) **<br>No passo 1 do fluxo principal a aplicação verificará se o [título](./Léxicos#titulo) existe no [catálogo](./Léxicos#catalogo), caso não exista, o [título](./Léxicos#titulo) não poderá ser compartilhado.|

### <a name="UC06">UC06 - Criar ['Minha Lista'](./Léxicos#minha_lista)</a>
| | |  
-|-
**Descrição**| Este caso de uso descreve o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) para criar uma lista de [filmes](./Léxicos#filme), [séries](./Léxicos#serie) ou [documentário](./Léxicos#documentario)s que deseja assistir posteriormente.
**Ator(es)**| [Usuário](./Léxicos#usuario).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido ver a [sua lista](./Léxicos#minha_lista).
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja adicionar [títulos](./Léxicos#titulo) à ['Minha Lista'](./Léxicos#minha_lista):** <br>1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br>2. [Usuário](./Léxicos#usuario) escolhe um [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) da [conta](./Léxicos#conta);<br>3. [Usuário](./Léxicos#usuario)seleciona um [título](./Léxicos#titulo) a ser adicionado à ['Minha Lista'](./Léxicos#minha_lista);<br>4. [Título](./Léxicos#titulo) é adicionado à ['Minha Lista'](./Léxicos#minha_lista).   
**Fluxo de Exceção**| **[FE01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja adicionar [títulos](./Léxicos#titulo) à ['Minha Lista'](./Léxicos#minha_lista) e esse [título](./Léxicos#titulo) já existe na lista:**<br> No passo 3 do FP01, o [usuário](./Léxicos#usuario) vê na tela que o [título](./Léxicos#titulo) já está em '[Minha Lista](./Léxicos#minha_lista)', não sendo possível adicioná-lo novamente.
---

### <a name="UC08">UC08 - Acessar o [Centro de Ajuda](./Léxicos#centro_ajuda) </a>
| | |  
-|-
**Descrição**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) para acessar o [Centro de Ajuda](./Léxicos#centro_ajuda).
**Ator(es)**| [Usuário](./Léxicos#usuario).
**Pré-condições**| Acesso à internet, acesso a [Netflix](./Léxicos#netflix).
**Pós-condições**| [Usuário](./Léxicos#usuario) acessando a página de [Centro de Ajuda](./Léxicos#centro_ajuda) da [Netflix](./Léxicos#netflix).
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja visualizar o [Centro de Ajuda](./Léxicos#centro_ajuda) da [Netflix](./Léxicos#netflix):** <br>1. [Usuário](./Léxicos#usuario) acessa a [Netflix](./Léxicos#netflix) <b>[FA01]</b>;<br>2. [Usuário](./Léxicos#usuario) escolhe o seu [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta);<br>3. [Usuário](./Léxicos#usuario) passa o mouse sobre o icone do seu [perfil](./Léxicos#perfil);<br>4. [Usuário](./Léxicos#usuario) seleciona a opção <i>"Centro de Ajuda"</i>;<br>5. O [usuário](./Léxicos#usuario) é redirecionado para a página de [Centro de Ajuda](./Léxicos#centro_ajuda) da [Netflix](./Léxicos#netflix)
**Fluxo Alternativo**|**[FA01]**<br>O [usuário](./Léxicos#usuario) também pode acessar o [Centro de Ajuda](./Léxicos#centro_ajuda) simplesmente ao acessar o site help.netflix.com pelo seu navegador, sem ter que acessar a [plataforma de _streaming_](./Léxicos#streaming)
---
