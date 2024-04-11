# CSU001 - Logar

<table>
<tr>
 <th>Ator(es)</th>
 <td>Usuário</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Liberar acesso ao sistema para usuário</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>Usuário precisa ter acesso ao aplicativo</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>Os registros do usuário estará armazenado na FEInvest</td>
</tr>
</table>

### Fluxo principal
```
1. Usuário acessa sistema.
2. Sistema exibe campos de identificação do usuário.
3. Usuário insere as informações de identificação.
4. Sistema valida as informações e verifica se usuário já está cadastrado.
5. Sistema libera acesso ao aplicativo.
```
### Fluxo alternativo
```
4.1 Sistema não encontra registros do usuário.
4.2 Sistema cadastra o usuário com as informações enviadas.
4.3 Sistema libera acesso ao aplicativo.
```

# CSU002 - Cadastrar

<table>
<tr>
 <th>Ator(es)</th>
 <td>Usuário</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Liberar acesso ao sistema para usuário</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>Usuário precisa ter acesso ao aplicativo</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>Os registros do usuário estará armazenado na FEInvest</td>
</tr>
</table>

### Fluxo principal
```
1. Usuário acessa sistema.
2. Sistema exibe campos de identificação do usuário.
3. Usuário insere as informações de identificação.
4. Sistema valida as informações e verifica se usuário já está cadastrado.
5. Sistema libera acesso ao aplicativo.
```
### Fluxo alternativo
```
4.1 Sistema não encontra registros do usuário.
4.2 Sistema cadastra o usuário com as informações enviadas.
4.3 Sistema libera acesso ao aplicativo.
```

# CSU003 - Realizar Investimento

<table>
<tr>
 <th>Ator(es)</th>
 <td>Usuário</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Usuário ter um investimento em determinado ativo</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>Usuário precisa estar registrado no sistema</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>Usuário terá um investimento em determinado ativo</td>
</tr>
</table>

### Fluxo principal
```
1. Usuário acessa sistema.
2. Sistema exibe opções para o usuário.
3. Usuário escolhe a opção de tipo de investimento.
4. Sistema exibe opções de solicitação.
5. Usuário escolhe o tipo de investimento.
6. Sistema gera relatório com os investimentos do tipo selecionado.
7. Usuário escolher como investir, quanto tempo, onde investir.
8. Sistema exibe opção de confirmar investimento.
9. Usuário confirma investimento.
10. Sistema faz o investimento no ativo e envia comprovante para o usuário.
```
### Fluxo alternativo
```
9.1 Usuário rejeita o investimento.
9.2 Sistema cancela o investimento.
9.3 Sistema retorna mensagem de cancelamento do investimento.
```

# CSU004 - Consultar Investimento

<table>
<tr>
 <th>Ator(es)</th>
 <td>Usuário</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Relatar para o usuário seu histórico e detalhes de seus investimentos</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>Usuário precisa ter feito algum investimento</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>Usuário terá um relatório com detalhes dos seus investimentos passados</td>
</tr>
</table>

### Fluxo principal
```
1. Usuário acessa sistema.
2. Sistema exibe opções para o usuário.
3. Usuário escolhe a opção de consultar investimento.
4. Sistema exibe os investimentos feitos previamente.
5. Usuário seleciona o investimento.
6. Sistema exibe informações e relatórios do investimento.
```
### Fluxo alternativo
```
4.1 Sistema não encontra investimentos do usuário.
4.2 Sistema retorna para o usuário que não existe nenhum histórico de investimentos.
```

# CSU005 - Consultar Ativos

<table>
<tr>
 <th>Ator(es)</th>
 <td>Usuário e API</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Relatar para o usuário os ativos disponíveis na empresa para investimento</td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>Usuário precisa ter acesso ao sistema</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>Usuário terá um relatório com detalhes do ativo desejado com informações fornecidas pela API</td>
</tr>
</table>

### Fluxo principal
```
1. Usuário acessa sistema.
2. Sistema exibe opções para o usuário.
3. Usuário escolhe a opção consultar ativos.
4. Sistema exibe os ativos.
5. Usuário seleciona um ativo.
6. Sistema solicita para API informações sobre o ativo escolhido.
7. API retorna informações para Sistema.
8. Sistema exibe relatório sobre ativo escolhido com informações da API.
```