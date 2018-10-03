![imagem](https://i.imgur.com/Fl5H75I.png)

## Especificação de casos de uso
#### Sumário
- [UC03 - Acessar seção kids](#UC03)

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

### **UC07 - Excluir Perfil**
|||
|--|--|
|**Descrição**| Esta funcionalidade é responsável pela exclusão de um [perfil](./Léxicos#perfil) na aplicação|
|**Ator(es)**|[Usuário](./Léxicos#usuario)|
|**Pré-condições**|[Usuário](./Léxicos#usuario) deve estar logado na aplicação <br> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br> [Usuário](./Léxicos#usuario) deve possuir mais de um [perfil](./Léxicos#perfil)|
|**Pós-condições**|[Perfil](./Léxicos#perfil) é excluido|
|**Fluxo principal**|  Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja excluir um [perfil](./Léxicos#perfil):<br>[Usuário](./Léxicos#usuario) deve abrir o menu lateral. <br>[Usuário](./Léxicos#usuario) deve clicar em gerenciar perfis<br>[Usuário](./Léxicos#usuario) deve clicar no [perfil](./Léxicos#perfil) a ser excluido<br>[Usuário](./Léxicos#usuario) deve clicar em excluir [perfil](./Léxicos#perfil) e confirmar a exclusão**[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação da quantidade de perfis**<br>No passo 4 do fluxo principal a aplicação verificará se o [usuário](./Léxicos#usuario) possui mais de um [perfil](./Léxicos#perfil), se não, o sistema ocultará a opção de excluir [perfil](./Léxicos#perfil).|
---

**Título**| <a name="UC03">UC03 -Acessar seção kids</a>|
-|-
**Descrição**| Este caso de uso descreve o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) que deseja acessar o perfil que contém apenas determinados [filmes](./Léxicos#filme) ou  [séries](./Léxicos#série) [infantis](./Léxicos#perfil_infantil).
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix).
**Pós-condições**| [Usuário](./Léxicos#usuario) estará em um [perfil](./Léxicos#perfil) somente com [contéudo infantil](./Léxicos#perfil_infantil).
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja acessar [seção kids](./Léxicos#Secao_kids):** <br>**[FE01]**1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br>**[FA01]**2. [Usuário](./Léxicos#usuario) escolhe o [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) [infantil](./Léxicos#perfil_infantil) da [conta](./Léxicos#conta);  
**Fluxo Alternativo**| **[FA01]Este fluxo se inicia quando o usuário deseja acessar contéudo infantil:** <br>No segundo passo do FP01, o [usuário](./Léxicos#usuario) pode escolher ou criar outro [perfil](./Léxicos#perfil) que não seja o [infantil](./Léxicos#perfil_infantil);<b />
**Fluxo de Exceção**| **[FE01] [Usuário](./Léxicos#usuario) Não consegue fazer [login](./Léxicos#login) na [netflix](./Léxicos#netflix) por conta de falta de conexão**<br>No passo 1 do FP01 o [usuário](./Léxicos#usuario) pode não conseguir conexão para completar o [login](./Léxicos#login).
---