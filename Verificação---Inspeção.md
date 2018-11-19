## Histórico de Versões

Data|Versão|Descrição|Autor(es)|
-|-|-|-
04/11/2018|0.1|Criação do documento com tópicos 1, 2 e 3|Guilherme Siqueira|
05/11/2018|0.2|Adicionando registro de inspeção dos UC01 até o UC06 e adicionando medição completa do UC01|Guilherme Siqueira|
05/11/2018|0.3|Adicionando registro de inspeção dos UC01 até o UC06 e adicionando medição completa da UC01 a UC06|Djorkaeff Pereira e Guilherme Siqueira|
05/11/2018|0.4|Adicionando registro de inspeção da categoria "Pagamento" |Felipe Campos e Bruno Rodrigues|
18/11/2018|0.5|Adicionando registro de inspeção dos UC14, UC09, UC020, UC021, UC022, UC023|Guilherme Siqueira|
19/11/2018|0.6|Adicionando registro de inspeção dos UC06 até o UC14 e adicionando medição completa da UC06 a UC14|Djorkaeff Pereira e Guilherme Siqueira|

# Sumário
1. [Introdução](#1-introdução)  
1.1. [Propósito](#11-propósito)  
1.2. [Escopo](#12-escopo)  
- [Sumário](#sum%C3%A1rio)
  - [1. Introdução](#1-introdu%C3%A7%C3%A3o)
    - [1.1. Propósito](#11-prop%C3%B3sito)
    - [1.2. Escopo](#12-escopo)
  - [2. Objetivos](#2-objetivos)
  - [3. Metodologia](#3-metodologia)
  - [4. Inspeções de casos de uso](#4-inspe%C3%A7%C3%B5es-de-casos-de-uso)
  - [5. Resultados](#5-resultados)
  - [6. Referência Bibliográfica](#6-refer%C3%AAncia-bibliogr%C3%A1fica)

## 1. Introdução
### 1.1. Propósito
Este documento como propósito apresentar a verificação de artefatos feitos anteriormente e, utilizando a técnica de inspeção, realizar a verificação dos mesmos.

### 1.2. Escopo
Aqui foi realizada a inspeção dos casos de uso, seguindo um questionário a ser respondido com base e cada caso de uso anteriormente elicitado.

## 2. Objetivos
O objetivo deste artefato é verificar se o artefato de casos de uso realmente está de acordo com o esperado do software, para após realizar a validação do mesmo. 

## 3. Metodologia
Para a realização da inspeção, foi necessário criar um questionário a ser respondido por cada pessoa do grupo a fim de verificar se o caso de uso atende ou não o software. As perguntas utilizadas no questionário foram extraídas de um modelo de qualidade para descrição de caso de uso, que pode ser acessado clicando neste [aqui](http://webcache.googleusercontent.com/search?q=cache:RrkPMmaEJzYJ:www.lbd.dcc.ufmg.br/colecoes/sbqs/2008/011.pdf+&cd=1&hl=pt-BR&ct=clnk&gl=br&client=firefox-b-ab):

|Número|Questão|Impacto|
|--|--|--|
1|A descrição de caso de uso é a de um caso de uso representado no diagrama? |Alto
2|A descrição de caso de uso contém nome do caso de uso, nome do ator, fluxo básico e alternativo? (Se não houver um fluxo alternativo definido, considerar se ele está especificado dentro do fluxo básico)|Alto
3|As frases representam um diálogo entre ator e sistema, evidenciando a ação do ator e a resposta do sistema |Médio
4|As frases se utilizam de subtítulos para comunicar as idéias chaves dos fluxos de forma mais clara? |Baixo
5|As frases são construídas em voz ativa? |Baixo
6|As frases utilizam o tempo presente? |Baixo
7|São evitados termos sem quantificação precisa, como “muito”, “pouco”,“adequado”, “claro”, “fácil” “longo”, “curto”, “rápido” “etc”? |Médio
8|São evitados termos que indicam opção, como “possivelmente”,“alternativamente”, “no caso”, “se”, etc, sem especificar um fluxo alternativo? |Médio
9|Os termos passíveis de mais de uma interpretação constam nos léxicos, com clara definição |Alto
10|Uma vez utilizado um termo, ele é mantido para referenciar-se ao mesmo elemento? |Médio
11|São evitados termos que indicam a prematura especificação de interface, tais como“clicar” “botão” etc?  |Baixo
12|As funcionalidades se restringem ao quê o sistema deve fazer e não em como, evitando a definição explícita de código na especificação?  |Médio
13|A descrição evita requisitos de negócio sem ação direta ao sistema? |Médio
14|Há presença de breve descrição ou resumo no início da descrição de caso de uso, que especifique de forma clara o seu propósito? |Baixo
15|O fluxo principal está aparentemente completo, isto é, há inexistência de evidências claras de incompleteza na especificação? |Alto
16|O fluxo alternativo está aparentemente completo, isto é, há inexistência de evidências claras de incompleteza na especificação? |Alto
17|As frases são numeradas para que possibilitem a rastreabilidade? |Médio
18|As frases procuram ser objetivas, evitando redundâncias ou presença de informações evidentemente desnecessárias? |Médio
19|O caso de uso é acompanhado de especificação de requisitos não funcionais separadas do fluxo de eventos do caso de uso ou em documento de especificação suplementar? |Médio
20|O caso de uso é acompanhado de modelo de domínio, mostrando os relacionamentos entre os principais conceitos do sistema, a fim de aumentar a sua compreensibilidade? |Médio

Após a realização deste questionário, foi realizada a medição da inspeção, que é realizada aplicando pesos para cada nível de impacto e calculando a proporção de questões aplicadas na inspeção e a quantidade de questões em que o caso de uso não estava na conformidade especificada. Após essa medição ser realizada, essa proporção é comparada com um percentual anteriormente definido como tolerância. Se a proporção for menor ou igual ao critério de aceitação do caso de uso, o mesmo é aprovado. Caso contrário, o caso de uso é reprovado.

Para realizar o cálculo da medição, deve-se seguir o seguinte procedimento (para esse procedimento, o peso de um impacto alto é 3, de um impacto médio é 2 e de um impacto baixo é 1):
* Para cada impacto deve-se fazer o seguinte procedimento:
1. Determinar o número total de questões que foram utilizadas no questionário em relação ao caso de uso;
2. Determinar o número de não-conformidades encontradas;
3. Multiplicar o **peso do impacto** pelo **total de questões em que foi atribuído este impacto no questionário**, chegando ao **peso total**;
4. Multiplicar o número de **não-conformidades** pelo peso do impacto em questão, chegando ao **peso do impacto**.

* Após fazer isso para cada um dos três impactos (Alto, médio e baixo), deve-se seguir a seguinte fórmula:
**MQ = TotalNC*100/TotalPT**, em quê: 
  *  TotalNC = Somatória do Total do peso das não-confomidades e
  * TotalPT = Somatória do Total do peso das questões aplicadas

## 4. Inspeções de casos de uso
* [Gerenciar conta e perfil](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/Inspe%C3%A7%C3%A3o-Gerenciar-Conta-e-Perfil)
* [Pagamento](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/Inspe%C3%A7%C3%A3o-Pagamento)
* [Downloads](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/Inspecao-Downloads)
* [Reprodução de Vídeo](https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/Inspe%C3%A7%C3%A3o-Reprodu%C3%A7%C3%A3o-de-video)
* [Títulos](./Inspecao-Titulos)


## 5. Resultados


## 6. Referência Bibliográfica
* ZINDEL DEBONI, José Eduardo; GREGOLIN, Rosângela. **Inspeção de Qualidade em Descrições de Casos de Uso: Uma Proposta de Modelo e Artefatos**. 2008. Disponível em: <http://webcache.googleusercontent.com/search?q=cache:RrkPMmaEJzYJ:www.lbd.dcc.ufmg.br/colecoes/sbqs/2008/011.pdf+&cd=1&hl=pt-BR&ct=clnk&gl=br&client=firefox-b-ab>. Acesso em: 04 nov. 2018.  

