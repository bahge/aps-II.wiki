### 1. Introdução
* Este caso de uso se refere à função de inserir uma banca por parte do Usuário Administrador.

### 2. Atores
* Usuário Administrador.

### 3. Pré- condições
* O usuário deverá estar logado no sistema como administrador;

### 4. Fluxos do Caso de Uso
#### 4.1. Fluxo Principal
* FP1.	Este caso de uso inicia quando o usuário abre a página de cadastro de banca após clicar no botão “Cadastrar” localizado na página principal do administrador;
* FP2.	O usuário informa os seguintes campos obrigatórios: Ano, Cargo, Banca, Disciplina e Assunto;
* FP3.	O usuário clica no botão “Salvar” e o sistema valida os dados informados;
* FP4.	O sistema exibe a mensagem “Banca inserida com sucesso!” e encaminha o usuário para a página principal;

#### 4.2. Fluxos Alternativos

#### 4.3. Fluxos de Exceção
* _FE1.	(FP3) Campo obrigatório_: Se o usuário deixar em branco algum campo obrigatório, o sistema exibe a mensagem “O campo <nome do campo> é obrigatório. Retorna-se ao FP1;
* _FE2.	(FP3) Banca existente_: Se, ao validar os dados, o sistema verificar que já existe outra banca cadastrada com o ano, cargo e banca informados pelo usuário, o sistema deve exibir a mensagem “Ops... já existe uma banca com este título”. Retorna-se ao FP1;
* _FE3.	(FP3) Erros técnicos_: Se, ao validar os dados, apresentar algum erro não descrito acima, o sistema deve exibir a mensagem “Ops... não foi possível inserir a banca. Tente mais uma vez”. Retorna-se ao FP1;

### 4. Pós- condições
* Exclusão dos dados no Banco de Dados


