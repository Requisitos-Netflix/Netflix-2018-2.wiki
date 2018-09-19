### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|15/09/2018|   0.1    |  Criação do documento |  Guilherme Aguiar|
|15/09/2018|   0.2    |  Adição do cenário de cadastro do usuário |  Guilherme Aguiar|
|15/09/2018|   0.3    |  Adição do cenário de login no netflix |  Guilherme Aguiar|
|15/09/2018|   0.4    |  Adição do cenário criar e selecionar um perfil no netflix |  Guilherme Aguiar|
|15/09/2018|   0.5    |  Adição do cenário de editar perfil no netflix |  Guilherme Aguiar|
|16/09/2018|   0.6    |  Adição do cenário de cancelar conta no netflix |  Djorkaeff Pereira|
|16/09/2018|   0.7    |  Linkando palavras do cenário ao dicionário de Léxicos |  Djorkaeff Pereira|
|16/09/2018|   0.8    |  Adição do cenário de assistir vídeo por streaming, fazer download, criar minha lista e pesquisar título por nome |  Guilherme Siqueira|
|16/09/2018|   0.9    |  Adição do cenário de alterar dublagem no netflix |  Djorkaeff Pereira|
|16/09/2018|   1.0    |  Linkando palavras do cenário ao dicionário de Léxicos |  Djorkaeff Pereira|
|16/09/2018|   1.1    |  Adição de cenário |  Djorkaeff Pereira|
|16/09/2018|   1.2    |  Linkando palavras do cenário ao dicionário de Léxicos |  Djorkaeff Pereira|
|16/09/2018|   1.3    |  Adição de cenário |  Djorkaeff Pereira|
|16/09/2018|   1.4    |  Linkando palavras do cenário ao dicionário de Léxicos |  Djorkaeff Pereira|
|16/09/2018|   1.5    |  Linkando palavras do cenário ao dicionário de Léxicos |  Guilherme Aguiar|
|16/09/2018|   1.6    |  Adição dos cénarios de Excluir Perfil e Excluir Download |  Vitor Leal|
|16/09/2018|   1.7    |  Adição do cénario de Classificar título |  Vitor Leal|
|16/09/2018|   1.8    |  adicionando cenário para qualidade de streaming |  Ezequiel De Oliveira|
|16/09/2018|   1.9    |  Adição do cénario de Compartilhar título |  Vitor Leal|
|16/09/2018|   2.0    |  adicionando cenário para qualidade de streaming mobile |  Ezequiel De Oliveira|
|16/09/2018|   2.1    |  adicionando cenário para qualidade de seção kids |  Ezequiel De Oliveira|
|16/09/2018|   2.2    |  adicionando cenário de historico de reprodução|  Ezequiel De Oliveira|
|16/09/2018|   2.3    |  Adicionando cenário de Alterar senha|  Vitor Leal|
|16/09/2018|   2.4   |  adicionando cenário de controle dos pais|  Ezequiel De Oliveira|
|16/09/2018|   2.5   |  Adição dos cénarios de Alterar senha e Solicitar séries e filmes |  Gabriel Carvalho |
|16/09/2018|   2.6   |  linkando com lexico|  Ezequiel De Oliveira|
|16/09/2018|   2.7   |  Adicionando cenário: Renovar assinatura|  Bruno Rodrigues|
|17/09/2018|   2.8   |  Adicionando indice dos cenarios|  Felipe Campos|
|17/09/2018|   2.9   |  Adicionando cenário de Streaming com Chrome Cast|  Guilherme Antonio|
|17/09/2018|   2.9.1   | Linkando com Léxicos | Bruno Rodrigues |
|18/09/2018|   3.0   | Corrigindo erros | Vitor Leal |
|18/09/2018|   3.1   |  Adicionando cenário de buscar por gênero |  Gabriela Guedes|
|18/09/2018|   3.2   | Adicionando cenário de Audiodescrição | Felipe Campos |
|18/09/2018|   3.3   | Arrumando links para os cenários | Gabriela Guedes|
|18/09/2018|   3.4   | Adicionando cenários de assistir o trailer e ver a descrição | Gabriela Guedes|
|18/09/2018|   3.5   | linkando com lexicos e melhorando cenario | Ezequiel de oliveira|
|19/09/2018|   3.6   | Adicionando cenários de Alterar forma de pagamento e Atualizar informações de pagamento  | Gabriel Carvalho|
|19/09/2018| 3.7 | linkando com lexicos | Ezequiel de oliveira |
|19/09/2018|   3.8    |  Adição de exceções nos cenários de assistir vídeo por streaming, fazer download, cadastrar usuário e fazer login |  Guilherme Siqueira|

# Sumário
----------------
1. [Introdução](#1)
 - 1.1 [Finalidade](#1_1)
 - 1.2 [Escopo](#1_2)
2. [Cenários](#2)
- C001 - [Cadastrar Conta no Netflix](#cadastrar)
- C002 - [Fazer Login no Netflix](#login)
- C003 - [Criar um Perfil](#perfil)
- C004 - [Selecionar Perfil](#sperfil)
- C005 - [Editar Perfil](#eperfil)
- C006 - [Cancelar Conta](#cancelar)
- C007 - [Assistir video por streaming](#assistir)
- C008 - [Fazer download do video](#download)
- C009 - [Criar 'minha lista'](#minhalista)
- C010 - [Pesquisar titulo por nome](#pesquisartitulo)
- C011 - [Alterar dublagem do streaming](#dub)
- C012 - [Alterar legenda do streaming](#leg)
- C013 - [Alterar pacote de assinatura](#assinatura)
- C014 - [Excluir perfil](#excluir)
- C015 - [Excluir download do video](#excluirdownload)
- C016 - [Classificar titulo](#classificartitulo)
- C017 - [Alterar qualidade no player na plataforma web](#alterarqualidade)
- C018 - [Alterar qualidade no player na plataforma mobile](#alterarqualidadem)
- C019 - [Compartilhar titulo](#compartilhart)
- C020 - [Acessar sessão kids](#akids)
- C021 - [Historico de reprodução do perfil](#hist)
- C022 - [Mudar senha](#msenha)
- C023 - [Inicio de controle dos pais](#controlep)
- C024 - [Alterar email](#email)
- C025 - [Solicitar séries e filmes](#solicit)
- C026 - [Renovar assinatura](#renovaras)
- C027 - [Assistir video por ChromeCast](#chromecast)
- C028 - [Buscar por Gênero](#buscar_genero)
- C029 - [Utilizar a função de Audiodescrição](#audiodesc)
- C030 - [Assistir Trailer](#assistir_trailer)
- C031 - [Ver a descrição do título](#ver_descricao)
- C032 - [Atualizar informações de pagamento](#atualizar_pagamento)
- C033 - [Alterar forma de pagamento](#alterar_pagamento)


## 1. <a name="1"> Introdução</a>

### 1.1 <a name="1_1">Finalidade</a>
 <p align = "justify">O documento presente tem a finalidade de apresentar e estabelecer uma visão ampla sobre os cenários existentes no Netflix  </p>

### 1.2 <a name="1_2">Escopo</a>
 <p align = "justify"> Neste documento está registrado os cénarios existentes no Netflix, apresentando seus sinônimos, noções, impactos e tipos. </p>


## 2. <a name="2">Cénarios</a>


### **<a name="usuario"></a>**

**Título**| <a name='cadastrar'>Cadastrar [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) no [Netflix](./Léxico#netflix)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um não [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) do [Netflix](./Léxico#netflix), que quer se cadastrar no sistema.
**Ator(es)**| Não [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix) e não pode ter o email já vinculado à uma [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) do [Netflix](./Léxico#netflix).
**Pós-condições**| A [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) do não [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é cadastrada e ele se torna um [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) do [Netflix](./Léxico#netflix).
**Episódios**| Não [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica no botão "Assista um mês grátis".<br/> Não [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) escolhe um plano.<br/>Não [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) se cadastra com email e senha.<br/>Não [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) pode escolher cadastrar-se com o facebook.<br/> Não [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) insere uma forma de pagamento.<br/> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é redirecionado para a página principal.
**Exceções**| Cartão de crédito ou débito ser recusado no cadastro.

---

**Título**| <a name='login'>Fazer [login](./Léxicos#login) no [Netflix](./Léxico#netflix)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) do [Netflix](./Léxico#netflix), que quer fazer [login](./Léxicos#login) no sistema.
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix) e estar cadastrado.
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) [logado](./Léxicos#login) no sistema.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra na tela de [login](./Léxicos#login).<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) possui opção de se [logar](./Léxicos#login) com a [conta](./Léxicos#conta) do facebook caso durante o cadastro tenha solicitado fazer um link entre uma aplicação e outra e se conecta diretamente ao clicar no botão "Conectar-se com o facebook"<br/> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) insere email e senha usados durante o cadastro.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é redirecionado para a página principal do [Netflix](./Léxico#netflix), onde ele tem acesso a todas as funcionalidades dos [usuários](./Léxicos#usuario) cadastrados.
**Exceções**| Esquecer a senha da [conta](./Léxico#conta) e não ter acesso ao e-mail usado no [cadastro](#cadastrar).
---

**Título**| <a name='perfil'>Criar um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um usuário do [Netflix](./Léxico#netflix), que quer criar um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil).
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix), estar [logado](./Léxicos#login) no [Netflix](./Léxico#netflix) e haver no máximo 5 [Perfis](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) já cadastrados na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) com [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) criado com êxito.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em "Gerenciar [Perfis](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil)".<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) insere um nome e clica em continuar.<br/> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é redirecionado à página principal do novo [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) criado.
**Exceções**| Ter mais de 5 [perfis](#perfil) cadastrados na [conta](./Léxico#conta).
---

**Título**| <a name='sperfil'>Selecionar [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) do [Netflix](./Léxico#netflix), que quer escolher o [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) que vai ser usado na sessão.
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix), estar logado e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) usando o [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o [Netflix](./Léxico#netflix).<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) escolhe o perfil a ser utilizado.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é redirecionado a página principal do perfil escolhido.
---

**Título**| <a name='eperfil'>Editar [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um usuário do [Netflix](./Léxico#netflix), que quer editar um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) no [Netflix](./Léxico#netflix).
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix), estar logado e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) edita o [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil)  com ẽxito.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em "Gerenciar [Perfis](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil)".<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em um avatar de um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) existente.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é redirecionado à página de editar [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil).<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) pode alterar o avatar.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) pode alterar o nome de usuário.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) pode acionar a opção de [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) infantil.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) pode alterar o idioma.<br/> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) pode alterar o escopo de [séries](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#serie) e [filmes](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#filme) permitidos.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) pode excluir o [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil).
---

**Título**| <a name='cancelar'>Cancelar conta</a>|  
-|-
**Objetivo**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) deseja cancelar sua [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) no netflix.
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), Netflix.
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| A conta do [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) será cancelada.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa as configurações da [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona a opção de 'Cancelar [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta)'.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) confirma o cancelamento.
---

**Título**| <a name='assistir'>Assistir vídeo por [*streaming*](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#streaming)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) do Netflix que deseja assistir determinado [filme](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#filme), [série](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#serie) ou [documentário](./Léxicos#documentario).
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile;
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado, possuir um [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) usando o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o [Netflix](./Léxico#netflix);<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) escolhe o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) a ser utilizado;<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é redirecionado a página principal do [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido;<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona o [título](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#titulo) a ser assistido;<br/>Se for um [filme](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#filme), o vídeo será reproduzido automaticamente;<br/>Se for uma [série](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#serie), o [usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) deverá selecionar o episódio a ser assistido, após isso o vídeo será reproduzido.
**Exceções**| Rede utilizada restringir a reprodução do vídeo por [*streaming*](./Léxicos#streaming);<br/>Vídeo restrito por [controle parental](./Léxicos#controle_dos_pais) que so pode ser acessado via [PIN](./Léxicos#PIN).
---

**Título**|<a name='download'> [Fazer *download*](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#download) do vídeo</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) do [Netflix](./Léxico#netflix) que deseja [fazer *download*](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#download) de determinado [filme](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#filme), [série](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#serie) ou [documentário](./Léxicos#documentario) para assistir quando desejar sem haver a necessidade de ter conexão com a internet.
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile;<br/>Espaço de armazenamento no dispositivo suficiente para armazenamento do video.
**Pré-condições**| Acesso à internet (no momento do [*download*](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#download)), acesso ao [Netflix](./Léxico#netflix), estar logado, possuir um [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) e possuir espaço suficiente de armazenamento no dispositivo para armazenamento do vídeo.
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) usando o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido para assistir o conteúdo armazenado.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o [Netflix](./Léxico#netflix);<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) escolhe o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) a ser utilizado;<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é redirecionado à página principal do [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido;<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona o [título](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#titulo) a ser armazenado no seu dispositivo;<br/>O [download](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#download) do vídeo é realizado de acordo com o tamanho do arquivo e com a velocidade da conexão com a internet e está pronto para ser reproduzido.
**Exceções**| Rede utilizada restringir o [*download*](./Léxicos#streaming);<br/>Vídeo restrito por [controle parental](./Léxicos#controle_dos_pais) que so pode ser acessado via [PIN](./Léxicos#PIN).
---

**Título**| <a name='minhalista'> Criar ['Minha Lista'](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#minha_lista)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) do [Netflix](./Léxico#netflix) para criar uma lista de [filmes](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#filme), [séries](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#serie) ou [documentário](./Léxicos#documentario)s que deseja assistir posteriormente.
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile;
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix), estar logado, possuir um [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) usando o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido ver a [sua lista](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#minha_lista).
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix;<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) escolhe o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) a ser utilizado;<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é redirecionado à página principal do [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido;<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona o [título](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#titulo) a ser colocado na [sua lista](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#minha_lista);<br/>
---

**Título**| <a name='pesquisartitulo'>Pesquisar [título](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#titulo) por nome</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) do [Netflix](./Léxico#netflix) para pesquisar um [título](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#titulo) no [catálogo](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#catalogo) digitando o nome do [conteúdo](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conteudo) desejado.
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile;
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado, possuir um [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) usando o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido ver os resultados da pesquisa referente ao que foi digitado.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o [Netflix](./Léxico#netflix);<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) escolhe o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) a ser utilizado;<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é redirecionado à página principal do [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido;<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica no botão em formato de lupa no canto superior direito e digita o nome do [título](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#titulo) a ser pesquisado;<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona na lista de resultados o [título](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#titulo) desejado.
---

**Título**| <a name='dub'>Alterar dublagem do [Streaming](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#streaming)</a>|  
-|-
**Objetivo**| Alterar a língua da dublagem do [conteúdo](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conteudo) que está sendo assistido.
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), Netflix.
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix), estar logado e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta), estar assistindo a algum [Conteúdo](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conteudo).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) ouve a dublagem com a língua selecionada.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>Usuário seleciona um [Título](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#titulo).<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em alterar linguagem.<br/>O [streaming](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#streaming) começa a ter aúdio com a linguagem escolhida.
---

**Título**| <a name='leg'>Alterar legenda do [Streaming](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#streaming)</a>|  
-|-
**Objetivo**| Alterar a língua da legenda do [conteúdo](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conteudo) que está sendo assistido.
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario),[Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix), estar logado e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta), estar assistindo a algum [Conteúdo](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conteudo).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) verá a legenda com a língua selecionada.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona um [Título](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#titulo).<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em alterar linguagem da legenda.<br/>O [streaming](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#streaming) começa a ter legenda com a linguagem escolhida.
---

**Título**| <a name='assinatura'>Alterar pacote da [Assinatura](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#assinatura)</a>|  
-|-
**Objetivo**| Alterar o pacote da [assinatura](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#assinatura) do [usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario).
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix), estar [logado](./Léxicos#login) e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) terá novos privilégios na plataforma ou perderá alguns privilégios.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra nas configurações da [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).<br/> o [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona um novo pacote.<br/>O [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) confirma o novo pacote.
---

**Título**| <a name='excluir'>Excluir [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) do [Netflix](./Léxico#netflix), que quer excluir um [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) no [Netflix](./Léxico#netflix).
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix), estar logado e possuir mais de um [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na conta.
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) [exclui](#) o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil)  com êxito.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em "Gerenciar Perfis".<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em um avatar diferente do [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) principal.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em excluir.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) confirma a exclusão.
---

**Título**| <a name='excluirdownload'>Excluir [*download*](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#download) do vídeo</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) do [Netflix](./Léxico#netflix) que deseja excluir [*download*](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#download) de determinado [filme](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#filme), [série](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#serie) ou [documentário](./Léxicos#documentario) que seu [*download*](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#download) foi feito anteriormente.
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile do Netflix.<br/>
**Pré-condições**| Acesso à internet (no momento do [login](./Léxicos#login)), acesso ao [Netflix](./Léxico#netflix), estar logado, possuir um [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) e ter selecionado um [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) usando o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido para excluir o conteúdo armazenado.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) escolhe o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) a ser utilizado.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é redirecionado à página principal do [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona a aba [Meus *downloads*](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#download). <br/> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona o titulo que deseja excluir. <br/> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona opção de excluir download.
---

**Título**| <a name='classificartitulo'>Classificar título</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) do [Netflix](./Léxico#netflix) que deseja avaliar determinado [filme](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#filme), [série](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#serie) ou [documentário](./Léxicos#documentario) que se encontra no catálogo.
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile do Netflix.<br/>
**Pré-condições**| Acesso à internet (no momento do [login](./Léxicos#login)), acesso ao [Netflix](./Léxico#netflix), estar logado, possuir um [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) e ter selecionado um [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) avaliando o título com êxito.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) escolhe o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) a ser utilizado.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é redirecionado à página principal do [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona o título que deseja avaliar. <br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona a opção classifique.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) avalia o título.
---

**Título**| <a name='alterarqualidade'>Alterar qualidade do [player](./Léxicos#player) na plataforma web</a> |  
-|-
**Objetivo**| Alterar a qualidade de video no [player](./Léxicos#player) através da [plataforma web](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#web)
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web .
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) terá a qualidade do [Streaming](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#streaming) estará pré-definida.|
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra nas configurações da [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).<br/> o [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra em configurações de reprodução.<br/>O [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona entre qualidade automática, baixa, média e alta.<br/>O [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em salvar.
---

**Título**| <a name='alterarqualidadem'>Alterar qualiade do [player](./Léxicos#player) na plataforma mobile</a> |  
-|-
**Objetivo**| Alterar a qualidade de video no [player](./Léxicos#player) através da plataforma mobile
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma mobile .
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) terá a qualidade do [Streaming](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#streaming) estará pré-definida.|
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra no [menu "mais"](./Léxicos#Menu_mais) do app.<br/> o [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra em [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) no app<br/>o [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra em configurações de reprodução.<br/>O [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona entre qualidade automática, baixa, média e alta.<br/>O [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em salvar.
---

**Título**| <a name='compartilhart'>Compartilhar título</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) do [Netflix](./Léxico#netflix) que deseja compartilhar determinado [filme](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#filme), [série](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#serie) ou [documentário](./Léxicos#documentario) que se encontra no catálogo.
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma mobile do [Netflix](./Léxico#netflix).<br/>
**Pré-condições**| Acesso à internet (no momento do [login](./Léxicos#login)), acesso ao [Netflix](./Léxico#netflix), estar logado, possuir um [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) e ter selecionado um [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) compartilhando o título com êxito.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) escolhe o [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) a ser utilizado.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é redirecionado à página principal do [perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) escolhido.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona o título que deseja compartilhar. <br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona a opção compartilhar.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) compartilha o título.
---

**Título**| <a name='akids'>Acessar seção kids</a>|  
-|-
**Objetivo**| Acessar a [seção destinada para crianças](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#Secao_kids) no [Netflix](./Léxico#netflix)
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile .
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix), estar logado e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) estará na plataforma destinada a crianças, [um perfil apenas com contéudo infantil](./Léxicos#perfil_infantil) com [faixa etária](./Léxicos#faixa_etaria) controlada|
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix..<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) [faz login](./Léxicos#login)<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) [seleciona o perfil Kids](./Léxicos#perfil_infantil) que já existe por padrão.
---

**Título**| <a name='hist'>Historico de reprodução do perfil</a> |  
-|-
**Objetivo**| Acessar [historico](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#Historico_de_reproducao) de [streaming](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#streaming) de um determinado perfil
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da [plataforma web](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#web) .
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar [logado](./Léxicos#login) e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) terá a [listagem do historico de reprodução](./Léxicos#Historico_de_reproducao)|
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o [Netflix](./Léxico#netflix)Netflix.<br/> o [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra em [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) <br/>o [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra em ["O que foi assistido"](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#O_que_foi_assistido).
---

**Título**| <a name='msenha'>Mudar senha</a> |  
-|-
**Objetivo**| Alterar a senha da conta do Netflix
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), Netflix.
**Recursos**| Dispositivo que possibilite a utilização da plataforma web .
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) terá a senha alterada|
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>  [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra em [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) <br/> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra em "Alterar senha". <br/> [Netflix](./Léxico#netflix) altera a senha.
---
**Título**| <a name='controlep'>Inicio de controle dos pais</a> |  
-|-
**Objetivo**| Restringir contéudo assistido pela conta
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web .
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix)iki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) responsavel tera um [PIN](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#pin) que restringe as contas a assistirem alguns contéudos |
**Episódios**|o [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/> o [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra em [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) <br/>o [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra em ["Controle dos pais"](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#controle_dos_pais).<br/>o [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) digita sua senha .<br/>o [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) defini um código [PIN](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#pin).<br/>o [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona uma [faixa etária de contéudo a ser restringido](./Léxicos#faixa_etaria) ou na barra de busca digita um contéudo em especifico.
---

**Título**| <a name='email'>Alterar email</a> |  
-|-
**Objetivo**| Alterar o email da conta do [Netflix](./Léxico#netflix)
**Ator(es)**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web .
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxico#netflix), estar logado e possuir um [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) terá o email alterado |
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/>  [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra em [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta) <br/> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em "Alterar email". <br/> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) insere o novo email. <br/> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em "Salvar".
---

**Título**| <a name='solicit'>Solicitar séries e filmes</a> |  
-|-
**Objetivo**| Solicitar adição de conteúdo ao catálogo da [Netflix](./Léxico#netflix).
**Ator(es)**| [Usuário.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario), [Netflix](./Léxico#netflix)
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao Netflix e estar logado na [Conta](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta).
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) será notificado caso o conteúdo seja adicionado. |
**Episódios**|[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa o Netflix.<br/> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) entra no seu [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) <br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) acessa a opção "Centro de ajuda".<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em "Solicitação de séries de TV ou filmes" .<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) insere o título da série ou filme.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) clica em "Enviar sugestão".
---

**Título**| <a name='renovaras'>Renovar assinatura</a> |  
-|-
**Objetivo**| Renovar [assinatura.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#assinatura) para pode continuar utilizando o serviço
**Ator(es)**| [Usuário.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile, cartão de crédito
**Pré-condições**| Cartão de crédito válido, dispositivo que tenha [Netflix](./Léxico#netflix) instalado
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) poderá continuar utilizando o serviço |
**Episódios**|Renovação automática:<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) salva método de pagamento válido<br/>É descontado do [Usuário.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) o preço da [assinatura.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#assinatura) automaticamente no tempo estipulado<br>[Usuário.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) pode continuar utilizando o serviço<br/>Renovação manual:<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) informa método de pagamento válido<br/>É descontado do [Usuário.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) o preço da [assinatura.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#assinatura)<br/>[Usuário.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) pode continuar utilizando o serviço<br/>
---

**Título**| <a name='chromecast'>Assistir video no Chrome Cast</a> |  
-|-
**Objetivo**| Assistir video por streaming através transmitindo para o Chrome Cast
**Ator(es)**| [Usuário.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile, Chrome Cast
**Pré-condições**| Dispositivo que tenha Netflix instalado,  Chrome Cast conectado ao mesmo Wifi do dispositivo
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) poderá assistir streaming na tv através do chrome Cast
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona um video streaming para assistir <br>Se um Chrome Cast estiver disponivel, aparecerá a opção de conectar na tela de streaming<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) Seleciona a opção de assistir via Chorme Cast<br/> [Usuário.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) Seleciona Chrome Cast desejado<br/>[Usuário.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) Assite via Chrome Cast<br/>
---

**Título**| <a name='buscar_genero'>Buscar por [Gênero](./Léxicos#generos)</a> |  
-|-
**Objetivo**| Buscar [filmes](./Léxicos#filme) de determinado [gênero](./Léxicos#generos)
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso a internet, acesso a [Netflix](./Léxico#netflix), estar logado na [conta](./Léxicos#conta)
**Pós-condições**| [Usuário](./Léxicos#usuario) poderá escolher o filme para ver de acordo com o [gênero](./Léxicos#generos)
**Episódios**| [Usuário](./Léxicos#usuario) acessa a [Netflix](./Léxico#netflix);<br>Escolhe o [perfil](./Léxicos#perfil) a ser utilizado; <br>[Usuário](./Léxicos#usuario), pelo catalogo, vai até o [gênero](./Léxicos#generos) de sua preferência e passa o mouse em cima do título da categoria e clica em "Ver tudo" ou clica na lupa no canto superior direito e escreve o nome do [gênero](./Léxicos#genero) a ser procurado.<br>
---

**Título**| <a name='audiodesc'>Utilizar a função de Audiodescrição</a> |  
-|-
**Objetivo**| Ativar a Audiodescrição de uma atração do [Netflix](./Léxico#netflix).
**Ator(es)**| [Usuário.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile
**Pré-condições**| Dispositivo que tenha [Netflix](./Léxico#netflix) instalado, conteudo com audiodescrição disponivel.
**Pós-condições**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) poderá utilizar a ferramenta de audiodescrição.
**Episódios**| [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) seleciona um video streaming para assistir <br>Caso haja opção de Audiodescrição para o conteudo selecionado, [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) Seleciona a opção de utilizar a audiodescrição no menu do *player* de video.<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) utiliza a audiodescrição.<br/>
---

**Título**| <a name='assistir_trailer'>Assistir [Trailer](./Léxicos#trailer) de um [filme](./Léxicos#filme)</a> |  
-|-
**Objetivo**| Assistir [trailer](./Léxicos#trailer) de um [filme](./Léxicos#filme) pela plataforma de [streaming](./Léxicos/streaming).
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile
**Pré-condições**| Acesso a internet, acesso a Netflix, estar logado na [conta](./Léxicos#conta).
**Pós-condições**| [Usuário](./Léxicos#usuario) poderá assistir ao trailer do filme.
**Episódios**| [Usuário](./Léxicos#usuario) escolhe um video [streaming](./Léxicos#streaming);<br>Seleciona para ver a descrição;<br>Caso haja opção de "Trailers e mais", o [usuário](./Léxicos#usuario) deve selecionar essa opção;<br>O [usuário](./Léxicos#usuario) então seleciona o [trailer](./Léxicos#trailer) para assistir.
---

**Título**| <a name='ver_descricao'>Ver a descrição de um [título](./Léxicos#titulo)</a> |  
-|-
**Objetivo**| Ver a descrição de um [filme](./Léxicos#filme) ou [série](./Léxicos#série) pela plataforma de [streaming](./Léxicos/streaming).
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile
**Pré-condições**| Acesso a internet, acesso a Netflix, estar logado na [conta](./Léxicos#conta).
**Pós-condições**| [Usuário](./Léxicos#usuario) poderá ver a descrição do [titulo](./Léxicos#titulo).
**Episódios**| [Usuário](./Léxicos#usuario) acessa a plataforma de [streaming](./Léxicos#streaming) da [Netflix](./Léxico#netflix);<br>Escolhe o [filme](./Léxicos#filme) ou [série](./Léxicos#série) desejado;<br>Clica na seta para baixo que fica visível ao passar o mouse na imagem do [título](./Léxico#titulo);<br>
---

**Título**| <a name='atualizar_pagamento'>Atualizar informações de pagamento </a> |  
-|-
**Objetivo**| Alterar as informações de cobrança da [conta](./Léxicos#conta).
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso a internet, acesso a [Netflix](./Léxico#netflix), estar logado na [conta](./Léxicos#conta).
**Pós-condições**| [Usuário](./Léxicos#usuario) terá os dados de pagamento da [conta](./Léxicos#conta) atualizados.
**Episódios**| [Usuário](./Léxicos#usuario) acessa a plataforma de [streaming](./Léxicos#streaming) da [Netflix](./Léxico#netflix);<br>Acessa a sua [conta](./Léxicos#conta) e um [perfil](./Léxicos#perfil)<br>Clica em ["conta"](./Léxicos#conta) e depois em "Atualize suas informações de pagamento";<br>Insere os dados atualizados e clica em "salvar";<br>
---

**Título**| <a name='alterar_pagamento'>Alterar forma de pagamento </a> |  
-|-
**Objetivo**| Alterar a forma de pagamento da [conta](./Léxicos#conta).
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso a internet, acesso a [Netflix](./Léxico#netflix), estar logado na [conta](./Léxicos#conta).
**Pós-condições**| [Usuário](./Léxicos#usuario) terá a forma de pagamento da [conta](./Léxicos#conta) alterado.
**Episódios**| [Usuário](./Léxicos#usuario) acessa a plataforma de [streaming](./Léxicos#streaming) da [Netflix](./Léxico#netflix);<br>Acessa a sua [conta](./Léxicos#conta) e um [perfil](./Léxicos#perfil)<br>Clica em ["conta"](./Léxicos#conta) e depois em "Atualize suas informações de pagamento";<br> Clica em "Trocar a forma de pagamento";<br>Clica na nova opção de pagamento;<br>Insere os dados e clica em "salvar";<br>
---
