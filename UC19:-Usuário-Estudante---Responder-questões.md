### 1. Introdução
* Este caso de uso se refere à função de responder questões.

### 2. Atores
* Usuário Estudante.

### 3. Pré- condições
* O usuário deverá estar logado no sistema como estudante;

### 4. Fluxos do Caso de Uso
#### 4.1. Fluxo Principal
* FP1.	Este caso de uso inicia quando o usuário abre a página principal do estudante;
* FP2.	O usuário filtra as questões com base nos seguintes campos: assunto, banca, cargo, disciplina, filtro de enunciado; e clica no botão "Filtrar" em seguida;
* FP3.	O sistema lista todas as questões que combinam com os filtros aplicados;
* FP4.	O usuário responde a questão desejada;
* FP5.	O sistema valida a resposta fornecida;
* FP6.	O sistema retorna se a resposta está correta ou incorreta;


#### 4.2. Fluxos Alternativos
* FA1.	(FP5) Se a resposta fornecida estiver incorreta, o sistema deverá exibir o texto cadastrado na explicação da questão
* FA2.	(FP3) Se o usuário não aplicar filtros, o sistema trará todas as questões que condizem com o campo "Área de interesse" no cadastro do usuário"

#### 4.3. Fluxos de Exceção
* FE1.	(FP3) Se não houverem questões cadastradas para o filtro aplicado, o sistema deverá apresentar a seguinte mensagem: "Não foram encontradas questões para o filtro aplicado";

### 4. Pós- condições


