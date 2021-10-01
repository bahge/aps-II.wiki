### 1. Introdução
Este caso de uso se refere à função de recuperação de senha;

### 2. Atores
* Qualquer ator

### 3. Pré- condições
* O usuário, após não se lembrar da senha cadastrada, deverá clicar na opção "Esqueci a senha"

### 4. Fluxos do Caso de Uso
#### 4.1. Fluxo Principal
* FP1.	Este caso de uso inicia quando o usuário que esqueceu a senha clica no link “Esqueci a senha” na página Login;
* FP2.	O sistema deverá exibir uma página com os campos obrigatórios: Login e CPF;
* FP3.	O usuário deverá preencher os campos solicitados e clicar no botão “Enviar e-mail”
* FP4.	O sistema deverá validar se os dados inseridos existem no banco de dados;
* FP5.	O sistema deverá enviar um e-mail com um link (acessível apenas uma vez) da página de recuperação de senha;
* FP6.	O usuário deverá abrir o link enviado no e-mail;
* FP7.	O sistema deverá abrir uma página com os campos obrigatórios “Nova senha” e “Confirme a nova senha”
* FP8.	O usuário deverá informar os dados solicitados e clicar no botão “Salvar”
* FP9.	O sistema deverá atualizar o cadastro do usuário com a nova senha informada


#### 4.2. Fluxos Alternativos


#### 4.3. Fluxos de Exceção
* _FE1.	(FP8) Erros técnicos_: Se, ao validar os dados, apresentar algum erro não descrito acima, o sistema deve exibir a mensagem “Ops... não foi possível atualizar a senha. Tente mais uma vez”.
Retorna-se ao FP1
* _FE2.	(FP4) Validação de campo_: Se o sistema verificar que os dados informadas nos campos “Login” e “CPF” não existem, deverá exibir a mensagem “Não encontramos um usuário com os dados informados”.
* _FE3.	(FP8) Validação de campo_: Se o sistema verificar que as senhas informadas nos campos “Senha” e “Confirmação de senha” não forem iguais, deverá exibir a mensagem “As senhas não correspondem”.




