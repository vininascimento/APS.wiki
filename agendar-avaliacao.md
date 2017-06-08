### DESCRIÇÃO
Realizar o agendamento da prova.

### ATORES
1. Professor

### FLUXO PRINCIPAL
1. Usuário acessa o "Agendamento de avaliação";
2. Sistema mostra as turmas disponíveis;
3. Usuário pesquisa nome da turma;
4. Usuário seleciona a turma que desejar;
5. Sistema valida regra RN1 - Verificar os dados do professor;
6. Sistema valida regra RN2 - Não permitir agendar avaliação professores com problema de autenticação;
7. Sistema mostra as avaliações da turma;
8. Usuário seleciona opção "Finalizar agendamento".

### FLUXO ALTERNATIVOS
#### Alternativa ao passo 5
1. Usuário digitou algum dado errado;
2. Sistema mostra a mensagem "Dados errados";
3. Sistema não efetua o agendamento".

### ESTRUTURA DE DADOS
#### AGENDAMENTO
1. NOME DA MATÉRIA;
2. TURMA;
3. ANO LETIVO;

### REGRAS DE NEGÓCIO
1. RN1 - Verificar os dados do professor;
2. RN2 - Não permitir agendar avaliação professores com problema de autenticação.