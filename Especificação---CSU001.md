## Gianpietro Braga

<table>
   <tbody>
      <tr>
         <td></td>
         <td><h4>CSU001 - Realiza agendamento</h4></td>
      </tr>
      <tr>
         <td>Atores</td>
         <td>Solicitante / Tireguard</td>
      </tr>
      <tr>
         <td>Sumário</td>
         <td>Agendamento do pedido</td>
      </tr>
      <tr>
         <td>Pré-condições</td>
         <td>Solicitante escolhe o(s) produto(s) desejado(s)</td>
      </tr>
      <tr>
         <td>Pós-condições</td>
         <td>Solicitante confirma a data escolhida</td>
      </tr>
   </tbody>
</table>

***

## CSU001 - Realiza Agendamento - Fluxo principal 
<table>
<!--
  <thead>
    <tr>
      <td><h3>CSU001 - Realiza Atendimento</h3></td>
    </tr>
  </thead>
-->
  <tbody>
    <tr>
      <td><h4>Ações do solicitante</h4></td>
      <td><h4>Ações da Tireguard</h4></td>
    </tr>
    <tr>
      <td>1 - Solicitante escolhe o(s) produto(s) desejado(s)</td>
      <td></td>
    </tr>
    <tr>
      <td>2 - Solicitante opta por realizar o pedido</td>
      <td>3 - Tireguard exibe página com os itens escolhidos e solicita o tipo de serviço</td>
    </tr>
    <tr>
      <td>4 - Solicitante escolhe o tipo de serviço e informa os dados necessários</td>
      <td>5 - Tireguard exibe página com os itens escolhidos, tipo de serviço escolhido e solicita o agendamento do serviço</td>
    </tr>
    <tr>
      <td>6 - Solicitante escolhe a data desejada para o agendamento</td>
      <td>7 - Tireguard confirma a data escolhida</td>
    </tr>
    <tr>
      <td>8 - Solicitante confirma agendamento</td>
      <td></td>
    </tr>
  </tbody>
</table>

***


## CSU001 - Realiza Agendamento - Fluxos alternativos
Fluxo data de escolha ocupada / inválida
<table>
    <tbody>
    <tr>
      <td><h4>Ações do solicitante</h4></td>
      <td><h4>Ações da Tireguard</h4></td>
    </tr>
       <tr>
          <td>6 - Solicitante escolhe uma data indisponível para o agendamento</td>
          <td>6.1 - Tireguard informa que a data está indisponível e solicita outra data</td>
       </tr>
       <tr>
          <td>6.2 - Solicitante escolhe uma data que esteja disponível para o agendamento</td>
          <td>6.3 - Tireguard informa que a data está disponível</td>
       </tr>
       <tr>
          <td>6.4 - Solicitante confirma a data de agendamento</td>
       </tr>
    </tbody>
</table>