### 1. Introdução
Este caso de uso se refere à função de cadastro de usuário por parte do Usuário Administrador

### 2. Atores
* Usuário Administrador – É de responsabilidade do ator efetuar o cadastro de outros usuários administradores

### 3. Pré- condições
* O usuário deverá estar logado no sistema como administrador

### 4. Fluxos do Caso de Uso
#### 4.1. Fluxo Principal
* _FP1.	Iniciar Caso de Uso_: Este caso de uso inicia quando o usuário abre a página de cadastro de usuário após clicar no botão “Cadastrar” localizado na página principal do administrador.
* _FP2.	Preenchimento do formulário_: O usuário informa os seguintes dados obrigatórios: Login, Senha, Confirmação de senha, CPF, Área de Interesse, Nome
* _FP3.	Validação_: O usuário clica no botão “Cadastrar” e o sistema valida os dados informados.
* _FP4.	Permissões_: O sistema deverá atribuir ao usuário recém criado as permissões de usuário administrador.
* _FP4.	Finalizar Caso de Uso_: O sistema exibe a mensagem “Você foi cadastrado com sucesso!” e encaminha o usuário para a página principal e com o login já efetuado;

#### 4.2. Fluxos Alternativos

#### 4.3. Fluxos de Exceção
* _FE1.	(FP3) Campo obrigatório_: Se o usuário deixar em branco algum campo obrigatório, o sistema exibe a mensagem “O campo <nome do campo> é obrigatório. Retorna-se ao FP2.
* _FE2.	(FP3) Usuário existente_: Se, ao validar os dados, o sistema verificar que já existe outro usuário cadastrado com o Login informado pelo usuário, o sistema deve exibir a mensagem “Ops... já existe um usuário com este Login”. Retorna-se ao FP2
* _FE3.	(FP3) Erros técnicos_: Se, ao validar os dados, apresentar algum erro não descrito acima, o sistema deve exibir a mensagem “Ops... não foi possível cadastrar seu usuário. Tente mais uma vez”. Retorna-se ao FP1
* _FE4.	(FP2) Validação de campo_: Se o sistema verificar que a quantidade de caracteres no campo CPF != 11, deverá exibir a mensagem “CPF inválido”.
* _FE5.	(FP2) Validação de campo_: Se o sistema verificar que as senhas informadas nos campos “Senha” e “Confirmação de senha” não forem iguais, deverá exibir a mensagem “As senhas não correspondem”.
### 4. Pós- condições
•	Inclusão dos dados no Banco de Dados


