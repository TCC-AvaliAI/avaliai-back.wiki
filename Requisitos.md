## Requisitos Funcionais (RF)
### Criação e Gestão de Provas
- RF01: O sistema deve permitir que professores criem provas personalizadas.
- RF02: O sistema deve oferecer sugestões de questões com base no nível de dificuldade escolhido pelo professor.
- RF03: O sistema deve permitir o armazenamento de provas para reutilização futura.
- RF04: O sistema deve permitir que a prova seja baixada.
### Banco de Questões
- RF05: O sistema deve permitir que professores salvem questões em um banco de dados.
- RF06: O sistema deve permitir a organização das questões por disciplina, série e nível de dificuldade.
- RF07: O sistema deve permitir a edição e remoção de questões salvas.
### Acesso e Segurança
- RF08: Apenas professores autenticados devem ter acesso à criação e correção de provas.
- RF09: O acesso ao gabarito da prova via QR Code deve ser restrito ao professor que a criou.
- RF10: O sistema deve permitir diferentes perfis de usuário (professor e aluno).
### Login e autenticação
- RF11: O sistema deve realizar autenticação pela plataforma do SUAP.

## Requisitos Não Funcionais (RNF)
### Desempenho e Escalabilidade
- RNF01: O sistema deve ser capaz de processar múltiplas avaliações simultaneamente.
- RNF02: A geração do QR Code deve ocorrer em tempo real, sem atrasos perceptíveis.
### Usabilidade e Experiência do Usuário
- RNF03: O sistema deve ser intuitivo e fácil de usar para professores e alunos, principalmente a pagina para criação/edição dos exames.
- RNF04: A página que contém as respostas das provas deve ser simples.
### Segurança e Privacidade
- RNF05: O sistema deve armazenar as provas e respostas de forma segura.
- RNF06: O acesso ao banco de questões deve ser protegido para usuários autenticados.
- RNF07: A autenticação dos usuários deve ser feita via login social.
### Tecnologias e Implementação
- RNF08: O frontend deve ser desenvolvido em Next.js.
- RNF09: O backend deve ser desenvolvido em Flask ou Django.
- RNF10: O banco de dados utilizado deve ser PostgreSQL.
- RNF11: A IA utilizada para correção de provas deve ser baseada em modelos capazes de criar as avaliações corretamente.
