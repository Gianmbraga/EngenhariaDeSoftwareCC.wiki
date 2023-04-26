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
      <td>2 - Recebe uma nova solicitação de agendamento, com as especificações de serviço e data desejada</td>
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
      <td>2 - Recebe uma nova solicitação de agendamento, com as especificações de serviço e data desejada</td>
    </tr>
    <tr>
      <td></td>
      <td>3 - Retorna para o solicitante a recusa do agendamento</td>
    </tr>
  </tbody>
</table>


***

## CSU003 - Confirma agendamento - Fluxo de Exceção

Caso a oficina credenciada tenha que cancelar o agendamento anteriormente confirmado:

<table>
  <tbody>
    <tr>
      <td><h4>Ações do solicitante</h4></td>
      <td><h4>Ações da oficina credenciada</h4></td>
    </tr>
    <tr>
      <td></td>
      <td>1 - Realiza o cancelamento do serviço anteriormente confirmado, devido algum fator interno</td>
    </tr>
    <tr>
      <td></td>
      <td>2 - notifica o solicitante do motivo do cancelamento e sugere uma próxima data disponível</td>
    </tr>
    <tr>
      <td>3- Escolhe seguir com uma data alternativa ou cancelar a solicitação</td>
      <td>4 - Caso o solicitante decida prosseguir com uma nova data, será realizada a confirmação do agendamento</td>
  </tbody>
</table>