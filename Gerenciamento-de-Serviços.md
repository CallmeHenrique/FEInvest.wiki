## <<Serviço Gerar Relatório>>
### Métricas
* Desempenho - Tempo de resposta deve ser no máximo 200 ms.
* Disponibilidade - A geração de relatório deve estar disponível 24/7.
* Perda de informação - Nenhum campo do relatório pode estar vazio.

### Alertas
| |Desempenho|Disponibilidade|Perda de Informação|
|-|----------|---------------|-------------------|
|Normal| Tempo de resposta < 200 ms | Geração disponível 24/7                     | Nenhum campo vazio |
|Alerta| Tempo de resposta > 200 ms | Geração indisponível por pelo menos 1 horas | Pelo menos um campo vazio no relatório |

* Desempenho: Caso 5 relatórios demorem mais que 200 ms para serem gerados em um intervalo de 3 minutos, enviar um email com alerta para a equipe de DEVOPS contendo um gráfico com o tempo de resposta da ultima hora do serviço.
* Disponibilidade: Caso não seja possível gerar relatório por pelo menos uma hora, enviar um email para a equipe de DEVOPS demonstrando a indisponibilidade do serviço.
* Perda de informação: Caso, no mínimo, 3 relatórios sejam gerados com algum campo vazio, gerar notificação para a equipe de DEVOPS contendo o arquivo com os relatórios.

### Incidências
* Desempenho - Com a lentidão no serviço, a quantidade de requisições aumenta e com isso prejudicando o desempenho do aplicativo e gerando gargalos no serviço.
* Disponibilidade - Aumento no tráfego de requisições causando uma sobrecarga no banco de dados, visto que muitos usuários estariam tentando ler suas informações para tentar gerar o relatório, podendo causar danos na infraestrutura ou perda de informações.
* Perda de informação - Gera desinformação nos relatórios do cliente podendo gerar imprecisão nos relatórios deixando inconsistências entre o banco de dados e o relatório.

### Ações Corretivas
* Desempenho - Disponibilizar um banco de dados NoSQL para que as requisições voltem temporariamente a serem feitas em no máximo 200 ms até que seja analisado o motivo do atraso no tempo de resposta.
* Disponibilidade - Analisar o motivo da indisponibilidade e reabilitar o serviço em pelo menos 1 hora após o conhecimento do mesmo.
* Perda de informação - Verificar o motivo do relatório estar com campos vazios e ajustar a busca de informações no banco de dados.

## Métricas do Negócio
### Qualidade
* O número de reclamações do mal funcionamento/indisponibilidade do serviço é baixa (menos de 3 reclamações por mês) ou nula (nenhuma reclamação).
### Facilidade no investimento
* Fazer investimentos através do aplicativo demonstra uma agilidade maior comparado ao meio tradicional.
### Aumento no conhecimento sobre investimento dos usuários
* Com uma grande quantidade de usuários utilizando o aplicativo, a disseminação e propagação do conhecimento na área de investimentos aumenta.
### Presença no setor de investimentos
* Aumento da credibilidade da empresa faz com que haja uma presença internacional no setor de investimento.