### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|16/10/2018|   0.1    |  Criação do documento |  Guilherme Siqueira|
|16/10/2018|   0.2    |  Adicionando escopo de segurança |  Guilherme Siqueira|
|16/10/2018|   0.3    |  Adicionando SIG de segurança e requisitos elicitados|  Guilherme Siqueira|
|16/10/2018|   0.4    |  Adicionando NFR de qualidade de streaming |  Guilherme Antonio|
|16/10/2018|   0.5    |  Adicionando NFR de organização da página inicial do catálogo |Gabriela Guedes|
|17/10/2018|   0.6    |  Adicionando SIG de qualidade de streaming |  Guilherme Antonio|
|17/10/2018|   0.7    |  Adicionando NFR de Uso contínuo | Bruno Rodrigues Santos |
|17/10/2018|   0.8    |  Adicionando organização da página de catpalogo na tabela | Gabriela Guedes|
|17/10/2018|   0.9    |  Adicionando requisitos encontrados | Gabriela Guedes|
|17/10/2018|   1.0    |  Adicionando NFR satisfação do usuário | Gabriel Carvalho|
|17/10/2018|   1.1    |  Adicionando NFR de usabilidade | Felipe Campos |
|17/10/2018|   1.2    |  Adicionando NFR de escalabilidade | Vitor Leal|
|17/10/2018|   1.3    |  Pequenas correções | Djorkaeff Alexandre|
|24/10/2018|   1.4    |  Pequenas correções | Djorkaeff Alexandre|
|18/11/2018|   1.5    |  NFR satisfação v2 | Gabriel Carvalho |
|19/11/2018|   1.6    |  NFR segurança v2 | Djorkaeff Pereira |
|19/11/2018|   1.7    |  NFR Uso contínuo v2 | Bruno Rodrigues Santos |
|19/11/2018|   1.8    |  Corrigindo versionamento do NFR de segurança | Guilherme Siqueira |
|19/11/2018|   1.9    |  NFR Escalabilidade v2 | Vitor Leal |


# Sumário
----------------
 1. [Introdução](#1)
    * 1.1 [Finalidade](#1_1)
    * 1.2 [Escopo](#1_2)
    * 1.3 [Visão Geral](#1_3)
1. [Metodologia](#2)
2. [*NFR Framework*](#3)
    * 3.1 [Geral](#3_1)
    * 3.2 [Segurança](#3_2)
        * [v1.0](#3.2.1)
        * [v2.0](#3.2.2)
        * [v3.0](#3.2.3)
    * 3.3 [Qualidade de Streaming](#3_3)
    * 3.4 [Organização do catálogo](#3_4)
    * 3.5 [Qualidade do conteúdo](#3_5)
        * [v1.0](#3.5.1)
        * [v2.0](#3.5.2)
    * 3.6 [Uso contínuo da plataforma](#3_6)
        * [V1.0](#3_6)
        * [V2.0](#3_6_v20)
    * 3.7 [Escalabilidade](#3_7)
        * [V1.0](#3_7_1)
        * [V2.0](#3_7_2)
    * 3.8 [Performance App](#3_8)
        * [v1.0](#3.8.1)
        * [v2.0](#3.8.2)
        * [v3.0](#3.8.3)
    * 3.9 [Usabilidade](#3_9)
    * 3.10 [Satisfação do Usuário](#3_10)
        * [V2.0](#3_10_2)
3. [Resultados](#4)
4. [Conclusão](#5)

## 1. <a name="1"> Introdução</a>

### 1.1 <a name="1_1">Finalidade</a>
 <p align = "justify">Este documento possui como finalidade o uso do <i>NFR Framework</i> para foco nos requisitos não funcionais do Netflix.</p>

### 1.2 <a name="1_2">Escopo</a>
 <p align = "justify"> Foi utilizado o <i>NFR Framework</i> junto com o modelo <i>Softgoal Interdependency Graph - SIG</i> para focagem nos requisitos não funcionais do Netflix. </p>

 META GERAL|META|OBSERVAÇÕES
:-:|:-:|:-:|
||Proteger os dados sensíveis|- Criptografar senha;<br>- Proteger dados de cartão de crédito;<br>- Proteger dados de conta bancária cadastrada em débito em conta.|
|**Segurança**|Logar com conta autenticada|- Utilizar e-mail e senha para acesso;<br>- Utilizar número de celular e senha para acesso|
||Verificar autenticidade de pagamento|- Verificar em tempo real os dados dos cartões de créditos junto à central do cartão de crédito;<br>- Verificar validade do cartão pré-pago;<br>- Comunicar com bancos Bradesco, Santander e Caixa para comprovação dos dados bancários.|
|||
||Velocidade rápida de Download de streaming online|- CDN (Content Delivery Network);<br>- Open Connect (Criado pela Netflix).|
|**Qualidade de Streaming**|Boa qualidade de vídeo|- Possibilidade de baixar streaming no dispositivo;<br>- CDN (Content Delivery Network)|
||Boa usabilidade no streaming|- Opções de play/Pause;<br>- Opção de ir para próximo episódio (séries/documentarios);<br>- Opção de ver Episodios e temporadas (Serie/ Documentario);<br>- Escolher idioma/legenda;<br>- Descrição do streaming após algum tempo pausado;<br>- Opção de fullscream<br>- ter thumbnail|
|||
|**Usabilidade**| Uso contínuo da plataforma sem interrupções | Renovação de assinatura automática para que não haja interrupções no uso do serviço. |
|||
|**Qualidade de conteúdo**| Manter o padrão de qualidade de conteúdo | - Diversificar catálogo<br>- Investir em contéudo original<br> - Assimilar feedback do usuário |
|||
||Seleção de títulos relevantes para cada perfil| - Mostrar títulos parcialmente assistidos<br> - Lista de títulos criada pelo usuário <br> - Algorítimo de recomendação baseando-se em títulos já assistidos|
|**Organização do Catálogo**|Facilidade em encontrar novos títulos| - Divisão de títulos por categoria <br> - Barra de pesquisa<br> - Algorítimo de recomendação baseando-se em títulos já assistidos|
||Visualização simples dos títulos, de forma que possa ser mostrado mais de um na mesma página| - Divisão de títulos por categoria <br> - Fácil visualização do nome, descrição, avaliação e faixa etária dos títulos|
|||
|| Tecnologia que ajude no desempenho | - Desenvolvimento em uma tecnologia focada em performance |
|**Desempenho do app**| manter a qualidade de streaming | - Disponibilizar Download para diminuir o processamento durante o streaming;<br >- Carregamento mais rapido; <br > - Boa conexão como servidore;<br >- Grande quantidade de servidores;<br >- Servidores em varias regiões diferentes;<br >
|| Pouca exigência do sistema | - Armazenamento em cache de disco; <br >- Diminuir o custo de processamento do sistema; <br > - Baixa drenagem de bateria do aparelho
|| Redução do uso de memória | - Evitar requisições desnecessárias; <br > - diminuir a resolução de imagens e animações ;
|||
||Diversidade de catálogo nas diferentes regiões| - Utilizar múltiplos bancos de dados|
|**Escalabilidade**|Ferramen|||ta de fácil acesso e disponibilidade| - Utilizar múltiplos bancos de dados <br> - Ajustar idioma padrão de acordo com a localização <br> - Maior confiabilidade|
||Maior confiabilidade| - Desenvolvimento automatizado <br> - Testar cada Funcionalidade|


### 1.3 <a name="1_3">Objetivo</a>
<p align = "justify">O objetivo deste artefato é focar em requisitos não funcionais, pois existe uma dificuldade em elicitar e documentar esses requisitos.</p>

## 2. <a name="2">Metodologia</a>
<p align = "justify">Para modelar os requisitos com <i>NFR Framework</i>, utilizou-se requisitos não-funcionais já elicitados anteriormente. Porém, utilizou-se a aplicação para fins de separação dos requisitos não-funcionais em <b>metas</b>. </p>

## 3. <a name="3"><i>NFR Framework</i></a>
### 3.1 <a name="3_1">Geral<i></i></a>
[![img](https://i.imgur.com/5uIf47q.jpg)](https://i.imgur.com/5uIf47q.jpg)
### 3.2 <a name="3_2"><i>Segurança</i></a>
### <a name="3.2.1"> v1.0
[<img src="https://i.imgur.com/rgsKj4l.png">](https://i.imgur.com/rgsKj4l.png)
### <a name="3.2.2"> v2.0
[<img src="https://raw.githubusercontent.com/Requisitos-Netflix/Netflix-2018-2/master/imagens/segurancaNFR.png">](https://raw.githubusercontent.com/Requisitos-Netflix/Netflix-2018-2/master/imagens/segurancaNFR.png)
### <a name="3.2.3"> v3.0
![img](https://i.imgur.com/apL39Ca.png)

### 3.3 <a name="3_3"><i>Qualidade de Streaming</i></a>
[<img src="https://github.com/Requisitos-Netflix/Netflix-2018-2/blob/master/imagens/Diagrama-NFR-qualidade-streaming.png?raw=true">](https://github.com/Requisitos-Netflix/Netflix-2018-2/blob/master/imagens/Diagrama-NFR-qualidade-streaming.png?raw=true)

### 3.4 <a name="3_4"><i>Organização do Catálogo</i></a>
[![img](https://i.imgur.com/LHTk29G.png)](https://i.imgur.com/LHTk29G.png)

### 3.5 <a name="3_5"><i>Qualidade do Conteúdo</i></a>
### <a name="3.5.1"> v1.0
[<img src="https://i.imgur.com/wMDZTor.png">](https://i.imgur.com/wMDZTor.png)
### <a name="3.5.2"> v2.0
[<img src="https://i.imgur.com/xTKdtGe.png">](https://i.imgur.com/xTKdtGe.png)

### 3.6 <a name="3_6"><i>Uso contínuo da plataforma v1.0</i></a>
[<img src="https://i.imgur.com/XpeDYLq.png">](https://i.imgur.com/XpeDYLq.png)

### 3.6 <a name="3_6_v20"><i>Uso contínuo da plataforma v2.0</i></a>
[<img src="https://i.imgur.com/VrdclXA.png">](https://i.imgur.com/VrdclXA.png)

https://i.imgur.com/A24aaoO.png

### 3.7 <a name="3_7"><i> Escalabilidade </i> </a>

### <a name="3_7_1"> v1.0
[<img src="https://i.imgur.com/vFHR4En.png">](https://i.imgur.com/vFHR4En.png)

### <a name="3_7_2"> v2.0
[<img src="https://i.imgur.com/3LxpEp5.png">](https://i.imgur.com/3LxpEp5.png)

### 3.8 <a name="3_8"><i>Performance app</i></a>

### <a name="3.8.1"> v1.0
[<img src="https://github.com/Requisitos-Netflix/Netflix-2018-2/blob/master/imagens/performanceapp.png?raw=true">](https://github.com/Requisitos-Netflix/Netflix-2018-2/blob/master/imagens/performanceapp.png?raw=true)

### <a name="3.8.2"> v2.0
[<img src="https://github.com/Requisitos-Netflix/Netflix-2018-2/blob/master/nfrimg/NFRunmarked.jpg">](https://github.com/Requisitos-Netflix/Netflix-2018-2/blob/master/nfrimg/NFRunmarked.jpg)


### <a name="3.8.3"> v3.0
[<img src="https://github.com/Requisitos-Netflix/Netflix-2018-2/blob/master/nfrimg/NFR.png">](https://github.com/Requisitos-Netflix/Netflix-2018-2/blob/master/nfrimg/NFR.png)


### 3.9 <a name="3_9"><i>Usabilidade</i></a>
[<img src="https://i.imgur.com/GIMz8GH.jpg">](https://i.imgur.com/GIMz8GH.jpg)

### 3.10 <a name="3_10"><i> Satisfação do Usuário </i> </a>
[<img src="https://i.imgur.com/hPdCVDo.jpg">](https://i.imgur.com/hPdCVDo.jpg)

### <a name="3_10_2"> v2.0
[<img src="https://i.imgur.com/GAeTDni.png">](https://i.imgur.com/GAeTDni.png)

## 4. <a name="4"><i>Resultados</i></a>
<p align = "justify">Com os <i>Softgoal Interdependency Graph - SIG</i> elaborados, foi possível modularizar a aplicação, e de quebra elicitou-se mais alguns requisitos. São eles:
</p>

Requisito|Tipo|
:-:|:-:|
|Utilizar e-mail e senha para acesso|Não Funcional|
|Utilizar celular e senha para acesso|Não Funcional|
|Verificar validade do cartão pré-pago|Não Funcional|
|Comunicar com bancos Bradesco, Santander e Caixa para comprovação dos dados bancários|Não Funcional
|Boa qualidade de vídeo|Não Funcional
|Boa usabilidade no streaming|Não Funcional
|Velocidade rápida de Download de streaming online|Não Funcional
|Ter thumbnail no streaming|Funcional
|Facilidade de encontrar títulos | Não Funcional|
|Seleção de títulos relevantes para cada perfil|Não Funcional|
|Mostrar títulos parcialmente assistidos|Funcional|
|Visualização simplificada dos títulos|Não Funcional|
|Disponibilização da linguagem de cada país|Não Funcional|
|Dispinibilização da aplicação nas plataformas mais populares|Não Funcional|
|Interface de utilização intuitiva|Não Funcional|