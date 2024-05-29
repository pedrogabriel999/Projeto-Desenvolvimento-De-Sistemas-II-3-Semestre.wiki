![image](https://github.com/pedrogabriel999/Projeto-Desenvolvimento-De-Sistemas-II-3-Semestre/assets/163173025/cb9312be-17f3-4b7a-86e7-b707fa1ceab9)
Claro! Vamos descrever o diagrama de pacotes apresentado na imagem:


#### 1. Apresentação
- **TelaReserva**: Este componente representa a interface do usuário, onde os alunos podem interagir com o sistema para visualizar e realizar reservas de salas de estudo. Ele está diretamente conectado ao pacote de Aplicação, especificamente ao **ControladorReserva**.

#### 2. Aplicação
- **ControladorReserva**: Este componente é responsável pela lógica de negócios associada à reserva de salas de estudo. Ele recebe solicitações da **TelaReserva** na camada de Apresentação e interage com os componentes no pacote de Objetos de Negócio para processar essas solicitações.

#### 3. Objetos de Negócio
- **Aluno**: Representa a entidade que utiliza o sistema para realizar reservas. Contém informações relevantes sobre o aluno.
- **SalaEstudo**: Representa as salas de estudo que podem ser reservadas. Contém informações como localização, capacidade e recursos disponíveis.
- **Reserva**: Representa uma reserva de sala de estudo, contendo informações sobre a sala, data e hora da reserva, e o aluno que fez a reserva.

#### 4. Dados
- **BDAluno**: Componente que representa o banco de dados onde são armazenadas as informações sobre os alunos.
- **BDSalaEstudo**: Componente que representa o banco de dados onde são armazenadas as informações sobre as salas de estudo.

