## Problematização
Avaliar alunos mediante provas é apenas um dos muitos meios utilizados na educação, porém, costuma demandar tempo e esforço consideráveis por parte dos professores. Criar e organizar provas, equilibrar os conteúdos abordados e garantir a coerência pedagógica são tarefas que exigem atenção e planejamento cuidadosos.
A complexidade dessa rotina docente é corroborada por estudos como o TALIS (2013), que aponta a correção de provas, a elaboração de quadros de horários, o planejamento de aulas e o deslocamento entre instituições como atividades que consomem grande parte do tempo do professor. Nesse cenário, o ato de avaliar se destaca como uma responsabilidade de peso, conforme enfatizado por De Lange (1999). Ao observar o desempenho dos alunos e o reflexo de suas próprias práticas, os educadores são constantemente impelidos a reconhecer a necessidade de adaptações e melhorias em suas abordagens.
Apesar da importância das avaliações, a qualidade dessas ferramentas pedagógicas frequentemente são questionadas. Dados de pesquisas, como a apresentada por Pedro Ravela (2011) no Encontro Internacional da Educação, revelam uma lacuna significativa: após analisar 450 registros de avaliações e entrevistar 160 alunos, Ravela observou que mais de 85% das provas carecem de contextos reais e plausíveis ou de situações-problema. "Os professores cobram apenas o conteúdo decorado" (Ravela, 2011, s/p) ecoa a percepção de que as avaliações nem sempre refletem a aplicação prática do conhecimento.
Diante desses desafios — como a sobrecarga de trabalho, a falta de tempo e a dificuldade de criar avaliações contextualizadas — este trabalho propõe aos docentes novas possibilidades para otimizar essa tarefa rotineira na educação. Para isso, propomos o desenvolvimento de um sistema inteligente capaz de gerar avaliações automaticamente. Utilizando Inteligência Artificial, o sistema será capaz de criar, adaptar e organizar exames com base em critérios definidos pelos professores. Além de proporcionar uma melhor organização das avaliações, a proposta busca não apenas reduzir a carga de trabalho dos docentes, mas também oferecer uma ferramenta eficiente e acessível de apoio pedagógico.

## Solução Proposta (Sistema)
Para otimizar o processo avaliativo, propõe-se o desenvolvimento de um sistema que ofereça funcionalidades como:
- Criação de Provas: Professores poderão criar provas e pedir sugestões de questões para o nível da prova escolhida.
- Facilitar correção: Conferir gabarito de questões que foram embaralhadas através de leitura do QR code na prova.
- Banco de Questões: Possibilidade de salvar e reutilizar questões, organizadas por disciplina e nível de dificuldade.
- Realização de avaliação online: Possibilidade de realização da avaliação online (à ser pensado).
## Viabilidade Técnica
A implementação do sistema poderá ser feita com as seguintes tecnologias:
- Frontend: NextJs 
- Backend: Flask ou Django.
- Banco de Dados: PostgreSQL para armazenar provas, questões
## Desafios e Pontos de Atenção
- Garantir flexibilidade para diferentes tipos de provas e metodologias avaliativas.
- Facilitar o processo de correção, sendo algo simples e intuitivo.
- Identificação da prova por meio de um QR Code digitalizado quando ela for criada, que redireciona para uma página com as respostas corretas, que só pode ser acessada por quem criou a avaliação.