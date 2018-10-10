# Product Backlog: Pagamento


[<img src="https://i.imgur.com/Pl1QrF7.png">](https://i.imgur.com/Pl1QrF7.png)



## Pagamento
----------------
1. [Pagamento](#1)
   * US25 [Efetuar comunicação com bandeiras de cartões de crédito](#1_1)
    * US26 [Efetuar Pagamento com débito em conta](#1_2)
    * US27 [Efetuar Pagamento com cartão pré-pago](#1_3)

---

# <a name="1">Pagamento</a>

## US25 <a name="1_1">  Efetuar comunicação com bandeiras de cartões de crédito</a>
- [ ] A funcionalidade deve se comunicar com as bandeiras de cartão de crédito mais utilizadas.<br/>
- [ ] Ter validação em tempo real com os digitos identificadores relativos às bandeiras ao digitar o número do cartão.<br/>
- [ ] Ter comunicação direta com a central da bandeira para que não haja fraudes, com cartões falsos.<br/>
- [ ] Ter validação de data de expiração do cartão com a data atual já ao preencher o formulário.<br/>
- [ ] Criptografar dados do usuário, pois são sensíveis.<br/>
---

## US26 <a name="1_2">  Efetuar Pagamento com débito em conta</a>
- [ ] A funcionalidade deve se comunicar com os bancos Itaú, HSBC, Bradesco e Santander.<br/>
- [ ] Ter validação de agência e conta ao enviar dados.<br/>
- [ ] Exigir agência, conta com o digito, CPF e nome do correntista.<br/>
- [ ] Criptografar dados do usuário, pois são sensíveis.<br/>
---

## US27 <a name="1_3">  Efetuar Pagamento com cartão pré-pago</a>
- [ ] A funcionalidade deve validar se o código do cartão pré-pago é válido.<br/>
- [ ] A funcionalidade deve verificar se o código do cartão pré-pago digitado já foi utilizado antes.<br/>
- [ ] A funcionalidade deve permitir o uso do cartão pré-pago com saldo, para caso haja alteração no valor da mensalidade ou mudança de plano, seja debitado direto nesse saldo.<br/>
---