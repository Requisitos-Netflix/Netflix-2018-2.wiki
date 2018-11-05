### Sumário

- UC01 - [Fazer Login no Netflix](#login)
- UC02 - [Cadastrar Conta no Netflix](#cadastrar)
- UC03 - [Criar um Perfil](#perfil)
- UC04 - [Selecionar Perfil](#sperfil)
- UC05 - [Editar Perfil](#eperfil)
- UC06 - [Cancelar Conta](#cancelar)

---
<br/>

### UC01 - <a name='cadastrar'>Cadastrar [Conta](./Léxicos#conta) no [Netflix](./Léxicos#netflix)</a>
----------------

|||
|--|--|
**Descrição**| Processo realizado por um não [Usuario](./Léxicos#usuario) do [Netflix](./Léxicos#netflix), que quer se cadastrar no sistema.
**Ator(es)**| Não [Usuario](./Léxicos#usuario)
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix) e não pode ter o email já vinculado à uma [Conta](./Léxicos#conta) do [Netflix](./Léxicos#netflix).
**Pós-condições**| A [Conta](./Léxicos#conta) do não [Usuario](./Léxicos#usuario) é cadastrada e ele se torna um [Usuario](./Léxicos#usuario) do [Netflix](./Léxicos#netflix).
**Fluxo Principal**| **[FP01] Este fluxo se inicia quando o [Usuario](./Léxicos#usuario) deseja realizar cadastro na aplicação:**<br/>**1.** Não [Usuario](./Léxicos#usuario) clica no botão "Assista um mês grátis".<br/> **2.** Não [Usuario](./Léxicos#usuario) escolhe um [plano](./Léxicos#pacote).<br/>**3.** Não [Usuario](./Léxicos#usuario) insere email e senha.<br/>**4.** Não [Usuario](./Léxicos#usuario) seleciona método de pagamento.<br/>**5.** Não [Usuario](./Léxicos#usuario) cadastra informações bancárias.<br/>**6.** Não [Usuario](./Léxicos#usuario) clica em "finalizar cadastro".  **[FE01]**
**Fluxo Alternativo** |**[FA01] Usuário associa-se com sua conta do Facebook.** **[FE01]**<br/>No passo 3 do fluxo principal o [usuario](./Léxicos#usuario) tem a opção de associar sua [conta](./Léxicos#conta) com a [conta](./Léxicos#conta) do seu Facebook e retorna ao fluxo principal no passo 4.
**Fluxo de Exceção**| **[FE01] Verificação de conexão à internet.**<br/>No passo 6 do fluxo principal e no 1 do fluxo alternativo, a aplicação verifica se o [usuario](./Léxicos#usuario) está conectado a internet, se não, o sistema não permitirá o cadastro na aplicação. <br/>**[FE02] Ocorre quando o método de pagamento é recusado.**<br/>No passo 5 do fluxo principal, o sistema informa que o método de pagamento é inválido.
---
<br/>

### Registro da Inspeção - UC01
![uc01](https://i.imgur.com/qG0UZf9.png)
![uc01](https://i.imgur.com/pOuFbWh.png)

### Medição da Inspeção - UC01
![uc02Medicao](https://i.imgur.com/Qg3BtW1.png)
---
<br/>

### UC02 - <a name='login'>Fazer [login](./Léxicos#login) no [Netflix](./Léxicos#netflix)</a>
----------------

|||
|--|--|
**Descrição**|Descrever o processo realizado por um [Usuario](./Léxicos#usuario) do [Netflix](./Léxicos#netflix), que quer fazer [login](./Léxicos#login) no sistema.
**Ator(es)**| [Usuario](./Léxicos#usuario)
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix) e estar [cadastrado](#cadastrar) no [Netflix](./Léxicos#netflix).
**Pós-condições**| [Usuario](./Léxicos#usuario) [logado](./Léxicos#login) no sistema.
**Fluxo Principal**| **[FP01] Este fluxo se inicia quando o [usuario](./Léxicos#usuario) deseja realizar [login](./Léxicos#login) na aplicação:**<br/>**1.**  [Usuario](./Léxicos#usuario) insere email e senha usados durante o [cadastro](#cadastrar).<br/> **2.** [Usuário](./Léxicos#usuario) clica em "Entrar"**[FE01]**
**Fluxo Alternativo** |**[FA01] [Usuario](./Léxicos#usuario) faz o login com sua [conta](./Léxicos#conta) do Facebook.** **[FE01]**<br/>No passo 1 do fluxo principal o [usuario](./Léxicos#usuario) tem a opção de entrar com seu Facebook caso ele tenha escolhido durante o [cadastro](#cadastrar) e retorna ao fluxo principal no passo 2.
**Fluxo de Exceção**| **[FE01] Verificação de conexão à internet.**<br/>No passo 2 do fluxo principal e no 1 do fluxo alternativo, a aplicação verifica se o [usuario](./Léxicos#usuario) está conectado a internet, se não, o sistema não permitirá o [login](./Léxicos#login) na aplicação. <br/>**[FE02] [Conta](./Léxicos#conta) não existente.**<br/>No passo 2 do fluxo principal e no 1 do fluxo alternativo, a aplicação verifica se o [usuario](./Léxicos#usuario) está [cadastrado](#cadastrar), se não, o sistema não permitirá o [login](./Léxicos#login) na aplicação.

---
<br/>

### Registro da Inspeção - UC02
![uc02](https://i.imgur.com/ZYPFF4y.png)
![uc02](https://i.imgur.com/IZ5oCxm.png)

### Medição da Inspeção - UC02
![uc02](https://i.imgur.com/Ei0qlKa.png)

---
<br/>

### UC03 - <a name='perfil'>Criar um [Perfil](./Léxicos#perfil)</a>
----------------

|||
|--|--|
**Descrição**| Processo realizado por um [usuario](./Léxicos#usuario) do [Netflix](./Léxicos#netflix), que quer criar um [Perfil](./Léxicos#perfil).
**Ator(es)**| [Usuario](./Léxicos#usuario)
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar [logado](./Léxicos#login) no [Netflix](./Léxicos#netflix).
**Pós-condições**| [Usuario](./Léxicos#usuario) com [Perfil](./Léxicos#perfil) criado com êxito.
**Fluxo Principal**|**[FP01] Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja criar novo [perfil](./Léxicos#perfil).**<br/>**1.**  [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).**[FE01]**<br/>**2.** [Usuario](./Léxicos#usuario) clica em "Gerenciar [Perfis](./Léxicos#perfil)".<br/>**3.** [Usuario](./Léxicos#usuario) Usuário clica em criar novo perfil. **[FE02]**<br/>**4.** [Usuario](./Léxicos#usuario) insere o nome do [perfil](./Léxicos#perfil) e clica em continuar. **[FE01]**
**Fluxo Alternativo** |**[FA01] [Usuario](./Léxicos#usuario) acessa a página de criar perfis a partir da barra de navegação**<br/>No passo 2 do fluxo principal o [usuario](./Léxicos#usuario),ao invez de acessar a página de [perfis](#perfil) logo quando entra no [netflix](./Léxicos#netflix), acessa essa página a partir da barra de navegação e retorna ao fluxo principal no passo 3.
**Fluxo de Exceção**| **[FE01] Verificação de conexão à internet.**<br/>No passo 1 e 4 do fluxo principal a aplicação verifica se o [usuario](./Léxicos#usuario) está conectado a internet, se não, o sistema não permitirá o [login](./Léxicos#login) na aplicação.<br/>**[FE02] Numero Máximo de perfis excedido.**<br/>No passo 3 do fluxo principal, caso existam já existam 5 [perfis](#perfil) cadastrados na [conta](./Léxicos#conta), o sistema não permitira a criação do novo [perfil](#perfil).
---
<br/>

### Registro da Inspeção - UC03
![uc03Registro](https://i.imgur.com/hAEAS8J.png)
![uc03Registro](https://i.imgur.com/t73j0Rj.png)

### Medição da Inspeção - UC03
![uc03Registro](https://i.imgur.com/Hrl8oiS.png)

---
<br/>

### UC04 - <a name='sperfil'>Selecionar [Perfil](./Léxicos#perfil)</a>
----------------

|||
|--|--|
**Objetivo**| Descrever o processo realizado por um [Usuario](./Léxicos#usuario) do [Netflix](./Léxicos#netflix), que quer escolher o [Perfil](./Léxicos#perfil) que vai ser usado na sessão.
**Ator(es)**| [Usuario](./Léxicos#usuario)
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) usando o [Perfil](./Léxicos#perfil) escolhido.
**Fluxo Principal**| **[FP01] Este fluxo se inicia quando o [usuario](./Léxicos#usuario) deseja selecionar um [perfil](#perfil)**<br/>**1.** [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).**[FE01]**<br/>**2.** [Usuario](./Léxicos#usuario) clica no [perfil](#perfil) a ser utilizado.<br/>**3.** [Usuario](./Léxicos#usuario) é redirecionado a página principal do [perfil](#perfil) escolhido. **[FE01]**
**Fluxo Alternativo** |**[FA01] [Usuario](./Léxicos#usuario) seleciona [perfil](#perfil) após já ter entrado com outro [perfil](#perfil)**<br/>No passo 1 do fluxo principal o [usuario](./Léxicos#usuario),ao invez de acessar a página de [perfis](#perfil) logo quando entra no [netflix](./Léxicos#netflix), o [usuario](./Léxicos#usuario) acessa os [perfis](#perfil) após já ter entrado com um [perfil](#perfil), partir da barra de navegação e retorna ao fluxo principal no passo 3.
**Fluxo de Exceção**| **[FE01] Verificação de conexão à internet.**<br/>No passo 1 e 3 do fluxo principal a aplicação verifica se o [usuario](./Léxicos#usuario) está conectado a internet, se não, o sistema não permitirá o [login](./Léxicos#login) na aplicação.
---
</br>

### Registro da Inspeção - UC04
![uc04Registro](https://i.imgur.com/q7WQweS.png)
![uc04Registro](https://i.imgur.com/EKNegxx.png)

### Medição da Inspeção - UC04
![uc04Registro](https://i.imgur.com/grwSFoA.png)

---
</br>

### UC05 - <a name='eperfil'>Editar [Perfil](./Léxicos#perfil)</a>

|||
|--|--|
**Objetivo**| Descrever o processo realizado por um [usuario](./Léxicos#usuario) do [Netflix](./Léxicos#netflix), que quer editar um [Perfil](./Léxicos#perfil) no [Netflix](./Léxicos#netflix).
**Ator(es)**| [Usuario](./Léxicos#usuario)
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) edita o [Perfil](./Léxicos#perfil)  com êxito.
**Fluxo Principal**|**[FP01] Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja editar um [perfil](./Léxicos#perfil).**<br/> **1.** [Usuario](./Léxicos#usuario) acessa o Netflix. **[FE01]**<br/>**2.** [Usuario](./Léxicos#usuario) clica em "Gerenciar [Perfis](./Léxicos#perfil)".<br/>**3.** [Usuario](./Léxicos#usuario) clica em um avatar de um [Perfil](./Léxicos#perfil) existente.<br/>**4.** [Usuario](./Léxicos#usuario) é redirecionado à página de editar [Perfil](./Léxicos#perfil). **[FE01]**<br/>**5.** [Usuario](./Léxicos#usuario) pode alterar o avatar.<br/>**6.** [Usuario](./Léxicos#usuario) pode alterar o nome de [usuário](./Léxicos#usuario).<br/>**7.** [Usuario](./Léxicos#usuario) pode acionar a opção de [Perfil](./Léxicos#perfil) infantil.<br/>**8.** [Usuario](./Léxicos#usuario) pode alterar o idioma.<br/>**9.**  [Usuario](./Léxicos#usuario) pode alterar o escopo de [séries](./Léxicos#série) e [filmes](./Léxicos#filme) permitidos.<br/>**10.** [Usuario](./Léxicos#usuario) deve clicar em "Salvar alterações." **[FE01]**
**Fluxo Alternativo** |**[FA01] [Usuario](./Léxicos#usuario) acessa a página de editar perfis a partir da barra de navegação**<br/>No passo 1 do fluxo principal o [usuario](./Léxicos#usuario),ao invez de acessar a página de [perfis](#perfil) logo quando entra no [netflix](./Léxicos#netflix), o [usuario](./Léxicos#usuario) acessa os [perfis](#perfil) após já ter entrado com um [perfil](#perfil), partir da barra de navegação e retorna ao fluxo principal no passo 3.
**Fluxo de Exceção**| **[FE01] Verificação de conexão à internet.**<br/>Nos passos 1, 4 e 10 e do fluxo principal a aplicação verifica se o [usuario](./Léxicos#usuario) está conectado a internet, se não, o sistema não permitirá o [login](./Léxicos#login) na aplicação.

### Registro da Inspeção - UC05
![uc05Registro](https://i.imgur.com/hzK81wI.png)
![uc05Registro](https://i.imgur.com/M2Dao0G.png)

### Medição da Inspeção - UC05
![uc05](https://i.imgur.com/awBz3BW.png)

---
</br>

### **UC06 - <a name='cancelar'>Cancelar [conta](./Léxicos#conta)</a>**
|||
|--|--|
**Descrição**| [Usuario](./Léxicos#usuario) deseja cancelar sua [Conta](./Léxicos#conta) no netflix.
**Ator(es)**| [Usuario](./Léxicos#usuario), Netflix.
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| A [conta](./Léxicos#conta) do [Usuario](./Léxicos#usuario) será cancelada.
**Fluxo Principal**| <b>[FP001]Este fluxo se inicia quando o usuário deseja cancelar a [conta](./Léxicos#conta):</b> <br />1. [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>2. [Usuario](./Léxicos#usuario) acessa as configurações da [Conta](./Léxicos#conta).<br/>3. [Usuario](./Léxicos#usuario) seleciona a opção de 'Cancelar [Conta](./Léxicos#conta)'. **[FE002]**<br/>4. [Usuario](./Léxicos#usuario) confirma o cancelamento.**[FE001]**<b>[FA01]</b>
**Fluxo Alternativo**| <b>[FA01]</b> <br/> Cancelar o cancelamento de conta.
**Fluxo de Exceção**| **[FE001]**<br />[Usuário](./Léxicos#usuario) não ter acesso à internet, o sistema dirá que não pode completar a solicitação.<br/>**[FE002]**<br/>[Usuário](./Léxicos#usuario) ter esquecido a senha da [Conta](./Léxicos#conta).
---

### Registro da Inspeção - UC06
![uc06Registro](https://i.imgur.com/wJTE2hi.png)

### Medição da Inspeção - UC06

