# Requisitos de usuário (Histórias)

#### Agendamento de Consulta<br>
H1: Como paciente , eu posso fazer o cadastro e login para marcar minha consulta.<br>
H2: Como médico , eu posso fazer o cadastro e login para cadastrar minha agenda.<br>
H3: Como médico, eu posso fazer o cadastro da minha agenda para o paciente marcar sua consulta.<br>
H4: Como paciente , eu posso agendar minha consulta com base na agenda do médico, para receber meu diagnóstico.<br>
H5: Como paciente , eu posso realizar o pagamento para pagar minha consulta.<br>

#### Gestão de medicamento

H6: Como paciente, eu posso solicitar meus medicamentos para para retira-los depois.<br>
H7: Como farmacêutico, eu posso conferir o estoque para reservar os medicamentos do paciente.<br>
H8: Como paciente , eu posso realizar o pagamento para pagar meus medicamentos.<br>

#### Acompanhamento de histórico de vacinação<br>

H9: Como paciente , eu posso apresentar minha carteira de vacinação para um profissional da saúde conferir meu histórico.<br>
H10: Como profissional da saúde, eu posso conferir o histórico de vacinação do paciente para indicar vacinas a serem tomadas.<br>
H11: Como paciente , eu visualizar o cronograma das minhas vacinas para saber as próximas vacinas a serem tomadas.<br>

# Critérios de aceite<br>

H1:<br>

* O paciente deve ser capaz de fornecer informações necessárias para o cadastro, como nome, data de nascimento, e-mail e senha.<br>
* O sistema deve verificar se as credenciais de login estão corretas e permitir o acesso apenas a usuários cadastrados.<br>
* Após o login, o paciente deve ter acesso às funcionalidades relacionadas ao sistema.<br>

H2:<br>

* O médico deve fornecer informações necessárias para o cadastro, como nome, especialidade, e-mail e senha.<br>
* O sistema deve verificar se as credenciais de login do médico estão corretas e permitir o acesso apenas a médicos cadastrados.<br>
* Após o login, o médico deve ter acesso às funcionalidades relacionadas ao cadastro da agenda.<br>

H3:<br>

* O médico deve ser capaz de inserir informações sobre sua agenda, incluindo os dias disponíveis e os horários de atendimento.<br>
* O sistema deve permitir que o médico visualize e atualize sua agenda conforme necessário.<br>
* Após o cadastro da agenda, o sistema deve disponibilizar as informações para que os pacientes possam agendar consultas.<br>

H4:<br> 

* O paciente não pode verificar a agenda do médico se não selecionar o médico que realizará a consulta.<br>
* O sistema encontrando o médico deve disponibilizar os dias e horários disponíveis.<br>
* O sistema não encontrado datas disponíveis deve indicar que a agenda do médico está cheia.<br>

H5:<br>

* Após a consulta ser realizada com sucesso, o sistema deve solicitar o pagamento da mesma.<br>
* O sistema deve ter opções de pagamento disponíveis, como cartão de crédito, transferência bancária, pix, entre outros.<br>
* O sistema deve processar o pagamento de forma segura e fornecer um comprovante ao paciente.<br>

H6:<br>

* O paciente deve ser capaz de solicitar medicamentos através do sistema, especificando os medicamentos desejados.<br>
* O sistema deve registrar o pedido do paciente e notificar o farmacêutico sobre a solicitação.<br>
* O paciente deve receber uma confirmação do pedido e instruções sobre como proceder para retirar os medicamentos.<br>

H7:<br>

* O farmacêutico deve ter acesso ao sistema para conferir os medicamentos necessários para o paciente e para verificar estoque de medicamentos disponíveis.<br>
* O sistema deve permitir que o farmacêutico reserve os medicamentos solicitados pelos pacientes.<br>
* Caso o medicamento não tenha no estoque, o sistema deve permitir que o farmacêutico notifique o paciente.<br>

H8:<br>

* O sistema deve ter opções de pagamento disponíveis, como cartão de crédito, transferência bancária, pix, entre outros.<br>
* O sistema deve processar o pagamento de forma segura e fornecer um comprovante ao paciente.<br>
* Após o pagamento ser realizado com sucesso, o sistema deve confirmar a reserva dos medicamentos.<br>

H9:<br>

* O paciente deve ser capaz de visualizar e apresentar sua carteira de vacinação digital através do sistema.<br>
* O sistema deve permitir que um profissional de saúde acesse e revise o histórico de vacinação do paciente.<br>

H10:<br>

* O profissional de saúde deve ter acesso ao sistema para consultar o histórico de vacinação do paciente.<br>
* O sistema deve fornecer informações claras sobre as vacinas já tomadas pelo paciente e as que ainda são necessárias.<br>
* Com base no histórico de vacinação do paciente, o profissional  de saúde deve sugerir quais vacinas são recomendadas.<br>

H11:<br>

* O paciente deve ser capaz de visualizar um cronograma das vacinas já tomadas e das próximas a serem tomadas.<br>
* O sistema deve apresentar as informações de forma clara e organizada, indicando as datas das próximas vacinas.<br>
* O paciente deve receber lembretes ou notificações sobre as próximas vacinas a serem tomadas, de acordo com o cronograma.<br>


3. Definir o escopo inicial do projeto: backlog do produto: funcionalidades devidamente identificadas e priorizadas.

<table border="1">
  <tr>
    <th>ID</th>
    <th>Funcionalidade</th>
    <th>Descrição história</th>
    <th>Prioridade</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Cadastrar Paciente</td>
    <td>Como paciente , eu posso fazer o cadastro e login para marcar minha consulta.</td>
    <td>Muito Alta</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Cadastrar Médicos</td>
    <td>Como médico , eu posso fazer o cadastro e login para cadastrar minha agenda.</td>
    <td>Média</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Cadastrar Agenda</td>
    <td>Como médico, eu posso fazer o cadastro da minha agenda para o paciente marcar sua consulta.</td>
    <td>Média</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Agendar consulta</td>
    <td>Como paciente , eu posso agendar minha consulta com base na agenda do médico, para receber meu diagnóstico.</td>
    <td>Muito Alta</td>
  </tr>
  <tr>
    <td>5</td>
    <td>Solicitar Medicamento</td>
    <td>Como paciente, eu posso solicitar meus medicamentos para para retira-los depois.</td>
    <td>Muito Alta</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Conferir Estoque</td>
    <td>Como paciente, eu posso solicitar meus medicamentos para para retira-los depois.</td>
    <td>Média</td>
  </tr>
  <tr>
    <td>7</td>
    <td>Atualizar Estoque</td>
    <td> Como farmacêutico, eu posso conferir o estoque para reservar os medicamentos do paciente.</td>
    <td>Muito Alta</td>
  </tr>
  <tr>
    <td>8</td>
    <td>Apresentar Carteirinha</td>
    <td> Como paciente , eu posso apresentar minha carteira de vacinação para um profissional da saúde conferir meu histórico.</td>
    <td>Média</td>
  </tr>
  <tr>
    <td>9</td>
    <td>Conferir Histórico</td>
    <td>Como profissional da saúde, eu posso conferir o histórico de vacinação do paciente para indicar vacinas a serem tomadas.</td>
    <td>Média</td>
  </tr>
  <tr>
    <td>10</td>
    <td>Exibir status das Vacinas</td>
    <td>Como paciente , eu visualizar o cronograma das minhas vacinas para saber as próximas vacinas a serem tomadas.</td>
    <td>Alta</td>
  </tr>
  <tr>
    <td>11</td>
    <td>Realizar Pagamento</td>
    <td> Como paciente , eu posso realizar o pagamento para pagar minha consulta.</td>
    <td>Muito Alta</td>
  </tr>
</table>