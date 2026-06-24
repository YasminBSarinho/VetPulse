# Regras de Negócio - VetPulse

## Usuários e acesso

- **RN-001:** Cada usuário deve possuir apenas um perfil de acesso.
- **RN-002:** Tutores só podem acessar seus próprios pets e agendamentos.
- **RN-003:** Veterinários só podem acessar consultas vinculadas a eles.
- **RN-004:** Rotas privadas exigem autenticação.
- **RN-005:** A API deve validar as permissões, mesmo quando o frontend ocultar a funcionalidade.

## Pets

- **RN-006:** Todo pet deve estar vinculado a um Tutor.
- **RN-007:** Apenas o Tutor responsável pode editar ou inativar o pet.
- **RN-008:** Pets inativos não podem receber novos agendamentos.
- **RN-009:** A data de nascimento do pet não pode estar no futuro.

## Veterinários e disponibilidade

- **RN-010:** Apenas veterinários ativos podem receber agendamentos.
- **RN-011:** O horário final da disponibilidade deve ser posterior ao horário inicial.
- **RN-012:** Não podem existir disponibilidades sobrepostas para o mesmo Veterinário.
- **RN-013:** Horários passados não devem ser exibidos como disponíveis.
- **RN-014:** Horários já reservados não devem ser exibidos como disponíveis.

## Agendamentos

- **RN-015:** O Tutor só pode agendar consultas para seus próprios pets.
- **RN-016:** O agendamento deve utilizar um horário disponível.
- **RN-017:** Um horário não pode possuir mais de um agendamento ativo.
- **RN-018:** A reserva do horário deve ocorrer dentro de uma transação.
- **RN-019:** Tentativas simultâneas para o mesmo horário devem permitir apenas uma reserva.
- **RN-020:** O motivo da consulta deve ser informado.
- **RN-021:** A consulta deve ser definida como presencial ou remota.

## Status do agendamento

Os status serão:

- `AGENDADO`
- `EM_ATENDIMENTO`
- `CONCLUIDO`
- `CANCELADO`
- `NAO_COMPARECEU`

Transições permitidas:

- **RN-022:** `AGENDADO` pode mudar para `EM_ATENDIMENTO`.
- **RN-023:** `AGENDADO` pode mudar para `CANCELADO`.
- **RN-024:** `AGENDADO` pode mudar para `NAO_COMPARECEU`.
- **RN-025:** `EM_ATENDIMENTO` pode mudar para `CONCLUIDO`.
- **RN-026:** Consultas canceladas ou concluídas não podem ser iniciadas.
- **RN-027:** Um atendimento só pode ser concluído após ser iniciado.

## Cancelamento e reagendamento

- **RN-028:** Apenas o Tutor responsável ou um usuário autorizado pode cancelar o agendamento.
- **RN-029:** Consultas concluídas não podem ser canceladas.
- **RN-030:** O cancelamento deve liberar o horário reservado.
- **RN-031:** O cancelamento deve registrar data e motivo.
- **RN-032:** No reagendamento, o novo horário deve estar disponível.
- **RN-033:** A troca de horários deve ocorrer na mesma transação.
- **RN-034:** Caso o reagendamento falhe, o horário original deve permanecer reservado.

## Atendimento

- **RN-035:** Apenas o Veterinário vinculado pode iniciar e concluir o atendimento.
- **RN-036:** Apenas Veterinários podem registrar diagnóstico e prescrição.
- **RN-037:** O Tutor só pode visualizar o resultado após a conclusão da consulta.
- **RN-038:** Consultas concluídas não podem ser alteradas sem autorização específica.

## Telemedicina

- **RN-039:** Apenas consultas remotas podem possuir link de teleconsulta.
- **RN-040:** O link só pode ser acessado pelo Tutor e pelo Veterinário vinculados.
- **RN-041:** Consultas presenciais não devem exibir link de teleconsulta.
