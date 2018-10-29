## Histórico de Versões

Data|Versão|Descrição|Autor(es)|
-|-|-|-
26/10/2018|0.1|Criação do documento|Guilherme Aguiar|
28/10/2018|0.2| Adicionando iStar de Catálogo |Gabriela Guedes|
29/10/2018|0.3| Adicionando iStar de Pagamento |Gabriel Carvalho|
29/10/2018|0.4| Adicionando SD de perfil e SR do ator usuário ao iStar de Perfil |Guilherme Siqueira|
29/10/2018|0.5| Adicionando SR do ator Netflix ao iStar de Perfil |Djorkaeff Pereira|

# Sumário
1. [Introdução](#1-introdução)  
1.1. [Propósito](#11-propósito)  
1.2. [Escopo](#12-escopo)  
2. [Objetivos](#2-objetivos)  
3. [Metodologia](#3-metodologia)  
4. [iStar](#4-istar)  
5. [Resultados](#5-resultados)  
6. [Conclusão](#6-conclusão)  

## 1. Introdução
### 1.1. Propósito
O presente documento tem a finalidade de apresentar o iStar, framework conceitual orientado às propriedades intencionais de envolvidos, aplicado ao Netflix e aos requisitos ligados a ele.

### 1.2. Escopo
Aqui são indicadas as dependências entre os atores comuns do Netflix, em determinados cenários, asssim como as metas, metas-flexíveis, atividades e recursos de tais atores. Cada cenário modelado possui um SD (Strategic Dependency Model) e cada ator, que faz parte do ambiente da aplicação, presente nele possui um SR (Strategic Rationale Model).

## 2. Objetivos
O objetivo na realização deste modelo é a identificação das dependências existentes entre os diferentes atores que atuam no sistema e também das metas, metas-flexíveis e recursos ligados a cada um desses atores, de forma a evidenciar a sua forma de atuação em cada um dos cenários estudados.

## 3. Metodologia
Para fazer os modelos SD e SR aqui presentes, foram utilizados artefatos produzidos anteriormente pela equipe, como Backlog do produto e NFR. Além disso, utilizamos uma planilha para dividir os artefatos que seriam modelados e mapear, inicialmente, as metas, metas-flexíveis, tarefas, recursos necessários e dependências entre atores.
![https://i.imgur.com/4ffZFgA.png](https://i.imgur.com/4ffZFgA.png)
![https://i.imgur.com/Qgj22BK.png](https://i.imgur.com/Qgj22BK.png)


## 4. iStar
* [Conta](./iStar_Conta)
* [Perfil](./iStar_Perfil)
* [Catalogo](./iStar_Catalogo)
* [Reprodução](./iStar_Reproducao)
* [Pagamento](./iStar_Pagamento)



## 5. Resultados
Os resultados encontrados com o framework iStar foram 5 SD (Strategic Dependency Model) e o 12 SR (Strategic Rationale Model), buscando representar as funcionalidades principais do Netflix.

## 6. Conclusões
O framework iStar foi de extrema importância para a identificação de metas e tarefas juntos, visto que o NFR não é tão abrangente quanto o iStar.
