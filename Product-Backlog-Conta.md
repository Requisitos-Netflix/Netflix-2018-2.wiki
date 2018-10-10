# Product Backlog: Gerenciar Conta e Perfil


[<img src="https://i.imgur.com/BRNFgSp.png">](https://i.imgur.com/BRNFgSp.png)



## Gerenciar Conta e Perfil
----------------
1. [Conta](#1)
   * US16 [Cadastrar novos usuários](#1_1)
   * US17 [Efetuar login do usuário](#1_2)
   * US18 [Ter controle parental](#1_3)
   * US19 [Deslogar todos os dispositivos ativos](#1_4)
2. [Configurações](#2)
   * US20 [Alterar dados de conta](#2_1)
   * US21 [Cancelar assinatura](#2_2)
3. [Perfis](#3)
   * US22 [Gerenciar perfis](#3_1)
   * US23 [Criar perfis de usuários](#3_2)
   * US24 [Editar informações do perfil](#3_3)


---

# <a name="1">Conta</a>

## US16 <a name="1_1">  Cadastrar novos usuários</a>
- [ ] A funcionalidade deve exibir os campos de telefone ou email assim como um botão que permite ao usuário avançar caso tenha inserido dados válidos.<br/>
- [ ] A funcionalidade deve exibir mensagem de erro, caso o usuário insira dados incorretos.<br/>
- [ ] A funcionalidade deve exibir caso o usuário avance no cadastro na aplicação os campos de Email e Senha assim como um botão de avançar caso o usuário tenha inserido dados válidos.<br/>
- [ ] A funcionalidade deve exibir a opção de adicionar avatar do perfil assim como a opção alterar as opções de perfil.<br/>
- [ ] A funcionalidade deve exibir a opção de salvar informações de login para que o usuário tenha comodidade de não ter que ficar se logando a cada vez que desejar navegar pela aplicação.<br/>
- [ ] A funcionalidade deve direcionar o usuário para a tela de selecionar perfil da aplicação.<br/>

---

## US17 <a name="1_2">  Efetuar login do usuário</a>
- [ ] A funcionalidade deve exibir os campos de email ou número de telefone e o campo senha para inserção de dados.<br/>
- [ ] A funcionalidade deve apresentar opção do usuário se logar a partir de uma conta vinculada ao Facebook.<br/>
- [ ] A funcionalidade deve exibir mensagem de erro, caso o usuário insira dados incorretos.<br/>
- [ ] A funcionalidade deve indicar o campo a ser corrigido pelo usuário no momento da tentativa de login.<br/>
- [ ] A funcionalidade deve direcionar o usuário para a tela de seleção de perfil da aplicação.<br/>

---

## US18 <a name="1_3">  Ter controle parental</a>
- [ ] A funcionalidade deve ser acessada a partir do menu de configurações.
- [ ] A funcionalidade deve demandar a senha da conta para ser acessada.
- [ ] A funcionalidade deve permitir a criação de um PIN para restringir acesso a filmes e séries específicos.
- [ ] A funcionalidade deve possibilitar a restrição por PIN de acordo com a classificação etária da série.
- [ ] A funcionalidade deve possibilitar a restrição por PIN de títulos específicos.

---

## US19 <a name="1_4">  Deslogar todos os dispositivos ativos</a>
- [ ] A funcionalidade só deve estar presente no Netflix em computadores.
- [ ] A funcionalidade deve ser acessada a partir do menu de configurações.
- [ ] A funcionalidade deve exigir uma confirmação da ação após o clique.
- [ ] A funcionalidade deve interromper o acesso ao aplicativo de todos os aparelhos logados.

---

# <a name="2">Configurações </a>
## US20 <a name="2_1">  Alterar dados de conta</a>
- [ ] A funcionalidade deve ser acessada a partir do menu de configurações.
- [ ] A funcionalidade deve permitir a troca de e-mail, senha, telefone cadastrado, plano e dados bancários.
- [ ] A funcionalidade deve permitir alternação entre cartões pré-pagos e cartões de crédito.
- [ ] A fins de segurança, a funcionalidade deve demandar a senha para confirmar as alterações de dados.
---

## US21 <a name="2_2">  Cancelar assinatura</a>
- [ ] A funcionalidade deve ser acessada a partir do menu de configurações.
- [ ] A fins de segurança, a funcionalidade deve demandar a senha para confirmar o cancelamento da assinatura.
- [ ] A funcionalidade deve exibir uma tela perguntando se realmente deseja cancelar a conta.
- [ ] A funcionalidade deve exibir, na tela de confirmação de cancelamento, outros planos de conta para tentar convencer o usuário a não cancelar a conta.
- [ ] A funcionalidade não deve apagar a conta do usuário do banco de dados, mas apenas congelar a conta, para caso o usuário assinar novamente os serviços, não perderia seus perfis, históricos, favoritos e preferências.
---

# <a name="3">Perfis</a>
## US22 <a name="3_1">  Gerenciar perfis</a>
- [ ] A funcionalidade deve ser exibida na tela inicial, antes da escolha do perfil.
- [ ] A funcionalidade também pode ser acessada a partir do menu de configurações.
- [ ] A funcionalidade também pode ser acessada a partir da navbar da aplicação.
- [ ] A funcionalidade deve permitir selecionar a faixa etária do conteúdo exibido ao perfil.
- [ ] A funcionalidade deve permitir transformar perfil padrão em perfil *kids*.
- [ ] A funcionalidade deve permitir excluir o perfil.
---

## US23 <a name="3_2">  Criar perfis de usuários</a>
- [ ] A funcionalidade deve ser exibida na tela inicial, antes da escolha do perfil.
- [ ] A funcionalidade também pode ser acessada a partir do menu de configurações, no mesmo menu de [gerenciar perfis](#3_1).
- [ ] A funcionalidade deve permitir a criação de no máximo 5 perfis.
- [ ] A funcionalidade deve exibir um ícone para indicar que há possibilidade de criação de perfis novos.
- [ ] Caso não tenha a possibilidade de criar perfis novos, deve-se omitir o ícone.
---

## US24 <a name="1_9">  Editar informações do perfil</a>
- [ ] A funcionalidade deve ser exibida ao clicar em [gerenciar perfil](#3_1) e selecionar um perfil para editar.
- [ ] A funcionalidade deve permitir a troca do nome do perfil.
- [ ] A funcionalidade deve permitir a troca da foto do perfil.
- [ ] A funcionalidade deve permitir a troca do idioma preferêncial do usuário do perfil.
- [ ] A funcionalidade deve permitir selecionar a faixa etária do conteúdo exibido ao perfil.
---