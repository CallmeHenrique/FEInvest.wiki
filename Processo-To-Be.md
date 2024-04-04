# Acessar Sistema
![Acessar Sistema](https://github.com/CallmeHenrique/FEInvest/blob/main/Imagens/To%20Be%20-%20Acessar%20Sistema.png)
# Realizar Investimento
![Realizar Investimento](https://github.com/CallmeHenrique/FEInvest/blob/main/Imagens/To%20Be%20-%20Realizar%20Investimentoo.png)
# Consultar Investimento
![Consultar Investimento](https://github.com/CallmeHenrique/FEInvest/blob/main/Imagens/To%20Be%20-%20Consultar%20Investimento.png)

## Pontos de melhorias do _As Is_ para _To Be_:
1. Criar registros com informações dos investidores;
2. Simplicar avaliação de alocações;
3. Resumir portifólios;
4. Administrar e acompanhar os investimentos.

## Tarefas do Modelo _To Be_
1. Solicitar Consulta

Dados de entrada: N/A

Sequência de atividades:

`I. Entrar em contato com a FEInvest.`

Dados de saída: N/A.

2. Identificar usuário

Dados de entrada: N/A.

Sequência de atividades:

`I. Enviar formulário para o usuário.`

Dados de saída: Formulário com os campos que o usuário deve preencher.

3. Enviar informações

Dados de entrada: Formulário com os campos que o usuário deve preencher.

Sequência de atividades:

`I. Preencher os campos solicitados.`<br>
`II. Devolver para a FEInvest os campos preenchidos`

Dados de saída: Informações do usuário.

4. Validar cadastro

Dados de entrada: Informações do usuário.

Sequência de atividades:

`I. Verificar se o usuário possui registros na FEInvest.`<br>
`II. Segue duas alternativas:`<br>
`a. Não possui registros = Cadastrar-se.`<br>
`b. Já possui registros = Direcionar para a área de solicitação de investimentos`<br>

Dados de saída: Informações do usuário validadas.

5. Cadastrar-se

Dados de entrada: Informações do usuário validadas.

Sequência de atividades:

`I. Criar registro de informações do usuário`

Dados de saída: Registro com informações do usuário validadas.

6. Solicitar Investimento

Dados de entrada: Registro com informações do usuário validadas.

Sequência de atividades:

`I. Informar objetivos do investimento.`

Dados de saída: Informações sobre o investimento.

7. Gerar relatórios de possíveis investimentos

Dados de entrada: Informações sobre o investimento.

Sequência de atividades:

`I. Gerar um relatório com as informações recebidas.`<br>
`II. Pesquisar portifólios com as informações.`<br>
`III. Avaliar portifólios que se adequam ao investidor.`<br>
`IV. Gerar Lista de Investimentos organizada baseada nos dados dos portifólios.`<br>

Dados de saída: Lista de possíveis investimentos.

8. Escolher como investir

Dados de entrada: Lista de possíveis investimentos.

Sequência de atividades:

`I. Escolher qual ativo investir.`<br>
`II. Determinar tempo de investimento.`<br>
`III. Escolher método de investimento.`<br>

Dados de saída: Informações de como investir no ativo.

9. Investir patrimônio do cliente

Dados de entrada: Informações de como investir no ativo.

Sequência de atividades:

`I. Fazer o investimento com os parâmetros fornecidos pelo usuário.`<br>

Dados de saída: Comprovante de investimento.

10. Retornar resultado do investimento

Dados de entrada: Retorno do investimento.

Sequência de atividades:

`I. Gerar relatório com o resultado do investimento.`<br>

Dados de saída: Relatório do investimento.