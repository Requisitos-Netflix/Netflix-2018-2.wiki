![imagem](https://uploaddeimagens.com.br/images/001/649/680/original/Titulos.png?1538531453)

## Especificação de casos de uso
#### Sumário
- [UC01 - Buscar por Gênero](#UC01)
- [UC02 - Pesquisar Título por Nome](#UC02)
- [UC03 - Ver a Descrição do Título](#UC03)
- [UC04 - Classificar Título](#UC04)
- [UC05 - Compartilhar Título](#UC05)
- [UC06 - Criar 'Minha Lista'](#UC06)
- [UC07 - Solicitar Filmes e Séries](#UC07)
- [UC08 - Acessar Central de Ajuda](#UC08)

### <a name="UC06">UC06 - Criar ['Minha Lista'](./Léxicos#minha_lista)</a>
| | |  
-|-
**Descrição**| Este caso de uso descreve o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) para criar uma lista de [filmes](./Léxicos#filme), [séries](./Léxicos#serie) ou [documentário](./Léxicos#documentario)s que deseja assistir posteriormente.
**Ator(es)**| [Usuário](./Léxicos#usuario).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido ver a [sua lista](./Léxicos#minha_lista).
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja adicionar [títulos](./Léxicos#titulo) à ['Minha Lista'](./Léxicos#minha_lista):** <br>1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br>2. [Usuário](./Léxicos#usuario) escolhe um [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) da [conta](./Léxicos#conta);<br>3. Usuário seleciona um [título](./Léxicos#titulo) a ser adicionado à ['Minha Lista'](./Léxicos#minha_lista);<br>4. [Título](./Léxicos#titulo) é adicionado à ['Minha Lista'](./Léxicos#minha_lista).   
**Fluxo de Exceção**| **[FE01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja adicionar [títulos](./Léxicos#titulo) à ['Minha Lista'](./Léxicos#minha_lista) e esse [título](./Léxicos#titulo) já existe na lista:**<br> No passo 3 do FP01, o [usuário](./Léxicos#usuario) vê na tela que o título já está em '[Minha Lista](./Léxicos#minha_lista)', não sendo possível adicioná-lo novamente. 
---