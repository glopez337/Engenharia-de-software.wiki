# <<Serviço Gerar Pedido>>

***


## **Políticas e SLA do Serviço**<br>
* Políticas
> Segurança, garantindo efetividade e coerência nos acessos (apenas usuários autenticados e autorizados podem ter acesso ao serviço)
* SLA
> Desempenho que garanta um tempo de resposta menor que 500ms<br>
> Disponibilidade de 99.5% , com 0.5% voltados para manutenções críticas de funcionamento.

***

<h2>Métricas para Garantir o Funcionamento do Serviço</h2>
<table border="1">
    <tr>
        <th>Métrica</th>
        <th>Tipo de Alerta</th>
        <th>Possível Incidência</th>
        <th>Ações Corretivas</th>
    </tr>
    <tr>
        <td>Tempo de Resposta</td>
        <td>Alerta crítico se &gt; 500ms por 5 minutos</td>
        <td>Alta carga no servidor</td>
        <td>
            <ul>
                <li>Aumentar o número de servidores</li>
                <li>Armazenar em cache</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Disponibilidade</td>
        <td>Alerta de disponibilidade se fora do ar &gt; 15 minutos</td>
        <td>Falhas no hardware ou software</td>
        <td>
            <ul>
                <li>Servidores de backup</li>
                <li>Monitorar logs e realizar manutenção preventiva</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>Taxa de Erro</td>
        <td>Alerta de erro se &gt; 0.1% em 1 hora</td>
        <td>Bugs no código</td>
        <td>
            <ul>
                <li>Revisar e corrigir bugs</li>
                <li>Testes automatizados</li>
                <li>Revisar logs de erro</li>
            </ul>
        </td>
    </tr>
</table>

<h2>Métricas de Negócio</h2>
<table border="1">
    <tr>
        <th>Métrica</th>
        <th>Descrição</th>
        <th>Indicador de Sucesso</th>
    </tr>
    <tr>
        <td>Número de Pedidos Gerados</td>
        <td>Quantidade total de pedidos de medicamentos gerados pelo sistema em um período de tempo</td>
        <td>Aumento contínuo no número de pedidos gerados</td>
    </tr>
    <tr>
        <td>Taxa de Satisfação do Usuário</td>
        <td>Feedback dos usuários sobre a facilidade de uso e eficácia do serviço</td>
        <td>Alta taxa de satisfação (&gt; 90%)</td>
    </tr>
    <tr>
        <td>Taxa de Adesão dos Usuários</td>
        <td>Percentual de usuários que utilizam regularmente o serviço de gerar pedidos</td>
        <td>Alta taxa de adesão (superior a 80%) indicando que os usuários estão incorporando o serviço em suas rotinas</td>
    </tr>
    <tr>
        <td>Tempo Médio para Completar um Pedido</td>
        <td>Tempo médio que um usuário leva para completar o processo de gerar um pedido</td>
        <td>Tempo médio reduzido, indicando eficiência no uso do sistema</td>
    </tr>
</table>


