Data|Versão|Descrição|Autor
-|-|-|-
09/09|0.1|Início do Documento | Guilherme Siqueira
09/09|0.2|Priorização de reprodução do vídeo, catálogo e conta| Guilherme Siqueira
09/09|0.3|Adicionando novos requisitos e novas priorizações| Vitor Leal

# Sumário
----------------
 1. [Introdução](#1)
    * 1.1 [Finalidade](#1_1)
    * 1.2 [Escopo](#1_2)
    * 1.3 [Referências](#1_3)
    * 1.4 [Visão Geral](#1_4)
2. [Técnica](#2)
3. [Requisitos](#3)
    * 3.1 [MoSCoW](#3_1)

## 1. <a name="1">Introdução</a>

### 1.1 <a name="1_1">Finalidade</a>
 <p align = "justify">Realizar a priorização de requisitos elicitados utilizando técnicas já utilizadas pela equipe para elaboração dos requisitos. </p>

### <a name="1_2">1.2 Escopo</a>
 <p align = "justify">Priorização das funcionalidades da plataforma separada por rótulos de maior importância para menor importância ("<i>must</i>", "<i>should</i>", "<i>could</i>" e "<i>would</i>").
 </p>

### 1.3 <a name="1_3">Referências</a>
 <p align = "justify"> Este documento faz referência aos seguintes links: </p>

### 1.4 <a name="1_4">Visão Geral</a>
<p align = "justify">Este documento detalha requisitos que foram elicitados anteriormente por outras técnicas, assim, podendo realizar a priorização.</p>

## 2. <a name="2">Técnica</a>
 <p align = "justify">Com base na observação da plataforma, <i>brainstorming</i> com os integrantes do grupo, introspecção utilizando a plataforma e artefatos como questionários, dividiu-se em módulos do sistema, para facilitar a priorização dos requisitos elicitados.  </p>

## 3. <a name="3">Requisitos</a>
### 3.1 <a name="3_1">MoSCoW</a>
* Reprodução do Vídeo

ID|Requisito|Tipo|*Must*|*Should*|*Could*|*Would*
:-:|:-:|:-:|:-:|:-:|:-:|:-:
01|*Player* funcional|Funcional|x||||
02|Seleção de idiomas (áudio e legenda)|Funcional|x||||
03|Pausar/continuar/avançar/voltar reprodução do vídeo|Funcional|x||||
04|Aumentar/Diminuir volume|Funcional|x||||
05|Opção para selecionar outros episódios (para seriados)|Funcional||x|||
06|Aumentar/Diminuir volume|Funcional|x||||
07|Reprodução em segundo plano (*tablets* e computadores)|Funcional||||x|
08|Opção para realizar *download* do vídeo|Funcional||||x|
09|Audiodescrição|Funcional|||x||
10|Transmissão de dados rápida para boa experiência de streaming|Não Funcional|x||||
11|Seleção automática da qualidade de streaming baseado na rede |Não Funcional| |x|||
12|Transmissão dos vídeos em boa qualidade de imagem e áudio |Não Funcional|  | x|||


* Catálogo

ID|Requisito|Tipo|*Must*|*Should*|*Could*|*Would*
:-:|:-:|:-:|:-:|:-:|:-:|:-:
01|Listagem de filmes e séries|Funcional|x||||
02|Separação de filmes e séries em categorias|Funcional||x|||
03|Lista reprodução do usuário|Funcional||x|||
04|Sugestões de filmes e série para o usuário|Funcional||||x|
05|Continuar reprodução do vídeo de onde parou|Funcional||x|||
06|Sinopse do vídeo|Funcional|x||||
07|Pesquisar no catálogo|Funcional||x|||
08|Notificação de novos filmes/séries para o usuário|Funcional||||x|
09| Opção para realizar download do vídeo |Funcional||x|||
10 |Continuar reprodução do vídeo de onde parou |Funcional|x||||
11 |Avaliação de filmes/séries/documentários |Funcional||x|||
12 |Lista de filmes para assistir depois |Funcional|||x||
13 |Diversificar a biblioteca de filmes/séries |Não Funcional|x||||

* Conta

ID|Requisito|Tipo|*Must*|*Should*|*Could*|*Would*
:-:|:-:|:-:|:-:|:-:|:-:|:-:
01|Cadastro de novos usuários|Funcional|x||||
02|Usuário efetuar login|Funcional|x||||
03|Criação de perfis de usuários|Funcional||x||
04|Gerenciamento de perfis|Funcional||x|||
05|Opção de perfil direcionado para crianças|Funcional|||x||
06|Controle Parental|Funcional||x|||
07|Informações sobre a conta via e-mail/SMS|Funcional||||x|
08|Visualizar histórico de vídeos reproduzidos|Funcional||||x|
09|Selecionar qualidade de reprodução do vídeo|Funcional|x||||
10|Customização de legendas|Funcional||||x|
11|Centro de ajuda|Não Funcional||x|||
12|Comunicação com bandeiras de cartões de crédito/débito|Não Funcional|x||||
13|Termos de Uso|Não Funcional|x||||
14| Apagar histórico de filmes assistidos | Funcional |||x||
15| Deslogar todos os dispositivos ativos | Funcional ||x|||
16| Segurança dos dados cadastrais | Não Funcional |x||||
17| Segurança dos dados de pagamento | Não Funcional |x||||
18| Termos de Uso |Não Funcional |x||||

* CONFIGURAÇÕES

ID|Requisito|Tipo|*Must*|*Should*|*Could*|*Would*
:-:|:-:|:-:|:-:|:-:|:-:|:-:
1| Controle Parental  |Funcional||x|||  
2| Visualizar histórico de vídeos reproduzidos  |Funcional||x|||
3| Customização de legendas  |Funcional|||x| |
4| Informações sobre a conta via e-mail/SMS  |Funcional|||x||
5| Alterar dados de conta  |Funcional|x||| |
6| Cancelar Assinatura  |Funcional|x||||
7| Selecionar qualidade de reprodução do vídeo  |Funcional|x||||
8| Centro de ajuda e suporte | Não Funcional |x||||

* GERENCIAMENTO DE PERFIS


ID|Requisito|Tipo|*Must*|*Should*|*Could*|*Would*
:-:|:-:|:-:|:-:|:-:|:-:|:-:
01| Gerenciamento de perfis | Funcional ||x|||
02| Criação de perfis de usuários | Funcional ||x|||
03| Editar informações do perfil | Funcional |x||||
04| Opção de perfil direcionado para crianças | Funcional |||x||
