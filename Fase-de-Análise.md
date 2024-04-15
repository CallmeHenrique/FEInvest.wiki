# Operações Candidatas
## To Be
- Exibir Campos de Identificação do Usuário;
- Validar Informações do Usuário;
- Cadastrar o Usuário;
- Liberar acesso ao Sistema;
- Exibir tipos de Investimentos;
- Gerar relatórios de Investimentos;
- Realizar Investimentos;
- Gerar comprovante do Investimento;
- Exibir histórico de Investimentos;
- Exibir informações sobre o Investimento;
- Solicitar Informações de Ativos para API;
- Exibir Ativos disponíveis;
- Gerar relatório dos Ativos.

## Fluxo dos Casos de Uso
- Exibir campos de identificação do Usuário;
- Validar informações do Usuário;
- Receber informações do Usuário;
- Realizar cadastro de informações no Banco de Dados;
- Exibir opções para os Usuário;
- Exibir opções de Investimento;
- Gerar relatório dos Investimentos de determinado tipo;
- Exibir opção de realizar o Investimento;
- Cancelar o Investimento;
- Retornar mensagem de cancelamento do Investimento;
- Exibir Investimentos feitos anteriormente;
- Exibir informações e relatórios sobre o Investimento;
- Retornar para o usuário que não existe histórico de Investimentos
- Exibir Ativos;
- Solicitar informações de Ativos para API;
- Exibir relatório sobre Ativo.

# Operações Candidatas do Projeto
- Validar Informações do Usuário;
- Cadastrar o Usuário;
- Exibir tipos de Investimentos;
- Gerar relatórios de Investimentos;
- Realizar Investimento;
- Cancelar Investimento;
- Gerar comprovante de Investimento;
- Exibir histórico de Investimentos;
- Exibir Ativos;
- Solicitar informações sobre os Ativos para API;
- Gerar relatório sobre os Ativos.

# Serviços Candidatos do Projeto

## Agrupamento por Entidade de Dados

### <<Serviço Usuário>>
- Validar Informações do Usuário;
- Cadastrar o Usuário;

### <<Serviço Investimentos>>
- Exibir tipos de Investimentos;
- Gerar relatórios de Investimentos;
- Realizar Investimento;
- Cancelar Investimento;
- Gerar comprovante de Investimento;
- Exibir histórico de Investimentos;

### <<Serviço Ativos>>
- Exibir Ativos;
- Solicitar informações sobre os Ativos para API;
- Gerar relatório sobre os Ativos.

## Agrupamento por Tarefas e Utilitários

### <<Serviço Gerar Relatório>>
- Gerar relatórios de Investimentos;
- Gerar relatório sobre os Ativos.
- Gerar comprovante de Investimento;

### <<Serviço Manipular Entidades>>
- Validar Informações do Usuário;
- Cadastrar o Usuário;
- Solicitar informações sobre os Ativos para API;
- Realizar Investimento;
- Cancelar Investimento.

### <<Serviço Exibir Informações>>
- Exibir Ativos;
- Exibir histórico de Investimentos;
- Exibir tipos de Investimentos;

# Análise de Gaps
|Serviço Candidato|Operação Candidata|Cenários de Reuso|
|-----------------|------------------|-----------------|
|Usuário|Validar Informações do Usuário|Operação não existente|
|Usuário|Cadastrar o Usuário|Operação não existente|
|Investimentos|Exibir tipos de Investimentos|Operação não existente|
|Investimentos|Gerar relatórios de Investimentos|Operação não existente|
|Investimentos|Realizar Investimento|Operação não existente|
|Investimentos|Cancelar Investimento|Operação não existente|
|Investimentos|Gerar comprovante de Investimento|Operação não existente|
|Investimentos|Exibir histórico de Investimentos|Operação não existente|
|Ativos|Exibir Ativos|Operação não existente|
|Ativos|Solicitar informações sobre os Ativos para API|Operação realizada parcialmente por um serviço|
|Ativos|Gerar relatório sobre os Ativos|Operação não existente|

* Operação não existente - Será necessário desenvolver o componente do serviço;
* Operação realizada parcialmente por um serviço - Será necessário complementar um serviço já existente. 