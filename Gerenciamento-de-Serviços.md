## <<Serviço Gerar Relatório>>
### Métricas
* Desempenho - Os relatórios devem ser gerados na maior velocidade possível. Tempo de resposta deve ser no máximo 200 ms.
* Disponibilidade - Os relatórios podem ser gerados em qualquer momento do dia, qualquer dia da semana. Ou seja, o relatório pode ser gerado 24/7.
* Perda de informação - Para a geração de relatórios, todos os campos devem vir preenchidos demonstrando que não há perda de informações no sistema. Portanto, nenhum campo do relatório pode estar vazio.

### Alertas
| |Desempenho|Disponibilidade|Perda de Informação|
|-|----------|---------------|-------------------|
|Normal| Tempo de resposta < 200 ms | Geração disponível 24/7                     | Nenhum campo vazio |
|Alerta| Tempo de resposta > 200 ms | Geração indisponível por pelo menos 1 horas | Pelo menos um campo vazio no relatório |

* Desempenho: Caso 5 relatórios demorem mais que 200 ms para serem gerados em um intervalo de 3 minutos, enviar um email com alerta para a equipe de DEVOPS contendo um gráfico com o tempo de resposta da ultima hora do serviço.
* Disponibilidade: Caso não seja possível gerar relatório por pelo menos uma hora, enviar um email para a equipe de DEVOPS demonstrando a indisponibilidade do serviço.
* Perda de informação: Caso, no mínimo, 3 relatórios sejam gerados com algum campo vazio, gerar notificação para a equipe de DEVOPS contendo o arquivo com os relatórios.

### Incidências
* Desempenho - Perda de credibilidade da empresa, visto que nos contratos foi especificado que o tempo de resposta é no máximo de 200ms.
* Disponibilidade - Aumento no tráfego de requisições causando uma sobrecarga no banco de dados, visto que muitos usuários estariam tentando ler suas informações para tentar gerar o relatório, podendo causar danos na infraestrutura ou perda de informações.
* Perda de informação - Gera desinformação nos relatórios do cliente podendo gerar processos legais por conta da imprecisão dos relatórios.

### Ações Corretivas
* Desempenho - Disponibilizar um banco de dados NoSQL para que as requisições voltem temporariamente a serem feitas em no máximo 200 ms até que seja analisado o motivo do atraso no tempo de resposta.
* Disponibilidade - Analisar o motivo da indisponibilidade e reabilitar o serviço em pelo menos 1 hora após o conhecimento do mesmo.
* Perda de informação - Verificar o motivo do relatório estar com campos vazios e ajustar a busca de informações no banco de dados.