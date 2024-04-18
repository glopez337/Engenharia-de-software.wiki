## 📌 Operações candidatas a serviços - [Processo To Be](https://github.com/glopez337/Engenharia-de-software/wiki/MODELAGEM:-AS-IS-&-TO-BE)

### Agendamento de Consulta

* Verificar agenda do médico
* Agendar consulta
* Emitir Fatura
* Enviar Fatura pro Convênio

### Gestão de Medicamentos
* Verificar prescrição do usuário, feita via scan
* Reserva medicamento
* Emitir fatura

## 📌  Operações candidatas a serviços - [Casos de Uso](https://github.com/glopez337/Engenharia-de-software/wiki/MODELAGEM:-AS-IS-&-TO-BE)

### Agendamento de Consulta
**Operação de Login/Cadastro:**<br>
Esta operação envolve a página de login/cadastro, onde o usuário pode acessar ou criar uma conta.<br><br>

**Operação de Autenticação de Usuário:**<br>
Esta operação inclui verificar se o usuário já possui uma conta (login e senha) e autenticá-lo no sistema.
<br><br>
**Operação de Registro de Novo Usuário:**<br>

Esta operação abrange o preenchimento do formulário de registro por parte de um usuário novo no sistema.<br><br>

**Operação de Validação de Dados:**<br>

Após o usuário fornecer seus dados (login, senha, informações de registro), o sistema verifica se esses dados são válidos.<br>
**Operação de Redirecionamento:**<br>

Se os dados fornecidos forem válidos, o usuário é registrado no sistema e redirecionado para a página principal.<br><br>

**Operação de Exibição de Mensagem de Erro:**<br>

Se os dados não forem válidos, o sistema exibe uma mensagem de erro e solicita que o usuário preencha novamente o login e a senha.<br><br>

***


**Operação de Acesso à Página de Gerenciamento de Agenda:**<br>
Esta operação envolve o médico acessando a página específica no sistema para gerenciar sua agenda de consultas.<br><br>

**Operação de Adicionar Novo Horário de Consulta:**<br>
O médico seleciona a opção de adicionar um novo horário de consulta na sua agenda.<br><br>

**Operação de Inserção de Informações da Consulta:**<br>
O médico insere as informações necessárias para o novo horário de consulta, como data e horário.<br><br>

**Operação de Validação de Informações:**<br>
O sistema verifica se as informações inseridas pelo médico são válidas, como datas e horários disponíveis.<br><br>

**Operação de Disponibilização do Novo Horário na Agenda:**<br>
Se as informações são válidas, o novo horário de consulta é disponibilizado na agenda do médico.<br><br>

**Operação de Exibição de Mensagem de Erro:**<br>
Se as informações não são válidas, o sistema exibe uma mensagem de erro e solicita que o médico corrija as informações antes de prosseguir.<br><br>

***

**Operação de Acesso à Página de Agendamento de Consultas:**<br>
O paciente acessa a página específica no sistema para agendar consultas médicas.


**Operação de Seleção de Médico e Horário Disponível:**<br>
O paciente seleciona o médico desejado e escolhe um horário disponível na agenda do médico para a consulta.<br><br>

**Operação de Confirmação da Marcação da Consulta:**<br>
O paciente confirma a marcação da consulta após selecionar o médico e o horário desejado.<br><br>

**Operação de Verificação de Disponibilidade do Horário:**<br>
O sistema verifica se o horário selecionado pelo paciente está disponível na agenda do médico.<br><br>

**Operação de Marcação da Consulta e Envio de Confirmação:**<br>
Se o horário está disponível, a consulta é marcada e o paciente recebe uma confirmação da marcação.<br><br>

**Operação de Exibição de Mensagem de Indisponibilidade:**<br>
Se o horário não está disponível, o sistema exibe uma mensagem informando ao paciente e sugere que ele selecione outro horário disponível.<br><br>

***

**Operação de Acesso à Página de Pagamentos:**<br>
O paciente acessa a página específica no sistema para realizar pagamentos relacionados às consultas médicas.<br><br>

**Operação de Visualização de Pagamentos Pendentes:**<br>
O paciente visualiza os pagamentos pendentes relacionados às consultas realizadas.<br><br>

**Operação de Visualização do Valor e Seleção de Opção de Pagamento:**<br>
O paciente visualiza o valor do pagamento pendente e seleciona a opção de pagamento desejada (cartão de crédito, boleto bancário, etc.)<br><br>

**Operação de Redirecionamento para a Página de Pagamento:**<br>
O sistema redireciona o paciente para a página específica do meio de pagamento escolhido para concluir a transação.<br><br>

**Operação de Processamento do Pagamento e Confirmação da Transação**<br>
O sistema processa o pagamento realizado pelo paciente e confirma a transação após receber a confirmação do meio de pagamento utilizado.<br><br>

**Operação de Atualização do Status do Pagamento para "Pago":**<br>
Após a confirmação da transação, o sistema atualiza o status do pagamento relacionado à consulta para "pago" no sistema.<br><br>

***

### Prescrição de Medicamento

**Operação de Decisão do Medicamento Prescrito:**<br>
O paciente decide qual medicamento prescrito pelo médico deseja solicitar.<br><br>

**Operação de Acesso ao Sistema de Gerenciamento de Estoque:**<br>
O farmacêutico acessa o sistema específico no qual é realizado o gerenciamento de estoque de medicamentos.<br><br>


**Operação de Verificação e Atualização da Lista de Medicamentos Disponíveis:**<br>
O farmacêutico verifica a lista de medicamentos disponíveis no estoque e realiza atualizações, se necessário, para refletir as informações mais recentes sobre a disponibilidade dos medicamentos.<br><br>

## 📌  Operações candidatas a serviço do projeto

* Operação de Login/Cadastro
* Operação de Autenticação de Usuário
* Operação de Registro de Novo Usuário
* Operação de Validação de Dados
* Operação de Redirecionamento (para página principal ou de erro)
* Operação de Acesso à Página de Gerenciamento de Agenda
* Operação de Adicionar Novo Horário de Consulta
* Operação de Inserção de Informações da Consulta
* Operação de Validação de Informações
* Operação de Disponibilização do Novo Horário na Agenda
* Operação de Exibição de Mensagem de Erro (para validação)
* Operação de Acesso à Página de Agendamento de Consultas
* Operação de Seleção de Médico e Horário Disponível
* Operação de Confirmação da Marcação da Consulta
* Operação de Verificação de Disponibilidade do Horário
* Operação de Marcação da Consulta e Envio de Confirmação
* Operação de Exibição de Mensagem de Indisponibilidade
* Operação de Acesso à Página de Pagamentos
* Operação de Visualização de Pagamentos Pendentes
* Operação de Visualização do Valor e Seleção de Opção de Pagamento
* Operação de Redirecionamento para a Página de Pagamento
* Operação de Processamento do Pagamento e Confirmação da Transação
* Operação de Atualização do Status do Pagamento para "Pago"
* Operação de Decisão do Medicamento Prescrito
* Operação de Acesso ao Sistema de Gerenciamento de Estoque
* Operação de Verificação e Atualização da Lista de Medicamentos Disponíveis

## 📌  Serviços candidatos do projeto: Entidade, Tarefa, Utilitários

### Agendamento de Consultas Médicas

### Entidade:<br>
**Serviço Usuários:**

* Operação de Login/Cadastro
* Operação de Autenticação de Usuário
* Operação de Registro de Novo Usuário
* Operação de Validação de Dados
* Operação de Redirecionamento (para página principal ou de erro)<br>


**Serviço Agenda:**

* Operação de Acesso à Página de Gerenciamento de Agenda
* Operação de Adicionar Novo Horário de Consulta
* Operação de Inserção de Informações da Consulta
* Operação de Validação de Informações
* Operação de Disponibilização do Novo Horário na Agenda
* Operação de Exibição de Mensagem de Erro (para validação)<br>


**Serviço Consultas:**

* Operação de Acesso à Página de Agendamento de Consultas
* Operação de Seleção de Médico e Horário Disponível
* Operação de Confirmação da Marcação da Consulta
* Operação de Verificação de Disponibilidade do Horário
* Operação de Marcação da Consulta e Envio de Confirmação
* Operação de Exibição de Mensagem de Indisponibilidade<br>

### Tarefa e Utilitários

**Serviço Gestão de Pagamentos:**

* Operação de Acesso à Página de Pagamentos
* Operação de Visualização de Pagamentos Pendentes
* Operação de Visualização do Valor e Seleção de Opção de Pagamento
* Operação de Redirecionamento para a Página de Pagamento
* Operação de Processamento do Pagamento e Confirmação da Transação
* Operação de Atualização do Status do Pagamento para "Pago"<br>


**Serviço Prescrição e Gestão de Medicamentos:**

* Operação de Decisão do Medicamento Prescrito
* Operação de Acesso ao Sistema de Gerenciamento de Estoque
* Operação de Verificação e Atualização da Lista de Medicamentos Disponíveis

## 📌 Análise de gaps 
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/gvendra/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/gvendra/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">


Serviço Candidato | Operação Candidata | Cenários de Reuso
-- | -- | --
Usuários | Operação de Login/Cadastro | Operação   realizada por um serviço
Usuários | Operação de   Autenticação de Usuário | Operação realizada por um serviço
Usuários | Operação de Registro de Novo Usuário | Operação   realizada por um serviço
Usuários | Operação de   Validação de Dados | Operação realizada por um serviço
Usuários | Operação de Redirecionamento (para página   principal ou de erro) | Operação   realizada por um serviço
Agenda | Operação de Acesso à   Página de Gerenciamento de Agenda | Operação   realizada por um serviço
Agenda | Operação de Adicionar Novo Horário de   Consulta | Operação   realizada por um serviço
Agenda | Operação de Inserção   de Informações da Consulta | Operação realizada por um serviço
Agenda | Operação de Validação de Informações | Operação   realizada por um serviço
Agenda | Operação de   Disponibilização do Novo Horário na Agenda | Operação realizada por um serviço
Agenda | Operação de Exibição de Mensagem de Erro   (para validação) | Operação   realizada por um serviço
Consultas | Operação de Acesso à   Página de Agendamento de Consultas | Operação realizada por um serviço
Consultas | Operação de Seleção de Médico e Horário   Disponível | Operação   realizada parcialmente por um serviço
Consultas | Operação de   Confirmação da Marcação da Consulta | Operação realizada por um serviço
Consultas | Operação de Verificação de Disponibilidade   do Horário | Operação   realizada parcialmente por um serviço
Consultas | Operação de Marcação   da Consulta e Envio de Confirmação | Operação realizada por um serviço
Consultas | Operação de   Exibição de Mensagem de Indisponibilidade | Operação   realizada parcialmente por um serviço



</body>

</html>
