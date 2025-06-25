## Problematização
A avaliação no contexto da sala de aula, segundo o artigo da [ResearchGate](https://www.researchgate.net/publication/329478141_Desenvolvimento_profissional_de_um_professor_ao_reelaborar_uma_prova_escrita_de_matematica), deve ir além da simples emissão de um julgamento. Hadji (1994) destaca que a avaliação deve orientar o aluno em sua jornada pedagógica, servindo como um instrumento para a construção do conhecimento.
No entanto, a tradicional correção de provas com caneta vermelha tornou-se, ao longo do tempo, um fator de estresse para os alunos. O momento de receber uma prova corrigida pode gerar ansiedade, especialmente quando o estudante se depara com anotações em vermelho, que frequentemente são associadas a uma experiência negativa. [Um estudo realizado por pesquisadores da Universidade do Colorado](https://www.abc.net.au/science/articles/2013/01/18/3672107.htm), nos Estados Unidos, indica que o uso da caneta vermelha na correção impacta diretamente a relação aluno-professor, pois essa cor carrega uma carga emocional negativa nesse contexto.
Além disso, o processo de elaboração e correção de provas demanda um tempo considerável dos professores, especialmente em disciplinas teóricas. A correção manual está sujeita a erros e inconsistências, tornando o processo menos eficiente. As ferramentas disponíveis atualmente podem ser complexas ou pouco acessíveis, dificultando sua adoção no ambiente escolar.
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