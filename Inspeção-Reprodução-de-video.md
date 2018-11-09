### Sumário

- UC007 - [UC007 - Assistir Vídeo Por *Streaming*](#UC007)
- UC012 - [UC012 - Alterar legenda do *Streaming*](#UC012)
- UC011 - [UC011 - Alterar idioma do *Streaming*](#UC011)
- UC030 - [UC030 - Assistir Trailer](#UC030)
- UC017 - [UC017 - Alterar qualidade do player na plataforma web](#UC017)
- UC018 - [UC018 - Alterar qualidade do player na plataforma mobile](#UC018)
- UC029 - [UC029 - Utilizar a função de Audiodescrição](#UC029)
- UC027 - [UC027 - Assistir video no Chrome Cast](#UC027)


---

<br/>

**Título**| <a name="UC007">UC007 - Assistir Vídeo Por [*Streaming*](./Léxicos#streaming)</a>|
-|-
**Descrição**| Este caso de uso descreve o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) que deseja assistir determinado [filme](./Léxicos#filme), [série](./Léxicos#série) ou [documentário](./Léxicos#documentario).
**Ator(es)**| [Usuário](./Léxicos#usuario),[Netflix](./Léxicos#netflix).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuário](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido.
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja assistir um [contéudo](./Léxicos#conteudo):** <br>1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br>2. [Usuário](./Léxicos#usuario) escolhe um [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) da [conta](./Léxicos#conta);<br>3. [Usuário](./Léxicos#usuario) seleciona um [contéudo](./Léxicos#conteudo) a ser assistido;<br>4. O [contéudo](./Léxicos#conteudo) é reproduzido.    
**Fluxo Alternativo**| **[FA01]Este fluxo se inicia quando o usuário deseja assistir uma [série](./Léxicos#série):** <br>1. No terceiro passo do FP01, o [usuário](./Léxicos#usuario) pode escolher uma [série](./Léxicos#série) dentro do [catálogo](./Léxicos#catalogo) do [Netflix](./Léxicos#netflix);<br>2. [Usuário](./Léxicos#usuario) seleciona [episódio](./Léxicos#episodio) da [série](./Léxicos#série) que deseja assistir;<br>3. [Episódio](./Léxicos#episodio) é reproduzido. <br>**[FA02]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja assistir um [filme](./Léxicos#filme):** <br>1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br>2. [Usuário](./Léxicos#usuario) escolhe um [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) da [conta](./Léxicos#conta);<br>3. [Usuário](./Léxicos#usuario) seleciona um [filme](./Léxicos#filme) a ser assistido;<br>4. O [filme](./Léxicos#filme) é reproduzido.    
**Fluxo de Exceção**| **[FE01]Rede utilizada restringir a reprodução do vídeo por [*streaming*](./Léxicos#streaming)**<br>No passo 4 do FP01 e FA01, o vídeo não é reproduzido e uma mensagem de erro é apresentada.<br/>**[FE02]Vídeo restrito por [controle parental](./Léxicos#controle_dos_pais) que só pode ser acessado via [PIN](./Léxicos#pin).**<br>No passo 4 do FP01 e FA01, o vídeo não é reproduzido enquanto o [PIN](./Léxicos#pin) não for digitado.
---

<br/>

### Registro da Inspeção - UC007
![UC007](https://imgur.com/FmXIdPB.png)
![UC007](https://i.imgur.com/jhCvutX.png)

### Medição da Inspeção - UC007
<!-- ![UC007](https://i.imgur.com/Qg3BtW1.png) -->
---
<br/>

**Título**| <a name='UC012'>UC012 - Alterar legenda do [Streaming](./Léxicos#streaming)</a> |
-|-
**Descrição**| Alterar a língua da legenda do [conteúdo](./Léxicos#conteudo) que está sendo assistido.
**Ator(es)**| [Usuario](./Léxicos#usuario),[Netflix](./Léxicos#netflix).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta), estar assistindo a algum [Conteúdo](./Léxicos#conteudo).
**Pós-condições**| [Usuario](./Léxicos#usuario) verá a legenda com a língua selecionada.
**Fluxo Principal**| <b>[FP001]Este fluxo se inicia quando o usuário deseja alterar a legenda do [Streaming](./Léxicos#streaming):</b> <br />1. [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>2. [Usuario](./Léxicos#usuario) seleciona um [Título](./Léxicos#titulo).<br/>3. [Usuario](./Léxicos#usuario) clica em alterar linguagem da legenda. **[FE001]**<b>[FA01]</b><br/>4. O [streaming](./Léxicos#streaming) começa a ter legenda com a linguagem escolhida.
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso a linguagem a ser escolhida já esteja selecionada.
**Fluxo de Exceção**| **[FE001]**<br />Não existir a legenda desejada para o [conteúdo](./Léxicos#titulo) desejado
---

<br/>

### Registro da Inspeção - UC012
![UC012](https://imgur.com/gKC2niq.png)
![UC012](https://imgur.com/M9YeDZL.png)

### Medição da Inspeção - UC012
<!-- ![UC012](https://i.imgur.com/Qg3BtW1.png) -->
---
<br/>

**Título**| <a name='UC011'><a name='UC011'>UC011 - Alterar idioma do [Streaming](./Léxicos#streaming)</a>|
-|-
**Descrição**| Alterar o idioma do [conteúdo](./Léxicos#conteudo) que está sendo assistido.
**Ator(es)**| [Usuario](./Léxicos#usuario), Netflix.
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta), estar assistindo a algum [Conteúdo](./Léxicos#conteudo).
**Pós-condições**| [Usuario](./Léxicos#usuario) ouve o idioma com a língua selecionada.
**Fluxo Principal**| <b>[FP001]Este fluxo se inicia quando o usuário deseja alterar o idioma do [Streaming](./Léxicos#streaming):</b> <br />1. [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/>2. Usuário seleciona um [Título](./Léxicos#titulo).<br/>3. [Usuario](./Léxicos#usuario) clica em alterar linguagem. **[FE001]**<b>[FA01]</b><br/>4. O [streaming](./Léxicos#streaming) começa a ter aúdio com a linguagem escolhida.
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Caso a linguagem a ser escolhida já esteja selecionada.
**Fluxo de Exceção**| **[FE001]**<br />Não existir o idioma desejada para o [conteúdo](./Léxicos#titulo) desejado.
---

<br/>

### Registro da Inspeção - UC011
![UC011](https://imgur.com/7VaTfdm.png)
![UC011](https://imgur.com/2lx5TZu.png)

### Medição da Inspeção - UC01
<!-- ![UC011](https://i.imgur.com/Qg3BtW1.png)
 -->
 ---
<br/>

**Título**| <a name='UC030'>UC030 - Assistir [Trailer](./Léxicos#trailer)</a>|  
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o [usuário](./Léxicos#usuario) de assistir o [trailer](./Léxicos#trailer) antes de decidir ver o [título](./Léxicos#titulo)
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| [Usuário](./Léxicos#usuario) deve estar logado na aplicação <br/> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br/> [Usuário](./Léxicos#usuario) deve estar em seu [perfil](./Léxicos#perfil)<br/>
**Pós-condições**| [Usuário](./Léxicos#usuario) assitirá o [trailer](./Léxicos#trailer) do [filme](./Léxicos#filme), [série](./Léxicos#série) ou [documentário](./Léxicos#documentario) desejado |
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja assistir o [trailer](./Léxicos#trailer) do [título](./Léxicos#titulo) desejado:</b> <br/> 1. [Usuário](./Léxicos#usuario) deve escolher e selecionar o [título](./Léxicos#titulo) desejado <br/> 2. [Usuário](./Léxicos#usuario) deve selecionar a opção de descrição do [título](./Léxicos#titulo)<br/>3. O [usuário](./Léxicos#usuario) deve selecionar a opção de <i>"Trailer e Mais"</i> <b>[FE01]</b><br/>4. O [usuário](./Léxicos#usuario) seleciona o [trailer](./Léxicos#trailer) para assistir<b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Um [título](./Léxicos#titulo) pode possuir mais de uma opção de [trailer](./Léxicos#trailer) para ser assistido
**Fluxo de exceção**| <b>[FE01]</b> <br/> Caso não possua a opção <i>"Trailer e mais"</i> o [título](./Léxicos#titulo) não possui [trailers](./Léxicos#trailer) para serem assistidos.
---

<br/>

### Registro da Inspeção - UC030
![UC030](https://imgur.com/di8Zjda.png)
![UC030](https://imgur.com/V33SO2h.png)

### Medição da Inspeção - UC030
<!-- ![UC030](https://i.imgur.com/Qg3BtW1.png)
 -->---
<br/>

**Título**| <a name='UC017'>UC017 - Alterar qualidade do [player](./Léxicos#player) na [plataforma web](./Léxicos#web)</a>| 
-|-
**Descrição**| E a funcionalidade onde é  possivel o [usuário](./Léxicos#usuario) definir previamente a qualidade do [streaming](./Léxicos#streaming) independente da qualidade de conexão, definindo para todos os [streaming](./Léxicos#streaming) que for assistir. 
**Ator(es)**| [Usuário](./Léxicos#usuario),[Netflix](./Léxicos#netflix),[plataforma web](./Léxicos#web).
**Pré-condições**| [Usuário](./Léxicos#usuario) deve estar logado na aplicação <br/> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br/> [Usuário](./Léxicos#usuario) deve estar em seu [perfil](./Léxicos#perfil)<br/>
**Pós-condições**| [Usuário](./Léxicos#usuario) assitirá o [trailer](./Léxicos#trailer) do [filme](./Léxicos#filme), [série](./Léxicos#série) ou [documentário](./Léxicos#documentario) desejado |
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja definir pela [plataforma web](./Léxicos#web) a qualidade desejada:</b> <br/> 1. [Usuário](./Léxicos#usuario) deve entrar nas configurações da [Conta](./Léxicos#conta). <br/> 2. O [Usuario](./Léxicos#usuario) deve entrar em configurações de reprodução.<br/>3. O [Usuario](./Léxicos#usuario) seleciona entre qualidade automática, baixa, média e alta. <b>[FE01]</b><br/>4. O [Usuario](./Léxicos#usuario) clica em salvar.<b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> [Usuario](./Léxicos#usuario) clica no botão cancelar. <br /> [FA02]</b> <br/> [Usuario](./Léxicos#usuario) clica em outro botão e sai da página sem salvar.
**Fluxo de exceção**| <b>[FE01]</b> <br/> [Usuario](./Léxicos#usuario) não possuir velocidade de internet boa o bastante para manter a qualidade do [streaming](./Léxicos#streaming) e acabar sem reprodução até carregar o video com a qualidade pré-definida.<br/>[FE02]</b> <br/> [Usuario](./Léxicos#usuario) definir a qualidade como automática.
---

<br/>

### Registro da Inspeção - UC017
![UC017](https://imgur.com/o0DX4cA.png)
![UC017](https://imgur.com/1Bu7qci.png)

### Medição da Inspeção - UC017
<!-- ![UC017](https://i.imgur.com/Qg3BtW1.png)
 -->---
<br/>

**Título**| <a name='UC018'>UC018 - Alterar qualidade do [player](./Léxicos#player) na [plataforma mobile](./Léxicos#mobile)</a>| 
-|-
**Descrição**| E a funcionalidade onde é  possivel o [usuário](./Léxicos#usuario) definir previamente a qualidade do [streaming](./Léxicos#streaming) independente da qualidade de conexão, definindo para todos os [streaming](./Léxicos#streaming) que for assistir. 
**Ator(es)**| [Usuário](./Léxicos#usuario),[Netflix](./Léxicos#netflix),[plataforma mobile](./Léxicos#mobile).
**Pré-condições**| [Usuário](./Léxicos#usuario) deve estar logado na aplicação <br/> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br/> [Usuário](./Léxicos#usuario) deve estar em seu [perfil](./Léxicos#perfil)<br/>
**Pós-condições**| [Usuário](./Léxicos#usuario) assitirá o [trailer](./Léxicos#trailer) do [filme](./Léxicos#filme), [série](./Léxicos#série) ou [documentário](./Léxicos#documentario) desejado |
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja definir pela [plataforma mobile](./Léxicos#mobile) a qualidade desejada:</b> <br/> 1. [Usuário](./Léxicos#usuario) deve entrar nas configurações da [Conta](./Léxicos#conta). <br/> 2. O [Usuario](./Léxicos#usuario) deve entrar em configurações de reprodução.<br/>3. O [Usuario](./Léxicos#usuario) seleciona entre qualidade automática, baixa, média e alta. <b>[FE01]</b><br/>4. O [Usuario](./Léxicos#usuario) clica em salvar.<b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> [Usuario](./Léxicos#usuario) clica no botão cancelar. <br /> [FA02]</b> <br/> [Usuario](./Léxicos#usuario) clica em outro botão e sai da página sem salvar.
**Fluxo de exceção**| <b>[FE01]</b> <br/> [Usuario](./Léxicos#usuario) não possuir velocidade de internet boa o bastante para manter a qualidade do [streaming](./Léxicos#streaming) e acabar sem reprodução até carregar o video com a qualidade pré-definida.<br/>[FE02]</b> <br/> [Usuario](./Léxicos#usuario) definir a qualidade como automática.
---

<br/>

### Registro da Inspeção - UC018
![UC018](https://imgur.com/jocjEM2.png)
![UC018](https://imgur.com/0K75BB4.png)

### Medição da Inspeção - UC018
<!-- ![UC018](https://i.imgur.com/Qg3BtW1.png)
 -->---
<br/>

**Título**| <a name='UC029'>UC029 - Utilizar a função de [Audiodescrição](./Léxicos#Audiodescricao)</a>| 
-|-
**Descrição**| E a funcionalidade que permite o [usuário](./Léxicos#usuario) utilizar a [Audiodescrição](./Léxicos#Audiodescricao) durante o [streaming](./Léxicos#streaming) como forma de acessibilidade ao conteúdo. 
**Ator(es)**| [Usuário](./Léxicos#usuario),[Netflix](./Léxicos#netflix).
**Pré-condições**| [Usuário](./Léxicos#usuario) deve estar logado na aplicação <br/> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br/> [Usuário](./Léxicos#usuario) deve estar em seu [perfil](./Léxicos#perfil)<br/>
**Pós-condições**| [Usuário](./Léxicos#usuario) assitirá o [trailer](./Léxicos#trailer), [filme](./Léxicos#filme), [série](./Léxicos#série) ou [documentário](./Léxicos#documentario) desejado com a [Audiodescrição](./Léxicos#Audiodescricao)|
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja ativar a [Audiodescrição](./Léxicos#Audiodescricao):</b> <br/> 1. [Usuário](./Léxicos#usuario) deve iniciar o [streaming](./Léxicos#streaming) do conteúdo desejado. <br/> 2. O [Usuario](./Léxicos#usuario) deve entrar em configurações de reprodução.<br/>3. O [Usuario](./Léxicos#usuario) habilita a [Audiodescrição](./Léxicos#Audiodescricao). <b>[FE01]</b><br/>4. O [Usuario](./Léxicos#usuario) clica em salvar.<b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> [Usuario](./Léxicos#usuario) clica no botão cancelar. <br /> [FA02]</b> <br/> [Usuario](./Léxicos#usuario) clica em outro botão e sai da página sem salvar.
**Fluxo de exceção**| <b>[FE01]</b> <br/> [Usuario](./Léxicos#usuario) não consegue utilizar a [Audiodescrição](./Léxicos#Audiodescricao) caso o [streaming](./Léxicos#streaming) selecionado não possua essa opção.
---

<br/>

### Registro da Inspeção - UC029
![UC029](https://imgur.com/j7d9qm1.png)
![UC029](https://imgur.com/iD2a2ET.png)

### Medição da Inspeção - UC029
<!-- ![UC029](https://i.imgur.com/Qg3BtW1.png)
 -->---
<br/>

**Título**| <a name='UC027'>UC027 - Assistir video no Chrome Cast</a> |  
-|-
**Descrição**| E a funcionalidade que permite o [usuário](./Léxicos#usuario) assistir video por [streaming](./Léxicos#streaming) através transmitindo para o Chrome Cast
**Ator(es)**| [Usuário](./Léxicos#usuario),[Netflix](./Léxicos#netflix).
**Pré-condições**| [Usuário](./Léxicos#usuario) deve estar logado na aplicação <br/> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br>Chrome Cast conectado ao mesmo Wifi do dispositivo<br/> [Usuário](./Léxicos#usuario) deve estar em seu [perfil](./Léxicos#perfil)<br>
**Pós-condições**| [Usuario](./Léxicos#usuario) poderá assistir [streaming](./Léxicos#streaming) na tv através do chrome Cast|
**Fluxo Principal**| <b>[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja ativar opção de assistir com Chrome Cast:</b> <br/> 1. [Usuario](./Léxicos#usuario) seleciona um video [streaming](./Léxicos#streaming) para assistir <br> 2. Se um Chrome Cast estiver disponivel, aparecerá a opção de conectar na tela de [streaming](./Léxicos#streaming)[FE01]<br/>3. [Usuario](./Léxicos#usuario) Seleciona a opção de assistir via Chorme Cast [FA01]<br/> 4. [Usuário](./Léxicos#usuario) Seleciona Chrome Cast desejado [FE02]<br/>5. [Usuário](./Léxicos#usuario) Assiste via Chrome Cast [FE03]<br/>
**Fluxo Alternativo**|[FA01]</b> <br/> [Usuario](./Léxicos#usuario) clica no botão cancelar. <br />
**Fluxo de exceção**| [FE01] <br/> [Usuario](./Léxicos#usuario) não consegue utilizar o Chrome Cast caso não tenha disponivel.<br> [FE02] <br>Erro ao conectar ao Chrome Cast<br> [FE03] <br> Dispositivo perde conexão com o Chrome Cast sendo desconectado no meio do [streaming](./Léxicos#streaming)
---

<br/>

### Registro da Inspeção - UC027
![UC027](https://imgur.com/PIUuqGd.png)
![UC027](https://imgur.com/Gse4KZZ.png)

### Medição da Inspeção - UC027
<!-- ![UC027](https://i.imgur.com/Qg3BtW1.png)
 -->---
<br/>
