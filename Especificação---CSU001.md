## Gianpietro Braga

<table>
   <tbody>
      <tr>
         <td></td>
         <td><h4>CSU001 - Realiza agendamento</h4></td>
      </tr>
      <tr>
         <td>Atores</td>
         <td>Solicitante / Oficina</td>
      </tr>
      <tr>
         <td>Sumário</td>
         <td>Agendamento do pedido</td>
      </tr>
      <tr>
         <td>Pré-condições</td>
         <td>TireGuard exibe página com os produtos à vontade do cliente</td>
      </tr>
      <tr>
         <td>Pós-condições</td>
         <td>TireGuard inicia o processamento do pedido com os requisitos solicitados pelo cliente</td>
      </tr>
   </tbody>
</table>

***

### CSU001 - Realiza Agendamento - Fluxo principal 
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
      <td><h4>Ações da oficina</h4></td>
    </tr>
    <tr>
      <td>1 - Solicitante termina de escolher os produtos</td>
      <td>2 - TireGuard exibe página para tipo de serviços</td>
    </tr>
    <tr>
      <td>3 - Solicitante escolhe o tipo de serviço</td>
      <td>4 - TireGuard exibe página para Inserção de endereço / confirmação de endereço</td>
    </tr>
    <tr>
      <td>5 - Solicitante confirma o endereço de entrega</td>
      <td>6 - TireGuard exibe página de resumo de pedido solicitando uma data de agendamento</td>
    </tr>
    <tr>
      <td>7 - Solicitante escolhe uma data disponível</td>
      <td>8 - TireGuard exibe página de resumo do pedido solicitando a forma de pagamento</td>
    </tr>
    <tr>
      <td>9 - Solicitante escolhe uma forma de pagamento</td>
      <td>10 - TireGuard exibe página de resumo de pedido com um resumo do pedido e os dados todos preenchidos</td>
    </tr>
    <tr>
      <td>11 - Solicitante confirma o pedido</td>
      <td>12 - TireGuard exibe página de resumo de pedido e inicia o pedido</td>
    </tr>
  </tbody>
</table>

***

### CSU001 - Realiza Agendamento - Fluxo escolha de instalação domicílio
<table>
  <tbody>
    <tr>
      <td><h4>Ações do solicitante</h4></td>
      <td><h4>Ações da oficina</h4></td>
    </tr>
    <tr>
      <td>3 - Solicitante escolhe serviço de instalação</td>
      <td>3.1 - TireGuard exibe página com tipo de serviço de instalação</td>
    </tr>
    <tr>
      <td>3.2 - Solicitante escolhe o tipo de serviço de instalação domicílio</td>
      <td>3.3 - TireGuard exibe página para Inserção de endereço / confirmação de endereço</td>
    </tr>
    <tr>
      <td>3.4 - Solicitante confirma o endereço do agendamento</td>
    </tr>
  </tbody>
</table>

***

### CSU001 - Realiza Agendamento - Fluxo escolha de instalação na oficina
<table>
  <tbody>
    <tr>
      <td><h4>Ações do solicitante</h4></td>
      <td><h4>Ações da oficina</h4></td>
    </tr>
    <tr>
      <td>3 - Solicitante escolhe serviço de instalação</td>
      <td>3.1 - TireGuard exibe página com tipo de serviço de instalação</td>
    </tr>
    <tr>
      <td>3.2 - Solicitante escolhe o tipo de serviço na oficina</td>
      <td>3.3 - TireGuard exibe página para inserção de nome de uma oficina para procura</td>
    </tr>
    <tr>
      <td>3.4 - Solicitante confirma a oficina escolhida para o serviço</td>
    </tr>
  </tbody>
</table>