# Requisitos Funcionais - VetPulse

## Autenticação

- **RF-001:** O sistema deve permitir o cadastro de Tutores.
- **RF-002:** O sistema deve permitir login de Tutores e Veterinários.
- **RF-003:** O sistema deve permitir que o usuário consulte e atualize seus dados.
- **RF-004:** O sistema deve permitir o encerramento da sessão.

## Pets

- **RF-005:** O Tutor deve poder cadastrar pets.
- **RF-006:** O Tutor deve poder listar e visualizar seus pets.
- **RF-007:** O Tutor deve poder editar e inativar seus pets.
- **RF-008:** O Tutor deve poder consultar o histórico de seus pets.

## Clínicas e veterinários

- **RF-009:** O sistema deve listar clínicas ativas.
- **RF-010:** O sistema deve listar veterinários ativos e suas especialidades.

## Agenda

- **RF-011:** O sistema deve permitir o cadastro da disponibilidade do Veterinário.
- **RF-012:** O sistema deve gerar horários com base na disponibilidade.
- **RF-013:** O Tutor deve poder consultar horários disponíveis.
- **RF-014:** O Veterinário deve poder visualizar sua própria agenda.

## Agendamentos

- **RF-015:** O Tutor deve poder criar um agendamento para um de seus pets.
- **RF-016:** O Tutor deve poder escolher entre consulta presencial e remota.
- **RF-017:** O Tutor deve poder visualizar seus agendamentos.
- **RF-018:** O Tutor deve poder cancelar agendamentos permitidos.
- **RF-019:** O sistema deve impedir reservas duplicadas para o mesmo horário.

## Atendimento

- **RF-020:** O Veterinário deve poder iniciar uma consulta vinculada a ele.
- **RF-021:** O Veterinário deve poder registrar sintomas, diagnóstico, orientações e prescrição.
- **RF-022:** O Veterinário deve poder concluir o atendimento.
- **RF-023:** O Veterinário deve poder registrar não comparecimento.
- **RF-024:** O Tutor deve poder visualizar o resultado de consultas concluídas.

## Telemedicina

- **RF-025:** O sistema deve permitir associar um link a uma consulta remota.
- **RF-026:** Apenas o Tutor e o Veterinário vinculados devem acessar a teleconsulta.

## Controle de acesso

- **RF-027:** O sistema deve restringir funcionalidades conforme o perfil do usuário.
- **RF-028:** O sistema deve impedir acesso a recursos de outros usuários.
- **RF-029:** Rotas privadas devem exigir autenticação.

## Funcionalidades futuras

- **RF-030:** Reagendamento de consultas.
- **RF-031:** Gestão por Recepcionista.
- **RF-032:** Gestão administrativa de clínicas e profissionais.
- **RF-033:** Notificações por e-mail, SMS ou WhatsApp.
- **RF-034:** Integração automática com plataformas de vídeo.

# Requisitos Não Funcionais - VetPulse

## Segurança

- **RNF-001:** As senhas devem ser armazenadas com hash seguro.
- **RNF-002:** As rotas privadas devem exigir autenticação JWT.
- **RNF-003:** O sistema deve controlar o acesso por perfil e propriedade do recurso.
- **RNF-004:** Senhas, tokens e dados sensíveis não devem aparecer em logs ou respostas.

## Desempenho

- **RNF-005:** As consultas comuns devem responder em até 2 segundos em condições normais.
- **RNF-006:** As listagens devem utilizar paginação quando necessário.
- **RNF-007:** O sistema deve evitar consultas desnecessárias ao banco, como o problema de N+1.

## Consistência

- **RNF-008:** O sistema deve impedir dois agendamentos para o mesmo horário.
- **RNF-009:** Operações críticas devem ser executadas em transações.
- **RNF-010:** O banco deve possuir constraints para garantir a integridade dos dados.

## Usabilidade

- **RNF-011:** A interface deve funcionar em computadores e dispositivos móveis.
- **RNF-012:** Mensagens de erro devem ser claras para o usuário.
- **RNF-013:** As telas devem apresentar estados de carregamento, erro e ausência de dados.

## Manutenibilidade

- **RNF-014:** O backend deve seguir a Clean Architecture.
- **RNF-015:** As regras de negócio não devem ficar em controllers ou repositories.
- **RNF-016:** O código deve seguir padrões de nomenclatura e organização.
- **RNF-017:** As configurações devem ser separadas por ambiente.

## Confiabilidade

- **RNF-018:** O sistema deve tratar erros sem expor informações internas.
- **RNF-019:** Falhas em notificações não devem impedir a criação de agendamentos.
- **RNF-020:** Alterações no banco devem ser versionadas por migrations.

## Compatibilidade

- **RNF-021:** O backend deve utilizar Java 21 e Spring Boot 3.x.
- **RNF-022:** O frontend deve utilizar Next.js, TypeScript e Tailwind CSS.
- **RNF-023:** O sistema deve utilizar PostgreSQL como banco de dados.

## Qualidade

- **RNF-024:** As funcionalidades críticas devem possuir testes automatizados.
- **RNF-025:** A API deve ser documentada com Swagger/OpenAPI.
- **RNF-026:** O projeto deve possuir instruções de execução no README.
