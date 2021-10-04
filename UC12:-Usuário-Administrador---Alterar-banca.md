### 1. Introdução
* Este caso de uso se refere à função de alteração de uma banca.

### 2. Atores
* Usuário Administrador.

### 3. Pré- condições
* O usuário deverá estar logado no sistema como administrador;

### 4. Fluxos do Caso de Uso
#### 4.1. Fluxo Principal
* FP1.	Este caso de uso inicia quando o usuário abre a página de cadastro de usuário após clicar no botão “Editar” localizado na página “listagem de assunto”;
* FP2.	O usuário informa o dado obrigatório “Título”;
* FP3.	O usuário clica no botão “Salvar” e o sistema valida os dados informados;
* FP4.	O sistema exibe a mensagem “Assunto cadastrado com sucesso!” e encaminha o usuário para a página principal;

#### 4.2. Fluxos Alternativos

#### 4.3. Fluxos de Exceção
* _FE1.	(FP3) Campo obrigatório_: Se o usuário deixar em branco o campo obrigatório, o sistema exibe a mensagem “O campo <nome do campo> é obrigatório. Retorna-se ao FP2;
* _FE2.	(FP3) Assunto existente_: Se, ao validar os dados, o sistema verifica que já existe outro assunto cadastrado com o título informado pelo usuário, o sistema deve exibir a mensagem “Ops... já existe um assunto com este <nome do campo>”. Retorna-se ao FP1;
* _FE3.	(FP3) Erros técnicos_: Se, ao validar os dados, apresentar algum erro não descrito acima, o sistema deve exibir a mensagem “Ops... não foi possível cadastrar seu assunto. Tente mais uma vez”. Retorna-se ao FP1;


### 4. Pós- condições
* Alteração dos dados no Banco de Dados


