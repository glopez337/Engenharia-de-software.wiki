# Especificação caso de uso

## agendamento de consulta

<table border="1">
  <tr>
    <th>Identificação</th>
    <th>agendamento de consulta</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Linha 1, Coluna 2</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Linha 2, Coluna 2</td>
  </tr>
  <tr>
    <td>Prioridade</td>
    <td>Linha 3, Coluna 2</td>
  </tr>
  <tr>
    <td>Pré-condição</td>
    <td>Linha 4, Coluna 2</td>
  </tr>
  <tr>
    <td>Pós-condição</td>
    <td>Linha 5, Coluna 2</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>Linha 6, Coluna 2</td>
  </tr>
  <tr>
    <td>Fluxo secundario</td>
    <td>Linha 7, Coluna 2</td>
  </tr>
</table>
<table border="1">
  <tr>
    <th>Identificação</th>
    <th>agendamento de consulta</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Cadastro/Login</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Paciente, Médico</td>
  </tr>
  <tr>
    <td>Pré-condição</td>
    <td>O usuário deve estar registrado no sistema.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O usuário acessa a página de login/cadastro.</li>
        <li>Se o usuário já possui uma conta, ele insere suas credenciais e faz login.</li>
        <li>Se o usuário é novo, ele preenche o formulário de registro com informações pessoais.</li>
        <li>O sistema verifica se os dados fornecidos são válidos.</li>
        <li>Se os dados são válidos, o usuário é registrado no sistema e redirecionado para a página principal.</li>
        <li>Se os dados não são válidos, o sistema exibe uma mensagem de erro e solicita que o usuário corrija as informações.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td></td>
  </tr>
</table>

<table border="1">
  <tr>
    <th>Identificação</th>
    <th>agendamento de consulta</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Cadastrar Agenda</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Médico</td>
  </tr>
  <tr>
    <td>Pré-condição</td>
    <td>Médico deve estar logado no sistema.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O médico acessa a página de gerenciamento de agenda.</li>
        <li>O médico seleciona a opção de adicionar um novo horário de consulta.</li>
        <li>O médico insere as informações da consulta, incluindo data, horário, e qualquer outra informação relevante.</li>
        <li>O sistema verifica se as informações inseridas são válidas.</li>
        <li>Se as informações são válidas, o novo horário de consulta é adicionado à agenda do médico.</li>
        <li>Se as informações não são válidas, o sistema exibe uma mensagem de erro e solicita que o médico corrija as informações.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td></td>
  </tr>
</table>

<table border="1">
  <tr>
    <th>Identificação</th>
    <th>Coluna 2</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Agendar Consulta</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Paciente</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>Paciente deve estar logado no sistema.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O paciente acessa a página de agendamento de consultas.</li>
        <li>O paciente seleciona o médico desejado e o horário disponível na agenda.</li>
        <li>O paciente confirma a marcação da consulta.</li>
        <li>O sistema verifica a disponibilidade do horário selecionado.</li>
        <li>Se o horário está disponível, a consulta é marcada e o paciente recebe uma confirmação.</li>
        <li>Se o horário não está disponível, o sistema exibe uma mensagem informando ao paciente e sugere que ele selecione outro horário.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td></td>
  </tr>
</table>

<table border="1">
  <tr>
    <th>Identificação</th>
    <th>Coluna 2</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Realizar Consulta</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Médico, Paciente</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>Consulta agendada deve existir no sistema.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>No horário marcado, o paciente comparece à consulta.</li>
        <li>O médico acessa a página de consultas agendadas.</li>
        <li>O médico inicia a consulta e registra as informações relevantes, como diagnóstico, prescrições, etc.</li>
        <li>Após a consulta, o médico finaliza o registro da consulta no sistema.</li>
        <li>O sistema marca a consulta como concluída.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td></td>
  </tr>
</table>

<table border="1">
  <tr>
    <th>Identificação</th>
    <th>Coluna 2</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Realizar Pagamento</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Paciente</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>Consulta realizada deve existir no sistema.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O paciente acessa a página de histórico de consultas.</li>
        <li>O paciente seleciona a consulta que deseja pagar.</li>
        <li>O paciente visualiza o valor da consulta e seleciona a opção de pagamento.</li>
        <li>O sistema redireciona o paciente para a página de pagamento, onde ele insere os detalhes do cartão de crédito ou utiliza outro método de pagamento disponível.</li>
        <li>O sistema processa o pagamento e confirma a transação.</li>
        <li>O sistema atualiza o status da consulta como paga.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td></td>
  </tr>
</table>


## Medicamentos

<table border="1">
  <tr>
    <th>Identificação</th>
    <th>Coluna 2</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Prescrever Medicamento</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Médico</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>O paciente deve ter sido consultado pelo médico.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O Médico avalia a condição do paciente.</li>
        <li>Com base na avaliação, o Médico decide prescrever um medicamento.</li>
        <li>O Médico seleciona o medicamento apropriado e define a dosagem.</li>
        <li>O Médico registra a prescrição do medicamento no sistema do paciente.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td></td>
  </tr>
</table>

<table border="1">
  <tr>
    <th>Identificação</th>
    <th>Coluna 2</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Solicitar Medicamento</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Paciente</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>O paciente deve ter uma prescrição médica válida.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O Paciente decide solicitar um medicamento prescrito pelo médico.</li>
        <li>O Paciente vai a uma farmácia ou local autorizado.</li>
        <li>O Paciente apresenta a prescrição médica ao Farmacêutico.</li>
        <li>O Farmacêutico verifica a prescrição e a disponibilidade do medicamento no estoque.</li>
        <li>Se o medicamento estiver disponível, o Farmacêutico fornece o medicamento ao Paciente.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td></td>
  </tr>
</table>

<table border="1">
  <tr>
    <th>Identificação</th>
    <th>Coluna 2</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Conferir Estoque</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Farmacêutico</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O Farmacêutico acessa o sistema de gerenciamento de estoque.</li>
        <li>O Farmacêutico verifica a lista de medicamentos disponíveis.</li>
        <li>O Farmacêutico confere a quantidade em estoque de cada medicamento.</li>
        <li>O Farmacêutico registra qualquer necessidade de reposição de medicamentos em falta.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td></td>
  </tr>
</table>

<table border="1">
  <tr>
    <th>Identificação</th>
    <th>Coluna 2</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Entregar Medicamento</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Farmacêutico</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>O medicamento deve estar disponível no estoque.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O Farmacêutico verifica se o medicamento solicitado pelo Paciente está disponível no estoque.</li>
        <li>Se o medicamento estiver disponível, o Farmacêutico prepara o medicamento para entrega.</li>
        <li>O Farmacêutico entrega o medicamento ao Paciente.</li>
        <li>O Paciente confirma o recebimento do medicamento.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td></td>
  </tr>
</table>

<table border="1">
  <tr>
    <th>Identificação</th>
    <th>Coluna 2</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Realizar Pagamento</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Paciente</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>O medicamento solicitado deve ter sido entregue ao paciente.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O Paciente acessa a página de pagamento.</li>
        <li>O Paciente seleciona o medicamento a ser pago.</li>
        <li>O Paciente fornece as informações de pagamento (por exemplo, cartão de crédito).</li>
        <li>O sistema processa o pagamento.</li>
        <li>O sistema confirma o pagamento e atualiza o status do pedido.</li>
        <li>O Paciente recebe um recibo ou confirmação de pagamento.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td></td>
  </tr>
</table>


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