Especificar os Esquemas de Mensagens dos serviços<br>
Especificar as Interfaces dos Serviços<br>
Especificar as Políticas e SLA's das Operações dos Serviços<br>
Elaborar os diagramas UML (Classe) dos serviços<br>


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


> **Mensagem Receita : DadosReceita**
> * Receita : PDF



> **Mensagem : DadosPedido**
> * Medicamentos : Array[DadosMedicamentos]
> * Receita : DadosReceita
> * Paciente: DadosPaciente
> * Farmacêutico : DadosFarmacêutico
> * Valor: Float

> **Mensagem : DadosPagamento**
>* Pedido :  DadosPedido
>* Status: Boolean


> **Mensagem : Dadosinformação**
>* Login : String
>* Senha: String
