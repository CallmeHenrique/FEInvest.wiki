## <<Serviço Usuário>>
### Política
* **Confiabilidade** nos dados sensíveis.
* **Integridade de Dados** para garantir que as informações sejam consistentes.
### SLAs
* **Disponibilidade** do serviço deve estar disponível 99% do tempo, com notificações imediatas em caso de interrupção.
* **Desempenho** alto no tempo de resposta, dentro do limite de 200ms.

## <<Serviços Ativos>>
### Política
* **Segurança de Acesso** para garantir que apenas usuários autenticados possam acessar este serviço.
* **Integridade de Dados** para garantir que as informações sejam consistentes.
* **Confiabilidade** dos dados de pesquisa dos ativos.
### SLAs
* **Desempenho** rápido no retorno das informações solicitadas, dentro do limite de 200ms.
* **Disponibilidade** do serviço deve estar disponível 99% do tempo, com notificações imediatas em caso de interrupção.

## <<Serviço Investimentos>>
### Política
* **Segurança de Acesso** para garantir que apenas usuários autenticados possam acessar este serviço, além de assegurar a encriptação e a comunicação segura.
* **Confiabilidade** do serviço com uma taxa de erro baixa e suporte ao cliente em caso de problemas de transações.
* **Integridade de Dados** transacionados.
### SLAs
* **Desempenho** no tempo de resposta para fazer um investimento e gerar lista dos relatórios, dentro do limite de 500ms.
* **Disponibilidade** do serviço deve estar disponível 99% do tempo, com notificações proativas em caso de interrupção.

## <<Serviço Gerar Relatório>>
### Política
* **Segurança de Acesso** para garantir que apenas usuários autenticados possam acessar este serviço
* **Integridade de Dados** informados devem ser condizentes ao que foi gerado.
* **Confiabilidade** dos relatórios gerados devem ser precisos e consistentes.
### SLAs
* **Desempenho** rápido no retorno das informações solicitadas, dentro do limite de 200ms.
* **Disponibilidade** do serviço deve estar disponível 99% do tempo, com notificações imediatas em caso de interrupção.
* Não pode haver **perda de informação** nos relatórios, todos os campos devem estar preenchidos com as devidas informações.

## <<Serviço Validar informação>>
### Política
* **Segurança de Acesso** para garantir que apenas usuários autenticados possam acessar este serviço.
* **Confiabilidade** nos dados sensíveis.
### SLAs
* **Desempenho** alto no tempo de resposta a solicitação, dentro do limite de 200ms.
* **Disponibilidade** do serviço deve estar disponível 99% do tempo, com notificações imediatas em caso de interrupção.

## <<Serviço Solicitar Informações>>
### Política
* **Segurança de Acesso** para garantir que apenas usuários autenticados possam acessar este serviço.
* **Confiabilidade** das informações solicitadas devem ser precisos e consistentes.
### SLAs
* **Desempenho** rápido no retorno das informações solicitadas, dentro do limite de 200ms
* **Disponibilidade** do serviço deve estar disponível 99% do tempo, com notificações imediatas em caso de interrupção.