![image](https://github.com/Gianmbraga/EngenhariaDeSoftwareCC/assets/85034429/8588136d-b705-4dc0-8dd4-ca49d0bfb19a)

***

# Classe Solicitante:
### A classe solicitante é responsável por armazenar informações do solicitante
<table>
  <thead>
    <tr>
      <th>Atores</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Nome</td>
      <td>Nome completo do solicitante</td>
    </tr>
    <tr>
      <td>Endereço</td>
      <td>Endereço do solicitante</td>
    </tr>
  </tbody>
</table>

***

# Classe Pagamento:
### A classe pagamento é responsável por armazenar informações referentes ao pagamento
<table>
  <thead>
    <tr>
      <th>Atores</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ID_Pagamento</td>
      <td>ID único do pagamento</td>
    </tr>
    <tr>
      <td>Tipo_Pagamento</td>
      <td>Especifica qual método de pagamento vai ser realizado</td>
    </tr>
    <tr>
      <td>Valor_total</td>
      <td>Valor total a ser pago</td>
    </tr>
  </tbody>
</table>

***

# Classe Prestador:
### A classe prestador é responsável por armazenar informações referentes ao prestador do serviço
<table>
  <thead>
    <tr>
      <th>Atores</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ID_Prestador</td>
      <td>ID único referente ao prestador do serviço</td>
    </tr>
    <tr>
      <td>Endereço_serviço</td>
      <td>Endereço no qual vai ser realizado o serviço</td>
    </tr>
    <tr>
      <td>Produto</td>
      <td>Produto especifico que o prestador vai realizar o serviço</td>
    </tr>
  </tbody>
</table>

***

# Classe Agendamento:
### A classe agendamento é responsável por armazenar informações referentes ao agendamento do serviço
<table>
  <thead>
    <tr>
      <th>Atores</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Status</td>
      <td>Mostra como esta o andamento do agendamento (pendente, confirmado, finalizado, cancelado)</td>
    </tr>
    <tr>
      <td>ID_agendamento</td>
      <td>ID único referente ao agendamento</td>
    </tr>
    <tr>
      <td>Datas_Disponíveis</td>
      <td>Referente às datas disponíveis para agendar o serviço</td>
    </tr>
    <tr>
      <td>Hora</td>
      <td>Referente às horas disponíveis para agendar o serviço</td>
    </tr>
  </tbody>
</table>

***

# Classe Garantia:
### A classe garantia é responsável por armazenar informações referentes à garantia do serviço
<table>
  <thead>
    <tr>
      <th>Atores</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Validade</td>
      <td>Data na qual a garantia expira</td>
    </tr>
  </tbody>
</table>

***

# Classe Serviço:
### A classe serviço é responsável por armazenar informações referentes ao serviço
<table>
  <thead>
    <tr>
      <th>Atores</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ID_serviço</td>
      <td>ID único referente ao serviço solicitado</td>
    </tr>
    <tr>
      <td>Produto</td>
      <td>Produto especifico para realização do serviço</td>
    </tr>
    <tr>
      <td>Status</td>
      <td>Mostra como está o andamento do serviço (pendente, confirmado, finalizado, cancelado)</td>
    </tr>
    <tr>
      <td>Tipo_serviço</td>
      <td>Especifica qual vai ser o serviço à ser realizado</td>
    </tr>
    <tr>
      <td>Valor_serviço</td>
      <td>Valor referente ao serviço</td>
    </tr>
  </tbody>
</table>

***

# Classe Oficina:
### A classe oficina é responsável por armazenar informações referentes à oficina 
<table>
  <thead>
    <tr>
      <th>Atores</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>CNPJ</td>
      <td>CNPJ referente à oficina</td>
    </tr>
    <tr>
      <td>Endereço</td>
      <td>Endereço da oficina</td>
    </tr>
  </tbody>
</table>

***

# Classe Produtos:
### A classe produtos é responsável por armazenar informações referentes ao produto
<table>
  <thead>
    <tr>
      <th>Atores</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Valor_produto</td>
      <td>Valor referente ao produto</td>
    </tr>
    <tr>
      <td>ID_produto</td>
      <td>ID único referente ao produto</td>
    </tr>
  </tbody>
</table>
