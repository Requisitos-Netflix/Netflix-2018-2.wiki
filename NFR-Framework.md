### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|16/09/2018|   0.1    |  Criação do documento |  Guilherme Siqueira|
|16/09/2018|   0.2    |  Adicionando escopo de segurança |  Guilherme Siqueira|
|16/09/2018|   0.3    |  Adicionando SIG de segurança e requisitos elicitados|  Guilherme Siqueira|
|16/09/2018|   0.4    |  Adicionando NFR de qualidade de streaming |  Guilherme Antonio|
|16/09/2018|  0.5   | Adicionando NFR de organização da página inicial do catálogo |Gabriela Guedes|

# Sumário
----------------
 1. [Introdução](#1)
    * 1.1 [Finalidade](#1_1)
    * 1.2 [Escopo](#1_2)
    * 1.3 [Visão Geral](#1_3)
2. [Metodologia](#2)
3. [*NFR Framework*](#3)
    * 3.1 [Geral](#3_1)
    * 3.2 [Segurança](#3_2)
    * 3.3 [Qualidade de Streaming](#3_3)
    * 3.4 [Organização do catálogo](#3_4)
    * 3.5 [Qualidade do conteúdo](#3_5)
4. [Resultados](#4)
5. [Conclusão](#5)

## 1. <a name="1"> Introdução</a>

### 1.1 <a name="1_1">Finalidade</a>
 <p align = "justify">Este documento possui como finalidade o uso do <i>NFR Framework</i> para foco nos requisitos não funcionais do Netflix.</p>

### 1.2 <a name="1_2">Escopo</a>
 <p align = "justify"> Foi utilizado o <i>NFR Framework</i> junto com o modelo <i>Softgoal Interdependency Graph - SIG</i> para focagem nos requisitos não funcionais do Netflix. </p>

 META GERAL|META|OBSERVAÇÕES
:-:|:-:|:-:|
||Proteção de dados sensíveis|- Criptografar senha;<br>- Proteger dados de cartão de crédito;<br>- Proteger dados de conta bancária cadastrada em débito em conta.|
|**Segurança**|Autenticação do Usuário|- Utilizar e-mail e senha para acesso;<br>- Utilizar número de celular e senha para acesso|
||Verificação da autenticidade da forma de pagamento|- Verificar em tempo real os dados dos cartões de créditos junto à central do cartão de crédito;<br>- Verificar validade do cartão pré-pago;<br>- Comunicar com bancos Bradesco, Santander e Caixa para comprovação dos dados bancários.|


### 1.3 <a name="1_3">Objetivo</a>
<p align = "justify">O objetivo deste artefato é focar em requisitos não funcionais, pois existe uma dificuldade em elicitar e documentar esses requisitos.</p>

## 2. <a name="2">Metodologia</a>
<p align = "justify">Para modelar os requisitos com <i>NFR Framework</i>, utilizou-se requisitos não-funcionais já elicitados anteriormente. Porém, utilizou-se a aplicação para fins de separação dos requisitos não-funcionais em <b>metas</b>. </p>

## 3. <a name="3"><i>NFR Framework</i></a>
### 3.1 <a name="3_1"><i>Geral</i></a>

### 3.2 <a name="3_2"><i>Segurança</i></a>
[<img src="https://i.imgur.com/XUEMS1u.png">](https://i.imgur.com/XUEMS1u.png)

### 3.3 <a name="3_3"><i>Qualidade de Streaming</i></a>
[<img src="https://github.com/Requisitos-Netflix/Netflix-2018-2/blob/master/imagens/Diagrama-NFR-qualidade-streaming.png?raw=true">](https://github.com/Requisitos-Netflix/Netflix-2018-2/blob/master/imagens/Diagrama-NFR-qualidade-streaming.png?raw=true)

### 3.4 <a name="3_4"><i>Organização do Catálogo</i></a>
![img](https://i.imgur.com/LHTk29G.png)

## 3.5 <a name="3_5"><i>Qualidade do Conteúdo</i></a>
[<img src="https://i.imgur.com/wMDZTor.png">](https://i.imgur.com/wMDZTor.png)
## 4. <a name="4"><i>Resultados</i></a>
<p align = "justify">Com os <i>Softgoal Interdependency Graph - SIG</i> elaborados, foi possível modularizar a aplicação, e de quebra elicitou-se mais alguns requisitos. São eles:
</p>

Requisito|Tipo|
:-:|:-:|
|Utilizar e-mail e senha para acesso|Não Funcional|
|Utilizar celular e senha para acesso|Não Funcional|
|Verificar validade do cartão pré-pago|Não Funcional|
|Comunicar com bancos Bradesco, Santander e Caixa para comprovação dos dados bancários|Não Funcional
