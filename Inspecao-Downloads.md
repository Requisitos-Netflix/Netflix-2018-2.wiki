### Sumário

- UC08 - [Fazer Download](#download)
- UC15 - [Excluir Download](#edownload)

---
<br/>

### <a name="download">UC08 - [Fazer *download*](./Léxicos#download) do vídeo </a>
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

### Registro da Inspeção - UC08
![uc08](https://i.imgur.com/VD1Et31.jpg)
![uc08_2](https://i.imgur.com/UZrRy9tg.jpg)

### Medição da Inspeção - UC08
![uc08Medicao](https://i.imgur.com/8t95L4I.jpg)
---
<br/>

### <a name="edownload">UC15 - [Excluir *download*](./Léxicos#download) do vídeo </a>
|||
|--|--|
|**Descrição**| Este caso de uso descreve a exclusão de um [*download*](./Léxicos#download) que fora feito pelo [usuário](./Léxicos#usuario).|
|**Ator(es)**|[Usuário](./Léxicos#usuario)|
|**Pré-condições**|[Usuário](./Léxicos#usuario) deve estar logado na aplicação <br> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br> [Usuário](./Léxicos#usuario) deve possuir ao menos um [*download*](./Léxicos#download)|
|**Pós-condições**|Vídeo é excluido|
|**Fluxo principal**|  Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja excluir um vídeo :<br>1. [Usuário](./Léxicos#usuario) deve clicar na aba downloads localizada no menu <br> 2. [Usuário](./Léxicos#usuario) deve clicar no [título](./Léxicos#titulo) que deseja remover **[FA01]** **[FE01]** <br>3. [Usuário](./Léxicos#usuario) deve clicar no [título](./Léxicos#titulo) a ser excluido<br> 4. [Usuário](./Léxicos#usuario) deve clicar em excluir [*download*](./Léxicos#download) e confirmar a exclusão<br> 5. [Título](./Léxicos#titulo) removido.|
|**Fluxo Alternativo**|**[FA01]** **Verifica se o [título](./Léxicos#titulo) é uma série**<br> No passo 2, [usuário](./Léxicos#usuario) seleciona a temporada;<br> [Usuário](./Léxicos#usuario) seleciona o episódio a ser removido.<br>[Usuário](./Léxicos#usuario) deve clicar em excluir [*download*](./Léxicos#download) e confirmar a exclusão<br> [Título](./Léxicos#titulo) removido.|
|**Fluxo de exceção**|**[FE01] Verificação da quantidade de [*downloads*](./Léxicos#download)**<br>No passo 2 do fluxo principal a aplicação verificará se o [usuário](./Léxicos#usuario) possui pelo menos um [título](./Léxicos#titulo). Caso não haja, o sistema ocultará a opção de excluir [*download*](./Léxicos#download).|
---

### Registro da Inspeção - UC15
![uc15](https://i.imgur.com/FWTNQnD.jpg)
![uc15_2](https://i.imgur.com/6RCMp74.jpg)

### Medição da Inspeção - UC15
![uc15Medicao](https://i.imgur.com/0rgNCjr.jpg)
---
<br/>
