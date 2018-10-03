![imagem](https://i.imgur.com/Fl5H75I.png)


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
