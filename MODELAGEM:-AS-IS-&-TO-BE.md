[Controle de Versionamento de Diagramas](https://github.com/glopez337/Engenharia-de-software/tree/main/diagramas)<br><br>
# AS IS
![](https://raw.githubusercontent.com/glopez337/Engenharia-de-software/main/diagramas/as%20is_medicamento.drawio.png)


# TO BE 
![](https://raw.githubusercontent.com/glopez337/Engenharia-de-software/main/diagramas/to_be_v2.png)


## Tarefas 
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


## Melhorias: As Is -> To Be


Para prescrição de medicamentos, o sistema passa a:
> Verifica prescrição <br>
> Reserva medicamento <br>
> Emissão de fatura <br>

