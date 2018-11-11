Data|Versão|Descrição|Autor
-|-|-|-
09/09|0.1|Início do Documento | Guilherme Siqueira
09/09|0.2|Priorização de reprodução do vídeo, catálogo e conta| Guilherme Siqueira
09/09|0.3|Adicionando novos requisitos e novas priorizações| Vitor Leal
13/09|0.4|Formatando IDs e nome dos requisitos elicitados| Guilherme Siqueira
14/09|0.4|Adicionando novos requisitos| Djorkaeff Alexandre

# Sumário
----------------
 1. [Introdução](#1)
    * 1.1 [Finalidade](#1_1)
    * 1.2 [Escopo](#1_2)
    * 1.3 [Visão Geral](#1_3)
2. [Técnica](#2)
3. [Requisitos](#3)
    * 3.1 [MoSCoW](#3_1)

## 1. <a name="1">Introdução</a>

### 1.1 <a name="1_1">Finalidade</a>
 <p align = "justify">Realizar a priorização de requisitos elicitados utilizando técnicas já utilizadas pela equipe para elaboração dos requisitos. </p>

### <a name="1_2">1.2 Escopo</a>
 <p align = "justify">Priorização das funcionalidades da plataforma separada por rótulos de maior importância para menor importância ("<i>must</i>", "<i>should</i>", "<i>could</i>" e "<i>would</i>").
 </p>

### 1.3 <a name="1_3">Visão Geral</a>
<p align = "justify">Este documento detalha requisitos que foram elicitados anteriormente por outras técnicas, assim, podendo realizar a priorização.</p>

## 2. <a name="2">Técnica</a>
 <p align = "justify">Com base na observação da plataforma, <i>brainstorming</i> com os integrantes do grupo, introspecção utilizando a plataforma e artefatos como questionários, dividiu-se em módulos do sistema, para facilitar a priorização dos requisitos elicitados.  </p>

## 3. <a name="3">Requisitos</a>
### 3.1 <a name="3_1">MoSCoW</a>
* Reprodução do Vídeo

ID|Requisito|Tipo|*Must*|*Should*|*Could*|*Would*
:-:|:-:|:-:|:-:|:-:|:-:|:-:
OBS01|Ter um *player* funcional|Funcional|x||||
OBS02|Selecionar idiomas (áudio e legenda)|Funcional|x||||
OBS03|Pausar/continuar/avançar/voltar reprodução do vídeo|Funcional|x||||
OBS04|Aumentar/Diminuir volume|Funcional|x||||
OBS05|Ter opção para selecionar outros episódios (para seriados)|Funcional||x|||
OBS06|Pular Abertura|Funcional|x||||
OBS07|Reprodução em segundo plano (*tablets* e computadores)|Funcional||||x|
OBS10|Habilitar fullscreen no computador e em tablets|||x||
BS11|Opção para realizar *download* do vídeo|Funcional||||x|
INT34|Possuir audiodescrição para pessoas com limitações visuais|Funcional|||x||
INT35|Possuir legendas com descrição para pessoas com limitações auditivas|Funcional|||x||
OBS36|Transmitir dados rapidamente para boa experiência de streaming|Não Funcional|x||||
BS40|Efetuar seleção automática da qualidade de streaming baseado na rede |Não Funcional| |x|||



* Catálogo

ID|Requisito|Tipo|*Must*|*Should*|*Could*|*Would*
:-:|:-:|:-:|:-:|:-:|:-:|:-:
BS12|Listar filmes e séries|Funcional|x||||
BS13|Separar filmes e séries em categorias|Funcional||x|||
BS14|Criar lista reprodução do usuário|Funcional||x|||
BS15|Sugerir filmes e série para o usuário|Funcional||||x|
BS16|Continuar reprodução do vídeo de onde parou|Funcional||x|||
OBS08|Exibir sinopse do vídeo|Funcional|x||||
OBS09|Pesquisar no catálogo|Funcional||x|||
BS17|Notificar novos filmes/séries para o usuário||||x|
BS28|Avaliar filmes/séries/documentários |Funcional||x|||
BS34 |Criar lista de filmes para assistir depois |Funcional|||x||
BS35 |Diversificar a biblioteca de filmes/séries |Não Funcional|x||||

* Conta

ID|Requisito|Tipo|*Must*|*Should*|*Could*|*Would*
:-:|:-:|:-:|:-:|:-:|:-:|:-:
BS18|Cadastrar novos usuários|Funcional|x||||
BS19|Efetuar login do usuário|Funcional|x||||
BS23|Ter controle parental|Funcional||x|||
BS24|Enviar informações sobre a conta via e-mail/SMS|Funcional||||x|
BS25|Visualizar histórico de vídeos reproduzidos|Funcional||||x|
BS26|Selecionar qualidade de reprodução do vídeo|Funcional|x||||
BS27|Customizar legendas (tamanho e cor)|Funcional||||x|
BS37|Ter centro de ajuda|Não Funcional||x|||
BS38|Efetuar comunicação com bandeiras de cartões de crédito/débito|Funcional|x|||
BS39|Ter termos de Uso|Não Funcional|x||||
BS32|Deslogar todos os dispositivos ativos | Funcional ||x|||
BS33|Apagar histórico de títulos assistidos | Funcional |||x||
BS41|Armazenar com segurança os dados cadastrais do usuário | Não Funcional |x||||
BS42|Armazenar com segurança os dados de pagamento do usuário | Não Funcional |x||||

* CONFIGURAÇÕES

ID|Requisito|Tipo|*Must*|*Should*|*Could*|*Would*
:-:|:-:|:-:|:-:|:-:|:-:|:-:
BS29|Alterar dados de conta  |Funcional|x||| |
BS30|Cancelar Assinatura  |Funcional|x||||

* GERENCIAMENTO DE PERFIS


ID|Requisito|Tipo|*Must*|*Should*|*Could*|*Would*
:-:|:-:|:-:|:-:|:-:|:-:|:-:
BS21|Gerenciar perfis|Funcional||x|||
BS20|Criar perfis de usuários|Funcional||x||
BS31|Editar informações do perfil | Funcional |x||||
BS22|Ter opção de perfil direcionado para crianças|Funcional|||x||

* PAGAMENTOS


ID|Requisito|Tipo|*Must*|*Should*|*Could*|*Would*
:-:|:-:|:-:|:-:|:-:|:-:|:-:
ENT45|Comprar pacotes de mais de um mês|Não Funcional|||x||

* OBS: Elicitação por Observação;
* BS: Elicitação por *Brainstorming*;
* INT: Elicitação por Introspecção.
* ENT: Elicitação por Entrevista.