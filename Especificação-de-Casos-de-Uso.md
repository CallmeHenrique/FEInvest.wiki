# CSU001 - Solicitar consulta

<table>
<tr>
 <th>Ator(es)</th>
 <td>Investidor (Usuário)</td>
</tr>

<tr>
 <th>Resumo</th>
 <td>Solicitar para o FEInvest um possível </td>
</tr>

<tr>
 <th>Pré-Condições</th>
 <td>O ator deve ter condições de fazer um investimento</td>
</tr>

<tr>
 <th>Pós-Condições</th>
 <td>O ator terá as informações sobre seus equipamentos armazenadas pela empresa Flash</td>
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
1. Fotógrafo acessa aba de perfil do usuário;
2. Sistema exibe informações sobre o fotógrafo;
3. Fotógrafo clica em cadastro de equipamentos;
4. Sistema exibe campos de cadastro;
5. Fotógrafo preenche os campos de cadastro;
6. Sistema valida as informações inseridas;
7. Sistema retorna a mensagem "Cadastro realizado com sucesso".
```
### Fluxo alternativo
```
6.1. Sistema valida as informações e encontra uma inconsistência nos dados inseridos;
6.2. Sistema exibe uma mensagem de erro para o fotógrafo dizendo que as informações estão inconsistentes;
6.3. Sistema retorna para o fluxo principal, passo 4.
```