### Histórico de Revisões

|   Data   |  Versão  |        Descrição       |          Autor(es)          |
|:--------:|:--------:|:----------------------:|:---------------------------:|
|15/09/2018|   0.1    |  Criação do documento |  Vitor Leal|
|15/09/2018|   0.1    |  Adição do caso de uso Renovar Assinatura | Bruno Rodrigues |

# Sumário
----------------
1. [Introdução](#1)
 - 1.1 [Finalidade](#1_1)
 - 1.2 [Escopo](#1_2)
2. [Casos de Uso](#2)
- UC26 - [Renovar assinatura](#renovaras)



**Título**| <a name='renovaras'>Renovar assinatura</a> |  
-|-
**Descrição**| Esta funcionalidade é responsável por permitir o usuário renovar sua assinatura
**Ator(es)**| [Usuário.](./Léxicos#usuario)
**Pré-condições**| Usuário deve estar logado na aplicação<br/> Usuário deve estar conectado à internet<br/> Usuário deve estar em seu perfil<br/> Usuário deve possuir meio de pagamento válido
**Pós-condições**| Usuário poderá continuar utilizando o serviço |
**Fluxo Principal**| <b>[FP026]Este fluxo se inicia quando o usuário deseja renovar a assinatura do serviço:</b> <br/>1. Usuário deve acessar a sessão de pagamento<br/>2. Usuário deve informar um método de pagamento válido<b>[FE026]</b><br/>3. O método de pagamento será salvo<b>[FA026]</b><br/>4. A Assinatura é realizada automaticamente em um tempo definido  <b>[FA026]</b> 
**Fluxo Alternativo**| <b>[FA026]</b> <br/> Caso o método de pagamento não seja salvo, os passos 1 e 2 do fluxo principal deverão ser feitos periodicamente
**Fluxo de exceção**| <b>[FE026]</b> <br/> Caso o método de pagamento seja inválido, a renovação não poderá ser efetuada
---