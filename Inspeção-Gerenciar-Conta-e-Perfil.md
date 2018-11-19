### Sumário

- UC01 - [Fazer Login no Netflix](#login)
- UC02 - [Cadastrar Conta no Netflix](#cadastrar)
- UC03 - [Criar um Perfil](#perfil)
- UC04 - [Selecionar Perfil](#sperfil)
- UC05 - [Editar Perfil](#eperfil)
- UC06 - [Cancelar Conta](#cancelar)
- UC14 - [Excluir perfil](#UC14)
- UC09 - [Sair da Netflix](#UC09)
- UC020 - [Acessar seção kids](#UC020)
- UC021 - [Historico de reprodução do perfil](#UC021)
- UC022 - [Mudar Senha](#UC22)
- UC023 - [Inicio de controle parental](#UC023)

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
![uc06Registro2](https://i.imgur.com/BrASchX.png)

### Medição da Inspeção - UC06
![uc06Inspecao](https://i.imgur.com/jBKAsZ4.png)

### **UC14 - <a name='UC14'>Excluir Perfil</a>**
|||
|--|--|
|**Descrição**| Esta funcionalidade é responsável pela exclusão de um [perfil](./Léxicos#perfil) na aplicação|
|**Ator(es)**|[Usuário](./Léxicos#usuario)|
|**Pré-condições**|[Usuário](./Léxicos#usuario) deve estar logado na aplicação <br> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br> [Usuário](./Léxicos#usuario) deve possuir mais de um [perfil](./Léxicos#perfil)|
|**Pós-condições**|[Perfil](./Léxicos#perfil) é excluido|
|**Fluxo principal**|  Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja excluir um [perfil](./Léxicos#perfil):<br>1. [Usuário](./Léxicos#usuario) deve abrir o menu lateral. <br>2. [Usuário](./Léxicos#usuario) deve clicar em gerenciar perfis<br>3. [Usuário](./Léxicos#usuario) deve clicar no [perfil](./Léxicos#perfil) a ser excluido<br>4. [Usuário](./Léxicos#usuario) deve clicar em excluir [perfil](./Léxicos#perfil) e confirmar a exclusão **[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação da quantidade de perfis**<br>No passo 4 do fluxo principal a aplicação verificará se o [usuário](./Léxicos#usuario) possui mais de um [perfil](./Léxicos#perfil), se não, o sistema ocultará a opção de excluir [perfil](./Léxicos#perfil).|
---

### Registro da Inspeção - UC14
![uc14](https://i.imgur.com/pawMBLt.png)
![uc14](https://i.imgur.com/GN0fTpn.png)

### Medição da Inspeção - UC14
![uc14](https://i.imgur.com/h4R2auD.png)

**Título**| <a name="UC020">UC020 -Acessar seção kids</a>|
-|-
**Descrição**| Este caso de uso descreve o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) que deseja acessar o perfil que contém apenas determinados [filmes](./Léxicos#filme) ou  [séries](./Léxicos#série) [infantis](./Léxicos#perfil_infantil).
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix).
**Pós-condições**| [Usuário](./Léxicos#usuario) estará em um [perfil](./Léxicos#perfil) somente com [contéudo infantil](./Léxicos#perfil_infantil).
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja acessar [seção kids](./Léxicos#Secao_kids):** <br> **[FE01]** 1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br> **[FA01]** 2. [Usuário](./Léxicos#usuario) escolhe o [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) [infantil](./Léxicos#perfil_infantil) da [conta](./Léxicos#conta);  
**Fluxo Alternativo**| **[FA01]Este fluxo se inicia quando o usuário deseja acessar contéudo infantil:** <br>No segundo passo do FP01, o [usuário](./Léxicos#usuario) pode escolher ou criar outro [perfil](./Léxicos#perfil) que não seja o [infantil](./Léxicos#perfil_infantil);<b />
**Fluxo de Exceção**| **[FE01] [Usuário](./Léxicos#usuario) Não consegue fazer [login](./Léxicos#login) na [netflix](./Léxicos#netflix) por conta de falta de conexão**<br>No passo 1 do FP01 o [usuário](./Léxicos#usuario) pode não conseguir conexão para completar o [login](./Léxicos#login).
---

### Registro da Inspeção - UC20
![uc20](https://i.imgur.com/aHPQrGg.png)

### Medição da Inspeção - UC20

**Título**| <a name="UC09">UC09 - Sair da [Netflix](./Léxicos#netflix)</a>|
-|-
**Descrição**| Este caso de uso descreve o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) que deseja deslogar da [Netflix](./Léxicos#netflix) no navegador atual.
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Pré-condições**|Dispositivo Conectado na Internet e aberto em uma [conta Netflix](./Léxicos#conta).
**Pós-condições**|  [Usuario](./Léxicos#usuario) terá deslogado do [Netflix](./Léxicos#netflix) no navegador atual.
**Fluxo Principal**|**[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja sair da Netflix:** <br>1. [Usuario](./Léxicos#usuario) Vai para pagina inicial<br>2. [Usuario](./Léxicos#usuario) Coloca o mouse sobre o ícone do seu [Perfil](./Léxicos#perfil)<br/>3. Aparecerá algumas opções logo abaixo<br>4. [Usuário](./Léxicos#usuario) Seleciona a Opção "Sair da Netflix" dentro da aba "Mais" [FE01]<br/>5. Aparecerá na tela "Sessão Encerrada"<br>6. [Usuário](./Léxicos#usuario) espera 30 segundos para sair ou aperta em "continuar"<br>7. [Usuário](./Léxicos#usuario) é deslogado
**Fluxo de Exceção**| [FE01] <br> [Usuário](./Léxicos#usuario) Não consegue sair da [netflix](./Léxicos#netflix) por conta de falta de conexão.
---

### Registro da Inspeção - UC09
![uc09](https://i.imgur.com/kOqBkrk.png)

### Medição da Inspeção - UC09

**Título**| <a name="UC021">UC021 - [Historico de reprodução](./Léxicos#Historico_de_reproducao) do [perfil](./Léxicos#perfil)</a>|
-|-
**Descrição**| Este caso de uso descreve o processo para visualização do [historico de reprodução](./Léxicos#Historico_de_reproducao) de um determinado [perfil](./Léxicos#perfil).
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix),estar [logado](./Léxicos#login).
**Pós-condições**| [Usuário](./Léxicos#usuario) estará em um seção onde será possivel visualizar o [historico de reprodução](./Léxicos#Historico_de_reproducao) do [perfil](./Léxicos#perfil).
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja visualizar [historico de reprodução](./Léxicos#Historico_de_reproducao):** <br> **[FE01]** 1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br> **[FA01]** 2. [Usuário](./Léxicos#usuario) escolhe o [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) da [conta](./Léxicos#conta); <br> **[FA02]** 3 . [Usuário](./Léxicos#usuario) entra na sessão ["o que foi assistido"](./Léxicos#O_que_foi_assistido).
**Fluxo Alternativo**| **[FA01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja acessar o [historico de reprodução](./Léxicos#Historico_de_reproducao):** <br>No segundo passo do FP01, o [usuário](./Léxicos#usuario) pode escolher ou  [perfil](./Léxicos#perfil) decide criar um novo [perfil](./Léxicos#perfil) <br> **[FA02]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja acessar o [historico de reprodução](./Léxicos#Historico_de_reproducao):** <br>No terceiro passo do FP01, o [usuário](./Léxicos#usuario) decide alterar outra configuração.
**Fluxo de Exceção**| **[FE01] [Usuário](./Léxicos#usuario) Não consegue fazer [login](./Léxicos#login) na [netflix](./Léxicos#netflix) por conta de falta de conexão**<br>No passo 1 do FP01 o [usuário](./Léxicos#usuario) pode não conseguir conexão para completar o [login](./Léxicos#login).
---

### Registro da Inspeção - UC21
![uc21](https://i.imgur.com/kTPGGtl.png)

### Medição da Inspeção - UC21

### <a name= "UC22">UC22 - Mudar Senha</a>
|||
|--|--|
|**Descrição**| Esta funcionalidade é responsável pela alteração da senha do [usuário](./Léxicos#usuario) na aplicação|
|**Ator(es)**|[Usuário](./Léxicos#usuario)|
|**Pré-condições**|[Usuário](./Léxicos#usuario) deve estar logado na aplicação <br> [Usuário](./Léxicos#usuario) deve estar conectado à internet <br>|
|**Pós-condições**|Senha é alterada|
|**Fluxo principal**|  Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja alterar sua senha :<br>1. [Usuário](./Léxicos#usuario) deve entrar nas configurações da conta. <br>2. [Usuário](./Léxicos#usuario) deve clicar em alterar senha<br>3. [Usuário](./Léxicos#usuario) deve informar a senha atual **[FE01]** <br>4. [Usuário](./Léxicos#usuario) deve informar a nova senha <br>5. [Usuário](./Léxicos#usuario) deve confirmar a nova senha **[FE02]** <br> 6. Senha é alterada|
|**Fluxo de exceção**|**[FE01]** Verificação da senha atual<br>No passo 3 do fluxo principal a aplicação verificará se a senha atual informada é válida, caso não seja, um alerta informando que a senha atual é inválida será mostrado.<br>**[FE02]** Verificação de confirmação da nova senha<br>No passo 5 do fluxo principal a aplicação verificará se a nova senha inserida no passo 4 é igual a confirmação de nova senha, caso não seja, um alerta informando que as senhas precisam ser iguais em ambos os campos será mostrado.|
---

### Registro da Inspeção - UC22
![uc22](https://i.imgur.com/61hguDn.png)

### Medição da Inspeção - UC22

**Título**| <a name="UC023">UC023 - Inicio de [controle parental](./Léxicos#controle_dos_pais)</a>|
-|-
**Descrição**| Este caso de uso descreve o processo para restringir, contéudos de determinada [faixa etária](./Léxicos#faixa_etaria) ou um contéudo em especifico, que so permite o acesso a eles apenas tendo um [pin](./Léxicos#pin) para liberação.
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix),estar [logado](./Léxicos#login).
**Pós-condições**| [Usuário](./Léxicos#usuario) terá restringido o acesso a determinados contéudos.
**Fluxo Principal**| **[FP01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja restringir acesso a determinados contéudos:** <br> **[FE01]** 1. [Usuário](./Léxicos#usuario) entra com e-mail e senha na aplicação;<br> **[FA01]** 2. [Usuário](./Léxicos#usuario) escolhe o [perfil](./Léxicos#perfil) de [usuário](./Léxicos#usuario) da [conta](./Léxicos#conta); <br> **[FA02]** 3 . [Usuário](./Léxicos#usuario) entra na sessão [controle dos pais](./Léxicos#controle_dos_pais). <br> 4. o [Usuario](./Léxicos#usuario) digita sua senha <br> 5. o [Usuario](./Léxicos#usuario) defini um código [PIN](./Léxicos#pin).<br/> 6 . o [Usuario](./Léxicos#usuario) seleciona uma [faixa etária de contéudo a ser restringido](./Léxicos#faixa_etaria) ou na barra de busca digita um [contéudo](./Léxicos#conteudo) em especifico.
**Fluxo Alternativo**| **[FA01]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja restringir o acesso em sua conta:** <br>No segundo passo do FP01, o [usuário](./Léxicos#usuario) decide criar um novo [perfil](./Léxicos#perfil) <br> **[FA02]Este fluxo se inicia quando o [usuário](./Léxicos#usuario) deseja acessar a seção [controle dos pais](./Léxicos#controle_dos_pais):** <br>No terceiro passo do FP01, o [usuário](./Léxicos#usuario) decide alterar outra configuração.
**Fluxo de Exceção**| **[FE01] [Usuário](./Léxicos#usuario) Não consegue fazer [login](./Léxicos#login) na [netflix](./Léxicos#netflix) por conta de falta de conexão**<br>No passo 1 do FP01 o [usuário](./Léxicos#usuario) pode não conseguir conexão para completar o [login](./Léxicos#login). <br /> **[FE02] [Usuário](./Léxicos#usuario) já possui [pin](./Léxicos#pin) porém esqueceu**<br>No passo 5 do FP01 o [usuário](./Léxicos#usuario) ter esquecido o seu [pin](./Léxicos#pin) e será necessário redefinir.
---

### Registro da Inspeção - UC23
![uc23](https://i.imgur.com/5JkLO9F.png)

### Medição da Inspeção - UC23



