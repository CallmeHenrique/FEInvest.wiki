## <<Serviço Gerar Relatório>>
### Métricas
* Desempenho - Os relatórios devem ser gerados na maior velocidade possível.
* Disponibilidade - Os relatórios podem ser gerados em qualquer momento do dia, qualquer dia da semana.
* Perda de informação - Para a geração de relatórios, todos os campos devem vir preenchidos demonstrando que não há perda de informações no sistema.

### Alertas
| |Desempenho|Disponibilidade|Perda de Informação|
|-|----------|---------------|-------------------|
|Normal| Tempo de resposta < 200 ms            | Geração disponível 24/7                     | Nenhum campo vazio |
|Alerta| Tempo de resposta > 200 ms e < 400 ms | Geração indisponível por pelo menos 3 horas | Pelo menos um campo vazio no relatório |
|Risco|  Tempo de resposta > 400 ms            | Geração indisponível por mais de 3 horas    | Mais de um campo vazio sendo gerado |

### Incidências

### Ações Corretivas
