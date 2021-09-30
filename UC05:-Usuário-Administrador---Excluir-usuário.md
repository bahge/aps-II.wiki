### 1. Introdução
Este caso de uso se refere à função de exclusão de usuário;

### 2. Atores
* Usuário Administrador

### 3. Pré- condições
* O usuário deverá estar logado no sistema como administrador

### 4. Fluxos do Caso de Uso
#### 4.1. Fluxo Principal
* FP1.	Este caso de uso inicia quando o usuário clica no botão “Gerenciar Usuários” na página principal do sistema;
* FP2.	O usuário deverá clicar no botão “Apagar” à frente do usuário desejado;
* FP3.	O sistema deverá exibir uma mensagem de confirmação para o usuário se certificar que realmente deseja excluir o registro;
* FP4.	O usuário deverá clicar no botão “Sim”;
* FP5.	O sistema deverá excluir o respectivo registro do Banco de Dados;

#### 4.2. Fluxos Alternativos
* _FA1.	(FP4) Clicar no botão “Não”_: Se, o usuário clicar no botão “Não”, Retorna-se ao FP1


#### 4.3. Fluxos de Exceção
* _FE3.	(FP5) Erros técnicos_: Se, ao excluir os dados, apresentar algum erro não descrito acima, o sistema deve exibir a mensagem “Ops... não foi possível excluir o usuário. Tente mais uma vez”. Retorna-se ao FP1;
### 4. Pós- condições
•	Atualização dos dados no Banco de Dados


