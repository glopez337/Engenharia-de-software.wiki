## 🖼 Operações candidatas a serviços - [Processo To Be](https://github.com/glopez337/Engenharia-de-software/wiki/MODELAGEM:-AS-IS-&-TO-BE)

* Verificar prescrição do usuário, feita via scan
* Reserva medicamento
* Emitir fatura

## 🖼  Operações candidatas a serviços - [Casos de Uso](https://github.com/glopez337/Engenharia-de-software/wiki/Casos-de-Uso)

* Sistema apresenta campos necessários para cadastro
* Sistema efetua o registro das informações em uma fonte de dados
* Sistema apresenta campos necessários para o login
* Sistema valida login
* Sistema garante o acesso
* Sistema exibe mensagem de erro (falha de login)
* Sistema valida estoque do medicamento, para realizar a reserva
* Sistema valida a descrição geral do remédio.
* Sistema valida receita
* Após validar bula, sistema informa que o medicamento não requer receita
* Sistema informa que a receita não é válida
* Sistema gera fatura
* O sistema solicita dados de pagamento do paciente
* O sistema processa o pagamento
* Sistema gera comprovante de pagamento
* Após processar o pagamento, sistema informa que houve falha no pagamento
* Sistema processa informações inseridas pelo farmacêutico, referente a disponibilidade de produtos

***

## 📌  Operações candidatas a serviço do projeto

* Cadastrar Usuário
* Garantir acesso do usuário à aplicação
* Validar informações do usuário
* Validar estoque de medicamentos
* Validar descrição geral do medicamento
* Validar receita
* Reservar medicamento
* Atualizar informações de disponibilidade de produtos
* Gerar comprovante
* Processar pagamento
* Gerar fatura

## 📌  Serviços candidatos do projeto: Entidade, Tarefa, Utilitários


### 👤 Entidade:<br>
> **<<Serviço Paciente>>**
> * Obter Paciente pelo Nome
> * Inserir Paciente

> **<<Serviço Farmacêutico>>**
> * Inserir Farmacêutico

> **<<Serviço Medicamento>>**
> * Inserir Medicamento
> * Deletar Medicamento

> **<<Serviço Receita>>**
> * Inserir Receita

### 📝 Tarefa

> **<<Serviço Gerar Pedido>>**
>* Adicionar medicamento ao pedido
>* Adicionar receita ao pedido
>* Gerar pedido

> **<<Serviço Fazer Pagamento>>**
> * Gerar fatura
> * Processar pagamento
> * Gerar comprovante


### ⚙ Utilitário
> **<<Serviço Validar informação>>**
> * Validar informações do usuário

## 📌 Análise de gaps 
De forma geral, o grupo enxerga que os serviços em sua maioria serão feitos do zero. Por outro lado, nota-se que é possível a adaptação/reuso de serviços voltados à gestão e controle de pagamento. Em um contexto onde já existem soluções robustas que cuidam do âmbito financeiro, consideramos esses tópicos como parcialmente realizados por um serviço.<br><br>
Referência - [PagBank Developer portal](https://dev.pagbank.uol.com.br/docs/apis-pagbank)<br><br>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ESTEVJU/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ESTEVJU/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">


Serviço   Candidato | Operação Candidata | Cenários de Reuso
-- | -- | --
Usuário | Cadastrar/inserir usuário | Operação   não existente
Medicamento | Atualizar informações de disponibilidade de produtos | Operação   não existente
Medicamento | Validar estoque de medicamentos | Operação não existente
Medicamento | Validar descrição geral do medicamento | Operação não existente
Validar   Prescrição | Validar receita | Operação não existente
Reserva | Reservar medicamento | Operação não existente
Pagamento | Gerar comprovante | Operação realizada parcialmente por um serviço
Pagamento | Processar pagamento | Operação realizada parcialmente por um serviço
Pagamento | Gerar fatura | Operação realizada parcialmente por um serviço
Autenticação | Garantir acesso do usuário à aplicação | Operação não existente
Autenticação | Validar informações do usuário | Operação não existente



</body>

</html>

