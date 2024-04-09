# AS IS
## Agendamento de consultas médicas
![](https://github.com/glopez337/Engenharia-de-software/blob/main/Agedamento.png)
## Gestão de medicamentos - Compra, lembrete
![](https://raw.githubusercontent.com/glopez337/Engenharia-de-software/main/diagramas/as%20is_medicamento.drawio.png)
## Acompanhamento de histórico de vacinação
![](https://github.com/glopez337/Engenharia-de-software/blob/main/diagramas/as_is_historico_de_vacina%C3%A7%C3%A3o.drawio.png)

# TO BE

## Agendamento de consultas médicas
![](https://github.com/glopez337/Engenharia-de-software/blob/main/diagramas/Processo_To_Be_Agendamento.drawio.png)

Nome: Realizar login<br>
Dado de entrada: N/A<br>
Detalhamento: O usuário realizará o login no nosso sistema.<br>
Dado de saída: N/A<br>

Nome: Se Cadastrar no sistema<br>
Dado de entrada: N/A<br>
Detalhamento: O usuário realizará o cadastro no nosso sistema.<br>
Dado de saída: N/A<br>

Nome: Verificar agenda do médico<br>
Dado de entrada: Agenda do médico<br>
Detalhamento: O sistema irá visualizar e enviar a agenda do médico para o paciente.<br>
Dado de saída: N/A<br>

Nome: Solicitar Consulta<br>
Dado de entrada: Agenda do Médico<br>
Detalhamento: O paciente poderá solicitar uma consulta com base na agenda do médico.<br>
Dado de saída: N/A<br>

Nome: Escolher uma data disponível<br>
Dado de entrada: Agenda do Médico<br>
Detalhamento: O paciente escolherá a data da consulta com base na agenda do médico.<br>
Dado de saída: N/A<br>

Nome: Agendar consulta<br>
Dado de entrada: Data e horário que o usuário quer marcar a consulta.<br>
Detalhamento: O sistema irá agendar a consulta do paciente com base na data e horário escolhido pelo mesmo.<br>
Dado de saída: N/A<br>

Nome: Cadastrar Agenda de consulta<br>
Dado de entrada: N/A<br>
Detalhamento: O médico irá cadastrar seus horários disponíveis para consulta.<br>
Dado de saída: Agenda do médico.<br>

Nome: Realizar consulta<br>
Dado de entrada: N/A<br>
Detalhamento: O médico realizará a consulta no paciente.<br>
Dado de saída: N/A<br>

Nome: Emitir Fatura para pagamento<br>
Dado de entrada: N/A<br>
Detalhamento: O sistema irá emitir uma fatura para pagamento da consulta.<br>
Dado de saída: Fatura para pagamento da consulta<br>

Nome: Comparecer a consulta<br>
Dado de entrada: N/A<br>
Detalhamento: O paciente irá comparecer a consulta para ser avaliado pelo médico.<br>
Dado de saída: N/A<br>

Nome: Realizar Pagamento<br>
Dado de entrada: Fatura para pagamento da consulta<br>
Detalhamento: O paciente realizará o pagamento referente a consulta.<br>
Dado de saída: N/A<br>

Nome: Enviar a fatura para o convênio<br>
Dado de entrada: Fatura para pagamento da consulta<br>
Detalhamento: O sistema enviará a fatura para o convênio realizar o pagamento.<br>
Dado de saída: N/A<br>

## Gestão de medicamentos - Compra, lembrete
![](https://github.com/glopez337/Engenharia-de-software/blob/main/diagramas/to_be_medicamento.drawio.png)

Nome: Fornece Prescrição com base na necessidade<br>
Dado de entrada: N/A<br>
Detalhamento: O médico prescreverá remédios com base no diagnóstico do paciente.<br>
Dado de saída: Prescrição do Medicamento<br>

Nome: Aponta necessidade em medicamento<br>
Dado de entrada: N/A<br>
Detalhamento: O paciente decidirá se irá comprar o medicamento.<br>
Dado de saída: N/A<br>

Nome: Solicita medicamento<br>
Dado de entrada: N/A<br>
Detalhamento: O paciente irá solicitar o medicamento no nosso sistema.<br>
Dado de saída: N/A<br>

Nome: Emite Fatura<br>
Dado de entrada: N/A<br>
Detalhamento: O sistema irá emitir uma fatura para pagamento do medicamento.<br>
Dado de saída: Fatura para pagamento do medicamento.<br>

Nome: Realiza Pagamento<br>
Dado de entrada: Fatura para pagamento do medicamento.<br>
Detalhamento: O usuário irá realizar o pagamento da fatura do medicamento.<br>
Dado de saída: N/A<br>

Nome: Disponibiliza medicamento<br>
Dado de entrada: Pagamento da fatura do medicamento.<br>
Detalhamento: O farmacêutico ira pegar o medicamento e reservar para o paciente.<br>
Dado de saída: Medicamento.<br>

Nome: Retira Medicamento<br>
Dado de entrada: N/A<br>
Detalhamento: O paciente irá retirar o medicamento na farmácia.<br>
Dado de saída: Medicamento<br>

## Acompanhamento de histórico de vacinação
![](https://github.com/glopez337/Engenharia-de-software/blob/main/diagramas/to_be_historico_de_vacina%C3%A7%C3%A3o.drawio.png)

Nome: Consultar histórico de vacinação<br>
Dado de entrada: N/A<br>
Detalhamento: O paciente solicitará a consulta do seu histórico de vacinação.<br>
Dado de saída: N/A<br>

Nome: Conferir se tem login<br>
Dado de entrada: N/A<br>
Detalhamento: O sistema irá verificar se o usuário está logado ou possui login.<br>
Dado de saída: N/A<br>

Nome: Pedir Cadastro do paciente<br>
Dado de entrada: N/A<br>
Detalhamento: O sistema solicitará para o paciente realizar seu cadastro.<br>
Dado de saída: N/A<br>

Nome: Fazer Login<br>
Dado de entrada: N/A<br>
Detalhamento: O paciente irá logar no sistema.<br>
Dado de saída: N/A<br>

Nome: Consultar histórico de vacina e visualiza vacinas necessárias<br>
Dado de entrada: N/A<br>
Detalhamento: O paciente irá consultar seu histórico de vacinação e irá ver quais as vacinas que ele ainda não tomou.<br>
Dado de saída: N/A<br>

## Melhorias: As Is -> To Be

Para agendamento de consulta, o sistema passa a:
> Verificar agenda do médico<br>
> Agendar consulta <br>
> Emitir fatura para pagamento<br>
> Enviar fatura para o convênio<br>

Para prescrição de medicamentos, o sistema passa a:
> Emissão de fatura <br>

Para acompanhamento de vacinas, o sistema passa a:
> Verificação de Carteirinha <br>
> Exibir vacinas pendentes <br>