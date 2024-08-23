# Regras de Negócio e Validações

## Regras de Disponibilidade

- [ ] Implementar lógica para verificar se o veículo está disponível.
- [ ] Atualizar status de veículo para "disponível" após devolução.
- [ ] Implementar validação para bloquear aluguel de veículos indisponíveis.
- [ ] Adicionar regra para marcar veículo como "indisponível" durante a manutenção.
- [ ] Notificar usuários sobre a disponibilidade de veículos reservados.
- [ ] Implementar lógica para listar apenas veículos disponíveis.

## Regras de Aluguel

- [ ] Validar se o cliente tem pendências antes de permitir novo aluguel.
- [ ] Bloquear aluguel se o veículo já estiver reservado no período.
- [ ] Atualizar status do veículo para "alugado" após confirmação do aluguel.
- [ ] Implementar validação para evitar múltiplos aluguéis do mesmo veículo no mesmo período.
- [ ] Permitir aluguel de veículos apenas para clientes cadastrados e aprovados.
- [ ] Adicionar funcionalidade de pré-reserva de veículos.
- [ ] Implementar sistema de penalidades para atrasos na devolução.

## Validações de Cadastro

- [ ] Validar CPF/CNPJ do cliente ao cadastrar novo cliente.
- [ ] Implementar validação de campos obrigatórios no cadastro de veículos.
- [ ] Adicionar validação para impedir cadastro de veículos duplicados.
- [ ] Validar e-mail e telefone do cliente no cadastro.
- [ ] Implementar validação para garantir que o ano do veículo seja válido.

## Exceções

- [ ] Tratar exceção de veículo não encontrado ao tentar alugar.
- [ ] Implementar exceção para veículo já alugado por outro cliente.
- [ ] Tratar exceção de cliente com pendências financeiras.
- [ ] Implementar exceção para bloqueio de veículos em manutenção.
- [ ] Tratar exceção de falha ao atualizar status do veículo.

## Funcionalidades Especiais

- [ ] Buscar veículos por modelo, marca e outros atributos.
- [ ] Implementar filtro para listar veículos por status (disponível, alugado, manutenção).
- [ ] Adicionar busca por veículos com base em múltiplos critérios (ano, cor, tipo).
- [ ] Implementar sistema de relatórios de veículos alugados.
- [ ] Adicionar funcionalidade para agendamento de manutenção.
- [ ] Implementar busca de veículos próximos de uma localização específica.
- [ ] Integrar sistema de notificações para eventos importantes (manutenção, retorno de aluguel).
