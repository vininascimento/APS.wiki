### DESCRIÇÃO
Realizar a consulta de notas 

### ATORES
1. Aluno

### FLUXO PRINCIPAL
1. Usuário acessa o "Consultar notas";
2. Sistema mostra os alunos;
3. Usuário pesquisa nome do aluno;
4. Usuário seleciona o aluno que deseja consultar as notas;
5. Sistema mostra as notas disponível;
6. Sistema valida regra RN1 - Verificar os dados do aluno;
7. Sistema valida regra RN2 - Não permitir a consulta do aluno com problema de autenticação;
8. Sistema mostra as notas dos alunos;
9. Usuário seleciona opção "Finalizar consulta";

### FLUXO ALTERNATIVOS
#### Alternativa ao passo 6
1. Usuário digitou algum dado errado do aluno;
2. Sistema mostra a mensagem "Dados errados";
3. Sistema não efetua a consulta das notas".

### ESTRUTURA DE DADOS
#### CONSULTA 
1. NOME DO ALUNO;
2. TURMA;
3. ANO LETIVO;

### REGRAS DE NEGÓCIO
1. RN1 - Verificar os dados do aluno;
2. RN2 - Não permitir a consulta do aluno com problema de autenticação;