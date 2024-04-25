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

* Obter Paciente pelo Nome
* Inserir Paciente
* Inserir Farmacêutico
* Inserir Medicamento
* Deletar Medicamento
* Inserir Receita
* Adicionar medicamento ao pedido
* Adicionar receita ao pedido
* Gerar pedido
* Gerar fatura
* Processar pagamento
* Gerar comprovante
* Validar informações do usuário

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
href="file:///C:/Users/UNIFJE~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/UNIFJE~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-weight:700;}
.xl64
	{color:#1F2328;
	font-size:12.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	white-space:normal;
	padding-left:9px;
	mso-char-indent-count:1;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Serviço   Candidato | Operação Candidata | Cenários de Reuso
-- | -- | --
Serviço   Paciente | Obter Paciente pelo Nome | Operação não existente
Serviço   Paciente | Inserir Paciente | Operação não existente
Serviço   Farmacêutico | Inserir Farmacêutico | Operação não existente
Serviço   Medicamento | Inserir Medicamento | Operação não existente
Serviço   Medicamento | Deletar Medicamento | Operação não existente
Serviço   Receita | Inserir Receita | Operação não existente
Serviço   Gerar Pedido | Adicionar medicamento ao pedido | Operação não existente
Serviço   Gerar Pedido | Adicionar receita ao pedido | Operação não existente
Serviço   Gerar Pedido | Gerar pedido | Operação não existente
Serviço   Fazer Pagamento | Gerar fatura | Operação realizada parcialmente por um serviço
Serviço   Fazer Pagamento | Processar pagamento | Operação realizada parcialmente por um serviço
Serviço   Fazer Pagamento | Gerar comprovante | Operação realizada parcialmente por um serviço
Serviço   Validar informação | Validar informações do usuário | Operação não existente



</body>

</html>


