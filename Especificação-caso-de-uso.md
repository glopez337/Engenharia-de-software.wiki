# Especificação caso de uso
## UC001 - Cadastro
<table border="1">

  <tr>
    <td>Atores</td>
    <td>Paciente e Farmacêutico</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>Acesso à tela inicial do aplicativo</td>
  </tr>
  <tr>
    <td>Pós-condição</td>
    <td>Usuário + Senha cadastrados no sistema</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>Sistema apresenta campos necessários para cadastro</li>
        <li>User insere dados de cadastro</li>
        <li>Sistema efetua o registro das informações em uma fonte de dados</li>
      </ol>
    </td>
  </tr>
</table>


## UC002 - Login

<table border="1">
  <tr>
    <td>Atores</td>
    <td>Paciente e Farmacêutico</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>Cadastro efetuado</td>
  </tr>
  <tr>
    <td>Pós-condição</td>
    <td>Acesso à aplicação</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>Sistema apresenta campos necessários para o login</li>
        <li>User insere dados de login + senha</li>
        <li>Sistema valida login</li>
        <li>Sistema garante o acesso</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td>
      <ol>
        <li>Após validar login, Sistema não encontra correspondências de login com os dados inseridos pelo usuário</li>
        <li>Sistema exibe mensagem de erro (falha de login)</li>
        <li>Sistema valida login</li>
        <li>Sistema retorna à tela inicial de acesso</li>
      </ol>
    </td>
  </tr>
</table>

## UC003 - Solicitar Medicamento

<table border="1">
  
  <tr>
    <td>Atores</td>
    <td>Paciente</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>O paciente deve ter a documentação necessária para solicitação do remédio, como a receita, nos casos onde a mesma se faz obrigatória</td>
  </tr>
  <tr>
    <td>Pós-condição</td>
    <td>O medicamento é solicitado pelo paciente.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O Paciente informa qual medicamento deseja solicitar, bem como sua dosagem/quantidade.</li>
        <li>Sistema valida estoque do medicamento, para realizar a reserva</li>
        <li>Sistema valida a descrição geral do remédio.</li>
        <li>Sistema solicita a receita relacionada.</li>
        <li>Paciente registra receita no aplicativo, via Scan</li>
        <li>Sistema valida receita</li>
        <li>Sistema solicita local de retirada (farmácia ou endereço específico)</li>
        <li>Usuário informa local de retirada</li>
        <li>Sistema exibe sucesso na solicitação, e informa que o pedido aguarda pagamento</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário 1</td>
    <td>
      <ol>
        <li>Após validar bula, sistema informa que o medicamento não requer receita. O fluxo principal segue, sem a necessidade de o paciente efetuar o scan da prescrição</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário 2</td>
    <td>
      <ol>
        <li>Sistema informa que a receita não é válida</li>
        <li>Sistema retorna ao tópico 4 do fluxo principal</li>
      </ol>
    </td>
  </tr>
</table>

### UC004 - Pagamento

<table border="1">
  
  <tr>
    <td>Atores</td>
    <td>Paciente</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>Medicamento solicitado e reservado.</td>
  </tr>
  <tr>
    <td>Pós-condição</td>
    <td>O status do pagamento pelo medicamento é atualizado para "pago".</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O paciente acessa a página de pagamentos</li>
        <li>O paciente visualiza pagamentos pendentes</li>
        <li>O paciente visualiza o valor e seleciona a opção de pagamento.</li>
        <li>O sistema redireciona o paciente para a página de pagamento</li>
        <li>O sistema gera fatura </li>
        <li>O sistema solicita dados de pagamento do paciente</li>
        <li>O sistema processa o pagamento </li>
        <li>O sistema gera comprovante de pagamento</li>
        <li>O sistema atualiza o status para pago.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Fluxo secundário</td>
    <td>
      <ol>
        <li>Após processar o pagamento, sistema informa que houve falha no pagamento</li>
        <li>Sistema retorna ao tópico 5 do fluxo principal</li>
      </ol>
    </td>
  </tr>

</table>

### UC005 - Separar Medicamentos Listados na Receita

<table border="1">
 
  <tr>
    <td>Atores</td>
    <td>Farmacêutico</td>
  </tr>
  <tr>
    <td>Pré-condições</td>
    <td>Pedido já solicitado e pagamento aprovado</td>
  </tr>
  <tr>
    <td>Pós-condição</td>
    <td>O farmacêutico separa as demandas solicitadas via receita.</td>
  </tr>
  <tr>
    <td>Fluxo principal</td>
    <td>
      <ol>
        <li>O Farmacêutico acessa o sistema de gerenciamento de estoque.</li>
        <li>O Farmacêutico visualiza os registros/receitas solicitados.</li>
        <li>O Farmacêutico separa os medicamentos conforme prescrição</li>
        <li>O Farmacêutico verifica e atualiza a lista de medicamentos disponíveis, conforme necessidade.</li>
        <li>Sistema processa informações inseridas pelo farmacêutico, referente a disponibilidade de produtos</li>
      </ol>
    </td>
  </tr>

</table>







