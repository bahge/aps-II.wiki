***
### 1. Introdução ###
   

<br/>   Este documento tem por objetivo ilustrar os requisitos a serem utilizados no sistema desenvolvido durante o projeto Mandalla. O Projeto tem objetivo de fornecer um sistema que possibilite usuários a encontrar um ambiente para que possam estudar para provas e concursos respondendo questões de múltipla escolha ou de verdadeiro ou falso para isto.<br/> 
<br/>O Projeto visa reunir usuários que têm por objetivo estudar para provas sejam elas de concursos públicos ou até para testar seus conhecimentos em áreas de conhecimento distintas. A ideia é começar com áreas comuns a maioria dos estudantes como Português, Matemática, Conhecimentos Gerais e outras áreas comuns na maioria dos concursos públicos e também áreas específicas para cada tipo de concurso público através de atualizações futuras no sistema. O sistema contará com uma plataforma gratuita de serviço. Este serviço gratuito não haverá uma limitação de questões a serem respondidas por dia.

### 2. Descrição Textual dos Requisitos
Os requisitos a serem contemplados no projeto:
* Entende-se por entidade qualquer coisa, objeto, concreto ou abstrato que possui existência distinta sobre o qual precisa-se armazenar e/ou recuperar informações.
* Entende-se por Operação qualquer ação a ser executada com as informações da entidade. As entidades podem ter mais de uma operação.
* Neste documento será estruturado em itens e subitens, os quais definirão as operações a serem realizadas pelas entidades.

### 2.1. Usuário (UserModel)
*   **2.1.1. Criação de novo usuário:**  Consiste em o usuário realizar o cadastro no sistema por meio de inserção do login, senha, cpf, nome.
*   **2.1.2. Editar de cadastro do usuário:** Consiste em o usuário realizar a edição do seu cadastro. Podendo alterar os campos informados no subitem 2.1.1.
*   **2.1.3. Exclusão de usuário:** Consiste em o usuário realizar a exclusão do seu cadastro do sistema por iniciativa própria. Após o login realizado com sucesso, o usuário poderá excluir o seu cadastro.
*   **2.1.4. Salvar nova senha:** Consite em o usuário realizar a mudança da senha atual, após o login realizado com sucesso.
*   **2.1.5. Recuperação de senha:** Consite em o usuário realizar a mudança da senha atual por meio de uma validação realizada no email do usuário. Após abrir o email gerado pelo sistema, o usuário será capaz de alterar a sua senha.

### 2.2. Assunto (SubjectModel)
*   **2.2.1. Listar pelo assunto:** O usuário seleciona o assunto desejado e será listado conforme a escolha.
*   **2.2.2. Listar todos os assuntos:** Todos os assuntos disponíveis serão listados.
*   **2.2.3. Editar assunto:** A realização de edição de assunto ocorrerá por meio do nome do assunto escolhido.
*   **2.2.4. Cadastrar assunto:** O cadastro de assunto consiste em realizar a inclusão no sistema de novo assunto. 
*   **2.2.5. Excluir assunto:** A exclusão de assunto no sistema será realizada por meio da identificação do assunto. Após a conclusão será informado sobre o sucesso da operação.

### 2.3. Cargo (RoleModel)
*   **2.3.1. Cadastro de cargo:** Será realizado o cadastro de novos cargos no sistema após o preenchimento do formulário. Logo, ao concluir-se a operação, constará uma notificação de sucesso da operação.
*   **2.3.2. Listar cargos:** Todos os cargos disponíveis serão listados.
*   **2.3.3. Listar pelo cargo:** O usuário seleciona o cargo desejado e será listado conforme a escolha.
*   **2.3.4. Atualizar cargo:** A realização de edição de cargo ocorrerá por meio do nome do cargo escolhido.
*   **2.3.5. Excluir cargo:** A exclusão de cargo no sistema será realizada por meio da identificação do cargo. Após a conclusão será informado sobre o sucesso da operação.

### 2.4. Resultado (ResultsModel)
*   **2.4.1. Escolher número de questões:** O usuário escolhe o número de questões a serem respondidadas.

### 2.5. Questão (QuestionModel)
*   **2.5.1. Escolher número de questões:** O usuário escolhe o número de questões a serem respondidadas.

### 2.6. Telefone (PhoneModel)

### 2.7. Menu (MenuModel)

### 2.8. Banca (JuryModel)
*   **2.8.1. Cadastrar banca:** Será realizado o cadastro de novas bancas no sistema após o preenchimento do formulário. Logo, ao concluir-se a operação, constará uma notificação de sucesso da operação.
*   **2.8.2. Listar pela banca:** Será listado conforme a banca escolhida.
*   **2.8.3. Atualizar banca:** A realização de edição da banca ocorrerá por meio do nome da banca escolhida.
*   **2.8.4. Excluir banca:** A exclusão de banca no sistema será realizada por meio da identificação da banca. Após a conclusão será informado sobre o sucesso da operação.

### 2.9. Feedback (FeedbackModel)
*   **2.9.1. Avaliação do software:** A avaliação do software ocorrerá por meio de nota e avaliação descritiva.

### 2.10. Prova (ExamModel)
*   **2.10.1. Nova prova:** Será realizado o cadastro de novas provas no sistema após o preenchimento do formulário. Logo, ao concluir-se a operação, constará uma notificação de sucesso da operação.
*   **2.10.2. Listar prova:** Será listado conforme a prova escolhida.
*   **2.10.3. Editar prova:** A realização de edição da prova ocorrerá por meio do nome da prova escolhida.
*   **2.10.4. Excluir prova:** A exclusão da prova no sistema será realizada por meio da identificação da prova. Após a conclusão será informado sobre o sucesso da operação.

### 2.11. Disciplina (DisciplineModel)
*   **2.11.1. Cadastrar disciplina:** Será realizado o cadastro de nova disciplina no sistema após o preenchimento do formulário. Logo, ao concluir-se a operação, constará uma notificação de sucesso da operação.
*   **2.11.2. Listar disciplina:** Será listado conforme a disciplina escolhida.
*   **2.11.3. Editar disciplina:** A realização de edição da disciplina ocorrerá por meio do nome da disciplina escolhida.
*   **2.11.4. Excluir disciplina:** A exclusão da disciplina no sistema será realizada por meio da identificação da disciplina. Após a conclusão será informado sobre o sucesso da operação.

### 2.12. Comentário (CommentsModel)
*   **2.12.1.Realizar comentário:** O usuário poderá inserir comentário. Havendo como finalidade reportar possíveis erros de questões e respostas.

### 2.13. Resposta (AnswersModel)
*   **2.13.1. Responder questão:** O usuário realiza a resposta das questões variando conforme os modelos disponíveis de questões. Podendo ser o modelo de verdadeiro ou falso  e multipla escolha. Após selecionar a resposta o usuário acionará o botão de salvar. Logo, será indicado se a resposta está correta ou errada. O usuário poderá continuar respondendo até que esgotem as possibilidades.

### 2.14. Endereço (AddressModel)

### 2.15. Autenticador(Auth)
*   **2.15.1. Verificar o nível do usuário:** <br/> É realizado uma verificação se o usuário é administrador. Caso contrário, não lhe será cedido os privilégios de administrador.

### 2.16. Email(Email)
*   **2.16.1. Recuperação de senha:** Consite em o usuário realizar a mudança da senha atual por meio de uma validação realizada no email do usuário. Após abrir o email gerado pelo sistema, o usuário será capaz de alterar a sua senha.
*   **2.16.2. Inserção de senha nova:** Consite em o usuário realizar a mudança da senha atual, após o login realizado com sucesso.
*   **2.16.3. Envio de email:** é o serviço de envio de e-mail interno da plataforma, para uso em envio de mailmessage ou mailmarketing.










