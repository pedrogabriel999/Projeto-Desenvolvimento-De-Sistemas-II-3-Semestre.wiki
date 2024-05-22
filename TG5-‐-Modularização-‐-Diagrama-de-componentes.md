![image](https://github.com/pedrogabriel999/Projeto-Desenvolvimento-De-Sistemas-II-3-Semestre/assets/163173025/f7f64eff-9a23-4228-b3cf-7742c5744cbd)
Descrição dos Componentes 
1. **Interface Web**
   - **Descrição**: Este componente é responsável pela interação com o usuário final. Ele oferece a interface gráfica para que os usuários possam fazer login, visualizar a disponibilidade das salas, fazer reservas e gerenciar suas reservas.
   - **Conexões**: 
     - **Autenticador**: Para autenticar usuários.
     - **Gerenciador de Reservas**: Para enviar e receber dados sobre reservas.

2. ** Autenticador **
   - **Descrição**: Responsável pela autenticação e autorização dos usuários. Ele garante que apenas usuários autenticados possam acessar determinadas funcionalidades do sistema.
   - **Conexões**:
     - **Interface Web**: Para autenticar os usuários quando eles fazem login.
     - **Gerenciador de Alunos**: Para validar as informações dos alunos durante o processo de autenticação.

3. **Gerenciador de Reservas**
   - **Descrição**: Este componente gerencia todas as operações relacionadas às reservas de salas, como criar, visualizar, atualizar e cancelar reservas.
   - **Conexões**:
     - **Interface Web**: Para receber e processar solicitações de reservas.
     - **Gerenciador de Salas**: Para verificar a disponibilidade das salas.
     - **Gerenciador de Alunos**: Para associar reservas aos alunos.
     - **Banco de Dados**: Para armazenar e recuperar informações sobre as reservas.
     

4. **Gerenciador de Salas**
   - **Descrição**: Este componente é responsável pelo gerenciamento das salas de estudo, incluindo a sua disponibilidade e informações detalhadas (capacidade, localização, etc.).
   - **Conexões**:
     - **Gerenciador de Reservas**: Para fornecer informações sobre a disponibilidade das salas.
     - **Banco de Dados**: Para armazenar e recuperar informações sobre as salas.

5. **Gerenciador de Alunos**
   - **Descrição**: Gerencia as informações dos alunos, como registro, atualização de dados pessoais e histórico de reservas.
   - **Conexões**:
     - ** Autenticador **: Para validar as informações de autenticação dos alunos.
     - **Gerenciador de Reservas**: Para associar reservas aos alunos.
     - **Banco de Dados**: Para armazenar e recuperar informações sobre os alunos.

6. **Banco de Dados**
   - **Descrição**: Este componente armazena todas as informações necessárias para o funcionamento do sistema, incluindo dados de usuários, salas de estudo e reservas.
   - **Conexões**:
     - **Gerenciador de Reservas**: Para armazenar e recuperar dados de reservas.
     - **Gerenciador de Salas**: Para manter as informações das salas atualizadas e acessíveis.
     - **Gerenciador de Alunos**: Para manter as informações dos alunos atualizadas e acessíveis.
