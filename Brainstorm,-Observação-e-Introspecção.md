### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|05/09/2018|   0.1    |  Criação do documento |  Guilherme Aguiar  |
|09/09/2018|   0.2    |  Adicionando observação e introspecção e priorização MoSCoW |  Guilherme Siqueira|
|09/09/2018|   0.3    | Adicionando requisitos e tirando requisitos repetidos | Guilherme Deusdará|
|13/09/2018|   0.4    |  Padronizando requisitos elicitados e melhorando IDs |  Guilherme Siqueira|
|14/09/2018|   0.5    | Adicionando requisitos | Djorkaeff Alexandre |

# Sumário
----------------
 1. [Introdução](#1)
    * 1.1 [Finalidade](#1_1)
    * 1.2 [Escopo](#1_2)
    * 1.3 [Visão Geral](#1_3)
2. [Técnicas](#2)
    * 2.1 [Brainstorm](#2_1)
3. [Requisitos](#3)

## 1. <a name="1"> Introdução</a>

### 1.1 <a name="1_1">Finalidade</a>
 <p align = "justify">Este documento possui como finalidade uma visão geral abrangente à elicitação de requisitos sobre a plataforma de streaming de vídeos Netflix. </p>

### 1.2 <a name="1_2">Escopo</a>
 <p align = "justify">Usando um processo quase que de engenharia reversa, elicitou-se os requisitos da plataforma como se fosse desenvolvida do início. As técnicas utilizadas para a elaboração deste documento foram <i>brainstorming</i>, observação e introspecção.
 </p>


### 1.3 <a name="1_3">Visão Geral</a>
<p align = "justify">Este documento detalha requisitos que não foram elicitados anteriormente por outras técnicas.</p>

## 2. <a name="2">Técnicas</a>
 <p align = "justify">Analisou-se via observação a plataforma Netflix, visando extrair dados sobre as funcionalidades da plataforma com base na experiência dos usuários. Foi colocado uma pessoa de cada vez - de um total de 4 pessoas -  usando o aplicativo da Netflix (versão web, iOS e Android) e observado as interações feitas por eles dentro da aplicação. Visto isso, elicitou-se alguns requisitos. </p> 
 <p align = "justify">A introspecção foi focada em pessoas com limitações visuais e/ou auditivas. Cada integrante do grupo se imaginou como uma pessoa com tais características, e assim buscou-se maneiras de utilizar a plataforma do melhor modo possível.</p> 
 <p align="justify">Para o <i>brainstorming</i>, os integrantes do grupo se reuniram e discutiram sobre o que foi elicitado.</p>

### 2.1 <a name="2_1">Brainstorm</a>
> <p align="justify">"<b>Brainstorm</b>  é uma atividade desenvolvida para explorar a potencialidade criativa de um indivíduo ou de um grupo - criatividade em equipe - colocando-a a serviço de objetivos pré-determinados. A técnica propõe que o grupo se reúna e utilize a diversidade de pensamentos e experiências para gerar soluções inovadoras, sugerindo qualquer pensamento ou ideia que vier à mente a respeito do tema tratado. Com isso, espera-se reunir o maior número possível de ideias, visões, propostas e possibilidades que levem a um denominador comum e eficaz para solucionar problemas e entraves que impedem um projeto de seguir adiante."</p>
<p align="justify">O tema proposto para a realização do brainstorm escolhido pelo grupo foram possiveis novas funcionalidades para o Netflix, escolhemos organizar nossos pensamentos na forma de um mapa mental.</p>

#### 2.1.1 <a name="2_1_1">Mapa Mental: Novas Funcionalidades</a>
[<img src="https://raw.githubusercontent.com/Requisitos-Netflix/Netflix-2018-2/master/imagens/elicitacao/Brainstorm/brainstorm1.png">](https://raw.githubusercontent.com/Requisitos-Netflix/Netflix-2018-2/master/imagens/elicitacao/Brainstorm/brainstorm1.png)

#### 2.1.2 <a name="2_1_2">Mapa Mental: Netflix Atual</a>
[<img src="https://raw.githubusercontent.com/Requisitos-Netflix/Netflix-2018-2/master/imagens/elicitacao/Brainstorm/brainstorm2.png">](https://raw.githubusercontent.com/Requisitos-Netflix/Netflix-2018-2/master/imagens/elicitacao/Brainstorm/brainstorm2.png)

## <a name="3">3. Requisitos</a>
### 3.1 Funcionais
ID|Requisito
-|-
OBS01|Ter um *player* funcional
OBS02|Selecionar idiomas (áudio e legenda)
OBS03|Pausar/continuar/avançar/voltar reprodução do vídeo
OBS04|Aumentar/Diminuir volume
OBS05|Ter opção para selecionar outros episódios (para seriados)
OBS06|Pular Abertura
OBS07|Reprodução em segundo plano (*tablets* e computadores)
OBS08|Exibir sinopse do vídeo
OBS09|Pesquisar no catálogo
OBS10|Habilitar *fullscreen* no computador e em tablets
BS11|Opção para realizar *download* do vídeo
BS12|Listar filmes e séries
BS13|Separar filmes e séries em categorias
BS14|Criar lista reprodução do usuário
BS15|Sugerir filmes e série para o usuário
BS16|Continuar reprodução do vídeo de onde parou
BS17|Notificar novos filmes/séries para o usuário
BS18|Cadastrar novos usuários
BS19|Efetuar login do usuário
BS20|Criar perfis de usuários
BS21|Gerenciar perfis
BS22|Ter opção de perfil direcionado para crianças
BS23|Ter controle parental
BS24|Enviar informações sobre a conta via e-mail/SMS
BS25|Visualizar histórico de vídeos reproduzidos
BS26|Selecionar qualidade de reprodução do vídeo
BS27|Customizar legendas (tamanho e cor)
BS28|Avaliar filmes/séries/documentários
BS29|Alterar dados de conta
BS30|Cancelar Assinatura
BS31|Editar informações do perfil
BS32|Deslogar todos os dispositivos ativos
BS33|Apagar histórico de filmes assistidos
BS34 |Criar lista de filmes para assistir depois
BS35 |Diversificar a biblioteca de filmes/séries
INT36|Possuir audiodescrição para pessoas com limitações visuais
INT37|Possuir legendas com descrição para pessoas com limitações auditivas


### 3.2 Não Funcionais
ID|Requisito
-|-
OBS38|Transmitir dados rapidamente para boa experiência de streaming
BS39|Ter centro de ajuda
BS40|Efetuar comunicação com bandeiras de cartões de crédito/débito
BS41|Ter termos de Uso
BS42|Efetuar seleção automática da qualidade de streaming baseado na rede
BS43|Armazenar com segurança os dados cadastrais do usuário
BS44|Armazenar com segurança os dados de pagamento do usuário
ENT45|Comprar pacotes de mais de um mês

* OBS: Elicitação por Observação;
* BS: Elicitação por *Brainstorming*;
* INT: Elicitação por Introspecção.
* ENT: Elicitação por Entrevista.