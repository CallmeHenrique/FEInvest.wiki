## Estimativa baseada em Pontos de UC
| Caso de Uso | Tipo de Interação | Regras de Negócio | Entidades | Tipo de Manipulação | Total de PNAs| DA | PUC |
|-------------|-------------------|-------------------|-----------|---------------------|--------------|----|-----|
| CSU001 - Logar                     | 1 | 1 | 1 | 1 | 4 | 23 | 2.6 |
| CSU002 - Cadastrar                 | 1 | 1 | 1 | 2 | 5 | 23 | 3.2 |
| CSU003 - Realizar Investimento     | 1 | 2 | 2 | 2 | 7 | 23 | 4.5 |
| CSU004 - Consultar Investimento    | 1 | 2 | 1 | 1 | 5 | 23 | 3.2 |
| CSU005 - Consultar Ativos          | 2 | 1 | 1 | 1 | 5 | 23 | 3.2 |
| Total                              | 6 | 7 | 6 | 7 | 26 | - | 16.7 |

### Tipos de Interação
CSU001 - Logar: 1 - Simples - Interação Usuário com Sistema.

CSU002 - Cadastrar: 1 - Simples - Interação Usuário com Sistema.

CSU003 - Realizar Investimento: 1 - Simples - Interação Usuário com Sistema.

CSU004 - Consultar Investimento: 1 - Simples - Interação Usuário com Sistema.

CSU005 - Consultar Ativos: 2 - Média - Interação Usuário com Sistema e busca de informações na API.

## Regras de Negócio
CSU001 - Logar: 1 - Simples - Uma Regra de Negócio - "Acessar o Sistema através de uma identificação"

CSU002 - Cadastrar: 1 - Simples - Uma Regra de Negócio - "Cadastrar o usuário no banco de dados da empresa"

CSU003 - Realizar Investimento: 2 - Média - Duas Regras de Negócio - "Consultar disponibilidade de ativos para investimento" e "Investir o patrimônio do usuário em um ativo"

CSU004 - Consultar Investimento: 2 - Média - Duas Regras de Negócio - "Consultar um histórico de investimentos do usuário" e "Gerar relatórios de investimentos"

CSU005 - Consultar Ativos: 1 - Simples - Uma Regra de Negócio - "Consultar os ativos disponíveis para investimentos"

## Entidades
CSU001 - Logar: 1 - Simples - Uma Entidade - Tabela "Registro do Usuário"

CSU002 - Cadastrar: 1 - Simples - Uma Entidade - Tabela "Registro do Usuário"

CSU003 - Realizar Investimento: 2 - Média - Duas Entidades - Tabela "Registro do Usuário" e "Investimentos realizados"

CSU004 - Consultar Investimento: 1 - Simples - Uma Entidade - Tabela "Investimentos realizados"

CSU005 - Consultar Ativos: 1 - Simples - Uma Entidade - Tabela "Retorno da API"

## Tipo de Manipulação
CSU001 - Logar: 1 - Simples - Ler

CSU002 - Cadastrar: 2 - Média - Criar

CSU003 - Realizar Investimento: 2 - Média - Criar

CSU004 - Consultar Investimento: 1 - Simples - Ler

CSU005 - Consultar Ativos: 1 - Simples - Ler

## Cálculo da estimativa
* Total de Pontos por UC = 16.7 pontos;
* Valor de R$ 70,00 por 1 hora de trabalho;
* Equipe de 3 pessoas;
* Jornada de 8 horas de trabalho
* Estimativa de 20 horas por PUC

![Calculos](https://github.com/CallmeHenrique/FEInvest/blob/main/Imagens/C%C3%A1lculo%20Estimativas%20v2.2.png)
