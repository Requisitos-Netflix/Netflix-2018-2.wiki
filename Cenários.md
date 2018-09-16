### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|15/09/2018|   0.1    |  Criação do documento |  Guilherme Aguiar|
|15/09/2018|   0.2    |  Adição do cenário de cadastro do usuário |  Guilherme Aguiar|
|15/09/2018|   0.3    |  Adição do cenário de login no netflix |  Guilherme Aguiar|
|15/09/2018|   0.4    |  Adição do cenário criar e selecionar um perfil no netflix |  Guilherme Aguiar|
|15/09/2018|   0.5    |  Adição do cenário de editar perfil no netflix |  Guilherme Aguiar|
|16/09/2018|   0.6    |  Adição do cenário de cancelar conta no netflix |  Djorkaeff Pereira|
|17/09/2018|   0.7    |  Linkando palavras do cenário ao dicionário de Léxicos |  Djorkaeff Pereira|


# Sumário
----------------
 1. [Introdução](#1)
    * 1.1 [Finalidade](#1_1)
    * 1.2 [Escopo](#1_2)
2. [Cenários](#2)

## 1. <a name="1"> Introdução</a>

### 1.1 <a name="1_1">Finalidade</a>
 <p align = "justify">O documento presente tem a finalidade de apresentar e estabelecer uma visão ampla sobre os cenários existentes no Netflix  </p>

### 1.2 <a name="1_2">Escopo</a>
 <p align = "justify"> Neste documento está registrado os cénarios existentes no Netflix, apresentando seus sinônimos, noções, impactos e tipos. </p>


## 2. <a name="2">Cénarios</a>


### **<a name="usuario"></a>**

**Título**| Cadastrar conta no Netflix|  
-|-
**Objetivo**| Descrever o processo realizado por um não usuário do Netflix, que quer se cadastrar no sistema.
**Ator(es)**| Não usuário, Netflix.
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao Netflix e não pode ter o email já vinculado à uma conta do Netflix.
**Pós-condições**| A conta do não usuário é cadastrada e ele se torna um usuário do Netflix.
**Episódios**| Não usuário clica no botão "Assista um mês grátis".<br/> Não usuário escolhe um plano.<br/>Não usuário se cadastra com email e senha.<br/>Não Usuário pode escolher cadastrar-se com o facebook.<br/> Não usuário insere uma forma de pagamento.<br/> Usuário é redirecionado para a página principal.

---

**Título**| Fazer login no Netflix|  
-|-
**Objetivo**| Descrever o processo realizado por um usuário do Netflix, que quer fazer login no sistema.
**Ator(es)**| Usuário, Netflix.
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao Netflix e estar cadastrado.
**Pós-condições**| Usuário logado no sistema.
**Episódios**| Usuário entra na tela de login.<br/>Usuário possui opção de se logar com a conta do facebook caso durante o cadastro tenha solicitado fazer um link entre uma aplicação e outra e se conecta diretamente ao clicar no botão "Conectar-se com o facebook"<br/> Usuário insere email e senha usados durante o cadastro.<br/>Usuário é redirecionado para a página principal do Netflix, onde ele tem acesso a todas as funcionalidades dos usuários cadastrados.

---

**Título**| Criar um perfil|  
-|-
**Objetivo**| Descrever o processo realizado por um usuário do Netflix, que quer criar um perfil.
**Ator(es)**| Usuário, Netflix.
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado no Netflix e haver no máximo 5 perfis já cadastrados na conta.
**Pós-condições**| Usuário com perfil criado com êxito.
**Episódios**| Usuário acessa o Netflix.<br/>Usuário clica em "Gerenciar Perfis".<br/>Usuário insere um nome e clica em continuar.<br/> Usuário é redirecionado à página principal do novo perfil criado.
---

**Título**| Selecionar perfil|  
-|-
**Objetivo**| Descrever o processo realizado por um usuário do Netflix, que quer escolher o perfil que vão ser usado na sessão.
**Ator(es)**| Usuário, Netflix.
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado e possuir um perfil na conta.
**Pós-condições**| Usuário usando o perfil escolhido.
**Episódios**| Usuário acessa o Netflix.<br/>Usuário escolhe o perfil a ser utilizado.<br/>Usuário é redirecionado a página principal do perfil escolhido.
---

**Título**| Editar perfil|  
-|-
**Objetivo**| Descrever o processo realizado por um usuário do Netflix, que quer editar um perfil no netflix.
**Ator(es)**| Usuário, Netflix.
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado e possuir um perfil na conta.
**Pós-condições**| Usuário edita o perfil  com ẽxito.
**Episódios**| Usuário acessa o Netflix.<br/>Usuário clica em "Gerenciar Perfis".<br/>Usuário clica em um avatar de um perfil existente.<br/>Usuário é redirecionado à página de editar perfil.<br/>Usuário pode alterar o avatar.<br/>Usuário pode alterar o nome de usuário.<br/>Usuário pode acionar a opção de perfil infantil.<br/>Usuário pode alterar o idioma.<br/> Usuário pode alterar o escopo de séries e filmes permitidos.<br/>Usuário pode excluir o perfil.
---

**Título**| Cancelar conta|  
-|-
**Objetivo**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) deseja cancelar sua [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) no netflix.
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), Netflix.
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| A conta do [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) será cancelada.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa as configurações da [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona a opção de 'Cancelar [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta)'.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) confirma o cancelamento.
---
