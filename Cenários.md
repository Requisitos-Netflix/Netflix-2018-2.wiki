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
|19/09/2018| 3.9 | Adição de exceções nos cenários de excluir perfil, excluir download, compartilhar titulo, alterar email. Linkando Léxicos.| Vitor Leal|
|19/09/2018| 4.0 | Mudando links do github para links de arquivo | Gabriela Guedes|
|19/09/2018| 4.1 | Refatorando exceções | Guilherme Aguiar|
|23/09/2018| 4.2 | refatorando links e adicionando cenario | Ezequiel de oliveira |
|02/10/2018| 4.3 | adicionando cenarios: Ver notificações, Sair da Netflix | Guilherme Antonio |
|02/10/2018| 4.4 | Adicionando cenário de Acessar o Centro de Ajuda | Gabriela Guedes |
|03/10/2018| 4.5 | Adicionando cenários de fazer pagamento por cartão de crédito, débito e conta bancária | Gabriel Carvalho|
|03/10/2018| 4.6 | Adicionando cenário de fazer pagamento por cartão pré-pago | Gabriel Carvalho|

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
- C034 - [Concorrẽncia](#concorrencia)
- C035 - [Indústria cinematográfica](#industriacinema)
- C036 - [Ver Notificações (Mobile)](#notificacoes)
- C037 - [Sair da Netflix](#sair)
- C038 - [Acessar o Centro de Ajuda](#centro_de_ajuda)
- C039 - [Fazer Pagamento](#fazer_pagamento)
- C040 - [Fazer pagamento com cartão de crédito](#pagamento_cartao_credito)
- C041 - [Fazer pagamento com cartão de débito](#pagamento_cartao_debito)
- C042 - [Fazer pagamento por débito em conta](#pagamento_conta)
- C043 - [Fazer pagamento por cartão pré-pago](#pagamento_pre-pago)

## 1. <a name="1"> Introdução</a>

### 1.1 <a name="1_1">Finalidade</a>
 <p align = "justify">O documento presente tem a finalidade de apresentar e estabelecer uma visão ampla sobre os cenários existentes no Netflix  </p>

### 1.2 <a name="1_2">Escopo</a>
 <p align = "justify"> Neste documento está registrado os cénarios existentes no Netflix, apresentando seus sinônimos, noções, impactos e tipos. </p>


## 2. <a name="2">Cénarios</a>


### **<a name="usuario"></a>**

**Título**| <a name='cadastrar'>Cadastrar [Conta](./Léxicos#conta) no [Netflix](./Léxicos#netflix)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um não [Usuario](./Léxicos#usuario) do [Netflix](./Léxicos#netflix), que quer se cadastrar no sistema.
**Ator(es)**| Não [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix) e não pode ter o email já vinculado à uma [Conta](./Léxicos#conta) do [Netflix](./Léxicos#netflix).
**Pós-condições**| A [Conta](./Léxicos#conta) do não [Usuario](./Léxicos#usuario) é cadastrada e ele se torna um [Usuario](./Léxicos#usuario) do [Netflix](./Léxicos#netflix).
**Episódios**| Não [Usuario](./Léxicos#usuario) clica no botão "Assista um mês grátis".<br/> Não [Usuario](./Léxicos#usuario) escolhe um [plano(./Léxicos#pacote)].<br/>Não [Usuario](./Léxicos#usuario) se cadastra com email e senha.<br/>Não [Usuario](./Léxicos#usuario) pode escolher cadastrar-se com o facebook.<br/> Não [Usuario](./Léxicos#usuario) insere uma forma de pagamento.<br/> [Usuario](./Léxicos#usuario) é redirecionado para a página principal.
**Exceções**| Cartão de crédito ou débito ser recusado no cadastro.

---

**Título**| <a name='login'>Fazer [login](./Léxicos#login) no [Netflix](./Léxicos#netflix)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [Usuario](./Léxicos#usuario) do [Netflix](./Léxicos#netflix), que quer fazer [login](./Léxicos#login) no sistema.
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix) e estar cadastrado.
**Pós-condições**| [Usuario](./Léxicos#usuario) [logado](./Léxicos#login) no sistema.
**Episódios**| [Usuario](./Léxicos#usuario) entra na tela de [login](./Léxicos#login).<br/>[Usuario](./Léxicos#usuario) possui opção de se [logar](./Léxicos#login) com a [conta](./Léxicos#conta) do facebook caso durante o cadastro tenha solicitado fazer um link entre uma aplicação e outra e se conecta diretamente ao clicar no botão "Conectar-se com o facebook"<br/> [Usuario](./Léxicos#usuario) insere email e senha usados durante o cadastro.<br/>[Usuario](./Léxicos#usuario) é redirecionado para a página principal do [Netflix](./Léxicos#netflix), onde ele tem acesso a todas as funcionalidades dos [usuários](./Léxicos#usuario) cadastrados.
**Exceções**| Esquecer a senha da [conta](./Léxicos#conta) e não ter acesso ao e-mail usado no [cadastro](#cadastrar).
---

**Título**| <a name='perfil'>Criar um [Perfil](./Léxicos#perfil)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um usuário do [Netflix](./Léxicos#netflix), que quer criar um [Perfil](./Léxicos#perfil).
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar [logado](./Léxicos#login) no [Netflix](./Léxicos#netflix) e haver no máximo 5 [Perfis](./Léxicos#perfil) já cadastrados na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) com [Perfil](./Léxicos#perfil) criado com êxito.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>[Usuario](./Léxicos#usuario) clica em "Gerenciar [Perfis](./Léxicos#perfil)".<br/>[Usuario](./Léxicos#usuario) insere um nome e clica em continuar.<br/> [Usuario](./Léxicos#usuario) é redirecionado à página principal do novo [Perfil](./Léxicos#perfil) criado.
**Exceções**| Ter mais de 5 [perfis](#perfil) cadastrados na [conta](./Léxicos#conta).
---

**Título**| <a name='sperfil'>Selecionar [Perfil](./Léxicos#perfil)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [Usuario](./Léxicos#usuario) do [Netflix](./Léxicos#netflix), que quer escolher o [Perfil](./Léxicos#perfil) que vai ser usado na sessão.
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) usando o [Perfil](./Léxicos#perfil) escolhido.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/>[Usuario](./Léxicos#usuario) escolhe o perfil a ser utilizado.<br/>[Usuario](./Léxicos#usuario) é redirecionado a página principal do perfil escolhido.
**Exceções**| [Perfil](./Léxicos#perfil) ter sido apagado anteriormente da [conta](./Léxicos#conta) do [Netflix](./Léxicos#netflix)
---

**Título**| <a name='eperfil'>Editar [Perfil](./Léxicos#perfil)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um usuário do [Netflix](./Léxicos#netflix), que quer editar um [Perfil](./Léxicos#perfil) no [Netflix](./Léxicos#netflix).
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) edita o [Perfil](./Léxicos#perfil)  com ẽxito.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>[Usuario](./Léxicos#usuario) clica em "Gerenciar [Perfis](./Léxicos#perfil)".<br/>[Usuario](./Léxicos#usuario) clica em um avatar de um [Perfil](./Léxicos#perfil) existente.<br/>[Usuario](./Léxicos#usuario) é redirecionado à página de editar [Perfil](./Léxicos#perfil).<br/>[Usuario](./Léxicos#usuario) pode alterar o avatar.<br/>[Usuario](./Léxicos#usuario) pode alterar o nome de [usuário](./Léxicos#usuario).<br/>[Usuario](./Léxicos#usuario) pode acionar a opção de [Perfil](./Léxicos#perfil) infantil.<br/>[Usuario](./Léxicos#usuario) pode alterar o idioma.<br/> [Usuario](./Léxicos#usuario) pode alterar o escopo de [séries](./Léxicos#serie) e [filmes](./Léxicos#filme) permitidos.<br/>[Usuario](./Léxicos#usuario) pode excluir o [Perfil](./Léxicos#perfil).
**Exceções**| [Perfil](./Léxicos#perfil) ter sido apagado anteriormente da [conta](./Léxicos#conta) do [Netflix](./Léxicos#netflix)
---

**Título**| <a name='cancelar'>Cancelar [conta](./Léxicos#conta)</a>|  
-|-
**Objetivo**| [Usuario](./Léxicos#usuario) deseja cancelar sua [Conta](./Léxicos#conta) no netflix.
**Ator(es)**| [Usuario](./Léxicos#usuario), Netflix.
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| A [conta](./Léxicos#conta) do [Usuario](./Léxicos#usuario) será cancelada.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>[Usuario](./Léxicos#usuario) acessa as configurações da [Conta](./Léxicos#conta).<br/>[Usuario](./Léxicos#usuario) seleciona a opção de 'Cancelar [Conta](./Léxicos#conta)'.<br/>[Usuario](./Léxicos#usuario) confirma o cancelamento.
**Exceções**| [Usuário](./Léxicos#usuario) não ter acesso à internet.<br/>[Usuário](./Léxicos#usuario) ter esquecido a senha da [Conta](./Léxicos#conta).
---

**Título**| <a name='assistir'>Assistir vídeo por [*streaming*](./Léxicos#streaming)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) que deseja assistir determinado [filme](./Léxicos#filme), [série](./Léxicos#serie) ou [documentário](./Léxicos#documentario).
**Ator(es)**| [Usuario](./Léxicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile;
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix);<br/>[Usuario](./Léxicos#usuario) escolhe o [perfil](./Léxicos#perfil) a ser utilizado;<br/>[Usuario](./Léxicos#usuario) é redirecionado a página principal do [perfil](./Léxicos#perfil) escolhido;<br/>[Usuario](./Léxicos#usuario) seleciona o [título](./Léxicos#titulo) a ser assistido;<br/>Se for um [filme](./Léxicos#filme), o vídeo será reproduzido automaticamente;<br/>Se for uma [série](./Léxicos#serie), o [usuário](./Léxicos#usuario) deverá selecionar o [episódio](./Léxicos#episodio) a ser assistido, após isso o vídeo será reproduzido.
**Exceções**| Rede utilizada restringir a reprodução do vídeo por [*streaming*](./Léxicos#streaming);<br/>Vídeo restrito por [controle parental](./Léxicos#controle_dos_pais) que so pode ser acessado via [PIN](./Léxicos#PIN).
---

**Título**|<a name='download'> [Fazer *download*](./Léxicos#download) do vídeo</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) que deseja [fazer *download*](./Léxicos#download) de determinado [filme](./Léxicos#filme), [série](./Léxicos#serie) ou [documentário](./Léxicos#documentario) para assistir quando desejar sem haver a necessidade de ter conexão com a internet.
**Ator(es)**| [Usuario](./Léxicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile);<br/>Espaço de armazenamento no dispositivo suficiente para armazenamento do video.
**Pré-condições**| Acesso à internet (no momento do [*download*](./Léxicos#download)), acesso ao [Netflix](./Léxicos#netflix), estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta) e possuir espaço suficiente de armazenamento no dispositivo para armazenamento do vídeo.
**Pós-condições**| [Usuario](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido para assistir o conteúdo armazenado.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix);<br/>[Usuario](./Léxicos#usuario) escolhe o [perfil](./Léxicos#perfil) a ser utilizado;<br/>[Usuario](./Léxicos#usuario) é redirecionado à página principal do [perfil](./Léxicos#perfil) escolhido;<br/>[Usuario](./Léxicos#usuario) seleciona o [título](./Léxicos#titulo) a ser armazenado no seu dispositivo;<br/>O [download](./Léxicos#download) do vídeo é realizado de acordo com o tamanho do arquivo e com a velocidade da conexão com a internet e está pronto para ser reproduzido.
**Exceções**| Rede utilizada restringir o [*download*](./Léxicos#streaming);<br/>Vídeo restrito por [controle parental](./Léxicos#controle_dos_pais) que so pode ser acessado via [PIN](./Léxicos#PIN).
---

**Título**| <a name='minhalista'> Criar ['Minha Lista'](./Léxicos#minha_lista)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) para criar uma lista de [filmes](./Léxicos#filme), [séries](./Léxicos#serie) ou [documentário](./Léxicos#documentario)s que deseja assistir posteriormente.
**Ator(es)**| [Usuario](./Léxicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile;
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido ver a [sua lista](./Léxicos#minha_lista).
**Episódios**| [Usuario](./Léxicos#usuario) acessa o Netflix;<br/>[Usuario](./Léxicos#usuario) escolhe o [perfil](./Léxicos#perfil) a ser utilizado;<br/>[Usuario](./Léxicos#usuario) é redirecionado à página principal do [perfil](./Léxicos#perfil) escolhido;<br/>[Usuario](./Léxicos#usuario) seleciona o [título](./Léxicos#titulo) a ser colocado na [sua lista](./Léxicos#minha_lista);<br/>
**Exceções**| Não possuir interesse por nenhum [filme](./Léxicos#filme) ou [série](./Léxicos#serie).
---

**Título**| <a name='pesquisartitulo'>Pesquisar [título](./Léxicos#titulo) por nome</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) para pesquisar um [título](./Léxicos#titulo) no [catálogo](./Léxicos#catalogo) digitando o nome do [conteúdo](./Léxicos#conteudo) desejado.
**Ator(es)**| [Usuario](./Léxicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile;
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido ver os resultados da pesquisa referente ao que foi digitado.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix);<br/>[Usuario](./Léxicos#usuario) escolhe o [perfil](./Léxicos#perfil) a ser utilizado;<br/>[Usuario](./Léxicos#usuario) é redirecionado à página principal do [perfil](./Léxicos#perfil) escolhido;<br/>[Usuario](./Léxicos#usuario) clica no botão em formato de lupa no canto superior direito e digita o nome do [título](./Léxicos#titulo) a ser pesquisado;<br/>[Usuario](./Léxicos#usuario) seleciona na lista de resultados o [título](./Léxicos#titulo) desejado.
**Exceções**| Não saber o [nome](./Léxicos#titulo) , [gênero](./Léxicos#generos) ou [elenco](./Léxicos#elenco) do [filme](./Léxicos#filme) ou [série](./Léxicos#serie).
---

**Título**| <a name='dub'>Alterar dublagem do [Streaming](./Léxicos#streaming)</a>|  
-|-
**Objetivo**| Alterar a língua da dublagem do [conteúdo](./Léxicos#conteudo) que está sendo assistido.
**Ator(es)**| [Usuario](./Léxicos#usuario), Netflix.
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta), estar assistindo a algum [Conteúdo](./Léxicos#conteudo).
**Pós-condições**| [Usuario](./Léxicos#usuario) ouve a dublagem com a língua selecionada.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/>Usuário seleciona um [Título](./Léxicos#titulo).<br/>[Usuario](./Léxicos#usuario) clica em alterar linguagem.<br/>O [streaming](./Léxicos#streaming) começa a ter aúdio com a linguagem escolhida.
**Exceções**| Não existir a dublagem desejada para o [conteúdo](./Léxicos#titulo) desejado
---

**Título**| <a name='leg'>Alterar legenda do [Streaming](./Léxicos#streaming)</a>|  
-|-
**Objetivo**| Alterar a língua da legenda do [conteúdo](./Léxicos#conteudo) que está sendo assistido.
**Ator(es)**| [Usuario](./Léxicos#usuario),[Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta), estar assistindo a algum [Conteúdo](./Léxicos#conteudo).
**Pós-condições**| [Usuario](./Léxicos#usuario) verá a legenda com a língua selecionada.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>[Usuario](./Léxicos#usuario) seleciona um [Título](./Léxicos#titulo).<br/>[Usuario](./Léxicos#usuario) clica em alterar linguagem da legenda.<br/>O [streaming](./Léxicos#streaming) começa a ter legenda com a linguagem escolhida.
**Exceções**| Não existir a legenda desejada para o [conteúdo](./Léxicos#titulo) desejado
---

**Título**| <a name='assinatura'>Alterar [pacote](./Léxicos#pacotes) da [Assinatura](./Léxicos#assinatura)</a>|  
-|-
**Objetivo**| Alterar o [pacote](./Léxicos#pacote) da [assinatura](./Léxicos#assinatura) do [usuário](./Léxicos#usuario).
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar [logado](./Léxicos#login) e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) terá novos privilégios na plataforma ou perderá alguns privilégios.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/>[Usuario](./Léxicos#usuario) entra nas configurações da [Conta](./Léxicos#conta).<br/> o [Usuario](./Léxicos#usuario) seleciona um novo [pacote](./Léxicos#pacote).<br/>O [Usuario](./Léxicos#usuario) confirma o novo [pacote](./Léxicos#pacote).
**Exceções**| [Pacote](./Léxicos#pacote) pode estar associado a alguma promoção restrita a uma certa condição, por exemplo, promoção disponível apenas para novos [usuários](./Léxicos#usuario).
---

**Título**| <a name='excluir'>Excluir [Perfil](./Léxicos#perfil)</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [Usuario](./Léxicos#usuario) do [Netflix](./Léxicos#netflix), que quer excluir um [perfil](./Léxicos#perfil) no [Netflix](./Léxicos#netflix).
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile.
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir mais de um [perfil](./Léxicos#perfil) na conta.
**Pós-condições**| [Usuario](./Léxicos#usuario) [exclui](#) o [perfil](./Léxicos#perfil)  com êxito.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/>[Usuario](./Léxicos#usuario) clica em "Gerenciar Perfis".<br/>[Usuario](./Léxicos#usuario) clica em um avatar diferente do [perfil](./Léxicos#perfil) principal.<br/>[Usuario](./Léxicos#usuario) clica em excluir.<br/>[Usuario](./Léxicos#usuario) confirma a exclusão.
**Exceções**| [Usuario](./Léxicos#usuario) não ter mais [perfis](./Léxicos#perfil) para excluir.
---

**Título**| <a name='excluirdownload'>Excluir [*download*](./Léxicos#download) do vídeo</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) que deseja excluir [*download*](./Léxicos#download) de determinado [filme](./Léxicos#filme), [série](./Léxicos#serie) ou [documentário](./Léxicos#documentario) que seu [*download*](./Léxicos#download) foi feito anteriormente.
**Ator(es)**| [Usuario](./Léxicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile) do [Netflix](./Léxicos#netflix).<br/>
**Pré-condições**| Acesso à internet (no momento do [login](./Léxicos#login)), acesso ao [Netflix](./Léxicos#netflix), estar [logado](./Léxicos#login), possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta) e ter selecionado um [perfil](./Léxicos#perfil).
**Pós-condições**| [Usuario](./Léxicos#usuario) usando o [perfil](./Léxicos#perfil) escolhido para excluir o conteúdo armazenado.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>[Usuario](./Léxicos#usuario) escolhe o [perfil](./Léxicos#perfil) a ser utilizado.<br/>[Usuario](./Léxicos#usuario) é redirecionado à página principal do [perfil](./Léxicos#perfil) escolhido.<br/>[Usuario](./Léxicos#usuario) seleciona a aba [Meus *downloads*](./Léxicos#download). <br/> [Usuario](./Léxicos#usuario) seleciona o titulo que deseja excluir. <br/> [Usuario](./Léxicos#usuario) seleciona opção de excluir [download].
**Exceções**| [Usuario](./Léxicos#usuario) não ter mais [downloads](./Léxicos#download) para excluir.
---

**Título**| <a name='classificartitulo'>Classificar título</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) que deseja avaliar determinado [filme](./Léxicos#filme), [série](./Léxicos#serie) ou [documentário](./Léxicos#documentario) que se encontra no catálogo.
**Ator(es)**| [Usuario](./Léxicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile) do [Netflix](./Léxicos#netflix).<br/>
**Pré-condições**| Acesso à internet (no momento do [login](./Léxicos#login)), acesso ao [Netflix](./Léxicos#netflix), estar [logado](./Léxicos#login), possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta) e ter selecionado um [perfil](./Léxicos#perfil).
**Pós-condições**| [Usuario](./Léxicos#usuario) avaliando o título com êxito.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/>[Usuario](./Léxicos#usuario) escolhe o [perfil](./Léxicos#perfil) a ser utilizado.<br/>[Usuario](./Léxicos#usuario) é redirecionado à página principal do [perfil](./Léxicos#perfil) escolhido.<br/>[Usuario](./Léxicos#usuario) seleciona o título que deseja avaliar. <br/>[Usuario](./Léxicos#usuario) seleciona a opção classifique.<br/>[Usuario](./Léxicos#usuario) avalia o título.
---

**Título**| <a name='alterarqualidade'>Alterar qualidade do [player](./Léxicos#player) na plataforma web</a> |  
-|-
**Objetivo**| Alterar a qualidade de video no [player](./Léxicos#player) através da [plataforma web](./Léxicos#web)
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) terá a qualidade do [Streaming](./Léxicos#streaming) estará pré-definida.|
**Episódios**| [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>[Usuario](./Léxicos#usuario) entra nas configurações da [Conta](./Léxicos#conta).<br/>O [Usuario](./Léxicos#usuario) entra em configurações de reprodução.<br/>O [Usuario](./Léxicos#usuario) seleciona entre qualidade automática, baixa, média e alta.<br/>O [Usuario](./Léxicos#usuario) clica em salvar.
**Exceções**| [Usuario](./Léxicos#usuario) não possuir velocidade de internet boa o bastante para manter a qualidade do [streaming](./Léxicos#streaming).
---

**Título**| <a name='alterarqualidadem'>Alterar qualiade do [player](./Léxicos#player) na plataforma plataforma [mobile](./Léxicos#mobile)</a> |  
-|-
**Objetivo**| Alterar a qualidade de video no [player](./Léxicos#player) através da plataforma plataforma [mobile](./Léxicos#mobile)
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) terá a qualidade do [Streaming](./Léxicos#streaming) estará pré-definida.|
**Episódios**| [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>[Usuario](./Léxicos#usuario) entra no [menu "mais"](./Léxicos#Menu_mais) do app.<br/> o [Usuario](./Léxicos#usuario) entra em [Conta](./Léxicos#conta) no app<br/>o [Usuario](./Léxicos#usuario) entra em configurações de reprodução.<br/>O [Usuario](./Léxicos#usuario) seleciona entre qualidade automática, baixa, média e alta.<br/>O [Usuario](./Léxicos#usuario) clica em salvar.
**Exceções**| [Usuario](./Léxicos#usuario) não possuir velocidade de internet boa o bastante para manter a qualidade do [streaming](./Léxicos#streaming).
---

**Título**| <a name='compartilhart'>Compartilhar título</a>|  
-|-
**Objetivo**| Descrever o processo realizado por um [usuário](./Léxicos#usuario) do [Netflix](./Léxicos#netflix) que deseja compartilhar determinado [filme](./Léxicos#filme), [série](./Léxicos#serie) ou [documentário](./Léxicos#documentario) que se encontra no catálogo.
**Ator(es)**| [Usuario](./Léxicos#usuario).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [mobile](./Léxicos#mobile) do [Netflix](./Léxicos#netflix).<br/>
**Pré-condições**| Acesso à internet (no momento do [login](./Léxicos#login)), acesso ao [Netflix](./Léxicos#netflix), estar logado, possuir um [perfil](./Léxicos#perfil) na [conta](./Léxicos#conta) e ter selecionado um [perfil](./Léxicos#perfil).
**Pós-condições**| [Usuario](./Léxicos#usuario) compartilhando o título com êxito.
**Episódios**| [Usuario](./Léxicos#usuario) acessa o Netflix.<br/>[Usuario](./Léxicos#usuario) escolhe o [perfil](./Léxicos#perfil) a ser utilizado.<br/>[Usuario](./Léxicos#usuario) é redirecionado à página principal do [perfil](./Léxicos#perfil) escolhido.<br/>[Usuario](./Léxicos#usuario) seleciona o título que deseja compartilhar. <br/>[Usuario](./Léxicos#usuario) seleciona a opção compartilhar.<br/>[Usuario](./Léxicos#usuario) compartilha o título.
**Exceções**| [Usuario](./Léxicos#usuario) não ter selecionado nenhum [título](./Léxicos#titulo).
---

**Título**| <a name='akids'>Acessar seção kids</a>|  
-|-
**Objetivo**| Acessar a [seção destinada para crianças](./Léxicos#Secao_kids) no [Netflix](./Léxicos#netflix)
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile) .
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) estará na plataforma destinada a crianças, [um perfil apenas com contéudo infantil](./Léxicos#perfil_infantil) com [faixa etária](./Léxicos#faixa_etaria) controlada|
**Episódios**| [Usuario](./Léxicos#usuario) acessa o Netflix..<br/>[Usuario](./Léxicos#usuario) [faz login](./Léxicos#login)<br/>[Usuario](./Léxicos#usuario) [seleciona o perfil Kids](./Léxicos#perfil_infantil) que já existe por padrão.
---

**Título**| <a name='hist'>Historico de reprodução do perfil</a> |  
-|-
**Objetivo**| Acessar [historico](./Léxicos#Historico_de_reproducao) de [streaming](./Léxicos#streaming) de um determinado [perfil](./Léxicos#perfil)
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da [plataforma web](./Léxicos#web) .
**Pré-condições**| Acesso à internet, acesso ao Netflix, estar [logado](./Léxicos#login) e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) terá a [listagem do historico de reprodução](./Léxicos#Historico_de_reproducao)|
**Episódios**| [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix)Netflix.<br/> o [Usuario](./Léxicos#usuario) entra em [Conta](./Léxicos#conta) <br/>o [Usuario](./Léxicos#usuario) entra em ["O que foi assistido"](./Léxicos#O_que_foi_assistido).
**Exceções**| [Historico](./Léxicos#Historico_de_reproducao) de [streaming](./Léxicos#streaming) de um determinado [perfil](./Léxicos#perfil) ter sido apagado anteriormente.
---

**Título**| <a name='msenha'>Mudar senha</a> |  
-|-
**Objetivo**| Alterar a senha da conta do [Netflix](./Léxicos#netflix)
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) terá a senha alterada|
**Episódios**| [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/>  [Usuario](./Léxicos#usuario) entra em [Conta](./Léxicos#conta) <br/> [Usuario](./Léxicos#usuario) entra em "Alterar senha". <br/> [Netflix](./Léxicos#netflix) altera a senha.
**Exceções**| [Usuário](./Léxicos#usuario) não lembrar a senha anterior.
---
**Título**| <a name='controlep'>Inicio de controle dos pais</a> |  
-|-
**Objetivo**| Restringir contéudo assistido pela conta
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix);<br>Estar logado na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) responsavel tera um [PIN](./Léxicos#pin) que restringe as contas a assistirem alguns contéudos |
**Episódios**|o [Usuario](./Léxicos#usuario) acessa o Netflix.<br/> o [Usuario](./Léxicos#usuario) entra em [Conta](./Léxicos#conta) <br/>o [Usuario](./Léxicos#usuario) entra em ["Controle dos pais"](./Léxicos#controle_dos_pais).<br/>o [Usuario](./Léxicos#usuario) digita sua senha .<br/>o [Usuario](./Léxicos#usuario) defini um código [PIN](./Léxicos#pin).<br/>o [Usuario](./Léxicos#usuario) seleciona uma [faixa etária de contéudo a ser restringido](./Léxicos#faixa_etaria) ou na barra de busca digita um [contéudo](./Léxicos#conteudo) em especifico.
---

**Título**| <a name='email'>Alterar email</a> |  
-|-
**Objetivo**| Alterar o email da conta do [Netflix](./Léxicos#netflix)
**Ator(es)**| [Usuario](./Léxicos#usuario), [Netflix](./Léxicos#netflix).
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) .
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix), estar logado e possuir um [Perfil](./Léxicos#perfil) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) terá o email alterado |
**Episódios**| [Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/>  [Usuario](./Léxicos#usuario) entra em [Conta](./Léxicos#conta) <br/> [Usuario](./Léxicos#usuario) clica em "Alterar email". <br/> [Usuario](./Léxicos#usuario) insere o novo email. <br/> [Usuario](./Léxicos#usuario) clica em "Salvar".
**Exceções**|[Usuario](./Léxicos#usuario) insere um email inválido.<br/>[Usuario](./Léxicos#usuario) esqueceu a senha.
---

**Título**| <a name='solicit'>Solicitar [séries](./Léxicos#série) e [filmes](./Léxico#filme)</a> |  
-|-
**Objetivo**| Solicitar adição de conteúdo ao [catálogo](./Léxicos#catalogo) da [Netflix](./Léxicos#netflix).
**Ator(es)**| [Usuário.](./Léxicos#usuario), [Netflix](./Léxicos#netflix)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso à internet, acesso ao [Netflix](./Léxicos#netflix) e estar [logado](./Léxicos#login) na [Conta](./Léxicos#conta).
**Pós-condições**| [Usuario](./Léxicos#usuario) será notificado caso o conteúdo seja adicionado. |
**Episódios**|[Usuario](./Léxicos#usuario) acessa o [Netflix](./Léxicos#netflix).<br/> [Usuario](./Léxicos#usuario) entra no seu [Perfil](./Léxicos#perfil) <br/>[Usuario](./Léxicos#usuario) acessa a opção "Centro de ajuda".<br/>[Usuario](./Léxicos#usuario) clica em "Solicitação de [séries](./Léxicos#série) de TV ou [filmes](./Léxico#filme)" .<br/>[Usuario](./Léxicos#usuario) insere o título da série ou filme.<br/>[Usuario](./Léxicos#usuario) clica em "Enviar sugestão".
**Exceções**|[Usuario](./Léxicos#usuario) não sabe o nome do [filme](./Léxicos#filme), [série](./Léxicos#serie) ou [documentario](./Léxicos#documentario) que ele quer incluido no [catálogo](./Léxicos#catalogo).
---

**Título**| <a name='renovaras'>Renovar assinatura</a> |  
-|-
**Objetivo**| Renovar [assinatura.](./Léxicos#assinatura) para pode continuar utilizando o serviço
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile), cartão de crédito
**Pré-condições**| Cartão de crédito válido, dispositivo que tenha [Netflix](./Léxicos#netflix) instalado
**Pós-condições**| [Usuario](./Léxicos#usuario) poderá continuar utilizando o serviço |
**Episódios**|Renovação automática:<br/>[Usuario](./Léxicos#usuario) salva método de pagamento válido<br/>É descontado do [Usuário.](./Léxicos#usuario) o preço da [assinatura.](./Léxicos#assinatura) automaticamente no tempo estipulado<br>[Usuário.](./Léxicos#usuario) pode continuar utilizando o serviço<br/>Renovação manual:<br/>[Usuario](./Léxicos#usuario) informa método de pagamento válido<br/>É descontado do [Usuário.](./Léxicos#usuario) o preço da [assinatura.](./Léxicos#assinatura)<br/>[Usuário.](./Léxicos#usuario) pode continuar utilizando o serviço<br/>
**Exceções**|Método de [pagamento](./Léxicos#cobranca) do [usuario](./Léxicos#usuario) é recusado.
---

**Título**| <a name='chromecast'>Assistir video no Chrome Cast</a> |  
-|-
**Objetivo**| Assistir video por [streaming](./Léxicos#streaming) através transmitindo para o Chrome Cast
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile), Chrome Cast
**Pré-condições**| Dispositivo que tenha [Netflix](./Léxicos#netflix) instalado,  Chrome Cast conectado ao mesmo Wifi do dispositivo
**Pós-condições**| [Usuario](./Léxicos#usuario) poderá assistir [streaming](./Léxicos#streaming) na tv através do chrome Cast
**Episódios**| [Usuario](./Léxicos#usuario) seleciona um video [streaming](./Léxicos#streaming) para assistir <br>Se um Chrome Cast estiver disponivel, aparecerá a opção de conectar na tela de [streaming](./Léxicos#streaming)<br/>[Usuario](./Léxicos#usuario) Seleciona a opção de assistir via Chorme Cast<br/> [Usuário](./Léxicos#usuario) Seleciona Chrome Cast desejado<br/>[Usuário](./Léxicos#usuario) Assiste via Chrome Cast<br/>
---

**Título**| <a name='buscar_genero'>Buscar por [Gênero](./Léxicos#generos)</a> |  
-|-
**Objetivo**| Buscar [filmes](./Léxicos#filme) de determinado [gênero](./Léxicos#generos)
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso a internet, acesso a [Netflix](./Léxicos#netflix), estar logado na [conta](./Léxicos#conta)
**Pós-condições**| [Usuário](./Léxicos#usuario) poderá escolher o filme para ver de acordo com o [gênero](./Léxicos#generos)
**Episódios**| [Usuário](./Léxicos#usuario) acessa a [Netflix](./Léxicos#netflix);<br>Escolhe o [perfil](./Léxicos#perfil) a ser utilizado; <br>[Usuário](./Léxicos#usuario), pelo catalogo, vai até o [gênero](./Léxicos#generos) de sua preferência e passa o mouse em cima do título da categoria e clica em "Ver tudo" ou clica na lupa no canto superior direito e escreve o nome do [gênero](./Léxicos#genero) a ser procurado.<br>
**Exceções**|[Usuario](./Léxicos#usuario) não conhece o [gênero](./Léxicos#generos) do [filme](./Léxicos#filme) ou [série](./Léxicos#serie) desejado.
---

**Título**| <a name='audiodesc'>Utilizar a função de Audiodescrição</a> |  
-|-
**Objetivo**| Ativar a [Audiodescrição](./Léxicos#Audiodescricao) de uma atração do [Netflix](./Léxicos#netflix).
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma web ou mobile
**Pré-condições**| Dispositivo que tenha [Netflix](./Léxicos#netflix) instalado, conteudo com audiodescrição disponivel.
**Pós-condições**| [Usuario](./Léxicos#usuario) poderá utilizar a ferramenta de [audiodescrição](./Léxicos#Audiodescricao).
**Episódios**| [Usuario](./Léxicos#usuario) seleciona um video [streaming](./Léxicos#streaming) para assistir <br>Caso haja opção de Audiodescrição para o conteudo selecionado, [Usuario](./Léxicos#usuario) Seleciona a opção de utilizar a audiodescrição no menu do *player* de video.<br/>[Usuario](./Léxicos#usuario) utiliza a audiodescrição.<br/>
**Exceções**| Não existir a [audiodescrição](./Léxicos#Audiodescrição) desejada para o [conteúdo](./Léxicos#titulo) desejado
---

**Título**| <a name='assistir_trailer'>Assistir [Trailer](./Léxicos#trailer) de um [filme](./Léxicos#filme)</a> |  
-|-
**Objetivo**| Assistir [trailer](./Léxicos#trailer) de um [filme](./Léxicos#filme) pela plataforma de [streaming](./Léxicos#streaming).
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile)
**Pré-condições**| Acesso a internet, acesso a [Netflix](./Léxicos#netflix), estar [logado](./Léxicos#login) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuário](./Léxicos#usuario) poderá assistir ao [trailer](./Léxicos#trailer) do [filme](./Léxicos#filme).
**Episódios**| [Usuário](./Léxicos#usuario) escolhe um video [streaming](./Léxicos#streaming);<br>Seleciona para ver a descrição;<br>Caso haja opção de "Trailers e mais", o [usuário](./Léxicos#usuario) deve selecionar essa opção;<br>O [usuário](./Léxicos#usuario) então seleciona o [trailer](./Léxicos#trailer) para assistir.
**Exceções**| Não existir a [trailer](./Léxicos#trailer) desejada para o [conteúdo](./Léxicos#titulo) desejado
---

**Título**| <a name='ver_descricao'>Ver a descrição de um [título](./Léxicos#titulo)</a> |  
-|-
**Objetivo**| Ver a descrição de um [filme](./Léxicos#filme) ou [série](./Léxicos#série) pela plataforma de [streaming](./Léxicos#streaming).
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile)
**Pré-condições**| Acesso a internet, acesso a [Netflix](./Léxicos#netflix), estar [logado](./Léxicos#login) na [conta](./Léxicos#conta).
**Pós-condições**| [Usuário](./Léxicos#usuario) poderá ver a descrição do [titulo](./Léxicos#titulo).
**Episódios**| [Usuário](./Léxicos#usuario) acessa a plataforma de [streaming](./Léxicos#streaming) da [Netflix](./Léxicos#netflix);<br>Escolhe o [filme](./Léxicos#filme) ou [série](./Léxicos#série) desejado;<br>Clica na seta para baixo que fica visível ao passar o mouse na imagem do [título](./Léxicos#titulo);<br>
---

**Título**| <a name='atualizar_pagamento'>Atualizar informações de pagamento </a> |  
-|-
**Objetivo**| Alterar as informações de [cobrança](./Léxicos#cobranca) da [conta](./Léxicos#conta).
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso a internet, acesso a [Netflix](./Léxicos#netflix), estar logado na [conta](./Léxicos#conta).
**Pós-condições**| [Usuário](./Léxicos#usuario) terá os dados de [pagamento](./Léxicos#cobranca) da [conta](./Léxicos#conta) atualizados.
**Episódios**| [Usuário](./Léxicos#usuario) acessa a plataforma de [streaming](./Léxicos#streaming) da [Netflix](./Léxicos#netflix);<br>Acessa a sua [conta](./Léxicos#conta) e um [perfil](./Léxicos#perfil)<br>Clica em ["conta"](./Léxicos#conta) e depois em "Atualize suas informações de pagamento";<br>Insere os dados atualizados e clica em "salvar";<br>
**Exceções**| Novas informações de [cobrança](./Léxicos#cobranca) são inseridas incorretamente.
---

**Título**| <a name='alterar_pagamento'>Alterar forma de pagamento </a> |  
-|-
**Objetivo**| Alterar a forma de pagamento da [conta](./Léxicos#conta).
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile).
**Pré-condições**| Acesso a internet, acesso a [Netflix](./Léxicos#netflix), estar logado na [conta](./Léxicos#conta).
**Pós-condições**| [Usuário](./Léxicos#usuario) terá a forma de pagamento da [conta](./Léxicos#conta) alterado.
**Episódios**| [Usuário](./Léxicos#usuario) acessa a plataforma de [streaming](./Léxicos#streaming) da [Netflix](./Léxicos#netflix);<br>Acessa a sua [conta](./Léxicos#conta) e um [perfil](./Léxicos#perfil)<br>Clica em ["conta"](./Léxicos#conta) e depois em "Atualize suas informações de pagamento";<br> Clica em "Trocar a forma de pagamento";<br>Clica na nova opção de pagamento;<br>Insere os dados e clica em "salvar";<br>
**Exceções**| Novo método de [cobrança](./Léxicos#cobranca) é recusado
---


**Título**| <a name='concorrencia'>Concorrência  </a> |  
-|-
**Objetivo**| oferecer [contéudo](./Léxicos#conteudo) de qualidade sendo [streaming](./Léxicos#streaming) ou não, afim de atrair o maior numéro de [usuários](./Léxicos#usuario).
**Ator(es)**| [Usuário.](./Léxicos#usuario), [Netflix](./Léxicos#netflix), [Industria cinematografica](#industriacinema).
**Recursos**| Disputa entre serviços, que incluem [filmes](./Léxicos#filme) e [séries](./Léxicos#serie), [produtores](./Léxicos#produtores) com grande capacidade para ganhar [usuários](./Léxicos#usuario). 
**Pré-condições**| oferecer ao [usuário](./Léxicos#usuario) serviço de [streaming](./Léxicos#streaming), [download](./Léxicos#download) ou outro meio de reprodução, [catálogo](./Léxicos#catalogo) com [filmes](./Léxicos#filme), [seriés](./Léxicos#serie) e outros [conteudos](./Léxicos#conteudo) de video
**Pós-condições**| Grande disputa entre [netflix](./Léxicos#netflix) e seus [concorrentes](./Léxicos#concorrencia), que induz a industria cinematográfica a criar mais contéudo visando varios tipos de usuário, com isso o investimento em [produções originais](./Léxicos#producoes_originais) ou aquisição de [conteudo](./Léxicos#conteudo) para o [catálogo](./Léxicos#catalogo) aumenta.
**Episódios**|[Netflix](./Léxicos#netflix) lança contéudo original<br>[Netflix](./Léxicos#netflix) atrai quantidade consideravél de novos [clientes](./Léxicos#cliente).<br> Concorrentes perdem lucro com a evasão de [usuarios](./Léxicos#usuario)<br>[Concorrência](./Léxicos#concorrencia) investe em novos [produtores](./Léxicos#produtores) e [generos](./Léxicos#generos)<br>[Netflix](./Léxicos#netflix) faz aquisição de novos titulos ao [catálogo](./Léxicos#catalogo)<br>o ciclo de [concorrência](./Léxicos#concorrencia) continua para quem consegue melhor serviço e melhor [catálogo](./Léxicos#catalogo)<br>
---

**Título**| <a name='industriacinema'>Indústria cinematográfica </a> |  
-|-
**Objetivo**| Fabricação de produtos artisticos e técnicos, envolvendo empresas, que focam no trabalho com audio, video e outros meios audiovisuais.
**Ator(es)**| [Usuário.](./Léxicos#usuario), [Netflix](./Léxicos#netflix), [Industria cinematografica](#industriacinema).
**Recursos**| [Filmes](./Léxicos#filme), [Séries](./Léxicos#serie), [Documentarios](./Léxicos#documentario), Audio e video.
**Pré-condições**| Estúdios, produtoras de cinema e video, distribuidoras, figurinos, cenários, equipamentos de fotografia, luz e som, animais treinados,dublês.
**Pós-condições**| Mercado competitivo entre grandes produtoras, onde a concorrencia acontece com frequência, gerando lucro para a indústria, e sempre mais [contéudo](./Léxicos#conteudo) para conquistar o maximo de [clientes](./Léxicos#cliente) possivel, impulsionando a indústria que gera diariamente varios novos [contéudos](./Léxicos#conteudo), e tem grandes problemas com [pirataria](./Léxicos#pirataria) póis o investimento em uma produção pode ser muito alto.
**Episódios**|Empresa contrata equipe de som, luz e video<br>Roteirista escreve o roteiro a ser seguido no [filme](./Léxicos#filme)<br> O produtor começa a preparação da produção<br>cénario, figurino, dublês entre outras coisas iniciais sao providenciadas<br>[filme](./Léxicos#filme) e produzido<br>É feito o lançamento<br>É distribuido em plataformas online como o [Netflix](./Léxicos#netflix), ou em canais de TV<br>
---

**Título**| <a name='notificacoes'>Ver Notificações (Mobile)</a> |  
-|-
**Objetivo**| Ver [Notificações](./lexicos.html#notificacao) do [Netflix](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#netflix) através da aplicação mobile
**Ator(es)**| [Usuário.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma ou [mobile](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#mobile)
**Pré-condições**| Dispositivo Conectado na Internet e aberto no aplicativo do Netflix
**Pós-condições**| [Usuario](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) terá visto as [Notificações](./lexicos.html#notificacao) do Netflix
**Episódios**| [Usuario](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) Escolhe [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil) desejado <br>[Usuario](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) Seleciona a opção "Mais" no canto direito em baixo<br/> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) Seleciona a Opção "Notificações" dentro da aba "Mais"<br/>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) Visualiza as [Notificações](./lexicos.html#notificacao) enviadas pelo Netflix<br/>
---

**Título**| <a name='sair'>Sair da Netflix</a> |  
-|-
**Objetivo**| Deslogar do Netflix no atual Navegador
**Ator(es)**| [Usuário.](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da [plataforma web](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#web)
**Pré-condições**| Dispositivo Conectado na Internet e aberto em uma [conta Netflix](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#conta)
**Pós-condições**| [Usuario](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) terá deslogado do [Netflix](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#netflix) no navegador atual
**Episódios**| [Usuario](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) Vai para pagina inicial<br>[Usuario](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) Coloca o mouse sobre o ícone do seu [Perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#perfil)<br/>Aparecerá algumas opções logo abaixo<br> [Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) Seleciona a Opção "Sair da Netflix" dentro da aba "Mais"<br/>Aparecerá na tela "Sessão Encerrada"<br>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) espera 30 segundos para sair ou aperta em "continuar"<br>[Usuário](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos#usuario) é deslogado
---

**Título**| <a name='centro_de_ajuda'>Acessar o [Centro de Ajuda](./Léxicos#centro_ajuda)</a> |  
-|-
**Objetivo**| Acessar o [Centro de Ajuda](./Léxicos#centro_ajuda) da [Netflix](./Léxicos#netflix)
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile)
**Pré-condições**| Dispositivo conectado na internet e aberto em uma [conta Netflix](./Léxicos#conta)
**Pós-condições**| [Usuário](./Léxicos#usuario) terá acessado o [Centro de Ajuda](./Léxicos#centro_ajuda) da [Netflix](./Léxicos#netflix)
**Episódios**| [Usuário](./Léxicos#usuario) acessa a [Netflix](./Léxicos#netflix) <br> [Usuário](./Léxicos#usuario) acessa o seu [perfil](./Léxicos#perfil) <br> [Usuário](./Léxicos#usuario) passa o mouse sobre o ícone do seu [perfil](./Léxicos#perfil)<br/> [Usuário](./Léxicos#usuario) seleciona a opção "Centro de Ajuda" <br/> O [usuário](./Léxicos#usuario) será redirecionado para a página do [Centro de Ajuda](./Léxicos#centro_ajuda)
---

**Título**| <a name='fazer_pagamento'>Fazer Pagamento</a> |  
-|-
**Objetivo**| Descreve o processo de um usuário que deseja fazer o pagamento do seu plano do [Netflix](./Léxicos#netflix)
**Ator(es)**| [Usuário](./Léxicos#usuario), [Netflix.](./Léxicos#netflix)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile)
**Pré-condições**| Dispositivo conectado na internet e aberto em uma [conta Netflix](./Léxicos#conta)
**Pós-condições**| [Usuário](./Léxicos#usuario) efetua o pagamento.
**Episódios**| [Usuário](./Léxicos#usuario) cria uma [conta](./Léxicos#conta) no [Netflix](./Léxicos#netflix) <br> [Usuário](./Léxicos#usuario) escolhe o plano<br> [Usuário](./Léxicos#usuario) seleciona a opção de pagamento<br/> [Usuário](./Léxicos#usuario) insere os dados de pagamento <br/> [Usuário](./Léxicos#usuario) clica em "Iniciar assinatura" <br/> 
---

**Título**| <a name='pagamento_cartao_credito'>Fazer pagamento com cartão de crédito </a> |  
-|-
**Objetivo**| Descreve o processo de um usuário que deseja fazer o pagamento do seu plano do [Netflix](./Léxicos#netflix) usando o cartão de credito.
**Ator(es)**| [Usuário](./Léxicos#usuario), [Netflix.](./Léxicos#netflix)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile)
**Pré-condições**| Dispositivo conectado na internet e aberto em uma [conta Netflix](./Léxicos#conta)
**Pós-condições**| [Usuário](./Léxicos#usuario) efetua o pagamento.
**Episódios**| [Usuário](./Léxicos#usuario) cria uma [conta](./Léxicos#conta) no [Netflix](./Léxicos#netflix) <br> [Usuário](./Léxicos#usuario) escolhe o plano<br> [Usuário](./Léxicos#usuario) seleciona a opção de pagamento com cartão de crédito<br/> [Usuário](./Léxicos#usuario) insere os dados do seu cartão de crédito <br/> [Usuário](./Léxicos#usuario) clica em "Iniciar assinatura" <br/> 
---

**Título**| <a name='pagamento_cartao_debito'>Fazer pagamento com cartão de débito </a> |  
-|-
**Objetivo**| Descreve o processo de um usuário que deseja fazer o pagamento do seu plano do [Netflix](./Léxicos#netflix) usando um cartão de débito.
**Ator(es)**| [Usuário](./Léxicos#usuario), [Netflix.](./Léxicos#netflix)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile)
**Pré-condições**| Dispositivo conectado na internet e aberto em uma [conta Netflix](./Léxicos#conta)
**Pós-condições**| [Usuário](./Léxicos#usuario) efetua o pagamento.
**Episódios**| [Usuário](./Léxicos#usuario) cria uma [conta](./Léxicos#conta) no [Netflix](./Léxicos#netflix) <br> [Usuário](./Léxicos#usuario) escolhe o plano<br> [Usuário](./Léxicos#usuario) seleciona a opção de pagamento com cartão de débito<br/> [Usuário](./Léxicos#usuario) insere os dados do seu cartão de débito <br/> [Usuário](./Léxicos#usuario) clica em "Iniciar assinatura" <br/> 
---

**Título**| <a name='pagamento_conta'>Fazer pagamento por débito em conta </a> |  
-|-
**Objetivo**| Descreve o processo de um usuário que deseja fazer o pagamento do seu plano do [Netflix](./Léxicos#netflix) por débito em conta.
**Ator(es)**| [Usuário](./Léxicos#usuario), [Netflix.](./Léxicos#netflix)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile)
**Pré-condições**| Dispositivo conectado na internet e aberto em uma [conta Netflix](./Léxicos#conta)
**Pós-condições**| [Usuário](./Léxicos#usuario) efetua o pagamento por débito em conta.
**Episódios**| [Usuário](./Léxicos#usuario) cria uma [conta](./Léxicos#conta) no [Netflix](./Léxicos#netflix) <br> [Usuário](./Léxicos#usuario) escolhe o plano<br> [Usuário](./Léxicos#usuario) seleciona a opção de pagamento com conta bancária<br/> [Usuário](./Léxicos#usuario) insere os dados da sua conta bancária <br/> [Usuário](./Léxicos#usuario) clica em "Iniciar assinatura" <br/> 
---

**Título**| <a name='pagamento_pre-pago'>Fazer pagamento por Cartão Pré-pago Netflix</a> |  
-|-
**Objetivo**| Descreve o processo de um usuário que deseja fazer o pagamento do seu plano do [Netflix](./Léxicos#netflix) por cartão pré-pago.
**Ator(es)**| [Usuário](./Léxicos#usuario), [Netflix.](./Léxicos#netflix)
**Recursos**| Dispositivo que possibilite a utilização da plataforma [web](./Léxicos#web) ou [mobile](./Léxicos#mobile)<br/>Um cartão pré-pago [Netflix.](./Léxicos#netflix)
**Pré-condições**| Dispositivo conectado na internet e aberto em uma [conta Netflix](./Léxicos#conta)
**Pós-condições**| [Usuário](./Léxicos#usuario) efetua o pagamento por cartão pré-pago.
**Episódios**| [Usuário](./Léxicos#usuario) cria uma [conta](./Léxicos#conta) no [Netflix](./Léxicos#netflix) <br> [Usuário](./Léxicos#usuario) escolhe o plano<br> [Usuário](./Léxicos#usuario) seleciona a opção de pagamento com cartão pré-pago<br/> [Usuário](./Léxicos#usuario) insere o código do cartão pré-pago<br/> [Usuário](./Léxicos#usuario) clica em "Iniciar assinatura" <br/> 
---