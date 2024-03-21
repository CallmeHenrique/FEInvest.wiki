# CSU001 - Identificar usuário

<table>
<tr>
 <th>Ator(es)</th>
 <td>FEInvest</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Identificar se o usuário já está registrado</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>FEInvest deve ter informações básicas sobre o investidor</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>Os registros do investidor estará validado ou ele terá suas informações armazendadas</td>
</tr>

<tr>
 <th>Ponto de Inclusão</th>
 <td>N/A</td>
</tr>

<tr>
 <th>Ponto de Extensão</th>
 <td>N/A</td>
</tr>
</table>

### Fluxo principal
```
1. FEInvest recebe informações do investidor;
2. Verifica se as informações estão nos registros;
3. Retorna confirmação para o usuário de suas informações estão nos registros.
```
### Fluxo alternativo
```
2.1. Investidor não está registrado;
2.2. FEInvest envia formulário para o investidor preencher com suas informações;
2.3. Retorna confirmação para o usuário de suas informações foram armazenadas nos registros.
```

# CSU002 - Solicitar investimento

<table>
<tr>
 <th>Ator(es)</th>
 <td>Investidor (Usuário)</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Solicitar para o FEInvest uma lista de investimentos </td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>Estar registrado no FEInvest</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>O ator terá as informações sobre os possíveis investimentos</td>
</tr>

<tr>
 <th>Ponto de Inclusão</th>
 <td>N/A</td>
</tr>

<tr>
 <th>Ponto de Extensão</th>
 <td>N/A</td>
</tr>
</table>

### Fluxo principal
```
1. Investidor informa objetivos do investimento;
2. FEInvest recebe informações e retorna com lista de possíveis investimentos;
```

# CSU003 - Criar investimento

<table>
<tr>
 <th>Ator(es)</th>
 <td>FEInvest</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Fazer investimento nos ativos do investidor</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>Método, duração e ativo que será investido já devem estar decididos</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>O investidor terá investido nos ativos escolhidos</td>
</tr>

<tr>
 <th>Ponto de Inclusão</th>
 <td>N/A</td>
</tr>

<tr>
 <th>Ponto de Extensão</th>
 <td>N/A</td>
</tr>
</table>

### Fluxo principal
```
1. FEInvest solicita um investimento de alocação nos ativos desejados;
2. FEInvest recebe um comprovante de que a alocação foi feita;
3. FEInvest informa ao investidor que os ativos foram investidos e envia o comprovante.
```

# CSU004 - Gerar relatório de investimentos

<table>
<tr>
 <th>Ator(es)</th>
 <td>FEInvest</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Criar um documento relatando sobre o resultado da alocação dos ativos</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>Fim da duração do investimento escolhida pelo investidor</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>O investidor terá informações sobre o retorno</td>
</tr>

<tr>
 <th>Ponto de Inclusão</th>
 <td>N/A</td>
</tr>

<tr>
 <th>Ponto de Extensão</th>
 <td>N/A</td>
</tr>
</table>

### Fluxo principal
```
1. FEInvest recebe retorno da alocação dos ativos;
2. FEInvest gera um relatório sobre os resultados do investimento;
3. FEInvest envia ao investidor o relatório.
```