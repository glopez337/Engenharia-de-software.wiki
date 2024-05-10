
## 📍[Políticas e SLA's](https://github.com/glopez337/Engenharia-de-software/wiki/SLA)
## 📍[Diagramas UML](https://github.com/glopez337/Engenharia-de-software/wiki/UML)


# Esquemas de mensagens e interfaces do serviços
## Mensagem

> **Mensagem Paciente : DadosPaciente**
>* Endereço: String
>* Nome: String
>* Email: String
>* Telefone: String


> **Mensagem Farmacêutico : DadosFarmacêutico**
> * Endereço: String
> * Nome: String
> * Email: String
> * Telefone: String

> **Mensagem Medicamento : DadosMedicamento**
> * Nome : String 
> * QuantidadePacote : Int
> * Validade : Date
> * Valor: Float


> **Mensagem Receita : DadosReceita**
> * Receita : PDF



> **Mensagem : DadosPedido**
> * Medicamentos : Array[DadosMedicamentos]
> * Receita : DadosReceita
> * Paciente: DadosPaciente
> * Farmacêutico : DadosFarmacêutico
> * ValorTotal: Float

> **Mensagem : DadosPagamento**
>* Pedido :  DadosPedido
>* Status: Boolean


> **Mensagem : Dadosinformação**
>* Login : String
>* Senha: String

# Interface

> **Interface Paciente**
> * Obter Paciente pelo Nome
>> * Input: nome: String
>> * Output: paciente: DadosPaciente


> * Inserir Paciente
>> * Input: Paciente: DadosPaciente


> **Interface Farmacêutico**
> * Inserir Farmacêutico
>> * Input: Farmacêutico: DadosFarmacêutico

> **Interface Medicamento**
> * Inserir Medicamento
>> * Input: Medicamento: DadosMedicamento
> * Deletar Medicamento
>> * Input: Medicamento: DadosMedicamento

> **Interface Receita**
> * Inserir Receita
>> * Input: Receita: DadosReceita


> **Interface Gerar Pedido**
>* Adicionar medicamento ao pedido
>> * Input: Medicamento: DadosMedicamento
>* Adicionar receita ao pedido
>> * Input: Receita: DadosReceita
>* Gerar pedido
>> * Input: NomePaciente: String
>> * Input: NomeFarmacêutico: String
>> * Output: Pedido: DadosPedido


> **Interface Validar informação**
> * Validar informações do usuário
>> * Input: Login: DadosInformação



