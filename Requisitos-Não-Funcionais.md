## Requisitos Não Funcionais

### Segurança de acesso:
* Apenas o usuário terá acesso aos seus dados sensíveis, senhas ou tokens de acesso não serão disponibilizados para ninguém.
* Os dados sensíveis dos usuários serão criptografados para garantir sua segurança e privacidade.

### Desempenho:
* O tempo de resposta para as consultas de status de transações e investimentos será de no máximo 200ms.
* O retorno do diagnóstico de investimento deverá ser obtido em no máximo 200ms.
* Um sistema de banco de dados em cache será implementado para garantir um desempenho mais eficiente.

### Confiabilidade:
* O sistema estará disponível 99% do tempo, garantindo confiabilidade e disponibilidade para os usuários.
* Todas as transações de investimento e dados serão protegidos para garantir a integridade e confiabilidade das informações.

### Usabilidade:
* O design do sistema será responsivo e inclusivo, proporcionando uma excelente experiência do usuário (UX) e considerando a acessibilidade para pessoas com deficiência.

### Integridade de dados:
* Todas as transações e operações efetuadas no sistema serão registradas em um log, permitindo a rastreabilidade e a verificação da integração dos dados a qualquer momento.
* Será implementado um backup e recuperação robusta periódica dos dados afim de proteger contra perda acidental ou desastres, garantindo uma preservação e integridade dos dados.

### Disponibilidade:
* O tempo de inatividade do sistema deve ser mínimo e, caso ocorra, todos os usuários serão imediatamente notificados para garantir a transparência e minimizar o impacto da interrupção no serviço.
