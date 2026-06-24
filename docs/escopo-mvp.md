# Escopo do MVP — VetPulse

O VetPulse será um sistema web de agendamento e telemedicina para clínicas veterinárias, com foco em controle de acesso, gestão de pets e prevenção de agendamentos duplicados.

## 1. Objetivo

O sistema deverá permitir:

- Cadastro e autenticação de usuários.
- Gestão de pets.
- Consulta de clínicas e veterinários.
- Consulta de horários disponíveis.
- Agendamento de consultas.
- Controle da agenda dos veterinários.
- Registro de atendimentos.
- Consultas presenciais e por telemedicina.
- Controle de acesso por perfil.
- Proteção contra overbooking.

## 2. Tecnologias

### Backend

- Java 21.
- Spring Boot 3.x.
- Spring Web.
- Spring Data JPA.
- Spring Security.
- PostgreSQL.
- JWT.
- Maven.

### Frontend

- React.
- Next.js 15 ou superior.
- App Router.
- TypeScript.
- Tailwind CSS.
- Redux Toolkit.
- RTK Query.

### Complementares

- Git e GitHub.
- Swagger/OpenAPI.
- JUnit 5.
- Mockito.
- Docker e Testcontainers como evoluções posteriores.

## 3. Arquitetura

O backend utilizará **Clean Architecture**, separando:

- Domínio e regras de negócio.
- Casos de uso.
- Portas de entrada e saída.
- Controllers.
- Persistência.
- Segurança.
- Integrações externas.

Controllers e repositories não deverão concentrar regras de negócio.

## 4. Perfis do MVP

### Tutor

- Cadastrar-se e realizar login.
- Gerenciar seus pets.
- Consultar clínicas, veterinários e horários.
- Criar e visualizar seus agendamentos.
- Cancelar consultas permitidas.
- Visualizar o histórico dos seus pets.
- Acessar teleconsultas vinculadas a ele.

### Veterinário

- Realizar login.
- Visualizar sua agenda.
- Consultar atendimentos vinculados a ele.
- Visualizar informações e histórico dos pets atendidos.
- Iniciar e finalizar consultas.
- Registrar sintomas, diagnóstico, orientações e prescrição.
- Acessar teleconsultas vinculadas a ele.

### Perfis futuros

- Recepcionista.
- Administrador.

Esses perfis serão definidos no planejamento, mas não serão implementados no MVP.

## 5. Funcionalidades obrigatórias

### Autenticação

- Cadastro de Tutor.
- Login de Tutor e Veterinário.
- Autenticação com JWT.
- Controle por perfil.
- Controle por propriedade do recurso.

### Pets

- Cadastrar.
- Listar.
- Visualizar.
- Editar.
- Inativar.

### Veterinários e agenda

- Listar veterinários ativos.
- Consultar especialidades.
- Registrar disponibilidade.
- Gerar horários.
- Ocultar horários passados ou ocupados.

### Agendamentos

- Selecionar pet.
- Selecionar veterinário.
- Selecionar data e horário.
- Informar motivo.
- Selecionar consulta presencial ou remota.
- Confirmar agendamento.
- Listar agendamentos.
- Visualizar detalhes.
- Cancelar quando permitido.

### Atendimento

- Visualizar agenda.
- Iniciar atendimento.
- Registrar sintomas.
- Registrar diagnóstico.
- Registrar orientações.
- Registrar prescrição.
- Finalizar atendimento.
- Marcar não comparecimento.

### Telemedicina

- Definir consulta como remota.
- Associar um link.
- Exibir o link apenas para Tutor e Veterinário envolvidos.

### Overbooking

O sistema deverá:

- Validar a disponibilidade do horário.
- Executar a reserva em transação.
- Bloquear o horário durante a confirmação.
- Impedir duplicidade no banco.
- Retornar conflito quando o horário já estiver ocupado.

## 6. Funcionalidades futuras

- Painel administrativo.
- Área da recepção.
- Cadastro de clínicas pelo frontend.
- Cadastro de veterinários pelo frontend.
- Reagendamento.
- Notificações por e-mail, SMS ou WhatsApp.
- Integração com Google Meet ou Zoom.
- Upload de exames.
- Pagamentos.
- Relatórios e dashboards.
- Aplicativo mobile.
- Kafka.
- Outbox Pattern.
- Auditoria e observabilidade avançadas.
- Deploy automatizado.

## 7. Limites do MVP

- Aplicação exclusivamente web.
- Backend como monólito modular.
- Apenas Tutor e Veterinário como perfis funcionais.
- Clínicas e veterinários poderão ser previamente cadastrados.
- Sem pagamentos.
- Sem aplicativo mobile.
- Sem prontuário veterinário completo.
- Sem integração obrigatória com videoconferência.
- Sem Kafka como requisito de conclusão.

## 8. Fluxo principal

1. Tutor cria uma conta.
2. Tutor realiza login.
3. Tutor cadastra um pet.
4. Tutor consulta veterinários e horários.
5. Tutor cria um agendamento.
6. O sistema reserva o horário.
7. Veterinário realiza login.
8. Veterinário visualiza a consulta.
9. Veterinário inicia o atendimento.
10. Veterinário registra as informações.
11. Veterinário finaliza a consulta.
12. Tutor visualiza o resultado.

## 9. Critérios de aprovação

O MVP será aprovado quando:

- O fluxo principal funcionar de ponta a ponta.
- Tutor e Veterinário conseguirem acessar apenas seus recursos.
- O sistema impedir dois agendamentos para o mesmo horário.
- O atendimento puder ser iniciado e concluído.
- O resultado da consulta puder ser visualizado pelo Tutor.
- Backend, frontend e PostgreSQL estiverem integrados.
- Não existirem erros bloqueadores no fluxo principal.
