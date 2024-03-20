# Especificação caso de uso

<table border="1">
  <tr>
    <th>Identificação</th>
    <th>Função</th>
  </tr>
  <tr>
    <td>AC1</td>
    <td>Cadastro/Login</td>
  </tr>
  <tr>
    <td>AC2</td>
    <td>Cadastrar Agenda</td>
  </tr>
  <tr>
    <td>AC3</td>
    <td>Agendar Consulta</td>
  </tr>
  <tr>
    <td>UG1</td>
    <td>Realizar Pagamento</td>
  </tr>
  <tr>
    <td>MD1</td>
    <td>Solicitar Medicamento</td>
  </tr>
  <tr>
    <td>MD2</td>
    <td>Conferir Estoque</td>
  </tr>
  <tr>
    <td>HV1</td>
    <td>Apresentar Carteirinha</td>
  </tr>
<tr>
    <td>HV2</td>
    <td>Conferir Histórico</td>
  </tr>
<tr>
    <td>HV3</td>
    <td>Visualizar Vacina Pendentes</td>
  </tr>

</table>






<table border="1">
  <tr>
    <th>Identificação</th>
    <th>AC1</th>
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
    <td></td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O usuário acessa a página de login/cadastro.</li>
        <li>Se o usuário já possui uma conta, ele insere login e senha.</li>
        <li>Se o usuário é novo, ele preenche o formulário de registro.</li>
        <li>O sistema verifica se os dados fornecidos são válidos.</li>
        <li>Se os dados são válidos, o usuário é registrado no sistema e redirecionado para a página principal.</li>
        <li>Se os dados não são válidos, o sistema exibe uma mensagem de erro e solicita que o usuário preencha login e senha novamente.</li>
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
    <th>AC2</th>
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
    <td>Médico deve estar cadastrado no sistema.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O médico acessa a página de gerenciamento de agenda.</li>
        <li>O médico seleciona a opção de adicionar um novo horário de consulta.</li>
        <li>O médico insere as informações da consulta(data e horário).</li>
        <li>O sistema verifica se as informações inseridas são válidas.</li>
        <li>Se as informações são válidas, o novo horário de consulta é disponibilizado na agenda do médico.</li>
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
    <th>AC3</th>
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
    <td>Paciente deve estar cadastrado no sistema.</td>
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
    <th>UG1</th>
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
    <td>Consulta deve ter sido realizada.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O paciente acessa a página de pagamentos</li>
        <li>O paciente visualiza pagamentos pendentes</li>
        <li>O paciente visualiza o valor e seleciona a opção de pagamento.</li>
        <li>O sistema redireciona o paciente para a página de pagamento</li>
        <li>O sistema processa o pagamento e confirma a transação.</li>
        <li>O sistema atualiza o status para pago.</li>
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
    <th>MD1</th>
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
        <li>O Paciente decide o medicamento prescrito pelo médico.</li>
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
    <th>MD2</th>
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
        <li>O Farmacêutico verifica e atualiza a lista de medicamentos disponíveis.</li>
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
    <th>HV1</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Apresentar carteirinha</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Paciente</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>Se o usuário já tem a carteirinha de vacinação cadastrada ele visualiza o histórico</li>
        <li>Se o usuário não tem a carteirinha de vacinação cadastrada ele digitaliza a carteirinha</li>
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
    <th>HV2</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Conferir Histórico</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Profissional da Saúde</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>Ter a carteirinha cadastrada</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O profissional analisa a os dados da carteirinha e a idade do paciente</li>
        <li>Sinaliza as vacinas pendentes</li>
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
    <th>HV3</th>
  </tr>
  <tr>
    <td>Função</td>
    <td>Conferir Estoque</td>
  </tr>
  <tr>
    <td>Atores</td>
    <td>Paciente</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td></td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O paciente visualiza o histórico e as vacinas pendentes</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td></td>
  </tr>
</table>



