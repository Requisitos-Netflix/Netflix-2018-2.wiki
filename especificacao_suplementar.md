|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|18/11/2018|   0.1    |  Criação do documento |  Ezequiel de oliveira|
|18/11/2018|   0.2    |  Correção de formatação |  Felipe Campos|
|18/11/2018|   0.3    |  Sumário |  Ezequiel de oliveira|
|18/11/2018|   0.4    |  Requisito de Usabilidade Sete |  Djorkaeff Pereira|

## Sumário
1. [Introdução](#1)
    * 1.1. [Finalidade](#1.1)
    * 1.2. [Escopo](#1.2)
    * 1.3. [Definições, Acrônimos e Abreviações](#1.3)
    * 1.4. [Referências](#1.4)
2. [Funcionalidade](#2)
3. [Usabilidade](#3)
    * 3.1. [Requisito de Usabilidade Um](#3.1)
    * 3.2. [Requisito de Usabilidade Dois](#3.2)
    * 3.3. [Requisito de Usabilidade Três](#3.3)
    * 3.4. [Requisito de Usabilidade Quatro](#3.4)
    * 3.5. [Requisito de Usabilidade Cinco](#3.5)
    * 3.6. [Requisito de Usabilidade Seis](#3.6)
    * 3.7. [Requisito de Usabilidade Sete](#3.7)
4. [Confiabilidade](#4)
    * 4.1. [Requisito de confiabilidade Um](#4.1)
    * 4.2. [Requisito de confiabilidade Dois](#4.2)
    * 4.3. [Requisito de confiabilidade Três](#4.3)
5. [Desempenho](#5)
6. [Suportabilidade](#6)
7. [Restrições de Design](#7)
8. [Documentação Online do Usuário e Requisitos do Sistema de Ajuda](#8)
9. [Interfaces](#9)
    * 9.1. [Interfaces do Usuário](#9.1)
    * 9.2. [Interfaces de Hardware](#9.2)
    * 9.3. [Interfaces de Software](#9.3)
10. [Observações Legais, de Copyright e Outras](#10)

# <a name="1"> 1. Introdução </a>

 <p align = "justify"> O presente busca identificar requisitos que não são tratados diretamente nas especificações de caso de uso, como requisitos não funcionais, requisitos legais e reguladores, atributos de qualidade, requisitos de compatibilidade e restrições de design entre outros requisitos do Netflix.</p>


# <a name="1.1">  1.1. Finalidade </a>

 <p align="justify">A Especificação Suplementar captura os requisitos de sistema que não são capturados imediatamente nos casos de uso do modelo de casos de uso. Entre os requisitos estão incluídos:
</p>

- Requisitos legais e reguladores, incluindo padrões de aplicativo.
- Atributos de qualidade do sistema a ser criado, incluindo requisitos de usabilidade, confiabilidade, desempenho e suportabilidade.
- Outros requisitos, como sistemas operacionais e ambientes, requisitos de compatibilidade e restrições de design


# <a name="1.2">  1.2. Escopo </a>

<p align="justify">O Netflix é um serviço global de streaming de filmes, séries e documentários, fundado em 1997 como um serviço online de locação de filmes. Atualmente possui mais de 100 milhões de assinantes.
</p>

# <a name="1.3">  1.3. Definições, Acrônimos e Abreviações</a>

- <a href="https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/L%C3%A9xicos">Léxicos</a>
- <a href="https://github.com/Requisitos-Netflix/Netflix-2018-2/wiki/Cen%C3%A1rios">Cénarios</a>

# <a name="1.4">  1.4. Referências</a>

-   https://help.netflix.com/pt.
-   https://devices.netflix.com/.
-   https://ispspeedindex.netflix.com/ 
-   https://www.invisionapp.com/inside-design/inside-design-netflix

# <a name="1.5">  1.5. Visão Geral</a>

<p align="justify">Neste documento, estão listados vários aspectos funcionais e não funcionais do software em questão. Subdivididos em:
</p>

-   Funcionalidades
-   Usabilidade
-   Confiabilidade
-   Desempenho
-   Suportabilidade
-   Restrições de Design
-   Documentação Online do Usuário e Requisitos do Sistema de Ajuda
-   Interfaces

# <a name="2">  2. Funcionalidade</a>

<p align="justify">Os requisitos funcionais são capturados através dos casos de uso definidos.</p>

# <a name="3">  3. Usabilidade </a>

<p align="justify">O sistema deve oferecer ao usuário uma experiência agradável, conseguindo alcançar seu objetivo sem barramentos e dificuldades, com simplicidade de uso, aprendizagem e memorização.</p>

# <a name="3.1">  3.1. Requisito de Usabilidade Um</a>
<p align="justify">O sistema deverá conter a funcionalidade de audiodescrição, para que usuários deficientes visuais possam utilizar a aplicação
</p>

# <a name="3.2">  3.2. Requisito de Usabilidade Dois</a>
<p align="justify">O sistema deverá comportar vários idiomas. Incluindo idioma de áudio e legenda no conteúdo oferecido.
</p>

# <a name="3.3">  3.3. Requisito de Usabilidade Três</a>
<p align="justify">Efetuar seleção automática da qualidade de streaming  baseado na rede</p>

#  <a name="3.4">  3.4. Requisito de Usabilidade Quatro</a>
<p align="justify">O sistema possuirá um sistema de recomendação, capaz de aprender com o usuário suas preferências e assim podendo recomendar possíveis conteúdos de agrado ao usuário
</p>

# <a name="3.5">  3.5. Requisito de Usabilidade Quatro</a>
<p align="justify">Caso haja interrupção no streaming, o sistema deve retomar o conteúdo assistido pelo usuário no momento onde houve a interrupção</p>

# <a name="3.6">  3.6. Requisito de Usabilidade Seis </a>
<p align="justify">Caso o usuário tenha salvo um método de pagamento válido, o sistema deverá fazer a renovação da assinatura automaticamente.</p>

# <a name="3.7">  3.7. Requisito de Usabilidade Sete</a>
<p align="justify">O sistema deverá possuir legendas descritivas, para pessoas com deficiências auditivas</p>

# <a name="4">  4. Confiabilidade</a>
<p align="justify">O sistema deve manter todos os dados pessoais dos usuários seguros. Além disso o sistema deve tentar se manter, ao máximo, sempre disponível.
</p>

# <a name="4.1"> 4.1. Requisito de confiabilidade um</a>
<p align="justify">Somente o próprio usuário terá acesso a suas informações pessoais e de pagamento.
</p>

# <a name="4.2">  4.2. Requisito de confiabilidade dois</a>
<p align="justify">O sistema deve proporcionar um controle parental, para que os pais possam bloquear conteúdos que acharem indevidos para o seus filhos.
</p>

# <a name="4.3">  4.3. Requisitos de confiabilidade tres</a>
<p align="justify">O sistema deve ser o mínimo possível suscetível a falhas, mas não garante que possíveis imprecisões, falhas, erros ou interrupções aconteçam. 
</p>

# <a name="5"> 5. Desempenho</a>

[<img src="https://raw.githubusercontent.com/Requisitos-Netflix/Netflix-2018-2/master/especificacao_suplementar/image3.png">](https://raw.githubusercontent.com/Requisitos-Netflix/Netflix-2018-2/master/especificacao_suplementar/image3.png)

*** ranking mundial de desempenho de isp da netflix

<p align="justify">O <a href="https://ispspeedindex.netflix.com/">Netflix ISP Speed ​​Index</a> é uma medida do desempenho da Netflix no horário nobre em determinados ISPs (provedores de serviços de Internet) em todo o mundo.
O Índice de velocidade de conexão Netflix fornece a média de bits de conteúdo da Netflix transferidos no horário nobre para assinantes da Netflix durante um mês específico. No horário nobre, calcula-se a média de bits de conteúdo da Netflix em megabits por segundo (Mbps) transmitidos por assinantes da Netflix segundo o provedor de Internet. A velocidade é medida em todos os aparelhos compatíveis com conteúdo Netflix, exceto nos poucos aparelhos cuja taxa de bits não pode ser medida com exatidão e streams via redes móveis. 
A velocidade indicada no Índice de velocidade de conexão Netflix não é uma medição do desempenho máximo nem da capacidade máxima de um provedor de Internet.</p>

# <a name="6">  6. Suportabilidade</a>

<p align="justify">O usuário conseguirá utilizar o aplicativo em diversas plataformas, como em dispositivos móveis com os sistemas operacionais Android, IOS e Windows phone. Poderá utilizar também em plataformas computacionais, na versão Web,  Smart TVs,  TVs comuns com o uso do chromecast ou dispositivo similar e em  Video Games (Xbox 360, Playstation 3, Playstation 4 e Xbox One). A suportabilidade é de extrema importância para facilitar e aumentar o uso da aplicação. 
</p>


# <a name="7">  7. Restrições de Design</a>

<p align="justify">O design do sistema deve ser feito de maneira a proporcionar uma fácil usabilidade e fluidez do sistema em diferentes plataformas.</p>

# <a name="8">  8. Documentação Online do Usuário e Requisitos do Sistema de Ajuda</a>

<p align="justify">A aplicação possui uma Central de Ajuda ao usuário disponível em <a href="https://help.netflix.com/pt">https://help.netflix.com/pt</a>.</p>

# <a name="9">  9. Interfaces</a>

# <a name="9.1">  9.1. Interfaces do Usuário</a>

<p align="justify">A interface exposta ao usuário deve ser intuitiva, de forma com que a utilização e a navegação na aplicação seja realizada da forma mais fluída possível, e com fluxos coerentes em qualquer uma das plataformas suportadas.
</p>

# <a name="9.2">  9.2. Interfaces de Hardware</a>

<p align="justify">O hardware deve fornecer acesso à internet e realizar de forma correta a comunicação entre servidor e cliente.
Os hardwares compatíveis são:
</p>

-   Video Games (Playstation 4, Xbox One, etc)
-   Aparelhos de DVD’s 
-   Aparelhos Blue-Ray
-   Smart TV’s
-   Home Theaters
-   Smartphones
-   Tablets
-   Computadores


<p align="justify">A lista completa de hardwares compatíveis pode ser encontada em <a href="https://devices.netflix.com/">https://devices.netflix.com</a>
</p>

# <a name="9.3">  9.3. Interfaces de Software</a>

<p align="justify">As interfaces de software variam de acordo com o hardware utilizado, os mais comuns são:
</p>

<p align="justify">Smartphones :</a>

- Android 2.2 ou superior
- IOS 5.0 ou superior

<p align="justify">Sistemas Windows:</a>

-   Google Chrome até 720p
-   Internet Explorer até 1080p
-   Microsoft Edge até 4K*
-   Mozilla Firefox até 720p
-   Opera até 720p.
-   Aplicativo do Windows até 1080p
-   Aplicativo do Windows 10 até 4K*

<p align="justify">Sistemas de Video Games:</a>

-   Orbis OS (Playstation 4)
-   Xbox OS (Xbox One)

# <a name="9.4">  10. Observações Legais, de Copyright e Outras</a>

<p align="justify">A Netflix precisa formar parcerias com os provedores de conteúdo para licenciar direitos de transmissão de diversas séries de TV e filmes.
Além disso, deve produzir filmes, séries e documentários internamente e adquirir os direitos exclusivos para transmitir diferentes conteúdos, como Orange Is the New Black, Stranger Things, BoJack Horseman, Unbreakable Kimmy Schmidt e muitos outros. Essas produções são chamadas de originais Netflix.
</p>



##### <a href="https://docs.google.com/document/d/16pGWVYbI5PJTLJjwMUjnl8ZeGDbwM9tzyA9Z_PFR0-g/edit#"> Versão Pdf </a>