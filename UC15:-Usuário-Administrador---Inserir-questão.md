### 1. Introdução
* Este caso de uso se refere à função de inserir uma nova questão.

### 2. Atores
* Usuário Administrador.

### 3. Pré- condições
* O usuário deverá estar logado no sistema como administrador;

### 4. Fluxos do Caso de Uso
#### 4.1. Fluxo Principal
* FP1.	Este caso de uso inicia quando o usuário clica no botão "Gerenciar" na página principal de administração;
* FP2.	O sistema abre a página de gerenciamento de questões, listando todas as bancas cadastradas;
* FP3.	O usuário clica no botão “cadastrar” na coluna "Múltipla escolha";
* FP4.	O sistema abre a página de cadastro de questões de múltiplas escolhas;
* FP5.	O usuário preenche os seguintes campos obrigatórios: Questão, Resposta Correta, Resposta Incorreta 1, Resposta Incorreta 2, Resposta Incorreta 3, Resposta Incorreta 4; e o seguinte campo não obrigatório: Explicação; e clica no botão "Salvar".
* FP6.	O sistema valida os dados e salva;

#### 4.2. Fluxos Alternativos
* FA1.	(FP3): Se o usuário clicar no botão "cadastrar" na coluna "Verdadeiro/Falso", o sistema deverá abrir a página de cadastro de questões de verdadeiro/falso;
* FA2.	O usuário preenche os seguintes campos obrigatórios: Questão, Resposta (V ou F); e o seguinte campo não obrigatório: Explicação; e clica no botão "Salvar".
* FA3.	O sistema valida os dados e salva;

#### 4.3. Fluxos de Exceção
* _FE1.	(FP3) Campo obrigatório_: Se o usuário deixar em branco algum campo obrigatório, o sistema exibe a mensagem “O campo <nome do campo> é obrigatório. Retorna-se ao FP1;

### 4. Pós- condições
* Inclusão dos dados no Banco de Dados


