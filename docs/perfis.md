
# Perfis e Permissões - VetPulse

Este documento define os perfis de usuário, suas responsabilidades e principais restrições de acesso.

No MVP, serão implementados apenas os perfis **Tutor** e **Veterinário**. Os perfis **Recepcionista** e **Administrador** ficarão previstos para versões futuras.

## 1. Tutor

Responsável por gerenciar seus pets e agendamentos.

### Permissões

- Cadastrar-se e realizar login.
- Visualizar e atualizar seus dados.
- Cadastrar, editar, listar e inativar seus pets.
- Consultar clínicas, veterinários e horários disponíveis.
- Criar e visualizar seus agendamentos.
- Cancelar agendamentos permitidos.
- Visualizar o histórico dos seus pets.
- Acessar teleconsultas vinculadas aos seus agendamentos.

### Restrições

- Não pode acessar pets ou agendamentos de outros tutores.
- Não pode alterar agendas de veterinários.
- Não pode registrar diagnósticos ou prescrições.
- Não pode acessar funções administrativas.

## 2. Veterinário

Responsável por acompanhar sua agenda e realizar atendimentos.

### Permissões

- Realizar login.
- Visualizar sua própria agenda.
- Consultar agendamentos vinculados a ele.
- Visualizar informações e histórico dos pets atendidos.
- Iniciar e finalizar atendimentos.
- Registrar sintomas, diagnóstico, orientações e prescrição.
- Marcar ausência do tutor.
- Acessar teleconsultas vinculadas a ele.

### Restrições

- Não pode acessar a agenda de outro veterinário.
- Não pode acessar pets sem relação com seus atendimentos.
- Não pode iniciar consultas canceladas.
- Não pode alterar consultas concluídas sem autorização.
- Não pode acessar funções administrativas.

## 3. Recepcionista

Perfil previsto para versões futuras.

### Responsabilidades futuras

- Consultar a agenda da clínica.
- Criar agendamentos para tutores.
- Confirmar, cancelar e reagendar consultas.
- Registrar chegada ou ausência do tutor.

### Restrições

- Não pode registrar diagnóstico ou prescrição.
- Não pode finalizar atendimentos.
- Não pode alterar permissões de usuários.
- Não pode acessar dados de outras clínicas.

## 4. Administrador

Perfil previsto para versões futuras.

### Responsabilidades futuras

- Gerenciar dados da clínica.
- Cadastrar e inativar veterinários e recepcionistas.
- Configurar especialidades e agendas.
- Consultar relatórios e registros de auditoria.

### Restrições

- Não pode visualizar senhas ou tokens.
- Não pode registrar diagnósticos ou prescrições.
- Não pode alterar ou excluir registros clínicos.
- Não pode modificar registros de auditoria.

## 5. Matriz resumida de permissões

| Funcionalidade | Tutor | Veterinário | Recepcionista | Administrador |
|---|---|---|---|---|
| Realizar login | Sim | Sim | Futuro | Futuro |
| Gerenciar pets | Próprios | Não | Futuro | Não |
| Consultar horários | Sim | Próprios | Futuro | Futuro |
| Criar agendamento | Próprio | Não | Futuro | Não |
| Visualizar agendamentos | Próprios | Vinculados | Futuro | Futuro |
| Registrar atendimento | Não | Vinculados | Não | Não |
| Gerenciar usuários | Não | Não | Não | Futuro |
| Gerenciar clínica | Não | Não | Não | Futuro |

## 6. Regras gerais de acesso

- Rotas privadas exigem autenticação.
- Cada usuário acessa somente recursos permitidos ao seu perfil.
- Tutores acessam apenas seus pets e agendamentos.
- Veterinários acessam apenas consultas vinculadas a eles.
- A API deve validar as permissões, independentemente do que for enviado pelo frontend.
