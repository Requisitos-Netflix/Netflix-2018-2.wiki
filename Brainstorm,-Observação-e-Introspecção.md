### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|05/09/2018|   0.1    |  Criação do documento |  Guilherme Aguiar  |
|09/09/2018|   0.2    |  Adicionando observação e introspecção e priorização MoSCoW |  Guilherme Siqueira  |
|09/09/2018|   0.3    | Adicionando requisitos e tirando requisitos repetidos | Guilherme Deusdará|

# Sumário
----------------
 1. [Introdução](#1)
    * 1.1 [Finalidade](#1_1)
    * 1.2 [Escopo](#1_2)
    * 1.3 [Referências](#1_3)
    * 1.4 [Visão Geral](#1_4)
2. [Técnicas](#2)
    * 2.1 [Brainstorm](#2_1)
3. [Requisitos](#3)

## 1. <a name="1"> Introdução</a>

### 1.1 <a name="1_1">Finalidade</a>
 <p align = "justify">Este documento possui como finalidade uma visão geral abrangente à elicitação de requisitos sobre a plataforma de streaming de vídeos Netflix. </p>

### 1.2 <a name="1_2">Escopo</a>
 <p align = "justify">Usando um processo quase que de engenharia reversa, elicitou-se os requisitos da plataforma como se fosse desenvolvida do início. As técnicas utilizadas para a elaboração deste documento foram <i>brainstorming</i>, observação e introspecção.
 </p>

### 1.3 <a name="1_3">Referências</a>
 <p align = "justify"> Este documento faz referência aos seguintes links: </p>

### 1.4 <a name="1_4">Visão Geral</a>
<p align = "justify">Este documento detalha requisitos que não foram elicitados anteriormente por outras técnicas.</p>

## 2. <a name="2">Técnicas</a>
 <p align = "justify">Analisou-se via observação a plataforma Netflix, visando extrair dados sobre as funcionalidades da plataforma com base na experiência dos usuários. A introspecção foi dada com cada integrante do grupo utilizando a plataforma, visando entender as propriedades da plataforma. Para o <i>brainstorming</i>, os integrantes do grupo se reuniram e discutiram sobre o que foi elicitado. </p>

### 2.1 <a name="2_1">Brainstorm</a>
> "**Brainstorm**  é uma atividade desenvolvida para explorar a potencialidade criativa de um indivíduo ou de um grupo - criatividade em equipe - colocando-a a serviço de objetivos pré-determinados.
A técnica propõe que o grupo se reúna e utilize a diversidade de pensamentos e experiências para gerar soluções inovadoras, sugerindo qualquer pensamento ou ideia que vier à mente a respeito do tema tratado. Com isso, espera-se reunir o maior número possível de ideias, visões, propostas e possibilidades que levem a um denominador comum e eficaz para solucionar problemas e entraves que impedem um projeto de seguir adiante."

O tema proposto para a realização do brainstorm escolhido pelo grupo foram possiveis novas funcionalidades para o Netflix, escolhemos organizar nossos pensamentos na forma de um mapa mental.

#### Mapa Mental: Novas Funcionalidades
[<img src="https://raw.githubusercontent.com/Requisitos-Netflix/Netflix-2018-2/master/imagens/elicitacao/Brainstorm/brainstorm1.png">](https://raw.githubusercontent.com/Requisitos-Netflix/Netflix-2018-2/master/imagens/elicitacao/Brainstorm/brainstorm1.png)

#### Mapa Mental: Netflix Atual
[<img src="https://raw.githubusercontent.com/Requisitos-Netflix/Netflix-2018-2/master/imagens/elicitacao/Brainstorm/brainstorm2.png">](https://raw.githubusercontent.com/Requisitos-Netflix/Netflix-2018-2/master/imagens/elicitacao/Brainstorm/brainstorm2.png)

## <a name="3">3. Requisitos</a>
### 3.1 Funcionais
ID|Requisito
-|-
01|*Player* funcional
02|Seleção de idiomas (áudio e legenda)
03|Pausar/continuar/avançar/voltar reprodução do vídeo
04|Aumentar/Diminuir volume
05|Opção para selecionar outros episódios (para seriados)
06|Pular Abertura
07|Reprodução em segundo plano (*tablets* e computadores)
08|Opção para realizar *download* do vídeo
09|Listagem de filmes e séries
10|Separação de filmes e séries em categorias
11|Lista reprodução do usuário
12|Sugestões de filmes e série para o usuário
13|Continuar reprodução do vídeo de onde parou
14|Sinopse do vídeo
15|Pesquisar no catálogo
16|Notificação de novos filmes/séries para o usuário
17|Cadastro de novos usuários
18|Usuário efetuar login
19|Criação de perfis de usuários
20|Gerenciamento de perfis
21|Opção de perfil direcionado para crianças
22|Controle Parental
23|Informações sobre a conta via e-mail/SMS
24|Visualizar histórico de vídeos reproduzidos
25|Selecionar qualidade de reprodução do vídeo
26|Customização de legendas
27|Audiodescrição
28|Avaliação de filmes/séries/documentários
29|Alterar dados de conta
30|Cancelar Assinatura
31|Editar informações do perfil
32|Deslogar todos os dispositivos ativos
33|Habilitar Fullscreen
34|Apagar histórico de filmes assistidos



### 3.2 Não Funcionais
ID|Requisito
-|-
35|Transmissão de dados rápida para boa experiência de streaming
36|Centro de ajuda
37|Comunicação com bandeiras de cartões de crédito/débito
38|Termos de Uso
39|Seleção automática da qualidade de streaming baseado na rede
40|Segurança dos dados cadastrais
41|Segurança dos dados de pagamento
