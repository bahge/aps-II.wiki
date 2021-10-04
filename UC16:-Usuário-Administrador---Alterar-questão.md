### 1. Introdução
* Este caso de uso se refere à função de alterar uma questão.

### 2. Atores
* Usuário Administrador.

### 3. Pré- condições
* O usuário deverá estar logado no sistema como administrador;

### 4. Fluxos do Caso de Uso
#### 4.1. Fluxo Principal
* FP1.	Este caso de uso inicia quando o usuário clica no botão "Editar" na página de gerenciamento de questões;
* FP2.	O sistema abre a página de alteração de questão;
* FP3.	O usuário preenche o(s) desejado(s) e clica no botão "Salvar";
* FP4.	O sistema valida os dados e salva;

#### 4.2. Fluxos Alternativos

#### 4.3. Fluxos de Exceção
* _FE1.	(FP3) Campo obrigatório_: Se o usuário deixar em branco algum campo obrigatório, o sistema exibe a mensagem “O campo <nome do campo> é obrigatório. Retorna-se ao FP1;

### 4. Pós- condições
* Alteração dos dados no Banco de Dados


