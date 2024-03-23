# Histórias de Usuário

### H1 - Identificação do usuário.

* Como investidor, eu posso identificar-se no sistema, para obter acesso as funcionalidades do sistema.

### H2 - Escolha dos ativos.

* Como investidor, eu posso escolher o investimento de ativos, para decidir em qual tipo de ativo vou investir meu patrimônio.

### H3 - Definição das características.

* Como investidor, eu posso definir as características do meu investimento, para definir o período, quantidade, ativo investido.

### H4 - Confirmação do investimento.

* Como investidor, eu posso confirmar meu investimento, para aprovar que o sistema faça o investimento dentro dos parâmetros escolhidos.

### H5 - Consulta dos investimentos.

* Como investidor, eu posso consultar meus investimentos, para observar todo o histórico dos meus investimentos

### H6 - Seleção de investimentos.

* Como investidor, eu posso selecionar um dos meus investimentos, para obter um relatório sobre ele.

### H7 - Exibição de ativos.

Como investidor, eu posso solicitar a exibição dos ativos cadastrados no sistema, para mostrar os possíveis ativos de consulta.

### H8 - Consulta de ativos.

* Como investidor, eu posso consultar um ativo, para receber informações sobre o ativo que selecionei.

# Critérios de Aceite
H1.
- O investidor não pode acessar as funcionalidades do sistema se não tiver suas informações nos registros do sistema.
- O sistema encontrando o registro do investidor, o sistema deve exibir as funcionalidades.

H2.
- O investidor não pode escolher os investimentos se não tiver suas informações nos registros do sistema.
- O investidor escolhendo o tipo do investimento, o sistema deve exibir os ativos que podem ser investidos.
- O sistema não encontrando ativos que podem ser investidos deve informar que não possui ativos disponíveis para investimento.

H3.
- O investidor não pode escolher as características do investimento se não tiver algum ativo selecionado para investir.

H4.
- O sistema não pode fazer o investimento sem a confirmação do investidor.
- O investidor não pode confirmar o investimento sem definir as características do investimento.
- O investidor confirmando o investimento, o sistema deve retornar um comprovante de investimento.

H5.
- O investidor não pode consultar seus investimentos se ele não tiver nenhum histórico de investimento.
- O sistema deve informar para o investidor caso ele não possua histórico de investimentos.

H6.
- O investidor não pode selecionar investimentos se não houver feito nenhum investimento antes.
- O investidor selecionando o investimento, o sistema deve informar um relatório sobre seus investimentos.

H7.
- O investidor selecionando a opção de exibição dos ativos, o sistema deve informar todos os ativos cadastrados.
- Caso o sistema não tenha nenhum ativo cadastrado, informar ao investidor que não possui nenhum ativo disponível para exibição.

H8.
- O investidor não pode selecionar ativos se o sistema não possuir ativos disponíveis.
- O investidor selecionando o ativo, o sistema deve exibir um relatório com os ativos.


# Backlog do Produto

Backlog do Produto:

| ID | Funcionalidade | Prioridade |
| -- | -------------- | ---------- |
| H1 | Identificação | Muito alta |
| H2 | Escolher investimento | Média |
| H3 | Definir características do investimento | Alta |
| H4 | Confirmar investimento | Alta |
| H5 | Consultar investimento | Média |
| H6 | Selecionar investimento | Alta |
| H7 | Exibir ativo | Média |
| H8 | Consultar ativo | Baixa |