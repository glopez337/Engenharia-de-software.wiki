## 📌 Operações candidatas a serviços - [Processo To Be](https://github.com/glopez337/Engenharia-de-software/wiki/MODELAGEM:-AS-IS-&-TO-BE)

* Verificar prescrição do usuário, feita via scan
* Reserva medicamento
* Emitir fatura

## 📌  Operações candidatas a serviços - [Casos de Uso](https://github.com/glopez337/Engenharia-de-software/wiki/MODELAGEM:-AS-IS-&-TO-BE)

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


### Entidade:<br>
**Serviço Usuários:**

* Operação de Login/Cadastro
* Operação de Autenticação de Usuário
* Operação de Registro de Novo Usuário
* Operação de Validação de Dados
* Operação de Redirecionamento (para página principal ou de erro)<br>

### Tarefa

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
