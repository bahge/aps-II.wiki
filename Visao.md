

<table>
	<tr>
		<td colspan='2'><h1>Documento de Visão do Projeto</h1></td>
	<tr>
	<tr>
		<td><b>Projeto</b></td>
		<td>Ask me</td>
	</tr>
	<tr>
		<td><b>Versão do documento</b></td>
		<td>Beta</td>
	</tr>
</table>

| Data       | Descrição      | Autor          |
| ---------- | -------------- | -------------- |
| 16/08/2021 | Layout Inicial | Leandro Garcia |





# 1. Introdução

O objetivo deste documento é a coleta, análise e definição das necessidades e características do **Mandala** em alto nível de abstração.
O foco deste documento é identificar as necessidades dos stakeholders (patrocinadores do projeto) e usuários-alvo e o porquê delas existirem.
O detalhamento de como o **Mandala** suprirá estas necessidades será realizado nas especificações de casos de uso e especificações suplementares.



## 1.1. Visão estratégica

O Projeto tem objetivo de fornecer um sistema que possibilite usuários a encontrar um ambiente para que possam estudar para provas e concursos respondendo questões de múltipla escolha ou de verdadeiro ou falso para isto.

O Projeto visa reunir usuários que têm por objetivo estudar para provas sejam elas de concursos públicos ou até para testar seus conhecimentos em áreas de conhecimento distintas. A ideia é começar com áreas comuns a maioria dos estudantes como Português, Matemática, Conhecimentos Gerais e outras áreas comuns na maioria dos concursos públicos e também áreas específicas para cada tipo de concurso público através de atualizações futuras no sistema.
O sistema contará com uma plataforma gratuita de serviço e um serviço de assinatura. Para o Serviço gratuito haverá uma limitação de questões a serem respondidas por dia. O serviço de assinatura não há esta restrição.

## 1.2. Escopo
Será entregue ao final do desenvolvimento do projeto o software MANDALA, junto com um treinamento para os usuários que serão responsáveis por administrá-lo. 
O projeto será organizado em módulos, sendo eles: Autenticação e cadastros de usuários, Parâmetros do sistema, Cadastro de questões, e Resolução de questões.


## 1.3. Definições e Abreviaturas

Vide Glossário do projeto.

## 1.4. Referências

<Identificar os documentos utilizados como referência para a definição do projeto.>

<Reportar as referências: existentes; existentes mais com necessidade de atualização; e a serem criadas sob demanda deste projeto > 



| Nome do Documento de Referência | Data da Criação | Autor | Situação Atual |
| ------------------------------- | --------------- | ----- | -------------- |
| <nome do documento> <Leis, Portarias, Convênios, Atas> | <dd/mm/aaaa> <em caso de referência a ser criada, não informar data> | <Identificação do autor> | <Expressar segundo legenda abaixo> |
| <nome do documento> <Leis, Portarias, Convênios, Atas...> | <dd/mm/aaaa> <em caso de referência a ser criada, não informar data> | <Identificação do autor> | <Expressar segundo legenda abaixo> |

<small>Legenda de Situação: (1) Referência existente; (2) Referência existente, mas com necessidade de atualização; (3) Referência deve ser criada sob demanda deste projeto.</small>





# 2. Posicionamento

## 2.1. Benefício do Projeto

O projeto possibilita os seguintes benefícios postados abaixo:

-	Simulação do ambiente de realização de prova de concurso, com questões extraídas de concursos anteriores;
-	Possibilidade de marcação de tempo para simular seu tempo na resolução de questões reais de concursos anteriores; [quest]
-	Capacidade de treinar apenas matérias ou até bancas de concursos específicas para se habituar ao tipo de questões exigidas por banca realizadora, maximizando o aprendizado e melhor se familiarizando ao ambiente de concurso público;

## 2.2. Descrição do Problema

Uma dificuldade comum enfrentada por estudantes, sobretudo por “concurseiros” e “vestibulandos” é encontrar os bancos de questões das universidades. O Mandala pode solucionar o problema através da centralização dos bancos de questão, proporcionando, assim, um melhor rendimento em concursos públicos e para sua aprovação no concurso desejado. 


# 3. Descrição dos Usuários

## 3.1. Usuários Envolvidos no Projeto

| Papel na Organização | **Entidade Representada / Descrição das Atividades** | **Papel no Projeto / Papel que o representa no Projeto** |
| ------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| <tipo do papel na organização> | <Descrição de que entidade o usuário gestor está representando no contexto do desenvolvimento do projeto> | <Descrição do papel do usuário gestor no processo de desenvolvimento> |
| <tipo do papel na organização> | <Descrição das atividades que o usuário executará no sistema> | <Usuário envolvido no projeto que representa este usuário> |

<Neste espaço, deverá ser detalhado tanto as informações de usuários do tipo gestor, como de usuário final. Para os usuários que não participam diretamente no projeto, informar o papel que o representa.>



## 3.2. Ambiente do Usuário

<Detalhar o ambiente de trabalho do usuário. Sugestões:

- ​	Descrever variáveis como número de pessoas necessárias para executar a função e se este número pode sofrer alteração.
- ​	Descrever o número de pessoas envolvidas para a tarefa primordial do sistema.
- ​	Descrever tempo para conclusão das tarefas primordiais.  
- ​	Descrever as plataformas utilizadas.
- ​	Citar aplicações que são utilizadas atualmente e citar aplicações que deverão ser integradas com o sistema proposto (se existirem).>

| **Característica** | **Ambiente Atual** | **Ambiente Proposto**                     |
| ------------------------------------------------------- | -------------------------------------------------- | ----------------------------------------------------- |
| <Descrição da característica do ambiente> | <Estado atual da característica> | <Estado proposto da característica> |
|                                                         |                                                    |                                                       |



# 4. Priorização das Necessidades

| **Descrição da Necessidade (Problema)** | **Solução  Atual** | **Solução Proposta** |
| --------------------------------------------------- | ----------------------------- | -------------------------------- |
| A necessidade de ter um banco de questões para popular o sistema| Acumular questões retiradas de bancas aplicadoras de concursos |  Inserir manualmente as questões no banco de dados do sistema                             
|Busca por bancos de questões| Majoritariamente os bancos são encontrados separadamente |Centralização dos bancos de questões|



# 5. Visão Geral do Produto

Esta seção descreve a visão geral das características do projeto **Ask me** (textual e gráfica), expressando relação entre funcionalidades e interfaces com as aplicações <Nomes das aplicações externas, caso exista>.

## 5.1 Perspectiva do Produto
<Descrição geral - textual e gráfica, do produto, expressando relações internas e externas (integrações com outras aplicações). Pode-se apresentar o diagrama de contexto do produto. Por exemplo: ilustrar interações entre funcionalidades e integrações com aplicações>.
![](https://github.com/bahge/aps-II/blob/main/start%20(1).jpg)



## 5.2Licença e Instalação

<Especificar necessidades do usuário quanto ao controle de licença e instalação do software desenvolvido e que impactam no esforço de desenvolvimento>

# 6. Características Funcionais
* RF01: O Usuário Estudante deve ser capaz de se cadastrar na aplicação usando os dados Nome, CPF, e-mail e senha;
* RF02: O cadastro de Usuário Estudante deverá ser aberto a qualquer visitante do site;
* RF03: O Usuário Estudante deve ser capaz de fazer login com o e-mail e senha cadastrados;
* RF04: O sistema deverá contar com um mecanismo de recuperação de senha para o caso de o usuário tê-lo esquecido;
* RF05: O Usuário Administrador deverá ser capaz de cadastrar novos usuários usando os dados Nome, CPF, e-mail, senha e perfil (estudante/administrador);
* RF06: O Usuário Administrador deverá ser capaz de editar todos os dados, exceto a senha, dos usuários cadastrados;
* RF07: O Usuário Administrador deverá ser capaz de apagar usuários cadastrados;
* RF08: O Usuário Administrador deverá ser capaz de cadastrar novos assuntos usando os dados título e descrição;
* RF09: O Usuário Administrador deverá ser capaz de editar os dados do assunto cadastrados;
* RF10: O Usuário Administrador deverá ser capaz de apagar os assuntos cadastrados;
* RF11: O Usuário Administrador deverá ser capaz de cadastrar bancas usando os dados ano, cargo, banca(nome), disciplina, assunto;
* RF12: O Usuário Administrador deverá ser capaz de editar as bancas existentes;
* RF13: O Usuário Administrador deverá ser capaz de apagar as bancas existentes;
* RF14: O sistema deverá, quando uma banca for apagada, apagar todas as questões nela contidas;
* RF15: O Usuário Administrador deverá ser capaz de cadastrar questões de múltipla escolha usando os dados: questão, resposta correta, feedback da * resposta correta, respostas incorretas (4);
* RF16: O Usuário Administrador deverá ser capaz de cadastrar questões verdadeiro/falso usando os dados: questão, resposta (verdadeiro, falso), feedback da reposta correta;
* RF17: O Usuário Administrador deverá ser capaz de editar questões cadastradas;
* RF18: O Usuário Administrador deverá ser capaz de apagar questões cadastradas;
* RF19: O Usuário Estudante deverá ser capaz de resolver as questões cadastradas;
* RF20: O sistema deverá validar as questões e apresentar o resultado logo após a confirmação da resposta por parte do usuário


## 6.1. <Nome da característica funcional>

<Descrição da funcionalidade e operações necessárias para executar a característica funcional>

### 6.1.1 Funcionalidade: <nome da funcionalidade>

#### 6.1.1.1 Operação: <nome da operação>

**Impacto**: <criação ou atualização ou exclusão>

#### 6.1.1.2 Operação: <nome da operação>

**Impacto**: <criação ou atualização ou exclusão>

#### 6.1.1.3 Operação: <nome da operação>

**Impacto**: <criação ou atualização ou exclusão>

#### 6.1.1.4 Operação: <nome da operação>

**Impacto**: <criação ou atualização ou exclusão>



# 7. Características Não-Funcionais
* O back-end deve ser desenvolvido em PHP;
* O front-end deve ser desenvolvido com HTML e CSS;

# 8. Aprovação

| **Autor:** | <Nome> |
| ---------- | ------ |
|            |        |



| **Data**       | **Função** | **Nome** | **Assinatura** |
| -------------- | ---------- | -------- | -------------- |
| <<dd/mm/aaaa>> |            |          |                |
| <<dd/mm/aaaa>> |            |          |                |
| <<dd/mm/aaaa>> |            |          |                |
