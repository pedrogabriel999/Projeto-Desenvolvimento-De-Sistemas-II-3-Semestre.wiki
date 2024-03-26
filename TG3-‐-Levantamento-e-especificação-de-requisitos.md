
# Histórico de Revisões

### Versão: Minuta da concepção

### Data: 26/03/2024

### Descrição: Primeira minuta. A ser refinada, principalmente durante a elaboração

### Autores: João, Pedro e Gabriel

## # Introdução
Este documento é o repositório de todos os requisitos do Sistema de Reserva de Sala de Estudos não documentados nos casos de uso.

## Segurança
•Toda utilização requer autenticação do usuário com TIA e senha. 

•Implementar diferentes níveis de acesso com base nas funções dos usuários. Por exemplo, os administradores podem ter acesso total ao sistema, enquanto os usuários regulares podem ter permissões limitadas para fazer reservas ou visualizar informações das salas.

•Manter registros detalhados de todas as atividades realizadas no sistema, incluindo login de usuários, criação e alteração de reservas, e qualquer outra ação importante. Isso permite rastrear atividades suspeitas e identificar possíveis violações de segurança.

## Usabilidade
•A interface do usuário deve ser intuitiva e fácil de usar, permitindo que os usuários naveguem pelo sistema sem dificuldades. Isso inclui menus claros, botões de fácil identificação e uma organização lógica das informações.

•Incorporar opções de filtro e pesquisa avançada para permitir que os usuários encontrem rapidamente salas de estudo disponíveis que atendam aos seus critérios específicos, como localização, capacidade e recursos disponíveis.

•Após fazer uma reserva, os usuários devem receber uma confirmação visual clara para garantir que sua reserva tenha sido processada com sucesso.

•Oferecer a opção de receber notificações por e-mail ou mensagem de texto para lembretes de reservas, confirmações e cancelamentos. Isso ajuda os usuários a manterem-se atualizados sobre suas reservas sem precisar verificar constantemente o sistema

•Garantir que o sistema seja responsivo e compatível com dispositivos móveis, permitindo que os usuários façam reservas e verifiquem a disponibilidade de salas de estudo em qualquer lugar, a qualquer momento, usando seus smartphones ou tablets.

•Incorporar um sistema de feedback para que os usuários possam compartilhar suas experiências, sugestões e problemas encontrados durante o uso do sistema. Isso permite que a equipe de desenvolvimento faça melhorias contínuas com base no feedback dos usuários

Velocidade, facilidade e processamento isento de erros são de importância primordial no processo de de reserva para que o aluno tenha uma experiencia positiva. 

## Confiabilidade
•Realizar testes de carga e desempenho regulares para avaliar a capacidade do sistema de lidar com picos de uso e garantir que o desempenho permaneça aceitável mesmo sob carga pesada.

•Implementar procedimentos robustos de backup e recuperação de dados para garantir que os dados do sistema estejam protegidos contra perda ou corrupção. Isso pode incluir backups regulares em diferentes locais geográficos e a capacidade de restaurar dados rapidamente em caso de falha.

## Desempenho
•O sistema deve responder rapidamente às solicitações dos usuários, como visualizar salas disponíveis, verificar a disponibilidade de uma sala específica, fazer uma reserva ou cancelar uma reserva. Reduzir o tempo de resposta contribui para uma experiência mais ágil e satisfatória do usuário. Também deve ser capaz de lidar com um grande volume de solicitações simultâneas, especialmente em períodos de pico, como em épocas de prova de um semestre acadêmico. A arquitetura do sistema deve ser projetada para escalar horizontalmente, adicionando mais recursos conforme necessário para atender à demanda crescente.

