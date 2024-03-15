# Especificação caso de uso

## agendamento de consulta

Caso de Uso: Cadastro/Login

Ator Principal: Paciente, Médico

Pré-condições: O usuário deve estar registrado no sistema.

Fluxo Principal:

O usuário acessa a página de login/cadastro.
Se o usuário já possui uma conta, ele insere suas credenciais e faz login.
Se o usuário é novo, ele preenche o formulário de registro com informações pessoais.
O sistema verifica se os dados fornecidos são válidos.
Se os dados são válidos, o usuário é registrado no sistema e redirecionado para a página principal.
Se os dados não são válidos, o sistema exibe uma mensagem de erro e solicita que o usuário corrija as informações.
Caso de Uso: Cadastrar Agenda

Ator Principal: Médico

Pré-condições: Médico deve estar logado no sistema.

Fluxo Principal:

O médico acessa a página de gerenciamento de agenda.
O médico seleciona a opção de adicionar um novo horário de consulta.
O médico insere as informações da consulta, incluindo data, horário, e qualquer outra informação relevante.
O sistema verifica se as informações inseridas são válidas.
Se as informações são válidas, o novo horário de consulta é adicionado à agenda do médico.
Se as informações não são válidas, o sistema exibe uma mensagem de erro e solicita que o médico corrija as informações.
Caso de Uso: Agendar Consulta

Ator Principal: Paciente

Pré-condições: Paciente deve estar logado no sistema.

Fluxo Principal:

O paciente acessa a página de agendamento de consultas.
O paciente seleciona o médico desejado e o horário disponível na agenda.
O paciente confirma a marcação da consulta.
O sistema verifica a disponibilidade do horário selecionado.
Se o horário está disponível, a consulta é marcada e o paciente recebe uma confirmação.
Se o horário não está disponível, o sistema exibe uma mensagem informando ao paciente e sugere que ele selecione outro horário.
Caso de Uso: Realizar Consulta

Ator Principal: Médico, Paciente

Pré-condições: Consulta agendada deve existir no sistema.

Fluxo Principal:

No horário marcado, o paciente comparece à consulta.
O médico acessa a página de consultas agendadas.
O médico inicia a consulta e registra as informações relevantes, como diagnóstico, prescrições, etc.
Após a consulta, o médico finaliza o registro da consulta no sistema.
O sistema marca a consulta como concluída.
Caso de Uso: Realizar Pagamento

Ator Principal: Paciente

Pré-condições: Consulta realizada deve existir no sistema.

Fluxo Principal:

O paciente acessa a página de histórico de consultas.
O paciente seleciona a consulta que deseja pagar.
O paciente visualiza o valor da consulta e seleciona a opção de pagamento.
O sistema redireciona o paciente para a página de pagamento, onde ele insere os detalhes do cartão de crédito ou utiliza outro método de pagamento disponível.
O sistema processa o pagamento e confirma a transação.
O sistema atualiza o status da consulta como paga.

## Medicamentos

Ator Principal: Médico

Interessados: Paciente, Farmacêutico

Fluxo Principal:
Preescrever Medicamento:

O Médico acessa o sistema e seleciona a opção para preescrever um medicamento.
O Médico seleciona o paciente para o qual está prescrevendo o medicamento.
O Médico especifica o medicamento, incluindo o nome, a dosagem e as instruções de uso.
O Médico adiciona qualquer informação adicional necessária, como duração do tratamento ou precauções.
O Médico salva a prescrição e encerra o processo.
Solicitar Medicamento:

O Paciente acessa o sistema e seleciona a opção para solicitar um medicamento.
O Paciente visualiza as prescrições médicas disponíveis e seleciona aquela que deseja solicitar.
O Paciente revisa as informações da prescrição e confirma a solicitação.
O sistema registra a solicitação e notifica o Farmacêutico sobre a mesma.
Conferir Estoque:

O Farmacêutico acessa o sistema e verifica as solicitações de medicamentos pendentes.
O Farmacêutico verifica o estoque atual de medicamentos disponíveis.
O Farmacêutico compara as solicitações de medicamentos com o estoque disponível.
Se houver medicamentos suficientes em estoque, o Farmacêutico prossegue para a etapa de entrega de medicamentos. Caso contrário, ele notifica o Médico e/ou o Paciente sobre a falta de estoque.
Entregar Medicamento:

O Farmacêutico prepara os medicamentos solicitados de acordo com as prescrições médicas.
O Farmacêutico verifica novamente o medicamento para garantir que está correto e na quantidade apropriada.
O Farmacêutico entrega o medicamento ao Paciente ou disponibiliza para retirada, conforme a opção escolhida pelo Paciente.
O Farmacêutico registra a entrega do medicamento no sistema.
Realizar Pagamento:

O Paciente acessa o sistema e seleciona a opção para realizar o pagamento.
O Paciente visualiza o valor total a pagar com base nas prescrições médicas solicitadas.
O Paciente escolhe o método de pagamento desejado e fornece as informações necessárias, como detalhes do cartão de crédito.
O sistema processa o pagamento e registra a transação.
Extensões:
Se o Medicamento não estiver disponível em estoque:
O Farmacêutico notifica o Médico e/ou o Paciente sobre a situação e aguarda novas instruções.
Se houver algum problema com o pagamento:
O sistema notifica o Paciente sobre o problema e fornece instruções adicionais para resolver a questão.


# Requisitos não funcionais

## agendamento de consulta
1.Segurança:
As informações do paciente, incluindo detalhes médicos e pessoais, devem ser criptografadas durante a transmissão e armazenadas de forma segura no banco de dados.
As credenciais de login dos usuários devem ser protegidas contra ataques de força bruta e outras formas de tentativas de acesso não autorizado.

2.Usabilidade:
A interface de cadastro e agendamento deve ser intuitiva e fácil de usar, com campos de entrada claramente definidos e instruções explicativas quando necessário.
A interface deve ser responsiva e adaptável a diferentes dispositivos e tamanhos de tela para garantir uma experiência consistente em computadores, tablets e smartphones.

3.Disponibilidade:
O sistema deve estar disponível para acesso 24 horas por dia, 7 dias por semana, com um tempo de inatividade planejado mínimo para manutenção regular.
Deve ser implementada uma estratégia de backup e recuperação de dados para garantir a disponibilidade contínua das informações do paciente em caso de falha do sistema.

4.Manutenção:
O sistema deve ser facilmente atualizável para incluir novos recursos ou corrigir problemas de segurança e desempenho, com um processo de atualização que não interrompa significativamente o funcionamento do sistema.
Deve ser possível realizar backup e restauração de dados de forma rápida e eficiente para evitar perda de informações críticas.
O sistema deve ser capaz de lidar com um aumento no número de consultas e usuários, sem comprometer o desempenho ou a disponibilidade.
Deve ser possível adicionar novos médicos e clínicas ao sistema conforme necessário, sem impacto significativo no tempo de resposta ou na qualidade do serviço.