## Login e Cadastro
![Login](https://github.com/CallmeHenrique/FEInvest/blob/main/Imagens/To%20Be%20-%20Login%20e%20Cadastro.png)
## Tarefas do Modelo _To Be: Login e Cadastro_
1. Acessa aplicativo

Dados de entrada: N/A

Sequência de atividades:
```
I. Usuário acessa o aplicativo.
```

Dados de saída: N/A.

2. Exibe campos de identificação

Dados de entrada: N/A

Sequência de atividades:
```
I. Sistema exibe campos de identificação do usuário.
```

Dados de saída: Campos para identificação do usuário.

3. Insere as informações de identificação

Dados de entrada: Campos para identificação do usuário

Sequência de atividades:
```
I. Usuário insere as informações solicitadas nos campos.
```

Dados de saída: Campos preenchidos com as informações do usuário.

4. Valida as informações

Dados de entrada: Campos preenchidos com as informações do usuário.

Sequência de atividades:
```
I. Sistema verifica as informações inseridas pelo usuário.
II. Sistema busca registros do usuário no banco de dados.
III. Sistema verifica se o usuário precisa ser cadastrado.
```

Dados de saída: Verificação se usuário está cadastrado.

5. Cadastra o usuário

Dados de entrada: Informações preenchidas pelo usuário e verificação se o mesmo está cadastrado.

Sequência de atividades:
```
I. Sistema registra informações do usuário no banco de dados.
```

Dados de saída: Informações do usuário cadastradas no banco de dados.

6. Liberar acesso

Dados de entrada: Informações do usuário.

Sequência de atividades:
```
I. Sistema exibe menu de opções para o usuário baseado em suas informações cadastradas.
```

Dados de saída: Tela de opções para o usuário.

## Realizar Investimento
![Realizar Investimento](https://github.com/CallmeHenrique/FEInvest/blob/main/Imagens/To%20Be%20-%20Realizar%20Investimento%20v2.png)

1. Acessar Sistema

Dados de entrada: N/A.

Sequência de atividades:
```
I. Usuário executa o login ou cadastro no sistema.
```

Dados de saída: Tela de opções para o usuário.

2. Seleciona Opção de Investimento

Dados de entrada: N/A.

Sequência de atividades:
```
I. Usuário seleciona a opção "Investimento" na tela de opções.
```

Dados de saída: N/A.

3. Exibe tipos de investimentos

Dados de entrada: N/A.

Sequência de atividades:
```
I. Sistema busca os tipos de investimentos disponíveis para o usuário.
```

Dados de saída: Tela com os tipos de investimentos.

4. Escolher tipo de investimento

Dados de entrada: Tela com os tipos de investimentos.

Sequência de atividades:
```
I. Usuário seleciona o tipo de ativo que deseja fazer um investimento.
```

Dados de saída: Tipo de ativo escolhido pelo usuário.

5. Gerar relatórios com os investimentos selecionados

Dados de entrada: Tipo de ativo escolhido pelo usuário.

Sequência de atividades:
```
I. Sistema faz uma busca de informações no banco de dados com o tipo de investimento escolhido.
II. Sistema organiza as informações com os tipos de investimento que mais condizem com o perfil do usuário.
III. Sistema gera um relatório com essas informações e exibe opções de características do investimento.
```

Dados de saída: Relatório e opções de características.

6. Escolher as características do investimento

Dados de entrada: Relatório e opções de características.

Sequência de atividades:
```
I. Usuário informa características do investimento que deseja realizar, como duração,
quantidade (R$), quantos ativos e etc.
```

Dados de saída: Características preenchidas pelo usuário.

7. Efetuar investimento

Dados de entrada: Características do investimento.

Sequência de atividades:
```
I. Sistema reune todas as informações fornecidas pelo usuário.
II. Sistema realiza o(s) investimento(s) no(s) ativo(s) selecionado(s) pelo usuário de acordo com as
características fornecidas.
```

Dados de saída: Confirmação e informações do investimento feito.

7. Gerar comprovante e enviar para o usuário

Dados de entrada: Informações do investimento feito.

Sequência de atividades:
```
I. Sistema gera comprovante de que o investimento foi realizado com sucesso.
II. Sistema envia para o usuário esse comprovante.
```

Dados de saída: Comprovante de investimento.

## Consultar Investimento
![Consultar Investimento](https://github.com/CallmeHenrique/FEInvest/blob/main/Imagens/To%20Be%20-%20Consultar%20Investimento.png)

1. Acessar Sistema

Dados de entrada: N/A.

Sequência de atividades:
```
I. Usuário executa o login ou cadastro no sistema.
```

Dados de saída: Tela de opções para o usuário.

2. Seleciona Opção de Investimento

Dados de entrada: Tela de opções para o usuário.

Sequência de atividades:
```
I. Usuário seleciona a opção "Consulta de Investimento" na tela de opções.
```

Dados de saída: N/A.

3. Exibe histórico de investimentos

Dados de entrada: N/A.

Sequência de atividades:
```
I. Sistema busca no banco de dados histórico dos investimentos do usuário.
II. Sistema gera tela com todos os investimentos feitos pelo usuário.
```

Dados de saída: Investimentos anteriormente feitos pelo usuário.

4. Seleciona o investimento que deseja consultar

Dados de entrada: Histórico de investimentos feito pelo usuário.

Sequência de atividades:
```
I. Usuário seleciona o investimento que deseja consultar.
```

Dados de saída: Investimento selecionado.

5. Exibe informações do investimento

Dados de entrada: Investimento selecionado pelo usuário.

Sequência de atividades:
```
I. Sistema busca informações especificas do investimento selecionado pelo usuário.
II. Sistema gera um relatório contendo todas as características e status do investimento.
```

Dados de saída: Relatório sobre o investimento selecionado.

## Consultar Ativos
![Consultar Ativos](https://github.com/CallmeHenrique/FEInvest/blob/main/Imagens/To%20Be%20-%20Consultar%20Ativos%20v2.0.png)

1. Acessar Sistema

Dados de entrada: N/A.

Sequência de atividades:
```
I. Usuário executa o login ou cadastro no sistema.
```

Dados de saída: Tela de opções para o usuário.

2. Seleciona Opção de Consulta de Ativos

Dados de entrada: Tela de opções para o usuário.

Sequência de atividades:
```
I. Usuário seleciona a opção "Consulta de Ativos" na tela de opções.
```

Dados de saída: N/A.

3. Solicita informações para API de Ativos

Dados de entrada: N/A.

Sequência de atividades:
```
I. Sistema solicita informações atualizadas dos ativos disponíveis para investimento.
```

Dados de saída: Solicitação para API.

4. Envia informações solicitadas

Dados de entrada: Solicitação para API.

Sequência de atividades:
```
I. API reune todas as informações sobre os ativos disponíveis.
```

Dados de saída: Informações dos ativos.

5. Exibe os ativos disponíveis

Dados de entrada: Informações dos ativos

Sequência de atividades:
```
I. Sistema filtra os dados recebidos da API.
II. Sistema monta uma lista com as principais informações dos ativos.
```

Dados de saída: Lista de ativos disponíveis para investimento.

6. Seleciona o ativo

Dados de entrada: Lista de ativos.

Sequência de atividades:
```
I. Usuário seleciona qual ativo deseja obter mais informações.
```

Dados de saída: Ativo selecionado pelo usuário.

7. Gera relatório do ativo escolhido

Dados de entrada: Ativo escolhido pelo usuário

Sequência de atividades:
```
I. Sistema reune as informações enviadas pela API do ativo escolhido.
II. Sistema gera um relatório com as informações do ativo escolhido.
III. Sistema envia o relatório para o usuário.
```

Dados de saída: Relatório com as informações do ativo escolhido pelo usuário.