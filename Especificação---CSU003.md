## Lucas Forge

<table>
   <tbody>
      <tr>
         <td></td>
         <td><h4>CSU003 - Confirma agendamento</h4></td>
      </tr>
      <tr>
         <td>Atores</td>
         <td>Oficina Credenciada</td>
      </tr>
      <tr>
         <td>Sumário</td>
         <td>A oficina credenciada irá confirmar a disponibilidade do agendamento do serviço, mediante a data selecionada pelo solicitante</td>
      </tr>
      <tr>
         <td>Pré-condições</td>
         <td>O solicitante deverá ter realizado a seleção de uma data e horário definidas como disponíveis para agendamento</td>
      </tr>
      <tr>
         <td>Pós-condições</td>
         <td>A oficina credenciada verifica a disponibilidade da data agendada e retorna se irá realizar o serviço desejado pelo solicitante</td>
      </tr>
   </tbody>
</table>

***

## CSU003 - Confirma agendamento - Fluxo Principal 
<table>
  <tbody>
    <tr>
      <td><h4>Ações do solicitante</h4></td>
      <td><h4>Ações da oficina</h4></td>
    </tr>
    <tr>
      <td>1 - Solicitante é direcionado para a tela de pagamento</td>
      <td>2 - TireGuard exibe as opções de pagamento para o solicitante</td>
    </tr>
    <tr>
      <td>3 - Solicitante escolhe a opção de pagamento</td>
      <td>4 - Em caso de pagamento com cartões, TireGuard exibe os cartões cadastrados pelo solicitante ou uma opção para cadastrar novos cartões</td>
    </tr>
    <tr>
      <td>5 - Solicitante confirma a forma de pagamento</td>
      <td>6 - TireGuard confere se foi selecionado uma opção de pagamento</td>
    </tr>
    <tr>
      <td>7 - Solicitante confirma o pedido</td>
      <td>8 - TireGuard confirma os dados</td>
    </tr>
    <tr>
      <td> </td>
      <td>9 - TireGuard notifica o cliente e a oficina que vai realizar o serviço que o pagamento foi realizado com sucesso</td>
    </tr>
  </tbody>
</table>

***

## CSU003 - Confirma agendamento - Fluxo Alternativo

Caso o solicitante forneça algum dado errado ao tentar efetuar o pagamento:

<table>
  <tbody>
    <tr>
      <td><h4>Ações do solicitante</h4></td>
      <td><h4>Ações da oficina</h4></td>
    </tr>
    <tr>
      <td>1 - Solicitante informa algum dado errado na hora de efetuar o pagamento</td>
      <td>2 - Tireguard informa ao solicitante que os dados foram inseridos incorretamente</td>
    </tr>
    <tr>
      <td>3 - Solicitante revisa e corrige os dados errados</td>
      <td>4 - Tireguard confirma os dados</td>
    </tr>
    <tr>
      <td> </td>
      <td>5 - TireGuard notifica o cliente e a oficina que vai realizar o serviço que o pagamento foi realizado com sucesso</td>

  </tbody>
</table>

***

## CSU003 - Confirma agendamento - Fluxo de Exeção

Caso o solicitante não preenche todos os dados necessários:

<table>
  <tbody>
    <tr>
      <td><h4>Ações do solicitante</h4></td>
      <td><h4>Ações da oficina</h4></td>
    </tr>
    <tr>
      <td>1 - Solicitante não preenche todos os dados necessários</td>
      <td>2 - Tireguard informa ao solicitante que os dados estão incompletos</td>
    </tr>
    <tr>
      <td>3 - Solicitante preenche os dados que faltam</td>
      <td>4 - Tireguard confirma os dados</td>
    </tr>
    <tr>
      <td> </td>
      <td>5 - TireGuard notifica o cliente e a oficina que vai realizar o serviço que o pagamento foi realizado com sucesso</td>

  </tbody>
</table>