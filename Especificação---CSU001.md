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
         <td>Solicitante escolhe o(s) produto(s) que deseja</td>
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
      <td><h4>Ações da oficina</h4></td>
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
### Fluxo escolha de instalação domicílio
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

### Fluxo escolha de instalação oficina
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

Fluxo data de escolha ocupada / inválida
<table>
    <tbody>
       <tr>
          <td>7 - cliente escolhe uma data indisponível</td>
          <td>7.1 - TireGuard exibe para o cliente a tela da escolha de data informando-lhe que a data está indisponível e solicita outra data</td>
       </tr>
       <tr>
          <td>7.2 - cliente escolhe uma data disponível</td>
          <td>7.3 - TireGuard exibe para o cliente a tela da escolha de data lhe informando que a data está disponível</td>
       </tr>
       <tr>
          <td>7.4 - cliente confirma a data de agendamento</td>
       </tr>
    </tbody>
</table>