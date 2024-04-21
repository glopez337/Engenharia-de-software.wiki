# Requisitos de usuário (Histórias)



**H1 - Cadastro:** Como usuário, quero poder efetuar meu cadastro corretamente, para que eu possa acessar a plataforma com meus registros salvos<br>
**H2 - Login:** Como usuário, eu posso ter meu acesso garantido ao sistema, após inserir minhas credenciais de acesso <br>
**H3 - Solicitar medicamento:** Como paciente, eu posso solicitar meus medicamentos para para retira-los depois.<br>
**H4 - Separar produtos:** Como farmacêutico, eu posso conferir o estoque para reservar os medicamentos do paciente.<br>
**H5 - Realizar pagamento:** Como paciente , eu posso realizar o pagamento para pagar meus medicamentos.<br>


# Critérios de aceite<br>

H1:<br>
* O usuário deve inserir dados válidos, de acordo com as regras do sistema
* O sistema deve estar apto a registrar os dados, uma vez que válidos.

H2:<br>
* O sistema deve estar apto a autenticar e autorizar o usuário com base em seu registro
* O sistema deve estar apto a validar as informações de login inseridas pelo usuário

H3:<br>

* O paciente deve ser capaz de solicitar medicamentos através do sistema, especificando os medicamentos desejados.<br>
* O sistema deve registrar o pedido do paciente e notificar o farmacêutico sobre a solicitação.<br>
* O paciente deve receber uma confirmação do pedido e instruções sobre como proceder para retirar os medicamentos.<br>

H4:<br>

* O farmacêutico deve ter acesso ao sistema para conferir os medicamentos necessários para o paciente e para verificar estoque de medicamentos disponíveis.<br>
* O sistema deve permitir que o farmacêutico reserve os medicamentos solicitados pelos pacientes.<br>
* Caso o medicamento não tenha no estoque, o sistema deve permitir que o farmacêutico notifique o paciente.<br>

H5:<br>

* O sistema deve ter opções de pagamento disponíveis, como cartão de crédito, transferência bancária, pix, entre outros.<br>
* O sistema deve processar o pagamento de forma segura e fornecer um comprovante ao paciente.<br>
* Após o pagamento ser realizado com sucesso, o sistema deve confirmar a reserva dos medicamentos.<br>


# Product Backlog

<table border="1">
  <tr>
    <th>ID</th>
    <th>Funcionalidade</th>
    <th>Descrição história</th>
    <th>Prioridade</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Cadastro Usuário</td>
    <td>Como usuário, quero poder efetuar meu cadastro corretamente.</td>
    <td>Muito Alta</td>
  </tr>
  
  <tr>
    <td>2</td>
    <td>Login Usuário</td>
    <td>Como usuário, eu posso ter meu acesso garantido ao sistema, após inserir minhas credenciais de acesso</td>
    <td>Muito Alta</td>
  </tr>  
  <tr>
    <td>3</td>
    <td>Solicitar Medicamento</td>
    <td>Como paciente, eu posso solicitar meus medicamentos para para retira-los depois.</td>
    <td>Alta</td>
  </tr>

  <tr>
    <td>4</td>
    <td>Atualizar Estoque</td>
    <td> Como farmacêutico, eu posso conferir o estoque para reservar os medicamentos do paciente.</td>
    <td>Média</td>
  </tr>  
  
  <tr>
    <td>5</td>
    <td>Realizar Pagamento</td>
    <td> Como paciente , eu posso realizar o pagamento para pagar meu medicamento.</td>
    <td>Muito Alta</td>
  </tr>
</table>