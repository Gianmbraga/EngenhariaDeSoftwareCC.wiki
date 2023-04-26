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
      <td><h4>Ações da oficina credenciada</h4></td>
    </tr>
    <tr>
      <td>1 - Define o horário e a data disponíveis para realização do serviço</td>
      <td>2 - Recebe uma nova solicitação de agendamento, com as especificações de serviço e data desejadas</td>
    </tr>
    <tr>
      <td></td>
      <td>3 - Retorna para o solicitante a confirmação do agendamento</td>
    </tr>
  </tbody>
</table>

***

## CSU003 - Confirma agendamento - Fluxo Alternativo 

Caso a oficina credenciada recuse a realização do serviço solicitado:

<table>
  <tbody>
    <tr>
      <td><h4>Ações do solicitante</h4></td>
      <td><h4>Ações da oficina credenciada</h4></td>
    </tr>
    <tr>
      <td>1 - Define o horário e a data disponíveis para realização do serviço</td>
      <td>2 - Recebe uma nova solicitação de agendamento, com as especificações de serviço e data desejadas</td>
    </tr>
    <tr>
      <td></td>
      <td>3 - Retorna para o solicitante a recusa do agendamento</td>
    </tr>
  </tbody>
</table>


***

## CSU003 - Confirma agendamento - Fluxo de Exeção

Caso a oficina credenciada tenha que cancelar o agendamento anteriormente confirmado:

<table>
  <tbody>
    <tr>
      <td><h4>Ações do solicitante</h4></td>
      <td><h4>Ações da oficina credenciada</h4></td>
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